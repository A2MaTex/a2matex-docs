# T23 — Implementation and acceptance evidence

## Overview

The combined acceptance harness, editable requests, Backend/Runtime compiler
parity and integrated measurement profile are implemented for Runtime 0.3.0.
Production engine code, APIs, migrations and dependencies were not changed.
Full acceptance is separate from delivered tooling: actual Android capacity,
native Windows and applicable 8–12-hour runs remain Pending.

## Build and host

- Linux amd64, kernel 6.8.0-149-generic, ext4; Intel i5-11400H @ 2.70 GHz,
  approximately 15.35 GiB host RAM; Go 1.27.4.
- Runtime source HEAD `a717be8026d6a37fa5e71847d680a61ab6ebff92` plus the existing
  uncommitted T22/Unicode work and T23 tests/examples. The working tree was not
  clean; source/graph fingerprints accompany the raw reports.
- Tests use isolated SQLite stores, fake Android operations and loopback HTTP.
  No user store, real Android command, live Backend database or catalog mutation.
- Performance runs are sequential, without concurrent agent builds/race checks.
  External desktop load/power mode were not controlled. Each report records the
  effective WAL, synchronous FULL and page-size settings.
- Raw reports/logs and host/source fingerprints are under
  `/tmp/a2matex-t23-measurements/` on the measured host; these are local test
  evidence, not a new production data directory or a committed history archive.

## Executed correctness and compatibility checks

| Check | Result |
| --- | --- |
| Four focused acceptance groups | Passed under race instrumentation: combined execution, replay/controls, bounded persistence, harness/parity/report handoff |
| Combined successful script | Per device: 3 Tap dispatches, 20 successful visits, 6 queries, 14 publisher messages; one/two-device isolation passed |
| Branch/failure cases | Immediate absence, delayed presence, safe pre-dispatch retry, ambiguous Read and final Tap failure passed |
| Startup and replay | Frozen 201, technical/message ordering, equal-text repeat visits, segmented actual SSE replay and idempotent POST without dispatch passed |
| Controls | Pause/Resume/Cancel during a committed Tap post-delay passed; no completed action repeated or fabricated cancellation failure message |
| Bounded metadata cleanup | Seeded technical history crosses the real replay floor; actual publisher outcomes remain genuine; paused maintenance drains eligible work and FK/cursor/privacy checks pass |
| Reused persistence/privacy coverage | Full regressions retain populated migration/rollback, checkpoint faults, physical artifact/pins and actual-crypto Product-message suppression coverage |
| Backend compilation | Actual WorkflowCompilerService.compileWorkflow accepted both example graphs, with BASIC_NODE_DEFINITIONS and mocked repository; no Backend source edit |
| Complete compiler parity | Runtime HTTP-compiled IR hashes match both Backend results, not a projection of selected fields |
| Full Runtime regressions | 64 tested packages passed in `/tmp/a2matex-t23-regressions-verified.txt` |
| Focused race checks | T23 and existing T11 acceptance passed in `/tmp/a2matex-t23-race-verified.txt` |
| Formatting / vet / build | make fmt, go vet ./..., make build and diff checks passed |
| Windows cross-builds | Agent and API test executable cross-builds passed; native Windows execution remains Pending |

Backend compiler expectations are stored in
`a2matex-runtime/internal/validation/testdata/automation-acceptance-parity.json`,
including the inspected Backend commit, source hashes and complete canonical IR
hashes. The temporary Backend test used a mocked repository and wrote only
controlled results under `/tmp/a2matex-t23-parity/`. No Backend source/test file
was edited. Runtime normal tests need only their local examples and fixture.

### Initial failures and corrections

The first draft retry fixture used COMMAND_FAILED, which correctly remained
non-retryable even when its test value requested retry. It now uses the classified
pre-dispatch COMMAND_START_FAILED case. The test SSE reader was corrected to stop
at its processed frame on cancellation, rather than consuming already-buffered
frames after the test disconnected.

An initial race run tried to generate the retention window within 20 seconds and
failed its throughput-dependent correctness timeout. An initial broad run was
stopped with a stack capture while waiting in the reused full physical-capacity
workload. The bounded default test now seeds technical history through the real
journal seam; it does not fabricate publisher outcomes. Full physical capacity
remains in the existing opt-in W5 workload and focused service regressions, rather
than duplicated in every ordinary/race run. Final focused/race and full regressions
pass. These were fixture/measurement-scope corrections; no engine change or lower
production retention target was used. Initial logs remain under `/tmp`.

## Short measurements

Both invocations passed, sequentially, with no concurrent agent build or race
work during the measured windows:

| Profile | Duration | Checks | Local raw report |
| --- | --- | --- | --- |
| Core | 408.115 s | 67 Pass, 0 Fail, 5 Pending | `/tmp/a2matex-t23-measurements/a2matex-t11-short-3246134523/` |
| Integrated | 540.424 s | 70 Pass, 0 Fail, 5 Pending | `/tmp/a2matex-t23-measurements/a2matex-t11-short-695273565/` |

The five Pending checks in each report explicitly name native Windows, Studio
GUI, independent real devices, W1 Android and 8–12-hour acceptance. Passing the
short invocation does not convert those categories to Pass.

| Integrated measured case | Min cycles/s per worker | Visits/s | Begin / finish p95 ms | Peak DB+WAL MiB | Post-GC heap MiB | Retained events / eligible backlog |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Messages off, 0 readers | 1.9993 | 60.06 | 6.112 / 6.848 | 7.64 | 2.20 | 10010 / 78 |
| Messages off, 1 reader | 1.9993 | 60.06 | 6.329 / 7.383 | 7.57 | 2.30 | 10010 / 87 |
| Messages off, 2 readers | 1.9994 | 60.07 | 6.746 / 7.917 | 7.59 | 2.35 | 10010 / 83 |
| Messages on, 0 readers | 1.9995 | 59.99 | 5.947 / 8.152 | 7.36 | 2.25 | 10012 / 60 |
| Messages on, 1 reader | 1.9998 | 59.99 | 6.702 / 8.265 | 7.31 | 2.33 | 10015 / 75 |
| Messages on, 2 readers | 1.9997 | 60.01 | 6.724 / 8.251 | 7.33 | 2.37 | 10015 / 60 |

Across measured core W2 windows, workers sustained 1.9994–2.0164 cycles/s;
checkpoint p95 was at most 8.585 ms, snapshot/history p95 at most 5.506 ms and
peak DB+WAL 7.49 MiB. Core reached the retention floor in its repeated one-reader
case. All six integrated windows crossed it naturally. Their extra 10–15 retained
events are transient coalesced-maintenance backlog within the existing 1,024
allowance, not a changed event target; eligible backlog was at most 87. The bounded
paused correctness check separately drained to the target and zero eligible rows.

Integrated snapshot/history p95 was at most 6.571 ms; normal maintenance p95 was
at most 5.818 ms. The query adapter p95 was 0.006–0.007 ms for controlled in-memory
results, not Android XML capture. SSE age p95 was at most 11.846 ms where a reader
was attached. Each integrated window executed 1,200 query calls. Enabled messages
added about 2,400 committed rows per measured minute; one reader received about
2,400 message frames and two received about 4,800. Sampling boundaries can add a
frame/commit at either edge, as explained below.

Full-budget W5 also passed: the small-PNG case retained 1,024 files/874,496 bytes,
and the large-PNG case 85 files/267,598,190 bytes. Both stayed within the physical
1,024-file/256 MiB limits with pinned-download protection. Pure-Switch cancellation,
owned shutdown and graph-limit checks passed in the same core invocation.

With this five-worker workload, technical-plus-message traffic spends the same
10,000-event window faster: approximately 45 seconds at 220 events/s, compared
with about 56 seconds for the integrated no-message case and 167 seconds for the
core 60-event/s baseline. These are workload-derived approximations, not a time
retention guarantee or complete overnight logs. Cursor expiry repair remains
necessary; messages do not receive a separate unbounded archive.

The integrated matrix is messages disabled/enabled times zero/one/two consumers,
with five controlled workers. It applies the real 100 ms post-delay and uses the
actual query/variable/Switch handlers; its hierarchy result is controlled data,
not the cost of Android XML capture. Core remains the existing Tap/Switch baseline.

Cycle/visit rates are captured before the diagnostic end-of-window storage sample.
Traffic counters are read with the final storage sample and can have a small
sampling-boundary skew; they are not an exact action ledger. SSE frames are summed
across consumers. SSE age includes stored millisecond timestamp precision and
local client work. Two consumers may receive two frames per committed message.

Final test-only review also made the parity source-hash check tolerate Windows
CRLF checkout endings and verified message counters for final failed outcomes.
The healthy graph/profile definitions and measured counts above are unchanged;
focused checks were rerun after those adjustments. Measurement-time source
fingerprints remain with the raw reports.

No statistical improvement/overhead or hardware capacity claim follows from this
short matrix. More message rows may evict old attempt references sooner within
the same window; a smaller DB is not proof of less write cost. Physical DB/WAL,
reusable pages, cumulative writes, retained rows and artifact bytes are distinct.

## Acceptance still outstanding

| Evidence | Status |
| --- | --- |
| Installed Studio combined authoring/control/reconnect walkthrough | Pending; the user's message display report is partial evidence only |
| Real Android combined flow and W1 Tap throughput | Pending; no device mode selected |
| Independent actual-device capacity | Pending; logical workers are not physical devices |
| Native Windows process/SQLite/ADB execution | Pending; cross-builds are not native execution |
| Applicable core and integrated sustained evidence | Pending; no 8–12-hour command executed |
| Product read/signals/message SSE | Prepared J13 contract only; not implemented by T23 |
| Launcher message consumption | Follows implemented J13, not this Development stream |

T23 tooling can be delivered with these visible open categories. The full gate
is not accepted without the required evidence or explicit user deferral of named
items. No Windows-ready or overnight-ready claim is made.

## Usage and handoff

Start with the [combined editable workflow guide](../../a2matex-runtime/examples/t23/README.md)
and the [measurement guide](../../a2matex-runtime/examples/t11/README.md#integrated-automation-profile).
The [T23 spec](t23_integrated_acceptance_and_handoff.md) retains exact contracts,
expectations, budgets and phase boundaries.

The prepared [J13 specification](../components/a2matex-runtime/j_protected_execution/j13_authorization_state_signals.md)
now names the implemented five-type event union. J13 still must implement its
authorization GET and safe Product SSE, preserve T22 publisher events and add two
authorization event types without exposing technical Development details. Current
Launcher guides explicitly retain that unavailable surface; client developers
must not use Development SSE for Product monitoring.
