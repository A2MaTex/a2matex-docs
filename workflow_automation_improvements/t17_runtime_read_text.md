# T17 — Runtime Read Text node

## Overview

T17 makes `android.read_text` executable in the Runtime. A publisher supplies a
full Android resource ID; the handler uses the implemented T15 query adapter
once and returns the exposed text from exactly one visible matching element.
That string then becomes an ordinary node output for Input Text, Set Variable
or Switch bindings.

The Backend definition is implemented in
[T16](t16_backend_element_query_definitions.md). T17 adds the thin handler,
installed Runtime contract, registration and runnable examples. It does not add
another XML parser, polling or an HTTP endpoint. Check Element and its two-second
probe gap remain T18; Studio query forms remain T19.

```mermaid
flowchart TD
    G[Admitted Read Text node] --> C[Existing attempt begin and prior-output invalidation]
    C --> B[Existing input binding resolution]
    B --> I[Existing invoker and attempt deadline]
    I --> H[T17 validates resolved selector input]
    H --> Q[T15 QueryElement: one fresh capture]
    Q --> M{Visible matching elements}
    M -->|Exactly one| O[Return text string; empty is valid]
    M -->|Zero or multiple| E[Return safe error or control signal]
    Q -->|Capture failure or cancellation| E
    O --> V[Existing output validation and event-size guards]
    V -->|Valid| F[Existing successful finish checkpoint]
    F --> P[Publish confirmed output to this device's bindings]
    P --> N[Next node may consume read-node.text]
    E --> R[Existing failure or control settlement]
    V -->|Invalid or oversized| R
```

**Status:** implemented and focused automated acceptance verified. Real-device
capture timing and native Windows acceptance remain pending.
**Owner:** Runtime. **Application version:** **0.3.0**, unchanged through T24.
T15 is implemented; preserve its current uncommitted files if still present.
This build installs and advertises Read Text only; Check Element remains T18.

## 1. Exact executable contract

| Property                   | Required value/behavior                                                               |
| -------------------------- | ------------------------------------------------------------------------------------- |
| Type and runtimeHandler    | `android.read_text`                                                                   |
| Minimum Runtime version    | `0.3.0`                                                                               |
| Default invocation timeout | 30000 ms from the installed Backend definition                                        |
| Config                     | Strict empty object                                                                   |
| Input                      | Exactly one resolved `selector_id` string containing a full resource ID               |
| Allowed source bindings    | LITERAL, WORKFLOW_INPUT, NODE_OUTPUT, FLOW_VARIABLE, GLOBAL_VARIABLE                  |
| Output                     | Exactly `{ "text": <string> }`; `text` is required                                    |
| Success/error ports        | Existing `success` and `error`, governed by ordinary error policy                     |
| Capability                 | Existing `android.device.control`                                                     |
| Capture behavior           | One `QueryElement` call per invocation; no polling, display-size read or input action |

Use the T16 Backend definition as the source of truth. The full resource-ID
pattern is the existing `constants.AndroidSelectorIDPattern`; do not create a
different length, character, package-name or whitespace rule. Matching is exact
and case-sensitive. Do not trim the supplied ID or accept selector objects,
XPath, text matching, a target mode or a `waitMs` input.

The handler receives **resolved raw JSON values**, not Editor Graph bindings.
Do not read variables, search earlier nodes or interpret `kind`/`source`
objects inside the handler. Existing preparation resolves the five source kinds.

These are distinct valid outputs:

```json
{ "text": "1,250" }
```

```json
{ "text": "" }
```

No integer conversion, currency cleanup, trimming, child-text aggregation,
content-description fallback, OCR or image interpretation is performed. A
matching element without a text attribute returns the same empty string as an
explicit empty attribute. Resource IDs may identify buttons/images/containers;
the presence of an ID does not imply a nonempty text value.

## 2. Handler placement and dependency

Add `internal/handlers/readtext/read_text.go`, following the existing
`inputtext`, `launchapp` and `longpress` package layout. Use constructor injection
and a narrow local interface:

```go
type Querier interface {
    QueryElement(context.Context, string, string) (adb.ElementQueryResult, error)
}

func NewReadText(querier Querier) *ReadText
func (h *ReadText) Invoke(ctx context.Context, call registry.Invocation) (map[string]any, error)
```

The concrete `*adb.Dispatcher` already satisfies this interface. It is injected
at composition time and can be replaced by a controlled query fake in tests.
No new service, repository, shared handler framework, process runner or public
package is required. Keep the handler stateless: serial, selector and result
belong to the invocation, not mutable fields on the shared handler instance.

Invocation sequence:

1. Honor context cancellation before work; require the existing valid serial and
   invocation deadline using the current handler convention.
2. Reject nonempty config, missing/extra inputs, null/non-string selector values
   and malformed full resource IDs before calling the query adapter. A pointer
   string decode, as used by Input Text, prevents null becoming an empty string.
3. Call `QueryElement(ctx, call.ADBSerial, resourceID)` exactly once with the
   supplied context. Do not create a new timeout or detached context: the
   ordinary invoker already owns the effective 30-second/default or authored
   attempt deadline.
4. Propagate the query error, then honor cancellation before returning output.
5. Map zero visible matches to a missing-element failure; multiple visible
   matches to an ambiguity failure; exactly one to the `text` output.

T15 saturates its visible count at two; do not interpret that as an exact total
or select an arbitrary first value. A single visible match plus hidden matches
is valid for Read Text under T15's query policy. Do not copy the stricter
coordinate-action duplicate rule into this handler.

## 3. Errors, logs and control behavior

| Condition                                                           | Required behavior                                                 |
| ------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Unexpected config/input, missing/null/non-string/malformed selector | Existing `COMMAND_INPUT_UNSUPPORTED` family; no query call        |
| No visible match                                                    | `COMMAND_FAILED`, safe missing-element message                    |
| Multiple visible matches                                            | `COMMAND_FAILED`, safe ambiguity message                          |
| ADB unavailable/offline/disconnected or capture/parser failure      | Preserve T15's classified error and retryability                  |
| Attempt deadline expires                                            | Existing `NODE_TIMED_OUT` outcome through the invoker/coordinator |
| Cancel/owner stop/authorization cancellation                        | Existing control settlement, no successful output or second query |
| Invalid/oversized handler output                                    | Existing `NODE_OUTPUT_INVALID` outcome; no truncation             |

Use meaningful fixed reasons such as `element_not_found` and
`element_ambiguous` under a safe operation such as `read_element_text`. Messages
should explain the remedy without echoing captured text or the supplied ID:

- Missing: “No visible element matches this resource ID. Check the selector and
  ensure the element is present before reading.”
- Ambiguous: “More than one visible element matches this resource ID. Choose a
  resource ID that identifies one visible element.”

Reuse `x-error` operation wrapping and existing outer node-attempt logging.
Do not log the hierarchy, raw process output, text, variable values or selector
contents; do not add a routine success log for each read. Keep the existing
context-aware error chain rather than flattening transport errors into
`COMMAND_FAILED`.

One invocation performs one observation. Retry decisions remain with the
existing engine; no hidden read retry, automatic waiting, interval constant or
ADB redispatch belongs in the handler. A publisher can use the existing
post-delay/Delay behavior to settle a screen, or the future Check Element node
to wait explicitly. Pause remains a node-boundary control. T15's bounded normal
cleanup and no-new-cleanup-commands-after-cancellation policy stay unchanged.

## 4. Installed catalog and advertised support

Runtime has two distinct pieces that must be updated together:

| Location                                           | Required change                                                                                |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `internal/validation/nodecontract/registry.go`     | Add the strict empty-config `android.read_text` contract with success/error ports              |
| `internal/validation/nodecontract/catalog_v1.json` | Add only the Read Text compilation/input/output projection from the current Backend definition |
| `cmd/agent/handlers.go`                            | Register `readtext.NewReadText(dispatcher).Invoke` for the exact type/handler pair             |

The installed projection includes handler, default timeout, minimum version,
capabilities, binding kinds, required selector/string pattern, required text
output and strict object-schema flags. Reuse the existing projection format;
do not copy an entire Backend definition object or silently drop a required
field. Existing entries must remain unchanged. `installCatalog` requires
matching validation/catalog inventories; adding just the JSON entry or just the
empty contract is insufficient.

### Selector pattern parity

`compileField` currently passes catalog patterns directly to Go's regexp
compiler. The Backend's selector pattern uses ECMAScript `\s`; Go's shorthand
does not reject the same Unicode whitespace set. Targeted actions already avoid
that mismatch by using `constants.AndroidSelectorIDPattern`, but ordinary Read
Text inputs would enter the generic path for the first time.

Keep the Backend pattern text unchanged in the snapshot. In the existing field
compiler, recognize that exact known selector pattern and compile its existing
Go-safe equivalent from `constants.AndroidSelectorIDPattern`. Give the Backend
pattern a shared named constant beside it in `pkg/constants/adb.go`, rather than
duplicating the literal or attempting a general JavaScript-regexp translator.
All unrelated pattern behavior stays unchanged.

Check the same behavior in local Editor Graph validation, Runtime IR/binding
validation and the handler: ASCII/Unicode whitespace IDs fail; supported IDs,
including non-whitespace Unicode allowed by the Backend rule, are not narrowed
into the separate Android package-name grammar. Handler-only rejection is not
enough to establish validator parity.

### Registration and advertised support

Do **not** copy `android.check_element` merely because T16 added it to the
Backend source list. T17 installs Read Text only. Check Element stays absent
from new installed/advertised query support until T18 implements its complete
immediate/waiting behavior. Leave unrelated existing deferred-node policy intact.

`registry.SupportedNodes()` and the current Runtime info service must supply
the public advertisement automatically. Do not add a separate hardcoded
`supportedNodes` list to the HTTP handler. The resulting entry is:

```json
{ "type": "android.read_text", "runtimeHandler": "android.read_text" }
```

Keep the application/build version at 0.3.0 and both graph/IR formats at 1.
Compilation derives at least 0.3.0 when Read Text is referenced; existing older
unrelated graphs keep their derived minima. No API, config.yaml flag, capability,
dependency, migration, Wire dependency graph or Backend seed is needed.

## 5. Existing engine and output storage

Use the ordinary attempt begin → binding → invocation → output validation → finish
checkpoint → confirmed-output path. Do not modify the coordinator's transaction
or routing lifecycle simply to support one string result.

The output validator already enforces the installed strict output schema and
the current **16 KiB encoded output limit** (`MaxEventBytes`). The successful
attempt/event envelope must also fit the existing journal guards, so not every
16 KiB raw string will fit. Keep all current checks. A larger hierarchy may be
valid under T15's 1 MiB capture cap while its text is too large to become an
execution output; fail normally rather than truncate or create a text artifact.

After confirmed success, other nodes in that device execution can read
`NODE_OUTPUT` field `text` from the Read Text node. They need not be adjacent,
but current first-use/reachability and execution-path rules still apply.
Set Variable remains available for explicit Flow/Global state. Confirmed begin
invalidates a previous visit's output under the existing loop rules; a failed
new read must not expose an older value as fresh.

Text is an ordinary output, not necessarily RAM-only: Development attempt
history and committed success events already persist outputs under existing
retention rules. Do not add a second storage path or claim capture text is never
written locally. Raw XML is never a handler output. Product privacy filtering
and production event/API disclosure remain the existing policy; do not expose
protected text in a new customer payload, log or endpoint. This phase does not
change encryption-at-rest or retention policy.

## 6. Implementation map and example deliverables

Paths are relative to `a2matex-runtime/`.

| Source/deliverable                                                   | Change                                                                                             |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `internal/handlers/readtext/read_text.go`                            | New thin injected handler                                                                          |
| Matching handler test file                                           | Controlled query results, input guards and error/context preservation                              |
| `cmd/agent/handlers.go` and existing registration tests              | Add Read Text and verify actual advertised inventory                                               |
| `internal/validation/nodecontract/registry.go` and `catalog_v1.json` | Install Read Text and normalize the known selector pattern for Go without changing stored metadata |
| Existing validation/output/binding or coordinator tests              | Backend parity, strict output and one real engine binding flow                                     |
| `test_demo/f-smoke/main.go`                                          | Add the handler to the existing smoke registry; preserve current argument/file loading             |
| `examples/t17/smoke.json`                                            | Editable Start → Delay → Read Text → End scenario using current smoke format                       |
| `examples/t17/compile-read-text.json`                                | Complete Editor Graph/input schema for the API flow described below                                |
| `examples/t17/README.md`                                             | Linux/Windows preparation, smoke/API usage, expected results and negative cases                    |

Do not add another smoke executable, direct SQL utility, HTTP route or new
engine harness. The smoke runner invokes handlers directly and prints output;
it does not prove normal workflow binding resolution/checkpoint ordering. The
API/coordinator acceptance must cover that separate claim.

The API example should be read-only on Android:

```text
Start → Delay 1000 ms → Read Text → Set Variable (Flow capturedText) → End
```

Declare required workflow input `resourceId` as a string. The current workflow
input-schema dialect does not accept `pattern`; the installed node input contract
checks the full resource-ID pattern after binding resolution. Read Text binds `selector_id` to that input; Set Variable binds its
value to `NODE_OUTPUT` of Read Text's `text`. Set Variable returns `{}`; it is not
a new variable-inspection API. Use stable readable node IDs and no Check Element
node. Generated IR is obtained from the compilation API, not hand-maintained in
the example. A focused controlled engine test additionally verifies Read Text
feeding Input Text after successful commit.

These examples use the Runtime's installed Read Text contract and do not need a
Backend catalog seed. Studio forms/output-picker support remain T19; this task's
manual path uses the smoke runner and existing Runtime APIs.

The selector-pattern equivalence also uses `pkg/constants/adb.go`; reuse its
existing Unicode-aware pattern and add only the named Backend pattern source.

## 7. Focused automated acceptance

Agree on added tests before implementation, then reuse current fixtures in four
small groups. Avoid repeating T15's XML parser and transport matrices.

| Group                       | Required evidence                                                                                                                                                                                                                                     |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Handler                     | One query and exact unchanged/empty text; zero/multiple match errors; malformed config/input/type/ID rejected before query; adapter failure/cancellation remains identifiable; no mutable state leaks between invocations/devices                     |
| Contract and Backend parity | Exact Read Text snapshot matches T16; valid/missing/bad selector and strict output cases agree, including Unicode whitespace and valid non-whitespace Unicode IDs; minimum 0.3.0 and default 30000 ms; Check Element remains uninstalled/unadvertised |
| Engine binding/output       | Existing coordinator/runner fixture confirms output is committed before the next consumer, supports Read→Input Text and Read→Set Variable, accepts empty text and preserves existing invalid/oversized-output handling                                |
| Wiring/examples             | Real composition registry advertises Read Text; smoke scenario loads through the current reader; compilation example is valid and yields the expected executable path                                                                                 |

The Backend parity source is
`../a2matex-be/src/routes/workflow-validation/test/fixtures/element-query-parity.json`.
Select cases by their **effective graph after overrides**, not just the graph
template name: some Read-template cases replace a consumer/producer with Check
Element. Exclude all cases requiring Check Element until T18. Definition-version
override cases need not be duplicated when existing generic version tests already
cover them.

Store a small contract-authored Read Text subset under the existing Runtime
`internal/validation/testdata/` location. Keep source/expected IR/diagnostics
traceable to the Backend fixture; do not make Runtime CI depend on a sibling
checkout or copy the entire mixed query family into advertised support. Add
comments/fixture description naming the source and subset rule.

Run the touched handler, contract/compilation, output/binding and registration
tests plus existing selector action regressions. Run formatting, build/vet and
Windows cross-build checks. A focused race check can verify a shared handler's
independent calls if concurrency coverage warrants it. Reuse existing process
fixtures if a built-agent inventory check is needed; no live database or personal
device commands are necessary for automated acceptance.

## 8. Manual smoke and API acceptance

The implementation README must give these steps in order, with editable files
and expected results rather than a unit-test command as the manual walkthrough:

1. Build/start the matching Runtime with the configured ADB executable and
   existing local authentication. Link the shared Linux/Windows authentication
   guide. Do not start a competing process against Studio's active store.
2. Select a READY device. Open a normal Android screen whose XML exposes a known
   full resource ID and visible text; explain that some game-rendered controls
   expose neither. Use an authorized test screen without private data.
3. For direct smoke, edit `adbPath`, exact `adbSerial` and the resource ID in
   `smoke.json`. From `test_demo/f-smoke`, run the current program with the
   relative JSON path. Expect Start, Delay, one Read result and End; the read
   prints `OK {"text":"..."}`. No missing-binding substitution is needed.
4. For API use, check `GET /api/v1/runtime-info` for version 0.3.0 and the new
   supported type/handler pair. Check Element is not advertised by this phase.
5. POST the entire compilation example to `/api/v1/workflow-compilation`.
   Expect VALID and a full IR containing Read Text's string input source and
   installed 30000 ms timeout, unless explicitly overridden.
6. POST `/api/v1/runs` using a fresh request UUID, the actual IR object and one
   READY device with `inputs.resourceId`. Expect normal immediate admission,
   then poll the existing run snapshot.
7. Query `/api/v1/device-executions/{id}/attempts?afterSequence=0&limit=100`.
   Expect five successful attempts in the example order; Read Text's output
   contains the exact string and Set Variable succeeds with `{}`. Existing
   Development SSE can show committed status/output; it does not stream XML or
   capture-progress ticks. Do not rely on a variable API or direct SQLite access.
8. Repeat with a genuinely empty exposed text value: successful `text: ""`.
   Use a valid but missing ID and then a known duplicate visible ID: Read Text
   fails with the corresponding safe message and downstream success consumers
   do not execute. Restore input/focus state explicitly when comparing captures.

All requests retain the existing Bearer header and body/envelope contracts; use
the discovered base URL including `/api/v1`. A duplicate identical run request
can replay an old result, so use a new UUID when changing/retaking an observation.
An error branch can be exercised with the normal error policy; do not promise
that capture failure yields an empty successful string.

## 9. Performance, completion and deferred work

The handler adds constant work around one T15 capture and an ordinary string
output. It does not read screen size, cache XML/text across nodes, poll, create
an artifact, add database writes beyond the normal attempt/event path or retain
per-visit history in RAM. Other admitted device workers remain independent.

**Complete when:** the installed contract, handler and real registration agree;
focused tests show exact/empty output and safe errors; an existing engine fixture
proves committed output consumption; editable smoke/API files are delivered; and
build/test evidence and unperformed manual/native checks are reported.

Runtime remains 0.3.0. Backend live publication is still gated on the complete
T18 query family and explicit authorization. T19 Studio forms, Check Element
polling, additional attribute reads, OCR, automatic selector disambiguation and
Wait Variable remain deferred. No Backend or Studio application edits belong
to T17.

## 10. Implementation verification

The implementation adds the injected `readtext` handler and the Read Text-only
catalog projection/empty-config contract. Agent and local smoke registries use
the existing dispatcher. The generic compiler expands the known Backend selector
pattern to equivalent Go Unicode whitespace semantics while retaining its stored
metadata. No new endpoint, migration or dependency was added; Runtime stays 0.3.0.

Verified on Linux with controlled adapters and disposable SQLite stores:

| Check            | Evidence                                                                                                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Handler          | Exact/empty text, one query, missing/ambiguous matches, strict inputs/config, adapter error/context preservation and concurrent device isolation pass                                |
| Contract/parity  | Six applicable Backend golden cases match compiled IR/diagnostics; exact current Backend definition comparison passes; Unicode whitespace and all five resolved binding sources pass |
| Engine           | Real runner/checkpoint fixture commits Read before Input Text consumes it, writes Flow `capturedText`, preserves empty text, and blocks downstream work on oversized output          |
| Wiring/examples  | Composition registry inventory includes Read Text and excludes Check Element; editable compilation example passes; existing local smoke reader loads its four-step scenario          |
| Regression/build | Validation, binding/output, runner, handler and ADB suites pass; focused Read Text race checks pass; formatting, build, vet, diff checks and Windows amd64 cross-build pass          |

The normal Linux binary is available at `a2matex-runtime/bin/a2matex-runtime`.
The local smoke registration/test are under ignored `test_demo/f-smoke`; they are
not included in normal Git changes. Checked-in `examples/t17` supplies the manual
API path independently. No Studio resource binary was replaced by this task.
No personal device command, live database operation, native Windows execution or
interactive Studio acceptance was performed. Follow the
[editable manual guide](../../a2matex-runtime/examples/t17/README.md) for those
observations. T15's pre-existing changes remain intact.

## References

- [T15 adapter and verification](t15_shared_android_element_queries.md)
- [T16 definition, timing and publication contract](t16_backend_element_query_definitions.md)
- [Task sequence](../workflow_automation_improvements_plan.md#t17--runtime-read-text-node)
- [Existing handler convention](../../a2matex-runtime/internal/handlers/inputtext/input_text.go)
- [Current handler registration](../../a2matex-runtime/cmd/agent/handlers.go)
- [Installed catalog loader](../../a2matex-runtime/internal/validation/nodecontract/catalog.go)
- [Output validator](../../a2matex-runtime/internal/execution/outputs/validator.go)
- [Attempt coordinator](../../a2matex-runtime/internal/execution/attempts/coordinator.go)
