# T09 — Loop milestone acceptance and API demo

## Overview

T09 makes Runtime's loop support demonstrable through complete, editable requests
and observable acceptance results. T08 implemented repeated visits, current
outputs and lifecycle gates. This task supplies the examples and manual guide,
then verifies the remaining end-to-end combinations instead of rebuilding the
engine or duplicating every T08 test.

The tester compiles a graph, starts it once, watches the same execution revisit
its nodes, and checks that conditions and controls stop or resume the right work.
Recent history can expire while execution continues. Protected execution must
also obey authorization; a forever condition does not grant unlimited time.

```mermaid
flowchart TD
    F[Editable finite and forever examples] --> C[Validate and compile on Runtime 0.2.0]
    C -->|Invalid| D[Inspect diagnostics without dispatch]
    C -->|Valid| R[Start one run through existing API]
    R --> O[Observe snapshot, history and Development SSE]
    O --> N{Scenario}
    N -->|Condition becomes false| E[End and SUCCEEDED]
    N -->|Pause and Resume| P[Same execution and current RAM values]
    P --> O
    N -->|Cancel or owner stop| S[Settle and stop new actions]
    N -->|Protected authorization| A[Renewal permits progress; expiry fences dispatch]
    E --> Q[Record evidence and pending host checks]
    S --> Q
    A --> Q
    Q -. T10 later .-> U[Studio authoring acceptance]
    Q -. T11 later .-> B[Performance and overnight acceptance]
```

**Status — 2026-11-30:** examples/guide implemented and controlled Linux acceptance
verified. Actual Android repetition/stop acceptance is pending; T09 is not fully
accepted until that gate passes or is explicitly deferred by the user. Existing
T08 evidence is distinguished from new T09 checks below. Read [T01](t01_contracts_and_acceptance.md),
[T08](t08_repeated_runtime_visits.md) and the
[assignment plan](../workflow_automation_improvements_plan.md).

**Version policy:** deliver Runtime **0.2.0 throughout T09, T10 and T11**. Do not
bump the application version, loop minimum, IR format or node-definition minimum
just for examples, tests or corrections in this milestone. Capture commit/build
metadata with results because two tested builds may share version 0.2.0.

## 1. Responsibility and scope

| Surface               | T09 deliverable                                                                                             | Boundary                                             |
| --------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Examples              | Complete finite Tap, forever Tap and no-device-action forever Delay compilation requests                    | Existing nodes and graph/IR v1 only                  |
| Manual integration    | One ordered guide from startup/authentication to final observation                                          | Reuse existing process/auth guides; no new API       |
| Functional acceptance | Finite variable routing, controls, replay, isolation, protected authorization and retained-history behavior | Add only missing combined checks; reuse T08 evidence |
| Real device           | One available Android endpoint demonstrates repeated Tap and stop                                           | Logical device fixtures are not real-device proof    |
| Evidence              | Build/host, scenario, observed result, test command or manual steps, unresolved items                       | No performance or all-night reliability claim        |

This task normally adds examples, documentation and a few acceptance tests in
existing files. Production changes are limited to concrete defects exposed by
acceptance and require a focused explanation/approval before expanding scope.
No migration, dependency, new handler, loop API, scheduler, device ceiling,
automatic post-delay, selector/OCR node, publisher log feature or Wait Variable
belongs here. Studio/Launcher source is not edited by this Runtime task.

## 2. Reuse existing evidence and identify the gaps

Paths below are relative to `a2matex-runtime/`.

| Existing evidence/source                                                                          | Reuse without duplicating                                                                                    | Remaining T09 work                                                                                 |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| `internal/execution/runner/runner_test.go` — `TestRepeatedVisitsKeepBoundedStateAndRetryIdentity` | 10,000 controlled visits, current outputs, fresh UUIDs/sequences and visit/retry identity                    | Connect published examples to actual admission/routing; no second long unit workload               |
| `internal/execution/attempts/coordinator_test.go` — confirmed-begin invalidation tests            | Binding/dispatch failures, retry and unknown checkpoint output behavior                                      | Reference these results for stale-output guarantees; add only a missing combined failure case      |
| `internal/execution/runner/runner_integration_test.go`                                            | Real SQLite finite repetition, pruning during execution, begin/dispatch fencing and pure Switch cancellation | Verify source-compiled finite Flow flag and observable saved state                                 |
| `internal/api/start_test.go` — `TestLoopCompilationExecutionPauseResumeCancel`                    | Existing Delay/Switch API loop and controls on Runtime 0.2.0                                                 | Published examples, finite result/replay and two logical members                                   |
| `internal/services/productrun/service_test.go`, `renewal_test.go`                                 | Real package/lease validation, protected lifecycle, signed renewal and expiry fixtures                       | Combine a valid cyclic workflow with renewal/budget hold/expiry through the existing Product owner |
| `internal/services/executionlifecycle` and `internal/supervisor/execution_shutdown_test.go`       | Shutdown, owner settlement, sibling isolation and recovery fixtures                                          | Exercise a repeating workflow rather than infer loop behavior from an acyclic run                  |
| `internal/repositories/execution_attempt_retention_test.go` and T04/T05 checks                    | History-gap, checkpoint protection and artifact budget semantics                                             | Show how a loop tester distinguishes retained history from total visits                            |

Do not rerun an entire platform matrix to reproduce already established evidence.
Run touched suites and relevant regressions once; broaden for an actual failure.
New tests require the existing repository test-scope approval at implementation
time. Creating this spec does not authorize live device commands or change code.

## 3. Files to deliver during T09 implementation

These artifacts are now implemented. Start with the
[manual guide](../components/a2matex-runtime/integration/workflow_loop_manual_test.md)
or [examples README](../../a2matex-runtime/examples/t09/README.md).

| Location                                                                           | Required content                                                                                                                       |
| ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `a2matex-runtime/examples/t09/compile-finite-tap.json`                             | Complete `{editorGraph,inputSchema}` request for the finite Flow-flag case                                                             |
| `a2matex-runtime/examples/t09/compile-forever-tap.json`                            | Complete request for literal-true Switch → Tap → explicit Delay → Switch, default → End                                                |
| `a2matex-runtime/examples/t09/compile-forever-delay.json`                          | Complete request for literal-true Switch → Delay → Switch, default → End; useful without Android side effects                          |
| `a2matex-runtime/examples/t09/run-request.template.json`                           | Clearly labeled request template: requestId, runtimeIr and devices with per-device inputs; instructions identify each replacement      |
| `a2matex-runtime/examples/t09/README.md`                                           | Short entry point: choose an example, edit inputs, link to the one manual guide and explain the version/host limits                    |
| `a2matex-plan/components/a2matex-runtime/integration/workflow_loop_manual_test.md` | API inventory first, then ordered setup/tests, expected JSON fields, read-only SQLite checks, troubleshooting and acceptance checklist |
| This spec and the assignment plan                                                  | Recorded acceptance summary and explicit pending checks                                                                                |

Use stable UUIDs for every authored node and edge in the examples, and UUID rule
IDs. Human-friendly names belong in `editor` metadata. Label nodes consistently
between diagrams, expected traces and SQL observations. Keep complete JSON valid
without comments. Do not hand-author a large compiled IR in the guide or require
Postman scripts; the tester can paste the returned `runtimeIr` object directly.
Use STOP and the existing single-attempt policy in the base examples so expected
traces are deterministic. Safe retries/error branches use controlled acceptance
fixtures rather than deliberately ambiguous Android actions.

The run template may use explicit replacement strings and an empty IR object,
but must be named/labeled as a template, not a valid ready-to-submit request.
No real tokens, account identifiers, package keys, personal device serials or
machine-specific absolute paths are checked in. Use the selected serial and
active Runtime connection data obtained during setup.

### 3.1 Finite example

Use only current production nodes:

`Start → Set Variable(FLOW continue_run=WORKFLOW_INPUT continueRun) → Switch(IS_TRUE on FLOW continue_run)`

Its rule branch is `Tap → Set Variable(FLOW continue_run=false) → Switch`;
its default branch is `End`. Initialize from the required boolean input continueRun
and clear with literal false. The normal finite test supplies continueRun=true;
false deliberately skips the body and exits after four visits.
The two setters are distinct authored nodes; the Switch is revisited.

Tap uses `config.targetMode: SCREEN_PERCENT` with integer [0,100] LITERAL
`xPercent`/`yPercent` bindings, edited in the graph before compilation. Backend
and Runtime targeting contracts deliberately allow literals only. The original
T09 draft's WORKFLOW_INPUT coordinates were invalid; this correction preserves
those production contracts without expanding targeting scope. Run inputs contain
only `{"continueRun":true}` for this example.

Expected successful trace, using readable names:

`Start, initialize_flag, Switch, Tap, clear_flag, Switch, End`.

There are six authored nodes and seven successful visits on one device. Every
attemptNumber is 1; Switch has two different attempt IDs. This demonstrates
conditional exit and Flow scope without introducing an increment/math node.
It does not claim multiple body repetitions; the forever cases and existing
controlled changing-output fixture establish repetition beyond one body visit.

### 3.2 Forever examples

Tap example: `Start → Switch(IS_TRUE, literal true) → Tap → Delay → Switch`,
with Switch default → End. Reuse the same literal Tap coordinates, with required
integer `iterationDelayMs` in [0,300000] bound to Delay's `durationMs`.

The manual guide recommends a clearly stated, editable example value such as
500 ms for easy observation. Zero is allowed. This is an explicit publisher
Delay node, not a mandatory engine delay or the later post-delay feature.

Zero removes the sleep but still executes and records the Delay node. For an
unpaced Tap/Switch variant, explain how to remove that authored Delay and connect
Tap's success edge directly to Switch; remove the now-unused delay input from
the example schema/request as well. Use the unpaced variant for applicable T11
measurements rather than describe the paced demo's throughput as an engine limit.

Delay-only example: `Start → Switch(IS_TRUE, literal true) → Delay → Switch`,
with default → End and only `iterationDelayMs` in the input schema. It still
uses normal run admission and therefore needs a READY selected device in the
actual public API. Automated acceptance can supply a controlled device source;
do not invent an HTTP readiness bypass or promise public runs without a device.

Both compile to minimumRuntimeVersion 0.2.0. Default → End remains structurally
required even though the chosen literal keeps taking the rule branch. No node
limit, attempt-count threshold or retry limit is used as a loop exit condition.

## 4. Existing API inventory and request rules

The manual guide must begin with this inventory, followed by the walkthrough.
`{apiBaseUrl}` comes from the current authenticated connection and already
includes `/api/v1`; do not append that prefix twice.

| Method and suffix                                                               | Purpose                                                             | Expected observation                                                                                                 |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| GET `/runtime-info`                                                             | Confirm the actual active build                                     | runtimeVersion 0.2.0 and expected handlers; record available build metadata separately                               |
| POST `/devices/refresh`, GET `/devices`                                         | Refresh/read selected device readiness                              | Real exact adbSerial and readiness; living emulator alone does not imply READY                                       |
| POST `/workflow-validation`                                                     | Send `{editorGraph}`                                                | HTTP 200 with VALID/INVALID content result; invalid content does not execute                                         |
| POST `/workflow-compilation`                                                    | Send `{editorGraph,inputSchema}`                                    | VALID result plus complete runtimeIr with minimum 0.2.0; invalid compilation has no usable IR                        |
| POST `/runs`                                                                    | Start `{requestId,runtimeIr,devices:[{adbSerial,inputs}]}`          | 201 for a newly admitted run; 200 for identical request replay; response is a snapshot, not a held execution request |
| GET `/runs/{runGroupId}`                                                        | Observe committed state at any time                                 | Same group/member IDs, current statuses/nextNodeId, summary and cursor                                               |
| POST `/runs/{runGroupId}/actions`                                               | Send exactly `{action:"PAUSE"}`, `RESUME` or `CANCEL` as valid JSON | 202 means accepted, 200 means already at the requested target; a pending conflict can be 409 with snapshot           |
| GET `/device-executions/{deviceExecutionId}/attempts?afterSequence=0&limit=100` | Read ascending device attempt history                               | New attempt UUIDs/sequences, repeated nodeId, attemptNumber and retention fields                                     |
| GET `/events`                                                                   | Optional Development SSE observation                                | Authenticated event stream with required Accept header; client filters this run's events                             |

Ordinary JSON writes use `Content-Type: application/json`; every endpoint uses
the active local bearer token. Query/body validation and auth errors retain
existing behavior. The endpoint examples in the actual manual guide must be
valid JSON, not the abbreviated table notation above.

For SSE send exactly `Accept: text/event-stream`, no body and no query string.
To observe events after a snapshot, use its cursor as `Last-Event-ID`; reconnect
with the highest delivered SSE event ID. Do not send runGroupId or cursor query
parameters. The stream is global Development output, so filter by runGroupId
client-side. Event cursors are not device attempt sequences; never substitute
one for the other. Preserve decimal cursor strings without lossy conversion.

An expired replay cursor gives 410 before streaming begins, or disconnects an
already-started stream according to its existing behavior. Reload a snapshot
and resume from its cursor. A snapshot is readable before completion. The
original POST response may already be terminal for a short workflow; that is
valid and does not mean the POST waited for completion.

## 5. Manual guide sequence and observable acceptance

The guide must work for an onboarded developer without knowledge of T task
numbers. Use startup → Delay-only controls → finite Tap/replay → forever Tap → optional
SSE/SQLite observation as the guide order. The cases below define the required
content. Describe verified behavior, not our plan.

### 5.1 Prepare the environment

Reuse the existing [local authentication guide](../components/a2matex-runtime/integration/local_authentication.md),
[managed Runtime guide](../components/a2matex-runtime/integration/managed_runtime.md)
and [Studio monitoring/control guide](../components/a2matex-runtime/integration/studio_observability.md).

1. Link to the existing Linux/Windows local authentication and managed-process
   guides. Explain standalone versus app-owned startup and reuse their credential
   instructions; do not create a second token-generation procedure.
2. Confirm active runtime-info 0.2.0. Record executable/build identity and host.
   Restart or replace an old copied binary before testing; source changes alone
   do not update the binary already owned by Studio.
3. Configure the correct platform's ADB executable, connect/authorize the test
   device, refresh devices, and copy its exact READY adbSerial. Recommend the
   Delay-only example first. No Android Studio installation is required.
4. Explain the example files and which inputs to edit. For Tap, have the tester
   choose a visible, repeatable point in their own test app and record orientation
   and screen dimensions. A successful Tap dispatch is not proof of a game's
   resulting score, rendered state or accessibility-resource support.
5. Locate the active execution SQLite file using the configured store/startup
   information. Use an isolated test store for automated failure/pruning tests.
   Manual observation uses read-only queries, never deleting rows from the user's
   live store or manufacturing statuses directly in SQLite.

### 5.2 Finite example and replay

1. Validate, then compile the finite file. Copy only the returned runtimeIr object
   into the template. Supply the boolean condition input and a fresh UUID
   requestId. Document this paste explicitly; no Postman environment script is needed.
2. Submit once and retain runGroupId/deviceExecutionId from the response. Poll
   GET `/runs/{id}` until terminal and inspect attempt history.
3. Expect the seven-visit trace above, SUCCEEDED group/device, nextNodeId null and
   no terminal error. The same Switch nodeId appears twice with fresh IDs and
   larger sequences, both at attemptNumber 1.
4. Replay the identical request after completion. Expect 200 and the same run/
   member identities, without a new group or dispatch. Testing replay after
   terminal settlement avoids confusing the original live loop's own progress
   with replay-induced execution. Use a new requestId for a new run.
5. Repeat as a fresh run. Its Flow state starts fresh. Never rely on a prior run's
   continue_run value or continue a terminal run using Resume.

### 5.3 Observe forever execution and controls

1. Start the Delay-only example, then the Tap example separately with fresh IDs.
   Only start the next scenario once the previous run is terminal; the current
   Runtime admits one active group, which may contain multiple devices.
2. Observe repeated Switch/body nodes with increasing device sequences and new
   UUIDs. Ordinary visits keep attemptNumber 1 and retain the same execution IDs.
3. Request PAUSE. A 202 snapshot can still show RUNNING/current work. Wait for a
   settled PAUSED snapshot and an acknowledged action boundary before RESUME.
   At that point no new body dispatch occurs. Do not demand mid-Tap rollback.
4. Resume. Expect further attempts in the same group/device with preserved RAM
   state; no restart at Start and no repeated already-committed action.
5. Cancel. Wait for terminal CANCELLED and no further dispatch or increasing
   latest attempt sequence. Cleanup may still remove older retained rows.
   An action already permitted before the fence may settle; no later work is
   dispatched. Repeating Cancel after settlement must not create another run.
6. Repeat with intentional Runtime shutdown using its supported owner/standalone
   flow. Observe process exit and persisted settlement after reopening; the old
   loop must not restart. Standalone Ctrl+C checks intentional shutdown, while
   owner-loss evidence comes from an actual managed-parent scenario.

The guide must include expected response fields, screenshots/visible device
observations to collect and clear pass/fail conditions for each numbered case.
Do not infer completion solely from HTTP 201, successful command dispatch or an
SSE connection being open.

### 5.4 Read-only SQLite observations

Provide short DataGrip-friendly queries, with a runGroupId parameter, for:

- `run_groups`: id, request_id, status, timestamps; one row for this admission.
- `device_executions`: member IDs, adb_serial, status and next_node_id, filtered
  by run_group_id. Members are not recreated on return edges.
- `node_attempts`: join members and order by admission_ordinal/sequence; display
  attempt ID, node ID, sequence, attempt_number and status. Repeated node IDs
  are expected; UUID and per-device sequence must remain unique.
- The latest attempts and final snapshot before/after controls, without changing
  checkpoint tables or exposing Product plaintext as a client debugging contract.

Attempt history counts are retained rows, not lifetime totals. `historyTruncated`
and `firstRetainedSequence` explain missing ranges; latest checkpoints must remain
valid, and sequence must not reset after pruning. Pagination uses the returned
nextAfterSequence, independently of SSE cursors. Do not expect the finite example's
entire trace to remain forever after later workloads/pruning.

## 6. Focused automated acceptance

Use a few combined scenarios and existing fixtures. Update existing tests where
practical; do not create a new test framework or reimplement signed-package
preparation. Record exactly which T08 checks are reused versus newly exercised.

| Group                            | Focused scenario                                                                                                                                             | Acceptance                                                                                                                                                                                                                                     |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A — Published source and replay  | Load the checked-in finite/forever example files through real validation/compilation/admission; run finite case with actual Set Variable and Switch handlers | Finite trace and statuses match; both forever files compile with 0.2.0; terminal replay returns the same identities and causes no dispatch                                                                                                     |
| B — Two logical members          | Use existing multi-device fixtures; synchronize one member so the other can finish/change its Flow flag first; reuse existing different-input pairing checks | Same variable name remains per-device; current output maps do not leak; one member's ordinary failure does not stop or overwrite its sibling; later group Cancel preserves already-terminal members                                            |
| C — Protected repeated execution | Put a loop into the existing test package before hashes/encryption/signing; exercise real Product owner, lease controller and renewal installation           | Repeated attempts obey the same before-begin/before-dispatch fence; valid higher-sequence renewal preserves execution identity/progress; insufficient budget parks; expiry stops new dispatch and exposes the current safe authorization state |
| D — Stop and recent history      | Reuse managed-agent/shutdown and retention fixtures with an actual repeating graph                                                                           | Intentional stop/owner loss joins workers; a forced crash reopens as INTERRUPTED without auto-resume; expired history is explicit and current sequence ownership survives cleanup                                                              |

Group A/B can share existing API fixtures. Group C should extend the existing
Product test scenario rather than require live Backend accounts or a newly
downloaded package. Synthetic authorization must still pass real trust, signature,
binding and timing checks. Build the loop workflow before calculating package/
IR hashes; never mutate authenticated IR afterward or bypass its 0.2.0 minimum.

Cover renewal while the loop is making progress and expiry after earlier visits,
not just an initially blocked acyclic graph. A user-paused run must not resume
automatically merely because a renewal is installed. Existing protected epoch
release/reacquisition may occur on a budget hold; no additional decrypt per return
edge or new run ID is allowed. Do not try to revive a terminal/cancelled run with
a late renewal.

Use Product snapshots/current authorization projection and owner/controller
observations for protected results. Generic Development `/events` does not
expose Product events or protected node logs. This task does not implement J13
Product SSE or promise that delivery as part of the loop demo. Reuse the existing
protected-execution guide for cloud preparation if a manual Product check is
available; keep that separate from the required synthetic authorization check.

Safe retry, stale-output and invalid topology cases reuse T06–T08 coverage. Never
make an ambiguous Tap failure retryable to obtain a convenient test. An invalid
first-use NODE_OUTPUT graph stays invalid; inspect stale-output suppression via
the existing coordinator/runner fixtures instead of weakening validation.

## 7. Negative cases and limits

| Case                                                       | What the guide/test must establish                                                                    |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Action-only cycle, Switch self-edge or incoming Start edge | Deterministic existing validation errors; no run or dispatch                                          |
| Forged lower cyclic IR minimum / older runtime             | Existing minimum/build compatibility rejection, even if graph compilation was VALID                   |
| Device unavailable or unauthorized                         | Existing refresh/admission error; no false successful empty execution                                 |
| Request replay versus a new request                        | Same identity for replay; fresh group/scopes for new admission after old run is terminal              |
| Action submitted while another action is pending           | Existing 409/current snapshot behavior; wait for settlement rather than blind resend                  |
| History or SSE replay expires                              | Explicit history gap/410 or stream reset path; fetch snapshot and continue observation, not execution |
| Command/lease/owner stop during repetition                 | Existing safe settlement/fence; no speculative replay, hidden restart or background worker            |

Do not add arbitrary iteration limits, change retention constants, or lower SQLite
durability to make acceptance easy. Short controlled pruning can use existing
temporary-store fixtures with a small test retention window; production keeps
the current 10,000-event policy and T04/T05 ownership. Screenshots are not required
in the Tap/Delay examples and do not introduce an artifact per loop lap.

## 8. Implementation order, evidence and completion

1. Create the complete example files and compile-check them with the current
   catalog. Preserve Runtime/default/minimum version 0.2.0 through T11.
2. Add the ordered manual guide and link it from the examples README and existing
   Studio integration guide. Use existing Linux/Windows auth/process instructions.
3. Add only the missing focused acceptance combinations above after agreeing on
   test scope. Run touched suites/relevant regressions; fix demonstrated defects
   within an approved bounded scope. Use disposable stores and controlled devices.
4. Run one actual Android Tap repetition/control scenario when a test endpoint and
   permission are available. Provide the editable guide for the user to perform
   it if live execution is unavailable; mark it pending instead of manufacturing
   evidence from controlled handlers or a game screenshot.
5. Record results here, update the assignment board, and hand T10/T11 the same
   0.2.0 examples and build identity. No application version bump is performed.

Record each acceptance scenario with build/commit, OS, device kind/serial alias,
example/input choice, command or manual procedure, expected result, actual result,
evidence location and limitations. Redact tokens, private keys and protected
payloads; avoid writing an unbounded event dump. Tables can summarize successful
checks, with detailed traces only for failures or review-critical boundaries.

Track these separately: example/guide readiness, controlled functional acceptance,
actual Android acceptance, managed-owner acceptance, native Windows execution,
Studio authoring, live cloud Product integration and performance/overnight checks.
Neither a Windows cross-build nor two logical fixtures proves native Windows or
two physical-device behavior.

### Recorded evidence — 2026-11-30

| Scope                     | Result                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Published examples        | All three JSON files pass real Runtime validation/compilation with cyclic minimum 0.2.0. Finite true/false routes match seven/four attempts; terminal replay dispatches nothing and a fresh request starts fresh work.                                                                                                                                                                    |
| Logical-device isolation  | The existing API fixtures run two controlled Tap members. A test-only extra Switch rereads member 1's Flow flag after member 0 clears its own; both follow their own state. Ordinary failure stays isolated, and late Cancel does not overwrite settled sibling outcomes.                                                                                                                 |
| Protected loop            | Existing encrypted-package/signing helpers build the cyclic IR before binding its hashes and manifest minimum. After earlier visits, budget parking is released by signed renewal; a later renewal preserves user Pause. Expiry settles as EXPIRED and prevents further dispatch/Resume. Temporary snapshot unavailability during EXPIRING is awaited, not treated as a terminal failure. |
| Managed owner/recovery    | The existing supervisor child-process fixture now performs two completed body visits and blocks in the third. Intentional shutdown, owner loss, invalid owner frame and forced process kill preserve committed work; recovery settles unfinished work without restarting it. This is a managed-parent test executable, not Studio/Launcher UI integration.                                |
| Reused T08/storage checks | Relevant runner/coordinator/repository regressions retain coverage of safe retry, stale output, pruning, current checkpoints and explicit history gaps. No second long baseline or performance claim is added.                                                                                                                                                                            |

New/updated focused scenarios are `TestLoopExamplesFiniteReplayAndDeviceIsolation`,
`TestProtectedLoopRenewalPauseAndExpiry`, and
`TestManagedProcessCancellationAndOwnerLoss`, in the existing API/Product/
supervisor test files. Related API, Product, supervisor, runner, coordinator and
repository suites pass; focused race checks, formatting/build/vet and Windows
amd64 cross-build pass. Markdown formatting/references and diff whitespace checks
also pass. Runtime stays at 0.2.0.

No production-engine change, dependency, migration, live database operation or
Android command was needed. Tap handlers and device discovery are controlled
fixtures. Actual Android, native Windows, Studio UI, live cloud Product and
overnight/performance acceptance remain unverified. The manual guide is the
handoff for actual Android acceptance; this implementation does not mark it done.

**T09 completion:** examples and ordered guide are usable, the focused functional
groups pass using real admission/checkpoint/control paths, and an actual available
Android repetition/stop demonstration is recorded. If a real endpoint is absent,
report artifacts/controlled checks ready with real-device acceptance pending;
only an explicit user deferral changes that delivery gate. Managed-owner evidence
can use the existing built-agent parent fixture without Studio integration.

Native Windows and Studio acceptance remain separately pending until executed;
T10 owns the Studio work. T11 owns throughput, API latency, RAM/DB/WAL plateau and
overnight acceptance. Completing T09 does not claim those results or start later
post-delay/selector/message work. Runtime remains **0.2.0 through T11**.
