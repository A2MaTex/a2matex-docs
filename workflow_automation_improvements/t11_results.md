# T11 — Recorded implementation and measurement results

## Overview

The Runtime 0.2.0 test harness is implemented. This report separates executed
controlled checks from real Android, native Windows, Studio UI and sustained
acceptance. The latter remain Pending until actually exercised.

The harness starts one group on a fresh disposable SQLite store and measures
repeated visits, real loopback HTTP/SSE, bounded retention and existing controls.
It does not change production execution, retention budgets, dependencies or
database schemas. See the [spec](t11_loop_performance_and_soak.md) and
[usage guide](../../a2matex-runtime/examples/t11/README.md).

## Environment

| Item                    | Recorded value                                                                                                              |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Runtime version         | 0.2.0, unchanged                                                                                                            |
| Runtime repository HEAD | `cae5787576f8`; new test harness in the working tree                                                                        |
| Host                    | Linux 6.8.0-149-generic, amd64                                                                                              |
| CPU / power mode        | Intel Core i5-11400H, 12 logical CPUs; powersave; shared developer host                                                     |
| Physical memory         | 16,091,564 KiB, approximately 15.35 GiB                                                                                     |
| Go                      | go1.27.4 linux/amd64                                                                                                        |
| SQLite                  | WAL, synchronous FULL (2), 4,096-byte pages; actual settings checked by the T02 rerun and final harness metadata acceptance |
| State                   | Fresh test-owned temporary SQLite/artifact roots; normal user store untouched                                               |
| Filesystem              | ext4, confirmed by `findmnt -n -o FSTYPE -T /tmp`                                                                           |
| Timing                  | Controlled adapters; clients and sampler share the test process; no actual ADB commands                                     |
| Limitations             | Socket tests require running outside the restricted tool sandbox; no throughput claim for real devices                      |

## Executed checks

| Check                         | Status and evidence                                                                                                                     |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Focused harness acceptance    | Pass: three groups, including five workers, HTTP/SSE, a slow reader, mode/report behavior, bounded latency storage and controls         |
| Default mode skip             | Pass: Short mode skips without its explicit environment setting                                                                         |
| Screenshot production budgets | Pass at production budgets: 1,024 small files; 267,598,190 bytes/85 larger files; pinned read survives and HTTP download digest matches |
| Near-limit compilation        | Pass: 500 nodes/1,000 edges valid; action-only subcycle rejected                                                                        |
| Controlled short rate matrix  | Pass: complete short invocation, 408.15 seconds; 72 recorded checks, zero failures; real/soak/native acceptance explicitly Pending      |
| T02 comparable baseline rerun | Pass: 20 samples, four cases × five repeats, 12 admitted runs per sample; executed separately after short measurements                  |
| Related regressions           | Pass: API, runner, repositories, services, Product renewal/expiry and supervisor suites                                                 |
| Focused race / build / vet    | Pass: acceptance under race; make fmt/build; go vet on API package                                                                      |
| Windows cross-build           | Pass: Windows amd64 API test binary; not executed natively                                                                              |

## Measurement commands and evidence

### Controlled short measurements

Each rate row below is a separate measured window, after its labelled warm-up.
Rates are per worker, approximately identical across all five members here.
Latencies are per-window p95 in milliseconds, not a pooled percentile.

| Case                  | Measured duration | Per-worker cycles/s | Begin p95 | Finish p95 | Snapshot p95 | History p95 |
| --------------------- | ----------------: | ------------------: | --------: | ---------: | -----------: | ----------: |
| W2, no SSE            |              60 s |               2.000 |     5.241 |      5.570 |        1.156 |       1.430 |
| W2, one SSE, window 1 |              60 s |               2.000 |     6.150 |      6.411 |        1.286 |       1.835 |
| W2, one SSE, window 2 |              60 s |               2.016 |     7.085 |      7.619 |        3.587 |       2.667 |
| W2, one SSE, window 3 |              60 s |               2.000 |     6.691 |      7.261 |        0.676 |       0.635 |
| W2, two SSE           |              60 s |               2.000 |     6.541 |      6.582 |        1.266 |       1.358 |

One extra boundary-crossing cycle explains 2.016 rather than exactly 2.000;
pacing never bursts to catch up. The worst listed checkpoint p95 is 7.619 ms
against 25 ms. The worst listed read p95 is 3.587 ms against 250 ms.
Normal maintenance p95 in these windows is at most 2.950 ms. Action acceptance
p95 is 3.671 ms over 20 genuine transitions; duplicate control acknowledgements
have separate metrics. Cancel and intentional in-process lifecycle stop pass.

The one-SSE case reaches a replay floor: its final observation retains 10,030
events and 25 eligible attempts, with sampled DB+WAL peak 7,831,296 bytes
(approximately 7.47 MiB). Expired-cursor HTTP 410 and fresh-snapshot reconnect
both pass. These are short observations, not evidence of an eight-hour plateau.

Its three post-GC heap samples are 2,253,856, 2,246,336 and 2,227,896 bytes.
Between the first and third sample, 120.04 seconds apart, the process records
202.95 MiB of kernel write accounting and about 0.068 CPU cores on average.
That I/O includes checkpoints/maintenance and the measuring process. It is not
retained space or an SSD physical-write guarantee. Full durability remains
unchanged; reduced I/O would need a separate reviewed persistence proposal.

W4 runs two unpaced pure-Switch workers for ten seconds and passes controls.
Its final eligible backlog is 1,116; this startup/saturation sample does **not**
establish the after-warm-up backlog target or sustained W4 storage acceptance.
No production-policy change is inferred from that single short observation.

W5 keeps the actual budgets: 1,024 retained small PNGs from 1,057 captures,
and 85 larger PNGs from 117 captures. Larger retained files total 267,598,190
bytes, below 256 MiB. The pinned handle and digest-checked HTTP download pass.
W7's three valid large compilations plus invalid-cycle check take approximately
60 ms total; this records an observation, not a new compilation SLA.

Local detailed evidence:

- `/tmp/a2matex-t11-short.log` — full short command output.
- `/tmp/a2matex-t11-short-2744242711/results.json` — individual windows/checks.
- `/tmp/a2matex-t11-short-2744242711/samples.csv` — periodic process/storage samples.

These temporary-host paths are evidence locations, not application data paths
or permanent hosted links. Preserve/export them before cleaning the machine.

### Comparable acyclic baseline rerun

The original [T02 report](t02_baseline.md) remains unchanged. The command reran
the exact graph hash, four case names, 12 operations and five repeats. Medians
below are across five per-sample results; latency units are milliseconds.

| Case               | Controlled taps/s | Begin p95 | Finish p95 | Transaction p95 | DB+WAL MiB | Process-write MiB | Retained attempts | Retained events |
| ------------------ | ----------------: | --------: | ---------: | --------------: | ---------: | ----------------: | ----------------: | --------------: |
| one                |             289.4 |     1.009 |      1.003 |           1.029 |       4.75 |             57.42 |               792 |           2,424 |
| five               |             290.3 |     5.192 |      5.244 |           1.051 |       7.19 |            306.15 |             3,895 |          10,090 |
| five_two_observers |             206.9 |    13.641 |     12.917 |           1.524 |       7.21 |            306.71 |             3,736 |          10,048 |
| one_subprocess     |             134.3 |     1.160 |      1.249 |           1.206 |       4.76 |             57.35 |               792 |           2,424 |

Graph SHA-256:
`0b34417cf3417e2c894f300537624c6c351fb991b34d047e96223be021f8f2bd`.
Full local output: `/tmp/a2matex-t11-baseline.txt`. The 20-sample command passes
in 102.63 seconds. No build or other benchmark ran concurrently.

Compared with T02, recorded controlled throughput medians change from
256.3/191.8/173.5/136.7 to 289.4/290.3/206.9/134.3 respectively. This is a
shared-host observation across different engine revisions, not a statistically
attributed optimization result or real-ADB rate. New attempt pruning means
retained attempt counts need not equal all admitted attempts anymore.
The subprocess case measures a local Go helper's startup, not Android.

### Reproduce

From the Runtime repository:

```bash
go test -buildvcs=false ./internal/api \
  -run '^TestLoopPerformanceAcceptance$' -count=1 -timeout=60s -v

A2MATEX_T11_MODE=short go test -buildvcs=false ./internal/api \
  -run '^TestLoopPerformanceShort$' -count=1 -timeout=30m -v

go test -buildvcs=false ./internal/execution/runner \
  -run '^TestRunnerBaselineProcess$' \
  -bench '^BenchmarkRunnerBaseline$' -benchtime=12x -count=5
```

The local Go/Snap environment uses `/snap/go/current/bin` on PATH and
`GOCACHE=/tmp/a2matex-t02-go-cache`. Those environment overrides do not change
Runtime configuration or benchmark units. Generated large files/binaries are
not committed as documentation.

Periodic CSV samples and bounded JSON distributions are inspectable local
evidence. No token, signed authorization material or private screenshot is published.

Final verification logs are `/tmp/a2matex-t11-regressions.log`,
`/tmp/a2matex-t11-race.log`, `/tmp/a2matex-t11-build.log`,
`/tmp/a2matex-t11-vet.log` and `/tmp/a2matex-t11-windows.log`.
After the main timing run, a metadata-only enhancement records SQLite settings
per window; focused acceptance/race rechecks it. The final screenshot read-error
classification and download/pin checks pass another selected W5/W7 run in
7.08 seconds (`/tmp/a2matex-t11-final-capacity.log`). Main rate measurements
were not rerun for these non-execution metadata/error-reporting changes.

## Remaining acceptance

| Evidence                                                                 | Status                                                             |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| Eight–twelve steady hours, first/last-hour heap medians and end controls | **Pending**; no overnight command executed                         |
| W1 real Android rate and visible device behavior                         | **Pending**; explicitly selected device mode not run               |
| W3 independent actual devices                                            | **Pending**; logical workers do not count as independent endpoints |
| Studio authoring/highlighting/control walkthrough                        | **Pending**, owned by the T10 UI acceptance                        |
| Native Windows process/storage run                                       | **Pending**; cross-compilation cannot accept it                    |

T11 tooling can be implemented while this acceptance remains open. Do not call
the loop overnight-ready or mark the full delivery gate complete from a short
controlled run. T12 onward retains the agreed gate unless the user explicitly
defers named evidence. Runtime remains 0.2.0.
