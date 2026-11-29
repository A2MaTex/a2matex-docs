# J12 — Renewal acceptance

## Overview

J12 lets Launcher apply a renewed Backend lease to an already running Product.
Backend renewal is implemented. Runtime now verifies and installs a later
grant through one authenticated local endpoint. It preserves the same execution, selected
devices, decrypted definition, inputs, variables and confirmed progress.

The important change is an owned transition from the current grant to a verified
later grant. Runtime saves safe authorization metadata and a retry receipt before
publishing the new deadline to node gates. It never extends permission from an
unverified response, reopens the package or repeats an Android action. Renewal
may release an authorization-budget hold, but must preserve a user Pause.

```mermaid
sequenceDiagram
    participant L as Launcher native client
    participant B as Backend renewal API already implemented
    participant A as Existing Product API and facade
    participant O as Live ProductGroup and J9 controller
    participant S as Existing SQLite store
    L->>B: Renew the current family and expected Backend grant
    B-->>L: New signed lease and serverTime with no envelope
    L->>A: Local renewal request ID session and authorization
    A->>S: Classify Product and check saved mutation receipt
    alt Identical current accepted receipt
        A-->>L: 200 current safe authorization view with no reapplication
    else New local intent
        A->>O: Register owned mutation and verify with J6 RENEW
        O->>S: Atomically advance provenance and insert safe receipt
        alt Confirmed commit and old grant fence still valid
            O->>O: Install verified deadlines and wake existing monitor
            O->>O: Clear only authorization hold when execution can continue safely
            A-->>L: 200 authorization view
        else Expired invalid stopped or persistence uncertain
            O->>O: Keep old fence or take existing bounded fatal-stop path
            A-->>L: Fixed safe error without granting permission
        end
    end
    Note over O,S: No key opening decryption new run or variable persistence
    Note over L,O: J13 signals and J14 fresh-session reauthorization are deferred
```

**Status: implemented and locally verified — 2026-11-28.** Ordered plan step 24.
The local renewal endpoint, embedded receipt migration and live installation are
available. Linux full/focused/race and managed-agent checks pass, with Windows
build/test cross-compilation. Real Backend/customer/Android and native Windows
acceptance remain pending. J13 signals and J14 reauthorization remain deferred.

Read with [J1 wire and lifecycle contracts](j1_production_contracts.md),
[J9 controller and engine handoff](j9_authorization_gate_hard_expiry.md),
[J11 protected owner and provenance](j11_protected_start_api.md),
[Backend renewal](../../a2matex-backend/commerce_entitlement_execution/execution_authorization.md#15-backend-lease-renewal-implementation-contract),
[public renewal fixtures](fixtures/renewal/README.md), and the
[ordered plan](../../../phase_j_implementation.md).

### Read this spec in implementation order

| Sections | Outcome |
| --- | --- |
| 1–2 | Fixed scope, current gaps and exact public request/response. |
| 3–5 | Durable retry identity, minimal SQLite change and verification rules. |
| 6–8 | Concrete owner/commit/install protocol, hold release and race handling. |
| 9–10 | Error/privacy boundaries and existing-file implementation map. |
| 11–13 | Focused tests, manual acceptance handoff and readiness review. |

Implement in three review checkpoints inside J12: storage/receipt behavior;
controller/owner renewal and race coverage; then HTTP composition and the existing
integration-guide update. These are review units, not new roadmap phase numbers.
Do not expose the endpoint until the owned installation path is tested.

## 1. Responsibility and current implementation

| In J12 | Reuse | Deferred |
| --- | --- | --- |
| POST local renewal endpoint returning AuthorizationView. | Existing Product handlers, auth, strict decoder, local errors and router. | Authorization GET endpoint and Product SSE in J13. |
| Verify and install a later grant, with exact replay behavior. | J6 RENEW mode, configured verifier and J9 anchored deadlines/gates. | New trust discovery, Backend HTTP client or renewal scheduler in Runtime. |
| One safe mutation receipt and updated Product provenance. | Existing SQLite store, transaction helpers and embedded Goose migrations. | Persisting leases, IR, variables, customer inputs or recovery of live authorization. |
| Resume authorization-held work when safe. | Existing ProductGroup continuations, epoch join and Pause/Resume checkpoints. | Reloading an expired definition or fresh RSA/session/envelope in J14. |
| Fresh snapshot consistency and owner shutdown integration. | Existing lifecycle ownership, cancellation, cleanup bounds and fatal fencing. | Launcher source changes, device ceilings and a second execution engine. |

### Source gaps that implementation must close

All paths below are relative to a2matex-runtime.

| Current code | Gap |
| --- | --- |
| internal/validation/executionlease/verifier.go and policy.go | RENEW already validates same bindings, higher sequence, advancing times and exact-current replay. Current Verified must come from the same configured Verifier instance. |
| internal/services/productauthorization/gate.go | Controller keeps a public snapshot but not the current opaque Verified grant; no installation method exists. |
| internal/services/productauthorization/expiry.go | Budget drain captures the old expiry; callbacks currently compare definition generation, not lease sequence. A stale waiter could otherwise expire a renewed run. |
| internal/services/executionlifecycle/product.go | ProductGroup owns the graph and continuations. A budget fence closes the current park channel; clearing hold before that epoch joins is unsafe. |
| product_owner.go and product_control.go in the same folder | checkpointMu serializes pause/resume SQL. Controls/cleanup are joined, but no renewable grant fence is carried through owner callbacks. |
| internal/repositories/product_runs.go | Provenance is read but never advanced; no local authorization-mutation receipts exist. |
| internal/services/productrun/snapshot.go | Public fields currently come from SQLite, with live state overlaid. Renewal requires matching sequence and deadlines to avoid a mixed view during installation. |
| internal/api/productruns and router.go | Start/read/control exist; no renewal DTO, service method or nested registration exists. |

J5's pending session was consumed by start. J12 must not Lookup or Consume it
again. The current accepted Verified grant and same live owner are the renewal
authority. A saved SQLite row alone never reconstructs that authority.

## 2. Local API contract

```http
POST /api/v1/product-runs/{runGroupId}/authorization/renew
Authorization: Bearer <current Runtime local token>
Content-Type: application/json
```

Register the suffix under the existing /api/v1 router group. Backend uses a
separate address/token and exposes a different renew route; this handler never
calls Backend. Local owner authentication and current host/origin policy apply.

```json
{
  "requestId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
  "authorization": {
    "lease": "<copy Backend data.authorization.lease>",
    "serverTime": "2026-11-28T12:20:00.000Z"
  }
}
```

- Root is exactly requestId/runtimeSessionId/authorization. Authorization is
  exactly lease/serverTime. Reject keyEnvelope and all unknown/duplicate fields.
- Route and body IDs follow the existing lowercase UUID v4 contract. Lease is a
  nonempty string within ExecutionLeaseMaxBytes; complete body is at most 32 KiB,
  including actual streamed/chunked bytes. Reject invalid types/null and trailing
  JSON. Reuse the current decoder rather than adding another parser framework.
- Parse serverTime with the existing UTC timestamp contract even on replay. It
  is diagnostic only: it never sets host time, rebases expiry or participates in
  idempotency identity. Backend may return a newer serverTime on its own replay.
- No query parameters. No devices, inputs, packageRef, packageHash, productId,
  executionId, requested expiry, sequence, public key or mode in this local body.
- Package-directory header is optional as on existing Product controls. If present,
  validate/normalize its transport shape only. Do not access the filesystem or
  require it to equal the admission root. It is not renewal identity or permission
  to change the running package. A removed/moved installation cannot block renewal
  of a definition already owned in RAM.

A successful new installation or eligible identical replay returns **200 OK**
with Cache-Control no-store and the bare existing AuthorizationView:

```json
{
  "executionId": "55555555-5555-4555-8555-555555555555",
  "state": "ACTIVE",
  "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
  "leaseFamilyId": "77777777-7777-4777-8777-777777777777",
  "sequence": 2,
  "refreshAfter": "2026-11-28T12:40:00.000Z",
  "expiresAt": "2026-11-28T12:50:00.000Z"
}
```

Backend renewal's 201/200 statuses do not carry over to this API. No success
wrapper, cursor, request receipt, signed token, key envelope or ProductSnapshot
is added. A 200 means the authorization update/replay was acknowledged; it is
not proof that a user-paused group resumed. State can already be RENEWAL_REQUIRED
if the new refresh time passed or the next attempt still lacks budget. A run
that ends after a confirmed renewal can return ENDED without being restarted.

## 3. Retry identity and replay

### 3.1 Stable local request fingerprint

Use a fixed local request ID for one submission, independent of Backend's renewal
request ID. Runtime does not receive the latter and cannot enforce inequality.
Hash a deterministic serialization of these decoded fields:

```text
operation = RENEW
runGroupId = validated route ID
runtimeSessionId = validated body ID
leaseDigest = SHA256(exact compact lease ASCII bytes)
requestFingerprint = SHA256(deterministic encoding of the four fields above)
```

Do not hash raw JSON spacing/order or serverTime. Do not save the compact lease,
raw request or response to reproduce retries. Backend's canonical signer returns
an identical compact lease for an unchanged current grant; its changing diagnostic
serverTime therefore does not break the local retry.

A request ID is unique across the local authorization-mutation receipt table,
including future REAUTHORIZE. It is not a new global request registry shared with
all other Runtime APIs. Launcher should use fresh IDs across operations; this
phase must not add a cross-service identity framework.

### 3.2 Classification order

After strict transport validation and local auth:

1. Read the target run kind and any mutation receipt by request ID. Missing or
   Development target is 404 through existing Product disclosure policy.
2. If a receipt exists, require operation/run/session/fingerprint to match.
   Changed route/body under that ID is 409 IDEMPOTENCY_CONFLICT.
3. If its sequence/family/session no longer match current provenance, it is a
   superseded request: 409 IDEMPOTENCY_CONFLICT, with no reinstallation.
4. For a matching current receipt, return the **current** safe view without
   crypto, package access, timer reset, SQL update or repeated hold release.
   If installation is still settling in the live owner, wait within its existing
   operation bound or return 503; never acknowledge from the row alone while the
   old live deadline is still active.
5. Without a receipt, require the same eligible live Product owner and current
   session, then verify/commit through sections 5–6.

A matching committed receipt is a saved decision, not a new grant acceptance.
It may return current EXPIRED or ENDED state after expiry/termination/restart;
no authority is restored. This narrowly follows J1's mutation-replay rule.
A **new** local intent cannot renew an expired or ended owner. A superseded old
receipt still conflicts, even when its old signed deadline has not passed.

If a fresh request ID supplies the exact currently accepted grant, J6 reports
Replayed. Return 200 after recording that new request binding once; do not advance
provenance, reset a timer or release holds. A later changed use of that request ID
must conflict. This also makes submitting the unchanged initial grant a harmless
no-op, not an extension of the initial lifetime.

No-op request receipts are small durable metadata. Existing receipt replay is
read-only. Do not turn repeated Send of one saved request into repeated disk writes.

## 4. Minimal persistence change

### 4.1 Existing provenance is the saved current authorization projection

Keep product_run_provenance's identity/IR/root fields unchanged. For a later
verified grant update only lease_sequence, refresh_after and expires_at. Dates
use existing UTC Unix milliseconds; the signed claims remain integer seconds.
No user/profile, token/key or execution-variable column is introduced.

### 4.2 Safe mutation receipts

Add one embedded Goose migration, with a newly generated timestamp later than
20261127163214. Do not edit an applied migration. Its minimal new table is:

```sql
CREATE TABLE product_authorization_mutations (
 request_id TEXT PRIMARY KEY NOT NULL,
 operation TEXT NOT NULL CHECK (operation IN ('RENEW','REAUTHORIZE')),
 run_group_id TEXT NOT NULL REFERENCES run_groups(id) ON DELETE RESTRICT,
 runtime_session_id TEXT NOT NULL,
 lease_family_id TEXT NOT NULL,
 lease_id TEXT NOT NULL,
 lease_sequence INTEGER NOT NULL CHECK (lease_sequence > 0),
 request_fingerprint TEXT NOT NULL,
 created_at INTEGER NOT NULL
) STRICT;
```

REAUTHORIZE is a schema seam for J14, not a supported J12 operation or route.
Identity/hash/claim validation belongs to services; keep SQL constraints to basic
shape/ownership, matching D/J11 patterns. The request PK serves all J12 lookups;
no scan index, retention job, mutable receipt status or database reservation is
needed. In-process Product ownership serializes contenders before the write.

Retain these small receipts with existing run history. There is at most one row
per explicit local mutation ID; another renewal of the same execution keeps the
same provenance row. Do not introduce history cleanup or another SQLite file.
Down migration must reject when receipts exist rather than silently losing retry
identity. Existing Goose embedding/startup and migrate-up output apply unchanged.
The migration runs on Linux and Windows through the same portable SQLite SQL.

### 4.3 One transaction, typed acknowledgement

Add a narrow repository operation that, in the existing WithWriteTx:

1. Classifies the group as Product, checks the expected current provenance and
   permits only a live RUNNING/PAUSED group for a fresh decision.
2. Resolves a matching stored receipt or rejects a changed one.
3. Conditionally updates provenance from expected family/session/sequence to the
   candidate's sequence/deadlines, checking exactly one affected row.
4. Inserts the receipt in the same transaction. Any insert/CAS failure rolls back
   both. A no-op current-grant receipt inserts only its binding.
5. Returns an acknowledgement containing exact request/group/session/family/grant/
   sequence/fingerprint and committed/replayed disposition. No raw token in SQL
   arguments, result, logs or serialization.

Service validation also compares immutable package/IR/root identity. Do not copy
that validation into a large set of SQL checks. Per-device/attempt rows and run
summary are unchanged merely because authorization renewed.

**J13 boundary:** do not rebuild execution_events in J12 to add event types. Its
current SQLite CHECK permits only existing G/H event types. J13 owns the complete
authorization event schema, atomic event append and Product SSE. This phase commits
provenance and receipts, updates direct views and wakes the internal controller.
Snapshot cursor remains an execution-event watermark, not a version of every
clock/authorization field; clients must inspect returned authorization values
rather than discard a fresh view solely because its cursor is unchanged. J13 will
extend this same transaction with authorization events before exposing its stream.
Do not synthesize RUN_GROUP_STATE_CHANGED or an execution Pause solely to move a
cursor. Existing Development event contracts and filtering remain unchanged.

### 4.4 Unknown commit and restart

On an unknown commit outcome perform one bounded read reconciliation using the
expected receipt plus complete current provenance. Exact matching committed
metadata is evidence of a committed mutation; a group row alone is not. Do not
retry the write with a fresh ID, roll back a confirmed grant or delete a receipt.
Unresolved storage/owner outcome follows the existing fatal lifecycle fence.

After restart D6 still marks unfinished work INTERRUPTED before readiness.
Saved current deadlines/receipts are history, not a restored lease or decrypted
workflow. Exact current receipt replay can return ENDED history; fresh renewal
is rejected without a live owner. New runs use fresh preparation/authorization.

## 5. Verification and controller state

Retain the current opaque *executionlease.Verified in the J9 Controller from
initial admission, and replace it only after a committed update. It contains
verified public claims/trust association and anchored times, not the compact token,
RSA private key or content key. Do not recreate a Verifier on each request:
J6 requires Current to belong to the same configured Verifier instance.

For a fresh intent call the existing verifier with Mode RENEW, Current equal to
that opaque grant, and Expected derived from its trusted execution/Product/Release/
package/session/thumbprint. The body session must match the live owner. Do not
substitute decoded unsigned candidate fields for Expected.

| Condition | Required behavior |
| --- | --- |
| Signature/header/kid or closed claims invalid | Reject 422 AUTHORIZATION_INVALID; no write or current-state change. |
| User/Entitlement/execution/family/Product/Release/hash/session/thumbprint differs | Reject through existing J6 binding/sequence policy; no local rebinding. |
| New sequence strictly higher | Allowed if other J6 predicates hold; missed intermediate Backend renewals are allowed. Runtime must not require exactly +1. |
| Same claims and signing kid as Current | J6 Replayed; retain the exact Current object and its original anchored deadlines. |
| Same sequence with changed claims, lower sequence, same grant ID on an advance | Reject; no partial installation. |
| IssuedAt/notBefore decrease or refreshAfter/expiresAt fail to advance | Reject; keep old grant. |
| Current old grant expired or controller entered EXPIRING/EXPIRED | Fresh renewal rejected, regardless of candidate's later expiry. |
| serverTime changes or wall clock jumps | Diagnostic value does not extend permission; existing anchored-clock/failure policy remains authoritative. |

J6 already verifies signature, time/clock bounds and final freshness. Do not write
another parser or a parallel renewal validator. Recheck current controller token,
owner liveness and old hard deadline immediately before storage and installation.
A candidate must not become usable merely because it was valid at HTTP arrival.

### Generation and stale-callback fences

Keep these meanings distinct:

- Snapshot.Generation / Decision.Generation identifies the definition/dispatch
  epoch. It starts at ProductInitialGeneration and **does not change on ordinary
  renewal**, which does not replace the definition. Existing in-flight Begin/Invoke
  permits therefore remain structurally valid and still recheck current budget.
- The accepted lease sequence is the authorization generation. Capture
  `(executionId, definitionGeneration, leaseSequence)` in every authorization
  timer, budget drain, Quiesce/Pause/ReleaseDefinition acknowledgement.
- Snapshot.Revision stays the monotonic in-memory transition counter and advances
  on installation/phase changes. It is not a database cursor or a substitute for
  the stable lease-sequence fence.

Use one Product-only GrantFence value with ExecutionID, Generation and Sequence.
Pass it to authorization-induced Owner.Quiesce, Owner.ReleaseDefinition and the
Product pause-writer operation; echo its Sequence in Quiescence evidence. Keep
ordinary user-control checkpoint requests on their existing authority path.
The current J9 callback checks compare only Generation. Extend those Product-only
ports/report checks with the captured lease sequence; reject
or benignly retire obsolete sequence work. Validate the fence again under the
owner's checkpoint serialization before any authorization-induced durable Pause,
cancellation or definition release. User Pause/Resume uses its existing authority
and must not be mistaken for a stale automatic authorization callback.

A stale callback is not an integrity failure when an acknowledged ordinary renewal
superseded its grant. It must not unload the current graph, cancel a renewed epoch,
write a late pause or report fatal just because its old timer fired. Wrong owner,
malformed evidence or an unexplained definition-generation mismatch still fails
closed as today. J14 must separately fence a replaced definition/session; this
phase does not make old permits valid across reauthorization.

## 6. Concrete commit and installation protocol

Implement renewal as owned work on the existing ProductGroup. The facade keeps
Product-kind/receipt classification and safe projection; the owner coordinates
live state. Suggested concrete private entry points are RenewProduct, renew,
PrepareRenewal and InstallRenewal, in the files mapped in section 10. Use typed
request/acknowledgement structs and narrow repository ports, not a generic callback
or idempotency framework.

### 6.1 Register and validate

1. Under the existing lifecycle/owner locks locate the exact live ProductGroup,
   reject new work when stopping/cancelled/ended, and register it in the existing
   joined controls/owned-work accounting before cleanup can start waiting.
2. Permit one new authorization mutation in flight for that group. Another new
   caller can receive 409 RUNTIME_BUSY and retry the same ID; this is metadata
   serialization, not a device/concurrency license limit. Exact saved replay is
   classified first. Do not build an unbounded queue of renewal work.
3. Check caller cancellation and capture current Verified/fence using the short
   controller mutex. Release state locks before J6 verification. No package read,
   ADB refresh, device scan, session consumption, key opening or decryption.

### 6.2 Serialize the durable decision

Use the existing ProductGroup checkpoint serialization for renewal and automatic
pause/resume writes. Registering one renewal and the existing single pending user
control keeps the wait bounded by the already accepted checkpoint operation.
Check cancellation after acquiring it. Never hold ProductGroup.mu, lifecycle.mu or
Controller.mu while waiting, verifying a signature, doing SQLite I/O or joining a
worker. Do not abandon a goroutine blocked on a mutex to simulate cancellation.

Before SQL, resample the existing controller clock and require the same current
Verified/fence, no expiry/end/stop and the same live session. Bound storage work
by the earlier of the current grant hard deadline and existing CheckpointTimeout,
also honoring the HTTP context until a commit becomes confirmed. Fast attempt
gates and the expiry fence remain active while SQL is in flight and continue to
enforce the **old** grant. Never temporarily publish candidate expiry to permit
more work before durable acknowledgement.

Write only service-validated safe metadata through the repository port. The
complete expected old provenance and typed candidate/receipt identify this
operation; do not pass a Controller or raw request into repositories.

### 6.3 Install after confirmed commit

While retaining checkpoint serialization, validate the acknowledgement and current
owner/fence again. Under the short controller mutex atomically replace Current,
sequence and anchored deadlines; clear the previous grant's scheduled/budget
renewal reason, reset its budget-settlement marker and advance Revision. Keep
execution/session/family and definition Generation unchanged. Immediately advance
phase against the new anchored times; ACTIVE must not be forced if refresh is
already due. Wake the existing monitor and schedule safe hold release, then
release locks. No second monitor or per-request background renewal task is needed.

Before installation, exact old hard expiry still wins, including when only the
fast attempt gate observed it and its timer has not fired. If the old fence became
EXPIRING/EXPIRED after SQL committed, do not revive it: take the existing bounded
fatal/uncertain-authority path and retain the committed safe history. A 500 is
not evidence the metadata did not commit; the saved request identity is the retry
key. Do not compensate by restoring old database deadlines.

Normal run completion or intentional owner stop that wins after confirmed commit
is different from unexplained authority uncertainty. Let that existing terminal/
stop authority finish; never change ENDED back to ACTIVE. The final safe view can
be ENDED. Cleanup joins the registered renewal before closing SQLite or freeing
owned data. Cancellation of the HTTP request after confirmed commit cannot skip
required installation/settlement; finish through the bounded process-owned
cleanup context even if no response can be delivered.

### 6.4 Snapshot consistency and acknowledged replay

Read/projection must not combine new SQLite dates/sequence with the old live
controller phase or vice versa. Compare current live sequence and signed UTC
refresh/expiry with saved provenance, in addition to the existing stable IDs.
During an installation window, wait for the registered operation within its bound
or perform one fresh read then return 503 if still inconsistent. Never loop until
success or return a view suggesting extended permission before installation.

After confirmed installation and after terminal cleanup, direct Product snapshots
and this endpoint use the same AuthorizationView mapper. Identical accepted replay
must not reset a monotonic deadline from a new wall-time sample or re-run automatic
Resume. Snapshot/response failure after commit is resolved with the same local
request ID; it does not justify another installation or a new Product start.

## 7. Execution continuity and independent hold reasons

| Owner condition when renewal arrives | Result |
| --- | --- |
| Normal running work | Update authorization in place; do not park/cancel the epoch or change node timeout/retry counters. Already accepted work keeps its original handler timeout. |
| Scheduled refresh only | Replace that grant's scheduled reason; execution continues under fresh per-attempt checks. |
| Budget fence with workers still draining | Install the grant without cancelling accepted Android actions. Keep the existing park fence until that epoch joins, then reconsider pending work. |
| Budget pause already committed | Preserve exact continuations and use existing ResumeGroup checkpoint transition before making them runnable again, if no user Pause/stop and fresh budgets fit. |
| User Pause, including user Pause plus budget hold | Accept authorization but retain userPause and PAUSED execution. Never clear it through renewal or receipt replay. |
| New grant still cannot cover a next attempt | Keep authorization hold and RENEWAL_REQUIRED; no attempt is consumed and no infinite resume/park loop is created. |
| EXPIRED/unloaded definition | Reject fresh renewal. J14 owns same-live-run reauthorization/reload. |
| Cancelled/terminal/recovered run | No new installation or dispatch. Matching current receipt can return retained ENDED metadata only. |

### 7.1 Resume through the existing owner loop

A closed old park channel cannot be reopened. Do not simply set p.hold = false
while its workers can still return Parked: the current run loop treats that as
an invariant failure, and starting another epoch early would race continuations.

Use a small per-owner authorization-resume-pending marker and its existing wake
channel. Only the owner loop, after the old epoch has joined (or when already
idle/paused), may inspect next-node continuations and clear the authorization hold.
Do not read/mutate runner continuation maps while their original workers run.
Check the marker after an epoch joins and on a wake while held; do not consume a
wake and then sleep forever with an unprocessed resume marker.

For every unfinished member, resolve the actual next node timeout from the same
retained runner and check timeout + 2-second margin through the current controller.
A group-wide insufficient budget holds the group as in J9. Keep terminal members
terminal and do not add/drop/reorder devices. If already durably paused, use
ResumeGroup with the exact existing boundaries and acknowledge it before changing
Continuation.Expected or calling its Resume helper. If no pause was persisted,
retain the actual existing checkpoint status rather than inventing a Resume write.

Recheck userPause/pending control/cancel/expiry/end before making work runnable.
Serialize automatic Resume with user controls through the same checkpoint gate;
after a control completes, signal the owner so a pending marker is not lost.
Repeated renewal/replay must not dispatch another epoch or call Resume twice.
Flow/RunGroup variables, inputs, confirmed outputs, retry due time/link/count and
node visits remain the same objects/values. No J8 Load/TakeInputs or new variable
store is permitted on ordinary renewal.

### 7.2 Join old authorization coordination safely

The old budget drain's waiter currently watches its captured expiresAt. On a
grant change it must wake, check the lease-sequence fence, stop its old timer and
retire/join its coordination callback. Cancelling that coordination context must
not cancel original accepted node work merely because authorization improved.

Do not join Controller.Run or p.controls from inside a renewal registered in
that same controls WaitGroup: old Quiesce may already be waiting for this request,
which would deadlock. Let the bounded request finish its commit/install and
release registration; the existing monitor then joins its own stale coordination.
All stale pause/release callbacks recheck their typed grant fence under checkpoint
serialization before side effects. There is no fire-and-forget cleanup, detached
borrower or second monitor. End/owner loss always cancels and joins normally.

## 8. Required race outcomes

| Race / boundary | Outcome |
| --- | --- |
| Identical new ID concurrently before first commit | One owned operation; competitor gets busy or later saved replay. One receipt/update and one hold-release decision. |
| Two valid advancing candidates | Serialize/revalidate against Current. Increasing submissions can both succeed in order; a late lower sequence cannot replace a higher installed one. |
| Candidate skips a Backend sequence | Accept if J6 verifies a strict advance from current accepted grant; no fabricated intermediate mutation. |
| Old refresh/expiry timer fires after installation | Lease fence is stale; it cannot expire/unload/cancel the newer grant. |
| Old budget Pause waits behind renewal SQL | Check its captured fence after acquiring checkpoint serialization; retire stale work without a late PAUSED write. |
| Existing Pause SQL commits first | Record that actual pause; renewal may later schedule safe authorization Resume if userPause is false and budget fits. |
| Pause/Resume accepted around renewal | User intent survives; exact checkpoint acknowledgements govern continuation state. No self-join of controls. |
| Old hard deadline reached during storage | Fast gates fence old grant. No late revival; confirmed/unknown commit follows section 6.3 fatal-safe settlement. |
| Node Begin acknowledged just before renewal | Its definition epoch/permit remains valid; BeforeInvoke checks current grant/budget. No extra Begin or redispatch. |
| Cancel/owner exit during verification or before write | Existing stop wins; no candidate permission published. |
| Stop/terminal completion after commit | Cleanup owns the result, joins renewal, retains latest saved metadata and returns/retains ENDED; no resurrection. |
| HTTP disconnect before / after commit | Before: cancel safely. After confirmed commit: finish bounded owned settlement; identical ID resolves outcome. |
| SQLite commit unknown / ack wrong | One bounded reconciliation; exact match or fail closed through existing fatal path. No optimistic success from partial rows. |
| Snapshot read straddles install | Coherent fresh view or 503; never mixed sequence/deadline/phase. |
| Same receipt with only diagnostic serverTime changed | Current replay; no timer reset or additional SQL write. |
| Restart or history replay | Retained ENDED view only; no restored key/grant/IR/execution. |

## 9. Error, privacy and efficiency contract

Use existing local A6 fixed errors, never Backend data/statusCode or detailed
claim failures. Renewal errors are error-only; only existing action endpoints
attach a Product snapshot for lifecycle conflicts.

| Condition | HTTP / public code |
| --- | --- |
| Invalid route/body/header/query/duplicates/types | 400 INVALID_REQUEST |
| Actual request cap exceeded | 413 PAYLOAD_TOO_LARGE |
| Invalid local Bearer | 401 UNAUTHORIZED |
| Missing/Development run | 404 RESOURCE_NOT_FOUND |
| Changed or superseded local request ID | 409 IDEMPOTENCY_CONFLICT |
| New authorization mutation already in progress | 409 RUNTIME_BUSY |
| Fresh mutation for ended/missing-live/recovered owner | 409 INVALID_EXECUTION_STATE for a known Product |
| Current live authorization EXPIRING/EXPIRED | 409 AUTHORIZATION_EXPIRED |
| Signature, binding, stale candidate sequence or candidate time invalid | 422 AUTHORIZATION_INVALID |
| Production verification disabled or temporary coherent-read unavailable | 503 INTERNAL_ERROR |
| Storage uncertainty, bad acknowledgement or inconsistent owned state | 500 PERSISTENCE_FAILED and existing fatal-stop policy where authority is uncertain |

For a missing live owner, distinguish known retained terminal/interrupted history
from an impossible missing owner for a supposedly active group. The latter is
an integrity/storage failure, not permission to attach to another live group.
Extend the existing Product failure mapping for renewal lifecycle errors; do not
reuse its special action snapshot response or expose raw verifier operations.

Keep safe ERROR logs with request/group/session/family/sequence and fixed operation/
reason/duration. Do not log tokens, compact leases, raw body, private payloads,
claims dumps, paths, inputs or outputs. API auth/decoder failures follow existing
request logging. Temporary lease strings/slices are request-scoped; no long-lived
closure, queue, log attribute or receipt retains them after joined work completes.
Retain only Current Verified, public metadata and needed owned execution state.

The normal operation is one bounded J6 verification, one narrow write transaction
and an in-memory install, independent of graph/device count. Only actual hold
release visits unfinished members, once at an existing safe boundary; reuse the
set-based checkpoint operation. Do not add per-node/device authorization SQL,
package hashing/decryption, repeated signature verification inside gate checks,
periodic receipt cleanup, unbounded retry, another goroutine per renewal or a new
configuration limit/dependency. Gate mutexes protect only fast memory decisions.

## 10. Implementation map

The suggested files are responsibility boundaries, not a requirement to scatter
small adapters across new packages. Keep the existing clean architecture and
regenerate Wire only if its constructor graph actually changes.

| Location in Runtime | Required work |
| --- | --- |
| internal/api/productruns/decode.go and handler.go | Renewal transport DTO/strict decoder, body cap, pure error mapping and 200 AuthorizationView handler. Extend the existing service interface. |
| internal/api/router.go | Nested authorization/renew suffix in existing Product route group; local auth remains shared. |
| internal/services/productrun/renewal.go (new in existing service folder) | Domain request validation, safe fingerprint, kind/receipt classification, exact saved replay and common AuthorizationView projection. |
| internal/services/productrun/snapshot.go | Share view mapping; compare live/saved sequence and times across install. Current terminal projection remains ENDED. |
| internal/services/executionlifecycle/product_renewal.go (new in existing folder) | Typed RenewProduct path, one mutation registration, checkpoint serialization, repository acknowledgement/reconciliation, bounded post-commit settlement and safe hold-release scheduling. |
| product.go, product_owner.go, product_control.go in that folder | Keep Current ownership/cleanup, process resume marker only after epoch join, carry lease fences through automatic callbacks, preserve user intent and joined controls. |
| internal/services/productauthorization/renewal.go (new in existing folder), gate.go, expiry.go, owner.go | Retain opaque Current; snapshot/prepare/install memory operations; extend typed Product fence/report; stale drain/timer retirement and one existing monitor. |
| internal/execution/product.go | Plain safe mutation request/receipt/change/ack types and narrow consumer repository contracts. No crypto or HTTP dependency in persistence DTOs. |
| internal/repositories/product_runs.go | Owned safe receipt reads and atomic provenance CAS + receipt insertion using existing transaction helpers. No signature or state-machine policy in SQL. |
| internal/platform/sqlitestore/migrations/<generated timestamp>_product_authorization_mutations.sql | New embedded portable receipt table and safe Down guard. Do not alter execution_events or an applied migration. |
| pkg/constants/product_run.go / product_authorization.go; pkg/x-error/product_run.go | Shared cap/operation/fence error constants in their existing responsibility folders; no magic numbers or inline sentinel errors in handlers. |
| Existing API/owner/controller/repository tests and cmd/agent acceptance fixtures | Add focused J12 cases; adapt Product-only callback doubles, preserving J9/J11/H behavior. Keep real owner/SQLite tests alongside unit checks. |

Owner-private methods may take the trusted configured verifier and a narrow
Product authorization-store port supplied by the existing facade/DI graph.
Do not import productrun/API into executionlifecycle and create a cycle, or pass
arbitrary callbacks capturing a raw workflow. Use a private productauthorization renewal intent carrying only request/session
identity, the transient compact lease and safe fingerprint. The configured
verifier and store port are trusted dependencies, never selected by HTTP input.
Define the mutation store port with receipt lookup and CommitProductRenewal;
its plain execution-layer change contains expected/current provenance, candidate
provenance and the safe receipt. The acknowledgement has the identities/disposition
listed in section 4.3. Existing receipt lookup also serves bounded reconciliation;
no independent reconciliation writer or database proposal stage is needed.
The verified candidate stays in RAM; repositories receive only safe typed metadata. No new module/provider is needed
solely to expose one endpoint.

## 11. Verification and acceptance criteria

Discuss new test scope before implementation as required by Runtime AGENTS.md.
Use existing fixtures, fake clocks/owners and SQLite helpers before adding a
harness. Tests must cover actual ProductGroup ownership, not only a fake controller.
Do not mark this phase complete from signature tests alone.

| ID | Acceptance and required observation |
| --- | --- |
| J12-01 | Authenticated strict API returns exactly AuthorizationView and no-store; nested malformed/duplicate/query/header/body-cap cases reject before live mutation. No envelope/Backend wrapper is accepted. |
| J12-02 | Consume all six new public Backend renewal fixtures without editing frozen v2/v3 data. Verify digest/signatures; map successful advances/replay to J6, distinguish Backend-only denial fixtures from signed candidates. |
| J12-03 | Current Verified comes from the same verifier instance. Invalid trust/signature/claims/user/family/package/session/thumbprint/sequence/time cannot change RAM, provenance or receipts. |
| J12-04 | Actual valid renewal of a running two-device group advances sequence/deadlines once; same loaded graph/store/continuations survive. Accepted commands keep their original timeout and are not cancelled or dispatched twice. |
| J12-05 | Exact saved request replay, including changed diagnostic serverTime, makes no writes/timer changes/hold release. Changed body/path/session and superseded receipt conflict. |
| J12-06 | Fresh-ID exact-current grant is a no-op with one durable request binding; another changed use of that ID conflicts. Higher skipped sequence is accepted; late lower or changed same sequence rejects. |
| J12-07 | At nanosecond-before and exact old hard-expiry boundaries, no late renewal revives EXPIRING/EXPIRED. Old timers/drain waiters cannot expire a successfully installed later grant. |
| J12-08 | Renewal during budget drain does not cancel accepted work, read running continuation maps or clear hold before epoch join. Old park returns cannot trigger lifecycle failure or concurrent duplicate epochs. |
| J12-09 | Committed budget pause resumes only after exact ResumeGroup acknowledgement and fresh next-timeout checks. Insufficient new budget stays held without consuming an attempt or looping. |
| J12-10 | User Pause alone and user Pause plus budget hold remain PAUSED after renewal and exact replay. Concurrent explicit Resume/Cancel follows existing control semantics and preserves confirmed progress. |
| J12-11 | Pause queued behind renewal rechecks grant fence before SQL; a stale automatic callback causes no late pause/release/fatal. Old definition generation/report corruption still fails closed. |
| J12-12 | Actual SQLite CAS/receipt insertion are atomic; duplicate/conflicting IDs, wrong expected sequence and forced rollback leave both metadata/receipt consistent. Down migration refuses loss of retained receipts. |
| J12-13 | Delayed write across old expiry, missing/wrong acknowledgement and commit-unknown cases produce confirmed coherent install or bounded fatal fencing, never optimistic extended permission. |
| J12-14 | HTTP cancellation before write, after confirmed commit and during response mapping preserves correct ownership/idempotency. Lost response is recovered with the same saved local ID. |
| J12-15 | End/owner EOF/Cancel/cleanup join the registered mutation and stale callbacks; no WaitGroup self-join, timer/goroutine leak, post-close SQL or data race. |
| J12-16 | Snapshot spanning SQL commit/RAM install is coherent or 503. Later snapshots/terminal history show new signed dates/sequence; event cursor is not treated as an authorization row version. |
| J12-17 | Forced Runtime restart keeps safe renewed metadata/receipts, marks unfinished work INTERRUPTED/ENDED and never resumes. Exact current receipt can return ENDED; a fresh renewal cannot hydrate a lease. |
| J12-18 | Development APIs/SSE/attempt/artifact disclosure fences still hide Product work. Receipt metadata is never a public inspection API. No compact token/key/input/variable/IR reaches SQLite or logs. |
| J12-19 | Actual built-agent test prepares/authorizes/starts with controlled two-device ADB, renews through HTTP, demonstrates continued once-only dispatch, replay and user-pause preservation. No new Backend client in Runtime. |
| J12-20 | Linux focused/race/API/SQLite/process regressions, build/vet/fmt/diff and Windows build/test cross-compilation pass. Native Windows and real Backend/customer/Android manual acceptance are reported separately. |

### Focused integration scenarios

Use a fresh synthetic signed grant with short controlled deadlines and a visible
Delay/tap/Delay workflow. Run under the real owner/checkpoint/runner chain with a
persistent dispatch journal, as in J11. Renew before old expiry, advance past the
old deadline and prove the remaining action occurs once before the new deadline.
Then repeat with user Pause: old expiry may pass, but no action occurs until an
explicit valid Resume. Add a budget-held member alongside a draining member to
force the stale-drain/epoch-join case; a one-device happy path is insufficient.

Use deterministic blocked writer/control hooks for commit/expiry/stop ordering;
do not rely on sleeps to hit races. Check SQLite and dispatch journal, not only
HTTP status. Use a disposable store and process; never mutate a user's history.

Existing public fixture dates are fixed. Consume them with the verifier's existing
test clock helpers. Do not add a production clock override or change serverTime
to force acceptance. Actual agent tests generate fresh synthetic signed grants;
real Backend package/grant acceptance is the later J15/manual proof.

## 12. Integration documentation and manual handoff

After code/endpoint verification, update the existing
[Launcher guide](../integration/launcher.md) inventory and renewal chapter and
[unified manual guide](../integration/protected_execution_manual_test.md#appendix-f-renew-authorization-and-apply-it-to-runtime).
Do not create another guide or label planned endpoints available in advance.
Keep its setup/download/inspect/start flow and Backend-only renewal checks.

Extend that renewal appendix with one ordered continuation:

1. Start a sufficiently long real Product and record its old Runtime sequence,
   refresh/expiry and expected Android actions. Keep the original prepared session.
2. Obtain Backend renewal using its latest currentLeaseId/sequence. Save the whole
   Backend response separately for evidence; preserve the existing Customer token.
3. Set a fixed local RENEW_SUBMISSION_REQUEST_ID and submit **only** Backend
   data.authorization plus the same runtimeSessionId to the new Runtime endpoint,
   using local Bearer. Do not forward Backend data/statusCode or keyEnvelope.
4. Expect 200 with the same execution/session/family and later signed dates.
   Poll Product snapshots and observe execution beyond the old expiry without
   a package reopen, graph reload or repeated completed Android action.
5. Replay the exact local request, then test a changed body, stale grant and
   expired owner. Inspect one new receipt and updated provenance with scoped
   read-only SQL; no variable/input/key/token columns appear.
6. Repeat while user-paused and authorization-held, then verify Cancel/owner exit.
   Record actual Android/device behavior and retained SQLite state separately
   from the Backend grant's successful issuance.

Launcher retains Backend and local mutation IDs independently and retries the
same intent after lost responses. It must not generate a new start ID to renew.
Automatic scheduling/state signals still require J13 and the later Launcher task.
For an expired live owner use future J14, not a new renewal or ordinary Resume.
No restart-and-resume is supported. Real/native acceptance remains pending until
someone executes and records it.

## 13. Readiness review and MVP reductions

| Question | Decision |
| --- | --- |
| New Backend work needed? | No. Existing renewal API/signing and the actual-service public fixtures are available. Live permission/deployment checks remain their own acceptance. |
| Another decryption/session flow? | No. Retain Current Verified and the same definition/continuations; consumed J5 material is not reopened. |
| Storage sufficient? | Current provenance already has sequence/dates. One minimal safe receipt table is required for durable request identity; no authorization history, secrets or execution-state snapshot table. |
| Why not keep retry identity only in RAM? | Durable metadata can commit before a lost response/crash. The safe receipt records that decision without restoring authority; RAM-only identity would lose conflict/replay evidence. |
| Why not add public events now? | J13 owns event CHECK/schema/publication/SSE changes. J12 updates direct views and metadata; it does not rebuild the whole event table or fabricate status changes. |
| Generation ambiguity resolved? | Definition/dispatch Generation is stable on ordinary renewal; lease sequence fences stale authorization callbacks; Revision signals in-memory transitions. No invalidation of legitimate in-flight permits. |
| Can renewal race a budget drain? | Yes; sequence-fenced callbacks, joined old coordination and an owner-loop resume marker are explicit. No self-join or early reopening of a closed park channel. |
| User Pause preserved? | Yes. Only authorization hold is cleared, after boundaries and fresh budgets; user intent/stop always remains authoritative. |
| Commit versus old expiry decided? | No precommit extension, exact old fence wins, post-commit uncertainty takes existing fatal path. Receipt replay never regrants permission. |
| New dependency/config/device ceiling? | None. Reuse existing limits, lifecycle, clock, SQLite, verifier, runner and checkpoint services. |
| What remains out of J12? | J13 authorization GET/events/SSE, Launcher scheduling/UI source, J14 reauthorization, live Backend/native acceptance and deferred Wait Variable behavior. |
| Current completion claim? | Runtime implementation and automated local verification complete; native Windows, actual Backend/customer/Android and Launcher UI acceptance remain pending. |


## Implementation evidence — 2026-11-28

The authenticated local renewal endpoint is available. The existing Product facade,
owner, controller and single SQLite store are reused. No Backend/Launcher source,
new dependency, configuration knob, authorization event type or decryption flow
was added. Definition Generation stays stable; lease sequence fences automatic
callbacks and Revision remains monotonic. An ended owner can return the latest
safe committed metadata as ENDED without installing or granting that authorization.
A still-live projection with mismatched persisted/live sequence or dates returns
503 instead of mixing two grants.

The embedded migration is
`20261128133558_product_authorization_mutations.sql`. It is tested on disposable
stores, including rollback and downgrade refusal with receipts. No migration was
run against an existing user store. Normal startup or migrate-up applies it later.

| Evidence | Result |
| --- | --- |
| Full `go test ./...` | Pass, including existing API, repository, lifecycle, validation, supervisor and demo-package compilation checks. |
| Focused `go test -race` for Product API/facade, authorization controller, lifecycle, repositories, SQLite and J6 verifier | Pass. The final Product/API race run also covers late acknowledgement and pending shutdown. |
| Backend renewal fixture copy | Pinned SHA-256 `83b5ea096e243f4eb1f63fd86ba0805977503762747bbc6b144967e434b65997`; all six cases retained. Three signed advancing/replay cases run through the actual verifier; three Backend-only 409 cases carry no grant to submit. |
| Built Linux managed agent | Real pipes/readiness/local auth, real HTTP/J5–J8 composition/SQLite, controlled two-device ADB, renewal, user Pause beyond old expiry, explicit Resume and one Tap per serial. Forced exit of another renewed paused run, reopen, INTERRUPTED/ENDED history/replay and unchanged dispatch journal. |
| Atomicity and commit acknowledgement | Trigger-forced receipt rollback, provenance CAS, no-op, replay/conflict, wrong/unknown acknowledgement reconciliation, unknown rollback fatal fence and real commit with acknowledgement withheld until old expiry. |
| Live lifecycle races | In-flight permit survives renewal; stale callback/timer/drain rejected; budget release waits original epoch; short extension remains held; user Pause/Cancel during installation and registered mutation shutdown join. |
| Tooling | make fmt, make build, go vet ./..., git diff --check pass. Windows amd64 build and test cross-compilation pass; no Windows executable was run. |
| Manual/native acceptance | Not run: actual deployed Backend/customer/Release, real Android/Launcher UI, native Windows. Use the existing Launcher guide and manual Appendix F; these are not blockers to the verified Runtime implementation claim. |

Repeat the automated checks from the Runtime repository using the installed Go
binary (the local host's direct binary is `/snap/go/current/bin/go`):

```sh
go test ./...
go test -race ./internal/api/productruns ./internal/services/productrun ./internal/services/productauthorization ./internal/services/executionlifecycle ./internal/repositories ./internal/platform/sqlitestore ./internal/validation/executionlease
make fmt
make build
go vet ./...
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build ./...
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go test -exec /bin/true ./internal/... ./cmd/...
git diff --check
```

The last test command compiles Windows tests and uses a no-op host executor;
it proves cross-compilation only. The managed-agent test is Linux-specific and
needs loopback sockets and normal child-process execution. It generates private
test trust in a temporary directory and never calls the real Backend or ADB.

### Edited Runtime files

This inventory lists files touched for J12. Pre-existing untracked AGENTS.md and
package-reader fixtures are excluded; unrelated dirty Plan/Backend work is not
part of this implementation. Existing-file diffs should still be reviewed before
staging because the Plan repository already contained earlier phase changes.

- [internal/api/productruns/decode.go](../../../../a2matex-runtime/internal/api/productruns/decode.go)
- [internal/api/productruns/handler.go](../../../../a2matex-runtime/internal/api/productruns/handler.go)
- [internal/api/productruns/handler_test.go](../../../../a2matex-runtime/internal/api/productruns/handler_test.go)
- [internal/api/router.go](../../../../a2matex-runtime/internal/api/router.go)
- [internal/execution/product.go](../../../../a2matex-runtime/internal/execution/product.go)
- [internal/platform/sqlitestore/migrations.go](../../../../a2matex-runtime/internal/platform/sqlitestore/migrations.go)
- [internal/platform/sqlitestore/migrations/20261128133558_product_authorization_mutations.sql](../../../../a2matex-runtime/internal/platform/sqlitestore/migrations/20261128133558_product_authorization_mutations.sql)
- [internal/platform/sqlitestore/store_test.go](../../../../a2matex-runtime/internal/platform/sqlitestore/store_test.go)
- [internal/repositories/product_renewal.go](../../../../a2matex-runtime/internal/repositories/product_renewal.go)
- [internal/repositories/product_renewal_test.go](../../../../a2matex-runtime/internal/repositories/product_renewal_test.go)
- [internal/services/executionlifecycle/product.go](../../../../a2matex-runtime/internal/services/executionlifecycle/product.go)
- [internal/services/executionlifecycle/product_control.go](../../../../a2matex-runtime/internal/services/executionlifecycle/product_control.go)
- [internal/services/executionlifecycle/product_owner.go](../../../../a2matex-runtime/internal/services/executionlifecycle/product_owner.go)
- [internal/services/executionlifecycle/product_renewal.go](../../../../a2matex-runtime/internal/services/executionlifecycle/product_renewal.go)
- [internal/services/productauthorization/expiry.go](../../../../a2matex-runtime/internal/services/productauthorization/expiry.go)
- [internal/services/productauthorization/gate.go](../../../../a2matex-runtime/internal/services/productauthorization/gate.go)
- [internal/services/productauthorization/gate_test.go](../../../../a2matex-runtime/internal/services/productauthorization/gate_test.go)
- [internal/services/productauthorization/owner.go](../../../../a2matex-runtime/internal/services/productauthorization/owner.go)
- [internal/services/productauthorization/renewal.go](../../../../a2matex-runtime/internal/services/productauthorization/renewal.go)
- [internal/services/productauthorization/renewal_test.go](../../../../a2matex-runtime/internal/services/productauthorization/renewal_test.go)
- [internal/services/productrun/renewal.go](../../../../a2matex-runtime/internal/services/productrun/renewal.go)
- [internal/services/productrun/renewal_agent_linux_test.go](../../../../a2matex-runtime/internal/services/productrun/renewal_agent_linux_test.go)
- [internal/services/productrun/renewal_test.go](../../../../a2matex-runtime/internal/services/productrun/renewal_test.go)
- [internal/services/productrun/service.go](../../../../a2matex-runtime/internal/services/productrun/service.go)
- [internal/services/productrun/service_test.go](../../../../a2matex-runtime/internal/services/productrun/service_test.go)
- [internal/services/productrun/snapshot.go](../../../../a2matex-runtime/internal/services/productrun/snapshot.go)
- [internal/validation/executionlease/renewal_fixture_test.go](../../../../a2matex-runtime/internal/validation/executionlease/renewal_fixture_test.go)
- [internal/validation/executionlease/testdata/renewal/README.md](../../../../a2matex-runtime/internal/validation/executionlease/testdata/renewal/README.md)
- [internal/validation/executionlease/testdata/renewal/manifest.json](../../../../a2matex-runtime/internal/validation/executionlease/testdata/renewal/manifest.json)
- [internal/validation/executionlease/testdata/renewal/protocol-vectors.json](../../../../a2matex-runtime/internal/validation/executionlease/testdata/renewal/protocol-vectors.json)
- [pkg/constants/product_run.go](../../../../a2matex-runtime/pkg/constants/product_run.go)
- [pkg/x-error/product_run.go](../../../../a2matex-runtime/pkg/x-error/product_run.go)


### Updated documentation

- [J1 endpoint inventory](j1_production_contracts.md).
- [Phase J index](../phases/phase_j.md), [Runtime roadmap](../phases/plan.md) and [ordered platform plan](../../../phase_j_implementation.md).
- [Launcher API inventory and renewal integration](../integration/launcher.md#apply-a-renewed-grant-to-runtime).
- [Existing manual walkthrough, Appendix F](../integration/protected_execution_manual_test.md#appendix-f-renew-authorization-and-apply-it-to-runtime).

J13 authorization read/events/SSE, Launcher automatic renewal scheduling, J14
fresh-session reauthorization and J15 real Backend acceptance remain separate.
