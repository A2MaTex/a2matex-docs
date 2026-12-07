# T02 — Current execution and storage baseline

## Overview

T02 adds a reproducible benchmark of the existing acyclic execution path before
changing loop identity, retention or durability. It uses actual installed
contracts, Runtime IR validation, Tap/Switch handlers, runner, SQLite checkpoints,
event maintenance and optional in-process observers. Android dispatch is controlled;
no real device receives a Tap.

```mermaid
flowchart LR
    G[Prepare valid acyclic graph once] --> A[Admit a fresh run]
    A --> R[One or five device workers]
    R --> T[Tap then Switch with unique node IDs]
    T --> C[Real begin and finish checkpoints]
    C --> D[Temporary SQLite WAL store]
    D --> M[Existing event retention]
    D --> O[Optional in-process event consumers]
    T --> H[Controlled device or local helper subprocess]
```

**Scope — 2026-11-29:** controlled Linux baseline only. This does not implement
loops, declare T11 acceptance, benchmark real ADB/Android, or test Product
authorization/HTTP SSE. No durability setting, application behavior, dependency,
live catalog or real database is changed. Each benchmark owns a disposable store
and applies only the already-embedded migrations there.

## 1. Source and reproducible command

Benchmark: [runner_bench_test.go](../../a2matex-runtime/internal/execution/runner/runner_bench_test.go).
From the Runtime repository:

```bash
go test -buildvcs=false ./internal/execution/runner \
  -run '^TestRunnerBaselineProcess$' \
  -bench '^BenchmarkRunnerBaseline$' -benchtime=12x -count=5
```

The helper test exits successfully only in the benchmark's child-process mode.
It has no Android commands and does not connect to or start an ADB server.
No config.yaml editing, session token, main Runtime process or user database is
needed. The benchmark reports allocations without an extra -benchmem flag.

Use the same sample length and case names for comparison. One operation is a
complete new run, including atomic admission, worker execution and final
repository snapshot. It is not one Tap, one node, or one loop iteration.

## 2. Workload and instrumentation

The graph is Start -> 32 unique Tap/Switch pairs -> End: 66 nodes and 97 edges.
Each Switch chooses IS_TRUE on a literal true; its default also has a valid End
route. No node repeats within a device execution. All nodes use a 30-second
attempt timeout and maxAttempts 1; Tap targets absolute pixels (100,100).
The checked graph and handler registry are prepared once outside timed work.

Each of the 12 runs per sample creates fresh group/device/request IDs, so the
current node-attempt uniqueness rule is respected. The same SQLite file is used
through that sample; each repeat starts a new temporary store. At 5 workers,
12 runs produce 3,960 attempts and enough events to exercise 10,000-event pruning.

| Case | What is measured |
| --- | --- |
| one | One worker; typed Tap uses an immediate controlled Dispatch response |
| five | Five concurrent workers; same controlled Dispatch response |
| five_two_observers | Five workers plus two real replay-to-live service consumers, discarding event payloads after delivery |
| one_subprocess | One worker; each Tap uses the existing processrunner to start a successful local copy of the test executable |

The subprocess includes Go test-binary startup. It does not use ADB's resolver,
dispatcher arguments, daemon, network or Android shell and cannot be called ADB
latency. Absolute-pixel validation and the actual Tap handler still execute.
Observer measurements exclude HTTP framing, authentication, socket writes,
heartbeats and frontend rendering. Snapshot latency is a repository read, not
HTTP endpoint latency. Workers run unpaced at saturation; this is not the paced
W2 acceptance workload.

Checkpoint-call latency includes service writer wait, SQLite work and commit.
Transaction latency starts inside the checkpoint repository wrapper, after
entering the checkpoint service gate; it can include database-connection wait.
SQL-body time measures only the transaction callback. Differences between their
p95 values are not a direct measurement of fsync or mutex time.

Each duration metric keeps at most the last 4,096 observations. p95 is therefore
a bounded tail-window statistic when a sample exceeds that count. Summary values
are medians of five reported per-sample values, with range where useful; they are
not pooled percentiles, confidence intervals or an optimization significance test.

The benchmark validates successful terminal states and the expected attempt count.
It captures actual retained rows, database plus WAL bytes, allocations and two
post-GC live-heap snapshots. Linux /proc/self/io write_bytes is reported when
available; other platforms can run without that optional metric. Kernel process
write accounting is not retained storage or a physical-SSD-write guarantee.

## 3. Environment and recorded results

The final unprofiled pass completed **20 samples**: four cases, five repeats,
12 new runs per repeat. The [complete command output](t02_linux_baseline.txt)
is checked in with this report. Preliminary runs are not mixed into this table.

| Environment | Recorded value |
| --- | --- |
| Runtime baseline commit | 2a66caf; benchmark added in the working tree |
| Platform | Linux 6.8.0-149-generic, amd64; ext4 temporary store |
| CPU | Intel Core i5-11400H, 6 cores / 12 logical CPUs; GOMAXPROCS 12 |
| RAM | MemTotal 16,091,560 KiB, approximately 15.35 GiB |
| CPU governor | powersave; shared developer host, not an isolated performance lab |
| Go / module | Actual Go 1.27.4; module declares Go 1.25.0 |
| SQLite | WAL, synchronous FULL (2), 4096-byte pages, existing single-connection configuration |
| Graph SHA-256 | 0b34417cf3417e2c894f300537624c6c351fb991b34d047e96223be021f8f2bd |
| Graph size | 66 nodes, 97 edges, 27,910 serialized IR bytes |
| Device/ADB | Controlled only; no ADB daemon/device started or probed |

Independent Makefile/configuration edits appeared during this task and were left
untouched. The fixture constructs its own store/handlers and uses the recorded
IR; these are working-checkout observations, not a clean release benchmark.
The restricted session could not start Go through the Snap launcher, so commands
used /snap/go/current/bin/go directly, the same installed Go version shown above.

Medians below are across the five unprofiled samples. Latencies are **milliseconds**;
throughput is aggregate across workers. Footprints/writes are **MiB per sample**.

| Case | Controlled taps/s | Begin p95 | Finish p95 | Transaction p95 | SQL body p95 | DB + WAL | Process writes | Attempts | Events |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| one | 256.3 | 1.08 | 1.06 | 1.07 | 0.46 | 4.68 | 50.32 | 792 | 2424 |
| five | 191.8 | 11.18 | 11.09 | 2.29 | 0.54 | 7.05 | 276.58 | 3960 | 10000 |
| five_two_observers | 173.5 | 12.96 | 13.03 | 2.48 | 0.53 | 7.05 | 271.61 | 3960 | 10000 |
| one_subprocess | 136.7 | 1.10 | 1.14 | 1.11 | 0.52 | 4.69 | 50.34 | 792 | 2424 |

Five-worker aggregate controlled throughput ranged 165.4-201.3 taps/s without
observers and 168.1-187.8 with two observers. The one-worker controlled case ranged
226.4-259.1; the local subprocess case ranged 133.4-142.6. These are saturation
results for an acyclic instrumented fixture, not actual Android taps/second.

The observer case delivered a median 24,045 callbacks across two observers.
One sample ended with 10,003 retained events; the others reached 10,000. That
small backlog is consistent with asynchronous retention, not an exact synchronous
row ceiling. All five-worker samples retained every one of their 3,960 attempts.

Allocation churn was approximately 37 KiB per node visit without observers and
55 KiB with two observers, including run admission/final snapshot and measurement
overhead amortized across visits. Observed post-GC heap is a short snapshot only.
No peak RSS, eight-hour heap trend, confidence interval or throughput improvement
is claimed.

**Storage conclusion:** the five-worker no-observer sample retained about 7.05 MiB
of database/WAL files while accounting for about 276.58 MiB of process writes.
The retained footprint and ongoing write load are different. This short workload
cannot establish a long-term attempt-storage plateau because attempt cleanup is
not implemented. Do not extrapolate its amortized file-bytes/attempt into an
indexed row-size estimate: that figure includes reusable pages and WAL capacity.

**Execution conclusion:** controlled throughput has headroom over the planned
small workload, and single-worker checkpoint-call p95 was around 1 ms on this
host. Five-worker call latency is materially above transaction/body latency,
consistent with contention outside the measured SQL callback. This evidence
does not isolate pure mutex/fsync cost or prove real-device performance. Keep
current durability for the initial loop implementation; there is no measured
reason here to replace it preemptively with RAM-only execution.

A separate CPU/heap-profiled observer sample passed and produced local profiles:
/tmp/a2matex-t02-cpu.pprof and /tmp/a2matex-t02-heap.pprof. Its timing is excluded
from the repeated table. This Go installation lacks the pprof tool, and its
bundled-source invocation was also unavailable. CPU attribution/profile analysis
therefore remains pending; no profiler dependency was installed. To repeat on a
host with pprof:

```bash
go test -buildvcs=false -o /tmp/a2matex-t02-runner.test \
  ./internal/execution/runner -run '^TestRunnerBaselineProcess$' \
  -bench '^BenchmarkRunnerBaseline/five_two_observers$' -benchtime=12x -count=1 \
  -cpuprofile=/tmp/a2matex-t02-cpu.pprof -memprofile=/tmp/a2matex-t02-heap.pprof
go tool pprof -top /tmp/a2matex-t02-runner.test /tmp/a2matex-t02-cpu.pprof
```

Native Windows, real ADB/Android, HTTP transport latency, paced W2, and all T11
loop/soak targets remain unverified. Windows test-binary cross-compilation is
build evidence only. Benchmark instrumentation itself is checked under race
separately; those instrumented timings are not performance evidence.

## 4. Interpretation limits and next task

- Current event cleanup can bound event rows; it does not prune node_attempts.
- A small final SQLite/WAL footprint does not imply few disk writes. Both are
  reported separately and must be considered before a forever-loop rollout.
- Aggregate throughput with five workers is shared-host throughput, not a
  per-device promise. More workers contend for the existing serialized writer.
- Allocated bytes are churn, not retained RAM. A negative before/after heap delta
  reflects released setup/transient data; two snapshots cannot prove absence of
  a leak or an overnight plateau. Peak RSS is not measured here.
- This benchmark excludes device discovery/readiness, HTTP, Product lease gates,
  screenshots, scoped-variable workload and actual loop revisits. Real Android,
  native Windows, paced workloads and the T11 soak remain separate evidence.
- No attempt-cleanup assertion is weakened in this baseline: the current code
  retains every attempt. T04 must deliberately update any future comparison's
  expected history contract together with its retention tests.

The next implementation is T03's repeated-visit identity migration/repository
guards, followed by T04/T05 cleanup. Do not relax SQLite durability or add device
ceilings from this baseline alone. If later real-loop/real-device measurements
miss T01 targets, profile the demonstrated bottleneck and review a focused change.

## 5. Validation actually performed

| Check | Result |
| --- | --- |
| Four benchmark cases, 12 operations, five repeats | Passed; 20 unprofiled samples archived above |
| Separate CPU/heap-profiled observer case | Passed; profile attribution unavailable because pprof is missing |
| Existing runner, repository and service package tests | Passed, count 1 |
| Existing focused SQLite runner checks under race | Passed |
| Concurrent five-worker/two-observer benchmark under race, one operation | Passed; race timings excluded from results |
| go vet on runner package | Passed with disposable writable Go cache |
| Agent build and Makefile build target | Passed |
| Windows amd64 runner test-binary cross-build | Passed; not executed on Windows |
| Benchmark-file gofmt and git diff --check | Passed |

The host Go cache became read-only for later checks; vet, Makefile build and the
final Windows cross-build used GOCACHE=/tmp/a2matex-t02-go-cache. The benchmark
source alone was formatted, preserving unrelated dirty application files.
No full repository suite, actual Android action, native Windows execution or
overnight test was performed. The final source also joins observers on setup
failure and prints a clear runner failure when the returned error is nil;
these cleanup/diagnostic refinements do not change the measured successful path.
