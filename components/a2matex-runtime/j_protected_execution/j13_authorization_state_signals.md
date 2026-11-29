# J13 — Authorization state and Product signals

## Overview

J13 lets Launcher observe a protected Product run and know when its authorization
needs renewal. J12 already accepts a later Backend lease. This phase adds the
read and event surfaces around that operation: one authorization GET and one
customer-safe Product SSE stream. Runtime still makes no Backend request;
Launcher obtains the new lease and submits it through the existing renewal API.

The implementation reuses the existing SQLite event journal, replay service,
commit notification, HTTP stream writer and per-group authorization monitor.
A small durable authorization projection makes snapshots and event replay agree.
Node permission checks remain in RAM and do not wait for event publication.
Customers receive group/device status and safe authorization metadata, without
node IDs, workflow logic, outputs, keys or compact leases.

```mermaid
sequenceDiagram
    participant L as Launcher native client
    participant A as Product read and SSE APIs
    participant M as Existing authorization monitor and owner
    participant S as SQLite state and event journal
    participant B as Backend
    L->>A: Read Product snapshot with global cursor
    L->>A: Open Product SSE after that cursor
    M->>S: Commit current renewal-required projection and event
    S-->>A: Notify after commit
    A-->>L: Safe renewal-required event
    L->>B: Request renewed lease with customer access token
    B-->>L: Signed lease and diagnostic serverTime
    L->>M: Existing local renewal API with local token
    M->>S: Commit provenance receipt and authorization event together
    M->>M: Install verified grant in the same live owner
    A-->>L: Committed authorization event
    L->>A: Read coherent authorization and execution status
    alt Old deadline or stop wins
        M->>M: Fence attempts and finish existing settlement
        M->>S: Commit settled expiry or terminal authorization with events
        A-->>L: Safe expired or ended state
    end
    Note over M,S: Permission gates stay in RAM and never wait for SSE consumers
    Note over L,B: Launcher scheduling code and J14 fresh-session recovery remain separate
```

**Status: specified, not implemented — 2026-11-29.** This is ordered plan step
25. J11 protected starts/reads/controls and J12 local renewal are implemented in
the current working tree. Neither new J13 endpoint is available from this spec
change. Runtime, Backend, Launcher and Studio source are unchanged.

Read with [J1 wire contracts](j1_production_contracts.md#8-production-projections-events-and-existing-api-compatibility),
[J9 permission and expiry ownership](j9_authorization_gate_hard_expiry.md),
[J11 protected owner](j11_protected_start_api.md),
[J12 renewal and commit/install fencing](j12_renewal_acceptance.md),
[A6 events](../contracts/event_error_v1.md),
[A7 replay/framing](../contracts/local_api_v1.md#10-sse-replay-and-live-delivery),
[I3 delivery](../i_observability_apis/i3_replay_to_live_continuity.md), and
[I4 transport](../i_observability_apis/i4_authenticated_sse_endpoint.md).

## 1. Deliverables and boundaries

| Deliverable | Reuse | Explicitly outside J13 |
| --- | --- | --- |
| GET current/retained AuthorizationView | Product classification, public metadata and coherent live-owner checks | Raw lease/key inspection; another authorization service |
| Durable public authorization state and exact events | Existing provenance row, transaction ports and global journal | Variable/input/IR persistence; per-client receipts or broker |
| Product-only SSE | I2 notification, I3 paging, I4 writer/auth/deadlines | Studio/Launcher source changes; browser token-in-query fallback |
| State publication at existing lifecycle boundaries | Existing monitor, admission, renewal, checkpoint, cancellation and recovery | Background renewal HTTP client; another permission timer or expiry owner |
| Focused tests and existing-guide updates after verification | Current J11/J12 and I3/I4 fixtures | J14 reauthorization, J15 real Backend acceptance, native Windows acceptance claims |

Implement both routes under the existing `/api/v1` router group:

```text
GET /api/v1/product-runs/{runGroupId}/authorization
GET /api/v1/product-events
```

Read/history and streaming do not require enabled issuance trust or a Backend
connection. A Runtime with production authorization disabled can still show
retained safe history; it cannot start/renew new work through these read routes.

No dependency, device/concurrency ceiling, configurable event queue, public
filter query or new cursor sequence is introduced. Product runs keep the same
execution identity, devices, decrypted definition, continuations and RAM variable
store. User Pause and Resume behavior is unchanged.

## 2. Inspected starting point and required seams

These are current source facts, not additional future services to invent.

| Current source | Current behavior | J13 change |
| --- | --- | --- |
| `internal/services/productauthorization/gate.go` | RAM phase/revision plus coalesced wake/Changed hints; fast BeforeAttempt/BeforeDispatch checks | Keep gates free of SQL. Monitor publishes current eligible transitions; hints are not event records. |
| `productauthorization/expiry.go` | One owned monitor drives refresh, budget drain and hard-expiry settlement | Publish renewal-required before its potentially blocking budget drain, and EXPIRED after existing release acknowledgement. |
| `executionlifecycle/product_owner.go` | Quiesce/Pause/release callbacks carry grant fences and use checkpointMu | Add bounded publication callback using the same fence and serialization. Do not wait for controls or the monitor from that callback. |
| `repositories/product_renewal.go` | Receipt and sequence/deadline update share one transaction; no authorization event | Extend that same transaction with projection reset and one accepted-grant event for a real advance. Preserve no-op/replay behavior. |
| `repositories/execution_admission.go` | Product provenance uses an unqualified INSERT VALUES list with 12 values | Use explicit columns before adding projection columns; append initial authorization with the existing admission events. |
| `services/checkpoint_finish.go`, `checkpoint_cancellation.go`, `execution_recovery.go` | State and existing events share domain transaction ports | End Product authorization in those same terminal transactions, not a later cleanup write. |
| `execution/event_validation.go` and initial event table | Closed four-type union; only RunGroup events omit device correlation | Extend persistence validation to six types and three group-only types. Development delivery remains four types. |
| `repositories/execution_events.go` | Global paging/classification; unknown kind is currently treated as Product by a boolean expression | Validate kind explicitly. Unknown kind is integrity failure, never a Product disclosure decision. |
| `eventdelivery/session.go` | Suppresses Product rows; advances scan cursor across them | Preserve this default. Add a trusted Product projection mode to the same loop. |
| `api/events` | Strict decoder, framing, heartbeat, write deadline and cancellation cleanup | Share this transport with Product mode; do not duplicate a second streaming implementation. |
| `productrun/snapshot.go` and `renewal.go` | Safe view combines saved grant metadata with a coherent live phase; renewal has no event cursor | Read the new committed projection; verify live coherence without overlaying an uncommitted phase onto a captured cursor. |

J12 source is currently uncommitted, including a staged handler-test change.
Implementation must preserve that working tree and isolate its own diff for
review. Do not reset, stage or commit earlier work to make J13 easier.

## 3. Public authorization GET

### Request

```http
GET {apiBaseUrl}/product-runs/{runGroupId}/authorization
Authorization: Bearer {localSessionToken}
```

- Local Bearer authentication runs before handler validation, as on existing routes.
- runGroupId is the existing canonical UUID v4; malformed is 400.
- No query, including a bare trailing `?`, request body or replay header is accepted.
  Reject Last-Event-ID on this GET rather than treating it as an authorization cursor.
- No Content-Type is required for an empty GET. Do not require SSE Accept here.
- If the package-directory header is present, reuse optional normalization. Never
  access the filesystem, require equality with the installation root, or reopen a package.
- Missing or Development identity is 404. No endpoint implicitly selects another run.

### Success

200, `Cache-Control: no-store`, bare AuthorizationView with exactly seven fields:

```json
{
  "executionId": "11111111-1111-4111-8111-111111111111",
  "state": "RENEWAL_REQUIRED",
  "runtimeSessionId": "22222222-2222-4222-8222-222222222222",
  "leaseFamilyId": "33333333-3333-4333-8333-333333333333",
  "sequence": 2,
  "refreshAfter": "2026-11-29T08:20:00.000Z",
  "expiresAt": "2026-11-29T08:30:00.000Z"
}
```

Identifiers use existing canonical UUID v4 checks; sequence is an integer from
ExecutionLeaseInitialSequence through ExecutionLeaseMaxSequence. UTC millisecond
timestamps must parse and refreshAfter must precede expiresAt. Retained dates
can be in the past; reading history does not rerun grant freshness checks.

The public states remain ACTIVE, RENEWAL_REQUIRED, EXPIRED and ENDED. No EXPIRING,
BudgetBlocked, internal Revision/Generation, request receipt, token, envelope,
node pointer, error detail or global cursor is added to this object.

| State | Meaning for Launcher |
| --- | --- |
| ACTIVE | This grant is the current accepted authorization. Each node still needs sufficient remaining budget; execution status can be RUNNING or user-PAUSED. |
| RENEWAL_REQUIRED | Renew promptly. A scheduled notification alone does not pause eligible attempts; an insufficient attempt budget can also cause an existing safe pause. |
| EXPIRED | Existing owner has fenced, joined, checkpointed and released the definition. Ordinary renewal/Resume cannot revive it. |
| ENDED | Execution/owner termination has a durable terminal outcome. Retained metadata is history, not usable authority. |

GET never calls Backend, decrypts, extends a deadline, resumes work or writes an
event. The existing controller observation may advance its RAM clock state and
wake its monitor; the read itself performs no SQLite mutation.

### Coherent read algorithm

1. Read Product classification, current provenance, public state/reason and run
   status in one repository read transaction. ProductSnapshot also captures its
   global event watermark in that transaction.
2. Validate the complete safe projection. Terminal run statuses require ENDED;
   active run statuses cannot be served as terminal history just because an old
   process once had a deadline. Inconsistent saved identity/state is 500.
3. For terminal history return saved ENDED without a verifier, private session or
   owner. This works after restart and optional trust disablement.
4. For active Product work require its exact live owner. Missing owner after one
   bounded fresh read is an integrity failure if the run is still active; a
   fresh read that finds terminal history can return ENDED.
5. Match session/family/sequence/refresh/expiry and the public RAM phase to the
   committed projection. EXPIRING and a publication/install/stop transition in
   progress return 503. Never expose EXPIRED before release or ACTIVE based on
   newly committed metadata while old RAM gates still use the preceding grant.
6. Return the committed object. If a later transition happens after the check,
   it is delivered through its later committed event. A read is not a grant lock.

Do not loop until consistency, block a GET behind an indefinite action, or publish
from GET. One optional fresh read is the limit. ProductSnapshot must use the same
mapper and rules; no duplicate seven-field builder with different phase logic.
The bare GET has no cursor: reconnect repair uses ProductSnapshot instead.

## 4. Exact Product event contract

### Envelope and allowed set

Persist the six-type A6 union in the existing journal. Deliver only these four
kinds on `/product-events`:

| Type | Customer correlation | Payload |
| --- | --- | --- |
| RUN_GROUP_STATE_CHANGED | runGroupId | Exactly `{status}` from the committed group event |
| DEVICE_EXECUTION_STATE_CHANGED | runGroupId, deviceExecutionId | `{status}`; optional fixed safe `error` only when FAILED/INTERRUPTED and an internal error is present |
| AUTHORIZATION_STATE_CHANGED | runGroupId | Bare AuthorizationView |
| AUTHORIZATION_RENEWAL_REQUIRED | runGroupId | Exactly `{authorization: AuthorizationView, reason}` |

The envelope is `{cursor,type,occurredAt,runGroupId,payload}` plus deviceExecutionId
only for a device event. Omit nodeAttemptId and nodeId entirely. Public device
payload omits nextNodeId, including null nextNodeId. No ADB serial, output,
artifact ID or private event property survives projection.

Use the existing Product safe-error allowlist from `productrun.SafeError`, moved
to a shared internal lower layer if necessary. Preserve fixed selected-device
failure codes and EXECUTION_INTERRUPTED; map other internal failures to
`{code:"COMMAND_FAILED",message:"Product execution failed.",retryable:false}`.
A device event with no internal error contains only status. Do not copy an
internal error message or invent one for successful/cancelled states.

Build a fresh envelope and payload for Product delivery. Never marshal the raw
stored event and then try to delete a few keys from its JSON string. Unknown
stored type/kind, malformed allowed payload or broken reference is an integrity
error; filter known hidden events, fail on corrupt data, and send no raw fallback.

### Authorization payloads

AUTHORIZATION_STATE_CHANGED carries the seven-field view directly. Its state is
ACTIVE on new admission/real renewal, EXPIRED on confirmed settlement, or ENDED
on terminal completion. Entering RENEWAL_REQUIRED emits the distinct event below,
not a duplicate STATE_CHANGED event for the same transition.

```json
{
  "authorization": {
    "executionId": "11111111-1111-4111-8111-111111111111",
    "state": "RENEWAL_REQUIRED",
    "runtimeSessionId": "22222222-2222-4222-8222-222222222222",
    "leaseFamilyId": "33333333-3333-4333-8333-333333333333",
    "sequence": 2,
    "refreshAfter": "2026-11-29T08:20:00.000Z",
    "expiresAt": "2026-11-29T08:30:00.000Z"
  },
  "reason": "SCHEDULED"
}
```

For both authorization types, the nested/direct executionId must equal envelope
runGroupId. Validate exact fields, canonical IDs, bounded integer sequence and
ordered UTC timestamps before append or delivery. STATE_CHANGED accepts ACTIVE,
EXPIRED or ENDED; REQUIRED accepts only RENEWAL_REQUIRED and the exact reason
field. Reject extra fields rather than silently forwarding them.

reason is exactly SCHEDULED or ATTEMPT_BUDGET. It identifies the first **durable
public** renewal-required transition for this grant. It does not expose the next
node, timeout or variable value. If SCHEDULED wins and a budget hold occurs later,
keep that first reason; no second renewal-required event is generated.

A real advancing renewal emits ACTIVE even if the preceding persisted state was
ACTIVE, because sequence/deadlines changed. Exact receipt replay and a fresh-ID
same-current-grant no-op emit no authorization event and reset no deadline.
J14 later uses the same event type for reauthorization; no J14 behavior is added here.

### Concrete SSE frame

```text
id: 105
event: AUTHORIZATION_RENEWAL_REQUIRED
data: {"cursor":"105","type":"AUTHORIZATION_RENEWAL_REQUIRED","occurredAt":"2026-11-29T08:20:00.000Z","runGroupId":"11111111-1111-4111-8111-111111111111","payload":{"authorization":{"executionId":"11111111-1111-4111-8111-111111111111","state":"RENEWAL_REQUIRED","runtimeSessionId":"22222222-2222-4222-8222-222222222222","leaseFamilyId":"33333333-3333-4333-8333-333333333333","sequence":2,"refreshAfter":"2026-11-29T08:20:00.000Z","expiresAt":"2026-11-29T08:30:00.000Z"},"reason":"SCHEDULED"}}

```

The `id:`, `event:` and `data:` lines begin at column zero. Each frame ends with a
blank line; data is single-line UTF-8 JSON. Complete events retain A6's 16 KiB cap.

## 5. Minimal SQLite design and migration

### Extend the existing provenance row

Add exactly these two safe columns. Current identity, hash, sequence, deadlines
and J12 receipt columns remain unchanged:

```sql
ALTER TABLE product_run_provenance
 ADD COLUMN authorization_state TEXT NOT NULL DEFAULT 'ENDED'
 CHECK (authorization_state IN ('ACTIVE','RENEWAL_REQUIRED','EXPIRED','ENDED'));

ALTER TABLE product_run_provenance
 ADD COLUMN renewal_reason TEXT
 CHECK (
   (authorization_state = 'RENEWAL_REQUIRED'
    AND renewal_reason IS NOT NULL
    AND renewal_reason IN ('SCHEDULED','ATTEMPT_BUDGET'))
   OR
   (authorization_state <> 'RENEWAL_REQUIRED' AND renewal_reason IS NULL)
 );
```

No authorization table, per-transition receipt, persisted controller revision,
last-event pointer, raw grant, private key or variable snapshot is required.
Sequence plus the monotonic public state and first reason provide the CAS/dedupe
identity. Controller Revision and definition Generation stay RAM-only.

Default ENDED is intentional: upgrading a retained row never creates live
permission. Existing terminal Product rows stay readable as ENDED. An unfinished
old Product is interrupted by the existing recovery step before readiness, with
an ENDED event in that recovery transaction. No old lease is rehydrated.
Migration does not synthesize historical ACTIVE/renewal-required events.

New admissions explicitly insert ACTIVE/null. Change the current 12-value
`INSERT INTO product_run_provenance VALUES (...)` to an explicit column list;
otherwise this migration breaks every new Product start. Repository provenance
reads must include the new columns where the public projection is required.
Keep immutable grant/IR/root comparison separate from mutable public phase.

### Extend the existing event table

Create a new embedded Goose migration with a generated UTC timestamp later than
`20261128133558`; do not modify an applied migration. Rebuild execution_events
inside one migration transaction because SQLite cannot alter its closed CHECK.
The replacement keeps the same eight columns, primary key, foreign keys, payload
JSON/STRICT checks and all existing migration-defined indexes. Change only these event constraints:

```sql
CHECK (event_type IN (
 'RUN_GROUP_STATE_CHANGED','DEVICE_EXECUTION_STATE_CHANGED',
 'NODE_ATTEMPT_STATE_CHANGED','NODE_RETRY_SCHEDULED',
 'AUTHORIZATION_STATE_CHANGED','AUTHORIZATION_RENEWAL_REQUIRED'
)),
CHECK ((event_type IN (
 'RUN_GROUP_STATE_CHANGED','AUTHORIZATION_STATE_CHANGED',
 'AUTHORIZATION_RENEWAL_REQUIRED'
)) = (device_execution_id IS NULL))
```

Keep the original attempt/node correlation checks. Copy all columns explicitly,
retain each cursor byte-for-byte as an integer, then replace the old table and
restore its indexes. Do not reset event_stream_state, watermark or replay_floor;
do not renumber events or weaken foreign keys. Verify foreign_key_check and old
replay after migration. Do not globally turn off foreign-key checks as a shortcut.
There is no second Product journal or retention policy.

Down must refuse when Product provenance or either new authorization event exists,
using the existing downgrade-guard pattern. This prevents silently losing public
state or reclassifying retained history. Only an empty Product history can roll
back the two columns and old event-table constraints. No data deletion is part
of the downgrade. Test rollback on a failed copy/constraint change as well as
forward upgrade with existing Development and Product history.

Schema checks must verify the new shape. Ordinary startup/migrate-up embedding
remains portable on Linux and Windows; no external SQL files or goose executable
need shipping beside the agent.

## 6. State machine, dedupe and publication ownership

### Persisted transitions within one accepted grant

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: New admitted grant
    ACTIVE --> RENEWAL_REQUIRED: Current scheduled or budget signal committed
    ACTIVE --> EXPIRED: Hard expiry settled before a required signal was published
    RENEWAL_REQUIRED --> EXPIRED: Hard expiry settled
    ACTIVE --> ENDED: Terminal execution transaction
    RENEWAL_REQUIRED --> ENDED: Terminal execution transaction
    EXPIRED --> ENDED: Cancel or startup interruption
    ENDED --> [*]
```

A later verified sequence resets the same row to ACTIVE/null atomically with its
J12 receipt and event. That is a grant change, not a backwards transition within
the same sequence. ENDED is final for that execution. EXPIRED cannot return to
ACTIVE through J12; future J14 requires its own fresh-session workflow.

| Trigger | Transaction owner | Exact publication rule |
| --- | --- | --- |
| New Product admission | Existing Admit transaction | Insert ACTIVE/null and initial STATE_CHANGED with all existing admission records/events. |
| Scheduled refresh or insufficient next-attempt budget | Existing controller monitor through owned callback | CAS current grant to RENEWAL_REQUIRED/first reason; append one REQUIRED event. No synthetic group change just to move a cursor. |
| Real advancing renewal | Existing CommitProductRenewal transaction | Update sequence/deadlines and ACTIVE/null; insert receipt; append one STATE_CHANGED for new grant. |
| Saved receipt replay or fresh-ID identical grant | Existing J12 paths | Replay reads only. A fresh no-op inserts its binding but changes no projection/event. |
| Expiry | Monitor after existing Quiesce/Pause/release confirmation | CAS current grant to EXPIRED/null and append STATE_CHANGED. No EXPIRED event at the raw timer firing. |
| Last member finishes, group fails, Cancel or intentional stop | Existing terminal checkpoint/cancellation transaction | Preserve latest saved grant metadata, set ENDED/null, append STATE_CHANGED after existing terminal group event. |
| Crash/reopen | Existing startup recovery transaction | Commit INTERRUPTED group/devices and ENDED authorization with events before readiness; no restored grant. |

### Reuse the monitor, not an additional publisher

The current `Controller.Run` already owns refresh/expiry timers and coordination.
Add explicit publication points to that loop: renewal-required before entering
its potentially blocking budget drain, and EXPIRED after settlement/release.
Pass publication through a narrow ProductGroup callback and the existing
CheckpointService/transaction infrastructure. No extra publisher goroutine,
event queue, polling timer or global singleton is necessary.

BeforeAttempt, BeforeDispatch, Observe and transitionLocked remain memory-only.
They can publish a coalesced wake hint; they cannot call SQLite, wait for a
subscriber or send customer JSON. The monitor samples current state outside SQL,
then its callback serializes with renewal under checkpointMu and rechecks the
typed `{executionId, generation, sequence}` fence before side effects.

Do not hold c.mu or p.mu across SQL, waits or another callback. checkpointMu is
allowed to serialize a bounded authorization/control write, as it already does
in J12. Publication calls must never wait on `p.controls` or join Controller.Run;
cleanup joins the existing monitor before disposing its services/store.

### Coalescing is not event loss from a committed journal

`Changed()` and the existing monitor wake are invalidation hints, not an audit
queue. Publish the current eligible state. A superseded, never-committed old
renewal-required hint may be coalesced away if a new grant or terminal outcome
wins first. Never publish an obsolete signal after a later accepted sequence.

The guarantee is **at most one durable REQUIRED event per accepted grant when
its public projection enters RENEWAL_REQUIRED**. Once committed, that event is
replayable and cannot be replaced by a hint. This makes J1's once-per-grant rule
precise without recording every transient gate observation or introducing an
unbounded transition queue. A budget hold is still enforced immediately in RAM,
even when its optional notification has been superseded by successful renewal.

Cache a publication acknowledgement for the current fence in monitor memory if
needed to avoid redundant reads. The database state is the durable dedupe source.
A scheduled transition already committed keeps its first reason when a later
budget check closes the park channel; no second REQUIRED event or state flip.

## 7. Transaction operations and implementation algorithms

### Shared narrow projection port

Extend the existing checkpoint/cancellation/recovery transaction ports with one
shared Product-authorization capability, not another database connection:

```text
ReadProductAuthorization(ctx, runGroupId)
    -> classified safe grant metadata + public state/reason, or Development
UpdateProductAuthorization(ctx, expected, target)
    -> exact current-row CAS acknowledgement
```

A small service helper constructs/validates the target and PendingEvent in RAM;
repositories perform parameterized reads/CAS updates. Use a shared safe
AuthorizationView type/builder in an internal layer so public response/event
mapping does not import higher-level Product services into repositories.
The same domain constructors validate exact event payloads. SQL checks only basic
shape/reference ownership; it does not repeat grant cryptography or workflow rules.

For the controller-facing seam, extend its existing writer capability with
`PublishAuthorization(ctx, Publication) -> PublicationAck`. Publication captures
the immutable grant fence plus desired public state/reason and safe metadata.
ProductGroup implements the adapter through
`CheckpointService.PublishProductAuthorization`; it acquires checkpointMu,
checks the current fence/phase and calls that transaction operation. Ack carries
COMMITTED, ALREADY_TARGET or SUPERSEDED plus the exact safe resulting projection;
it is not a raw SQLite RowsAffected count. On ALREADY_TARGET renewal-required,
acknowledge the first saved reason rather than overwriting it. A confirmed
terminal SUPERSEDED result can end the monitor's memory authority; it must not
spin repeatedly trying to publish a stale state.

Standalone monitor publication wraps that port and AppendEvents in the existing
write transaction. Extend CheckpointService with a narrow publication operation
and typed acknowledgement. ProductGroup already has that service; constructor DI
need not acquire a second store or a new top-level service.

### Current-grant publication algorithm

```text
monitor samples an immutable current Snapshot
callback acquires checkpointMu
recheck live grant fence and permitted phase, without holding c.mu across I/O
read saved grant/projection in one bounded write transaction
if ended or legitimately superseded: retire this publication
if exact desired state/reason already saved: acknowledge no-op
otherwise require current identity/deadlines and a permitted same-grant transition
update projection with expected state/reason/session/family/sequence predicate
append the exact safe event and advance existing global watermark
commit; existing WithWriteTx notifies only after success
validate acknowledgement and release serialization
monitor caches acknowledgement only if the captured grant is still current
```

The service compares complete expected safe metadata read in that transaction
with the live owner's trusted provenance. SQL CAS needs the group/session/family/
sequence and expected phase/reason; do not duplicate immutable package/IR/root
policy in a large SQL predicate. Those columns are read/validated in the same
transaction and never updated by publication. A newer
sequence, already-terminal group or ended controller makes an old callback
obsolete. A same-sequence unexpected binding/definition-generation mismatch is an
integrity error, not a harmless stale callback. Never overwrite ENDED or reset
EXPIRED because a delayed notification finally acquired the lock.

Use existing checkpoint timeout and owner/shutdown deadline bounds. Renewal-required
publication is also bounded by the old accepted expiry; if expiry wins, skip the
stale signal and proceed with expiry settlement. Settled EXPIRED publication uses
the existing bounded settlement context, since the hard deadline has already
passed. Caller cancellation/stop remains observable and every callback is joined.
Use the existing bounded-callback watchdog pattern if a callback violates its
context bound: publish the fatal owner fence, join that callback, and never
dispose resources from a detached cleanup worker.

### Admission and renewal composition

Admission event order is existing group/device admission events, then initial
AUTHORIZATION_STATE_CHANGED. They share one commit/watermark; no owner handoff
occurs for a failed event append. An identical admitted start replay appends none.

For a genuine renewal extend `CommitProductRenewal` in place. Update only the
existing mutable grant fields plus ACTIVE/null, insert the safe receipt, append
the new-grant event, then commit. If its input is an identical current grant,
retain whatever public state/reason is already committed and insert only the
new no-op receipt. Do not revive RENEWAL_REQUIRED or EXPIRED using a same-grant
request. Existing eligibility still rejects fresh renewal of an expired owner.

Preserve J12's bounded complete-provenance/receipt reconciliation for an unknown
commit. The new projection/event must be part of that same commit guarantee;
never accept a receipt inserted by a separate transaction. A later terminal
transaction can legitimately supersede committed ACTIVE with ENDED while keeping
the new receipt/metadata. Reconcile that as committed terminal history, not as
permission to reinstall or retry the event append.

### Commit versus installation is explicit

The new-grant ACTIVE event is a **committed acceptance record**, not proof that
the worker has resumed or installation has returned. The SQL commit necessarily
precedes J12's RAM installation. SSE can deliver the record during that short gap.
Fast gates keep using the old authority until installation succeeds; authorization
GET/snapshot returns 503 while saved/live grants disagree. Launcher must not use
an event to bypass Runtime gates, clear user Pause or declare workflow success.

If old expiry wins after a confirmed commit, keep J12's fatal-safe outcome. Do
not delete the accepted event/receipt or publish EXPIRED for the newer grant
using the old sequence. Runtime can close the stream; startup recovery later
publishes INTERRUPTED/ENDED using the latest saved metadata. A normal terminal
outcome after commit publishes ENDED in its terminal transaction instead. This
avoids a second pending-activation table or a non-atomic outbox protocol.

### Terminal completion and recovery hooks

The existing FinishAttempt, CancelUnfinished and startup-recovery services must
append ENDED inside their **existing** state transaction. Use the shared narrow
projection port after deciding the group is terminal and before appending its
final bounded event batches. The existing group/device/attempt events remain in
their current order; append authorization ENDED last. Update acknowledgement
watermarks to include this event. A retried already-finalized checkpoint or
already-cancelled group does not append it again.

Read the latest safe grant from the same transaction, not an old controller copy.
A renewal may have committed before terminal completion even if RAM installation
was stopped. Only Product groups take the additional projection path; do not add
Product lookups or writes to every node checkpoint or loop over devices with SQL.
Extend the existing bounded batch mechanism, not AppendEvents with hidden extra
insertions: its callers require one returned cursor per supplied event.

Startup recovery has one special legacy case: migration defaulted an unfinished
old row to ENDED without inventing history. When recovery first changes that
active group to INTERRUPTED, append its ENDED event even if the migrated projection
is already ENDED. Recovery's active-group transition is the idempotency guard;
subsequent startup finds no active group and appends nothing. Existing terminal
legacy rows receive no synthetic backfill event.

Controller.End/cleanup is a memory fence, not a new terminal-status writer.
Do not publish a successful durable end before existing cancellation/checkpoint
settlement, or write after SQLite shutdown. If an infrastructure failure leaves
uncertain unfinished work, preserve that outcome for recovery. J13 never creates
a successful completion to make monitoring look tidy.

### Unknown commit and publication failure

| Outcome | Required handling |
| --- | --- |
| Known rollback/event append failure | Projection and watermark roll back together; no notify/delivery. Propagate through existing infrastructure handling; never grant extra permission. |
| Exact confirmed commit | Acknowledge once; no repeated event on retry. |
| Commit unknown | One bounded read reconciliation of complete expected safe metadata/projection and the existing operation's receipt/checkpoint identity. Atomic state+event writing makes matching committed state evidence; do not rewrite to manufacture certainty. |
| Legitimate later terminal/new-grant state during reconciliation | Retire obsolete publication or return current safe history; never apply the older state. |
| Inconsistent/ambiguous result after bounded reconciliation | Existing fatal-owner/PERSISTENCE_FAILED path; close streams on stop and leave crash recovery authoritative. |
| Slow/disconnected SSE consumer | Disconnect that consumer only. Execution/publication does not wait for it. |

Do not add persistent notification receipts for clock transitions. Same-grant
state monotonicity and existing transaction/operation identities are sufficient.
Do not scan the whole event journal to recover one acknowledgement or retry a
write with a new request ID after an unknown commit.

## 8. Product SSE request, replay and lifecycle

### Request and response

```http
GET {apiBaseUrl}/product-events
Authorization: Bearer {localSessionToken}
Accept: text/event-stream
Last-Event-ID: 104
```

Last-Event-ID is optional; supplied value is a single positive signed-64-bit-range
decimal using existing ParseEventCursor rules. No zero, sign, whitespace, array,
duplicate header or cursor query. Reject any query, including bare `?`, and any
body regardless of claimed Content-Length. Accept must be the existing single
text/event-stream value, with existing case/outer-whitespace normalization.
The optional directory header is normalized only, as on Product reads; it has
no stream-filter or filesystem meaning. Content-Type is not required.

Return 200 `text/event-stream; charset=utf-8`, no-store and
`X-Accel-Buffering: no`. Reuse exact I4 framing/flush and disable compression for
this route. Prepare/register/validate replay before writing response headers.
Return the existing JSON error envelope for failures before streaming begins.
After headers, close on stream/read/write failure; never append a JSON HTTP error
inside an SSE body or emit an invented durable error event.

Use existing constants: 15-second inactivity heartbeat, 5-second write bound,
current bounded page/event sizes and I2 fallback wait. Heartbeat is exactly the
existing comment pattern, has no id/data and allocates no journal row. Request
cancellation and owner shutdown interrupt socket writes; join the existing
cancellation AfterFunc before releasing the writer. Healthy clients can stay
connected across terminal runs and receive later Product runs from the same process.

### One replay engine, two trusted views

Keep Prepare/Run's existing Development mode as the default. Add an internal,
closed Product mode or projector selected by the router/composition, not a public
query or caller-provided arbitrary predicate. Both use the same EventReader,
observer registration, watermark/floor, pagination, wait fallback and Sink.

For every raw page row:

1. Validate cursor/order/watermark and durable classification.
2. Development view suppresses every Product row; it delivers only its original
   four Development event types with original payloads.
3. Product view suppresses Development rows and Product attempt/retry rows.
   It rebuilds the four allowed Product event shapes from section 4.
4. For a suppressed row advance only the connection's internal scan cursor.
   For a delivered row advance it only after Sink.Deliver succeeds.
5. Drain raw pages while More is true even if the page produced no public frames.
   Then use existing idle/registration/wait logic; do not busy-loop on hidden rows.

Global IDs are retained. Visible frames can jump from 104 to 119; this is normal
filtering, not lost customer events. No fake progress frame or heartbeat ID is
sent for a hidden node attempt. A client reconnects from its last **processed
visible** frame, so it may rescan hidden rows. That cursor can eventually expire
under global retention even if no new customer frame was visible; use repair.

Register before initial and subsequent reads as I3 does. A commit between initial
watermark, replay and waiting remains readable; notifications only wake readers.
Each subscriber owns one bounded page, scan position and socket writer, without
an unbounded live queue or an engine-wide subscriber/device ceiling.

### Error mapping

| Condition before streaming | HTTP / code |
| --- | --- |
| Invalid request, cursor syntax or future cursor | 400 INVALID_REQUEST |
| Missing/invalid local token | 401 UNAUTHORIZED |
| Cursor below current global replay floor | 410 EVENT_CURSOR_EXPIRED |
| Journal, projection or classification integrity/storage failure | 500 PERSISTENCE_FAILED |
| Required delivery subsystem unavailable | 503 INTERNAL_ERROR |

Authorization GET additionally uses 404 RESOURCE_NOT_FOUND for missing/Development
identity and 503 INTERNAL_ERROR for a transient incoherent live projection. All
errors use existing fixed public messages and retryable false. No body echoes a
lease, path, node or raw storage error. Logging follows existing ERROR handling
for failed HTTP requests and bounded stream-open/close records. Normal client
disconnect uses existing cancellation logging, not a per-heartbeat log.

## 9. Launcher integration behavior to document after implementation

This section specifies the handoff, not Launcher code implemented by J13.
Keep Backend customer credentials and Runtime local credentials separate.
Before every Runtime request/open/reconnect use the existing actual readiness
check and owned-process reconciliation. Streams do not keep Runtime alive after
Launcher closes. Native HTTP streaming must support Authorization headers;
never move the local token into a URL for EventSource convenience.

### Initial view and reconnect

For a known Product run, fetch its full ProductSnapshot, render it and subscribe
to Product SSE with its positive cursor. Replay closes the snapshot/open race.
The bare authorization GET is useful for refresh/reconciliation, not cursor repair.
Use decimal-string/BigInt cursor comparison; never round IDs through JavaScript Number.

If no active Product exists, active GET returns 404 rather than a zero cursor.
Open the live stream without Last-Event-ID, then re-read active snapshot once the
stream is established to cover a run admitted between that earlier 404 and open.
Never send Last-Event-ID: 0. During snapshot/stream overlap, buffer only a bounded
client batch, install the snapshot, then apply events above its cursor; on overflow
restart snapshot repair instead of retaining an unbounded UI queue.

After connection loss, reconnect with the last successfully processed visible
cursor using bounded retry and current process credentials. Events carry global
runGroupId; keep records keyed by group and ignore known-old/duplicate frames.
On 410 obtain a fresh full Product snapshot and reopen after its cursor. If idle,
use the no-active flow above. Do not repeatedly retry the expired cursor.

After Runtime replacement first obtain new readiness/credentials and a fresh
snapshot; old process ownership and RAM grants are gone. Never automatically
restart an old Product from a stream reconnect. Historical cursor values alone
do not prove process identity or resumable authorization.

### Renewal and user actions

Backend renewal also requires currentLeaseId. Retain it from the latest Backend
signed-grant metadata in native memory, together with that Backend request's
fixed base/identity. AuthorizationView intentionally contains neither leaseId
nor the compact token, so an SSE event alone is not the full Backend request.
Keep Backend-issued metadata and Runtime-accepted metadata separate while local
submission is pending, as the existing J12 guide requires.

| Signal/result | Launcher responsibility |
| --- | --- |
| REQUIRED with SCHEDULED | Schedule one Backend renewal intent for that current execution/family/session/sequence. |
| REQUIRED with ATTEMPT_BUDGET | Attempt eligible early Backend renewal promptly; Backend still decides whether both deadlines can advance. |
| Repeated/replayed signal | Deduplicate against group/session/sequence and any in-flight Backend/local intent. SSE replay is not a request to issue twice. |
| Backend returns later lease | Submit inner authorization through existing local J12 renewal with its independent fixed request ID. Keep Backend-latest and Runtime-accepted views distinct until reconciliation. |
| ACTIVE event for a later sequence | Reconcile acceptance; keep execution status/user Pause separate. A follow-up authorization GET may briefly be 503 during installation. |
| Backend denies renewal or deadlines cannot advance | Show safe failure and preserve existing Runtime budget. Never extend a local timer or busy-loop. |
| EXPIRED | Show expired/paused state; Cancel remains available. Fresh-session recovery is later J14, not ordinary Resume or another J12 request. |
| ENDED | Show retained outcome from group/device status; stop renewal for that group. ENDED alone does not mean SUCCEEDED. |
| User Pause | Display PAUSED independently of authorization state. Renewal must not trigger a client-side Resume. |

Events supplement deadline-aware native scheduling; they are not guaranteed to
arrive while Launcher is disconnected or to record a superseded uncommitted RAM
hint. Reconcile current metadata on reconnect/503. J13 does not ship the Launcher
scheduler, timers, UI or Backend client. The next ordered Launcher task owns them.
Update the existing Launcher inventory/chapter and unified manual Appendix F only
after both J13 endpoints and their real behavior are verified; do not create a
third guide or label these planned APIs available now.

## 10. Required race and failure outcomes

| Scenario | Required outcome |
| --- | --- |
| Repeated Observe/gate calls within the same grant | No per-call SQL, repeated REQUIRED event or deadline change. |
| Scheduled signal races budget hold | First persisted reason wins; at most one REQUIRED event for that grant. Hold enforcement remains immediate and independent. |
| Renewal supersedes unpublished old hint | Retire old hint; do not append it after the new-grant event. |
| Publication acquires checkpoint serialization before renewal | Old REQUIRED commits first, followed by new ACTIVE in increasing global cursor order. |
| Old publication waits behind renewal/install | Recheck sequence/generation after lock; no stale write, fatal false-positive, Pause or definition release. |
| Old expiry occurs during required publication | Old fast gates fence immediately; finish/retire bounded publication, then existing expiry settlement. Never extend authority to publish a notification. |
| Expiry Pause committed, release still pending | No EXPIRED event/GET; 503 until settlement and projection commit. |
| New-grant commit visible before RAM install | ACTIVE is a committed acceptance event; coherent reads can be 503. No worker resumes or old permit changes merely because SSE delivered. |
| Confirmed renewal followed by old-expiry install failure | J12 fatal fence; retained receipt/event, no false EXPIRED for new sequence; startup INTERRUPTION/ENDED. |
| Last member/Cancel races renewal | SQL serializes exact metadata. Terminal ENDED uses latest committed grant; no later ACTIVE/EXPIRED callback overwrites it. |
| Terminal checkpoint fails event append | Entire terminal state/projection/events roll back; existing reconciliation/fatal policy applies. |
| Disconnect during an event write | Last delivered position advances only on successful write/flush; reconnect can replay safely. |
| Commit during replay/wait registration | No missed committed row; same global ordered replay continues. |
| Page contains only hidden rows | Internal scan advances, More pages drain, ordinary heartbeat/wait works; no hidden ID reaches client. |
| Global floor advances during stream/replay | Existing expiration handling closes/repairs; no silent jump to a new watermark. |
| Owner EOF/intentional stop/slow consumer | Owner stop joins monitor/streams before store close; one slow consumer never blocks execution or another subscriber. |
| Upgrade with unfinished old Product | D6 interrupts and publishes safe ENDED before readiness; no restored key/IR/run. |

## 11. Implementation map and reviewable order

Names below identify responsibility and existing seams; keep new files small and
inside their current packages. Reuse constructors and transaction patterns first.

| Location | Concrete work |
| --- | --- |
| `internal/execution/product.go` | Shared safe view/projection/transition/ack types, legal transition checks and public error mapper reuse; keep J12 immutable provenance equality distinct from mutable state. |
| `internal/execution/event_validation.go`, `events.go` | Six persisted types, group-only auth correlation, exact payload validation/size; pure Product projection helper can live beside these types. |
| `pkg/constants` and `pkg/x-error` | Two event constants, publication disposition/operation constants where needed; reuse current limits/errors. No magic numbers in services. |
| `internal/platform/sqlitestore/migrations` and schema check | One new embedded timestamped migration; transactional event-table rebuild and two safe columns; forward/rollback/down guards. |
| `internal/repositories/product_runs.go`, `product_renewal.go`, `execution_admission.go`, `execution_events.go` | Read/CAS projection, explicit insert columns, atomic admission/renewal events, Product-only auth ownership and strict durable kind classification. |
| Existing checkpoint/cancellation/recovery domain ports and services | Optional Product ENDED helper in the existing terminal transactions; exact watermarks/unknown-commit checks and legacy recovery idempotency. |
| `internal/services/productauthorization/expiry.go`, `owner.go` | Narrow bounded publication callback; current monitor publishes required/settled expiry, caches only confirmed acknowledgements and retires stale fences. Gates remain memory-only. |
| `internal/services/executionlifecycle/product_owner.go` | Publication adapter under checkpointMu with no controls/monitor self-join; lifetime remains owned by existing ProductGroup. |
| `internal/services/productrun/snapshot.go`, `renewal.go` | Shared committed/coherent public mapper, authorization GET use case, updated renewal terminal/reconciliation semantics. |
| `internal/services/eventdelivery` | Trusted Product projection mode while preserving existing Development default, cursor/More/wakeup behavior and one session loop. |
| `internal/api/productruns` | Strict authorization-read handler; reuse request/auth/error conventions. |
| `internal/api/events` | Product stream entry using shared decoder/transport/writer; strict optional directory/bare-query checks for new route; preserve existing route contract. |
| `internal/api/router.go`, `cmd/agent` composition if needed | Register both routes; inject trusted mode through existing wiring. Regenerate Wire only through make wire if constructor changes actually require it. |
| Existing Plan integration guides/status | After verification, document actual endpoint inventory, exact usage, replay/renewal example and remaining native/live acceptance. |

Suggested review checkpoints within J13, without renumbering the roadmap:

| Checkpoint | Reviewable outcome |
| --- | --- |
| Persistence and exact event shapes | Migration/ports/domain validation pass; old history and Development tests still work. |
| Lifecycle publication and reads | Admission/renewal/required/expiry/end/recovery events are atomic, bounded and coherent; GET is testable. |
| Shared Product streaming | Both endpoints composed; privacy, replay, hidden-page and transport tests pass. |
| Acceptance and handoff | Built-agent scenario, race/build/vet/cross-build checks and verified-guide/status update complete. |

Do not stage or commit these checkpoints automatically. They are review boundaries,
not permission to mark part of the phase complete or implement later platforms.

## 12. Tests and acceptance criteria

This section defines the future implementation test scope. No tests or Runtime
source are added by the spec task. Confirm new test scope before code changes
as required by Runtime AGENTS.md; reuse J11/J12/I3/I4 SQLite/process helpers.
Tests use disposable stores and generated test keys only. Fixed signed fixtures
use existing test clocks; do not add production time overrides.

| ID | Scenario and observable acceptance |
| --- | --- |
| J13-01 | Authorization GET: local auth runs first; strict UUID/query/body/header/Last-Event-ID checks; exact seven-field response, no-store, missing/Development 404 and coherent-read 503. |
| J13-02 | Migration upgrades existing Development events, terminal Product history and one unfinished Product. Cursors, payloads, watermark/floor, indexes and FK validity survive; new admission uses explicit columns. |
| J13-03 | Both new event types pass exact domain validation; unknown/extra/private/null/type/correlation/oversize fields and mismatched payload executionId reject. Group-only auth and ownership chain remain enforced. |
| J13-04 | New admission atomically saves ACTIVE plus all state/events; forced authorization-event append failure leaves no partial run. Start replay appends nothing. |
| J13-05 | Real J12 renewal atomically updates metadata/projection/receipt/event. Unknown/wrong ack reconciles or fails closed; same-current no-op/replay causes no event or deadline reset. |
| J13-06 | Scheduled and attempt-budget triggers publish once per current durable grant with first reason preserved. Many concurrent gate/GET calls cause no per-call writes or new timers. |
| J13-07 | Deterministic blocked publication versus renewal: earlier write orders correctly; later old callback retires; superseded uncommitted hint is not replayed after a new sequence. |
| J13-08 | Before/at hard expiry, gates fence immediately. No EXPIRED event/GET before joined workers, exact Pause ack and definition release. User Pause survives all authorization changes. |
| J13-09 | Real commit/install gap: event records accepted grant, GET/snapshot rejects mixed live view, original attempts are not replayed. Late install follows J12 fatal/history behavior. |
| J13-10 | Final success/failure, active/paused Cancel and intentional stop commit ENDED with terminal rows/events. Duplicate checkpoints/Cancel/cleanup append no duplicate end. Latest saved renewal metadata wins. |
| J13-11 | Crash/reopen and migration-legacy unfinished case commit INTERRUPTED/ENDED before readiness exactly once. No key/grant/IR/variable restoration; legacy terminal reads remain ENDED without fake history. |
| J13-12 | Captured ProductSnapshot cursor corresponds to its committed projection/state. Connect after that cursor and receive every later visible event; bare authorization GET is not used for cursor repair. |
| J13-13 | Mixed Product/Development journal: original `/events` stays four-type Development-only. Product stream delivers only four safe Product kinds, with no node/attempt/nextNodeId/output/raw-error/secret bytes. Unknown kind fails closed. |
| J13-14 | Raw hidden-only pages, multiple pages, cursor gaps, commit during registration/replay and multiple consumers all use the same global cursor/floor and preserve ordering. No spin or hidden heartbeat IDs. |
| J13-15 | SSE request/auth/status/framing/replay tests: optional positive cursor, omitted live watermark, future 400, expired 410, strict body/query/headers, exact event/id/data and 15-second heartbeat. |
| J13-16 | Bounded writes, unsupported writer, client disconnect, observer cleanup and owner shutdown join all stream/monitor resources; healthy other consumers/execution continue. No goroutine leak or post-close SQL. |
| J13-17 | Real built Linux agent with controlled two-device ADB: prepare/authorize/start, open both streams, observe renewal-required, submit renewal, preserve user Pause, Resume, one dispatch per intended action and final ENDED. Inspect journal and response privacy. |
| J13-18 | Restart replay of safe Product events and exact current J12 receipt works with new credentials, without hydrating old authority. 410 repair and idle/reopen path do not lose a newly admitted run. |
| J13-19 | Focused and existing regression/race suites, fmt/build/vet/diff checks pass. Windows amd64 build/test cross-compilation passes. Native Windows and actual Backend/Launcher/Android evidence are recorded separately. |

Force ordering with blocked writer/monitor hooks and existing test clocks instead
of sleeps that guess a race. Assert committed rows, event payload/cursors, owned
resource joins and dispatch counts/journal; HTTP 200 alone is insufficient.
A forced rollback must leave state, event count and watermark unchanged. An
exact retry must not add another event. Test retention/cancellation with only
hidden rows as well as ordinary visible-event pages.

### Manual sequence after implementation

1. Follow the existing manual guide to start a long Product on ready devices.
   Keep original preparation, Backend grant, Runtime IDs and current local token.
2. GET the new authorization route; compare its state/sequence/dates with the
   authorization inside the full Product snapshot. Save that snapshot cursor.
3. In a separate Postman streaming tab open `/product-events`, local Bearer,
   Accept text/event-stream and Last-Event-ID set to that cursor. Keep `/events`
   open separately to verify Product data is absent there.
4. Observe the scheduled or budget-driven REQUIRED frame. Obtain Backend renewal
   with customer Bearer, then submit it locally using the existing J12 request.
   Verify later sequence/dates and one accepted-grant event, without repeated actions.
5. Pause explicitly and repeat renewal; authorization updates while execution
   stays PAUSED. Resume explicitly and verify only unfinished actions occur.
6. Disconnect/reconnect from a saved processed cursor. Replay is ordered and can
   include duplicates already processed locally; deduplicate rather than reissue
   Backend requests. Exercise 410 only in a disposable retention test environment.
7. Cancel or complete; verify terminal group/device status and ENDED. Repeat
   saved mutation/control requests; no repeated dispatch or duplicate end event.
8. In a dedicated unfinished run, force exit and reopen. Verify recovery before
   readiness, INTERRUPTED/ENDED, safe replay and unchanged dispatch journal.
9. Inspect read-only scoped SQLite rows/events and record host/build/device/old-new
   deadlines/results. Do not delete user history or modify live signing settings.

Illustrative scoped SQL for that future verification:

```sql
SELECT run_group_id, runtime_session_id, lease_family_id, lease_sequence,
       authorization_state, renewal_reason, refresh_after, expires_at
FROM product_run_provenance WHERE run_group_id = '<RUN_GROUP_ID>';

SELECT cursor, event_type, occurred_at, device_execution_id,
       node_attempt_id, node_id, payload_json
FROM execution_events
WHERE run_group_id = '<RUN_GROUP_ID>'
ORDER BY cursor;
```

Raw internal journal rows may contain internal node references; customer stream
bytes must not. Inspect scope-owned test data only and do not confuse internal
persistence with a public inspection API.

## 13. Implementation readiness and MVP reductions

| Question | Decision |
| --- | --- |
| Which process owns renewal HTTP? | Launcher. Runtime verifies/submits no Backend request; J12 API is unchanged. |
| Another observer/broker/queue? | No. Reuse global journal and I2–I4. Existing monitor publishes current clock transitions, with explicit atomic lifecycle hooks. |
| Must every RAM transition be journaled? | No. Only committed current public transitions. Superseded uncommitted hints can coalesce; committed events are replayed exactly. |
| Is a persisted revision/outbox/history table required? | No. Two safe columns, grant sequence, monotonic phase, first reason and existing operation identities are sufficient. |
| Do permission gates now write SQLite? | No. They remain memory-only and fence immediately; a bounded monitor callback publishes independently of SSE delivery. |
| Is ACTIVE an automatic Resume? | No. It records accepted authorization. Installation/coherent reads and user controls remain separate. |
| Can EXPIRED publish before graph release? | No. Existing settlement/release acknowledgement is required; intermediate reads can be 503. |
| Does ENDED come from cleanup after DB close? | No. Existing terminal/recovery transactions publish it; uncertain work remains for recovery. |
| Need new API cursor/version fields? | No. Authorization GET stays bare; full ProductSnapshot supplies the global watermark. |
| Does the event-table rebuild alter old events? | No. Preserve bytes/cursors/constraints/indexes; only union/correlation support expands. |
| Do existing Studio clients change? | No. Their default stream remains four Development kinds; customer projection is separate. |
| What remains deferred? | Launcher scheduler/UI/source, J14 fresh-session recovery, J15 actual Backend acceptance, native Windows/real-device acceptance and deferred Wait Variable behavior. |
| Is the spec implementation-ready? | Yes: exact endpoints/payloads, two-column design, transaction/callback ownership, state/race outcomes, source map and acceptance checks are defined. Implementation and acceptance are not claimed. |


## 14. Spec review evidence — 2026-11-29

Reviewed again against the current J11/J12 source, J1 business flow, I3/I4 replay
and transport code, and current migration/checkpoint/recovery seams. The review
resolved the following implementation decisions rather than leaving them to code:

- Reuse the existing monitor; do not consume a coalesced hint as durable history
  or add a second publisher/expiry owner.
- Keep only two safe projection columns and make legacy defaults ENDED; update
  the existing positional admission INSERT and preserve event cursors on rebuild.
- Define committed acceptance versus RAM installation, transient 503 reads,
  first durable reason, superseded hints and no-op/replay event suppression.
- Append ENDED through existing terminal transactions, including one legacy
  recovery exception; keep AppendEvents' one-input/one-cursor contract intact.
- Keep every permission gate in RAM, customer projection closed and both streams
  on the existing global replay/floor/retention mechanism.

Documentation checks: JSON examples parse; local file/anchor references and fenced
blocks were checked; the diagram source was structurally reviewed. No Mermaid
renderer/parser was available locally, so rendered-diagram acceptance is not
claimed. A disposable in-memory SQLite check verified the illustrated column
DDL, legacy default, invalid state/reason rejection, extended event-table shape,
foreign keys and unchanged existing cursor/watermark/floor during copy.

These checks validate the specification, not a completed Runtime migration or
feature. No Runtime unit/integration suite, native Windows test, Backend request,
user database migration or real Android action was executed for this spec task.
The implementation must still satisfy section 12 before availability/status and
existing Launcher/manual guides are updated.
