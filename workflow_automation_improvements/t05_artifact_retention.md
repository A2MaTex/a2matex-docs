# T05 — Bounded screenshot storage and artifact retention

## Overview

T05 limits Runtime-owned screenshot files to 256 MiB and 1,024 files. Screenshots
currently survive once committed; startup reconciliation only removes orphan
files. Repeating a screenshot node can therefore grow disk usage indefinitely
even after T04 removes other old step details.

Reserve file capacity before writing. When space is needed, expire the oldest
eligible artifacts, commit removal of their metadata, then delete their files.
Protect staged screenshots, uncertain checkpoint publication and active download
handles. If safe capacity cannot be obtained, fail the screenshot with the
existing `PERSISTENCE_FAILED` outcome. Use the T04 maintenance owner and existing
ArtifactService rather than create another database or background worker.

```mermaid
sequenceDiagram
    participant N as Screenshot handler
    participant A as ArtifactService
    participant C as Existing finish checkpoint
    participant D as SQLite metadata
    participant F as Owned PNG directory
    participant M as T04 maintenance
    N->>A: Stage validated PNG for current attempt
    A->>A: Check requested bytes and file capacity
    alt Capacity requires eligible eviction
        A->>D: Commit expiration under publication ownership
        A->>F: Unlink outside the transaction
        A->>A: Release capacity only after confirmed removal
    end
    alt Capacity available
        A->>A: Reserve actual bytes and one file
        A->>F: Write and sync staged PNG
        A-->>N: Artifact descriptor with protected stage ownership
        N-->>C: Result and staged descriptor through existing runner
        C->>D: Commit result metadata and events
        D-->>C: Commit or read-back confirmed
        C->>A: Settle stage protection
    else Protected files prevent admission
        A-->>N: PERSISTENCE_FAILED without an unaccounted file
    end
    M->>A: Bounded deferred-removal or retention pass
    M->>D: T04 can prune newly unreferenced old attempts
```

**Status — 2026-11-30:** implemented and Linux acceptance verified. Reservations,
bounded expiration/removal, checkpoint settlement, tracked download handles,
startup accounting and T04 integration are implemented. Native Windows execution
remains pending; Windows builds pass. See section 11 for executed evidence. Depends on
[T04](t04_completed_attempt_cleanup.md); read
[T01 section 4](t01_contracts_and_acceptance.md), the
[T02 baseline](t02_baseline.md) and the
[assignment plan](../workflow_automation_improvements_plan.md).

## 1. Scope and selected policy

| Included                                                              | Unchanged or deferred                                               |
| --------------------------------------------------------------------- | ------------------------------------------------------------------- |
| One global byte/file budget for Runtime-owned screenshots             | Existing screenshot modes, inputs, PNG limits and output descriptor |
| Capacity reservation, oldest-first expiration, counted failed removal | No age purge or permanent screenshot archive                        |
| Explicit download-handle lifetime and stage settlement                | Existing authenticated GET endpoint and Product privacy             |
| Paged startup accounting/reconciliation for legacy stores             | No full inventory loaded into RAM at startup                        |
| T04 maintenance hook and attempt-reference release signal             | No extra worker per artifact, run or device                         |
| Linux/Windows lifecycle and failure acceptance                        | Android gallery/export folders remain separate future features      |

Budget scope includes Development and Product files if either produces artifacts.
Do not use the Development-only download lookup to enumerate all metadata or
decide whether a Product file is owned. Public Product projection remains private.

Use oldest publication time with artifact ID as tie-breaker, not LRU: downloads
do not write access timestamps or permanently extend retention. Retained events,
attempt output JSON and Flow/Global values may still contain an expired artifact
ID. Those references are evidence, not permanent disk pins. Artifact expiration
does not rewrite the original node result or mark a successful workflow failed.

There is no node count/device cap, new public cleanup API, user-configured
retention setting, extra database or dependency. No Backend or Studio node schema
change belongs in this task. A new schema field is not needed to represent a
deleted artifact; absence of metadata already represents unavailability.

## 2. Current implementation and source map

Paths below are relative to `a2matex-runtime/`.

| Location                                                     | Current behavior                                                                                      | Required change                                                                                |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `internal/services/artifacts.go`                             | Coordinates file/metadata, startup ID map and lifecycle; read lock ends before caller closes download | Own bounded accounting, publication exclusion, stage settlement, read leases and eviction      |
| `internal/platform/artifactstore/store.go`                   | Validates PNG, generates descriptor, writes temp then final, reads and reconciles orphan files        | Separate no-write preparation from reserved write; expose safe paged inventory/removal results |
| `internal/platform/artifactstore/platform_linux.go`          | Directory-relative no-follow regular-file operations                                                  | Preserve containment and hard-link protections                                                 |
| `internal/platform/artifactstore/platform_windows.go`        | Checked local-drive handles; reads exclude delete sharing                                             | Preserve checks; never assume an open download can be unlinked                                 |
| `internal/repositories/artifacts.go`                         | Public lookup, full ID inventory, checkpoint insert                                                   | Add bounded internal inventory/expiration queries; keep public Development filter              |
| `internal/execution/artifact.go`                             | Descriptor and repository boundary                                                                    | Narrow internal inventory/read-lease contracts if needed                                       |
| `internal/services/checkpoint.go` and `checkpoint_finish.go` | Publishes artifact in outcome transaction; discard under writer gate; uncertain commit uses read-back | Settle stage protection only after known publication/discard; keep it on unknown outcome       |
| `internal/api/artifacts/handler.go`                          | Copies an `*os.File`, closes after transfer                                                           | Accept a tracked `io.ReadCloser`; close it on every success/error/disconnect path              |
| `internal/services/event_retention.go`                       | T04 owned maintenance sequence                                                                        | Add one bounded artifact pass between events and attempts                                      |
| `pkg/constants/artifact.go`, `pkg/x-error/artifact.go`       | Screenshot bounds and safe errors                                                                     | Centralize budget/batch and classified capacity/removal reasons                                |
| `cmd/agent/wire.go`, supervisor composition                  | Existing services and reverse shutdown                                                                | Inject narrow maintenance interface; regenerate Wire if constructors change                    |

Keep repository functions responsible for queries/transactional effects, and
ArtifactService responsible for policy and locks. File safety remains in
artifactstore. Small responsibility-specific files in those existing packages are
appropriate; do not introduce one-purpose modules or an export framework.

## 3. Capacity and accounting contract

### 3.1 Constants and hard normal-operation bounds

| Policy                     |                     Value | Meaning                                                             |
| -------------------------- | ------------------------: | ------------------------------------------------------------------- |
| Owned screenshot capacity  | 256 × 1,024 × 1,024 bytes | 268,435,456 bytes of PNG payload/file length                        |
| Owned file capacity        |                     1,024 | Includes counted staging and deferred-removal files                 |
| Eviction/removal page      |                  16 files | At most 16 inspected identities/removal candidates per bounded pass |
| Maximum one screenshot     |         16 MiB, unchanged | Existing per-image bound                                            |
| Maintenance pacing/failure |                T04 values | 1-second coalescing; 100 ms catch-up; classified retries            |

Count bytes using actual validated PNG length before staging and actual regular
file length during recovery. Do not substitute decoded pixel bytes, HTTP
Content-Length from a client, or only `SUM(artifacts.byte_length)`.

For admission, both must hold atomically:

```text
accounted owned bytes + requested PNG bytes <= 268435456
accounted owned files + 1 <= 1024
```

Accounted usage includes reservations not yet written, staged final files,
committed files, pinned downloads and unlinked-pending/deferred files. A temp
file renamed into its final name is one reservation, not two independently
admitted files. A failed write that leaves any temp/final file keeps its actual
remaining allocation charged conservatively until cleanup confirms absence.
Release unused reserved bytes only after the surviving file state is known.

**No additional disk allowance is granted for active devices or downloads.**
Protection consumes this same budget and can cause a capacity failure. This
avoids a supposedly bounded limit growing by 16 MiB per selected device. RAM used
by active capture/PNG processing remains subject to existing per-image bounds and
scales with active device work; this task does not promise a global RAM ceiling.

The budget measures file payload lengths. Filesystem block rounding, directory
entries, SQLite/WAL, and externally created files are additional physical disk
overhead; do not claim total process storage is exactly 256 MiB.

### 3.2 Minimal runtime state

Maintain accounting totals and a bounded map keyed by Runtime-generated artifact
UUID/file identity. Each entry can track reservation/known-file size, stage
ownership, committed or deferred-removal state and active-reader count. Use
counts per artifact rather than a growing list of completed downloads. Remove
entries once file absence is confirmed and no reservation/read ownership remains.

Do not maintain a permanent failed-delete queue, iteration list, duplicate
descriptor cache or expired-ID tombstone table. In a healthy ready store the map
is bounded by the 1,024-file budget plus transient state for the current bounded
operation, not lifetime screenshots. Legacy over-budget recovery uses paged disk
and database enumeration before readiness, rather than loading the entire legacy
inventory into this map.

Externally removed files are reconciled when touched or during bounded sweeps.
Do not optimistically free accounted capacity on a failed stat or ambiguous
removal. Unknown externally added files do not justify overwriting/deleting
arbitrary paths. Recognized safe owned files participate in reconciliation;
unrecognized, symlink/reparse or hard-linked entries remain subject to existing
safe-skip/error behavior and are logged without exposing paths.

## 4. Artifact state and ownership

| State            | Metadata/file meaning                                                  | Evictable?         | Capacity release                                               |
| ---------------- | ---------------------------------------------------------------------- | ------------------ | -------------------------------------------------------------- |
| RESERVED         | Capacity allocated before any write                                    | No                 | After cancellation proves no file remains                      |
| STAGED           | Temp/final PNG exists; attempt finish not settled                      | No                 | Only after confirmed discard/removal                           |
| COMMITTED        | Metadata and attempt outcome committed; checkpoint settlement complete | Yes if no reader   | Only after metadata expiration and physical removal            |
| DOWNLOADING      | Committed artifact with one or more live read handles                  | No                 | Closing a read removes its pin, not file bytes                 |
| RECONCILING      | Finish commit outcome unknown/read-back pending                        | No                 | After existing checkpoint resolution or restart reconciliation |
| DEFERRED_REMOVAL | No available metadata; file may remain                                 | Retry safe removal | After confirmed unlink/absence                                 |

States are internal ownership facts, not new database enums. Metadata existence
is the durable availability boundary. The filesystem is recovery evidence for
orphan removal. No distributed transaction is introduced.

### 4.1 Stage and checkpoint handoff

Refactor existing Stage minimally so validation/descriptor preparation performs
no file creation. ArtifactService obtains the actual size, assigns/receives the
Runtime-generated UUID, reserves capacity and registers the stage before the
file-store write. Keep existing full PNG/dimension validation and digest checks;
avoid decoding the image an extra time solely for accounting.

The protected stage remains registered after Stage returns. Keep the existing
finish transaction ordering: attempt result, artifact metadata and events commit
together. Add a narrow settlement callback to the existing checkpoint artifact
collaborator:

- Confirmed success/publication: change stage to committed/eligible after the
  finish acknowledgement or successful uncertain-commit read-back.
- Confirmed rollback, stale request or non-artifact outcome: use the existing
  ownership-checked discard path; mark deferred removal if cleanup fails.
- Unconfirmed commit/read-back failure: leave the stage protected. Existing
  checkpoint fatal shutdown handles the uncertain execution; do not evict its
  file or attempt to dispatch the screenshot again.
- Duplicate finish: check durable ownership before settling/discarding; never
  unlink a descriptor already published by another confirmed finish.

Execute settlement while still inside the checkpoint writer ownership, after its
SQLite transaction/read-back has ended. Keep the callback lightweight. It may
look up durable ownership through the existing discard logic but must not begin
a nested transaction while another connection is held.

### 4.2 Lock ordering and composition

Reuse ArtifactService's lifecycle lock for opened store lifetime, and add a small
context-aware publication/accounting gate if needed. Its protected operations
are reservation/state transitions, metadata lookup plus file-open registration,
and selection plus metadata expiration. It is not held for a whole HTTP transfer.

Use this order consistently:

```text
checkpoint writer gate, when already owned
    -> artifact lifecycle access
        -> artifact publication/accounting gate
            -> short metadata read or transaction
```

Checkpoint code finishes/releases its SQLite transaction before calling artifact
settlement. ArtifactService never acquires the checkpoint writer gate. Stage
writes and unlinks run outside SQLite transactions; a registered state prevents
eviction while the publication gate is released for file I/O. No path may hold a
database connection and then wait for an artifact gate held by a database waiter.

This avoids a constructor cycle: ArtifactService does not depend on
CheckpointService; CheckpointService already depends on its artifact collaborator.
EventRetention can receive the artifact maintenance interface. Supervisor order
must still stop/join maintenance and execution/download producers before closing
the artifact directory, then close SQLite last.

## 5. Reservation and eviction algorithm

### 5.1 Normal stage

1. Validate invocation, context, PNG and descriptor without creating a file.
2. Under publication ownership, try to reserve exact size and one file.
3. If it fits, register RESERVED and release the gate for the existing bounded
   temp-write/sync/rename. On return, update STAGED or reconcile failed-write
   leftovers; never release a reservation based only on a returned write error.
4. If it does not fit, try the shared bounded eviction operation described below.
   Recheck accounting after confirmed removals before reserving.
5. If no eligible capacity can be reclaimed, return an operation-contextual
   persistence/capacity error. Do not create a file, wait indefinitely for readers
   or keep an image queued for later publication.

Only one caller owns a capacity-reclamation cycle at a time. Use a non-queued
claim for that cycle: another insufficient-capacity Stage fails safely with a
capacity-busy reason rather than retaining a second PNG in a waiting queue.
Calls that already fit can reserve independently. Reclamation is demand-driven,
uses at most 16 identities per batch and yields 100 ms between batches, bounded
by the caller's existing attempt deadline and one traversal of the at-most-1,024
ready-store entries. It stops immediately when the request fits, no candidate
remains, cancellation occurs or an actual storage failure occurs. This is one
current screenshot call doing bounded work, not a new cleanup worker.

The maintenance service reuses the same batch function and cannot run a competing
reclamation cycle. It retries deferred files and handles coalesced capacity
demand. Do not retain a request/PNG in maintenance. Any target usage is a scalar
byte/file demand, not one queue entry per rejected screenshot. A failed request
does not become a success later; publishers may execute a new screenshot visit.

If a complete candidate traversal finds only protected files, park that capacity
demand until a protection-release/state-change signal. Do not keep waking every
100 ms to rescan the same pinned inventory. Deferred-removal failures use the
classified retry schedule, rather than treating zero progress as successful
catch-up work. A successful event/attempt category cannot reset the failure count
of an artifact operation that is still failing in the same maintenance pass.

### 5.2 Eligible oldest-first selection

Query metadata ordered by `(created_at, id)` with a keyset and LIMIT 16. Select
identities/sizes only. Exclude staged/reconciling ownership and active readers
under the same publication gate; do not keep selecting the same pinned first
page. A current staged screenshot is protected until checkpoint settlement even
if its metadata became visible just before the callback.

Already settled artifacts are eligible regardless of whether their attempt is
latest or their ID appears in retained events/variables. T04 preserves latest
attempt evidence; it does not require its screenshot forever. The available
artifact's attempt must be finalized. Any inconsistent ownership/status is a
storage integrity failure, not permission to delete uncertain work.

The service chooses candidates, then the repository transaction rechecks and
deletes the exact metadata identities/ownership. Use one bounded set operation;
do not open a database transaction per file. Keep selection and expiration under
publication exclusion so a new download cannot acquire a candidate in between.

### 5.3 Expire metadata, then remove file

For a bounded selected batch:

1. Commit conditional deletion of eligible metadata, preserving attempt rows and
   output/event JSON. No file has been removed yet.
2. On acknowledged commit, mark each selected file DEFERRED_REMOVAL. New public
   lookups now return the existing 404 projection.
3. Release transaction/publication exclusion and unlink safe owned file entries,
   at most 16 per batch. Keep exclusive removal ownership for each identity so it
   cannot be reused or counted as reclaimed concurrently.
4. On confirmed unlink or confirmed absence, decrement actual bytes/count and
   remove the accounting entry. On failure retain the charge and retry through
   bounded maintenance; log the reason.
5. Signal T04 maintenance after metadata reference removal. The event journal
   and latest-row rule still determine whether an old attempt is deletable.

If metadata commit is ambiguous, do not unlink. Re-read those bounded identities
under publication ownership to determine availability before further use; if the
result cannot be confirmed, fail the owned storage/maintenance path and preserve
files for restart. Never make an optimistic budget reservation based on an
unacknowledged delete.

No retention event is added for each expired screenshot. Existing output IDs may
become unavailable naturally. This avoids another unbounded source of detail.

### 5.4 Examples

| State/request                                      | Required result                                                      |
| -------------------------------------------------- | -------------------------------------------------------------------- |
| 250 MiB owned; new 4 MiB                           | Reserve and stage, total charged 254 MiB                             |
| 255 MiB owned; new 2 MiB; eligible old files exist | Expire/remove enough oldest eligible files, then reserve             |
| 256 MiB owned; all files staged or downloaded      | Capacity error; no additional disk file                              |
| 1,024 tiny owned files; below byte limit           | Reclaim file-count capacity before adding another PNG                |
| Metadata deleted but unlink fails                  | GET is 404; bytes/count remain charged; maintenance retries          |
| Same old artifact ID in a Flow variable            | Reference remains unchanged; GET may be 404 after expiration         |
| Request canceled after some old artifacts expired  | Do not restore expired files; release only safely unused reservation |

## 6. Download lifetime and API behavior

### 6.1 Track the handle through Close

Current `Open` returns an `*os.File` and releases its service lock immediately.
That lock does not protect the duration of streaming. Replace the internal Reader
boundary with an artifact descriptor plus `io.ReadCloser` whose Close closes the
file and releases its pin exactly once. The HTTP handler requires only Read and
Close; it does not need a raw OS file handle.

Under publication ownership:

1. Check Runtime/store state and existing Development-only metadata lookup.
2. Open and verify the regular owned file using current platform safety checks.
3. Register the active reader before releasing publication ownership.
4. Return a tracked closer. The handler defers Close immediately even when other
   validation subsequently fails.

If expiration wins first, Open returns not found. If Open wins, eviction skips
the artifact until the handle closes. Releasing the last reader wakes maintenance
without creating an execution event. Multiple readers increment a bounded
per-artifact counter; release cannot underflow or double-release. A close failure
must be logged and handled conservatively until handle state is known.

Preserve existing request cancellation, `io.CopyN`, Content-Length and no-JSON-
after-partial-response behavior. Do not return a raw file through an untracked
alternate path. Update existing API/service fixtures and smoke consumers if
their compile-time Reader shape changes.

### 6.2 Public contract

```text
GET /api/v1/artifacts/{artifactId}
Authorization: Bearer <runtime-session-token>
```

| Condition                                     | Response                                         |
| --------------------------------------------- | ------------------------------------------------ |
| Available and opened safely                   | Existing 200 image/png with exact Content-Length |
| Expired metadata or known missing file        | Existing 404 RESOURCE_NOT_FOUND                  |
| Product artifact through Development endpoint | Existing 404; no privacy change                  |
| Invalid UUID/query/body/auth                  | Existing strict error/status behavior            |
| Integrity/read failure before streaming       | Existing persistence failure projection          |
| Failure/disconnect after headers/body start   | Existing transfer abort, no appended JSON        |

No API returns internal file paths or accounting maps. No new customer download
permission is created. Update the existing Studio integration guide to say that
artifact IDs are references with bounded retention, so clients should download
needed screenshots promptly and handle 404 without failing the whole run.

## 7. Startup, crash recovery and lifecycle

### 7.1 Recover before admitting screenshots

Replace the full `ArtifactIDs` map used by ArtifactService startup with bounded
inventory lookup/pagination. The public lookup's execution-kind filter must not
be used for this internal recovery. Keep existing safe directory operations and
scan in existing directory-sized chunks, but remove files in batches of at most
16 and honor cancellation between batches.

Before artifact component readiness:

1. Open the owned directory with existing platform checks.
2. Scan safe recognized entries, inspect actual length, identify committed files,
   temp files and orphans using bounded batched metadata lookups. Aggregate usage
   without caching every legacy entry. Missing committed files remain unavailable
   and their metadata must be expired/reconciled in bounded transactions.
3. Remove abandoned staging/orphan files safely; retain failed removals in actual
   accounted usage. A final name without metadata is still an owned orphan, not
   proof of a successful node result.
4. If the inherited store exceeds either budget, expire oldest eligible committed
   artifacts and remove files in bounded passes before accepting screenshots.
   On restart there are no live download handles or RAM stage reservations.
   Existing execution recovery already settles unfinished runs; it does not
   resume or redispatch their actions.
5. Rebuild the ready-state map only after inventory fits the budget. Recheck
   directory enumeration to catch entries skipped while deletion changed it;
   use a fresh iterator for a new pass rather than reusing an EOF iterator.

Startup can take multiple bounded passes for a large old directory. Do not
report artifact readiness while an uncounted over-budget inventory is still
being trimmed in the background. If safe reconciliation cannot establish bounded
accounting, fail artifact startup with the existing persistence path and leave
user data intact for diagnosis. Do not silently disable all safety checks or
delete an arbitrary directory to recover.

### 7.2 Crash boundaries

| Crash point                                         | Recovery expectation                                                                            |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Reservation only, before file creation              | RAM reservation disappears; no file charged after scan                                          |
| Temp/final file exists, no committed metadata       | Recognized orphan removed; unfinished execution not resumed                                     |
| Finish commit succeeded, stage callback did not run | Metadata/file preserved as committed; reconstructed without a stale RAM pin                     |
| Metadata expiration rolled back                     | File preserved because unlink follows acknowledged commit only                                  |
| Expiration committed, before unlink                 | Orphan counted and removed during startup reconciliation                                        |
| Unlink completed, accounting callback did not run   | Fresh scan confirms absence; no double charge                                                   |
| Missing/tampered committed file                     | No false 200; reconcile metadata or fail safe according to known absence versus integrity error |

No new deletion journal table is needed: metadata disappearance plus safe owned
filename inventory is sufficient to recover this one-way expiration workflow.
Do not store ciphertext, workflow values or screenshots in a new SQLite blob.

### 7.3 Runtime stop and failure policy

Quiesce new producers/read acquisitions, drain or abort owned HTTP transfers
within the existing shutdown deadline, join maintenance and active artifact file
operations, then close the directory. Preserve supervisor reverse-order shutdown
and SQLite-last closure. ArtifactService must honor Shutdown's context rather
than indefinitely waiting on a lock or reader. If the deadline expires, report
incomplete cleanup and leave recoverable files; the process exits through the
existing owner policy.

Capacity exhaustion is an ordinary screenshot `PERSISTENCE_FAILED` outcome,
not automatic Runtime shutdown. Do not mark it retryable or recapture silently.
Android capture may already have occurred; use the existing node error-policy
route and do not redispatch earlier actions.

Known Windows sharing/busy removal failures keep capacity charged, allow other
eligible eviction and retry through paced maintenance. A scan that makes no
reclaiming progress must stop the current admission cycle. Retry classification,
three-consecutive-failure escalation and successful-pass reset follow T04.
Known stage-write/download failures retain their existing node/API persistence
outcome when accounting can remain conservative and correct. Unresolved metadata
commits or inability to establish safe accounting must stop the owned component;
maintenance integrity/I/O failures follow T04's fatal policy. Do not broaden every
ordinary screenshot error into process shutdown.

ArtifactService currently returns nil from `Wait`. For fatal failures discovered
outside the maintenance worker, store the first fatal error, signal its owned
completion once and return that error from `Wait`, using the existing supervised
component pattern. Shutdown must share the once-only completion guard. Startup
failures return directly from Start. This provides an actual supervisor path
rather than logging a fatal accounting error while continuing to admit files.
Expected cancellation is not a maintenance failure. Failure of best-effort
discard can no longer be deferred silently until restart while ignoring its
charged bytes.

Log operation, reserved/owned bytes and count, batch removals, duration, deferred
count and safe reason. Avoid per-file success spam, local paths, PNG content,
workflow data or credentials. Routine resource-pressure errors and fatal storage
errors must be distinguishable in logs and verification evidence.

## 8. Database changes and performance constraints

Add one index-only Goose migration during implementation:

```sql
-- +goose Up
CREATE INDEX artifacts_created_at_id ON artifacts (created_at, id);

-- +goose Down
DROP INDEX artifacts_created_at_id;
```

This supports oldest-first keyset batches. Preserve the primary ID and unique
`attempt_id` indexes and `ON DELETE RESTRICT` reference to attempts. No artifact
state column, new cleanup table, soft-delete model or FK-disabled rebuild is
required. Down cannot restore expired metadata/files. Use a fresh real Goose
timestamp and disposable migration tests; do not apply a live migration as part
of writing the spec.

| Boundary                   | Constraint                                                                                             |
| -------------------------- | ------------------------------------------------------------------------------------------------------ |
| Ordinary node begin/finish | No new polling, per-node history scans or independent pin writes                                       |
| Screenshot                 | Existing PNG validation/write plus O(1) reservation accounting; bounded reclaim when under pressure    |
| Download                   | Existing metadata/open/read plus RAM pin/close; no last-access write                                   |
| Eviction                   | Indexed candidate page, one bounded metadata transaction, at most 16 file removals outside transaction |
| RAM                        | Healthy accounting bounded by owned-file budget; no lifetime ID list or queued PNGs                    |
| Startup legacy store       | Paged scans and batched lookups, not full ID materialization                                           |
| SQLite                     | Preserve WAL/FULL and pool; no per-image VACUUM or relaxed durability                                  |

File operations are context-aware between syscalls; do not claim arbitrary OS
filesystem syscalls can always be interrupted immediately. Exercise the existing
shutdown deadline when those operations fail/stall. Native Windows coverage is
required for sharing/reparse/handle behavior; cross-compilation alone is not proof.

## 9. Verification and acceptance

This implementation test scope was approved on 2026-11-30. Reuse
artifact store/repository/service, screenshot handler, checkpoint, API and owned
agent fixtures rather than invent a new test harness.

| Test area             | Required observation                                                                                                        |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Byte/count boundaries | Exact fit, one byte over, 1,024 tiny files, combined limit; reservations serialize across devices                           |
| Reclamation           | Oldest eligible first, skips pinned early pages, multiple bounded batches, bounded admission cycle and no queued images     |
| Publication           | Stage-to-finish pause, rollback, duplicate/stale finish, commit unknown/read-back success/failure; no premature expiration  |
| Accounting            | Temp write/sync/rename error, failed cleanup, stat/remove failure; usage released only after confirmed absence              |
| Downloads             | Open wins versus expiration wins; multiple readers, Close once, disconnect/partial transfer, last-reader wake               |
| Windows               | Live handle blocks unsafe deletion; sharing violation remains charged; native retry after Close                             |
| Recovery              | Every crash boundary in section 7.2, oversized legacy directory, missing metadata/file, interrupted paged scan              |
| Security              | Symlink/reparse/hard link/unrecognized entry untouched; no external path deletion; Product inventory retained privately     |
| T04 composition       | Metadata removal releases eligible attempt; retained events/latest still protect it; no FK violation                        |
| Lifecycle             | Capacity outcome versus fatal storage error, maintenance retry exhaustion, no work after store close, stop deadline honored |
| Performance           | Measured physical owned bytes/files plateau; bounded bookkeeping heap, no write-transaction file I/O; query plans use index |

Adapt existing suites first. Add new cases only after the required implementation
test-scope approval. Storage tests use disposable stores/directories; failure
injection must never chmod, fill or delete the real user artifact directory.

### Manual acceptance after implementation

Use the [local authentication guide](../components/a2matex-runtime/integration/local_authentication.md)
for the token and headers, [D1](../components/a2matex-runtime/d_persistence/d1_sqlite_schema.md)
for OS state-location isolation, and the existing
[screenshot store guide](../components/a2matex-runtime/d_persistence/d5_artifact_store.md)
and [Studio API integration](../components/a2matex-runtime/integration/studio.md)
for capture/run requests. A disposable state location is an OS/test-store
selection, not a newly supported YAML key. Keep another running Runtime's store
and port separate.

1. Use the existing screenshot smoke/API guide with an explicitly disposable
   state directory and visible example JSON. Record the runtime version, host,
   configured state directory and migration version. Confirm the smoke uses the
   same intended SQLite store rather than a hidden alternate store.
2. Capture once. Read its committed artifact metadata, fetch
   `/api/v1/artifacts/{artifactId}` with the local session token, save it to a
   chosen test folder and open the PNG. Exported copies outside Runtime ownership
   are not included in its retention budget.
3. Generate sufficient **new** screenshots to exceed bytes or 1,024 files using
   an approved disposable fixture driver. Replaying one requestId is not sufficient:
   replay must not redispatch. Before T08, use acyclic runs/direct fixtures; a
   loop graph is not yet admitted.
4. Watch actual owned file sizes/count and DB metadata converge under capacity.
   Fetch an expired old ID: expect 404 while its old attempt/event may still show
   that ID. Fetch the newest settled artifact: expect a valid PNG unless later
   pressure has already expired it.
5. Hold a download open with a controlled slow reader and create capacity
   pressure. That file must survive until Close. If every candidate is protected,
   expect screenshot `PERSISTENCE_FAILED` and no additional owned file. Postman
   alone is not a deterministic slow-reader race test; use the documented fixture.
6. Inject a failed removal/commit in the disposable test driver. Observe counted
   deferred bytes, honest 404 and bounded retry/failure. Stop/restart with an
   orphan file left at an approved boundary; verify startup reconciles before
   readiness and never resumes the old action.
7. Compare T04 eligible attempt counts before/after artifact references expire.
   The active/latest attempt and retained-event references must remain. Record
   DB/WAL and file payload sizes separately; existing SQLite files need not shrink.

### Definition of done

T05 is complete when reservations enforce both budgets, staged/uncertain work and
downloads remain safe, metadata expiration and file removal recover correctly,
owned maintenance/shutdown work on supported hosts, and composed T04 cleanup plus
API behavior is verified. Update delivered artifact/history contracts, D5/F7
retention notes and existing integration guides. Record native-host limitations.
T09 still owns complete loop functionality and T11 owns overnight acceptance.

## 10. Implementation order and platform handoff

1. Add constants, oldest-first index and bounded internal repository operations.
2. Refactor no-write preparation/reserved staging and bounded startup inventory.
3. Add publication/accounting ownership, checkpoint settlement and safe discard.
4. Change internal download Reader to tracked Close and preserve HTTP behavior.
5. Add shared bounded expiration/removal operation, demand reservation and T04
   maintenance hook; connect protection-release signals without SSE wake spam.
6. Exercise capacity, uncertainty, download, restart, shutdown and Windows races;
   measure heap/files/query plans and controlled checkpoint latency.
7. Update current Runtime contracts/D5/F7/Studio integration text to delivered
   semantics and report exact verification limits.

Studio/Launcher developers must handle artifact 404 and promptly save any desired
external copy using existing authorized APIs. No UI source implementation is
required for the Runtime budget. Customer-visible publisher messages remain
T20–T24/J13 work; no screenshot retention event or Product privacy exception is
introduced here. Wait Variable stays deferred.

## 11. Delivered implementation and acceptance — 2026-11-30

**Result:** T05 is implemented and passes Linux acceptance. The existing artifact
service owns reservations/accounting and tracked read handles; the existing T04
worker owns deferred maintenance. No new worker, dependency, client request
field, Backend/Studio source change or live-user migration was introduced.

The Goose-generated migration is
`20261129194743_artifact_retention.sql`; it adds only the `(created_at,id)` index.
Migration checks used disposable databases. The user's next updated Runtime
startup applies pending migrations through the normal startup path.

| Acceptance area                 | Verified result                                                                                                                        |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Capacity and reservation        | Byte/count exact boundaries, concurrent reservations, protected-capacity failure and no unaccounted files                              |
| Expiration and deferred removal | Oldest eligible selection, pinned first-page traversal, metadata-before-unlink, charges retained on failed removal                     |
| Checkpoints                     | Stage protected during uncertain read-back; confirmed publication releases protection; existing rollback/duplicate/crash cases pass    |
| Downloads                       | Tracked idempotent Close, concurrent HTTP reads, cancellation/partial transfer regressions, no raw Product exposure                    |
| Recovery and T04                | Paged inventory, inherited quota trimming, orphan/missing-file reconciliation, unsafe-entry protection and released attempt references |
| Lifecycle                       | Active-write shutdown deadline, supervised fatal uncertainty, maintenance failure budget survives successful event phase               |
| Build/static checks             | Formatting, diff checks, `go vet ./...`, Linux build and Windows cross-build pass; Windows artifact-store test executable compiles     |
| Automated checks                | Full existing regression suite and focused race checks for services/repositories/SQLite/artifactstore/API/attempt coordinator pass     |

The final built-agent acceptance used 1,100 real 1×1 PNGs and committed metadata
in a disposable Linux store, plus an orphan PNG, abandoned temp file and unowned
text file. It sent no ADB commands and used a separate loopback port and session.

| Observable state           | Actual result                                                                         |
| -------------------------- | ------------------------------------------------------------------------------------- |
| Ready-state metadata/files | 1,024 artifact rows and 1,024 PNGs; 71,680 owned PNG bytes                            |
| Expiration                 | Oldest image returned 404; newest returned 200 with exact original PNG bytes          |
| Reconciliation             | Orphan/temp removed; unowned text file preserved                                      |
| Attempt history            | T04 reduced 1,100 attempts to 1,024; first retained sequence 77 and truncation true   |
| Stop/reopen                | Successful run and retained newest PNG survived intentional stop/restart              |
| Integrity/version          | Zero foreign-key violations; version 20261129194743                                   |
| Startup observation        | Ready in approximately 61 ms on this small local fixture; not a performance guarantee |

Detailed local evidence was left at `/tmp/a2matex-t05-acceptance-d36o7sfj`.
Temporary files are not permanent artifacts; the observable results are recorded
above. The quota acceptance uses actual production file-count limits; small
private fixture budgets exercise byte/concurrency boundaries without writing
hundreds of MiB merely for a test.

**Limits:** native Windows sharing/SQLite/process behavior has not been executed
on Windows. Its test is present and cross-compiles, but that is not native
acceptance. Sustained/overnight loop performance remains T09/T11 work. External
saved image copies and total SQLite/WAL/block overhead are outside the PNG budget.
T05 does not admit loops or implement Wait Variable. Runtime must be restarted
with the updated binary for this behavior to become active.
