# T18 — Runtime Check Element with optional waiting

## Overview

T18 implements `android.check_element`: a publisher supplies a full Android
resource ID and chooses either one immediate check or a bounded wait for the
element to appear. The output is an ordinary boolean, consumed by Switch or
Set Variable. The node checks the Android hierarchy; it does not tap an element,
read its text, use OCR or infer visibility from a screenshot.

T15 already provides the one-shot query adapter. T16 already defines the Backend
contract, and T17 installs Read Text plus selector-pattern parity. This phase
adds a small handler over that adapter, its installed catalog entry, registration
and editable examples. Studio forms/output-picker integration remains T19.

```mermaid
flowchart TD
    E[Existing engine begins one attempt and resolves inputs] --> H[T18 validates selector and waitMs]
    H --> Q[T15 queries one fresh hierarchy]
    Q -->|Visible match before deadline| T[Return exists true]
    Q -->|Valid absence| W{Positive wait and time remains?}
    W -->|Yes| G[Wait up to two seconds after completed query]
    G -->|Time remains| Q
    W -->|Check once or search expired| F[Return exists false]
    G -->|Search expired after confirmed absence| F
    Q -->|Failure or no completed observation before expiry| X[Existing error settlement]
    G -->|Cancel or attempt timeout| X
    T --> C[Existing output validation and finish checkpoint]
    F --> C
    C --> S[Switch routes on committed exists output]
    S -.-> U[T19 Studio authoring UI]
```

**Status:** implemented and focused automated acceptance verified. Real-device
latency/interactive behavior and native Windows execution remain pending.
**Owner:** Runtime. **Version:** **0.3.0**, unchanged through T24.
The current build installs and advertises both query handlers. T15/T17 behavior
is preserved; T19 Studio authoring remains separate.

## 1. Executable contract

| Property                | Required contract                                                    |
| ----------------------- | -------------------------------------------------------------------- |
| Type / runtimeHandler   | `android.check_element`                                              |
| Minimum Runtime         | `0.3.0`                                                              |
| Config                  | Strict empty object                                                  |
| Required input          | `selector_id`: full resource-ID string                               |
| Optional input          | `waitMs`: integer-valued JSON number, `0..300000` inclusive          |
| Missing wait            | Effective zero: one fresh query                                      |
| Output                  | Exactly `{ "exists": <boolean> }`                                    |
| Ports                   | Existing `success` and `error`                                       |
| Default attempt timeout | `330000` ms from the Backend definition                              |
| Capability              | Existing `android.device.control`                                    |
| Binding sources         | LITERAL, WORKFLOW_INPUT, NODE_OUTPUT, FLOW_VARIABLE, GLOBAL_VARIABLE |

Use the current Backend definition at
`src/routes/node-catalog/definitions/android-node-definitions.ts` and T16 as the
source of truth. The handler receives resolved JSON values, not Editor Graph
binding objects. Existing preparation resolves sources and checks contracts.

Validate the selector using `constants.AndroidSelectorIDPattern`, following
Read Text. Retain exact, case-sensitive matching. Do not trim it, apply the
separate package-name grammar, accept XPath/text selectors, or add `targetMode`.
The original Backend pattern remains unchanged in catalog metadata; T17 already
normalizes its Unicode whitespace semantics in the generic field compiler.

Default only an **absent** `waitMs`. Explicit zero stays explicit in the IR;
omission stays omitted. Do not add compiler or binding-resolver default injection.
Accept integer-valued forms such as `1000`, `1000.0` and `1e3`; reject null,
strings, booleans, negative/fractional/out-of-range numbers. Follow the existing
Delay handler's pointer-number decode, bounds and integrality checks. Check the
range before conversion to `time.Duration`. Reject unknown inputs/config before
any query call.

Examples of resolved handler inputs:

```json
{ "selector_id": "com.example:id/submit" }
```

```json
{ "selector_id": "com.example:id/submit", "waitMs": 10000 }
```

A visible count greater than zero means `exists: true`, including multiple
visible matches. Read Text requires uniqueness because it returns a value;
Check Element only answers presence. Hidden matches alone mean absence. Reuse
T15's visibility rules without a second XML parser or screen-size query.

## 2. Handler placement and dependencies

Create `internal/handlers/checkelement/check_element.go`, beside `readtext`.
Use constructor injection with a narrow local interface:

```go
type Querier interface {
    QueryElement(context.Context, string, string) (adb.ElementQueryResult, error)
}

func NewCheckElement(querier Querier) *CheckElement
func (h *CheckElement) Invoke(ctx context.Context, call registry.Invocation) (map[string]any, error)
```

The existing `*adb.Dispatcher` satisfies the interface. The shared handler stores
only that dependency; invocation state stays local: selector, wait duration,
search deadline, confirmed-absence flag and current query result. Do not create
a polling service, worker goroutine, repository, clock framework or handler base
class. A few private helpers for context checks, parsing or expiry settlement
are acceptable when they make the handler easier to read.

Add named policy constants to `pkg/constants/adb.go`:

| Proposed name                  | Value              | Purpose                             |
| ------------------------------ | ------------------ | ----------------------------------- |
| `MaxAndroidElementWaitMS`      | `300_000`          | Match the Backend input bound       |
| `AndroidElementProbeInterval`  | `2 * time.Second`  | Gap after a completed absent result |
| `AndroidElementCaptureTimeout` | `30 * time.Second` | Maximum duration of one query       |

The 30-second value already exists as a Backend/catalog timeout policy, but the
current Go constants file has no corresponding capture constant. Add the named
constant here; do not hardcode the duration in the handler or repurpose an
unrelated readiness timeout. The catalog's 330000 ms default is copied from the
Backend projection, not dynamically derived during compilation.

## 3. Timing ownership

Use monotonic Go time: capture `enteredAt := time.Now()` at handler entry and
compute the positive search deadline with `enteredAt.Add(waitDuration)`. Input
validation time counts toward that window. Zero wait has the special one-query
meaning and does not create an immediately expired search context.

| Budget               | Owner                 | Meaning                                                                        |
| -------------------- | --------------------- | ------------------------------------------------------------------------------ |
| Compiled `timeoutMs` | Existing invoker      | Entire invocation, including validation, captures and pauses                   |
| Positive `waitMs`    | Handler               | Search window from handler entry                                               |
| Capture cap          | Handler child context | At most 30 seconds for a complete T15 query                                    |
| Probe gap            | Handler timer         | Two seconds after an unsuccessful completed query, capped by remaining budgets |

For each query choose the earliest of the parent attempt deadline, positive
search deadline and `probeStart + AndroidElementCaptureTimeout`. Derive its
context from the attempt context. Capture includes tool resolution, dump/read,
existing cleanup and XML parsing, not just the `uiautomator` subprocess.

Retain which deadline owns the chosen limit. If limits are equal, precedence is
**attempt/control, then search, then capture cap**. A retained local deadline
source is sufficient; cause-aware contexts are also acceptable. No new public
error model or timer service is needed. Always cancel child contexts promptly
after a query; do not defer one cancel per iteration until handler return.

The parent context remains authoritative. Check its cancellation **and deadline
clock** before work and before accepting output. Follow the invoker's existing
approach: a deadline can be reached before its cancellation channel is observed.
Do the equivalent clock check for owned child/search deadlines. Never extend an
authored shorter attempt timeout to accommodate `waitMs`.

For example, if a capture takes one second and returns absence, wait two seconds
before starting the next capture. Starts occur approximately at 0, 3, 6 seconds,
not 0, 2, 4. No overlapping captures, fixed ticker or catch-up probes.

## 4. Polling algorithm

The implementation should follow this sequence, keeping expiry/error settlement
separate from the ordinary presence decision:

1. Record handler entry time. Honor the attempt context; require its deadline and
   a valid serial using existing Android-handler conventions. Validate inputs.
2. For positive wait, establish the search deadline. Initialize
   `confirmedAbsent = false`. If validation consumed the whole search window,
   settle expiry without starting a capture.
3. Check the parent context/deadline. If a positive search has expired, apply the
   expiry rules below. Otherwise compute the next query's effective deadline.
4. Call `QueryElement` synchronously, once, with that child context. Record the
   return time and child deadline state before releasing the child context;
   manually cancelling it afterwards must not look like a query cancellation.
5. Apply parent cancellation/timeout first. Preserve genuine query failures.
   Handle an owned query-deadline expiry using the precedence rules in section 5.
   Discard partial/late results, even if a late result reports a visible match.
6. If the query completed successfully within its budgets, return `exists: true`
   when `VisibleMatches > 0`. For zero wait, a valid zero result returns false.
7. For positive wait, a valid zero result completed strictly before the search
   deadline sets `confirmedAbsent = true`. Do not retain the XML/text/result
   history. Release the current query result before sleeping.
8. Wait with `time.NewTimer` and `select` on the parent cancellation channel.
   Duration is the minimum of two seconds and the remaining search/attempt time.
   Stop the timer on every exit. Check context/deadline clocks again on wake-up,
   then continue at step 3. Never begin another query at the search deadline.

Use the existing `testing/synctest` pattern for time-based acceptance; production
code can keep the standard library's clock/timers. No injected fake-clock API is
required. A shorter actual capture leaves more search time; a slow capture does
not cause additional probes to run concurrently.

## 5. Exact outcomes and deadline precedence

A successful absence observation is a valid query returning zero visible
matches **before** the positive search deadline. It is evidence that allows the
node to finish false when its search time expires; it is not a license to hide
later ADB or XML failures.

| Situation                                                                               | Handler result                                                                 |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Zero wait, valid query with any visible match                                           | `{ "exists": true }`                                                           |
| Zero wait, valid query with no visible match                                            | `{ "exists": false }`                                                          |
| Positive wait, visible match before all effective deadlines                             | `{ "exists": true }` immediately                                               |
| Positive search expires between probes after confirmed absence                          | `{ "exists": false }`                                                          |
| Positive search expires during a later query after confirmed absence, parent still live | Cancel/finish that query, discard late data, then `{ "exists": false }`        |
| Search expires before any valid query completed, including during validation            | Classified `COMMAND_TIMED_OUT`; no boolean output                              |
| Capture's own earlier 30-second cap expires                                             | Classified `COMMAND_TIMED_OUT`, even after a previous absence                  |
| ADB/tool/transport/XML failure                                                          | Preserve the existing classified error; no boolean output                      |
| Attempt deadline expires                                                                | Propagate the attempt deadline signal; existing engine yields `NODE_TIMED_OUT` |
| Cancel, owner stop or existing authorization cancellation                               | Propagate the parent/control signal; no boolean output or further probe        |

Only cancellation/late completion attributable to the handler's **search deadline**
can use the confirmed-absence fallback. Do not implement `if DeadlineExceeded {
return false }`. A query's independent timeout while its selected deadline has
not elapsed remains an error. Preserve an explicit disconnected/malformed-XML
error even if the search deadline happens to pass during its return; the error
must not be reclassified as absence merely by inspecting the current clock.

For a deadline-related return, inspect parent state first, then the retained
chosen deadline/source and its actual expiry. A nil-error result returned after
its selected deadline is late and goes through the same expiry decision. Parent
expiry wins at equal deadlines; search expiry wins over an equal capture cap.
No match at or after the search deadline is accepted.

For an owned search-without-observation or capture-cap timeout, construct an
existing `x-error.CommandError` with code `constants.CommandTimedOut`, retryable
false, a safe operation/reason and a useful fixed message, for example:

- `check_element` / `search_observation_timed_out`: “The search ended before an
  Android UI check completed. Increase the wait duration or verify device responsiveness.”
- `check_element` / `capture_timed_out`: “The Android UI check took too long.
  Verify device responsiveness and try again.”

Do not attach a raw child `context.Canceled`/`DeadlineExceeded` as an additional
cause to that classified error. Existing normalization treats raw context
signals separately; the owned child expiry must not masquerade as owner
cancellation or lose its intended `COMMAND_TIMED_OUT` classification. Real parent
signals remain wrapped/preserved normally. No invoker/outcome-normalizer behavior
change is required: owned command timeouts become TIMED_OUT attempts; parent
attempt expiry keeps the existing `NODE_TIMED_OUT` code.

## 6. Engine, controls and observability

Both boolean outputs use `success`. Bind `check.exists` to an existing Switch:
true selects the found branch; Default handles false. `error` is reserved for
actual node failures under the existing error policy. A successful Check attempt
alone does not mean an element was found.

All captures belong to **one invocation and one node attempt**. Use normal begin,
output validation and finish checkpoints. No database write, event append,
progress notification or artifact is added per probe. Existing retained attempt
history/SSE shows RUNNING during the wait, then one committed result. Existing
loops may coalesce live notifications; this phase does not change their policy.
A publisher-authored retry creates another ordinary attempt only after failure;
polling must not consume engine retries or restart the wait after every probe.

Keep current controls:

| Control/policy          | Required behavior                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| Pause                   | Existing node-boundary behavior: an active Check may finish its search before Pause takes effect        |
| Resume                  | Continue existing live run state; do not add a saved polling continuation or restart completed work     |
| Cancel / owner shutdown | Parent cancellation interrupts capture or sleep; await adapter return/cleanup before settlement         |
| Protected execution     | Existing authorization gates/control remain authoritative; no per-probe Backend request or lease bypass |
| Post-delay              | Apply the existing policy after either successful boolean outcome, separate from the internal gap       |
| Multiple devices        | One invocation's waiting/query state cannot leak into another; no new global serialization              |

H6–H8 Wait Variable work stays deferred. Do not treat this element wait as a new
mid-node Pause implementation or change authorization/attempt-boundary rules.

Use existing contextual wrapping and outer attempt logging. Add meaningful fixed
operation/reason fields for input/owned timeout errors; preserve adapter errors.
Do not log every probe or expose selector contents, XML, text, tokens or raw ADB
stdout/stderr. No HTTP route is added.

## 7. Catalog and wiring

Append only the Check Element projection to
`internal/validation/nodecontract/catalog_v1.json` using the existing format:
handler, 330000 ms default, minimum 0.3.0, capability, all five binding kinds,
strict input/output schemas and `waitMs` default metadata. Keep existing entries,
including Read Text, unchanged. Add its empty-config/`success`/`error` contract in
`NewDefaultRegistry`; the installed contract/catalog inventories must match.

Construct `checkelement.NewCheckElement(dispatcher)` in `cmd/agent/handlers.go`.
The existing handler registry then supplies runtime-info automatically:

```json
{ "type": "android.check_element", "runtimeHandler": "android.check_element" }
```

Update the real inventory test. Keep Read Text, Tap, Back/Home and all other
registered handlers. Runtime and smoke defaults remain 0.3.0; formats stay 1.
Add the node to the existing local `test_demo/f-smoke/main.go` registry if that
ignored helper is present. Do not create another executable or API controller.

Backend publication is a separate authorized operation: implementing T18 must
not seed/update a live database. With both Runtime query handlers available, T19
can integrate the complete family and coordinate catalog publication explicitly.

## 8. File and implementation sequence

Keep the diff specific to this node. Existing invoker, runner, query adapter,
process runner and normalizer should be reused rather than rewritten.

| Order | Location                                                                          | Planned change                                                                     |
| ----- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 1     | `pkg/constants/adb.go`                                                            | Named wait bound, probe gap and capture cap                                        |
| 2     | `internal/handlers/checkelement/check_element.go`                                 | Injected handler, strict resolved-input checks and sequential budget-aware polling |
| 3     | Matching handler test file                                                        | Focused virtual-time queries/context/deadline acceptance                           |
| 4     | `internal/validation/nodecontract/registry.go`, `catalog_v1.json`                 | Install exact Backend projection and empty-config contract                         |
| 5     | Existing contract/parity/binding/output tests and `internal/validation/testdata/` | Remaining T16 fixture cases, omission/numeric/Unicode/boolean checks               |
| 6     | `cmd/agent/handlers.go`, `handlers_test.go`                                       | Actual registration/advertised inventory                                           |
| 7     | Existing runner integration fixture                                               | Committed boolean drives Switch; probes do not become extra attempts/events        |
| 8     | `examples/t18/` and existing ignored smoke helper                                 | Editable smoke/API examples and manual observations                                |
| 9     | This spec, plan and existing integration guide                                    | Verified status, usage and remaining manual checks after implementation            |

No dependencies, migration, new configuration setting, Backend/Studio/Launcher
application edit or automatic binary copy to Studio belongs to T18. If evidence
requires a shared engine behavior change, report it before expanding scope.

## 9. Editable example deliverables

The code phase supplies these files under `a2matex-runtime/examples/t18/`:

| File                         | Content                                                                             |
| ---------------------------- | ----------------------------------------------------------------------------------- |
| `smoke.json`                 | Start → Delay 1000 ms → Check Element → End; editable ADB path/serial/selector/wait |
| `compile-check-element.json` | Complete Editor Graph and input schema for the API flow below                       |
| `README.md`                  | Linux/Windows preparation, exact requests, observations and negative cases          |

API example:

```text
Start → Delay 1000 ms → Check Element → Switch
                                         ├─ exists equals true → found → End
                                         └─ Default            → missing → End
```

Use two small Set Variable nodes (`found`, `missing`) to set Flow `elementFound`
to literal true/false on the respective branches. They return `{}`; the branch
node ID in attempt history demonstrates routing without a variable-inspection API.
End may have both incoming edges. Switch's value binds NODE_OUTPUT `check.exists`;
its equality operand is literal **boolean true**, not string `"true"`.

Declare required workflow input `resourceId` as string and optional `waitMs` as
integer with bounds 0..300000. The current workflow input-schema dialect has no
`pattern` or default injection. A workflow-input binding cannot read an omitted
value automatically: for this editable bound example, supply both values in
`devices[].inputs`. To demonstrate handler omission, remove the Check node's
`waitMs` binding, recompile and omit the now-unused workflow input. Do not confuse
an absent binding with a binding to an unavailable value.

The Check node binds selector/wait to workflow inputs and uses its installed
default attempt timeout. Override only when demonstrating earlier overall timeout.
The initial Delay may use explicit timeout 3000 ms. Use readable unique IDs,
valid edges/ports and the ordinary error policy; no hand-maintained IR fixture
is needed for the manual example.

## 10. Focused automated acceptance

Agree on added test scope before the code phase, then reuse T15/T17 and existing
virtual-time/SQLite fixtures in five groups. Tests use controlled queries and
disposable stores. Do not repeat T15's XML/ADB transport matrix or add a soak test.

| Group                 | Required evidence                                                                                                                                                                                                                               |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Input/result contract | Omitted/zero wait performs exactly one query; zero/one/multiple visible matches map correctly; strict config/input/selector validation; integer-valued numeric forms accepted, null/string/fractional/out-of-range rejected before query        |
| Polling/deadlines     | Immediate first probe, two-second gap after completion, delayed appearance, expiry between/during probes, no observation timeout, earlier capture cap, parent timeout/cancel, deadline ties and late-result rejection; no extra query at expiry |
| Errors/isolation      | Explicit ADB/XML failure remains error after prior absence; independent query timeout is not false; safe classified owned timeouts survive existing normalization; shared handler calls are isolated; no query after cancellation               |
| Catalog/parity        | Exact Backend projection and remaining effective-graph T16 vectors agree; min/default metadata, omitted wait, all five source kinds, Unicode selector parity and strict boolean output; actual agent inventory includes both query handlers     |
| Engine/examples       | Existing runner/checkpoint fixture proves committed exists routes Switch for true/false; several probes still yield one Check attempt and ordinary begin/finish events; compile example and smoke loading succeed                               |

Use `testing/synctest` for elapsed-time checks rather than multi-second sleeps.
Fakes should advance capture time as well as return results so cadence and budget
ownership are tested, including a child deadline signal returned while the parent
is still live. Reuse current cancellation/owner fixtures instead of writing new
full process suites unless a missing integration claim requires one.

Parity source:
`a2matex-be/src/routes/workflow-validation/test/fixtures/element-query-parity.json`.
T17 copied the Read-only subset. T18 adds the remaining cases according to the
**effective graph after overrides**, including Read→Check and Check→Input Text
incompatibility. Keep expected IR/diagnostics traceable to Backend, independent
of a sibling checkout in Runtime CI. Existing generic higher-definition-version
coverage can be reused. Do not install a separate Exists or Wait Element node.

Run touched handler/validation/binding/output/runner/inventory suites and existing
Read Text/selector-action regressions. Run focused race checks, formatting,
build/vet and Windows cross-build. Record actual commands/results and limitations;
writing this specification is not test execution or native Windows acceptance.

## 11. Manual API and device acceptance

The implementation README must let a new developer follow this sequence without
knowing Go or editing SQLite:

1. Build/start Runtime 0.3.0 with the selected YAML/ADB path and current local
   authentication. Link the Linux/Windows authentication guide. Avoid a competing
   Runtime against Studio's store; use its owned instance or stop it first.
2. Discover `apiBaseUrl` (already includes `/api/v1`) and token. Check runtime-info
   for both query handlers, refresh devices and choose a READY serial.
3. Open an authorized test screen with a known exposed full resource ID. Explain
   that canvas/game surfaces may expose no queryable element; this is not OCR.
4. POST the complete example to `/workflow-compilation`; expect VALID, minimum
   0.3.0 and Check timeout 330000 ms. Copy the complete returned IR object.
5. POST `/runs` with a fresh UUID, that IR, selected serial and inputs
   `resourceId`/`waitMs`. Admission returns immediately; record group/execution IDs.
6. Poll the run snapshot and query the existing attempts endpoint. In the example,
   expect six executed nodes: start, delay, check, switch, selected found/missing
   Set Variable, end. The unused branch has no attempt. Check output is the
   actual boolean; several probes add no additional Check rows.
7. Exercise the following observations with fresh run UUIDs and explicit screen
   preparation. Use smoke for quick raw boolean output, and APIs for checkpoint,
   branch and monitoring acceptance.

| Case                   | Preparation                                                                | Expected observation                                                                   |
| ---------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Immediate present      | Visible known ID; wait 0                                                   | True and found branch after one capture                                                |
| Immediate absent       | Valid nonexistent ID; wait 0                                               | False and missing branch after one valid capture                                       |
| Delayed appearance     | Keep ID absent, reveal it before a 10-second search ends                   | True after a later probe; same Check attempt                                           |
| Timed absence          | Stable screen without ID; wait 10000                                       | False near search expiry after confirmed absence; no per-probe SSE                     |
| Duplicate visible ID   | Two exposed elements share the ID                                          | True; uniqueness is not required                                                       |
| Parent timeout         | Positive long wait and explicit shorter node timeout                       | TIMED_OUT with existing NODE_TIMED_OUT, not false                                      |
| Capture/search failure | No successful capture before search expiry, disconnect, or invalid capture | Timeout/classified error, no found/missing success branch                              |
| Cancel while waiting   | Cancel active group through existing API                                   | Existing cancellation response/terminal state; no further probe/success consumer       |
| Pause while waiting    | Pause during active Check                                                  | Pending/boundary Pause under current lifecycle; query is not a saved resumable substep |

The exact short-search/no-completed-capture case is deterministic in controlled
acceptance, not guaranteed reproducible by choosing an arbitrary millisecond
value on real hardware. Likewise, ordinary absence requires a valid hierarchy;
a dump failure is not evidence of a missing element. Do not promise 2-second
end-to-end discovery latency: actual capture time is added.

## 12. Performance, storage and completion boundary

Each invocation has one active query or one polling sleep; context/timer state
remains bounded independently of the number of probes. Keep only deadlines,
the latest bounded T15 result and a confirmed-absence boolean. Do not cache XML
or build a probe history. Polling adds no SQLite statements/events/artifacts per
probe; existing normal attempt/event retention still applies across loop visits.

The 2-second gap limits a five-minute search to at most 150 probe starts, even
with effectively instant captures; real capture time lowers that number. Stop
immediately on a match, failed query or expired budget. Other device workers
retain existing isolation; do not add an application-wide polling lock.

T15's existing generated Android temporary-path and cancellation cleanup policy
is unchanged. It skips cleanup commands when the query context is already
cancelled, so an interrupted query can leave a device-side temporary path. Do not
claim a strict bound for those residual device files, add detached cleanup ADB
commands or change T15 in this phase. Record this existing limitation in manual
acceptance; host SQLite/artifact boundedness is a separate guarantee.

**Complete when:** the full immediate/waiting contract is installed and actually
registered; focused tests prove timing/error distinctions and committed boolean
routing without per-probe persistence; editable examples/manual guidance exist;
and build/test evidence plus outstanding real-device/native Windows checks are
reported. Runtime stays 0.3.0. Update status only after verified implementation.

Deferred: T19 Studio controls/output picker, new selector types, OCR/image
matching, Wait Variable, mid-node polling Pause/Resume, automatic live catalog
publication and independent cleanup-policy redesign. No application code changes
are made by this spec task.

## 13. Implementation verification

Implemented the injected handler with local per-call state and named constants,
using the existing T15 dispatcher. Catalog/registration now includes the complete
Check Element contract. The existing invoker, outcome normalizer, runner,
query adapter and process runner were reused without production changes.

| Acceptance group  | Verified evidence                                                                                                                                                                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Inputs/results    | Omitted/zero wait, numeric forms, visible duplicates, malformed config/inputs/Unicode selectors and exact boolean output pass                                                                                                                      |
| Polling/deadlines | Virtual-time checks cover capture-plus-gap cadence, delayed appearance, both expiry locations, absent-observation timeout, capture cap after absence, ties, late results and the 150-probe maximum                                                 |
| Errors/isolation  | Parent cancellation during query/sleep, independent timeout, transport failure after absence, command-timeout normalization and concurrent device calls pass                                                                                       |
| Catalog/parity    | Both installed projections exactly match current Backend source; 21 applicable T16 golden cases pass; existing generic higher-definition-floor coverage is reused; bindings, Unicode parity and actual handler inventory pass                      |
| Engine/examples   | Disposable SQLite runner fixture verifies committed true/false Switch routing and Flow writes; two probes still yield one Check attempt and two normal attempt events; editable API example compiles and the local smoke reader loads the scenario |

Executed: handler/validation/binding/output/runner/ADB regression suites; focused
Check Element race checks; actual composition registry/local smoke checks;
`make fmt`, `make build`, relevant `go vet`, diff/format checks, Windows amd64
agent cross-build and Check Element test cross-compilation. The normal Linux
binary is at `a2matex-runtime/bin/a2matex-runtime` and remains 0.3.0.

[Editable examples and manual guide](../../a2matex-runtime/examples/t18/README.md)
are supplied. The local smoke registration/test changes live in ignored
`test_demo/f-smoke`; the checked-in API example works independently. No real-device
commands, live database operations, native Windows run, live Backend catalog
publication or automatic Studio binary replacement were performed. Existing
Android cancellation-cleanup limitations in section 12 remain.

## References

- [T15 shared query adapter](t15_shared_android_element_queries.md)
- [T16 Backend definitions and authoritative timing rules](t16_backend_element_query_definitions.md)
- [T17 Read Text implementation and parity](t17_runtime_read_text.md)
- [Improvements plan](../workflow_automation_improvements_plan.md#t18--runtime-check-element-including-optional-waiting)
- [Existing query adapter](../../a2matex-runtime/internal/platform/adb/hierarchy_query.go)
- [Read Text handler](../../a2matex-runtime/internal/handlers/readtext/read_text.go)
- [Delay numeric/timer convention](../../a2matex-runtime/internal/handlers/delay/delay.go)
- [Invocation deadlines](../../a2matex-runtime/internal/execution/invocation/invoker.go)
- [Outcome normalization](../../a2matex-runtime/internal/execution/outcomes/normalizer.go)
- [Local authentication guide](../components/a2matex-runtime/integration/local_authentication.md)
