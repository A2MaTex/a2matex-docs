# T03 — Repeated-visit identity and compatibility migration

## Overview

T03 makes SQLite and the attempt-start contract capable of representing another
visit to the same node. A new visit starts at retry number 1, but receives a new
attempt UUID and a higher device sequence. Today a lifetime-per-node unique
constraint prevents that second visit.

Remove that constraint without losing existing records or their event/artifact
references. Carry an internal expected sequence from the worker to the begin
checkpoint so an old request cannot start work after a loop returns to the same
node. This reuses existing sequence data; no visit table or public field is added.

```mermaid
sequenceDiagram
    participant S as Store startup
    participant G as Goose migration
    participant D as SQLite
    participant W as Existing device worker
    participant C as Attempt coordinator
    participant B as Begin checkpoint
    S->>G: Apply pending identity migration before readiness
    G->>D: Rebuild attempts and preserve references atomically
    G-->>S: Version and foreign keys verified
    W->>C: Next attempt with expectedSequence N
    C->>B: Forward worker evidence
    B->>D: Read existing checkpoint in write transaction
    alt Latest sequence equals N and ownership is valid
        B->>D: Insert attempt at N plus 1 and append events
        B-->>C: Committed
        C->>C: Existing handler dispatch path
    else Stale evidence or active attempt
        B-->>C: Stale without another insert or dispatch
    end
```

**Status — 2026-11-29:** implemented and Linux-verified. The new migration was
created with Goose and exercised on disposable databases only; native Windows
execution is pending. See section 9 for verification and measured comparisons. Read with
[T01](t01_contracts_and_acceptance.md), the [controlled T02 baseline](t02_baseline.md)
and the [assignment plan](../workflow_automation_improvements_plan.md).
T04/T05 own cleanup; T06/T07 own cycle admission; T08 owns actual runner revisits.
T03 alone does not make a cyclic workflow executable through the APIs.

## 1. Scope and observed blockers

| Current location                                   | Behavior                                               | T03 change                                                                                       |
| -------------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| Initial SQLite migration                           | UNIQUE(device_execution_id,node_id,attempt_number)     | Replace the table with the same schema minus this constraint                                     |
| repositories/execution_checkpoint.go InsertAttempt | Rejects any historical same-node/same-number tuple     | Deduplicate by attempt ID; retain sequence and active-attempt constraints                        |
| BeginAttempt ownership guards                      | Check current node/status but carry no caller sequence | Require expectedSequence to equal the latest committed device sequence                           |
| Coordinator and runner handoff                     | Carry retry number/previous attempt UUID               | Also carry the worker's last confirmed sequence                                                  |
| Migration runner                                   | Goose Up with foreign_keys enabled                     | Use a narrowly scoped rebuild mode for the new migration, restoring enforcement before readiness |

Keep public NodeAttempt/RunGroup/DeviceExecution shapes, event payloads, run
request idempotency and two-checkpoint durability unchanged. No Backend/Prisma,
Studio/Launcher source, API DTO, scoped-variable table, retention implementation,
node handler or build-version bump belongs in T03. Do not enable cycles or remove
the runner's once-only guards here. Do not add dependencies.

## 2. Identity and internal sequence fence

### 2.1 Identity model

| Identity          | Meaning                                                                 |
| ----------------- | ----------------------------------------------------------------------- |
| attempt UUID      | One invocation attempt; generated freshly by the trusted runner         |
| device sequence   | Total committed begin order for this device execution                   |
| node ID           | Authored node; may appear repeatedly in attempt history                 |
| attemptNumber     | Retry number within this visit; resets to 1 on a new visit              |
| PreviousAttemptID | Existing internal reference for retry 2/3 only                          |
| ExpectedSequence  | New internal evidence: latest sequence already confirmed to this worker |

Example: Tap(1) at sequence 10, its retry Tap(2) at 11, Switch(1) at 12, then
Tap(1) at 13. Sequence and attempt UUID never reset when node ID repeats.
No public visitId or database visit counter is needed.

### 2.2 Why matching node ID is insufficient

A captured begin request for Tap can become stale. After later visits complete,
the checkpoint can legitimately point to Tap again. If its old attempt row is
eventually pruned, a primary-key lookup no longer remembers that UUID.

The old request still carries its old expected sequence, so it must fail even
when the current node/status happen to match again. Do not retain an unlimited
UUID tombstone table or infer freshness from timestamps. This fence is internal
caller evidence, not a new user-supplied HTTP field.

### 2.3 Exact request propagation

Add ExpectedSequence int64 to execution.BeginAttemptRequest and attempts.Request.
The runner supplies result.LastAttempt.Sequence when constructing each attempt
request. A new execution supplies 0. The coordinator validates and forwards the
value without replacing it with a fresh database read.

| Situation                                          | ExpectedSequence sent                              |
| -------------------------------------------------- | -------------------------------------------------- |
| First Start attempt                                | 0                                                  |
| Next ordinary node                                 | Sequence of the worker's last confirmed attempt    |
| Retry after a failed attempt                       | Sequence of that failed attempt                    |
| Pause then Resume before any attempt               | 0                                                  |
| Pause/Resume or protected epoch parking after work | Retained last confirmed sequence; never reset to 0 |
| Begin did not commit/was stale                     | Worker cannot advance the sequence or dispatch     |
| Begin/finish outcome cannot be reconciled          | Existing fatal settlement; not a fresh visit       |

ExpectedSequence is nonnegative. Retry number greater than 1 also requires a
positive expected sequence and the existing valid PreviousAttemptID. Negative
values are invalid input. Zero is not a wildcard or backward-compatibility mode.
All in-repository callers and test doubles must be updated together; do not
silently synthesize missing evidence in the service/repository.

The field belongs to the current request/continuation flow. Existing RAM
LastAttempt.Sequence already carries the evidence, so no new database column,
extra per-visit UUID or persisted continuation is introduced.

## 3. Begin, retry and completion rules

### 3.1 Begin transaction

Preserve the existing request-shape validation, timeout, writer gate and single
checkpoint-state read. In the same transaction, begin is eligible only when:

1. Group is RUNNING and device status matches the worker's expected status.
2. Current nextNodeId equals the requested node and no attempt is active.
3. LatestSequence equals request.ExpectedSequence.
4. The predecessor/retry rules below pass.
5. Existing timestamp bounds pass and the next sequence does not overflow.

Allocate sequence = LatestSequence + 1, insert and append current events in the
existing transaction. No separate read-before-write query or count of historical
visits is added. StartDevice remains conditional on QUEUED; group/device states
and event publication retain their existing semantics.

| Input/state                                                            | Result                                                                |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Valid fresh request                                                    | Existing CheckpointCommitted at expectedSequence + 1                  |
| Wrong sequence, next node/status, owner, active attempt or predecessor | Existing CheckpointStale; no insert/event/dispatch                    |
| Negative sequence or malformed retry envelope                          | Existing invalid-input path; no write                                 |
| Reused existing attempt UUID                                           | Existing stale insertion result; do not repeat handler                |
| LatestSequence at MaxInt64 with matching request                       | Existing allocate_attempt_sequence persistence failure; no wraparound |

The coordinator continues requiring a confirmed committed begin before dispatch.
It also confirms that the positive returned begin sequence is exactly the next
one: begin.Sequence - 1 equals ExpectedSequence. This comparison avoids overflow
while rejecting a wrong successful acknowledgement from a dependency/test double.
Do not reinterpret Stale as success or turn it into an automatic fresh UUID retry.

### 3.2 Fresh visits and retries

For attemptNumber 1, PreviousAttemptID stays empty. Preserve the rule that the
immediate previous attempt is absent or belongs to a different node. Direct
self-edges are unsupported by T01; restarting retry number 1 after a failure
whose retry still points to the same node must not bypass maxAttempts.

Earlier historical occurrences of the target node are irrelevant. Tap -> Switch
-> Tap has Switch as the immediate predecessor, so its new Tap visit is eligible
with a fresh UUID, number 1 and the correct expected sequence.

For retry 2/3, preserve all existing checks: the latest predecessor is the exact
PreviousAttemptID, node matches, retry number increments by one, prior status is
failed/timed-out under existing eligibility, sanitized error is retryable and
maxAttempts is not exceeded. The sequence fence also has to match. Do not broaden
which device errors or ambiguous side effects are retryable.

### 3.3 Insert and finish behavior

Remove the historical (device,node,attemptNumber) NOT EXISTS predicate from
InsertAttempt. Retain its existing attempt-ID NOT EXISTS predicate and
updateExpected behavior, plus the surviving SQLite constraints. Business/ownership
checks remain in the checkpoint service; do not duplicate them in SQL.

Finish already names an exact attempt UUID. Keep latest-sequence/next-node and
RUNNING checks before advancing. A duplicate finish for a retained finalized
attempt remains AlreadyFinalized without new events or updates. After T04 has
deleted that old row, the same finish is Stale instead; it must not affect a new
visit to the same node. No permanent receipt/tombstone is added for attempt calls.
Run-request idempotency records are separate and remain unchanged.

Preserve unknown-commit read-back: exact UUID, sequence, status, payload and
watermark evidence must match before reporting confirmation. The added fence
does not authorize dispatch when commit status is unknown. T04 must continue
protecting latest/reconciliation-required records.

## 4. SQLite migration design

### 4.1 Resulting table

Add one timestamped Goose SQL migration named <timestamp>_repeated_node_visits.sql
using the project's creation workflow during implementation. Do not edit a
previously deployed file or choose a fake historical timestamp.

Final node_attempts retains these columns, order and types:

```sql
CREATE TABLE node_attempts_rebuild (
    id TEXT PRIMARY KEY NOT NULL,
    device_execution_id TEXT NOT NULL REFERENCES device_executions(id) ON DELETE RESTRICT,
    sequence INTEGER NOT NULL CHECK (sequence > 0),
    node_id TEXT NOT NULL,
    attempt_number INTEGER NOT NULL CHECK (attempt_number BETWEEN 1 AND 3),
    status TEXT NOT NULL CHECK (status IN ('RUNNING','SUCCEEDED','FAILED','TIMED_OUT','CANCELLED','INTERRUPTED')),
    started_at INTEGER NOT NULL,
    finished_at INTEGER,
    output_json TEXT,
    error_json TEXT,
    UNIQUE (device_execution_id, sequence),
    CHECK ((status = 'RUNNING') = (finished_at IS NULL)),
    CHECK (finished_at IS NULL OR finished_at >= started_at),
    CHECK ((status = 'SUCCEEDED') = (output_json IS NOT NULL)),
    CHECK ((status IN ('FAILED','TIMED_OUT','INTERRUPTED')) = (error_json IS NOT NULL)),
    CHECK (output_json IS NULL OR (json_valid(output_json) AND json_type(output_json) = 'object')),
    CHECK (error_json IS NULL OR (json_valid(error_json) AND json_type(error_json) = 'object'))
) STRICT;
```

The only removed schema rule is UNIQUE(device_execution_id,node_id,attempt_number).
Recreate the existing node_attempts_one_running partial unique index after the
replacement is named node_attempts. Keep the device/sequence unique index and
ID primary key. Cleanup-reference indexes belong to T04, not speculative T03
indexes. Preserve referenced IDs and all existing JSON/timestamp/status bytes.

### 4.2 Foreign-key-safe upgrade

execution_events and artifacts reference node_attempts with ON DELETE RESTRICT.
Do not drop the old table under normal enforcement and expect those references
to disappear. SQLite's documented rebuild procedure changes enforcement outside
the transaction; foreign_keys cannot be toggled inside an active transaction.
See [SQLite table rebuilding](https://www.sqlite.org/lang_altertable.html#otheralter)
and [foreign_keys pragma](https://www.sqlite.org/pragma.html#pragma_foreign_keys).

Use a targeted migration-runner wrapper in sqlitestore/migrations.go:

1. Preserve existing source/history validation before upgrades. Use the existing
   provider's ordered Status list to identify pending sources.
2. Apply pending sources in order with UpByOne, aggregating the same report.
   Ordinary migrations keep enforcement ON. Only the owned repeated_node_visits
   source enters the rebuild wrapper; no filename/path comes from an HTTP request.
3. Startup already owns the store lock, has one database connection/idle slot,
   and has not exposed repositories or HTTP. Set foreign_keys OFF outside Goose's
   transaction and verify the value on that owned pooled connection.
4. Let Goose run this SQL migration and its ledger update in its normal single
   transaction. Do not add NO TRANSACTION, manual BEGIN/COMMIT or a second ledger
   writer. Do not reserve the sole sql.Conn while asking Goose to acquire another;
   that would deadlock the one-connection pool.
5. Restore and verify foreign_keys ON before another migration, schema verification,
   component readiness or returning success. On error/cancellation attempt restore
   with the existing bounded cleanup convention; on restore failure close/fail
   store startup. The URI's existing default foreign_keys(ON) remains unchanged.

No concurrent consumer can use the temporarily relaxed connection. If it is
replaced during the migration, the replacement defaults to ON; migration fails
safely rather than disabling enforcement on arbitrary new connections. Migration
failure never opens the HTTP listener or dispatches work.

Inside the Goose Up transaction:

- Create the replacement under its temporary name; copy the ten explicit columns
  using INSERT ... SELECT. Do not load history into Go or copy with SELECT *.
- Drop old node_attempts, rename replacement to node_attempts and recreate its
  partial running index. Never rename the old table first: that can rewrite
  dependent reference targets.
- Leave execution_events, artifacts, stream watermarks, Product tables and all
  other records unchanged. Do not copy/rebuild those tables or delete their rows.
- Before returning to Goose, fail the transaction if foreign_key_check reports
  any violation. A guard table is consistent with existing guarded migrations:

```sql
CREATE TEMP TABLE node_visits_fk_guard (violations INTEGER CHECK (violations = 0));
INSERT INTO node_visits_fk_guard SELECT count(*) FROM pragma_foreign_key_check;
DROP TABLE node_visits_fk_guard;
```

The assertion must be inside the same transaction, before Goose commits its
ledger row. Post-commit checking alone cannot roll back an invalid rebuild.
No writable_schema editing, dropped foreign-key constraints, automatic CASCADE,
deferred-FK reset trick or permanent FK-off configuration is acceptable.

### 4.3 Failure, reopen and downgrade

On SQL/copy/assertion failure, Goose rolls back table/index/data changes and its
version insertion. Restore enforcement, report the existing contextual migration
error and fail readiness. A later startup can retry the unapplied migration.
Existing committed earlier migrations remain committed, as with today's Goose
Up behavior. Report actual filenames/versions through current MigrationReport.

Reopening an upgraded store is a no-op migration path; do not scan/copy all attempt
rows every startup. Existing history-prefix checks and schema verification remain.
Tests must verify the changed unique indexes, not just the old object count.

Down supports only an empty node_attempts table. Its first SQL guard refuses if
any attempt exists, leaving rows/indexes/version unchanged. If empty, recreate
the old constraints and partial running index transactionally, without deleting
group/device events. No runtime downgrade command is introduced. Existing
unsupported migration-history/older-binary handling is not relaxed; do not claim
an old binary can reopen the new version. There is no automatic rollback by
discarding repeated visits, deduplicating data or resetting the database.

## 5. Performance and storage constraints

T02 showed approximately 1 ms single-worker checkpoint-call p95 on the measured
Linux host, and higher multi-worker contention. Its results are controlled, not
real Android capacity. Keep the T02 fixture/settings for comparable measurements.

The steady begin path adds one integer comparison using LatestSequence already
read by CheckpointState. It adds no SQL round trip, historical scan, mutex,
JSON field, heap collection or per-visit table. Removing the old unique index
also removes its future write-maintenance cost; no speedup is claimed in advance.

Preserve indexed latest-attempt/sequence and active-attempt lookup. Check query
plans using a representative populated temporary store; do not assert one exact
SQLite planner description string across versions. No query by historical
node/attemptNumber is needed for a fresh visit.

Upgrade cost is one table/index rebuild proportional to existing attempt data,
plus the one-time FK assertion. It needs temporary free space/WAL headroom and
can delay startup on large histories. Keep migration atomic; do not trade data
integrity for a guessed startup duration. No ADB/HTTP/filesystem artifact work
occurs inside the rebuild transaction, and no per-node VACUUM is introduced.

Before calling T03 accepted, rerun the existing T02 benchmark with the same
sample length/repeat count on the same host, serially relative to other profiling
or test jobs. Compare latency, allocations and write volume; investigate a material
regression rather than changing T01 targets after measuring. Native Windows
migration evidence is separate from cross-builds. T03 does not yet bound growing
history; T04/T05 remain mandatory before forever-loop readiness.

## 6. Implementation map and review boundaries

| File/area                                                                                    | Required change                                                                                      |
| -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| [checkpoint request](../../a2matex-runtime/internal/execution/checkpoint.go)                 | Internal ExpectedSequence field; no public JSON projection                                           |
| [attempt coordinator](../../a2matex-runtime/internal/execution/attempts/coordinator.go)      | Validate/forward the field; preserve begin-before-dispatch ordering                                  |
| [runner request construction](../../a2matex-runtime/internal/execution/runner/runner.go)     | Supply LastAttempt.Sequence, including retries/parked continuation                                   |
| [begin checkpoint](../../a2matex-runtime/internal/services/checkpoint_begin.go)              | Compare expected/current sequence with existing service ownership checks                             |
| [checkpoint repository](../../a2matex-runtime/internal/repositories/execution_checkpoint.go) | Remove only historical tuple guard; preserve ID deduplication/indexed reads                          |
| [migration runner](../../a2matex-runtime/internal/platform/sqlitestore/migrations.go)        | Ordered per-source application, narrowly scoped FK restore, same report/history checks               |
| New embedded Goose SQL file                                                                  | Rebuild exact schema; FK assertion and guarded Down                                                  |
| Existing store/checkpoint/attempt/runner test helpers                                        | Supply correct sequence evidence; add approved focused cases below                                   |
| [Execution state contract](../components/a2matex-runtime/contracts/execution_state_v1.md)    | Document repeatable node ID/retry numbering as prepared storage support, not executable loop support |

Keep the migration and complete sequence propagation in one reviewed T03 change;
shipping the schema without the stale-request fence weakens identity protection.
Do not reset ExpectedSequence in test doubles to make failures disappear. Do not
update Backend cycle rules, runtime-info 0.2.0, runner visited/output guards,
customer-message events or artifact cleanup under this task.

## 7. Focused tests and acceptance criteria

The matrix defines the proposed implementation test scope. Before adding tests,
follow Runtime AGENTS.md's test discussion rule; this spec creates no tests.
Reuse existing sqlitestore, repository, coordinator, runner, control and unknown-
commit fixtures. Use isolated temporary databases and current foreign-key settings.

| ID     | Case                                                        | Required observation                                                                                   |
| ------ | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| T03-01 | Upgrade a populated pre-T03 store                           | All attempt fields, events, artifacts and Product metadata unchanged; new version recorded once        |
| T03-02 | Reopen already-upgraded store                               | No new report entry/data copy; enforcement ON; normal reads work                                       |
| T03-03 | Same device/node/attemptNumber with different UUID/sequence | Schema allows it after upgrade; source graph still not automatically executable                        |
| T03-04 | Duplicate ID, duplicate device sequence, two RUNNING rows   | Surviving constraints reject each invalid write                                                        |
| T03-05 | Invalid status/time/JSON or missing owning device           | Existing constraints/FKs still reject; STRICT remains                                                  |
| T03-06 | Event/artifact references to older attempts                 | References survive Up and still prevent invalid parent deletion                                        |
| T03-07 | Inject copy or FK-assertion failure                         | Old schema/data/version preserved; enforcement restored; startup fails                                 |
| T03-08 | Cancellation or restore failure                             | No ready signal/dispatch; connection not exposed with enforcement OFF                                  |
| T03-09 | New/previous/next pending migrations                        | Ordered report/history preserved; only target source uses rebuild wrapper                              |
| T03-10 | Down with populated attempts                                | Refused without data loss/version advance; no deduplication                                            |
| T03-11 | Empty-store Down                                            | Old uniqueness restored transactionally; no new public downgrade support claimed                       |
| T03-12 | First begin with expected sequence 0                        | Committed sequence 1; events unchanged                                                                 |
| T03-13 | Tap -> Switch -> Tap via checkpoint fixtures                | New Tap number 1 commits at next sequence despite its older historical visit                           |
| T03-14 | Retry 2/3 with exact predecessor and sequence               | Existing permitted retry succeeds; wrong UUID/number/nonretryable error rejects                        |
| T03-15 | Reset retry to 1 while same node awaits retry               | Stale; cannot bypass maxAttempts                                                                       |
| T03-16 | Negative/missing-on-noninitial/wrong sequence               | Invalid-input or Stale as section 3 specifies; no dispatch                                             |
| T03-17 | Two begins with the same sequence and different IDs         | At most one Committed; loser Stale even if winner finishes before loser enters                         |
| T03-18 | Old begin after checkpoint returns to same node             | Stale by sequence; repeat with its old attempt row deliberately removed in the fixture                 |
| T03-19 | Duplicate old finish, retained then removed row             | AlreadyFinalized then Stale; no mutation/event affecting the current visit                             |
| T03-20 | Unknown begin/finish commit outcome                         | Existing exact read-back confirmation/fatal behavior; never a second dispatch                          |
| T03-21 | Pause/Resume and protected epoch parking                    | Expected sequence retained; no restart/replay of a completed attempt                                   |
| T03-22 | Sequence exhaustion/time regression/foreign device          | Existing safe error path; no wraparound or cross-device write                                          |
| T03-23 | Existing acyclic/API/process regressions                    | No new HTTP field or behavior change; old valid executions continue                                    |
| T03-24 | T02 repeated baseline and builds                            | Comparable results recorded; race/vet/build and Windows cross-build; native Windows separately labeled |
| T03-25 | Begin dependency reports Committed at a different sequence  | Coordinator rejects the acknowledgement before handler dispatch                                        |

T03-13 is a trusted checkpoint/storage fixture, not an admission bypass in the
application. T03-18's removal is isolated test preparation for later retention;
it must not add a live delete endpoint. API loop admission remains rejected until
the later tasks explicitly change it.

### Manual inspection after code implementation

Use a disposable populated upgrade fixture or copied test store, not hand-edited
customer data. Start the updated Runtime/migrate-up path against it, inspect the
reported migration version, then reopen it and expect no pending migrations.
Read-only inspection in DataGrip/SQLite:

```sql
SELECT name, sql FROM sqlite_schema WHERE tbl_name = 'node_attempts';
PRAGMA foreign_key_check;
SELECT device_execution_id, node_id, attempt_number, count(*) AS visits
FROM node_attempts
GROUP BY device_execution_id, node_id, attempt_number
HAVING count(*) > 1;
SELECT last_committed_cursor, replay_floor FROM event_stream_state;
```

Expect the lifetime tuple uniqueness to be absent, ID/device-sequence/running
uniqueness preserved, no FK violations and unchanged saved stream state. After
the controlled revisit fixture, the grouped query can show repeated node/number
rows with different UUIDs/sequences. Querying foreign_keys on DataGrip's own
connection does not prove Runtime's connection setting; the startup/repository
tests must assert that directly. Do not expect POST /runs to accept loops yet.

## 8. Completion and handoff

T03 is accepted only when migration preservation/rollback, full sequence
propagation, stale/retry/commit races and unchanged API behavior pass, and the
edited files/results are reported. Mark unavailable native or real-device
checks explicitly; do not replace them with cross-build claims.

Next T04 can delete eligible finalized history while protecting latest/retry/
reconciliation evidence. T08 can later remove once-only runner assumptions
without inventing another visit identity. No scoped variables are persisted and
no old run is resumed after Runtime restart.

## 9. Implementation verification — 2026-11-29

The Runtime carries `ExpectedSequence` through the runner, coordinator and begin
checkpoint. Begin compares it against the already-read latest sequence. Insert
no longer rejects historical node/retry tuples; finish identity, retry guards,
unknown-commit reconciliation and the existing two commits per attempt remain.
No Backend, Studio, Launcher, dependency, API shape or loop-admission change was
made. T04/T05 cleanup and T06–T08 executable loops are still separate work.

Implemented migration:
[20261129114432_repeated_node_visits.sql](../../a2matex-runtime/internal/platform/sqlitestore/migrations/20261129114432_repeated_node_visits.sql).
The normal startup/migrate-up path applies it before readiness. It was not run
against the user's execution store. A populated upgrade needs temporary space
for the rebuild and can take longer than the fresh-store benchmark; this task
makes no large-history migration-time claim.

### Automated evidence

| Acceptance area                                                                                                        | Evidence                                                                               |
| ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| T03-01–11: upgrade, preservation, constraints, rollback, FK restore, ordered migrations, guarded Down                  | sqlitestore migrations_test.go; existing store_test.go                                 |
| T03-12–19, 22: repeated visits, sequence fencing, pruned old requests, retries, competing starts, bounds and ownership | repositories execution_visits_test.go; adapted execution_checkpoint_test.go            |
| T03-20: uncertain commits and no redispatch                                                                            | Existing repository/coordinator read-back tests passed                                 |
| T03-21: ordinary/retry/parked sequence handoffs                                                                        | runner_test.go and continuation_test.go; existing lifecycle/control regressions passed |
| T03-23, 25: unchanged APIs and wrong committed acknowledgements                                                        | Full Runtime suite; coordinator TestBeginSequenceEvidenceBeforeDispatch                |
| T03-24: performance and platforms                                                                                      | Raw comparisons below; Linux build/race/vet and Windows compile checks                 |

Passed on the final source, using the installed Go 1.27.4 binary and a writable
temporary Go cache:

```bash
go test ./...
go test -race ./internal/platform/sqlitestore ./internal/repositories ./internal/execution/attempts ./internal/execution/runner ./internal/services/executionlifecycle
go vet ./...
make fmt
make build
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -o /tmp/a2matex-t03-agent.exe ./cmd/agent
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go test -c -o /tmp/a2matex-t03-store.test.exe ./internal/platform/sqlitestore
```

HTTP/process regressions ran with permission to open local test sockets after
the restricted sandbox rejected listeners. Native Windows migration/locking and
real Android loop behavior were not exercised. Cross-compilation is not native
acceptance, and this phase still rejects cyclic API graphs.

### T02 comparison

The unchanged T02 command ran serially relative to tests/builds: four cases,
five repeats, 12 complete runs per repeat. See
[all 20 T03 samples](t03_linux_baseline.txt). The graph SHA, Go version, SQLite
WAL/FULL settings and shared Linux host match T02. The current base commit is
40d2cd1 plus T03; T02 used 2a66caf. The intervening configuration change is not
used by this self-contained fixture. Values below are medians of per-sample
metrics, not pooled percentiles or a significance test. Latency is milliseconds;
process writes are MiB per sample and differ from retained storage.

| Case               | Controlled taps/s, T02 → T03 | Begin p95, T02 → T03 | Finish p95, T02 → T03 | Process writes, T02 → T03 |
| ------------------ | ---------------------------- | -------------------- | --------------------- | ------------------------- |
| one                | 256.3 → 261.8                | 1.085 → 1.070        | 1.059 → 1.045         | 50.32 → 45.36             |
| five               | 191.8 → 202.6                | 11.181 → 10.663      | 11.089 → 10.640       | 276.58 → 250.45           |
| five_two_observers | 173.5 → 170.5                | 12.963 → 16.083      | 13.029 → 16.177       | 271.61 → 245.77           |
| one_subprocess     | 136.7 → 135.3                | 1.100 → 1.171        | 1.140 → 1.255         | 50.34 → 45.27             |

The higher observer-call tail required investigation. SQL-body and transaction
p95 were lower in the first pass, and the production diff adds no query or
observer work. The observer case was repeated five times on the T03 checkout, then
five times on the unchanged parent exported to /tmp, with no competing test or
build jobs. The complete [follow-up samples](t03_observer_comparison.txt) retain
both results; the original higher-tail samples remain above.

| Follow-up observer case  | Controlled taps/s | Begin p95 | Finish p95 | Transaction p95 | SQL-body p95 | Process writes |
| ------------------------ | ----------------: | --------: | ---------: | --------------: | -----------: | -------------: |
| T03 working checkout     |             196.8 |     9.838 |      9.717 |           2.392 |        0.479 |         245.45 |
| Unchanged parent 40d2cd1 |             192.9 |     9.956 |      9.884 |           2.404 |        0.511 |         272.27 |

The follow-up does not reproduce a consistent T03 slowdown. Shared-host variance
limits causal claims; retain the samples rather than claim a guaranteed speedup.
Process write accounting was about 9–10% lower across the four first-pass cases.
All samples retained the expected 792/3,960 attempts, so T03 does not bound attempt
history. These controlled acyclic results do not establish actual Android tap
capacity, forever-loop readiness, an overnight storage plateau or T11 acceptance.
