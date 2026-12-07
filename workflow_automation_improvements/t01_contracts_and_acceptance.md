# T01 — Automation contracts and loop acceptance

## Overview

This specification fixes the decisions needed before implementing controlled
and forever loops. Publishers draw a return edge through an existing Switch;
Runtime revisits the same nodes while retaining only recent execution detail.
The owner can Pause, Cancel or close Runtime. Protected authorization still
limits execution independently of the loop condition.

At planning time, builds rejected cycles/repeated outputs and could not store a
second first attempt for the same node. T03–T08 now implement sequence-fenced
identity, bounded cleanup, controlled-cycle validation and repeated execution
in Runtime 0.2.0. T09 owns full manual/API acceptance. T02 records the baseline;
T11 verifies real-loop performance and overnight storage. These implementation
statuses do not claim native Windows or real-device/overnight acceptance.

```mermaid
flowchart LR
    S[Start] --> C[Switch evaluates current value]
    C -->|Continue| A[Action body]
    A --> C
    C -->|Default| E[End]
    A --> W[Existing checkpoint and event journal]
    W --> M[Existing maintenance extended in T04-T05]
    M --> R[Recent detail retained]
    O[Pause Cancel owner loss or lease expiry] --> B[Existing control boundary]
    B --> P[Park or stop without replay]
    L[Publisher messages] -. Product delivery after J13 .-> U[Launcher]
```

**Status — 2026-11-29:** specification prepared; no application implementation,
migration deployment, benchmark result or game-specific selector support is
claimed. Decisions/defaults below are the implementation contract for the
[assignment plan](../workflow_automation_improvements_plan.md). Performance
numbers are release targets to verify, not measurements or device-count limits.

## 1. Scope and authority

T01 specifies behavior, compatibility, budgets, shared fixture descriptions and
acceptance gates. It creates no Runtime loop endpoint, database table, node type,
worker pool or dependency. Studio and Launcher source stay with their owners.

The existing contracts describe the current baseline. This document specifies
the planned feature delta; it does not mean those APIs already accept loops.
T03/T04/T05 update their persistence/history contracts, T06/T07 update the shared
validation/IR contracts, and T20 updates message contracts before their code.
Any conflict discovered during implementation must be resolved explicitly rather
than silently weakening this contract or claiming baseline support.

| Baseline contract                                                                                             | Planned delta owned here                                                   |
| ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [Backend validation](../components/a2matex-backend/studio_project_workflow/workflow_validation.md)            | Replace blanket cycle rejection with section 2; retain other validation    |
| [Runtime topology](../components/a2matex-runtime/local_workflow_validation/c3_topology_validator.md)          | Same controlled-cycle diagnostics and bounds                               |
| [Runtime IR](../components/a2matex-runtime/contracts/runtime_ir_v1.md)                                        | Cyclic edges, feature minimum and visit semantics; no new loop opcode      |
| [Bindings](../components/a2matex-runtime/contracts/workflow_bindings.md)                                      | Preserve first-use safety and define repeated-output freshness             |
| [Execution state](../components/a2matex-runtime/contracts/execution_state_v1.md)                              | Repeated visits, increasing sequences and retained recent history          |
| [Events/errors](../components/a2matex-runtime/contracts/event_error_v1.md)                                    | Same bounded event journal; publisher-message extension belongs to T20/T22 |
| [Local API](../components/a2matex-runtime/contracts/local_api_v1.md)                                          | Existing compile/run/control routes; explicit attempt-history truncation   |
| [Studio handoff](../components/a2matex-studio-v2/node_definition_to_project_draft_guide.md)                   | Return edges and later common delay/message properties survive save/load   |
| [J13 Product signals](../components/a2matex-runtime/j_protected_execution/j13_authorization_state_signals.md) | T20 adds safe customer-message shape; customer transport remains J13       |

## 2. Loop topology and compilation

### 2.1 Accepted graph

- Exactly one Start, equal to entryNodeId, with no incoming edges.
- At least one structurally reachable End, with no outgoing edges.
- Every authored node reachable from Start; existing source-port and error-policy
  rules still apply. Switch has rule-ID ports and default, not a success port.
- Every directed cycle passes through at least one flow.switch.
- Direct self-edges are rejected, including Switch-to-itself. An edge back into
  Start is rejected. Multiple incoming edges and multiple controlled cycles are
  permitted; there is no nested-loop stack or separate nested-loop feature.
- The existing 500-node, 1,000-edge and 32-rules-per-Switch limits remain.
- There is no maximum iteration count and no requirement to prove eventual exit.

A while-style graph enters Switch before the body. A body-first return to Switch
is also allowed and executes its first body before testing the condition. These
are graph choices, not separate Runtime modes. Forever uses an always-true rule;
its default-to-End path is structurally present but need never be selected.

### 2.2 Algorithm and diagnostics

Build adjacency once. After ordinary identity/endpoint checks, explicitly reject
self-edges and incoming Start edges. Detect cycles on the induced subgraph that
excludes Switch nodes and their incident edges. A remaining cycle is uncontrolled.
Do not accept an entire strongly connected component merely because it contains
one Switch: an internal action-only subcycle must still fail.

Use iterative traversal and existing cancellation checks. Topology work is
O(nodes + edges), aside from existing deterministic diagnostic ordering. Preserve
the 100-diagnostic cap. No path enumeration, iteration unrolling or database work
inside validator traversal. Binding analysis remains separately bounded below.

| Failure                                          | Code/path                                                                 |
| ------------------------------------------------ | ------------------------------------------------------------------------- |
| Uncontrolled cycle or direct self-edge           | GRAPH_CYCLE_DETECTED at ["edges", offending original index]               |
| Incoming Start                                   | START_NODE_HAS_INCOMING_EDGE at ["edges", original index, "targetNodeId"] |
| Missing/default/extra control port               | Existing ordinary/Switch port diagnostic                                  |
| First-use output unavailable                     | NODE_VALUE_BINDING_INVALID at the consumer binding                        |
| Declared IR minimum below required feature floor | RUNTIME_IR_MINIMUM_VERSION_INVALID at ["minimumRuntimeVersion"]           |
| Current build below valid effective minimum      | RUNTIME_VERSION_UNSUPPORTED at the existing executable-admission path     |

Run the existing deterministic DFS ordering over the filtered subgraph to select
uncontrolled back-edge diagnostics. Self-edges are diagnosed once by the explicit
check and excluded from that traversal. Keep original array indexes. Backend and
Runtime use the same fixture expectations and existing diagnostic sort/cap rules.

### 2.3 Source and version compatibility

Editor Graph schemaVersion remains 1; Runtime IR formatVersion remains 1. Node
and edge shapes do not change for loops. No loop flag, duplicated body, extra
capability string or new Node Definition is needed.

The first loop-capable Runtime version is **0.2.0**. For a graph containing a
directed cycle, both compilers set minimumRuntimeVersion to the maximum of 0.2.0
and all installed/frozen Node Definition minimums. Acyclic compilation preserves
its current minimum calculation. A future higher definition minimum still wins.

Executable admission derives the cycle feature requirement itself; it cannot
trust a hand-edited minimum of 0.1.0. T07 implements and tests that compatibility
logic with the existing injected build version; its normal build stays 0.1.1
and rejects loop starts safely. T08 aligns actual buildinfo, Makefile/default
version, runtime-info and runnable smoke/demo versions to 0.2.0 only after
repeated execution passes. This rollout clarification prevents validation-only
work from advertising unfinished execution; the required loop minimum is still
0.2.0. Existing supportedNodes shapes remain unchanged. See the
[T07 rollout contract](t07_runtime_loop_validation.md#6-safe-rollout-before-t08).

No later feature is advertised by the loop version alone. The approved
2026-12-02 target for T12–T24 is Runtime **0.3.0**, without per-task bumps.
[T12](t12_backend_post_delay.md) specifies the post-delay contract and feature
minimum; T13 owns Runtime support and its build/default update. Query handlers
and publisher messages also target 0.3.0 but must not be advertised before their
own implementation. Unsupported fields/handlers are rejected, not ignored.
Builds below 0.2.0 are not loop-compatible; historical loop-only minimums remain
0.2.0 rather than being raised merely because the target application changed.

## 3. Execution, bindings and retry identity

### 3.1 Runtime ownership and hot path

Admit/validate/decrypt once using the current path. Build node/route indexes once.
Each selected device retains its current sequential worker and group membership.
No goroutine, new RunGroup, whole-graph copy, compilation, package decrypt or
Backend request is created per iteration.

For each visit:

1. Check existing owner/control/authorization permissions.
2. Commit begin before handler dispatch, then invalidate this node's prior output.
3. Resolve ordinary inputs inside the attempt envelope; Switch resolves its
   value/reached operands lazily through the current invocation contract.
4. Invoke, validate output and decide retry or selected edge.
5. Commit outcome/next position/events using the existing checkpoint transaction.
6. Publish confirmed output/variable effects into current RAM state, then advance.

Begin currently precedes ordinary input invocation, while Switch resolves
reached operands lazily. Preserve that ordering and atomic publication.
Cancel per-attempt contexts/timers and release command resources promptly; never
defer them until a forever Run method returns.

### 3.2 Identity without a new visit table

Keep NodeAttempt's public shape: id, deviceExecutionId, sequence, nodeId,
attemptNumber, status and existing result/timestamps. A fresh visit has a fresh
UUID and attemptNumber 1; retry 2/3 has a new UUID and references the previous
attempt through the current internal predecessor field. No extra public visitId
or database visit table is required.

[T03's detailed contract](t03_repeated_visit_identity.md) adds an internal
ExpectedSequence to the worker/coordinator/begin request. It must equal the
checkpoint's existing LatestSequence before insertion; it is not a public field
or new stored column. This rejects stale requests after a return to the same
node, even when older attempt IDs are eventually pruned.

| Sequence | Node   | attemptNumber | Interpretation                |
| -------: | ------ | ------------: | ----------------------------- |
|       10 | Tap    |             1 | New visit                     |
|       11 | Tap    |             2 | Retry of sequence 10          |
|       12 | Switch |             1 | Next visit                    |
|       13 | Tap    |             1 | A new loop visit, not retry 3 |

T03 removes UNIQUE(device_execution_id,node_id,attempt_number) and its equivalent
insert guard. Preserve unique id, unique(device_execution_id,sequence), at-most-one
RUNNING attempt and latest-sequence/next-node ownership checks. Retain retry
eligibility and maximum 3 attempts per visit. Never reset the sequence after
pruning; protect the latest row used to allocate it. Sequence exhaustion follows
the existing persistence failure path, not wraparound.

Use an additive Goose migration preserving existing data and foreign keys;
do not edit the deployed initial migration or reset SQLite. Indexes must serve
latest-attempt lookup and cleanup references without history-length scans in
begin/finish. T03 verifies old duplicates/replays and unknown-commit read-back.

### 3.3 Output availability

Keep a single current output entry per node, not one entry per visit. Before
beginning a new visit's input work, invalidate that node's previous available
output only once permission to start the visit has been obtained. A denied or
parked-before-begin visit must not erase output. T08 places this at the confirmed
begin boundary, before invocation/resolution, so checkpoint failure cannot
pretend a visit happened. An eligible retry leaves it unavailable until success.

Publish replacement only after the success checkpoint is confirmed. Failure,
timeout or error-branch continuation cannot reveal that node's older value as a
fresh result. Self NODE_OUTPUT reads remain invalid. Flow variables are the
explicit way to retain a previous value before revisiting its producer.

Preserve authoring's success-edge bypass rule: if a consumer can be reached
from Start without crossing the producer's success edge, reject its NODE_OUTPUT
binding. Removing that success edge and checking reachability still terminates
with a visited set on cyclic graphs. Cache one analysis per producer. Do not
assume an earlier iteration has run on the first visit. Runtime retains its
existing missing/type failure behavior for bindings that cannot resolve.

Flow values remain per device execution; Global values remain per RunGroup,
not machine-wide or durable across runs. Preserve existing read/write concurrency
semantics. Switch resolves its selected input/reached operands for that visit;
another device may change a Global value before a later visit. No cross-device
transaction or Global lock held through Android commands is added.

### 3.4 Controls and side-effect safety

Pause uses existing group safe-boundary semantics: a current attempt can finish
before Pause settles. Resume preserves position/retry state and RAM; it does not
recreate the run. Cancel and owner shutdown propagate through blocking work.
Crash/restart marks unfinished work INTERRUPTED and never restarts the loop.

Keep permission checks before begin and dispatch. Protected refresh/budget/expiry
rules apply even to control-only cycles; no per-node network renewal or lease
request. Forever is not forever authorization. Ambiguous device action outcomes
are not made retryable by this feature. Bindings/error routes and each node's
existing timeout/retry policy still decide the ordinary outcome.

## 4. Bounded storage using the existing maintenance path

### 4.1 Retention roots and defaults

The retained event journal is the root of recent attempt history. This replaces
the assignment plan's previously undecided independent attempt-window setting.
An attempt is eligible for hard deletion only when all are true:

- It is finalized.
- No retained execution event references it.
- No committed/staged artifact references or pending checkpoint reconciliation
  need it.
- It is not the latest attempt required by that device's checkpoint or retry.

There is no independent 10,000-attempt limit, seven-day purge or delete-on-finish
policy. Keep group/device summaries, idempotency and Product provenance/renewal
receipts. They grow with new runs, not with every visit. Protected checkpoint
rows and artifact references explain why attempt count is not identical to event
count.

| Setting                                         |                     T01 value | Purpose                                                           |
| ----------------------------------------------- | ----------------------------: | ----------------------------------------------------------------- |
| Retained events globally                        |             10,000, unchanged | Shared recent replay window across runs/devices/messages          |
| Event delete batch                              |                512, unchanged | Reuse existing bounded event pruning/floor                        |
| Attempt delete batch                            |                           128 | Short eligible-row transactions                                   |
| Metadata maintenance coalescing interval        |                      1 second | At most one normal scheduled pass per interval; signals coalesce  |
| Delay between catch-up batches                  |                        100 ms | Yield to execution/control work while behind                      |
| Transient maintenance retry interval            |                      1 second | No error busy-loop                                                |
| Consecutive transient maintenance failure limit |                             3 | Escalate through owned component failure after bounded retries    |
| Artifact storage budget                         |                       256 MiB | Physical owned PNG bytes, including staged/deferred-removal files |
| Artifact file-count budget                      |                         1,024 | Also bounds metadata and tiny-PNG file proliferation              |
| Artifact eviction batch                         |                      16 files | Bounded file work outside SQLite write locks                      |
| Message text size, future T20                   | 1,024 UTF-8 bytes per outcome | Bounded plain-text disclosure                                     |

These are internal shared constants in implementation, not new per-node inputs
or a new max-devices configuration. Preserve current output/event validation
bounds (16 KiB class), 512 variables/scope, 64 KiB/value, 1 MiB/scope and 16 MiB
per screenshot. Serialized outcome envelopes must still fit their actual event
limit; a maximum-sized output is not permission to overflow the envelope.

### 4.2 Scheduling and query work

Extend the existing EventRetention lifecycle rather than introduce a second
database or unowned cleanup goroutine. A normal pass is events, eligible artifact
work if needed, then attempts. Each category uses its own bounded batch; no
transaction waits on filesystem deletion, HTTP or ADB. Coalesced wake signals
do not accumulate one queue entry per event. Catch-up batches yield between
transactions. Service cancellation joins maintenance before the store closes.

Use deleted events' attempt references as candidates where practical, plus a
bounded paged reconciliation sweep for startup, lost candidates and formerly
protected rows. Do not retain an unbounded candidate list. Add a reference index
on execution_events(node_attempt_id) and preserve the artifact attempt unique
index; use the device/sequence index for latest-row protection. Inspect query
plans on representative data. No full-history scan on every node/commit.

Eligibility is checked in the deletion transaction under existing storage/writer
coordination. Never delete an event to make one attempt fit an independent quota.
Advance the existing replay floor atomically with event pruning. Attempt pruning
does not reset event watermarks, alter current output RAM or reuse sequences.

### 4.3 Artifact budget and crash-safe removal

T05 accounts for actual owned file bytes/count, including unsuccessful removal;
deleting metadata does not instantly free its budget. Before staging a new PNG,
reserve its actual size/count and try eligible oldest-first eviction. Do not
evict staging/current checkpoint work or files with active download handles.
When no eligible capacity exists, fail the screenshot through the existing
PERSISTENCE_FAILED command outcome; do not store without accounting or queue
unbounded images waiting for space. This is resource pressure, not a device limit.

Use the existing artifact publication lock/ownership checks to mark a committed
eligible artifact unavailable by removing metadata, commit, then unlink its
owned file outside the database transaction. A failed unlink is a counted orphan
for bounded retry/reconciliation, not an unbounded RAM queue. On restart use
existing filesystem reconciliation before admitting new screenshots and rebuild
accounting from owned files. Never follow arbitrary symlinks or delete external
paths. T05 must cover Windows open-handle behavior and join downloads/maintenance
correctly; it cannot assume Linux unlink behavior on every host.

Expired/missing artifacts return the existing not-found projection. A retained
attempt can still contain an expired artifactId: it is historical evidence, not
an infinite file-retention promise. Files referenced in Flow variables also do
not acquire permanent disk pins. In-flight acquisition/open/removal must be
serialized so metadata is not handed out as an available new download after
expiration. Disk write failures and integrity failures follow existing storage
safety behavior, without replaying the Android action.

### 4.4 History API and failure visibility

Keep attempt endpoint/queries/ordering. Add two fields to its response:

```json
{
  "attempts": [],
  "nextAfterSequence": null,
  "historyTruncated": true,
  "firstRetainedSequence": 9001
}
```

firstRetainedSequence is the minimum retained sequence, or null if no attempt
has existed. historyTruncated is true if the earliest retained sequence is
greater than 1 or a gap exists within the range the page covers. This field
describes retention visible to this request, not a durable lifetime audit flag.
It reports
pruned detail, not failure of current execution. T04 must compute this using
bounded indexed queries and page sequences. For a partial page after a gap,
include gaps from the requested afterSequence to the returned rows; never claim
that every retained range is a contiguous prefix. A request with afterSequence 0
starts at the oldest retained row without an HTTP error. SSE keeps its existing
410 EVENT_CURSOR_EXPIRED and snapshot-repair behavior.

Log maintenance operation, batch count/duration, removed rows/bytes and safe error
reason. Do not log graphs, variables, text values, XML or credentials. Expected
shutdown cancellation is not a maintenance failure. Retry a classified transient
failure up to 3 consecutive times; successful maintenance clears that counter.
Unclassified integrity/I/O failures fail the owned maintenance component rather
than continue growing silently. On retry exhaustion use the same supervisor stop
path. No forced database/file deletion is a recovery strategy. A storage-error
stop must not re-dispatch uncertain actions and must preserve existing deadline
and crash-recovery guarantees.

## 5. Performance workload and release targets

### 5.1 Baseline and reproducibility

T02 records machine/CPU/RAM, OS/filesystem, power mode, Go/runtime build, SQLite
settings, ADB binary/device, graph hash, payload sizes, worker/SSE counts and
test duration. Use a disposable fresh store, never production data. Current
0.1.0 rejects loops, so baseline uses existing valid acyclic/controlled fixtures
with fresh IDs; real-loop throughput is recorded only after T08.

Measure separately: handler/ADB time, begin/finish queue and transaction time,
event delivery, maintenance, allocations/live heap, database/WAL and artifact
bytes. Profile only measured bottlenecks. Keep settings comparable; do not use
race-instrumented runs as performance evidence. Focused repeated benchmarks and
real-device observations answer different questions and must be labeled.

### 5.2 Named workload matrix

| ID  | Workload                                                         | Required evidence                                                                  |
| --- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| W1  | One real Android endpoint, unpaced absolute-pixel Tap/Switch     | Correct action rate and complete checkpoint/ADB breakdown                          |
| W2  | Five independent controlled device workers, 2 cycles/second each | Writer/cleanup contention and per-device isolation; not proof of five real devices |
| W3  | Same W2 with real independent devices when available             | Host-specific capacity evidence, otherwise explicitly pending                      |
| W4  | At least two Switch nodes in a pure control cycle                | Cancellation/fair scheduling and no iteration-sized RAM state                      |
| W5  | Repeated screenshot body and retained/downloaded artifacts       | Byte/count capacity, eviction, pinned reads and recovery                           |
| W6  | W1/W2 with zero, one and two SSE consumers; history reads        | Slow-consumer isolation, replay expiry and API latency                             |
| W7  | 500-node/1,000-edge near-limit valid/invalid fixtures            | Bounded compilation/validation; no cycle enumeration                               |
| W8  | Failure/error-branch/retry, Pause/Resume, Cancel and owner loss  | No unsafe replay; control behavior while maintenance is active                     |

Pace W2 in the test harness, not by adding Delay nodes or a production loop
limiter. Avoid duplicate real serials pretending to be independent devices.
W1 uses absolute coordinates to isolate loop overhead; percentage/selector Tap
cost is separately measured under the existing targeting contract, not silently
cached or excluded when reporting those modes.

### 5.3 Targets fixed before measurements

| Metric                                         | Release target on the named healthy test host                                                                                 |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| W1 sustained action throughput                 | At least 5 confirmed Tap cycles/second over a 60-second unpaced sample after warm-up                                          |
| W2 controlled workload                         | All five workers sustain the requested 2 cycles/second; no worker starved by cleanup                                          |
| W1 begin/finish transaction latency            | p95 at most 25 ms for each transaction, including its writer wait reported separately                                         |
| Snapshot/history/action-acceptance API latency | p95 at most 250 ms during W1/W2; accepted action is distinct from settled Pause                                               |
| Cancel in Tap loop                             | Settled within 2 seconds under healthy ADB/storage; test stalled commands separately against existing deadlines               |
| Owner shutdown                                 | Completes within configured existing shutdown deadline, with no later dispatch                                                |
| Normal maintenance transaction latency         | p95 at most 25 ms; no long file work inside the writer transaction                                                            |
| Healthy steady event backlog                   | At most 1,024 beyond the 10,000 target plus one atomic admission/control burst; backlog must drain, not grow indefinitely     |
| Eligible unreferenced attempt backlog          | At most 1,024 after warm-up, excluding explicitly protected/reference-pinned rows                                             |
| Fresh W1/W2 Tap/Switch database plus WAL       | At most 64 MiB after warm-up and during soak; excludes PNGs and pre-existing histories, not a product-wide DB quota           |
| Live heap after warm-up                        | Last-hour median no more than max(16 MiB, 10 percent) above first steady-hour median under unchanged workload/consumer counts |
| Sustained observation                          | 8-12 hours; no increasing retained-row/file trend or cleanup backlog, and controls still pass near the end                    |

These are chosen MVP goals, not claims that the current host already meets them.
If T02/T11 fails, record the cause and propose the smallest change or an explicit
target revision. Do not lower targets after the test without review, claim a
fixture is real-device proof, or add a fixed delay/device ceiling to hide it.
Native Windows execution/storage acceptance is required for a Windows-ready
claim; cross-compilation is recorded separately.

### 5.4 Cost and boundedness model

A steady Tap/Switch cycle has two attempts, four durable begin/finish commits
and approximately six events before messages/retries/controls. Five devices at
two cycles/second produce about 20 visits, 40 commits and 60 events/second. A
10,000-event window then spans approximately 167 seconds, not a full night.
This is arithmetic, not a measured capacity result.

With event-root cleanup, retained attempt rows are bounded by the union of
event-referenced attempts, latest/protected attempts, artifact-referenced attempts
and the eligible deletion backlog. Device count remains a scaling factor, not
a configured ceiling. Artifact bytes/count have independent bounds above.
Current output RAM scales with nodes * bounded output size * devices; retained
variables and workflow inputs also count. Neither expression includes iterations.

Count limits alone do not predict actual disk size: include output/error payloads,
indexes, SQLite pages and WAL, plus owned PNGs. Deleted pages may remain reusable
inside the main file. Track page_count/freelist_count and actual file sizes;
never VACUUM after every node. Permanent summaries/pre-existing data are measured
separately. Disk bytes written and retained bytes are different metrics: pruning
does not remove the cost of writing begin/finish or every event.

### 5.5 Performance choices

| Choice                                                               | Decision                                                                                      |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Reuse indexed node/routes and replace latest outputs                 | Required now                                                                                  |
| Shared bounded maintenance and no per-node success console log       | Required now; keep safe failure diagnostics                                                   |
| One worker/device with current SQLite serialization                  | Starting design; measure contention rather than adding writers blindly                        |
| Compile Switch rules once                                            | Reuse prepared immutable contracts where safe; do not change lazy operand semantics           |
| Skip Switch checkpoints or batch several actions into one checkpoint | Separate proposal only if measurements fail; changes current monitoring/uncertainty contracts |
| RAM-only execution or relaxed SQLite synchronous setting             | Not part of this spec; explicit review required                                               |
| ADB shell forever loop or repeated commands hidden in Tap            | Rejected here: bypasses per-node controls/authorization/outcome visibility                    |
| Fresh screenshot/XML capture or screen-size work                     | No new loop-level caching; preserve current targeting semantics and measure separately        |

No new permanent log file is added. If Studio/Launcher captures stdout to a file,
that owner needs bounded buffering/rotation; Runtime journal retention does not
rotate a separate external file. T11 records stdout volume for repeated failures.

## 6. Shared fixtures and observable expectations

These are documentation fixtures to turn into existing test helpers under the
owning repo's test-approval rules. Creating this spec does not add executable
tests or claim any fixture passes the current cycle-rejecting implementation.

| ID  | Fixture                                                                | Expected result after implementation                                                  |
| --- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| F01 | Appendix A forever Tap/Switch                                          | Compiles with minimum 0.2.0; repeats until Cancel/owner stop/authorization fence      |
| F02 | F01 changed to the finite Flow flag procedure below                    | One body execution, then End and SUCCEEDED                                            |
| F03 | At least 10,000 visits in controlled F01                               | Fresh UUIDs/increasing sequence; retry number remains 1 when no retry; RAM stays flat |
| F04 | Same graph, one retryable safe failure then success                    | Only that visit gets retry 2; next visit restarts at 1                                |
| F05 | Producer success, later revisit fails, consumer takes error route      | Previous output unavailable; no stale value accepted as fresh                         |
| F06 | Consumer before first producer success, even though later loop returns | NODE_VALUE_BINDING_INVALID                                                            |
| F07 | Action-only A to B to A                                                | GRAPH_CYCLE_DETECTED                                                                  |
| F08 | Component contains a Switch plus a separate A/B subcycle               | GRAPH_CYCLE_DETECTED; containing a Switch is insufficient                             |
| F09 | Switch self-edge, return into Start, End outgoing edge                 | Respective section 2 diagnostics; no crash/hang                                       |
| F10 | Valid cycle with two Switch nodes                                      | Accepted if ordinary structural/binding rules hold                                    |
| F11 | Forged cyclic IR minimum 0.1.0                                         | RUNTIME_IR_MINIMUM_VERSION_INVALID; no dispatch                                       |
| F12 | Current build 0.1.0, compiled loop minimum 0.2.0                       | RUNTIME_VERSION_UNSUPPORTED; no dispatch                                              |
| F13 | Event pruning followed by attempt pruning while RUNNING/PAUSED         | Current checkpoint protected; no reset/redispatch; history reports missing ranges     |
| F14 | Artifact budget full, no eligible eviction; unlink/commit interruption | Bounded files; explicit outcome/recovery, no false-success artifact                   |
| F15 | Cancel/owner loss/expiry during command and during cleanup             | Existing safe settlement, no later dispatch and no old-run restart                    |
| F16 | T11 matrix with consumers and near-limit graph                         | Section 5 targets, environment evidence and limitations recorded                      |

F02 uses only existing nodes: Start -> Set Variable FLOW continue_run=true ->
Switch(value=FLOW continue_run, EQ literal true) -> Tap -> Set Variable FLOW
continue_run=false -> Switch; default goes to End. Give every added node/edge a
fresh UUID. Both Set Variable bindings.value are LITERAL booleans. This requires
no arithmetic, increment node, selector node or new feature. Record the trace
Start, initialize, Switch, Tap, clear, Switch, End.

F03/F05/F14 use controlled existing invocation/storage fixtures, never an invented
production node type. Type/output/attempt validation is not bypassed just to
manufacture a loop test. Actual Android screenshot output uses the existing
artifact staging contract. Replay the same run requestId and verify no second
dispatch; use a new requestId for a genuinely new run.

### Game feasibility record

| Evidence                              | Current conclusion                                                                                                           |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| User supplied game screenshot         | Supports the repeated-action use case only                                                                                   |
| Actual game UI hierarchy/resource IDs | Not supplied or inspected for this task                                                                                      |
| Coordinate Tap feasibility            | Existing Tap was previously tested by the user; current target game's coordinates/device behavior still require a live check |
| Reading the displayed money value     | Unverified; a rendered game label may have no resource ID                                                                    |
| Effect on loop delivery               | Does not block coordinate loops; no OCR/selector success claimed                                                             |

The assigned tester captures the target game's UI hierarchy and records usable
IDs/text, or records that none exist. Keep raw screenshots/XML/device content
out of general logs and customer events. Native Windows/game access remains
environment evidence, not a fabricated completed T01 check.

## 7. Downstream feature boundaries fixed by T01

These decisions prevent conflicting schemas while keeping loop implementation
independent. Their implementation and feature-version publication remain in
T12-T22; no fields are added to current code by writing this section.

| Feature             | Contract direction                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Post-delay          | Optional common postDelayMs integer, 0..300000; absent/zero omitted by compiler and means none. After committed success before successor, outside timeout/retry. End has no successor so ignores post-delay. A Delay node with post-delay waits its duration plus that explicit delay.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Post-delay Pause    | Store deadline in existing RAM continuation; paused time counts, Resume waits only remaining duration and never repeats completed action. Cancel/expiry interrupts. No SQLite continuation snapshot.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Read Text           | Proposed android.read_text, selector_id input, text string output from exactly one visible match; empty/missing text attribute yields empty string, missing/ambiguous match fails. No currency/number conversion or content-description fallback. T15 supplies the shared adapter; T16/T17 define/implement the node.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Check Element       | Replaces separate Exists and Wait Element proposals with android.check_element: selector_id, optional waitMs default zero, exists boolean. Zero means one fresh capture; positive wait starts immediately, then waits 2 seconds after each unsuccessful completed probe. Any visible match is true; valid search-window absence is false. Transport/XML/overall attempt-timeout failures remain errors. One attempt/event outcome, not one per probe. Existing boundary Pause/Cancel semantics. T16 pins waitMs 0..300000, Check default timeoutMs 330000, and T18 capture cap 30000 ms. Search expiry during capture returns false only after an earlier valid absence; initial capture expiry, real capture failure and overall attempt expiry remain errors. T18 implements the two-second-gap policy. |
| Publisher messages  | Optional common messages.success/messages.failure plain text; max 1024 UTF-8 bytes each, valid UTF-8, no NUL. Empty means absent and is omitted. Static text only; no interpolation/expression/HTML rendering. Success once after commit; failure after retries/handled error decision; Cancel/expiry stay lifecycle signals.                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Customer disclosure | Intentionally public text, no raw node/coordinates/outputs/errors. Safe PUBLISHER_MESSAGE event through same bounded journal; Development support T22, Product delivery only implemented J13/T24. It is not a handler return value or another log table.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| UI wording          | Command success is not business/UI success. Put confirmation text on a verification node when that is what it proves. Messages are disabled by default, including high-rate Tap.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Wait Variable       | H6-H8 still deferred at lowest priority                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

T16 publishes exact supported query-node error/default contracts with definitions
and handlers; there is no permission to mark them executable in the catalog
before support exists. Loop release must not wait for these new nodes or message
transport. T20 carries the public message shape into the J13 spec before code.

## 8. Implementation ownership and acceptance record

| Task    | Main source locations and responsibility                                                                                                                                                                                                                                                                                         |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| T02     | [SQLite setup](../../a2matex-runtime/internal/platform/sqlitestore/store.go), [checkpoint writer](../../a2matex-runtime/internal/services/checkpoint.go), existing runner/ADB fixtures: baseline only                                                                                                                            |
| T03     | [Initial constraints](../../a2matex-runtime/internal/platform/sqlitestore/migrations/20261105065253_initial_execution_store.sql), new Goose migration, [checkpoint repository](../../a2matex-runtime/internal/repositories/execution_checkpoint.go), [begin guards](../../a2matex-runtime/internal/services/checkpoint_begin.go) |
| T04     | [Maintenance worker](../../a2matex-runtime/internal/services/event_retention.go), [event pruning](../../a2matex-runtime/internal/repositories/execution_event_retention.go), [history repository](../../a2matex-runtime/internal/repositories/execution_history.go), reference index/migration, API DTO/guide                    |
| T05     | [ArtifactService](../../a2matex-runtime/internal/services/artifacts.go), [artifact store](../../a2matex-runtime/internal/platform/artifactstore), [artifact repository](../../a2matex-runtime/internal/repositories/artifacts.go) and download ownership                                                                         |
| T06     | [Backend topology](../../a2matex-be/src/routes/workflow-validation/validator/editor-graph.validator.ts), [binding analysis](../../a2matex-be/src/routes/workflow-validation/validator/node-binding.validator.ts), shared live/frozen compiler                                                                                    |
| T07     | [Runtime topology](../../a2matex-runtime/internal/validation/topology/validator.go), source/IR validators and local compiler; version source/runtime-info                                                                                                                                                                        |
| T08     | [Runner](../../a2matex-runtime/internal/execution/runner/runner.go), [output/continuation checks](../../a2matex-runtime/internal/execution/runner/state.go), coordinator and existing lifecycle gates                                                                                                                            |
| T09/T11 | Existing SQLite/runner/API/process fixtures and approved measurement harness; actual Android/manual evidence                                                                                                                                                                                                                     |
| T10     | Studio-owned connection commands, document schema, validator and test-run integration                                                                                                                                                                                                                                            |

T01 is specification-complete when its policy/fixtures/source map are reviewable.
Its game XML evidence remains explicitly pending and does not block coordinate
loops. T02 records baseline rather than filling that gap with invented numbers.
Use this record when implementing downstream tasks:

```text
Task / assignee / build:
Environment / actual or controlled devices:
Files changed / reviewed migration:
Fixture IDs and test observations:
Measured rate / p95 / heap / database-WAL / artifacts / backlog:
Controls / failure-recovery evidence:
Unverified environments or game features:
Acceptance decision:
```

**Release gates:** functional loop API requires T03-T09 with retention; publisher
authoring additionally requires T10; overnight-ready requires T11. Existing
seven-day run deletion, new device ceilings, OCR, rapid ADB macro mode, persisted
scoped variables and restart-resume are excluded. Do not broaden implementation
into later features simply because their schema direction is documented here.

## Appendix A. Ready-to-copy forever-loop compilation request

This is the intended accepted source after T06/T07, not a request current 0.1.0
will accept. Send to the existing workflow-compilation endpoint. Edit x/y for a
harmless target on the selected device. All graph/rule identities are UUIDs.
No device is selected or command dispatched by compilation.

```json
{
  "editorGraph": {
    "schemaVersion": 1,
    "entryNodeId": "11111111-1111-4111-8111-111111111111",
    "nodes": [
      {
        "id": "11111111-1111-4111-8111-111111111111",
        "type": "flow.start",
        "config": {},
        "bindings": {},
        "errorPolicy": "STOP",
        "editor": { "x": 0, "y": 0 }
      },
      {
        "id": "22222222-2222-4222-8222-222222222222",
        "type": "flow.switch",
        "config": {
          "rules": [
            { "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa", "operator": "EQ" }
          ]
        },
        "bindings": {
          "value": { "kind": "LITERAL", "value": true },
          "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa": {
            "kind": "LITERAL",
            "value": true
          }
        },
        "errorPolicy": "STOP",
        "editor": { "x": 200, "y": 0 }
      },
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "type": "android.tap",
        "config": { "targetMode": "ABSOLUTE_PIXELS" },
        "bindings": {
          "x": { "kind": "LITERAL", "value": 100 },
          "y": { "kind": "LITERAL", "value": 100 }
        },
        "retryPolicy": { "maxAttempts": 1, "delayMs": 0 },
        "errorPolicy": "STOP",
        "editor": { "x": 400, "y": 0 }
      },
      {
        "id": "44444444-4444-4444-8444-444444444444",
        "type": "flow.end",
        "config": {},
        "bindings": {},
        "errorPolicy": "STOP",
        "editor": { "x": 400, "y": 200 }
      }
    ],
    "edges": [
      {
        "id": "55555555-5555-4555-8555-555555555555",
        "sourceNodeId": "11111111-1111-4111-8111-111111111111",
        "sourcePort": "success",
        "targetNodeId": "22222222-2222-4222-8222-222222222222"
      },
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "sourceNodeId": "22222222-2222-4222-8222-222222222222",
        "sourcePort": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "targetNodeId": "33333333-3333-4333-8333-333333333333"
      },
      {
        "id": "77777777-7777-4777-8777-777777777777",
        "sourceNodeId": "33333333-3333-4333-8333-333333333333",
        "sourcePort": "success",
        "targetNodeId": "22222222-2222-4222-8222-222222222222"
      },
      {
        "id": "88888888-8888-4888-8888-888888888888",
        "sourceNodeId": "22222222-2222-4222-8222-222222222222",
        "sourcePort": "default",
        "targetNodeId": "44444444-4444-4444-8444-444444444444"
      }
    ]
  },
  "inputSchema": {
    "type": "object",
    "properties": {},
    "required": [],
    "additionalProperties": false
  }
}
```

The resulting loop IR has minimumRuntimeVersion at least 0.2.0. Admission still
requires ready selected devices, compatible handlers, authenticated APIs and
valid inputs. Use a fresh requestId to start; repeating that requestId observes
the same run. Cancel/owner shutdown is the normal exit for this literal-true graph.
