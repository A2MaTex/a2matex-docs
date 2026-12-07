# T04 — Bounded completed-attempt cleanup

## Overview

T04 removes old node-attempt details after they fall outside retained event
history and are no longer needed by execution checkpoints or screenshots.
Deleting only events leaves every repeated node visit in SQLite; a forever loop
would therefore keep growing its attempt table even with a 10,000-event journal.

Extend the existing owned EventRetention service. It prunes events first, then
checks a bounded page of attempts and deletes only eligible rows. Keep one latest
attempt per device execution so checkpoint sequences and retry ownership remain
valid. History reads tell Studio when details have been pruned.

```mermaid
flowchart TD
    W[Checkpoint commits existing state and events] --> S[Coalesced maintenance signal]
    S --> M[Owned EventRetention service]
    M --> E[Prune event prefix and advance replay floor]
    E --> P[Inspect bounded attempt page in SQLite]
    P --> K{Finalized and no references and not latest?}
    K -->|Yes| D[Delete eligible attempts in transaction]
    K -->|No| R[Keep checkpoint or referenced details]
    D --> H[History API reports retained ranges]
    M --> F[Bounded retry or supervisor failure]
    A[T05 artifact eviction - later implementation] -. Releases artifact references .-> P
```

**Status — 2026-11-30:** implemented and Linux-verified. Focused repository,
checkpoint, migration, maintenance and HTTP tests pass, including race checks;
native Windows acceptance remains pending. The new index migration was exercised
on disposable databases only. T03 is the prerequisite; see section 10 for the
verification evidence and performance limits.
Read [T01 sections 4–6](t01_contracts_and_acceptance.md),
[T03](t03_repeated_visit_identity.md), [T05](t05_artifact_retention.md) and the
[assignment plan](../workflow_automation_improvements_plan.md).

## 1. Scope and decisions

| Included                                                           | Kept unchanged or deferred                                               |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| Completed-attempt retention for both execution kinds               | Development history remains private to Development runs                  |
| Existing owned worker scheduling, failure reporting and shutdown   | No per-node or per-run cleanup goroutine                                 |
| Event-reference lookup index and bounded indexed attempt sweep     | No attempt-count quota, age purge or run deletion                        |
| Additive history truncation fields                                 | Event cursor format, replay floor and SSE 410 behavior                   |
| Preserve current/latest, event-pinned and artifact-pinned attempts | T05 owns screenshot expiration and physical file cleanup                 |
| Query-plan and controlled performance acceptance                   | T06–T08 enable cycles and runner revisits; T11 proves overnight behavior |

Retain run groups, device executions, request replay identities, Product
provenance and renewal receipts. Their lifetime growth depends on new runs,
whereas this task addresses detailed growth within repeated execution. No
restart/resume of old runs, variable persistence, node catalog change, version
bump, new dependency or configuration option is introduced.

The selected policy is **event-rooted history**, rather than a second independent
10,000-attempt quota. An attempt can have multiple events, or stay protected after
its events expire. Attempt count consequently need not equal event count.

## 2. Current implementation and source map

Paths below are relative to `a2matex-runtime/`.

| File or area                                         | Current behavior                                                                          | Required implementation                                                           |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `internal/services/event_retention.go`               | Prunes events, uses `runtime.Gosched` to catch up; logs errors; `Wait` always returns nil | Own paced event/attempt maintenance, bounded retry and terminal failure           |
| `internal/repositories/execution_event_retention.go` | Deletes an oldest event prefix and advances floor atomically                              | Preserve that transaction and public behavior                                     |
| `internal/repositories/execution.go`                 | Capacity-one maintenance signal after committed appends                                   | Reuse signal; allow non-event protection-release wakes without waking SSE readers |
| `internal/repositories/execution_checkpoint.go`      | Latest sequence is derived from retained attempts; T03 fences begin requests              | Preserve the latest row for every device execution                                |
| `internal/services/checkpoint.go`                    | Serializes begin/finish through uncertain-commit read-back                                | Preserve its existing exclusion and failure path                                  |
| `internal/repositories/execution_history.go`         | Indexed ordered attempt page with one lookahead row                                       | Read global retained minimum and calculate page gaps in the same read transaction |
| `internal/execution/repository.go`                   | `AttemptPage` contains attempts and continuation                                          | Add two explicit JSON fields                                                      |
| `internal/execution/events.go`                       | Event-retention repository boundary                                                       | Extend narrowly or add a small attempt-maintenance interface alongside it         |
| `internal/api/attempts/`                             | Existing authenticated history endpoint                                                   | Preserve request validation and add response fields through the domain DTO        |
| `pkg/constants/` and `pkg/x-error/`                  | Shared policy values and classified errors                                                | Place maintenance policy/errors here, not inline service literals                 |
| `internal/platform/sqlitestore/migrations/`          | Goose-managed schema including T03                                                        | Add an index-only migration; do not edit applied migrations                       |

Implement attempt SQL in a focused repository file, for example
`internal/repositories/execution_attempt_retention.go`. Keep business scheduling
and failure policy in services. Avoid a new generic retention framework or a new
database-layer lifecycle. A small domain result type can live beside the existing
execution maintenance contracts; enums/errors follow project folders.

## 3. Exact retention contract

### 3.1 Eligibility

Delete attempt `a` only if all conditions hold in the deletion transaction:

1. Its status is finalized and `finished_at` is present.
2. No row in `execution_events` has `node_attempt_id = a.id`.
3. No row in `artifacts` has `attempt_id = a.id`.
4. A higher sequence exists for the same device execution.

Condition 4 deliberately preserves the latest attempt even for a terminal device.
It prevents `MAX(sequence)` from dropping or becoming zero and keeps T03's fence
valid. Do not synthesize a replacement sequence from row count or timestamps.
`RUNNING`, the latest failed retry evidence, and the latest Pause continuation
remain protected even after all their events are pruned.

Staged screenshots belong to an active or latest attempt. An uncertain finish is
also latest while CheckpointService holds its writer gate through read-back.
Thus conditions 1 and 4 protect pending reconciliation without a new persistent
pin table or a per-attempt maintenance registration. A later checkpoint cannot
overtake that read-back through the existing gate. Verify this invariant in the
race tests; do not assume SQLite transaction serialization alone protects work
performed after commit.

If an implementation changes this checkpoint ordering, it must retain the same
protection by joining the existing gate before deleting; it cannot weaken
eligibility. T05 separately protects artifact metadata during finish read-back.

### 3.2 Constants

| Policy                                  |    Value | Interpretation                                                   |
| --------------------------------------- | -------: | ---------------------------------------------------------------- |
| Global retained events                  |   10,000 | Existing asynchronous target                                     |
| Event deletion batch                    |      512 | Existing maximum per transaction                                 |
| Attempt scan page                       |      128 | Maximum attempt rows examined per sweep transaction              |
| Attempt deletion batch                  |      128 | Maximum rows deleted per transaction                             |
| Normal coalescing interval              | 1 second | No normal pass per incoming event                                |
| Catch-up interval                       |   100 ms | Wait between bounded passes while work remains                   |
| Transient failure delay                 | 1 second | Context-aware bounded backoff                                    |
| Consecutive transient failure limit     |        3 | Third consecutive transient failure fails the component          |
| Healthy eligible attempt backlog target |    1,024 | After warm-up under the agreed workload; excludes protected rows |

These are internal constants. There is no max-devices setting and no publisher
retention input. Backlog targets are acceptance measurements, not permission to
delete pinned rows or drop checkpoints when the target is exceeded.

## 4. Repository algorithm and migration

### 4.1 Bounded keyset sweep

Use the existing unique `(device_execution_id, sequence)` index for keyset
pagination. Carry only the last examined key and a dirty/restart flag in the
worker. Do not load every candidate, device ID or retained attempt into RAM.

Suggested internal contract, names adjustable to existing conventions:

```go
type AttemptSweepPosition struct {
    DeviceExecutionID string
    Sequence          int64
}

type AttemptPruneResult struct {
    Examined int
    Removed  int
    Next     AttemptSweepPosition
    End      bool
}

type AttemptMaintenanceRepository interface {
    // One transaction. Position is exclusive; zero starts a sweep.
    PruneAttempts(ctx context.Context, after AttemptSweepPosition) (AttemptPruneResult, error)
}
```

One operation:

1. Open the existing context-aware write transaction.
2. Select at most 128 attempt identities after the key, ordered by device and
   sequence. Include protected rows in this small scan so the last examined key
   advances even if every row is ineligible. Select identities, not output JSON.
3. Delete eligible members with one parameterized set operation. Recheck all
   eligibility predicates in SQL; do not trust a prior read or Go status cache.
4. Commit, then return counts and last examined key. The caller advances its
   cursor only after acknowledged commit.

The selection may be a CTE or bounded identity list. Do not issue a SELECT/DELETE
pair for each row. Use `EXISTS` for a higher device sequence rather than scanning
the device's full history to compute a maximum for every candidate. A partial
page or a subsequent empty page ends the sweep. An empty database ends cleanly.

New rows may sort before the current device key. A commit/protection-release
signal during an active sweep sets one dirty bit. Finish the current sweep,
restart from zero if dirty, and retain the 100 ms yield between pages. Idle
completed sweeps sleep until another coalesced signal, rather than continuously
rescanning permanent summaries/latest rows. A startup sweep is always dirty.
Rows that were latest become eligible only after a higher begin, which already
commits an event and wakes maintenance. T05 must signal after removing an artifact
reference. Lost/coalesced candidate lists therefore do not lose eligibility.

This first implementation may use the paged sweep exclusively. Returning deleted
events' attempt IDs is an optional optimization only if it reuses their bounded
batch and does not create a second work queue. It must retain the reconciliation
sweep and demonstrate a measured benefit before adding complexity.

### 4.2 Required SQL predicates

Equivalent eligibility logic, applied only to the bounded selected identities:

```sql
a.status <> 'RUNNING'
AND a.finished_at IS NOT NULL
AND NOT EXISTS (
  SELECT 1 FROM execution_events e WHERE e.node_attempt_id = a.id
)
AND NOT EXISTS (
  SELECT 1 FROM artifacts f WHERE f.attempt_id = a.id
)
AND EXISTS (
  SELECT 1 FROM node_attempts newer
  WHERE newer.device_execution_id = a.device_execution_id
    AND newer.sequence > a.sequence
)
```

Foreign keys remain `RESTRICT`. Never use CASCADE, temporarily disable foreign
keys, rewrite outputs or remove events merely to free an attempt. Event pruning
alone advances the replay floor; attempt pruning does not touch the floor or
last committed cursor and emits no synthetic execution event.

### 4.3 Index-only migration

Create a fresh Goose timestamped migration during implementation:

```sql
-- +goose Up
CREATE INDEX execution_events_node_attempt_id
ON execution_events (node_attempt_id);

-- +goose Down
DROP INDEX execution_events_node_attempt_id;
```

Keep the existing attempt device/sequence unique index, one-running partial
index and artifact attempt unique index. No new table, column, data backfill,
reset or T03 rebuild is needed. Goose generates the real timestamp; this spec
does not preallocate a migration filename. Down removes only the new index and
cannot restore deliberately expired attempt details.

Inspect `EXPLAIN QUERY PLAN` on representative retained and legacy histories.
Reference checks must use indexes; candidate enumeration must seek the keyset
and bound examined rows. Avoid OFFSET over lifetime history, a correlated
full-table scan, or sorting all attempt output payloads per pass.

## 5. Owned scheduling and failure behavior

### 5.1 One maintenance lifecycle

Retain EventRetention as the supervised component name and owner. Its iteration
is: at most one event batch, the T05 optional artifact batch when implemented,
then at most one attempt page. Separate transactions avoid a long combined
writer lock; no database transaction waits for file deletion or ADB.

- Start schedules a sweep even if no new event arrives.
- Signals are capacity-one/coalesced. Track dirty work as booleans, not counters
  or one pending object per node.
- A normal wake waits until the next permitted 1-second pass, measured from the
  previous normal pass. Do not reset a debounce timer on every event, which could
  starve maintenance under continuous traffic.
- Full event batches, unfinished sweeps or pending artifact work schedule another
  pass after 100 ms. A zero-deletion attempt page may still have unexamined rows.
- Completion of all work returns to signal wait. A signal arriving during the
  final pass must remain visible and cannot be cleared after being observed.
- Reuse timers with cancellation. Do not use `runtime.Gosched` as the catch-up
  delay or allocate a goroutine per signal.

T04 can ship without T05: omit the artifact step and keep every artifact-referenced
attempt. State that limitation in the status report rather than claiming complete
forever-loop storage bounds.

### 5.2 Failures and shutdown

| Outcome                                                                    | Required behavior                                                              |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Successful complete pass                                                   | Clear consecutive failure count; retain advanced sweep position                |
| Classified pre-commit SQLite BUSY/LOCKED                                   | Retry the failed operation after 1 second; no busy-loop                        |
| Third consecutive transient failure                                        | Store first terminal error, finish owned worker and return failure from `Wait` |
| Unknown commit result                                                      | Fail the component conservatively; do not unlink anything or guess counters    |
| Integrity, disk I/O, full disk, closed store, unclassified storage failure | Fail component through existing supervisor stop path                           |
| Owner stop/context cancellation                                            | Stop without recording an expected cancellation as maintenance failure         |
| Startup migration failure                                                  | Existing store startup fails before readiness                                  |

Current storage wrappers normalize many errors to `ErrExecutionPersistence`.
Implementation must preserve a narrow underlying/classified BUSY/LOCKED identity
at the repository boundary if required for retry; never classify all persistence
failures or parse user-facing text as transient. This classification must not
weaken checkpoint uncertain-commit handling. Error sentinels belong in
`pkg/x-error`; contextual operation/detail follows existing logging patterns.

`Wait` must return the stored terminal error rather than always nil. `Shutdown`
cancels and joins the worker within the existing shutdown context, before SQLite
closes. Maintain current component order unless an actual added dependency
requires a change. This design adds no dependency on a running CheckpointService
and no circular constructor relation. All in-flight operations use context.

Log safe operation, examined/deleted counts, duration and failure reason. Aggregate
routine progress by bounded pass; do not produce a log per removed row, SQL text,
output value, workflow or device data. Existing storage-error shutdown must not
redispatch an action with an uncertain outcome.

## 6. History API contract

### 6.1 Endpoint and response

Keep:

```text
GET /api/v1/device-executions/{deviceExecutionId}/attempts
    ?afterSequence=0&limit=100
Authorization: Bearer <runtime-session-token>
```

The existing query validation, maximum page size 100, UUID ownership checks,
Development-only access, ordering and errors remain. Add fields without
`omitempty`:

```json
{
  "attempts": [],
  "nextAfterSequence": null,
  "historyTruncated": false,
  "firstRetainedSequence": null
}
```

`firstRetainedSequence` is the device's minimum retained sequence across its
entire history, independent of the requested page. It is null if no attempt has
ever started. Since the latest row is always preserved, an execution that has
started cannot lose every attempt through T04.

`historyTruncated` is true when the global retained minimum exceeds 1, or when a
gap is visible between the requested `afterSequence` and the rows returned on
this page. It describes current visible retention, not an immutable audit flag.

### 6.2 Calculation and examples

Perform ownership check, indexed minimum lookup and existing `limit + 1` query
inside the same read transaction. Compute gaps in memory over at most 100 returned
rows. For `afterSequence = 0`, compare the first row to 1; otherwise compare it
to `afterSequence + 1`. Compare each later row to its predecessor plus 1. Avoid
overflow at the maximum accepted sequence; an empty page beyond the latest row
does not invent a missing tail. The lookahead decides continuation, not a gap
beyond the returned page.

| Retained sequences | Request          | Required fields in addition to rows                             |
| ------------------ | ---------------- | --------------------------------------------------------------- |
| None, new device   | after 0          | minimum null, truncated false, continuation null                |
| 1, 2, 3            | after 0, limit 2 | minimum 1, truncated false, continuation 2                      |
| 9001, 9002, 9003   | after 0          | minimum 9001, truncated true; return rows normally              |
| 1, 2, 8, 9         | after 2          | minimum 1, truncated true because 3–7 are missing               |
| 1, 2, 8, 9         | after 0, limit 2 | minimum 1, truncated false for this page; next page detects gap |
| 1, 2, 8, 9         | after 8          | minimum 1, truncated false for the visible contiguous page      |
| 1, 2, 8, 9         | after 99         | empty, minimum 1, truncated false, continuation null            |

Do not use `COUNT(*)` of lifetime rows to detect all gaps. Do not return 404/410
just because `afterSequence` refers to a pruned attempt. It is a numeric lower
bound, not a retained-row identity. Snapshot status and RAM outputs are unchanged.

Studio integration documentation must describe partial history and preserve the
server continuation token. The Studio member can show “Older step details have
expired”; missing history does not mean the workflow failed. Studio source work
is a handoff, not part of the Runtime implementation. Product clients still do
not gain raw attempt history. SSE continues to use cursor expiry and snapshot
repair independently of these two fields.

## 7. Performance, storage and security

- No additional SQL, pin write, timer or retention check is added to every node
  begin/finish. Existing event notification already supplies progress signals.
- Maintenance memory is one bounded page plus constant cursor/flags. It does not
  scale with elapsed iterations. Retained details are event-pinned attempts,
  artifact-pinned attempts, one latest row per device and a measured eligible
  backlog; classify these separately when reporting size.
- A sweep is linear across examined rows over time, with indexed anti-reference
  probes and indexed newer-sequence checks. The 128-row page bounds individual
  work; it does not make an arbitrarily large legacy catch-up instantaneous.
- Deletion permits SQLite page reuse. It does not immediately shrink `.sqlite3`
  or WAL files; no per-node VACUUM, automatic full VACUUM, altered WAL/synchronous
  mode or extra connection pool is introduced.
- The 1,024 eligible-backlog target is tested on T01 workloads after warm-up.
  Slower hosts must expose failure/backlog honestly; do not insert an arbitrary
  iteration/device cap to conceal overload.
- Use parameterized queries, existing store ownership and typed contexts. No
  client-selected delete SQL, cleanup API or configurable path is exposed.

## 8. Verification and acceptance

The following implementation test scope was approved on 2026-11-30. Focused
coverage and existing regressions are implemented; section 10 records executed
verification. Additional test scope still follows the repository approval rule.

| Area                | Required observable acceptance                                                                                                                      |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Migration           | Upgrade populated T03 database, preserve rows/references; index rollback leaves data; foreign-key check clean                                       |
| Eligibility         | Each final status can expire when eligible; retained event, artifact, RUNNING and latest independently prevent deletion                             |
| Sequence safety     | Multiple visits/retries; latest retained after pruning; next begin increments; stale begin/finish never dispatches again                            |
| Reconciliation race | Hold uncertain begin/finish read-back while maintenance runs; evidence survives and settlement stays correct                                        |
| Paging              | More than two batches, all-protected page, insertion before sweep key, signal during final page, restart after interrupted sweep                    |
| Events              | Floor advances only with event deletion; retained replay ordered; expired cursor still 410; rollback emits no notification                          |
| API                 | Exact section 6 examples, strict query/auth, Development isolation, simultaneous prune/read yields a coherent page                                  |
| Lifecycle           | BUSY/LOCKED bounded retry, third failure surfaced by Wait, fatal storage failure, cancellation while waiting/inside transaction, no post-close work |
| Performance         | Indexed plans, no N+1 writes, T02 comparison with retained/backlog counts and measured latency/heap/WAL                                             |
| Platform            | Linux execution and race checks; Windows cross-build plus separately recorded native SQLite/shutdown acceptance                                     |

Reuse repository/checkpoint, event-retention, history API and supervisor fixtures.
Do not enable cycles to test T04. Seed repeated visits through T03 checkpoints or
run existing acyclic fixtures enough times to pass the retained event window.
Use disposable stores; never fill or mutate the user's production database for a
benchmark. Reuse the T02 harness and record changes in maintenance scheduling.

### Manual acceptance after implementation

Use [D1 state-location rules](../components/a2matex-runtime/d_persistence/d1_sqlite_schema.md)
to isolate the store, the
[local authentication guide](../components/a2matex-runtime/integration/local_authentication.md)
to obtain the session token, and
[Studio integration](../components/a2matex-runtime/integration/studio.md) for the
existing run/snapshot/history requests. Do not invent a YAML state-directory key;
keep a disposable test process separate from the user's running Studio/Runtime.

1. Start the built Runtime with a disposable state directory using the existing
   configuration/process guide. Record build, host, state path and migration
   version. Keep real device actions out of a controlled storage test.
2. Run an acyclic fixture repeatedly, or use an explicitly documented existing
   fixture driver, until committed events exceed 10,000. T04 does not yet accept
   loop graphs. Capture run/device IDs and before/after attempt pages.
3. Allow maintenance to settle. In a read-only DB viewer inspect counts, replay
   floor, retained minimums and protected rows. Event count should converge to
   10,000; eligible attempt backlog should converge to its target. An early
   screenshot row may keep an older attempt pinned until T05.
4. Fetch history from sequence 0 and from a pruned range. Verify truncation and
   continuation rather than an expired-history HTTP error. Compare the snapshot
   terminal results, which must survive unchanged.
5. Start a new run, exercise Pause/Resume/Cancel with maintenance active and
   confirm fresh sequences and no duplicate dispatch. Reopen after an intentional
   stop: summaries survive, old runs do not resume, startup maintenance catches up.
6. Record DB/WAL sizes and heap after warm-up and settling. Distinguish reusable
   file high-water size from live eligible rows. Do not equate file size with a
   leak without these counts.

### Definition of done

T04 is complete when the migration, bounded attempt pruning, owned maintenance
failure/shutdown behavior and history fields match this contract; focused tests,
query plans and controlled performance evidence pass; Runtime contracts and the
Studio integration guide describe the delivered response. List pending native
Windows/real-device evidence explicitly. **T04 alone does not complete artifact
retention, loop execution or overnight acceptance.**

## 9. Implementation order and handoff

1. Add constants, narrow maintenance result types and the index migration.
2. Implement bounded repository pruning and history response/calculation.
3. Extend the existing worker's pacing, dirty-sweep ownership and failure return.
4. Verify checkpoint/read races, migration, API and controlled baseline.
5. Update `contracts/execution_state_v1.md`, I1 history documentation and the
   existing Studio integration guide with delivered fields/expiration behavior.
6. Hand T05 the same maintenance lifecycle and protection-release wake boundary.

T05 can add artifact work through a small optional service dependency after its
store starts. It must not add a second maintenance owner or make T04 depend on
unimplemented screenshots, cycles or publisher messages. T22 later reuses the
same event journal; publisher messages receive no special permanent retention.

## 10. Implemented acceptance and verification — 2026-11-30

**Verdict:** T04 implementation and Linux functional acceptance pass. Native
Windows acceptance is pending. No blocking defect was found in the current
implementation review. This verdict does not enable graph loops, expire
screenshots or claim T11 overnight acceptance.

### 10.1 Delivered behavior and evidence

| Requirement                        | Executed verification                                                                                                                                                           | Status                           |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| Data-preserving index migration    | Populated upgrade, Down, invalid-SQL rollback/retry, foreign-key checks; older migration tests adapted to later versions                                                        | Pass on disposable SQLite stores |
| Bounded pruning and protected rows | More than two 128-row pages; finalized outcomes; event/artifact/RUNNING/latest protection; reference release                                                                    | Pass                             |
| Checkpoint and sequence safety     | Cleanup during held uncertain-finish read-back; another begin cannot overtake; pruned stale begin/finish rejected; next sequence remains 3                                      | Pass                             |
| Maintenance ownership              | Startup cleanup, final-page signal, event-prune resweep, failed-page retry without repeating acknowledged event batch, third-failure escalation, retry reset, cancellation/join | Pass                             |
| SQLite lock classification         | Real second-connection write lock produces classified pre-commit BUSY plus persistence identity; unknown commit is never retried                                                | Pass                             |
| History API                        | Existing strict request/auth cases; empty and maximum boundaries; paginated internal gaps and expired prefix; compiled two-device HTTP run                                      | Pass                             |
| Replay and execution preservation  | Existing event-floor/replay regressions plus unchanged snapshots/idempotency and no extra dispatch after cleanup                                                                | Pass                             |
| Query plans                        | Candidate keyset, event/artifact references and higher-sequence lookups use indexes                                                                                             | Pass                             |
| Build and static checks            | `make fmt`, `go vet ./...`, `make build`, `make build-windows-x64`, diff whitespace checks                                                                                      | Pass; Windows build only         |
| Regressions and races              | `go test ./...`; race checks for services, repositories, SQLite and API packages; final retention/history race rerun                                                            | Pass                             |

The migration filename is
`20261129192317_execution_attempt_retention.sql`, generated by Goose. The timestamp
is the tool's generated identifier, not a claim that the migration was applied
to the user's existing store. No live user database migration was performed by
these checks; ordinary Runtime startup applies pending migrations when that user
starts the updated build.

The Runtime source changes remain confined to T04. There is no T05 hook
implementation, extra node checkpoint query, dependency, new retention setting,
variable table, schema version bump or Studio/Backend source change. Studio's
history DTO/response-schema handoff is documented in the existing integration
guides, including preserving the two additive response fields through IPC.

### 10.2 Built-agent acceptance with observable data

A built Linux agent was started against an isolated seeded file-backed store,
using a separate nonzero loopback port and private temporary discovery directory.
It executed no ADB commands. The store contained one already-successful device
execution with 3,000 finalized attempts and 12,000 events. The oldest 3,000 events
referenced corresponding attempts; newer events referenced the run summary.

| Observation                        | Actual result                                               |
| ---------------------------------- | ----------------------------------------------------------- |
| Startup migrations                 | Current version 20261129192317                              |
| Cleanup convergence                | 12,000 → 10,000 events; replay floor 2,000                  |
| Attempt convergence                | 3,000 → 1,000; attempts 2,001–3,000 remain event-referenced |
| History GET from 0, limit 2        | HTTP 200; sequences 2,001 and 2,002; continuation 2,002     |
| Retention fields                   | `historyTruncated: true`, `firstRetainedSequence: 2001`     |
| Run snapshot and reopen            | `SUCCEEDED` before and after intentional stop/restart       |
| Foreign-key check                  | Zero violations                                             |
| Maintenance logs                   | 16 nonempty pass samples; p95 13 ms, maximum 14 ms          |
| Time until observed cleanup target | About 1.64 seconds after readiness                          |

Maintenance log durations are whole-pass wall times, including its operations
and waits, rounded to milliseconds. This small startup test is not an isolated
transaction benchmark or proof of the 25 ms target under sustained W1/W2 load.
The first test launch correctly rejected port zero under existing configuration
validation; the completed test used an allocated nonzero port. Local detailed
logs/result were left under `/tmp/a2matex-t04-acceptance-skd7d3zq`; their summarized
observations are recorded here because temporary paths are not permanent evidence.

### 10.3 Repeated controlled baseline

Raw results: [T04 Linux baseline](t04_linux_baseline.txt). Reused the T02/T03
controlled harness: 12 fresh acyclic run groups per case, five samples for each
of four cases, no real ADB. Host: Linux 6.8.0-149-generic, ext4, Go 1.27.4,
GOMAXPROCS 12, SQLite WAL and synchronous FULL unchanged. Hardware/load affect
comparisons; these are medians of repeated samples, not statistical proof of an
optimization. The old T03 measurements were not rerun concurrently as a matched
control, so do not attribute every timing change solely to T04.

| Case                        | Controlled taps/s, T03 → T04 | Begin p95, T04 | Finish p95, T04 | Median DB + WAL | Maximum eligible backlog observed |
| --------------------------- | ---------------------------- | -------------- | --------------- | --------------- | --------------------------------- |
| One worker                  | 261.8 → 294.5                | 0.98 ms        | 0.99 ms         | 4.75 MiB        | 0                                 |
| Five workers                | 202.6 → 289.0                | 5.29 ms        | 5.26 ms         | 7.21 MiB        | 606                               |
| Five workers, two observers | 170.5 → 202.1                | 12.19 ms       | 14.36 ms        | 7.19 MiB        | 529                               |
| One local subprocess        | 135.3 → 137.0                | 1.17 ms        | 1.21 ms         | 4.75 MiB        | 0                                 |

Final snapshots in the five-worker cases contained at most 10,168 events
(168 beyond the asynchronous target), and eligible attempt backlog remained
below 1,024. Those samples end during active maintenance rather than waiting
for complete settlement. The separate built-agent check verifies convergence
after activity stops. Histories with fewer than 10,000 events rightly retain
their event-referenced attempts.

Linux process write accounting increased versus the older T03 samples:

| Case                | Median T03 writes | Median T04 writes | Change     |
| ------------------- | ----------------- | ----------------- | ---------- |
| One worker          | 45.36 MiB         | 57.36 MiB         | About +26% |
| Five workers        | 250.45 MiB        | 306.09 MiB        | About +22% |
| Five plus observers | 245.77 MiB        | 306.69 MiB        | About +25% |
| One subprocess      | 45.27 MiB         | 57.26 MiB         | About +26% |

The event-reference index adds durable index maintenance on event writes, and
retention adds deletion work. Those mechanisms are consistent with higher writes;
this comparison does not isolate their individual contribution. Reduced retained
history is not reduced lifetime bytes written. No throughput/checkpoint-latency
regression appeared in these samples; do not advertise retention as an SSD-write
optimization or weaken durability to erase the measured cost.

### 10.4 Remaining acceptance boundaries

- Native Windows SQLite, lock and process shutdown behavior must be executed on
  Windows before claiming native Windows acceptance; cross-build already passes.
- The 60-second loop workload, eight-to-twelve-hour heap/storage plateau,
  sustained maintenance-transaction p95 and control latency under that workload
  remain T09/T11 acceptance, after cycle admission and repeated execution exist.
- T05 must remove expired screenshot references/files to close artifact-pinned
  growth. T04 deliberately preserves those rows today.
- The user's ordinary installed store and actual connected Android devices were
  not used by these disposable checks.
