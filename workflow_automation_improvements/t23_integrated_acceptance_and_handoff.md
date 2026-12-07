# T23 — Integrated acceptance, measurements and handoff

## Overview

T23 verifies that the delivered automation improvements work together in one
workflow and remain bounded during repeated execution. A publisher connects Tap,
post-delay, element checks, Read Text, variables, Switch routing and Run messages;
Studio compiles and starts the graph, observes the committed results, and controls
the same run. Separate measurements check the cost of those features and cleanup.

This phase primarily adds acceptance fixtures, editable examples, measurement
coverage and evidence. It reuses the implemented engine, handlers, SQLite store,
maintenance and SSE. It does not introduce another execution mechanism. If
acceptance exposes a production defect, isolate it and propose a small fix before
expanding implementation scope.

```mermaid
flowchart TD
    P[Publisher authors combined graph in Studio] --> C[Existing Backend and Runtime compilation contracts]
    C --> R[Existing local run admission and engine]
    R --> A[Controlled adapter or explicitly selected Android device]
    R --> S[SQLite outcomes, messages and bounded retention]
    S --> E[Existing Development SSE and snapshot APIs]
    E --> U[Studio steps, Run messages and controls]
    U -->|Pause, Resume or Cancel| R
    A --> Q[Functional and performance evidence]
    S --> Q
    E --> Q
    Q --> G{Required evidence accepted?}
    G -->|Failure or missing evidence| F[Record failure or Pending and agree the next action]
    G -->|Required gates accepted| J[Resume prepared J13 implementation]
    J -. Safe Product streaming implemented later .-> L[T24 Launcher integration]
```

**Status:** implementation delivered; controlled checks and measurements are
recorded in section 15. Full host/sustained acceptance remains separate — 2026-12-06.
Tooling completion does not close outstanding T11 or native-host gates.
**Owners:** Runtime/QA owns the controlled harness and report; Studio, Backend
and host testers own their respective integration evidence.
**Prerequisites:** implemented T10–T22, with the exact build and catalog recorded.
T11 sustained/real-host evidence is still open, not implicitly waived.
**Release:** Runtime **0.3.0** through T24; Editor Graph schemaVersion and Runtime
IR formatVersion remain **1**.

The user reported that configured messages appeared in Studio on 2026-12-06.
This is useful manual delivery evidence. It is not a recorded combined-workflow,
reconnect, native-Windows, independent-device or sustained-storage acceptance run.

## 1. Scope, outputs and exclusions

| Deliverable | Required result |
| --- | --- |
| Combined functional acceptance | The real compiler, HTTP admission, runner, checkpoints and Development SSE execute the same accepted graph; no simulated finished state or fabricated publisher event |
| Editable examples | A conditional loop, a separately selected forever variant and a run template, with readable setup and expected observations |
| Focused tests | Four acceptance groups in section 7, reusing the existing API, runner, storage and Product fixtures |
| Measurement extension | An opt-in integrated profile of the existing T11 short/soak harness; original core workload remains comparable |
| Evidence | Named build/host/workload, pass/fail/pending decisions, measurements and known limitations; partial failures are retained |
| Handoff | Existing client guides reflect actual supported behavior; J13 has an explicit verified starting point and T24 remains correctly ordered |

Do not add a production API, migration, dependency, node definition, device
ceiling, loop limiter, new variable persistence or diagnostic logging per visit.
Wait Variable, Utility Log execution and T25–T37 Find Element/dynamic-targeting
work remain deferred. Production settings stay in the selected YAML; opt-in test
environment variables are test-harness controls, not application configuration.

Estimated active implementation/review effort remains roughly **2–3 hours**, subject
to actual gaps. This excludes the separately selected measurement duration,
8–12 steady hours plus warm-up, native-host setup, real-device work and any newly
approved production fix. Do not promise all those gates in one short session.

## 2. Inspected starting point and minimum changes

Source paths in this table are relative to `a2matex-runtime/` unless identified
as Studio or Backend. Recheck signatures before implementation.

| Existing seam | Current evidence or limitation | T23 change |
| --- | --- | --- |
| `examples/t09/`, `examples/t17/`, `examples/t18/`, `examples/t22/` | Separate loop, query, output-binding and message examples exist | Reuse their supported contracts in one graph; do not invent an expression/counter node |
| `internal/api/events_integration_test.go` and proposed `internal/api/automation_acceptance_test.go` | Actual HTTP tests cover frozen startup, publisher replay and repeated loop messages | Add one combined acceptance entry point using the same real HTTP/SQLite fixtures |
| `internal/execution/runner/read_text_integration_test.go`, `check_element_integration_test.go`, `continuation_test.go` | Committed output, Switch routing and post-delay controls have focused tests | Reuse these assertions/fixtures; add only missing cross-feature assertions |
| `internal/api/loop_performance_fixture_test.go` | T11 registers Start, End, Switch, Tap and Screenshot; its fake device lacks element-query behavior | Add trusted integrated fixture options, real Read Text/Check Element/Set Variable registrations and a bounded per-device query script |
| `internal/api/loop_performance_test.go` | Existing short, soak and explicit Android modes use the core graph | Keep their default semantics; add the integrated profile described in section 8 |
| `internal/api/loop_performance_metrics_test.go` | Existing distributions, SQL/file samples and retained report format are bounded | Reuse them; add only the profile/message/capture fields needed to interpret new samples |
| Existing retention, artifact, checkpoint and Product tests | Fault injection, pinned downloads, crypto execution and privacy filters already exist | Reuse representative acceptance evidence rather than replicate every unit-level case |
| Studio `electron/main/runtime/` and Run-panel integration | T21 consumes the existing five-type Development stream and retains 100 messages | Perform the installed-binary walkthrough; no Studio source edit is a prerequisite |
| Prepared `j13_authorization_state_signals.md` | Safe Product read/SSE is specified; some starting-point prose predates T22 implementation | Verify the actual five-type schema and produce the correction/handoff checklist in section 12 |

The T22 runner benchmark used short acyclic runs, not a single long-running
combined graph. The existing T11 pass predates the integrated query/message
profile. Neither result alone accepts this phase.

## 3. Shared combined graph

### 3.1 Flow and controlled behavior

```mermaid
flowchart LR
    S[Start] --> T[Tap with 100 ms post-delay]
    T --> C[Check Element]
    C --> P{Switch: exists is true}
    P -->|True| R[Read Text]
    R --> V[Set Flow latestText from Read output]
    V --> X{Switch: latestText equals finishText}
    X -->|Match| E[End]
    X -->|Default| T
    P -->|Default| M[Set Flow missing to true]
    M --> E
```

Use two Switch nodes and the existing permitted cycle rules. The return edge
comes from the exit Switch's default port to Tap. No edge enters Start, no direct
self-edge exists, and removing Switch nodes leaves an acyclic graph.

The controlled adapter tracks only current state per selected serial. On the
first, second and third successful Tap dispatch, it exposes `value-1`, `value-2`
and `done` respectively. Check and Read query the same element. Querying must
not advance the scripted value: derive it from that device's dispatched Tap
count, so Check's probe does not consume Read's result. Set `finishText=done`.

Expected on one controlled device:

- Exactly three Tap dispatches and three visits to each of Check, presence
  Switch, Read, Set Flow and exit Switch; Start and End run once.
- **20 completed visits** total, all SUCCEEDED. Every fresh visit has a fresh
  attempt UUID and increasing device sequence; attemptNumber is 1 without retry.
- Check and Read each capture three times with immediate matches: six queries
  total. The final Flow `latestText` is `done` before normal RAM-scope cleanup.
- Tap's success message is committed with Tap's outcome before its post-delay;
  the next Check Begin cannot occur until that delay and lifecycle gates permit.
  Message arrival is not proof that the delay or the next node completed.
  Use the fixture's monotonic timing/barriers and existing virtual-time tests for
  spacing; millisecond event timestamps and SSE arrival time are not a precise
  measurement of the post-delay.
- The group succeeds normally. Fresh reruns start with fresh output/variable
  scopes. No API is added to inspect or restore the RAM map.

For two controlled devices, give each an independent three-value script and
input map. Expected dispatches and sequences are per device; global cursor order
may interleave. Do not assert one device's events are a contiguous global block.

### 3.2 Node contracts and messages

| Alias | Contract | Configured message |
| --- | --- | --- |
| Start | `flow.start`, empty config/bindings | success `Workflow started` |
| Tap | `android.tap`, ABSOLUTE_PIXELS, literal x/y, postDelayMs 100 | success `Tap dispatched`; failure `Tap failed` |
| Check | `android.check_element`, selector_id from workflow input, literal waitMs 0 | success `Element check completed`; failure `Element check failed` |
| Presence | `flow.switch`, IS_TRUE on Check.exists | None |
| Read | `android.read_text`, same workflow selector | success `Text read`; failure `Text read failed` |
| Save | `flow.set_variable`, FLOW/latestText, Read.text NODE_OUTPUT | success `Value stored` |
| Exit | `flow.switch`, EQ between FLOW_VARIABLE latestText and WORKFLOW_INPUT finishText | None |
| Missing | `flow.set_variable`, FLOW/missing, literal true | success `Target missing` |
| End | `flow.end` | success `Workflow finished` |

With the successful three-cycle script, expect **14 publisher messages**: Start,
then Tap/Check/Read/Save three times, then End. No default message is fabricated
for Switch. Equal text on three distinct visits is three legitimate messages;
deduplication is by event cursor, not by message string or node ID.

Missing is a deliberate normal branch: Check returning exists=false is a successful
query. The Missing branch can end the workflow SUCCEEDED while recording absence.
Do not label that as application business success or manufacture a Check failure.
Read still requires exactly one visible matching element and accepts empty text.

### 3.3 Canonical Editor Graph request

The delivered editable file is `examples/t23/compile-integrated-loop.json`,
formatted with two-space indentation rather than the compact reference rows below.
Backend/Runtime compiler parity is recorded in section 15. UUIDs are synthetic;
`editor.name` is descriptive metadata, not Runtime action input.

```json
{
  "editorGraph": {
    "schemaVersion": 1,
    "entryNodeId": "10000000-0000-4000-8000-000000000001",
    "nodes": [
      {"id":"10000000-0000-4000-8000-000000000001","type":"flow.start","config":{},"bindings":{},"errorPolicy":"STOP","messages":{"success":"Workflow started"},"editor":{"x":0,"y":0,"name":"Start"}},
      {"id":"10000000-0000-4000-8000-000000000002","type":"android.tap","config":{"targetMode":"ABSOLUTE_PIXELS"},"bindings":{"x":{"kind":"LITERAL","value":100},"y":{"kind":"LITERAL","value":100}},"postDelayMs":100,"errorPolicy":"STOP","messages":{"success":"Tap dispatched","failure":"Tap failed"},"editor":{"x":200,"y":0,"name":"Tap"}},
      {"id":"10000000-0000-4000-8000-000000000003","type":"android.check_element","config":{},"bindings":{"selector_id":{"kind":"WORKFLOW_INPUT","inputName":"resourceId"},"waitMs":{"kind":"LITERAL","value":0}},"errorPolicy":"STOP","messages":{"success":"Element check completed","failure":"Element check failed"},"editor":{"x":400,"y":0,"name":"Check"}},
      {"id":"10000000-0000-4000-8000-000000000004","type":"flow.switch","config":{"rules":[{"id":"20000000-0000-4000-8000-000000000001","operator":"IS_TRUE"}]},"bindings":{"value":{"kind":"NODE_OUTPUT","nodeId":"10000000-0000-4000-8000-000000000003","field":"exists"}},"errorPolicy":"STOP","editor":{"x":600,"y":0,"name":"Presence"}},
      {"id":"10000000-0000-4000-8000-000000000005","type":"android.read_text","config":{},"bindings":{"selector_id":{"kind":"WORKFLOW_INPUT","inputName":"resourceId"}},"errorPolicy":"STOP","messages":{"success":"Text read","failure":"Text read failed"},"editor":{"x":800,"y":0,"name":"Read"}},
      {"id":"10000000-0000-4000-8000-000000000006","type":"flow.set_variable","config":{"scope":"FLOW","name":"latestText"},"bindings":{"value":{"kind":"NODE_OUTPUT","nodeId":"10000000-0000-4000-8000-000000000005","field":"text"}},"errorPolicy":"STOP","messages":{"success":"Value stored"},"editor":{"x":1000,"y":0,"name":"Save"}},
      {"id":"10000000-0000-4000-8000-000000000007","type":"flow.switch","config":{"rules":[{"id":"20000000-0000-4000-8000-000000000002","operator":"EQ"}]},"bindings":{"value":{"kind":"FLOW_VARIABLE","name":"latestText"},"20000000-0000-4000-8000-000000000002":{"kind":"WORKFLOW_INPUT","inputName":"finishText"}},"errorPolicy":"STOP","editor":{"x":1200,"y":0,"name":"Exit"}},
      {"id":"10000000-0000-4000-8000-000000000008","type":"flow.set_variable","config":{"scope":"FLOW","name":"missing"},"bindings":{"value":{"kind":"LITERAL","value":true}},"errorPolicy":"STOP","messages":{"success":"Target missing"},"editor":{"x":800,"y":200,"name":"Missing"}},
      {"id":"10000000-0000-4000-8000-000000000009","type":"flow.end","config":{},"bindings":{},"errorPolicy":"STOP","messages":{"success":"Workflow finished"},"editor":{"x":1400,"y":0,"name":"End"}}
    ],
    "edges": [
      {"id":"30000000-0000-4000-8000-000000000001","sourceNodeId":"10000000-0000-4000-8000-000000000001","sourcePort":"success","targetNodeId":"10000000-0000-4000-8000-000000000002"},
      {"id":"30000000-0000-4000-8000-000000000002","sourceNodeId":"10000000-0000-4000-8000-000000000002","sourcePort":"success","targetNodeId":"10000000-0000-4000-8000-000000000003"},
      {"id":"30000000-0000-4000-8000-000000000003","sourceNodeId":"10000000-0000-4000-8000-000000000003","sourcePort":"success","targetNodeId":"10000000-0000-4000-8000-000000000004"},
      {"id":"30000000-0000-4000-8000-000000000004","sourceNodeId":"10000000-0000-4000-8000-000000000004","sourcePort":"20000000-0000-4000-8000-000000000001","targetNodeId":"10000000-0000-4000-8000-000000000005"},
      {"id":"30000000-0000-4000-8000-000000000005","sourceNodeId":"10000000-0000-4000-8000-000000000004","sourcePort":"default","targetNodeId":"10000000-0000-4000-8000-000000000008"},
      {"id":"30000000-0000-4000-8000-000000000006","sourceNodeId":"10000000-0000-4000-8000-000000000005","sourcePort":"success","targetNodeId":"10000000-0000-4000-8000-000000000006"},
      {"id":"30000000-0000-4000-8000-000000000007","sourceNodeId":"10000000-0000-4000-8000-000000000006","sourcePort":"success","targetNodeId":"10000000-0000-4000-8000-000000000007"},
      {"id":"30000000-0000-4000-8000-000000000008","sourceNodeId":"10000000-0000-4000-8000-000000000007","sourcePort":"20000000-0000-4000-8000-000000000002","targetNodeId":"10000000-0000-4000-8000-000000000009"},
      {"id":"30000000-0000-4000-8000-000000000009","sourceNodeId":"10000000-0000-4000-8000-000000000007","sourcePort":"default","targetNodeId":"10000000-0000-4000-8000-000000000002"},
      {"id":"30000000-0000-4000-8000-000000000010","sourceNodeId":"10000000-0000-4000-8000-000000000008","sourcePort":"success","targetNodeId":"10000000-0000-4000-8000-000000000009"}
    ]
  },
  "inputSchema": {
    "type": "object",
    "properties": {
      "resourceId": {"type":"string"},
      "finishText": {"type":"string"}
    },
    "required": ["resourceId", "finishText"],
    "additionalProperties": false
  }
}
```

Keep Tap coordinates literal: dynamic target-coordinate bindings are deferred
T26 work. Query selectors and comparison operands already support workflow inputs.
Do not silently turn a resource ID into text/content-description/XPath matching.

### 3.4 Variants with explicit expectations

| Variant | Change and expected result |
| --- | --- |
| Forever | Set the Exit Switch value to literal true, use IS_TRUE, remove its obsolete EQ operand binding, change the default target to End and connect the rule port back to Tap. Keep Presence gating. On a permanently present element it repeats until Cancel or a real stop/failure; this is not an engine iteration cap. |
| Absent target | Controlled first Check returns exists=false. Read/Save/Exit never run; Missing and End run normally. Expect zero Read calls and one `Target missing`, not `Element check failed`. |
| Appearing target | Change Check.waitMs to literal 6000 with the normal attempt timeout. Script absence then presence. First query is immediate; subsequent absent checks have a two-second gap after capture. One invocation creates one attempt and one outcome message, not one per probe. |
| Read failure after a successful cycle | Second Read has no unique visible match or capture failure. STOP ends that device; its previous producer output is unavailable for this failed visit. An already assigned Flow latestText is not automatically erased; variables retain their explicit assignments. |
| Retry | Reuse a classified retryable controlled Tap error; set maxAttempts 2 and delayMs 100. First attempt fails, second succeeds. Publish one success message, no interim failure message; apply one success post-delay. A definitive non-retryable error must not be forced into retry. |
| Final failure | A final eligible command failure emits the configured failure once. Parent cancellation, owner stop, infrastructure failure and authorization expiry do not invent the node's failure message. |
| Screenshot | Insert an ordinary FULL_SCREEN Screenshot in the loop body and use the existing artifact service. Its successful output is an artifactId, not a filesystem path or PNG in SSE. Test this independently of action-rate assertions. |
| Global scope | Reuse the existing one-writer/cross-device Global test. Prove shared current-run visibility and fresh-run cleanup; do not assert a deterministic winning value for simultaneous writers. |

All derivative variants must themselves pass the existing compiler/admission.
No hidden bindings may remain after changing a Switch operator. A failed Read
cannot be made successful by returning its previous output from a fixture.

## 4. Observable API, storage and SSE behavior

Use the existing authenticated APIs; no endpoint becomes available by creating
this spec. In examples, `baseUrl` includes `/api/v1` and local Bearer credentials
are obtained through the [authentication guide](../components/a2matex-runtime/integration/local_authentication.md).

| Operation | Request | Observe |
| --- | --- | --- |
| Readiness/capabilities | GET runtime-info | Actual compatible owned Runtime session and required handlers |
| Refresh inventory | POST devices/refresh, no body | Exact ready serial(s); do not duplicate one real serial to simulate devices |
| Compile | POST workflow-compilation with section 3 request | VALID and executable IR with minimumRuntimeVersion 0.3.0; static messages and positive post-delay preserved |
| New run | POST runs with fresh UUID requestId, devices and full compiled runtimeIr | 201 frozen admission snapshot and cursor before worker events; selected devices initially QUEUED |
| Idempotent repeat | Repeat the same accepted request | 200 current snapshot, same group/device IDs, no redispatch or new scope |
| Observe | GET events, Accept: text/event-stream, optional Last-Event-ID | Ordered committed technical events and publisher messages; no body or query |
| Current state | GET runs/{runGroupId} | Immediate consistent snapshot, even while running or paused |
| Attempts | GET device-executions/{id}/attempts?afterSequence=0&limit=100 | Sequence-ordered visits, retry numbers, outputs/errors and continuation |
| Control | POST runs/{id}/actions with action PAUSE, RESUME or CANCEL | 202 accepted or 200 achieved; snapshot/events establish settled state |
| Screenshot | GET artifacts/{artifactId} | image/png for retained bytes; normal not-found behavior after eviction |

For a short unpruned single-device success, expect the 20 attempts and 14 messages
in section 3. Store these small acceptance observations in bounded test collectors.
For long runs, neither API nor SQLite promises complete retained visit history.

The publisher event payload is exactly `{outcome,message}` with existing global
cursor, time, runGroupId and deviceExecutionId correlation. It omits nodeId,
nodeAttemptId and raw output. Technical Development events still carry their
existing information. A publisher SUCCESS describes the node's contract result,
not proof that a remote form, purchase or app-side action completed.

Within a completed attempt's finish batch, preserve attempt event, optional
publisher message, device state and any group state order. Do not require global
cursor adjacency across unrelated transactions. A rollback exposes no message;
unknown-commit reconciliation cannot create a second message. Repeat equal text
with distinct cursors must remain visible. Product messages are stored but hidden
from this Development connection until the separate Product surface exists.

Attempt pagination and event replay are different histories. A retained RUNNING
attempt may later change terminal fields at the same sequence; consumers must
refresh it according to the existing history contract. A pruned sequence gap is
not permission to recreate the attempt or dispatch its node again.

## 5. Pause, reconnect, cancellation and owner lifecycle

| Boundary | Required acceptance |
| --- | --- |
| Pause while Tap post-delay is pending | Current action remains completed, configured success text remains single, no successor dispatch after settled Pause; Resume honors the retained deadline rather than adding the whole delay again |
| Pause while Check is capturing/waiting | Existing node-boundary Pause semantics apply; do not promise immediate interruption of that active handler. Cancel still interrupts its context. |
| Paused scopes | Latest committed node outputs and Flow/Global assignments remain available in the same live owner; no variable SQLite persistence |
| Retry gap | Pause/Resume retains retry identity/deadline and does not create a completed Tap twice |
| Duplicate control | Existing 202/200/409 rules remain authoritative; pending and settled are distinct, with one lifecycle transition |
| SSE reconnect within retained window | Resume after the last processed cursor; equal message text is not a duplicate, already processed cursor is |
| Expired cursor | GET events returns 410 EVENT_CURSOR_EXPIRED before streaming; bootstrap a new snapshot/cursor and mark lost history rather than retrying the stale cursor indefinitely |
| Live replay gap | Preserve the existing bounded stream close/repair contract; do not buffer all future messages for a slow reader |
| Cancel | Join active handler/waits/cleanup, settle CANCELLED, retain committed outcomes, clear live scopes; do not emit a synthetic configured failure for lifecycle cancellation |
| Owner exit or crash | Reuse existing owner-managed shutdown/recovery checks. Intentional stop persists its terminal decision; forced exit leaves interrupted history. Neither restart nor reconnect resumes the old run. |
| Product renewal/expiry | Reuse existing actual protected-run fixtures to verify message publication/privacy with permission fencing; no real Backend call or new Product stream is required here |

A successor whose dispatch permission was already granted can race Pause under
the existing contract. Assert no dispatch after the **settled** boundary, not an
impossible rollback of an action already sent to Android. Use synchronization
barriers for controlled races; do not rely on a guessed wall-clock sleep.

A slow/closed observer must not hold the SQLite writer or delay control settlement.
Snapshot watermarks and heartbeat/comment frames must not be mistaken for newly
renderable publisher messages. Studio's retained message window stays at 100;
reconnect repairs state but cannot restore text already outside durable retention.

## 6. Storage, migrations and boundedness

The targets remain those in [T01](t01_contracts_and_acceptance.md), with the
implemented T04/T05/T22 mechanisms. T23 adds no migration or retention setting.

| Item | Acceptance interpretation |
| --- | --- |
| Event window | 10,000 globally, shared by technical events and messages; transient healthy backlog at most 1,024 plus one atomic admission/control burst, draining rather than increasing |
| Attempts | No independent 10,000-row cap. Delete only eligible, finished, unreferenced rows; eligible backlog at most 1,024 after warm-up. Current checkpoints, retry needs and artifact/event references explain retained rows. |
| Artifact files | At most 256 MiB and 1,024 physically owned PNG files, including staged/deferred-removal work; pinned downloads and unsuccessful deletion still consume capacity |
| Flow/Global/output state | Bounded by existing node/scope/value limits and current run, not visit count. Repeat visits replace/invalidate their latest output rather than append a visit-sized RAM list. |
| Group/device/idempotency/provenance rows | Retained historical data grows with new runs, not every loop visit; do not invent a seven-day hard purge to pass this phase |
| SQLite physical space | Count database plus WAL and report reusable pages separately. Row pruning need not shrink files. Do not VACUUM or change synchronous FULL to manufacture a smaller result. |

Verify ordinary coalesced maintenance during active and paused work. For short
acceptance, explicitly wait for a bounded drain outside the timing window and
report it as such. For throughput/soak, sample the natural live maintenance and
backlog; an explicit final drain cannot conceal a steady-state failure.

Messages consume more of the same event window and may shorten retained attempt
history in seconds. A smaller resulting DB because fewer referenced attempts are
retained is not proof of reduced write cost. Report dispatches, visits, events,
messages, capture calls and physical writes as different quantities.

Reuse T22's populated upgrade/downgrade tests for the embedded five-type event
migration. Verify cursor/floor monotonicity, FK/index preservation and refusal of
Down while publisher rows remain. Use disposable stores only; do not downgrade a
user's installation as a demo or make a new T23 migration.

## 7. Four focused acceptance groups

Prefer four groups in one acceptance entry point, extending existing suites where
that keeps fixtures simple. Agree actual test additions at implementation time.
Use `TestAutomationIntegratedAcceptance` in the proposed API acceptance file as
the entry point, with four named subtests for the groups below. Delegate to
existing fixture helpers rather than copy their server/storage setup. Normal tests
run only bounded controlled cases; no real-device commands, long measurements or
soak are implicit.

| Group | Focused cases and required assertions | Reuse |
| --- | --- | --- |
| A — Combined execution | Section 3 exact success on one device and isolation on two; absent/appearing query; fresh output/Flow binding; retry/final failure with post-delay/message suppression | Actual API/SQLite fixture, existing Read/Check/continuation and coordinator tests |
| B — Observation and controls | Frozen 201 startup cursor, actual SSE ordering/replay/equal-text visits, duplicate POST without dispatch, Pause/Resume during post-delay, Cancel, expired-history repair and bounded Studio display | T22 API events, H/I controls/replay and T21 consumer tests/manual walkthrough |
| C — Bounded persistence and privacy | Event/attempt drain, screenshot eviction with pinned read, current checkpoint safety, one commit/failure path and populated migration evidence; Product message remains private | Existing T04/T05/T22 storage and actual-crypto Product tests |
| D — Harness and handoff | Strict opt-in/profile parsing, bounded collectors/reports, sample classification, failed/Pending evidence persistence, two examples compile and declared missing host/soak evidence remains open | T11 acceptance/config/report fixture and compiler parity suites |

Do not reimplement T01–T22's entire unit matrix here. Reuse existing tests for
raw UTF-8 byte boundaries, every invalid field, all retry/commit faults and all
owner races. Run relevant regressions once; broaden only for an actual concern.
A failing renewal/control regression is retained in the evidence, with an isolated
rerun recorded separately; a rerun pass does not erase the original result.

Compiler parity uses existing Backend fixtures for delay, queries, messages and
loops. Compare the combined canonical document through both compilers using a
read-only Backend checkout and controlled inputs when that environment is
available. No live catalog/database publication is necessary. A local-only
compile is not cross-platform parity; mark the Backend check Pending if not run.

## 8. Extend T11 measurements without changing the baseline

### 8.1 Explicit profiles and selection

Add one test-only selector: `A2MATEX_T11_PROFILE=core|integrated`, default **core**.
The selector is now implemented and checked in the existing test harness.
Only explicitly selected measurement modes run the commands below.

- Core preserves the current Tap/Switch graph, registrations, body pacing and
  workload names, so the existing T02/T11 baseline remains comparable.
- Integrated is accepted only with explicit `short` or `soak` mode. Reject an
  unknown profile or an integrated profile without one of those modes; do not
  silently fall back to core. Existing Android mode remains core with its current
  exact serial/path/coordinate opt-in. Integrated real-device behavior uses the
  explicit API/manual flow, not guessed selector environment variables.
- Parameterize the existing test graph/fixture with a small trusted workload
  option. Register the actual existing query/variable handlers and provide their
  typed interfaces. Preserve defaults for all existing callers. No new production
  dispatcher, clock layer, queue or service is justified by measurement support.
- Integrated measurements keep Exit on its continue branch for the selected
  measurement duration. They are the same live RunGroup, not repeated new runs.
  The short functional three-cycle script is not used for soak.

### 8.2 Short comparison and bounded collection

Run messages **disabled/enabled**, each with **zero/one/two SSE consumers**, under
otherwise identical controlled inputs. Use the existing 30-second warm-up and
60-second measurement window per combination; retain the original core repeat
policy. These six integrated combinations take about nine minutes before control
and artifact cases. Record the actual complete duration, not just active QA time.

Use five independent controlled workers and the existing two-cycle/second Tap
adapter pacing. Apply the configured 100 ms post-delay in the real runner; do not
subtract it or capture time from results. Report achieved integrated cycle rates
and their difference from core rather than applying the five-Tap/second W1 target
to a graph that intentionally queries and waits. Separate screenshot capacity
work from the normal integrated rate windows.

Messages are removed canonically when disabled. When enabled, use section 3's
same bounded text and message locations for every run; do not change text size or
node count between samples. The report records both the profile and policy.

Keep existing bounded latency distributions, CSV/JSON output, HTTP metrics and
sampling cadence. Additional counters may record total publisher frames, unique
processed cursor and capture count/time. They must not retain one object/string
per event or attempt. Short exact-count tests can retain a small finite trace;
soak collectors cannot. Never include real text values, tokens, leases or IR in
public diagnostic reports.

Include one explicitly slow/disconnected observer correctness case. Backlog,
blocked writes and gaps must be visible; successful execution alone does not prove
SSE consumers kept up. Use a stable worker/consumer count for each measured window.
Do not subtract percentile values to estimate writer wait or handler overhead.

### 8.3 Metrics and existing targets

| Metric | Required decision |
| --- | --- |
| Core W1 actual Android Tap/Switch | At least 5 confirmed Tap cycles/s over 60 unpaced seconds after warm-up on the named healthy host/device |
| Core W2 five controlled workers | Each sustains requested 2 cycles/s without cleanup starvation |
| Core W1 begin/finish latency | p95 no more than 25 ms per transaction including checkpoint writer wait; report writer wait separately |
| W1/W2 snapshot/history/action-acceptance | p95 no more than 250 ms; HTTP acceptance is distinct from settled controls |
| Healthy Tap-loop Cancel | Settles within 2 seconds; stalled commands are checked against their actual deadlines separately |
| Normal metadata maintenance | p95 no more than 25 ms; no file work held inside the writer transaction |
| Fresh core W1/W2 DB plus WAL | No more than 64 MiB after warm-up/during soak; excludes PNGs and pre-existing run history |
| Event/eligible-attempt backlog | Section 6 existing 1,024 targets, with only the documented atomic event burst allowance |
| Integrated feature cost | Report post-delay, captures, dispatch, visit/event/message rate, checkpoint/API p95, RAM/RSS, DB/WAL, writes and artifacts against comparable core windows; no invented universal rate promise |
| Heap sustained stability | Last steady-hour post-GC median no more than first steady-hour median plus max(16 MiB, 10 percent), under unchanged workload/consumer counts |
| Artifact capacity | Existing 256 MiB/1,024-file physical limits and correct pinning/eviction/recovery, not an additional event-retention exemption |
| Owner stop | Joins within the configured shutdown deadline and no later dispatch |

The integrated profile must still exhibit bounded retention/RAM and responsive
controls. If it misses a shared safety target, record a failure. A differing
integrated service-time target needs an explicit proposed revision, not a lower
threshold selected after seeing the measurement. Original W1/W2 targets stay
unchanged. Read Text/Check latency is not represented by fake Tap throughput.

### 8.4 Sustained and host evidence

Soak remains a separately selected **15-minute warm-up plus 8–12 steady hours**.
Do not start its steady clock before the store reaches healthy pruning. Keep
messages enabled and the profile/consumer count constant; collect first/last-hour
medians and verify controls near the end. A disabled comparison can be a separate
run; switching policy midway does not establish a stable heap comparison.

Core soak and integrated soak answer different questions. Reuse accepted core
evidence only when its actual build/workload remains applicable; declare that
choice. Obtain integrated sustained evidence before claiming these combined
features are overnight-ready. Short tests and a final cleanup drain cannot replace
it. No overnight run is automatically authorized by this documentation task.

Record real Android and native Windows separately. One phone/Waydroid serial is
one endpoint. Five controlled serials prove worker isolation, not five independent
real devices. A Windows cross-build proves compilation, not native process,
SQLite, ADB argument passing or storage behavior. An unavailable category stays
Pending; do not mark it passed from another category.

## 9. Editable files, manual acceptance and observations

T23 implementation produces these files under `a2matex-runtime/examples/t23/`:

| File | Responsibility |
| --- | --- |
| `compile-integrated-loop.json` | Exact supported source from section 3, editable literal Tap coordinates and root input schema |
| `compile-forever-loop.json` | Explicit forever derivative with no obsolete Switch operand; still has a normal default exit and can be cancelled |
| `run-request.template.json` | Fresh request UUID placeholder, exact serial placeholder, resourceId/finishText inputs and placeholder for the compiled runtimeIr object |
| `README.md` | Inventory first, preparation next, then compile/run/observe/control/reconnect/storage observations with expected results and limitations |

The input text helper is not needed for the canonical graph. Unicode **reading**
and static Run messages do not require ADB Keyboard. If a tester adds Input Text,
follow the separate [Unicode setup](../components/a2matex-runtime/f_device_commands/f5_input_text.md#7-vietnamese-setup-and-manual-verification).
A changing TikTok feed is not the controlled query target: XML capture can wait
for idle or time out. Choose a stable, inspectable, harmless screen for acceptance;
record app/device-specific failures without silently changing query semantics.

### 9.1 From a new checkout to a first run

1. Record Runtime/Studio source versions and dirty-state fingerprints, build
   version and SHA-256 of both Runtime bin and installed Studio resource. Multiple
   builds share 0.3.0; version alone is insufficient. Build/copy only when authorized,
   then fully close/reopen Studio so its owned process loads that binary.
2. Use the existing owner/authentication guide. Do not run a competing `make run`
   against Studio's locked store. Confirm actual readiness before each operation,
   read the current local token privately and verify required handler inventory.
3. Refresh devices. For a manual run choose one exact ready serial and a safe
   screen. Pick a unique visible text resource ID, note its full current text and
   choose harmless literal Tap coordinates. No automation modifies a real device
   unless the tester explicitly selected this manual run.
4. Copy the conditional graph, edit coordinates and compile it. Backend/local
   compilation compares the same source and catalog. Expect VALID, formatVersion
   1, minimumRuntimeVersion 0.3.0 and preserved policy. Do not paste a compilation
   response wrapper into runtimeIr.
5. For a first **one-pass** manual check, set finishText equal to the stable text
   currently exposed by that selected element. Start with a fresh requestId.
   Expect 201 frozen admission; record cursor and group/device IDs privately.
6. Start the existing SSE from that admission cursor, even if execution has
   already finished. Expect six messages for the one-pass present-target path:
   Start, Tap, Check, Read, Save and End. Attempt history has eight successful
   visits. The selected Flow value was used by Exit, not saved in SQLite.
7. In Studio, author/open the same logical graph through supported import/editing
   paths, Save/reopen it, Validate and Test Run. Verify named steps still progress
   beside Run messages. Record screenshots/results without credentials/private
   app text. Do not claim a working graph-import feature that the build lacks.

The three-pass 20-visit/14-message assertion belongs to the controlled script or
a real test app deliberately exposing that sequence. A generic phone screen is
not expected to mutate its text when tapped. If the finish condition never becomes
true, the graph legitimately continues; stop it with Cancel.

### 9.2 Repeat, control and reconnect

- Repeat the accepted POST body/requestId: expect 200 and unchanged dispatch
  count. A new execution uses a new requestId; observation/reconnect never starts it.
- Use the explicit forever example for a continuing display. Pause from the
  existing UI/API, wait for settled PAUSED, Resume and then Cancel. No completed
  Tap is replayed. After final settlement, a fresh run uses a fresh RAM scope.
- Disconnect SSE while that same run advances. Reconnect with its last processed
  cursor and verify unseen messages arrive once. Without a supplied cursor, a
  fresh stream starts at its current watermark and does not promise old text.
- Repeat while messages are disabled: technical step events/status and failures
  remain visible. Removing messages never suppresses the underlying node execution.
- For pruning, use the controlled high-volume case to cross the replay floor.
  An expired cursor returns 410; read a fresh snapshot and reconnect at its cursor,
  with a history-gap indication. Do not promise complete overnight logs.
- For absence, supply a valid-format resource ID not visible on that harmless
  screen. Expect Missing then End, normal group completion and no Read attempt.
  For a real read error, use the focused controlled fixture rather than guess at
  device error timing.

### 9.3 Read-only database checks

Use the selected test Runtime's store, not a guessed SQLite filename. Run these
queries only for an explicitly selected acceptance database. Short unpruned traces
may be checked exactly; long histories contain intentional gaps.

```sql
SELECT id, status, next_node_id
FROM device_executions WHERE run_group_id = :runGroupId;

SELECT sequence, node_id, attempt_number, status, output_json, error_json
FROM node_attempts WHERE device_execution_id = :deviceExecutionId
ORDER BY sequence;

SELECT cursor, event_type, device_execution_id, node_attempt_id, node_id, payload_json
FROM execution_events WHERE run_group_id = :runGroupId ORDER BY cursor;

SELECT replay_floor FROM event_stream_state WHERE id = 1;
SELECT count(*) AS retained_events FROM execution_events;
SELECT count(*) AS retained_artifacts, coalesce(sum(byte_length), 0) AS metadata_bytes
FROM artifacts;
PRAGMA foreign_key_check;
```

For PUBLISHER_MESSAGE rows, node_attempt_id and node_id are NULL and the payload
contains only outcome/message. Do not join messages to attempts by guessed cursor
arithmetic; use the small controlled trace/known transaction observations. For
storage capacity, sum actual owned files and include staged/pending removal work;
artifact metadata sum alone does not prove physical capacity compliance. Reuse
T11's eligibility query rather than treating all finished attempts as deletable.

## 10. Execution commands and evidence locations

The implemented bounded functional entry point is:

```bash
go test -buildvcs=false ./internal/api -run '^TestAutomationIntegratedAcceptance$' -count=1 -timeout=60s -v
```

The existing core commands remain available. They are instructions for later
implementation/acceptance, not evidence that this specification task ran them:

```bash
go test -buildvcs=false ./internal/api -run '^TestLoopPerformanceAcceptance$' -count=1 -timeout=60s -v
A2MATEX_T11_MODE=short go test -buildvcs=false ./internal/api -run '^TestLoopPerformanceShort$' -count=1 -timeout=30m -v
```

The implemented integrated invocation is:

```bash
A2MATEX_T11_MODE=short A2MATEX_T11_PROFILE=integrated go test -buildvcs=false ./internal/api -run '^TestLoopPerformanceShort$' -count=1 -timeout=30m -v
```

PowerShell equivalent:

```powershell
$env:A2MATEX_T11_MODE = "short"
$env:A2MATEX_T11_PROFILE = "integrated"
try {
  go test -buildvcs=false ./internal/api -run "^TestLoopPerformanceShort$" -count=1 -timeout=30m -v
} finally {
  Remove-Item Env:A2MATEX_T11_MODE
  Remove-Item Env:A2MATEX_T11_PROFILE
}
```

A later separately scheduled integrated soak uses the existing `soak` mode,
TestLoopPerformanceSoak, duration range and outer timeout large enough to include
warm-up/shutdown. Reuse the [T11 usage guide](../../a2matex-runtime/examples/t11/README.md)
and explicit real-device opt-in rather than providing an accidentally runnable
overnight/device command here. Performance runs must not overlap builds, other
benchmarks or race instrumentation. Focused race checks run separately.

Update that existing guide with the profile and interpretation; do not create a
parallel measurement system. Retain the printed result directory with
`results.json` and `samples.csv`. Record detailed source hashes and each case's
profile/messages/consumers/build/host, effective SQLite settings, workload duration,
actual graph hash and all failed/Pending checks. Never replace the previous report.

The implementation also adds `t23_results.md` beside this spec as a short evidence
index: links to immutable result directories, command outcomes, test totals where
meaningful, exact artifacts, initial failures and isolated reruns, manual reports
and remaining gates. Reports are test evidence, not another production history
store. Do not copy private data or session credentials into the docs repository.

## 11. Implementation order and file ownership

| Order | Owner and files | Reviewable outcome |
| --- | --- | --- |
| 1 | Runtime examples and existing compiler/API fixtures | Section 3 source compiles; controlled happy path has exact counts and fresh values |
| 2 | Runtime API/runner/SSE/storage tests | Four focused groups cover missing combinations; reuse existing fault/retention evidence |
| 3 | Existing T11 fixture/config/report tests | Default core unchanged; integrated profile is strict, uses real existing handlers and bounded counters |
| 4 | Runtime/QA opt-in short measurements | Comparable enabled/disabled and observer matrix with honest costs, natural cleanup and retained partial failures |
| 5 | Platform testers | Studio walkthrough, authorized Android and native Windows; separately scheduled core/integrated sustained evidence |
| 6 | Docs owner: results, existing guides, plan status and J13 handoff | Exact accepted/pending boundaries and actionable next owner; no premature Product-stream claim |

Intended application-file changes are test/harness files and examples. No production
engine change is assumed. Recheck a genuine failure against the current source,
report its causal path and propose the smallest separate fix. Do not add unsupported
nodes, lower targets, change migrations or silently loosen contracts to pass tests.

Keep platform source ownership: read Studio/Backend and run agreed checks, but do
not edit those repos without their explicit scope/approval. Do not publish a live
catalog, change real entitlements, migrate a user database or install/switch an
Android helper as part of controlled acceptance.

Client-facing integration guides must start from API inventory and show exact
startup/authentication, request bodies, cursors, controls, errors and observations.
Do not require Studio/Launcher developers to understand internal T/J task numbers.
The internal spec/results can retain those assignment IDs.

## 12. J13 and T24 handoff checklist

T23 resumes the existing [Phase J ordered plan](../phase_j_implementation.md) at
step 25 / J13 only after its required gates are accepted, or the user explicitly
defers named outstanding evidence. Do not treat a short run or this document as
that approval. Unavailable native/device/soak evidence must remain visible.

Before J13 implementation, hand its owner this verified starting point:

- Applied T22 migration is `20261206013159_publisher_messages.sql`; the current
  persisted/validated union contains five types, including PUBLISHER_MESSAGE.
  J13 extends it with two authorization types; it must not recreate the old
  four-type table or drop existing messages. Recheck the actual migration chain.
- The J13 starting-point prose and implementation-seam table have been corrected
  to the implemented five-type union. Preserve that verified baseline during
  handoff; do not reintroduce the earlier four-type assumption.
- Keep publisher text selected and committed by the existing final-outcome
  coordinator/checkpoint path. J13 projects it; it must not generate another
  outcome message from snapshots, raw outputs or authorization observations.
- Keep current Development filtering and the frozen CREATED response cursor.
  Product rows are not made public through `/events` as an interim solution.
- The specified Product surface is GET `/api/v1/product-runs/{id}/authorization`
  and GET `/api/v1/product-events`. They remain unavailable until J13 code is
  implemented and verified; existing protected start/read/control/renewal APIs
  retain their current contracts.
- Product's safe allowlist is group state, device state, authorization state,
  renewal-required and publisher message. Preserve message payload outcome/text
  and safe device correlation; omit node/attempt IDs, graph/IR, outputs, raw ADB
  detail, keys, compact leases and private variable values.
- Retention, cursor expiry, slow readers, renewal/expiry/stop races and atomic
  authorization projection/publication must compose with the existing bounded
  journal. Missing configured text must never hide terminal/authorization state.
- Launcher implementation follows J13 in T24. Its owner gets one maintained
  integration guide with exact verified API/error examples, cursor repair,
  an explicit bounded display policy (Studio already retains 100; verify the
  Launcher consumer separately), and no
  instruction to call a new endpoint before it exists. Do not prescribe an
  unimplemented Launcher window as already delivered.

T24 and deferred T25–T37 do not block starting J13 once the preceding accepted
scope is settled. A separate defect in Studio XML capture or Unicode helper setup
is recorded with its own owner; neither is silently rewritten as a Product
protocol requirement.

## 13. Acceptance decision and evidence template

Track implementation and acceptance separately. A harness can be implemented
while host/soak gates remain Pending; that does not mean full T23 completion.

| Category | Completion evidence | Initial status |
| --- | --- | --- |
| T23 spec and review | This document and plan reference; static review only | Specified |
| Combined controlled execution | Four groups pass against real engine/SQLite/HTTP plus named existing regression evidence | Passed; see section 15/results |
| Compiler/Studio integration | Same supported graph, source/binding/policy preservation and installed-build walkthrough | Backend/Runtime compiler parity passed; Studio walkthrough remains partial |
| Controlled short measurements | Both profiles appropriately classified, message/consumer cases, storage and latency decisions | Core and six integrated cases passed; see results |
| Migration/cleanup/privacy | Reused and relevant checks pass; upgrade/FKs/floor/idempotence and Product suppression remain correct | Controlled/reused checks passed; native-host evidence separate |
| Actual Android | Authorized harmless graph and W1 observations on named host/device | Pending; informal message display does not establish rate/combined behavior |
| Native Windows | Native execution/storage/ADB/SSE/control evidence | Pending; cross-build is separate |
| Sustained acceptance | Applicable core and integrated evidence, 8–12 steady hours and end controls, fixed targets met | Pending |
| J13/T24 handoff | Current schema/contract corrections and exact implemented/pending client guide | Updated; implementation remains J13 then T24 |

Use this short record for each category or workload:

```text
Source/build/hash and dirty-state fingerprint:
Host/OS/filesystem/CPU/RAM, power mode and competing load:
Profile/graph hash, fake versus real devices, worker/consumer count:
Messages/post-delay/query/artifact configuration:
Command and evidence directory (without credentials/private workflow data):
Warm-up/steady duration and sampling method:
Dispatch/cycle/visit/capture/event/message rates:
Checkpoint/API/control/maintenance p95 and sample count:
Live heap/RSS, DB/WAL/writes, physical artifacts and cleanup backlog:
Functional/control/replay/privacy observations:
Result: Pass / Fail / Pending / explicitly Deferred by user:
Initial failures, reruns and material limitations:
Next owner and exact remaining action:
```

**Full completion:** required combined functionality and fixed named-host targets
are accepted, client handoff is usable and all remaining evidence is either
accepted or explicitly deferred by the user with the decision recorded. Deferred
native Windows does not permit a Windows-ready claim; deferred sustained evidence
does not permit an overnight-ready claim. Customer-visible Product streaming stays
pending J13/T24 regardless of Studio success.

## 14. Original specification review record

Prepared against the current plan, T01 fixed budgets, implemented T11 harness and
its open results, separate T17/T18/T22 examples, T13 post-delay ordering, actual
Studio delivery report and prepared J13 contract.

The final specification review checked the following before handoff:

- Canonical JSON is syntactically valid, identities/ports/bindings align, its
  controlled visit/message counts match topology, and the future examples must
  still be compiled through the real Runtime before acceptance.
- Default core workload remains reproducible; integrated profile/registrations
  and telemetry gaps are implementation work, not falsely advertised current
  CLI behavior. No new rate target overrides intentional waits/capture costs.
- Post-delay success publication, query polling, output invalidation, explicit
  variable assignments, control settlement and reconnect history are consistent.
- Physical storage, retained rows and cumulative writes are distinguished;
  natural steady cleanup and a final explicit drain cannot be conflated.
- Real/native/sustained acceptance remains independently named; the observed
  Studio messages are partial evidence and the J13/T24 boundary is explicit.

Static document checks passed for the embedded JSON, nine unique node IDs, ten
unique edge IDs, UUID versions, valid source ports and input references, complete
reachability, the graph after removing Switch nodes, local links, code fences and
the unchanged T01–T37 task order. Manual topology/count review confirms 20 visits
and 14 configured messages for the three-cycle script, or eight visits and six
messages for the one-pass manual case.

The embedded request has not been executed through either compiler in this
documentation task. Four focused test groups and measurement/profile work remain
implementation deliverables. No application code, test, database, Android command,
binary copy, native-host or overnight run was performed. This record describes
specification review, not executed application acceptance.

## 15. Implementation and acceptance record

The four-group acceptance entry point, typed integrated query fixture, editable
conditional/forever requests, actual Backend/Runtime compiler parity and strict
core/integrated measurement profile are delivered. See
[T23 results](t23_results.md) for executed checks, raw evidence locations,
measurement outcomes and the separately Pending host/sustained categories.

The default cleanup acceptance seeds a bounded technical event history through
the real journal instead of requiring a fixed number of loop visits under the
race detector. Publisher messages in that check are still real committed node
outcomes. Full physical artifact capacity/pinned downloads reuse the existing
opt-in W5 and service checks; they are not duplicated in every default test run.
This keeps correctness independent of throughput without changing production
retention, the performance targets or the measurement engine.

The short profiles preserve the default core workload, add the actual query and
variable handlers only to the integrated fixture, and retain bounded traffic
counters/distributions. Long real-device/native/sustained evidence remains open.
No production engine/API change, migration, dependency, binary copy or other
platform source edit is part of this implementation. Runtime stays 0.3.0.
