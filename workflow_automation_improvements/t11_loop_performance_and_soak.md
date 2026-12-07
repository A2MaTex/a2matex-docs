# T11 — Loop performance, storage and sustained-run acceptance

## Overview

T11 answers whether the implemented loop can keep running without accumulating
iteration-sized RAM, attempt history or screenshot files, while remaining
responsive to monitoring and user controls. T03–T10 provide the execution,
retention and Studio behavior. T11 measures those paths; it does not add another
loop engine or change how workflows execute.

Start one workflow, repeatedly visit the same body/Switch nodes, observe actual
commits and cleanup, then Pause/Resume/Cancel the same run. Short measurements
identify regressions promptly. A separately invoked 8–12-hour run establishes
sustained evidence; short tests cannot establish overnight readiness.

```mermaid
flowchart TD
    Q[QA chooses workload and isolated store] --> H[Opt-in measurement harness]
    H --> R[Existing Runtime runner and lifecycle]
    R --> D[Controlled adapter or explicitly selected Android device]
    R --> P[Real SQLite checkpoints and retention]
    R --> A[Existing HTTP snapshots, history and controls]
    P --> M[Bounded metric samples and storage snapshots]
    A --> M
    D --> M
    M --> G{Targets and controls pass?}
    G -->|No| F[Record failing evidence and propose focused fix]
    G -->|Short checks only| S[Functional performance evidence; soak pending]
    G -->|Sustained evidence complete| E[Accept named host and workload]
    W[Native Windows and Studio walkthrough] -. Separate evidence .-> E
```

**Status — 2026-11-30: Harness implemented; controlled Linux checks verified.** The three
opt-in modes and focused acceptance checks are implemented. The controlled short
measurement is recorded in [the results report](t11_results.md); real Android,
native Windows and the 8–12-hour soak remain separate pending evidence. Runtime
remains **0.2.0 through T11**. T10 automated Studio checks and managed Linux
startup pass; GUI acceptance is still separate. Existing T09 controlled loop
acceptance is functional evidence, not measured performance or overnight proof.

Sources: [T01 targets, section 5](t01_contracts_and_acceptance.md#5-performance-workload-and-release-targets),
[T02 baseline](t02_baseline.md), [T04 attempt cleanup](t04_completed_attempt_cleanup.md),
[T05 artifacts](t05_artifact_retention.md), [T08 repeated visits](t08_repeated_runtime_visits.md),
[T09 acceptance](t09_loop_acceptance_and_api_demo.md),
[T10 Studio](t10_studio_loop_authoring.md) and the
[assignment plan](../workflow_automation_improvements_plan.md).

## 1. Deliverables and boundaries

| Deliverable                | Required result                                                                                                                     |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Comparable baseline rerun  | Repeat the existing T02 cases and units on the current checkout; retain the original report                                         |
| Repeated-visit measurement | One run/device identity revisits fixed nodes, with actual checkpoint and retention services                                         |
| HTTP observations          | Exercise authenticated loopback snapshot/history/control requests and real SSE framing, separately from repository timings          |
| Storage/RAM observation    | Bounded sampling distinguishes retained storage, reusable SQLite pages, write volume, live heap and allocation churn                |
| Sustained mode             | Explicit opt-in, controlled duration, clean cancellation and inspectable output; never part of ordinary `go test ./...`             |
| Acceptance report          | Host/build, workload/graph identity, commands, thresholds, results and remaining evidence, without credentials or protected content |

Production engine, schema, config and API contracts stay unchanged. No dependency,
new public metrics/pprof endpoint, permanent telemetry service, device ceiling,
seven-day purge, automatic post-delay or new node belongs here. Keep SQLite WAL
and synchronous settings unchanged. Do not skip checkpoints, batch several
actions into one outcome, cache selector results or hide an ADB repeat loop in
Tap to improve a measurement.

Normally this task changes test/benchmark support, a small example if needed and
the evidence report. A production defect discovered during measurement is
reported with its source and smallest proposed fix before expanding scope.

## 2. Existing code and minimal implementation map

Paths are relative to `a2matex-runtime/`. Reuse existing package fixtures rather
than build a second composition framework.

| Source                                                                          | What already exists                                                                                          | T11 work                                                                                                                           |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| `internal/execution/runner/runner_bench_test.go`                                | Four acyclic cases, real checkpoint/repository wrappers, bounded latency samples, allocation/storage metrics | Keep case names and per-run units; rerun for comparison. Reuse small instrumentation patterns for cyclic workloads                 |
| `internal/execution/runner/runner_integration_test.go`                          | Repeated visits with cleanup/authorization fence and a pure Switch cancellation fixture                      | Reuse graph and checkpoint expectations; do not duplicate the 10,000-visit correctness test                                        |
| `internal/api/start_test.go`                                                    | Source compilation, real SQLite/lifecycle, loop controls through handlers                                    | Reuse wiring for a real loopback `httptest.Server`, HTTP clients and independent event consumers                                   |
| `internal/services/productrun/renewal_test.go`                                  | `TestProtectedLoopRenewalPauseAndExpiry`                                                                     | Reuse signed fixtures for renewal/expiry checks; do not invent unlimited grants or require live Backend for controlled performance |
| `internal/supervisor/execution_shutdown_test.go`                                | Managed process, owner shutdown/loss and persistent dispatch evidence                                        | Reuse owner-stop assertions while a loop is active; measure against the loaded shutdown deadline                                   |
| `internal/services/event_retention.go`, `artifact_retention.go`                 | Shared bounded maintenance and retry/failure lifecycle                                                       | Keep maintenance enabled during observations; wrap boundaries only in test wiring                                                  |
| `internal/repositories/execution_attempt_retention.go`, `artifact_retention.go` | Eligibility, protected references, file/byte accounting                                                      | Reuse predicates and counters for backlog interpretation; never delete rows manually to make a run pass                            |
| `examples/t09/` and `integration/workflow_loop_manual_test.md` in the docs repo | Editable compile/run bodies and Postman sequence                                                             | Reuse finite/forever examples. Add only the absolute-pixel/screenshot/control fixture missing from the measurement matrix          |

The implementation uses three test files in the existing API package:

- `loop_performance_test.go`: mode selection, workloads, thresholds and the three
  focused acceptance groups.
- `loop_performance_fixture_test.go`: existing-service composition, test adapters,
  checkpoint wrappers, HTTP/SSE clients and owned shutdown.
- `loop_performance_metrics_test.go`: bounded distributions, periodic storage/
  process samples and CSV/JSON evidence.

This split keeps fixture and measurement support out of production packages and
avoids one monolithic scenario file. No measurement API is exposed. Runner-only
baseline benchmarks remain in the existing runner benchmark file.

The three implemented opt-in test entry points are:
`TestLoopPerformanceShort`, `TestLoopPerformanceSoak` and
`TestLoopPerformanceAndroid`. They must immediately skip without their explicit
environment gate. Ordinary correctness suites and race checks remain fast.
The [Linux/Windows usage guide](../../a2matex-runtime/examples/t11/README.md)
explains commands, result files, counters and completion boundaries.

## 3. Workload matrix and scheduling

All cyclic fixtures use the accepted Switch/return-edge policy, structural
default-to-End route and existing catalog contracts. Compile/validate the source
before timing execution. Reuse immutable prepared contracts; no compilation per
visit. Keep a fixed run group, members and graph through the measurement window.

| ID  | Setup                                                                                               | Main observation                                                                           |
| --- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| W1  | One explicitly selected Android endpoint; absolute-pixel Tap → Switch → Tap, unpaced, maxAttempts=1 | Confirmed Tap rate, handler/ADB and checkpoint breakdown; visible device effect separately |
| W2  | Five distinct controlled adapters; Tap/Switch, each requested at 2 cycles/s                         | Per-worker rate, shared-writer contention, cleanup fairness and isolated RAM               |
| W3  | Same selection on real independent devices, when available                                          | Actual host/device capacity; five logical adapters are not five-device evidence            |
| W4  | Two Switch nodes on a valid pure control cycle; another worker/API reader active                    | No deadlock/starvation, bounded state and Cancel/owner-stop responsiveness                 |
| W5  | Screenshot/Switch cycle with valid changing PNGs; retained and slow downloaded files                | Both capacity limits, eviction, pinned/deferred files and released attempt references      |
| W6  | W1/W2 with zero, one and two actual SSE consumers plus history/snapshot reads                       | HTTP latency, slow-reader isolation, cursor expiry and reconnect                           |
| W7  | Valid controlled and invalid action-subcycle graphs up to 500 nodes/1,000 edges                     | Bounded validation/compilation, actionable rejection; no cycle enumeration                 |
| W8  | Repeat/error-branch/retry plus controls, disconnect and protected renewal/expiry                    | Correct state and no unsafe redispatch while maintenance is active                         |

Use the W1/W2 Tap/Switch cases as the anchor performance measurements. Run three
independent 60-second measured windows after short warm-up; record each result
and its sample count, not just the best. Rerun only a failed/noisy case when an
identified environmental cause or code change warrants it. Do not run benchmarks
concurrently with builds, race checks or other benchmarks.

W2 pacing belongs in the controlled test adapter and is cancellation-aware. It
must not introduce Delay nodes, production timers or a new scheduler limit.
Count a completed cycle when its Tap and routing Switch have confirmed success.
Choose a monotonic schedule; record lateness/missed slots instead of bursting to
conceal a backlog. After excluding boundary-crossing partial cycles, each worker
must complete its requested schedule with at most one cycle of window-boundary
rounding; report all five rates, never only an aggregate average.

Reuse existing focused tests for W8 and capacity correctness; add only missing
combined observations. Do not run every fault on every matrix combination.
W7 records time/memory and graph size but introduces no invented numeric SLA.
W3, actual Studio walkthrough and native Windows evidence may be assigned to
other members and remain explicitly Pending until provided.

## 4. Measurement contract

### 4.1 Time and identity

Use monotonic elapsed time for rates, latency and sampling. Wall-clock UTC is
for report correlation only. Record build version/commit/dirty state, fixture
hash, OS/filesystem, CPU/RAM/power mode, Go version, GOMAXPROCS, SQLite PRAGMAs,
ADB/device identity class, worker/consumer counts and whether the runtime is a
test process or a built agent. Do not compare unlike units:

- T02 one operation is an entire newly admitted acyclic run.
- A loop cycle is Tap plus Switch; a visit is one node invocation, including
  control nodes. Retries add attempts and are counted separately.
- A successful ADB exit confirms command completion according to the handler
  contract. It does not prove a game's balance changed or UI navigation finished.

### 4.2 Metrics and instrumentation boundaries

| Metric                   | Boundary and interpretation                                                                                                                                                 |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tap/cycle/visit rate     | Count confirmed outcomes in the measured window; separate per-device and aggregate values, errors and retries                                                               |
| Begin/finish p50 and p95 | End-to-end checkpoint call, including writer wait; additionally time repository transaction and SQL callback where available                                                |
| Writer wait              | Measure the real acquisition boundary through test instrumentation if accessible; otherwise mark unavailable. Never subtract two p95 values and label that mutex/fsync time |
| HTTP p50/p95             | Client request start through complete bounded response body; separate snapshot, history and action acceptance, HTTP status and timeouts                                     |
| Control settlement       | From sending action until target snapshot state; distinct from HTTP 202 acceptance. Owner stop ends at child exit and no later dispatch                                     |
| Maintenance              | Pass/transaction elapsed time, rows/files examined/deleted, eligible backlog, failures/retries and oldest observed eligible backlog age                                     |
| Memory                   | Live Go heap, cumulative allocation counters, goroutine count and process RSS where available; record test/observer contribution                                            |
| CPU and writes           | Process CPU time/utilization and OS write-byte counters where available; emulators are separate processes. Missing platform counters are explicit, never zero               |
| SQLite                   | Physical main/WAL/SHM sizes separately; DB+WAL target excludes SHM. Also page size/count, freelist count, retained event/attempt counts and replay floor                    |
| Artifacts                | Actual owned bytes and file count including stages/deferred removal, published metadata count, reservations and protected readers                                           |
| Logging                  | Bytes emitted/captured during normal success and repeated-failure scenario; do not retain every success in the measurement process                                          |

Use wrappers and existing internal fixtures, not production logging per visit.
An HTTP test server exercises real auth/framing/socket I/O but its CPU/RAM includes
the clients and sampler if they share a process. Label that clearly; do not present
it as the built agent's isolated RSS. Built-agent/manual runs use OS process
metrics. Precise heap evidence can come from the controlled in-process run;
the public API does not expose Go heap and must not be extended for T11.

Request one bounded history page and snapshot per second during W6. Consume SSE
without retaining payload history. A deliberately slow reader must have its own
deadline and must not stall other clients, workers or cleanup. Use the current
event API's headers/cursor rules; on expiry, get a fresh snapshot and reconnect.
Do not assert that 10,000 events cover an entire overnight session.

Measure action acceptance during a separate W8 control window under the same
load. Collect at least 20 genuine accepted transitions across short runs before
reporting its p95; do not inflate the sample with duplicate/already-settled 200
responses. Keep acceptance and settlement distributions separate and report
sample count. A smaller manual sample can establish individual control behavior,
but its API p95 remains Pending. Exclude labelled control windows from the
steady-throughput/unchanged-workload comparison.

### 4.3 The measuring tools must also stay bounded

Keep latency samples in fixed-capacity windows (reuse the baseline's 4,096-entry
pattern). Report p50/p95 with window span, sample count and overwrite count; a
bounded tail-window percentile is not a percentile over the full eight hours.
Flush per-minute summaries to disk so a late slowdown cannot hide earlier data.
Never accumulate events, attempts, image bytes or sample arrays per loop visit.

Sample OS CPU/RSS and file sizes every 10 seconds; sample heap, row counts,
eligible backlog and SQLite page statistics every 60 seconds. Query counts in
short read operations with deadlines, outside the writer transaction; share
the production eligibility predicate. Do not walk the entire artifact directory
or execute a large join on every node. Report sampler cost if it affects progress.

Treat percentile windows as per-endpoint/per-operation samples, not a pooled
distribution of fast reads and slow controls. Record errors separately without
discarding them from the pass/fail decision. Cap response bodies using existing
client/test patterns; never buffer an entire SSE connection.

For live-heap comparison, record post-GC readings once per minute consistently in
the controlled harness; exclude the explicit GC pause from checkpoint/API latency
windows and record its duration separately. Also retain normal RSS/heap samples
without forced GC. Forced-GC runs are diagnostic memory evidence, not unmodified
agent throughput evidence. Do not force GC per visit or change GOGC to force a pass.

Stream minute summaries to CSV and one final JSON/Markdown result. Use a fixed
duration ceiling of 12 hours for this harness, one row per case/minute/metric,
bounded diagnostic examples and no per-event trace. A stopped reader, failed
writer or sampler error must be visible in the result, not silently dropped.

## 5. Acceptance targets and storage interpretation

These are the existing T01 release targets, unchanged by T11. They are goals to
measure on the named healthy host, not claims of universal ADB capacity.

| Check                              | Pass condition                                                                                                                                                        |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| W1 real Tap                        | At least 5 confirmed cycles/s over each healthy 60-second unpaced sample after warm-up                                                                                |
| W2                                 | Each of five controlled workers sustains its requested 2 cycles/s schedule; no worker is starved                                                                      |
| W1 checkpoint calls                | Begin and finish p95 each ≤25 ms; transaction and available writer-wait breakdown reported                                                                            |
| Snapshot/history/action acceptance | Each endpoint p95 ≤250 ms during W1/W2; successful responses and errors counted separately                                                                            |
| Tap-loop Cancel                    | Terminal settlement ≤2 seconds under healthy ADB/storage; no dispatch after confirmed cancellation boundary                                                           |
| Owner shutdown                     | Exit within the loaded configured shutdown deadline; no later dispatch. Stalled commands retain existing cancellation/deadline semantics                              |
| Normal maintenance transaction     | p95 ≤25 ms; no artifact file I/O inside writer transaction                                                                                                            |
| Event backlog                      | At most 1,024 beyond the 10,000 target, plus an identified atomic admission/control burst; any burst drains                                                           |
| Eligible attempt backlog           | ≤1,024 after warm-up, excluding protected/reference-pinned rows; no continuing growth                                                                                 |
| Fresh W1/W2 DB+WAL                 | ≤64 MiB after storage warm-up and throughout sustained observation; PNGs and pre-existing histories excluded                                                          |
| Live heap                          | Last steady-hour median ≤ first steady-hour median + max(16 MiB, 10% of the first median), unchanged workload/consumer counts                                         |
| Sustained duration                 | 8–12 hours after warm-up with no increasing retained-storage/backlog trend and controls passing near the end                                                          |
| Artifacts                          | Accounted owned bytes ≤256 MiB and files ≤1,024, including active reservations/stages/deferred files under T05; saturated protected capacity fails new capture safely |

Storage warm-up is reached when retention has actually been exercised and healthy
backlog has drained, not merely when a timer expires. Short tests that never fill
the replay window cannot claim a storage plateau. For soak, allow at least
15 minutes warm-up and require the event window to have filled/pruned; if it has
not, extend preparation and explain why before starting the steady clock.

Retained attempts are the union of event-referenced, artifact-referenced,
RUNNING/latest protected rows and eligible backlog. There is no independent
10,000-attempt quota. Measure that union without double counting; report why any
excluded rows are protected. Keep the same run/member identities so increasing
permanent run summaries do not masquerade as per-iteration growth.

Deleted SQLite pages may remain in the main file and be reused. A large freelist
does not itself fail cleanup, but DB+WAL still has the stated fresh-store target.
Measure file sizes while the store is open; a shutdown WAL checkpoint must not
hide its live peak. Do not issue VACUUM, truncate WAL manually, delete files or
run a second cleanup mechanism during the test. Disk bytes written can keep
growing even while retained space plateaus: report both and any wear concern.

For W5, separately reach the byte budget using valid large PNGs and the count
budget using small PNGs. Change the encoded image content so compression does not
make a nominal large image tiny. Use test-generated images through the real
artifact service; no production-budget reduction merely to reach capacity sooner.
Hold then close one bounded download and verify deferred removal/accounting.
If protected files prevent admission, the existing capacity error is expected;
unaccounted files or evicting a pinned reader are failures.

## 6. Ordered implementation and operator flow

### 6.1 Prepare the small measurement change

1. Inspect the current checkout and dirty work. Add only the opt-in harness and
   missing fixture/instrumentation, then agree focused test additions before edits.
2. Reuse T02 unchanged case names/units. Confirm loops use one group, new
   attempt UUIDs/sequences and bounded latest-output storage.
3. Add three acceptance groups: rate/HTTP/control measurements; storage/RAM
   sampling and bounds; explicit opt-in/duration/cancellation/report behavior.
   Existing retention/authorization correctness tests supply the remaining evidence.
4. Run the focused correctness checks once. Race-check instrumentation separately;
   discard race timings. Build/check Windows support without calling it native acceptance.

### 6.2 Operator preparation

1. Use a fresh disposable state/artifact root, selected explicitly by the harness.
   Never reuse the normal customer store, delete its contents or stop another owner.
2. Record the environment and actual Runtime 0.2.0 build. Do not change production
   SQLite/configuration defaults; record any existing config override.
3. Run the controlled short group first. Check identities, zero unintended errors,
   metrics validity and successful cleanup of clients/workers before a long run.
4. For Android, select one exact READY serial and a harmless test-app coordinate.
   Set the absolute ADB executable path. Record screen/coordinate setup and verify
   one finite Tap using the existing guide before enabling repeated actions.
5. For Studio acceptance, use the T10 UI walkthrough with the same compiled graph
   and actual Runtime build. This is assigned separately; API success is not UI proof.

### 6.3 Implemented commands

From `a2matex-runtime/`, the unchanged baseline can already be run:

```bash
go test -buildvcs=false ./internal/execution/runner \
  -run '^TestRunnerBaselineProcess$' \
  -bench '^BenchmarkRunnerBaseline$' -benchtime=12x -count=5
```

The following commands invoke the implemented harness. Long/Android execution
is explicit; creating or testing the harness does not itself run those modes:

```bash
# Controlled adapters only; defaults: 30-second warm-up, 60-second windows.
A2MATEX_T11_MODE=short go test -buildvcs=false ./internal/api \
  -run '^TestLoopPerformanceShort$' -count=1 -timeout=30m -v

# Explicit long run; the 8h duration excludes at least 15 minutes of warm-up.
A2MATEX_T11_MODE=soak A2MATEX_T11_DURATION=8h \
  go test -buildvcs=false ./internal/api \
  -run '^TestLoopPerformanceSoak$' -count=1 -timeout=9h -v
```

`A2MATEX_T11_DURATION` accepts Go durations from 8h through 12h in soak mode;
reject invalid/out-of-range values before opening a store. For 12h use a test
timeout allowing warm-up and shutdown, for example 13h. Short mode cannot be
reported as soak by supplying an 8h label. Unknown mode values fail explicitly.
These are test-process controls, not production environment configuration.

Android mode additionally requires `A2MATEX_T11_ADB_EXECUTABLE`,
`A2MATEX_T11_ADB_SERIAL`, `A2MATEX_T11_TAP_X`, `A2MATEX_T11_TAP_Y` and
`A2MATEX_T11_ALLOW_DEVICE_COMMANDS=1`. Coordinates are nonnegative integers and
must be valid for the selected device under the real Tap handler. Missing values
fail before dispatch; no auto-selection, fallback serial or PATH guessing.

```bash
# Set the five Android inputs above for the selected harmless test target first.
A2MATEX_T11_MODE=android A2MATEX_T11_ALLOW_DEVICE_COMMANDS=1 \
  go test -buildvcs=false ./internal/api \
  -run '^TestLoopPerformanceAndroid$' -count=1 -timeout=15m -v
```

The implementation guide must include equivalent PowerShell `$env:...` examples
for Windows; the harness uses `t.Setenv`/temporary stores and loopback listeners
portably. Keep optional Linux `/proc` counters behind platform checks. Never run
device commands by default on either platform.

### 6.4 Steady run and final observations

Run one fixed W2 case with one SSE consumer and bounded history reads for the
8–12-hour observation. Keep that steady configuration unchanged across the first
and last comparison hours. W1 real-device short measurements and W5 capacity
checks are separate; an overnight Android run is additional explicitly selected
evidence, not a prerequisite for running the controlled soak.

At mid-run and near the end, Pause, verify visits stop after the settled boundary,
Resume the same execution and verify progress. Exclude these labelled pause
windows from rate comparisons. Near the end, repeat API latency/Cancel, then
run a separate owner-stop case. Cancellation ends that run; do not silently
restart it to fill a gap. Record all downtime and early termination.

Inspect screenshot/download behavior separately with W5, then run the existing
protected-loop renewal, user-Pause and expiry checks under active retention.
Use signed test fixtures; an Android/manual protected run must renew through the
actual authorization flow. Never edit a signed lease or extend it locally. No
dispatch may begin after the existing lease fence forbids it.

On completion, stop/join workers, consumers and samplers, finish the Runtime
through its owner/lifecycle path, flush the small result files, then close SQLite.
Print the absolute result directory. Export metric summaries before `t.TempDir`
cleanup so evidence survives. The DB and screenshots need not be kept by default.
Use a harness deadline earlier than the outer `go test -timeout` so orderly
shutdown and report flushing have time to finish. A forced kill/test timeout
cannot guarantee a final report; already flushed minute summaries are partial
evidence, never a successful sustained result.

## 7. Results, failure handling and review

Maintain [`t11_results.md`](t11_results.md) beside this spec during acceptance, plus
small sanitized CSV/JSON summaries if useful. Keep bulky raw profiles, generated
DBs/images, binaries and long console logs in a named local evidence directory,
not the docs repo. The harness may accept optional `A2MATEX_T11_OUTPUT_DIR`;
otherwise create a unique result directory under the OS temporary directory
outside `t.TempDir`, never overwrite an earlier report, and print its location.

Each report row includes: case, host/build, real/controlled device classification,
duration, warm-up state, worker/consumer counts, measured value/sample definition,
threshold, **Pass / Fail / Pending / Unavailable**, and source command/evidence.
Include all failed windows and storage peaks, not only a passing aggregate.
Record heap medians and hourly storage/backlog min/max values so growth can be
reviewed without reading millions of node records.

Abort with safe cancellation on failed invariants, unexpected component failure,
store-capacity/I/O error, inability to write evidence or lost selected Android
endpoint. Preserve partial summaries and mark the run failed/interrupted.
Do not retry ambiguous Android side effects, restart ADB globally, relax
durability, disable maintenance or resume old work after process restart.

A breached threshold is Fail, not an automatic permission to change the target.
Record whether the bottleneck is handler/device, writer wait, SQLite, cleanup,
consumer or the measuring code. Capture one focused profile only if needed;
profiled and race timings are excluded from the headline comparison. If a
platform counter is unavailable, report it and identify the alternative evidence;
never invent a zero or convert missing real-device evidence into a pass.

No tokens, signed leases/envelopes, decrypted IR, customer package content,
device text or screenshots belong in published measurement reports. Use a
sanitized fixture hash and anonymized serial alias. Keep the existing Product
privacy projection; generic Development SSE is not Product event delivery.

## 8. Acceptance checklist and handoff

| Group                   | Acceptance criterion                                                                                                                                       | Recorded evidence/status                                                                                                           |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| A — Harness             | Default tests skip long/device work; selected mode is bounded, portable, cancellation-aware and exports inspectable partial/final summaries                | Implemented; focused Linux acceptance/race and Windows cross-build pass. Native Windows and actual soak remain pending             |
| B — Short performance   | Comparable T02 rerun and W1/W2/W4/W6 measurements with valid units, independent windows and HTTP/checkpoint split                                          | W2/W4/W6/W7 controlled observations and 20-sample baseline pass; W1 real Android pending                                           |
| C — Retention/artifacts | Real maintenance reaches steady retention; references/current sequence survive, capacity/pinned download behavior passes, DB/WAL/write bytes distinguished | Controlled W2 pruning and full W5 budgets/download pin pass. Sustained plateau and unpaced W4 after-warm-up storage remain pending |
| D — Lifecycle/security  | Near-load Pause/Resume/Cancel, owner stop, failure isolation and protected renewal/expiry retain current guarantees                                        | Controlled controls pass; existing Product/managed-owner regression suites pass                                                    |
| E — Sustained           | Full 8–12 steady hours, heap median and live storage/backlog targets, end-of-run controls and no hidden iteration growth                                   | Pending explicit soak                                                                                                              |
| F — Platform/UI         | Native Windows storage/process evidence, real independent devices and Studio authoring/control walkthrough recorded separately                             | Pending assigned hosts/members                                                                                                     |

T11 is complete for a named supported host/workload only when the relevant
targets and sustained evidence pass. A harness implementation can be complete
while real-device, soak or native Windows acceptance remains Pending; report
those states separately. A Linux controlled pass does not authorize an
unqualified Windows-ready, real-device-capacity or overnight-ready claim.

After review, update this spec, the results report and assignment-plan status.
Preserve Runtime 0.2.0. T12 onward remain behind the agreed T11 delivery gate
unless the user explicitly defers a named acceptance item or approves a target
revision. Do not mark the gate complete because the chat ended or no overnight
host was available. Subsequent post-delay, selector nodes, publisher messages,
J13 Product SSE and deferred Wait Variable work retain their existing owners.
