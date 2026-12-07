# T08 — Repeated Runtime visits and live state

## Overview

T08 makes an admitted workflow follow a return edge and run its nodes again.
Before T08, validation and compilation understood controlled loops, but the
runner rejected an already visited node and a second output for the same node.
T08 removes those once-only assumptions while keeping durable attempt identity,
fresh outputs, cancellation and authorization on every attempt.

A loop remains ordinary graph execution: Start enters a Switch, its selected
branch runs the body, and the return edge reaches the Switch again. A changing
condition can select End. A literal true condition can repeat until the user
cancels or an existing lifecycle/authorization rule stops execution.

```mermaid
flowchart TD
    A[Admitted IR and prepared node/routes] --> G{Owner, control and authorization allow?}
    G -->|Pause or budget park| P[Preserve current RAM continuation]
    P -->|Resume or authorization permits| G
    G -->|Cancel, stop or expiry| X[Existing settlement and cleanup]
    G -->|Yes| B[Confirm begin checkpoint with fresh attempt ID]
    B -->|Unconfirmed| X
    B -->|Confirmed| I[Invalidate this node's old output]
    I --> V[Resolve inputs and invoke once through existing gates]
    V --> F[Confirm outcome, next position and events]
    F -->|Unconfirmed| X
    F -->|Terminal failure or cancellation| X
    F -->|Success| O[Publish current output]
    F -->|Retry or handled failure| N[Update next position and retry state]
    O --> N
    N -->|Another node or retry| G
    N -->|End or terminal failure| X
    D[T09 API demo and T11 overnight measurements] -. Later acceptance .-> A
```

**Status — 2026-11-30:** implemented and focused Linux acceptance verified.
Native Windows execution and real-device/manual Studio acceptance remain pending.
T03 supplies sequence-fenced identity, T04/T05 bounded storage, and T06/T07
controlled-cycle validation and the 0.2.0 requirement. This task implements
execution and raises the actual Runtime build to 0.2.0. Read with
[T01](t01_contracts_and_acceptance.md),
[T03](t03_repeated_visit_identity.md),
[T07](t07_runtime_loop_validation.md) and the
[assignment plan](../workflow_automation_improvements_plan.md).

## 1. Scope and observable outcome

| Concern             | T08 outcome                                                            | Preserved boundary                                                   |
| ------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Repetition          | Follow accepted return edges for any number of visits                  | Each cycle crosses Switch; no direct self-edge or return to Start    |
| Identity            | Fresh attempt UUID and increasing device sequence for every invocation | Retry number is local to a visit; no public visit ID                 |
| Node outputs        | At most one currently available snapshot per node                      | Confirmed success only; old output unavailable once a revisit begins |
| Variables           | Flow and Global values remain available across visits                  | Existing per-device/per-RunGroup RAM scopes and quotas               |
| Controls            | Pause/Resume, Cancel and owner shutdown apply throughout loops         | No background execution after owner shutdown; no crash resume        |
| Protected execution | Existing budget, lease and dispatch gates apply every time             | No per-iteration decrypt, lease request or new authorization API     |
| Delivery            | Normal build and runtime-info advertise 0.2.0 after acceptance         | No new node, IR format, endpoint or supportedNodes shape             |

No migration, dependency, new repository/service, loop handler, iteration limit,
automatic post-delay, Wait Variable, selector node, publisher message or Studio/
Launcher source change belongs here. T09 owns the complete manual API/demo
handoff; T10 Studio authoring; T11 performance/overnight acceptance. Current
Development and protected Product executions must use the same updated runner.

## 2. Existing implementation and exact change map

Paths are relative to `a2matex-runtime/`. Reuse these components; do not introduce
a parallel execution engine.

| Source                                                                              | Before T08                                                                                  | Required change                                                                                                                     |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `internal/execution/runner/runner.go`                                               | Rejects first attempt at a previously visited node; marks visits; carries sequence evidence | Remove visit-history guard and writes; preserve fresh UUIDs, sequence handoff, checks and iterative routing                         |
| `internal/execution/runner/state.go`                                                | `validContinuation` rejects visited targets; `publishOutput` rejects duplicate node output  | Permit valid return targets; replace current output snapshot after confirmed success                                                |
| `internal/execution/runner/continuation.go`                                         | Stores/clears `Visited` beside current position, outputs and retry deadline                 | Remove `Visited`; preserve current position, retry identity/deadline and owned value cleanup                                        |
| `internal/execution/attempts/coordinator.go`                                        | Resolves ordinary inputs before begin; confirms begin before dispatch                       | After confirmed begin, invalidate this node's output, then resolve inputs; preserve lazy Switch resolution and actual dispatch gate |
| `internal/services/checkpoint_begin.go`                                             | T03 checks expected sequence, active attempt, next node and retry predecessor               | Reuse unchanged; new visit after another node is already allowed                                                                    |
| `internal/services/checkpoint_finish.go`                                            | Confirms outcome/next position/events atomically                                            | Reuse unchanged; no per-iteration transaction or table                                                                              |
| `internal/execution/routing/router.go`                                              | Prepared immutable routing supports return edges and rejects direct self-edges              | Reuse; do not traverse/validate the entire graph per visit                                                                          |
| `internal/execution/bindings/resolver.go`                                           | Reads current outputs and scoped variables; clones resolved values                          | Reuse current missing/type failures; no previous-iteration fallback                                                                 |
| `internal/services/executionlifecycle/group.go`, `product.go`, `product_control.go` | Own worker controls, continuations and protected permissions                                | Preserve existing entry points; change only if focused acceptance exposes a loop-specific defect                                    |
| `internal/buildinfo/info.go`, `Makefile`                                            | Normal version 0.1.1                                                                        | Raise both defaults to 0.2.0 after execution acceptance                                                                             |
| `test_demo/g10-smoke/main.go`, `g12-smoke/main.go`, `h9-h11-smoke/main.go`          | Runnable harnesses inject 0.1.0                                                             | Use `buildinfo.Current().Version` for the running build; retain historical fixture requirements                                     |
| Existing runner/coordinator/API test files                                          | Include once-only rejection and T07 old-build assertions                                    | Replace obsolete assumptions; add only the focused acceptance groups below                                                          |

The input-order change is deliberate. Current source resolves ordinary bindings
before `BeginAttempt`; the accepted T01 lifecycle requires confirmed begin before
resolution. The implementation must move that block, rather than merely delete
the runner's visited checks and leave contradictory output timing.

## 3. Visit and retry identity

A **visit** starts when graph execution arrives at a node through an authored
edge. A **retry** repeats the current failed attempt under that node's existing
retry policy. They use the same checkpoint mechanism but different retry state.

| Step                   | Node   | attemptNumber | PreviousAttemptID     | Device sequence |
| ---------------------- | ------ | ------------: | --------------------- | --------------: |
| Body visit             | A      |             1 | Empty                 |              10 |
| Eligible retry         | A      |             2 | UUID from sequence 10 |              11 |
| Condition reevaluation | Switch |             1 | Empty                 |              12 |
| Body visit again       | A      |             1 | Empty                 |              13 |

Every row has a fresh attempt UUID. The sequence never resets on a return edge,
Pause/Resume, retry, pruning or authorization parking. Forward the last confirmed
sequence through `attempts.Request.ExpectedSequence`; do not derive it from
attempt count, node ID or the number of retained rows.

For a confirmed retry, require the existing same-node target, retryable failure,
policy number/delay and immediate predecessor guards. Increment the retry number
only for that decision. When following an ordinary success/error/Switch edge,
reset number to 1 and predecessor to empty, even if that target executed earlier.
A retry cannot be relabeled as a fresh visit to bypass MaxAttempts.

T03's begin guard intentionally allows attemptNumber 1 only if the latest attempt
belongs to a different node, or no prior attempt exists. Keep that rule: direct
self-edges are invalid, while a legitimate return crosses another node. Preserve
at-most-one active attempt, expected device status, expected next node and sequence
guards. A stale/duplicate request must not cause another invocation.

`validContinuation` must keep unknown-target, impossible outcome, stop-with-next
and invalid-retry rejection. Permit an earlier target; continue rejecting a
non-retry same-node transition and a return to Start. The coordinator's prepared
router remains authoritative for selecting an admitted edge. Do not replace
the old guard with another growing visited/visit-count collection.

## 4. One attempt, from permission to publication

Implement the following order in the existing runner/coordinator:

1. At the runner boundary, check context, accepted group cancellation, the
   existing `BeforeAttempt` control and protected `Permission`. If parked, return
   the current continuation without changing output, identity or sequence.
2. Honor a pending retry deadline using the existing cancellable wait. Generate
   the new UUID only for an attempt being proposed; run the existing `BeforeBegin`
   authorization gate before writing begin.
3. Confirm `BeginAttempt`, including its sequence acknowledgement. On an error,
   stale disposition or unknown commit, stop through the existing failure path;
   do not invalidate an output or invoke a handler speculatively.
4. **Immediately after confirmed begin**, remove `request.Node.ID` from
   `request.Values.CommittedOutputs`. The coordinator already receives the
   device-owned map, so a direct delete is sufficient. No new callback, mutex,
   output service, tombstone or durable output table is needed.
5. Resolve ordinary inputs through `Bindings.ResolveInputs` now. Switch still
   resolves its value/reached operands lazily through `ResolveInput`. Do not
   pre-resolve all Switch branches or retain resolved values for another visit.
6. Preserve the existing post-begin dispatch authorization gate (`BeforeInvoke`)
   and context/control checks before actual invocation. It must still fence an
   action if permission expires while binding resolution is in progress. A
   binding failure invokes no handler and uses the existing ordinary failure
   completion path; it remains a recorded begun attempt.
7. Invoke at most once, validate output, decide retry or routing and confirm
   `FinishAttempt`. Reuse screenshot settlement and Set Variable's existing
   checkpoint/publication authority. Do not add a third checkpoint.
8. Only a confirmed successful finish makes a new output snapshot available.
   Record the committed next position, sequence and retry state before another
   wait/park boundary. Then enter the next attempt boundary or settle terminally.

Keep the coordinator API's ownership comment accurate: the caller gives this
call exclusive access to its device-local output map; the coordinator may delete
the current node entry after begin. Other devices never share that map. No
global variable lock is held while resolving Android work or waiting for I/O.

Preserve the current invoker's timeout and safe-retry semantics. This task does
not redefine `timeoutMs`, make a possibly dispatched Tap retryable or replay an
uncertain command. Post-begin infrastructure/authorization errors retain the
existing `Began`/sequence evidence for owner settlement, without publishing a
proposed next position or automatically dispatching again.

## 5. Current output and variable semantics

| Boundary for node A                               | A's output available to bindings?                            |
| ------------------------------------------------- | ------------------------------------------------------------ |
| Previous visit succeeded; no new begin            | Yes, that confirmed snapshot                                 |
| Permission denied/parked or begin unconfirmed     | Previous confirmed snapshot remains; no new visit is claimed |
| New begin confirmed                               | No; previous snapshot is removed                             |
| Binding failure, active attempt or retry gap      | No                                                           |
| Finish unconfirmed                                | No; owner settles/stops through existing path                |
| Confirmed failure/timeout, including error branch | No                                                           |
| Confirmed success                                 | Yes, replacement snapshot from this attempt                  |

`publishOutput` must still decode a non-null object and reject malformed output.
Allow replacing the entry for the same node ID; do not merge old/new fields.
If a new snapshot omits a field, it must not inherit that field from the old
snapshot. The output validator and event-size limits remain unchanged. End has
no successor requiring its output; preserve its existing terminal handling.

Drop references to superseded snapshots so Go can reclaim them. Do not keep an
iteration history, append outputs to a slice, or clear bytes still owned by a
separate Flow/Global value. Existing binding resolution and variable assignment
own their copies. A retained screenshot artifact is governed by T05, independently
of whether its node's current output still contains that artifact ID.

Self NODE_OUTPUT reads remain invalid. Before any successful visit, a producer's
output is unavailable. Keep T07's first-use success-edge validation; an earlier
iteration must not be assumed when validating a graph. A publisher who wants to
retain an old value explicitly assigns it to a Flow/Global variable before
revisiting its producer. A failure must never silently return stale output.

Flow variables retain their values for this device execution; Global values
retain theirs for this RunGroup, including across Pause/Resume and authorization
parking. A later Switch visit reads the current value through the existing store.
Other devices can change a Global value between visits; no read/write transaction
covering the entire loop or Android command is introduced. Fresh runs start fresh
scopes, and process restart never restores these RAM values.

## 6. Continuation, controls and protected execution

Remove `Continuation.Visited`, its initialization/cleanup and runner references.
The continuation needs only its existing current position/result, expected
status, retry number/predecessor/deadline and current values. It remains owned
by one joined device worker, with no graph/runner pointer added.

Persist the next in-memory retry state immediately after a confirmed finish:
for retry, save the next retry number, predecessor UUID and absolute due time;
for an authored edge, reset retry identity. Do this before any return that can
park between attempts. Parking must not accidentally turn retry 2 into a new
visit at attemptNumber 1 or replay the last successful action.

Ordinary workers without an externally owned continuation keep the existing
behavior: complete the cancellable retry delay before the next user-Pause
boundary. Parkable owners retain the absolute deadline and wait its remainder
after resuming. Both paths save retry identity before waiting; Cancel still
interrupts either wait. Existing Pause/retry regressions pin this distinction.

| Situation                         | Required behavior                                                                                               |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| User Pause during active node     | Existing safe-boundary behavior: current attempt may finish; pause before the next dispatch                     |
| Resume after a repeated visit     | Continue from committed next node, current outputs/variables and correct retry state                            |
| Pause/park during retry delay     | Preserve absolute deadline and predecessor; on resume wait only remaining time, then retry with the next number |
| Cancel or owner shutdown          | Interrupt cancellable work, join existing owners, settle using current rules; no next loop action               |
| Product authorization budget park | Preserve graph-free continuation and existing package-session lifecycle; no synthetic failure or fresh run      |
| Lease expiry/renewal              | Existing controller and before-begin/before-dispatch checks govern each attempt, including Switch-only cycles   |
| Process crash/restart             | Existing recovery marks unfinished work INTERRUPTED; never continue the old loop                                |
| One device fails                  | Existing sibling-device isolation remains; no shared per-node output map                                        |

Keep the existing distinction between user Pause and authorization parking; do
not rewrite lifecycle state machines to enable loops. An active action is not
replayed because of a control request. Preserve the existing decrypt/graph-epoch
lifecycle: no **additional** reload/decrypt on a return edge. Existing protected
epoch release/reacquisition after parking still applies. No per-node network
renewal request is introduced.

## 7. Performance, storage and logs

- Prepare immutable node/routing maps once per existing execution/graph epoch.
  Each visit uses those indexes; do not compile, scan the graph or enumerate
  paths/cycles inside the execution loop.
- Use the existing iterative Run loop and selected-device workers. No recursive
  traversal, per-iteration goroutine, extra queue entry or arbitrary visit cap.
- RAM holds at most one output object per graph node, bounded by current output
  limits, plus current attempt/continuation and existing scoped-variable quotas.
  Retained RAM must depend on graph/devices/value sizes, not iteration count.
  Allocation churn is expected; it must not become retained history.
- Keep the two existing durable checkpoints and atomic event publication per
  attempt. T04 prunes eligible completed attempts using event retention; T05 owns
  artifact capacity. Do not add an independent 10,000-attempt cap, seven-day purge,
  per-node cleanup/VACUUM query or reduced SQLite durability.
  A forever workflow produces unlimited cumulative activity, but only the
  retained event/eligible-attempt window and budgeted artifacts remain. Existing
  run summaries remain user history. Preserve maintenance failure fencing rather
  than allow a failed cleanup loop to grow storage silently. Faster loops shorten
  the time covered by the recent-event window; they do not enlarge that window.
- Keep context/control/authorization checks for every attempt, including pure
  Switch cycles. Use existing cancellable I/O and Go scheduling. Add no mandatory
  sleep, artificial minimum Tap delay or scheduler subsystem to hide throughput.
- Release per-attempt resources/timers at their existing attempt boundary; never
  accumulate deferred cleanup until a forever Run returns. Release superseded
  output references and current attempt locals normally.
- Reuse contextual error logging and bounded journal/SSE behavior. Do not log
  every loop transition again or introduce permanent iteration log files. Preserve
  Development/Product privacy: no protected graph, binding values, raw outputs,
  device text or credentials in added logs.

T08 verifies bounded current-state cardinality and that cleanup can run alongside
real loop checkpoints. T11 owns measured throughput, DB/WAL/heap plateau and
overnight gates from T01. Passing a short T08 test is not evidence of all-night
gameplay performance or a universal devices-per-host capacity.

## 8. Focused acceptance and implementation order

Keep this reviewable. Reuse the existing runner, coordinator, SQLite, control
and authorization fixtures rather than adding a new harness or broad test matrix.
Discuss the new test scope before code implementation as required by AGENTS.md.

| Group                             | Minimum evidence and observable acceptance                                                                                                                                                                                                                                                                                                                                                        |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A — Repeated routing and identity | A controlled finite graph revisits its body more than MaxAttempts, then exits. All invocation UUIDs differ, sequence increases, ordinary visits use number 1; one safe retry uses number 2 and only its own predecessor. Repeat with at least 10,000 cheap controlled attempts to assert output-map cardinality stays bounded, without requiring 10,000 SQLite writes in the ordinary unit suite. |
| B — Output and begin boundaries   | Seed a confirmed output; denied/parked/unconfirmed begin retains it. Confirmed begin removes it before binding resolution/invocation. Success replaces the whole snapshot; failure/retry/unknown finish exposes no old snapshot. Preserve copied variable values.                                                                                                                                 |
| C — Real persistence and cleanup  | Run a short actual admitted Switch loop using real SQLite/checkpoint services, not a stub that bypasses T03. Observe repeated node IDs with new UUIDs/sequences/number 1, one run/device identity and one active attempt. Reuse T04's controllable maintenance setup to prune eligible history during repetition; newest checkpoint and next dispatch remain valid.                               |
| D — Controls and authorization    | Pause a repeating workflow at a known boundary, observe no further dispatch until Resume, then Cancel it. Cover retry continuation preservation using existing fixtures. Reuse authorization hooks to deny the next begin/dispatch after earlier visits and prove no handler call past the fence. Include a pure Switch cycle cancellation check.                                                 |
| E — Version/API regression        | Default runtime-info reports 0.2.0; compile/admit/start the existing T06 loop fixture through the real API/start stack. Cancel/observe settlement with no real device action. Retain an injected 0.1.1 admission test proving old-build rejection. Existing acyclic runs still succeed.                                                                                                           |

Controlled changing-output handlers must return values allowed by an installed
node's contract and be labeled test doubles. Do not add a production counter or
math node to manufacture a finite test. Test stale-output failure via coordinator/
RAM assertions; do not claim a graph that violates first-use validation is valid.
The API test can use the existing Delay/Switch fixture, registered handlers and
controlled device source, without issuing Android commands.

Suggested implementation sequence, within this task:

1. Update coordinator begin/invalidation/resolution ordering and output snapshot
   tests, retaining cancellation and authorization evidence.
2. Remove visited history and duplicate-output rejection; preserve transition
   and retry guards. Update obsolete once-only tests rather than delete guards
   for malformed transitions, including return to Start.
3. Verify short repeated execution through real checkpoints and existing
   continuation/control paths; reuse focused cleanup/authorization fixtures.
4. Update the actual version sources and smoke validators, replace T07's public
   default-build rejection test with 0.2.0 execution acceptance, and retain its
   injected old-build rejection coverage.
5. Run touched suites and existing relevant regressions once, focused race
   checks, formatting/build/vet and Windows cross-build. Expand only for a real
   failure or unresolved concern; no new benchmark or overnight run is needed here.

The main relevant suites are `internal/execution/runner`,
`internal/execution/attempts`, `internal/services/executionlifecycle`, checkpoint/
maintenance service tests, `internal/validation/runtimeir` and `internal/api`.
Keep command/output evidence and distinguish Linux verification, Windows
cross-build and native Windows execution. No live customer store or device is
needed for automated acceptance.

### 8.1 Recorded verification — 2026-11-30

All five focused acceptance groups pass on Linux:

- A controlled runner performs 10,000 body visits, a safe retry and finite exit,
  with fresh UUIDs/increasing sequences, reset visit retry numbers, current output
  replacement and bounded output-map cardinality.
- Coordinator boundary tests cover denied/unknown begin, binding/dispatch
  failures, retry and unknown finish; stale output never reappears after begin.
- An admitted finite loop runs six body visits through real SQLite checkpoints
  while pruning eligible history using a small test retention window. Newest
  checkpoint/identity survives. Begin/dispatch gates fence later work; a pure
  Switch cycle honors cancellation without a Delay or Android command.
- The HTTP test compiles/starts the shared loop fixture, observes repeated
  attempts, Pauses/Resumes/Cancels the same execution and checks runtime-info
  0.2.0. Injected old-build rejection remains covered by the existing IR tests.
- Relevant execution/services/API/repository/validation suites and focused race
  checks pass. `make fmt`, `make build`, `go vet ./...`, Windows amd64 cross-build,
  the three local smoke builds and whitespace checks pass.

The existing Pause/retry-gap regression caught and prevented a timing change;
ordinary workers still finish that gap before Pause settles. No checkpoint,
migration, dependency, public DTO or lifecycle service change was required.
The three `test_demo` smoke entrypoints remain Git-ignored local files.

These checks use disposable stores and controlled handlers. No real device,
manual Studio/Launcher session, native Windows execution, throughput benchmark
or overnight acceptance was performed. T09/T11 remain pending.

## 9. Release, manual observation and documentation handoff

Only after repeated execution acceptance, raise both `buildinfo.Version` and
Makefile's default VERSION to **0.2.0**. The controlled-loop minimum constant
already exists from T07 and stays unchanged. Runnable smoke validators use the
actual build version; historical captured requests/reports and graph-required
versions are not rewritten to 0.2.0 indiscriminately. No new feature flag or
version environment-variable scheme is needed.

For a quick manual check after implementation:

Use the existing [authentication guide](../components/a2matex-runtime/integration/local_authentication.md)
and [Studio monitoring/control guide](../components/a2matex-runtime/integration/studio_observability.md).
The existing routes are `POST /api/v1/runs`, `GET /api/v1/runs/{runGroupId}`,
`POST /api/v1/runs/{runGroupId}/actions` and
`GET /api/v1/device-executions/{deviceExecutionId}/attempts`; use their documented
request bodies and pagination. No new loop endpoint or polling contract is added.

1. Start the normal Runtime, authenticate as documented and confirm runtime-info
   reports 0.2.0. Use a controlled/test device for run admission.
2. Validate/compile the T06 base fixture: Start → Switch(IS_TRUE, literal true)
   → Delay → Switch, with Switch default → End. Expect VALID and minimum 0.2.0.
3. Start once with a fresh request ID. Observe the same run/device IDs and
   repeated Switch/Delay history entries with new UUIDs, increasing sequence and
   attemptNumber 1. Do not expect a new RunGroup on every return edge.
4. Pause: current work can finish, then new attempts stop. Resume: next attempts
   continue in the same execution. Cancel: terminal cancellation settles and
   sequence/dispatch stops. Inspect snapshot/history through the existing APIs.
5. For a finite manual graph, initialize a Flow flag to true, Switch on it, then
   let the body set it false before returning. The second Switch visit selects
   default → End and the same execution succeeds. This needs no arithmetic node.

T09 publishes the editable complete requests and broader manual observations;
T11 records performance/storage measurements. T08 must not mark those tasks done.
Studio return-edge authoring and Launcher UI changes remain assigned separately.

At code completion update this spec's evidence/status, the assignment board,
T07's temporary version/rejection notes, the Runtime IR execution rollout and
Studio compatibility guide. Client guides must describe verified behavior and
versions without requiring developers to understand task numbers. Preserve the
already approved Product package, lease and privacy contracts.

## 10. Definition of done and deferred work

T08 is complete when the five focused acceptance groups pass, cyclic execution
uses the existing durable attempt/control path, outputs cannot become stale on
revisit, current state stays bounded, normal builds honestly advertise 0.2.0 and
relevant documentation records verification limits. Existing acyclic workflows,
safe retries, artifacts, variables and multi-device isolation must remain intact.

Deferred: full API/game demo acceptance (T09), Studio connection rules (T10),
soak/performance sign-off (T11), post-delay, selector Read/Exists/Wait nodes,
publisher messages and Wait Variable. No automatic continuation after Runtime
restart, configurable iteration ceiling, RAM-only checkpoint mode or new
cross-device variable transaction is introduced.
