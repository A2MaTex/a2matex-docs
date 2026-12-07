# T15 — Shared Android element query adapter

## Overview

T15 makes the Runtime's existing Android XML hierarchy capture reusable for
reading text and checking whether an element exists. Before T15, `SelectorPoint`
captured the hierarchy as part of finding a Tap/Long Press coordinate. New query
nodes need the same capture and resource-ID matching, without reading screen
dimensions or calculating a coordinate.

This task supplies **one fresh query per call**. It does not add workflow nodes,
polling, endpoints or Studio controls. T17 will implement Read Text; T18 will
implement the combined Check Element node, including immediate checking and
optional waiting. The separately proposed Exists and Wait Element nodes are
replaced by that one Check Element node.

```mermaid
flowchart TD
    A[Existing Tap or Long Press] --> L[Existing SelectorPoint adapter]
    L --> D[Existing display-size read]
    D --> C[Shared bounded XML capture]
    Q[Future Read Text or Check Element handler] --> E[T15 QueryElement]
    E --> C
    C -->|ADB failure or cancellation| X[Existing classified error; no result]
    C --> P[Shared streaming parser and matching]
    P -->|Invalid XML| X
    P --> R[Bounded matching summary]
    R --> T[Existing unique coordinate resolution]
    T --> F[Existing action dispatch]
    R --> O[Visible match count and text for query caller]
    O -.-> W[T18 only: wait 2 seconds after no match and query again]
```

**Status:** implemented and focused Linux acceptance verified on 2026-12-03.
Windows cross-builds pass; native Windows and real-device timing remain pending.
**Owner:** Runtime. **Target build:** **0.3.0**, unchanged through T24.
**Dependencies:** the current ADB resolver/process runner and selector-based
actions. Backend definition publication and actual query handlers remain later
tasks; T15 must not advertise them as implemented.

## 1. Scope and task boundaries

| Task | Deliverable                                                                                                                                     |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| T15  | Shared capture/parser, one-shot query adapter, deterministic match/error behavior, preserved selector actions and focused acceptance            |
| T16  | Backend `android.read_text` and `android.check_element` definitions, binding/output contracts, defaults, timing bounds and version requirements |
| T17  | Read Text handler returning a string from exactly one visible match                                                                             |
| T18  | Complete Check Element handler returning `exists`; single probe for zero wait, sequential probes for positive wait                              |
| T19  | Studio forms, selector selection and typed output picker for those two nodes                                                                    |

There is no new Go module/dependency, global service, goroutine, migration,
SQLite table, artifact, HTTP route, catalog snapshot update or handler
registration in T15. Do not change the Studio selector representation here.

The approved downstream policy is a **2-second pause after a completed
unsuccessful probe**, not a capture scheduled every two seconds regardless of
duration. The first probe starts immediately. Actual probe-start spacing includes
the entire capture, read, cleanup and parsing duration plus that gap. No probes
overlap inside one Check Element invocation.

T18 owns the named interval constant, timers and remaining-budget behavior.
Do not add unused polling code or interval settings to T15.

## 2. Existing code and smallest implementation

Paths are relative to `a2matex-runtime/`.

| Source                                     | Before T15                                                                                                                       | Required change                                                                                         |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `internal/platform/adb/hierarchy.go`       | `SelectorPoint` reads display size, captures XML, parses an exact resource-ID match and calculates a clipped center              | Extract a reusable parser/matching summary; retain the existing coordinate wrapper and public signature |
| Same file, `readHierarchy`                 | Creates a private generated Android directory, runs `uiautomator dump`, reads XML with a bounded stdout limit and defers cleanup | Reuse this single capture path; retain bounds, command construction and classification                  |
| `internal/platform/adb/hierarchy_query.go` | Does not exist                                                                                                                   | Add the small one-shot `QueryElement` method and its result type; use the shared parser                 |
| `internal/platform/adb/dispatcher.go`      | `runDevice` binds typed arguments to a serial and applies the caller's deadline, resolver and transport mapping                  | Reuse; no second process adapter or raw command API                                                     |
| `pkg/constants/adb.go`                     | Shared selector-ID pattern, 1 MiB XML cap and one-second cleanup budget                                                          | Reuse existing constants; no new magic limits                                                           |
| `internal/platform/adb/hierarchy_test.go`  | Parser cases and explicit cleanup-after-cancellation policy                                                                      | Extend focused cases while preserving the existing policy                                               |
| Existing Tap/Long Press tests              | Selector resolution, dispatch and deadline regressions                                                                           | Reuse as action compatibility evidence                                                                  |

Keep capture, parsing and coordinate calculation distinct inside the existing
ADB package. One new production file is enough; do not create a repository,
application service or general selector-engine hierarchy for this adapter.

## 3. Proposed internal Go contract

Use this shape, following local naming and error conventions:

```go
type ElementQueryResult struct {
    // Saturates at 2: zero, exactly one, or more than one visible match.
    VisibleMatches int
    // Meaningful only when VisibleMatches == 1; an empty string is valid.
    Text string
}

func (d *Dispatcher) QueryElement(
    ctx context.Context,
    serial string,
    resourceID string,
) (ElementQueryResult, error)
```

This is an internal adapter result, not a new workflow output schema. T17/T18
translate it into their declared string/boolean outputs. Do not add a redundant
`Exists` field, return the full hierarchy or expose an arbitrary map of XML
attributes.

Requirements:

- Require the existing valid selected serial and a context with a live deadline.
- Validate the full resource ID against `constants.AndroidSelectorIDPattern`.
  Reject invalid input without invoking ADB; no trimming, partial matching,
  XPath, regular expression, text selector or shell interpolation.
- Perform one capture, one parse and return the summary. An empty successful
  summary means no visible match; it is not a transport failure.
- Do not invoke `DefaultDisplaySize`, screenshot capture, Tap or input commands.
- Preserve cancellation/deadline identities through the existing operation error
  wrappers. Never turn cancellation into a successful empty result.
- Use caller-owned invocation contexts; do not retain contexts/results globally
  or launch independent background work.

Example resource ID: `com.example.game:id/balance`. It identifies the element,
not the text being read. T15 accepts the same string form used by the current
Runtime selector action adapter, not a JSON selector object.

## 4. Matching and text semantics

Match the decoded `resource-id` attribute exactly and case-sensitively. Continue
parsing the complete bounded document after finding a match, so later duplicate
matches and malformed suffixes are not hidden by an early success.

| Hierarchy contents                               | Query result                                                                               |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| Valid hierarchy with no matching ID              | `VisibleMatches: 0`, empty `Text`, nil error                                               |
| One visible matching node, `text="1250"`         | `VisibleMatches: 1`, `Text: "1250"`                                                        |
| One visible matching node, `text=""`             | `VisibleMatches: 1`, empty `Text`                                                          |
| One visible matching node with no text attribute | `VisibleMatches: 1`, empty `Text`; no fallback                                             |
| Only hidden matching nodes                       | `VisibleMatches: 0`                                                                        |
| One visible match plus hidden matches            | `VisibleMatches: 1`, text from the visible node                                            |
| Two or more visible matches                      | `VisibleMatches: 2`, empty `Text`; caller can detect ambiguity without storing all matches |
| Any invalid capture/parser outcome               | Non-nil error; result must not be used                                                     |

For query matching, visibility follows the existing hierarchy attribute policy:
`visible-to-user="false"` hides the node and descendants; explicit true cannot
override a hidden ancestor. Missing visibility defaults to true. A disabled,
unchecked or unselected element can still exist. Queries do not add geometric
clipping or screen-size checks. This is hierarchy-exposed visibility, not proof
that another window does not cover the element or that a tap will succeed.

Read only the `text` attribute for the proposed Read Text result. Decode XML
entities using the XML parser; preserve spaces and Unicode rather than trimming
or parsing numbers/currencies. Missing text is empty, never `content-desc`, a
child's text, an OCR result or an error. Reading descriptions, checked/enabled
states or image pixels is outside this MVP contract.

The parser must preserve current rejection of invalid UTF-8, oversized data,
malformed XML, multiple roots, unexpected node/root structure, directives and
invalid visibility attributes. Detect duplicate attributes consumed by matching
or text extraction. Do not resolve external entities. Apply existing context
checks during streaming, including when parsing a large hierarchy.

## 5. Preserving Tap and Long Press

`SelectorPoint(ctx, serial, resourceID)` must remain compatible with its current
callers. It still reads display size and returns the clipped center from one
matching node. It does not become an existence query followed by a second
capture.

The common parser must retain enough internal information for two different
decisions:

| Consumer                    | Matching policy                                                                                                                          |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Existing coordinate actions | Existing duplicate-ID rule considers all matching nodes, including hidden ones; unique visible match must also have valid clipped bounds |
| New query summary           | Count only visible matches, saturating at two; text is usable only for exactly one                                                       |

Do not weaken coordinate actions by selecting the first matching ID, ignoring an
extra hidden match, or treating invalid bounds as valid coordinates. Keep
`clippedCenter` responsible for geometry and preserve current error messages/
codes where an existing test asserts them.

A small private matching summary can hold saturated total/visible counts, the
first match's bounds/visibility and the sole visible match's text. Avoid a list
of every XML node or duplicating the capture/parser in each consumer. None of
these private geometry details belong in the public query result.

## 6. Capture, cleanup and failures

Reuse the existing sequence:

```text
Generate private /data/local/tmp/a2matex-<random>/ directory
→ mkdir with existing permissions
→ uiautomator dump <generated-path>/window.xml
→ exec-out cat <generated-path>/window.xml with bounded stdout
→ existing best-effort file/directory cleanup
→ parse bounded bytes in Runtime memory
```

Each query uses a fresh path. A failed dump must not fall back to a previous
file/tree. Publisher values never become a filesystem path or shell command;
matching happens in Go after the bytes arrive. Keep `runDevice` for every ADB
step and its existing transport-error mapping.

| Condition                                          | Required handling                                                                        |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Invalid serial, resource ID or missing deadline    | Existing classified input/context error; no capture                                      |
| ADB unavailable/disconnected/offline               | Preserve existing classified error; never return no match                                |
| Dump/read command failure or missing generated XML | Error; no cache fallback                                                                 |
| Truncated stdout, invalid XML/UTF-8                | Existing command-failure family with safe parser detail                                  |
| Cancellation/deadline                              | Propagate existing context/error identity promptly; no additional probe                  |
| Cleanup failure                                    | Existing best-effort policy; do not replace a primary capture failure with cleanup noise |

Preserve the explicit existing cancellation policy:
`TestHierarchyReadSkipsCleanupAfterCancellation` requires no new ADB cleanup
commands once the capture context is cancelled. Normal cleanup retains its
existing one-second total context budget. T15 must not detach cleanup into a new
goroutine, extend owner shutdown indefinitely or add extra commands after Cancel.

Consequently, cancellation/crash/cleanup failure can leave a generated directory
on Android. Do not claim perfect device-file cleanup. Automatic orphan sweeps
and a persistent device agent are deferred; no host artifact or SQLite history
is created for these XML files.

Use operation-context wrapping consistent with `resolve_selector`,
`dump_hierarchy` and `read_hierarchy`; a new safe `query_element` operation may
identify this adapter. Reuse existing logging boundaries. Do not log XML, text,
content descriptions, raw stdout/stderr containing screen data, or scan results
as per-probe informational events.

## 7. Later Check Element timing contract

This section prevents downstream interpretation drift; its polling code belongs
to T18, not T15.

| Setting/outcome                                             | Downstream behavior                                                                                                   |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `waitMs: 0`                                                 | Exactly one fresh query; this can still take time and remains protected by the ordinary node timeout                  |
| Positive `waitMs`                                           | Start immediately, repeat unsuccessful valid queries with a 2-second gap, stop on a match or search-window exhaustion |
| Match                                                       | Return `exists: true` immediately                                                                                     |
| Valid absence through the search window                     | Return `exists: false` as a successful node output                                                                    |
| Capture/transport/parser failure or overall attempt timeout | Node error; do not convert to false                                                                                   |

`waitMs` is a search policy; existing `timeoutMs` remains the complete-attempt
safety deadline. A search duration shorter than one capture cannot guarantee
one completed observation. No successful capture means no evidence of absence.
The [T16 contract](t16_backend_element_query_definitions.md#3-timing-constants-and-timeout-ownership)
pins a 0..300000 ms search window, the derived default attempt timeout and a
30-second per-capture cap. Its section 4 defines search expiry during a capture:
false requires an earlier valid absence observation; otherwise capture timeout
remains an error. T18 implements that contract. T15 must not decide timeout
policy by swallowing `context.DeadlineExceeded`.

Both boolean outcomes are successful query invocations. An error branch handles
an actual query failure, not `exists: false`. Route through Switch before an
action or publisher message that claims the element was found; a successful
Check Element attempt alone does not establish that condition.

The gap is context-aware and capped by remaining search/attempt time. Do not
sleep a full two seconds beyond the search deadline, overlap probes or launch
catch-up probes. One Check Element invocation is one node attempt, not one
attempt/event/database record per capture. Retry remains the existing policy
for an actual failed invocation, not the polling mechanism.

Pause keeps the existing node-boundary semantics; Cancel/owner stop interrupt the
current capture or timer. No Wait Variable, new paused continuation or new engine
state is introduced. T13 post-delay remains separate from this polling gap.

## 8. Performance, memory and measurement

- Reuse the 1 MiB capture limit and streaming XML parser. Parsing is linear in
  bytes, with bounded counters and a visibility stack; do not enumerate paths or
  retain every matching element.
- Keep at most the current capture and matching summary per call. Clear
  references on return; do not retain prior probes, per-device caches or raw
  hierarchies in workflow outputs. T17's returned text follows existing output/
  variable limits; do not silently truncate it here.
- No database access, SSE publication, periodic worker or screenshot encoding is
  needed. Explicit calls from different admitted devices remain isolated; do not
  introduce a device-count ceiling or global ADB semaphore in this refactor.
- A query is an observation, not an atomic lock on the app: the screen may
  change before a subsequent Read/Tap. Do not promise that Check followed by Read
  reuses the same snapshot.
- XML generation and ADB latency must be measured, not assumed. A two-second
  gap does not imply a two-second capture cycle. AOSP dump implementations may
  wait for UI idleness; vendor/device behavior and busy screens differ.

For optional real-device timing acceptance, measure 10–20 complete query calls
on a static screen and a loading/animated screen. Record device/Android/ADB
versions, transport, XML byte size, median, p95, errors and full wall time through
cleanup/parsing. A manual `uiautomator dump` plus `exec-out cat` measurement is
useful preliminary evidence but excludes this adapter's mkdir/cleanup/parsing.
No speed SLA or capture-every-two-seconds guarantee is introduced by T15.

Resource-ID queries only see elements exposed in the hierarchy. Custom game
rendering may have no usable IDs/text. Do not substitute pixel coordinates or OCR
when the requested ID is absent.

## 9. Focused acceptance and implementation order

Before adding tests, agree on the focused scope required by Runtime AGENTS.md.
Prefer three groups using current parser/process-runner fixtures:

| Group                   | Minimum evidence                                                                                                                                                                                                |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Parser/result           | Exact ID and case, missing/empty/Unicode/entity text, absent/hidden/hidden-ancestor matches, visible duplicates and mixed visible/hidden; malformed/oversized/truncated data and cancellation remain errors     |
| One-shot adapter        | Controlled ADB capture produces the summary once; generated paths are isolated; no screen-size/input/screenshot calls; dump/read/transport errors remain errors; existing normal/cancelled cleanup policy holds |
| Compatibility/isolation | Existing selector Tap/Long Press regressions pass with one capture per action; independent/concurrent query results do not share XML/text/counters; Windows build remains portable                              |

Do not create a broad integration harness or add handler/API tests before those
handlers exist. Reuse `hierarchy_test.go` and the current fake runner seams; add
another small test file only where responsibility/platform separation warrants
it. Run touched ADB/Tap/Long Press suites, formatting, build/vet and a Windows
cross-build. Add a focused race run if concurrent adapter coverage changes shared
state; do not rerun unrelated Product suites for this parser refactor.

Implementation sequence:

1. Extract the common matching summary/parser while keeping existing action
   assertions green.
2. Add `QueryElement` and its result translation, reusing `readHierarchy`.
3. Verify deterministic text/count/error cases and unchanged cleanup policy.
4. Run focused checks; review the final diff for duplicated captures, retained
   XML, new I/O and accidental node registrations.
5. Update this spec and the plan with actual evidence. Record real-device timing
   and native Windows as pending unless they were explicitly performed.

T15 does not yet provide a new API or node that a publisher can run from Studio.
Manual workflow acceptance follows T17–T19. Existing selector-based smoke actions
can still be checked on an authorized test device; no real-device command is
required merely to write or implement this spec.

## 10. Completion and deferred work

**Complete when:** one bounded fresh query returns the documented summary;
absence/ambiguity/text and actual failures remain distinguishable; existing
selector actions and cancellation/cleanup behavior remain verified; and the
source changes and focused test/build results are reported.

Still deferred: public node contracts/handlers and catalog publication, Check
Element polling, Studio forms, additional attribute selection, OCR/image
matching, persistent Android instrumentation/accessibility services, automatic
device-file orphan sweeping and capture caching. No Backend, Studio or Launcher
application changes belong to T15.

## 11. Implementation and verification evidence

Implemented `QueryElement` and `ElementQueryResult` in
`internal/platform/adb/hierarchy_query.go`. It validates the call before I/O,
reuses `readHierarchy`, parses once and returns the saturated visible match count
and sole visible match's text. Failures and cancellation preserve existing error
identities and do not expose partial results.

`hierarchy.go` now has a shared matching summary and streaming parser. Coordinate
actions still require one total match, visibility and valid clipped bounds.
Queries count visible matches independently, preserve empty/Unicode/entity text
and do not fall back to content descriptions. The capture, stdout bound and
normal/cancelled cleanup paths are unchanged.

| Check                                         | Result                                                                                                                           |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| ADB, Tap and Long Press package tests         | Passed: `go test ./internal/platform/adb ./internal/handlers/tap ./internal/handlers/longpress`                                  |
| Focused parser/query/cancellation race checks | Passed: `go test -race ./internal/platform/adb -run 'Test(QueryElement\|ParseHierarchyQuery\|FindSelectorPoint\|HierarchyRead)'` |
| Formatting                                    | `make fmt` and `git diff --check` passed                                                                                         |
| Linux agent                                   | `make build` passed; updated `bin/a2matex-runtime`, version remains 0.3.0                                                        |
| Vet                                           | Passed for the three touched/regression packages                                                                                 |
| Windows agent and ADB test binary             | Cross-builds passed, written under `/tmp`; not native Windows execution                                                          |

Focused tests extend `hierarchy_test.go` and add
`hierarchy_query_linux_test.go`, using the existing controlled-shell ADB pattern.
They cover text/count semantics, invalid inputs before ADB, malformed/oversized
data, fresh generated paths, exactly one capture with five ADB steps and no
display/input/screenshot commands, transport-error mapping, concurrent device
isolation and cancellation without subsequent cleanup commands. Existing
selector action regressions pass.

Checks used the installed Go binary directly with a writable temporary build
cache. No personal device command, live database operation, additional node,
handler registration, API, polling loop or catalog publication was performed.
Real-device median/p95 capture latency and native Windows behavior remain
unmeasured. T17/T18 and T19 still own usable workflow nodes and Studio acceptance.

## References

- [Current ADB capture and parser](../../a2matex-runtime/internal/platform/adb/hierarchy.go)
- [Current process adapter](../../a2matex-runtime/internal/platform/adb/dispatcher.go)
- [Current parser/cancellation tests](../../a2matex-runtime/internal/platform/adb/hierarchy_test.go)
- [Shared downstream contract](t01_contracts_and_acceptance.md#7-downstream-feature-boundaries-fixed-by-t01)
- [Task sequence and ownership](../workflow_automation_improvements_plan.md#t15--shared-android-element-query-adapter)
- [AOSP Android 31 dump implementation and idle wait](https://android.googlesource.com/platform/prebuilts/fullsdk/sources/android-31/+/refs/heads/androidx-savedstate-release/com/android/commands/uiautomator/DumpCommand.java)
