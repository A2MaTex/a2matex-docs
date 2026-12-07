# T13 — Runtime post-delay execution and continuation

## Overview

T13 makes the Runtime execute the `postDelayMs` policy already supported by the
Backend in [T12](t12_backend_post_delay.md). After a node succeeds and its outcome
is committed, its device worker waits before starting the next node. Publishers
can give a screen time to settle without adding Delay nodes after every action.

The wait belongs to the shared sequential runner, not Android handlers. It keeps
one deadline in device-owned RAM, wakes for control/authorization changes, and
never repeats the completed action when resumed. Other selected devices continue
independently. Existing `flow.delay` remains unchanged.

```mermaid
flowchart TD
    S[Validated node policy] --> A[Existing attempt and confirmed success]
    A --> O[Publish confirmed output and remember successor]
    O --> D{Positive delay and successor?}
    D -->|No| N[Existing next-attempt gates]
    D -->|Yes| W[Save RAM deadline and wait]
    W -->|Deadline reached| N
    W -->|User Pause| P[Existing confirmed pause; retain deadline]
    P -->|Resume| W
    W -->|Product authorization hold| H[Park and join; retain graph-free deadline]
    H -->|Existing permitted continuation| W
    W -->|Cancel or owner exit| X[Existing settlement and joined cleanup]
    N -->|Permitted| B[Begin and invoke successor]
```

**Status:** implemented and focused Linux acceptance verified on 2026-12-03.
Runtime defaults/build report 0.3.0. A pre-existing zero-delay protected-loop
regression remains open and is recorded in section 14; it also reproduces on the
unchanged revision. Native Windows, Studio UI and real-device acceptance are not claimed.
**Owner:** Runtime. **Application version:** **0.3.0**, unchanged through T24.
Studio post-delay authoring is T14. H6–H8 Wait Variable and J14 fresh-session
reauthorization remain deferred; this task must not implement them incidentally.

## 1. Scope and exact contract

| Item              | Required behavior                                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------------------------------- |
| Source location   | Optional `postDelayMs` directly on an Editor Graph node                                                              |
| IR location       | Optional `postDelayMs` directly on an executable node                                                                |
| Values            | JSON integer `0..300000` milliseconds, without coercion/clamping                                                     |
| Missing/zero      | Effective zero; no timer, wait or new feature minimum                                                                |
| Compiler encoding | Omit missing/zero; preserve a positive integer exactly                                                               |
| Default ownership | Source decoder preserves optionality; executable model's zero value means no pacing; Studio's visible default is T14 |
| Versions          | Editor Graph 1 and Runtime IR 1 stay unchanged                                                                       |
| Feature minimum   | Positive encoded policy requires at least Runtime 0.3.0, including a positive End field                              |
| Execution owner   | Current sequential worker and existing live continuation                                                             |

Reject negative/fractional/oversized numbers, strings, booleans, null, arrays and
objects through current diagnostics. Existing numeric decoders already accept
integer-valued JSON numbers; preserve that behavior, including `1000.0`/`1e3`.
JSON string `"1000"` is not a number. Do not let Go's null-to-zero unmarshalling
silently accept explicit null: use the raw-field decoders.

Use a named shared maximum under `pkg/constants`, for example
`MaxNodePostDelayMS = 300_000`, and a named
`RuntimeIRPostDelayMinimumVersion = "0.3.0"`. Validation may reference the shared
constant through its existing contract layer; do not copy the numeric limit into
the decoder, compiler, runner and handlers independently.

No new endpoint, handler, targeting mode, capability, config.yaml option,
dependency, table, Goose migration or serialized continuation is required.

## 2. Current code and implementation map

Paths below are relative to `a2matex-runtime/` unless stated otherwise.

| Existing boundary                                                                           | Current behavior                                                                                           | T13 change                                                                                                       |
| ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `internal/validation/editorgraph/model.go`, `decoder.go`                                    | Optional timeout/retry; strict allowed node keys                                                           | Add `PostDelayMS *int64` with `json:"postDelayMs,omitempty"`; allow/decode the bounded optional field            |
| `internal/execution/ir/model.go`                                                            | Executable policy has timeout/retry                                                                        | Add `PostDelayMS int64` with `json:"postDelayMs,omitempty"`; zero is executable default                          |
| `internal/validation/runtimeir/decode.go`                                                   | Raw-field strict node decoding                                                                             | Allow field; decode only when present, reject null/wrong types and out-of-range values                           |
| `internal/validation/service/compile.go`                                                    | Maps policy and derives node/loop version minimum                                                          | Map positive delay; derive the feature floor with numeric version comparison                                     |
| `internal/validation/runtimeir/compatibility.go`                                            | Independently recomputes exact required minimum                                                            | Include positive post-delay in recomputation; never trust compiler-supplied minimum alone                        |
| `pkg/constants/runtime_ir.go` and existing validation contract constants                    | Own common execution/validation bounds                                                                     | Add named bound and feature floor in their established responsibility folders                                    |
| `internal/execution/runner/runner.go`, `continuation.go`, `state.go`                        | Own iterative visits, committed outputs and graph-free `RetryDue`                                          | Add post-delay deadline and shared wait path; preserve attempt evidence, output and retry semantics              |
| `internal/services/executionlifecycle/group.go`, `control.go`                               | Development workers block at `BeforeAttempt`; ordinary Pause has no broadcast that wakes a sleeping worker | Add a small owner-controlled pause notification for post-delay, described in section 6                           |
| `internal/services/executionlifecycle/product.go`, `product_owner.go`, `product_control.go` | Product uses `State`, `Park` and joined epochs                                                             | Reuse these seams; touch only if necessary to preserve safe parking/cancellation classification for the new wait |
| `internal/buildinfo/info.go`, `Makefile`                                                    | Current application default 0.2.0                                                                          | Set normal/default build version to 0.3.0                                                                        |
| Existing compiler/decoder/runner/lifecycle/API tests and `internal/validation/testdata`     | Already have Backend parity, `testing/synctest`, controls and controlled Product fixtures                  | Reuse for five focused acceptance groups in section 11                                                           |

Avoid changes to the attempt coordinator/checkpoint SQL: a post-delay starts only
after that coordinator confirms the outcome and its variable/artifact effects.
Use a focused private runner helper if it improves readability; do not introduce
a scheduling service, public wait framework, DI provider or handler wrapper.

## 3. Local compilation and independent admission

Apply T12's canonical encoding exactly. A source pointer can distinguish omitted
versus explicit zero during decoding; both compile to executable zero and are
omitted when IR is marshalled. Source editor metadata remains flexible and is
omitted from executable IR.

Both local compilation and G1 admission derive the maximum of:

1. Referenced installed definition minimums.
2. Existing `0.2.0` controlled-loop floor when applicable.
3. `0.3.0` if any node has positive `PostDelayMS`.

Preserve the current exact-minimum check. A positive-delay document claiming
0.2.0 must fail `RUNTIME_IR_MINIMUM_VERSION_INVALID`; a truthful 0.3.0 document
on an injected 0.2.0 validator fails `RUNTIME_VERSION_UNSUPPORTED`. Higher trusted
definition requirements, such as 0.10.0, still win. A zero-only loop still derives
0.2.0 even though the installed application is now 0.3.0.

Invalid source values keep `EDITOR_GRAPH_CONTRACT_INVALID` at
`['nodes', index, 'postDelayMs']`. Invalid executable values keep the existing IR
contract diagnostic at `['runtimeIr', 'nodes', index, 'postDelayMs']`.
No partial compiled IR, run, timer or device command is produced on rejection.

Reuse the ten contract-authored cases and exact IR templates from
[Backend post-delay parity](../../a2matex-be/src/routes/workflow-validation/test/fixtures/post-delay-parity.json).
Vendor the fixture beside existing Runtime parity files with its Backend commit
or content hash reference. Do not fetch Backend definitions or read a sibling
checkout at Runtime startup, and do not regenerate expectations from Go output.

## 4. Successful-visit ordering

For a node with a successor, preserve this order:

1. Existing control/authorization checks and durable Begin.
2. Resolve/invoke/validate the node and select success/retry/error routing.
3. Confirm Finish, next position and events through existing checkpoint ownership.
4. Record `LastAttempt` evidence and the selected `NextNodeID` in local result state.
5. Validate continuation and publish confirmed output; Set Variable's candidate
   must already be confirmed/published through its current coordinator path.
6. Set retry identity for the successor (`Number = 1`, no retry predecessor) and
   expected device status before any wait can return a parked result.
7. For success with positive post-delay, set the RAM deadline once and re-enter
   the normal runner loop to service that deadline before a successor attempt.
8. After the deadline and lifecycle checks, run the existing permission,
   BeforeBegin and BeforeInvoke gates before dispatching the successor.

Use `time.Now().Add(time.Duration(node.PostDelayMS) * time.Millisecond)` after
confirmed success/output publication. The deadline retains Go's monotonic clock
component. Do not derive it from a JSON UTC timestamp, repeatedly add the delay
on Resume, or reuse the completed handler's attempt-timeout context.

The delay is a minimum settling interval after confirmed completion. A slow
handler, checkpoint, Pause, CPU load or authorization hold can make actual spacing
longer. It is not a fixed-rate scheduler and never catches up with burst dispatch.

### Result matrix

| Completed visit                                                      | Post-delay decision                                                                       |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Tap/Swipe/Long Press/Input Text/Launch/Key Event success             | Wait before selected successor                                                            |
| Start, Set Variable, Screenshot or another supported successful node | Same common behavior; no handler-specific copy                                            |
| Switch success                                                       | Wait before its selected rule/default route, even though it has no `success` port         |
| Explicit Delay success                                               | Its own duration plus configured post-delay                                               |
| Retryable failed attempt                                             | Existing retry delay only; no post-delay                                                  |
| Successful retry                                                     | Exactly one post-delay after that success                                                 |
| Final failure or handled error branch                                | No success post-delay; preserve error routing                                             |
| End/no successor                                                     | Ignore post-delay and complete normally                                                   |
| Uncertain/failed Finish or failed RAM publication                    | No delay-based progress or successor dispatch; existing failure/uncertainty handling wins |
| Cancel/timeout before committed success                              | No success delay; existing attempt outcome rules apply                                    |

On an iteration returning to the same node later, create a fresh deadline for
that new successful visit. Do not reuse the previous visit's elapsed deadline.

## 5. RAM continuation and wait algorithm

Add one scalar `PostDelayDue time.Time` to `runner.Continuation`. It belongs to
the current device and contains no node, workflow, runner, channel, timer or
callback reference. `Continuation.Resume()` must preserve it; `Close()` clears it
with the rest of the state after the owner joins the worker.

`RetryDue` and `PostDelayDue` have different meanings and must not be pending
together. Preserve the existing ordinary retry behavior, including its current
Pause-after-retry-gap acceptance. Do not rename/merge both delays into a generic
timer state machine as part of this task.

The runner already creates local continuation state for a Development request
without `State`; it remains alive while `BeforeAttempt` blocks. Product owners
retain the explicit state across epochs. Both paths use the same deadline logic.

Recommended loop placement:

```text
loop:
  reject accepted group cancellation / owner stop
  at a finished safe boundary, honor a closed Product park before epoch-context error
  if pending post-delay:
    capture Development pause-wakeup channel, if supplied
  run existing BeforeAttempt boundary; apply resumed expected-state result
  if pending post-delay:
    wait until deadline, context cancellation, Product park, or Development pause wakeup
    pause wakeup -> continue loop and enter existing boundary gate
    Product park -> return Parked; keep deadline and finished attempt evidence
    actual cancellation -> existing cancellation return; no next attempt
    timer -> clear deadline, then continue loop to recheck current controls
  look up next node and apply current next-attempt authorization
  preserve existing retry handling
  allocate fresh attempt UUID; run existing coordinator
  save acknowledged result, output and successor/retry identity
  successful positive policy with successor -> save PostDelayDue once
  continue loop
```

Use a synchronous `time.NewTimer` and `select`, stopping it on every exit. No timer
for missing/zero or an already elapsed deadline. Do not sleep while holding a
mutex, poll SQLite, allocate an attempt UUID, or resolve successor inputs merely
to wait. If a small result enum helps distinguish elapsed/Pause/park, keep it
private; do not misuse a command failure to represent an interrupted idle wait.

After a timer and a control signal become ready together, recheck controls before
any successor Begin/dispatch. Preserve the current actual attempt-gate semantics
for a Pause racing an already granted node boundary; T13 must not promise rollback
of an action that has already begun.

## 6. Prompt Development Pause without polling

Current `BeforeAttempt` can block at a safe boundary but cannot interrupt a
300-second sleep. Add one small internal notification, rather than polling that
callback or reusing the group's coalesced `changed` channel.

1. Add a trusted request callback such as `PauseWake func() <-chan struct{}`.
   It returns the current group-owned broadcast channel under the lifecycle mutex.
   It is not client/workflow data and is optional for standalone runner callers.
2. `groupExecution` creates an initially open pause-wakeup channel. When a new
   Pause is accepted, close it once under the same mutex that publishes the
   control operation and fresh `resume` gate. Duplicate actions do not close twice.
3. On confirmed Resume, replace it with a fresh open channel under that mutex,
   before releasing the existing resume gate. Do not grant continuation while
   Resume is pending or its checkpoint is unconfirmed.
4. `DispatchGroup` injects the callback. Extend `newGroup`'s existing external
   request guard to reject a caller-supplied callback, like its other trusted hooks.
5. With pending post-delay, the worker captures the wake channel **before** calling
   `BeforeAttempt`; this closes the check/register race. A closed old channel after
   Resume simply causes another loop pass and fresh capture, never a new attempt.
6. The wakeup leads back to `awaitBoundary` with the committed successor, previous
   completed attempt ID and sequence. Existing PauseGroup/ResumeGroup checkpoints
   remain authoritative; no synthetic RUNNING attempt is created for the wait.

Only the lifecycle owner closes/replaces these channels. Do not consume
`g.changed`: it is a coalesced notification for the control coordinator, not a
broadcast for all workers. Other workers keep their ordinary independent behavior.
No background goroutine or ticker per delay is needed.

## 7. Product parking, renewal and expiry

Reuse the existing `request.Park`, Product epoch ownership, controller and
continuation. Do not add another lease monitor, key service or delay-budget check.

- A user Pause, budget hold or hard-expiry park interrupts the pending delay and
  returns a graph-free continuation with the successful attempt still finished.
  The owner joins before inspecting it, committing group control or releasing
  the protected definition.
- Keep the absolute deadline across parking. If ordinary Resume or an existing
  permitted budget-hold continuation occurs before it, wait only the remainder;
  if later, continue only after the normal control/authorization checks.
- Awaiting time does not reserve a successor attempt, extend a lease or bypass
  its budget checks. Check next-node timeout eligibility after the delay; retain
  existing owner-level Resume/renewal preflight rules rather than redesigning them.
- Hard expiry may cancel an epoch context as well as close `Park`. With a pending
  delay and no accepted group cancellation, a closed park signal is a parked
  safe boundary, not a new command failure or automatic fatal Runtime error.
  Check park before treating epoch cancellation as an error, and recheck it if
  the context branch wins the select race.
  Apply this safe-boundary check again after an elapsed timer clears the deadline
  and before evaluating the next node, so simultaneous expiry/timer readiness
  cannot turn the just-completed wait into a fatal context error.
- Accepted Cancel/owner shutdown remains cancellation even if Park is also
  closed. Consult the existing trusted Control snapshot; never turn actual stop
  into a resumable parked worker. Recheck this authority before returning Parked.
- Record the deadline and result before any return. Do not clear outputs, repeat
  Finish, replay the successful handler or reapply a variable write on continuation.
- J14 fresh-session reload/resume remains unimplemented. Retaining the deadline
  prepares existing state correctly but does not expose that capability early.

This classification is scoped to a confirmed finished boundary, including the
transition from its pending post-delay into the next permission check.
Do not swallow arbitrary coordinator, storage, handler or epoch errors. If the
focused tests uncover an older unrelated retry/epoch defect, report it separately
before expanding production changes.

## 8. Observable state, persistence and privacy

| During the delay      | Observable meaning                                                                              |
| --------------------- | ----------------------------------------------------------------------------------------------- |
| Previous node attempt | Already SUCCEEDED, with its existing finished timestamp/output/event                            |
| Device/RunGroup       | RUNNING unless existing Pause/terminal lifecycle changes it                                     |
| `nextNodeId`          | Selected successor; it does not prove a successor attempt has begun                             |
| Successor history     | No new RUNNING row until the wait and permission gates finish                                   |
| SSE                   | Existing committed state/attempt events; no per-tick or delay-countdown event                   |
| SQLite                | Existing confirmed checkpoint only; no deadline record, extra write or new retention protection |

Pause/Resume/Cancel still produce their normal persisted lifecycle changes. A
single successful visit remains one attempt and its existing events; a 300-second
wait must not create a proportional number of records. T04 already protects the
latest attempt while it is the current checkpoint. Screenshot/artifact ownership
and T05 budgets are unchanged.

The same process retains Flow/Global variables and output maps. Process crash or
restart still marks unfinished execution INTERRUPTED and does not reconstruct a
timer or resume old runs. No workflow/keys/deadline is added to SQLite.

Use existing contextual error logging for actual failures. Do not log every wait,
timer tick or loop visit, and do not include protected node policy/IDs in customer
Product payloads. Publisher messages remain T20/T22/J13 work.

## 9. Performance and release scope

- Zero-delay hot path: no timer, pause-wakeup callback or extra
  goroutine/transaction. Preserve existing lifecycle fences without introducing
  global default pacing or a tap-rate limit.
- Positive-delay path: at most one active wait timer per running device; one
  pending scalar in its continuation. No per-visit retained deadline history.
- Use monotonic elapsed time and interruptible waits on both Linux and Windows.
  No platform-specific sleep/process command is necessary.
- Keep current admission/compiler payload and graph-size bounds. Validate before
  duration conversion; the bounded millisecond value cannot overflow duration.
- Set `internal/buildinfo.Version` and Makefile's default VERSION to 0.3.0 in
  implementation. Check `make run`, ordinary `go run` and built runtime-info paths.
  Existing demos deriving `buildinfo.Current().Version` need no second hardcoded
  version. Preserve intentionally injected older-version rejection tests.
- Historical T02/T11 reports and 0.2.0 loop-only fixture requirements are evidence,
  not executable defaults; do not rewrite their recorded version labels.
- Studio's build script/catalog target/bundled Runtime update belongs to T14's
  integration or an explicit build-copy request. No Studio source/binary edit is
  authorized by this Runtime task. No per-task version increase before T24.

Reuse T11's zero-delay controlled baseline if a regression is suspected. Do not
rerun the overnight matrix, weaken SQLite durability or redesign checkpoints for
this bounded wait alone; T23 owns combined feature performance acceptance.

## 10. Implementation slices and documentation handoff

Keep these slices reviewable within the one task:

1. **Contract/compiler:** models, strict decoders, common bound, local compiler,
   independent minimum-version gate and shared Backend parity fixture.
2. **Runner:** graph-free deadline, success ordering and synchronous wait helper.
   Leave the existing retry gap and attempt coordinator unchanged.
3. **Owner controls:** prompt Development pause broadcast, reused Product park/
   context classification, joined cleanup and focused race checks.
4. **Delivery:** 0.3.0 defaults, editable API example and implemented-contract/
   integration/status documentation with actual test evidence.

Update existing Runtime IR, execution-state and Studio integration contracts when
code is verified. Explain that attempts report actual execution, whereas
`nextNodeId` during a post-delay names future work. Do not invent a countdown API
or require Launcher to send another request field: Product pacing is embedded
inside the decrypted, admitted workflow.

Provide `examples/t13/compile-post-delay.json` and `examples/t13/README.md` during
implementation. Use ordinary validate/compile/start/snapshot/history/action APIs
and existing session-token guidance. A handler-only f-smoke run does not exercise
runner post-delay and must not be presented as acceptance for this feature.

## 11. Focused acceptance and verification

Agree implementation-time test additions before coding. Prefer five focused
groups in existing files/fixtures and `testing/synctest` for timing, avoiding long
real sleeps, new dependencies and an exhaustive duplicate suite.

| Group                       | Acceptance                                                                                                                                                                                                                                                                                                                                                                                                            |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A — Contract/parity/version | Consume all ten T12 fixture cases with exact IR or ordered diagnostics. Missing/0 default, boundaries, null/fraction/string rejection and raw IR numeric forms match Backend. Underclaimed minimum rejects; truthful 0.3.0 on an injected 0.2.0 validator rejects; zero-only loops/higher definition floors remain correct.                                                                                           |
| B — Runner timing/outcomes  | No earlier successor dispatch; fresh delay every loop visit; zero fast path; Delay duration is additive; Switch selected route waits; End does not wait. Retry gap stays unchanged, failure/error routing gets no post-delay, successful retry gets exactly one. Uncertain Finish never advances. Confirmed output/variable effects remain available before waiting.                                                  |
| C — Controls/multi-device   | Pause accepted mid-long-delay reaches PAUSED without waiting the remainder; Resume before/after deadline waits remainder/none without replay. Wake-before/select races and rapid control generations cannot leak or bypass the existing gate. Cancel, owner stop and two-device independent progress join cleanly with no new idle attempt.                                                                           |
| D — Product continuation    | Use existing Product fixtures for user Pause, budget hold/renewal, hard expiry and Cancel/owner loss during the delay. Preserve finished attempt/next position/deadline/output across permitted epochs, no graph in continuation and no new dispatch after expiry. Simultaneous closed Park/epoch context is not fatal; actual stop is never misclassified as resumable park. Do not implement J14 to test this seam. |
| E — API/storage/build       | Compile/start the editable example through actual API/checkpoint services. History gaps between visits reflect pacing, with existing event counts and no delay rows. Repeated loops remain bounded under existing retention. Runtime-info reports 0.3.0; normal old workflows still work. Linux build/vet and Windows amd64 agent/test cross-build pass; native evidence is recorded separately.                      |

Reuse existing runner continuation tests, lifecycle control tests, Product
owner/renewal tests and API fixtures. Add only missing cases within these groups.
Use a few virtual-time scenarios with explicit checkpoints/handler call counts;
do not assert a fragile exact wall-clock duration on loaded CI hosts.

Suggested scope after implementation:

```bash
go test ./internal/validation/editorgraph ./internal/validation/service ./internal/validation/runtimeir ./internal/execution/runner ./internal/services/executionlifecycle ./internal/services/productrun ./internal/api
# Use focused -run expressions for new wait/control tests under -race.
make fmt
make build
go vet ./internal/execution/runner ./internal/services/executionlifecycle ./internal/validation/...
git diff --check
```

Run relevant existing retry/variable/screenshot/control regressions. Complete
Windows cross-builds using current project commands; do not call them native
Windows acceptance. Do not send real Android commands or start an overnight run
as a side effect of ordinary tests; neither is needed for controlled wait correctness.

## 12. Manual API scenario and expected observations

The implementation example should use Start → Delay A → Delay B → End. Give both
Delay nodes `durationMs: 10` and `postDelayMs: 1000`. This tests real engine pacing
without sending an Android action. A READY selected device is still required by
the normal admission contract; use the existing device-refresh setup.

1. Start the 0.3.0 Runtime, obtain its current connection/token and check
   runtime-info. Validate and compile the example using the existing endpoints.
   Expect minimum 0.3.0, positive fields on A/B and no editor data in IR.
2. Start with a **new requestId** and current selected serial. Existing start is
   asynchronous; observe the returned IDs rather than waiting on that POST.
3. Follow `/events`, the group snapshot and selected device's attempt history.
   After A finishes, its row/event is SUCCEEDED and nextNodeId is B, but B has no
   begun attempt until the settling interval passes. End similarly starts after
   B's post-delay. Compare saved timestamps/order with scheduler tolerance; never
   require exactly 1000 ms as a maximum.
4. Change A's post-delay to 5000. Start a fresh run, Pause after A succeeds, and
   poll until PAUSED. Resume before the original deadline: only its remainder
   is waited. Repeat with a pause longer than five seconds: no new full delay on
   Resume. A's attempt ID stays the same and is not dispatched again.
5. Cancel during a delay. Expect normal CANCELLED settlement, preserved committed
   prior results and no successor attempt. Closing the owning app uses its normal
   shutdown flow and must not leave the wait running in the background.
6. Set delays to zero/remove them and start fresh runs. Observe no added pacing
   and no inserted fields in compiled IR. Invalid inputs reject before any run.
7. For a finite Switch loop, repeat a few visits and inspect increasing visit
   sequences and gaps. Configure post-delay on each of five Tap nodes only when
   a pause after **every** Tap is wanted; retain one explicit Delay for a batch pause.

The README must include exact API request examples, input editing, expected
responses and the session-token guide links for Linux/Windows. Product expiry/
renewal uses controlled fixtures or the existing protected manual guide; do not
invent fake production grants, log plaintext workflows or claim cloud acceptance.

## 13. Completion and deferred boundaries

T13 is complete when the contract/compiler/admission paths agree with T12, runner
and owner waits meet the five acceptance groups, 0.3.0 build paths are verified,
and the editable example plus existing contracts/guides/status are updated with
actual evidence. Report manual/native/real-device checks separately.

T14 still owns Studio UI and serialization. T15–T19 own resource-ID Read/Exists/
Wait; T20–T22 own publisher messages; T23 owns combined acceptance; J13/T24 own
safe customer message delivery. Dynamic delay bindings, global defaults, extra
states/events/countdown endpoints, persistent continuation and crash resume remain
outside this task.

## 14. Implementation and verification evidence — 2026-12-03

Implemented optional source policy, executable zero default/omission, strict raw
IR decoding, T12 compiler parity, independent minimum recomputation and a shared
node minimum-version calculation. The runner retains one graph-free deadline and
uses a synchronous cancellable wait. Development Pause uses an owner broadcast;
Product uses its existing park/epoch ownership. No attempt coordinator, migration,
checkpoint SQL, API shape, dependency, Backend or Studio source change was needed.

Delivered [editable compilation input](../../a2matex-runtime/examples/t13/compile-post-delay.json)
and [manual guide](../../a2matex-runtime/examples/t13/README.md). Existing Runtime
IR, execution-state and Studio integration documents describe the implemented
policy and the distinction between next position and an active attempt.

| Check                       | Recorded result                                                                                                                                                                                                                                                     |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Backend fixture provenance  | Vendored T12 `post-delay-parity.json` from Backend `7ef3e84`; SHA-256 `4cc63bd0fc84ff0fde8a3c6b2f475ba7e4e77074a43efeb6b142282fde72eed9` checked by the test                                                                                                        |
| Contract/parity             | Nine cases compare complete IR/diagnostics; the synthetic higher-definition case exercises the shared production minimum-version calculation directly, without adding a mutable catalog API. Raw IR bounds/null/numeric forms and old-build/underclaim checks pass. |
| Runner/control checks       | Virtual timing, repeated visits, End, retry/failure/uncertainty, before/after-deadline continuation, Pause wakeup and simultaneous park/context cancellation pass. Existing retry-gap regressions still pass.                                                       |
| Actual SQLite / two devices | Prompt Pause, Resume and Cancel preserve the completed rows; idle waits create no attempt and controls do not redispatch either member.                                                                                                                             |
| Product composition         | Real encrypted test packages, signed test leases, user Pause/renewal/Resume/Cancel and hard expiry during post-delay pass with controlled device handlers.                                                                                                          |
| API example                 | Actual compile/start/history path passes: four attempts, two one-second minimum settling gaps and exactly eight attempt-state events. No Android action was sent.                                                                                                   |
| Focused race checks         | Runner, lifecycle and Product post-delay/retry-control checks pass under `-race`.                                                                                                                                                                                   |
| Relevant regressions        | Editor Graph, compilation, IR, runner and lifecycle suites pass. Full API suite passes. Product suite passes when the independently reproduced existing protected-loop timing test below is excluded.                                                               |
| Build/vet                   | `make fmt`, `make build`, selected `go vet` and diff checks pass. Built Linux agent starts on an isolated store, authenticated runtime-info reports 0.3.0, and the test process exits cleanly.                                                                      |
| Windows                     | amd64 agent and runner test binary cross-build pass; not executed natively.                                                                                                                                                                                         |

### Existing open regression

`TestProtectedLoopRenewalPauseAndExpiry` intermittently fails while a zero-delay
loop reaches its authorization budget boundary, reporting
`run_device_workflow: execution control transition is not eligible` and failing
to reach PAUSED. It passed an isolated current-tree run, failed in the full run,
and also failed a repeated run from a clean `git archive HEAD` checkout without
T13 changes. No adjacent zero-delay authorization fix was made in this task.

The remaining Product regressions were verified using:

```bash
go test ./internal/api ./internal/services/productrun -skip '^TestProtectedLoopRenewalPauseAndExpiry$'
```

Do not describe the full Product regression gate as clean until that existing
race is resolved and rerun. Its reproduction is separate from passing T13
post-delay/expiry acceptance. GUI, real Android, native Windows and overnight
evidence remain separate; historical T11 measurements were not rerun or relabelled.
