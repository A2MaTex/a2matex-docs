# J11 — Protected start API

## Overview

J11 makes an installed Product executable through the local Runtime API. Launcher
prepares a session, obtains authorization from Backend, then submits the returned
lease/envelope with selected devices and their inputs. Runtime verifies that the
authorization belongs to its pending session, decrypts the captured workflow in
RAM and admits the entire device selection through the existing execution engine.
The future RunGroup ID allocated during preparation becomes the actual group ID.

The work includes the real authorization checks around node attempts, safe
expiry/unloading, durable Product classification and summary-only Product reads
and controls. An HTTP endpoint without those protections does not complete J11.
Renewal, Product SSE and fresh-session reauthorization remain J12–J14.

```mermaid
sequenceDiagram
    participant L as Launcher native client
    participant A as Product API and start service
    participant V as J5 through J9 services
    participant S as Existing SQLite execution store
    participant E as Existing engine and protected owner
    L->>A: Start with session, authorization, directory, devices and inputs
    A->>S: Resolve saved start request and execution kind
    alt Saved Product admission
        S-->>A: Safe saved Product snapshot
        A-->>L: 200 replay; no decryption or dispatch
    else New start
        A->>V: Match session and root; verify lease; consume; open; load
        V-->>A: Checked RAM definition, inputs and authorization controller
        A->>A: Check all devices and initial attempt budget
        A->>S: Atomically admit group, devices, Product provenance and events
        S-->>A: Confirm commit
        A->>E: Transfer owned work and install authorization hooks
        A-->>L: 201 snapshot; execution continues independently
        E->>V: Recheck before each begin and invocation
        V-->>E: Allow, hold or hard-expiry fence
        E->>S: Confirm outcomes or exact safe pause
        Note over V,E: On settled expiry join borrowers, unload graph, retain live continuation
    end
    Note over A,E: Invalid admission never dispatches; uncertainty uses existing fatal-stop rules
    Note over L,E: Renewal, Product SSE and reauthorization APIs are later deliveries
```

**Status: implemented and verified on Linux — 2026-11-27.** This is ordered implementation-plan
step 21. J5–J10 primitives exist in the current checkout; their composition with
the actual G/H execution owner and Product disclosure policy is delivered here.
The preceding real preparation/Backend manual acceptance remains separately
recorded; writing this specification does not mark that check passed.

Read with [J1 contracts](j1_production_contracts.md),
[J9 mandatory engine handoff](j9_authorization_gate_hard_expiry.md#13-concrete-j11-handoff-and-later-extensions),
[J10 preparation](j10_session_preparation_api.md),
[execution state](../contracts/execution_state_v1.md), and the
[ordered plan](../../../phase_j_implementation.md).

## 1. Scope, dependencies and implementation checkpoints

| In J11 | Reuse | Deferred |
| --- | --- | --- |
| Product start/read/active/action endpoints and strict DTOs. | Local auth, router, request logging, response helpers and H13 action semantics. | Product authorization read endpoint and SSE in J13. |
| Session-bound initial authorization and RAM loading. | J5 Lookup/Consume/Material, J6 INITIAL verifier, J7 key callback, J8 Loader. | Backend renewal/reauthorization work; no Backend HTTP client in Runtime. |
| Actual node begin/dispatch checks and safe park/unload. | J9 controller, G runner/coordinator and H group ownership/checkpoints. | Installing a renewed grant in J12; reattaching a new definition in J14. |
| Minimal SQLite provenance and kind-aware projections. | Existing execution tables, transactions, event cursor and embedded Goose migrations. | New artifact/export/node-inspector products or another execution database. |
| Owner stop, cancellation, crash recovery and isolation tests. | Existing B/H supervisor, owner channel, bounded shutdown and D6 interruption. | Restart-and-resume, device ceilings, scheduler redesign, Launcher source changes. |

Implement and review in these checkpoints **within J11**, without renumbering the
roadmap or enabling partially protected public starts:

1. Provenance migration, kind-aware reads and Development disclosure fences.
2. Runner continuation/attempt hooks and protected owner, verified with actual
   checkpoint/runner integration before exposing start.
3. Start orchestration and Product read/control handlers; compose through Wire.
4. Combined HTTP/process acceptance and integration-guide update.

Each checkpoint should be a reviewable change. Reuse existing services rather
than introducing a parallel scheduler, permission system or generic plugin
framework. No new dependency or customer configuration option is required.

## 2. Current code and the gaps to close

Paths here are relative to `a2matex-runtime`.

| Current source | Relevant behavior | Required adaptation |
| --- | --- | --- |
| `internal/services/productsession/session.go` | Lookup returns immutable private Binding; Consume transfers once. | Add a narrow matching-binding invalidation operation for an owned failed start before Consume; retain existing bounded tombstones. |
| `internal/services/productworkflow/loaded.go` | Loaded owns Document; TakeInputs transfers inputs; Close clears the definition. | Transfer to one protected owner; close only after all graph borrowers join. |
| `internal/services/runadmission/service.go` and `preparation.go` | Development validates plaintext IR, preflights devices and allocates a new group ID. | Extract/reuse the checked-admission steps; Product supplies the already checked J8 document and preallocated execution ID. |
| `internal/services/runadmission/start.go` | BeginStart spans admission/handoff; confirmed work survives HTTP cancellation. | Preserve this authority and confirmed/unknown-commit handling for Product. Do not call Development Start with fabricated plaintext requests. |
| `internal/execution/runner/runner.go` and `state.go` | Run owns local inputs, outputs, visited nodes and retry position; BeforeAttempt runs before node lookup. | Introduce a graph-free continuation and explicit nonterminal parked result; authorize using the actual next node timeout. |
| `internal/execution/attempts/coordinator.go` | Resolves inputs, begins, invokes and finishes; no Product authorization input. | Check after preparation/before BeginAttempt and again immediately before invocation. |
| `internal/services/executionlifecycle/group.go` | Group owns runner/devices/store; retirement closes the whole store. | Register protected ownership explicitly and distinguish parked unfinished groups from terminal retirement. |
| `internal/services/executionlifecycle/control.go` | User pause keeps workers parked inside graph-bearing call stacks. | Separate user/budget/expiry holds; expiry must join/detach these borrowers before unload. |
| `internal/repositories/execution*.go` | Snapshot/history/admission currently have no execution-kind boundary. | Add durable classification and kind-aware read/admission checks in existing repositories. |
| `internal/services/eventdelivery/session.go` | Advances through one global cursor and delivers each row. | Suppress Product rows on Development SSE while still advancing the internal scan cursor. |

The current H implementation is a reusable execution owner, not already an
implementation of J9 Owner. In particular, leaving Runner.Run blocked and then
calling Loaded.Close is forbidden: runner maps, routing and closures still borrow
the graph. Likewise, current terminal group retirement cannot represent expiry.

## 3. Public routes and transport

All routes use the existing loopback `/api/v1` group and exact local Bearer auth.
The Backend Customer token is never accepted as local authentication.

| Method/path | Success | Body/query |
| --- | --- | --- |
| `POST /api/v1/product-runs` | 201 newly admitted; 200 saved replay. | Closed StartRequest below; no query. |
| `GET /api/v1/product-runs/active` | 200 ProductSnapshot; 404 when no active Product group. | No body or query. Register static active before ID route. |
| `GET /api/v1/product-runs/{runGroupId}` | 200 ProductSnapshot. | Canonical lowercase UUID v4; no body or query. |
| `POST /api/v1/product-runs/{runGroupId}/actions` | H13 202 accepted / 200 achieved. | Exactly `{action:"PAUSE"}` or RESUME/CANCEL; no query. |

Every response is bare JSON with Cache-Control no-store. Errors use A6; only an
action conflict may add the **safe Product** snapshot. No Backend data/statusCode
wrapper, validation diagnostics or unavailable-node list is returned.

For POST reuse existing JSON MIME and strict decoder patterns: exactly one
application/json Content-Type, optional UTF-8 charset, no nonempty
Content-Encoding, valid UTF-8, one complete object, no trailing value, no unknown
or duplicate decoded keys at any object depth. Inputs are arbitrary JSON objects
subject to their schema, not closed to a fixed list of input names. Reject an
explicit trailing `?` as a query too. Authenticate before reading the body.

Bound declared and streamed start bodies by existing
`RunRequestMaxContentBytes` (currently 4 MiB); do not invent a per-device count
limit. The decrypted IR plus all inputs must independently fit J8/G1's combined
budget. Reuse the existing small action-body bound for controls. J6's lease and
J7's envelope bounds apply to fresh admission after transport decoding.

### 3.1 Directory header

Start requires exactly one encoded `X-A2MaTeX-Package-Directory`, as in J1/J10.
Validate encoding/4 KiB bound and normalize without filesystem access. It must
match the root frozen by preparation; a fresh start with another root is 400.
Saved start replay compares the normalized-root fingerprint and returns 409 if
it changed. An equivalent normalized spelling is accepted.

Extract the existing pure directory normalization from J2 only as needed so the
start handler can use it without inventing a fake packageRef. Do not introduce a
second path policy, resolve symlinks again, require the package still exists, or
reopen it during start. Captured package bytes are the source for decryption.

Read/action requests may omit the header. If present, validate its encoding/bound
but do not compare it with an installation or access disk. A moved/deleted package
must not prevent monitoring or cancellation.

### 3.2 Complete start shape

```json
{
  "requestId": "77777777-7777-4777-8777-777777777777",
  "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
  "authorization": {
    "lease": "<complete Backend authorization.lease>",
    "keyEnvelope": {
      "releaseId": "22222222-2222-4222-8222-222222222222",
      "algorithm": "RSA-OAEP-SHA256",
      "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
      "runtimeKeyThumbprint": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "encryptedKey": "<complete Backend authorization.keyEnvelope.encryptedKey>"
    },
    "serverTime": "2026-11-27T10:00:00.000Z"
  },
  "devices": [
    {
      "adbSerial": "192.168.240.112:5555",
      "inputs": { "packageName": "org.lineageos.jelly", "stepDelayMs": 1000 }
    }
  ]
}
```

The strings in angle brackets are replacements, not runnable crypto fixtures.
Root is exactly requestId/runtimeSessionId/authorization/devices. Authorization
is exactly lease/keyEnvelope/serverTime; envelope has exactly the five J7 fields.
Devices is nonempty; each element is exactly adbSerial/inputs and inputs must be
an object, including `{}` when the schema has no inputs. Reject malformed/duplicate
serials using existing selection policy, never silently filter/reorder selection.

No packageRef, productId, releaseId, executionId, userId, packageHash, launcherVersion,
runtimeIr, mode, concurrency or key is accepted as a replacement root field.
Package and execution identity come from Binding and the verified lease. The start
requestId is a separate UUID v4 from preparation and Backend authorization IDs.
Runtime can check the preparation ID directly; it does not receive the Backend
request ID and cannot independently prove that all three differ.

serverTime is a typed UTC diagnostic timestamp. It never sets host time or grants
lifetime; J6's anchored deadlines are authoritative. Parse its public shape even
on replay, but do not verify the signed lease or decrypt again for a saved run.

## 4. Start-service contract and replay

Keep transport DTOs in `internal/api/productruns`; put orchestration in
`internal/services/productrun`. Use constructor injection of existing services.
There is no Backend SDK/client, HTTP callback, encrypted-package refetch or second
RSA store. New trusted ports should be small and declared where consumed.

### 4.1 Replay before session/crypto/device work

After strict transport/header validation:

1. Lookup original start requestId using the existing request index.
2. If found, read execution kind and Product provenance in the same snapshot
   transaction. A Development admission under that ID is 409 IDEMPOTENCY_CONFLICT.
3. Compare normalized root fingerprint. Changed root is 409. Otherwise return the
   saved ProductSnapshot with 200, even if the pending session expired, another
   process owns Runtime now, the package vanished, the run ended or the presented
   authorization's signed content no longer verifies.
4. Other changed **well-formed** body fields are not a new run or a second replay
   fingerprint. This follows G14/J1's saved-admission semantics. Do not compare
   ciphertext, inputs, device list or authorization bodies against stored copies.
5. Missing/invalid saved provenance is a persistence/integrity error, never a
   fallback to Development or an excuse to rerun work.

Both start families share one request index. Development admission must also
reject an existing Product requestId with 409 before returning any snapshot.
Do not only filter GET routes and leave POST /runs as a replay disclosure bypass.

Use an owner-bound in-flight claim around a **new** start: serialize competing
work for the same request/session before consumption, and bound new Product
admission preparation to one in-flight transaction pipeline. An in-flight claim retains only IDs/root fingerprint: the same start ID with a
changed root is 409 IDEMPOTENCY_CONFLICT. Other competing unsaved starts return
409 RUNTIME_BUSY without taking or destroying the winner's session.
Use a nonblocking claim; do not hold a mutex across crypto, SQLite or ADB. This
limits admission work, not selected device count. Saved replay precedes this gate.
A final transaction request lookup resolves any concurrent already-committed winner.

### 4.2 Ordered fresh admission

| Order | Required operation | Ownership/failure rule |
| --- | --- | --- |
| 1 | Enter existing BeginStart/admission shutdown authority and claim new-start work. Check enabled production dependencies. | HTTP cancellation may stop precommit work; owner shutdown fences it too. |
| 2 | Lookup J5 session; require START, current owner generation, pending status and matching normalized root; reject start requestId equal to the preparation ID as 400. | Missing/expired/consumed session is unavailable. No client-selected execution ID. |
| 3 | Construct J6 Expected entirely from Binding and Verify with INITIAL mode. | Verify exact execution/Product/Release/hash/session/thumbprint and initial sequence. No trust derived from the supplied lease itself. |
| 4 | Atomically Consume the exact Binding; defer Material.Close immediately. | One winner only; Lookup is not consumption authority. |
| 5 | Inside Material.Use call J7 WithContentKey with the verified binding, then J8 Load with captured package and all device inputs in selection order. | Callbacks are synchronous; no goroutine retains key/capture. No second ZIP read or second G1 validation. |
| 6 | Leave the key callbacks and close Material. Keep one Loaded and its separately transferred inputs. | RSA key, content key and captured encrypted material need not live through execution or ordinary renewal. |
| 7 | Construct the runner from the already checked Document; preflight the entire selection using existing H4 readiness. | Any unavailable device rejects the whole selection. Never start the available subset. |
| 8 | Prepare one protected owner/controller candidate; CheckInitial with the entry node's actual timeout. | No timer/worker side effects before commit. Require full timeout + J9 margin; recheck immediately before write. |
| 9 | Admit fixed RunGroupID = Binding.ExecutionID, generated device IDs, selected order, entry node and Product provenance atomically. | Reuse the global one-active-group rule across both execution kinds; busy creates no partial rows. |
| 10 | After confirmed CREATED, transfer Loaded/inputs/controller to process-owned scheduling under the outstanding start authority. | Start the one group monitor before releasing workers to dispatch. A final actual gate still applies. |
| 11 | Release start authority and read ProductSnapshot. | Return 201 promptly; do not wait for completion. A fast workflow may already be terminal. |

Reuse the small checked-admission portion of runadmission rather than serializing
Loaded.Document back to JSON for Development validation. The trusted checked path
accepts checked document/inputs, an explicit internal fixed group ID and optional
typed Product provenance. Development still generates its own group ID and passes
no Product provenance. Public request decoding can never set this trusted data.
Existing `validPreparedWork`/`newGroup` checks must not be weakened to allow caller
injection of Control, BeforeAttempt, Variables or stores. Install trusted Product
hooks only through explicit internal protected-owner registration.

### 4.3 Failure, cancellation and uncertain commit

| Situation | Required result |
| --- | --- |
| Authentication/transport failure, saved replay, unavailable subsystem or losing in-flight claim | No session ownership taken; do not invalidate an unrelated/winning preparation. |
| This fresh pipeline obtained a matching Binding, then a known pre-admission failure | Invalidate only that same pending Binding if it has not been consumed; otherwise close transferred Material/Loaded/inputs. Fresh prepare/authorize/start IDs are needed to correct the request. |
| Wrong normalized root | Return 400; do not move/rebind or open anything. It is not authority to invalidate a preparation selected through another root. |
| Cancellation before commit | Abort normally and release this pipeline's owned material; no late admission from a detached task. |
| Confirmed commit, then HTTP disconnect/cancellation | Complete the process-owned handoff. Request context cannot abandon admitted rows or stop the run. |
| Readback/response failure after confirmed handoff | Return safe 500 if transport remains writable; retain original start ID and let retry return 200. Never dispatch again. |
| Commit unknown or impossible admitted-work contract | Use existing readback/fatal lifecycle path. Do not assume rollback, return 201 or recreate the group. No worker dispatch without confirmed admission. |
| Handoff failure after commit or stop racing registration | Existing lifecycle stop/D6 authority settles committed rows. Close only resources not transferred; never delete the admission to make retry look new. |

The small J5 invalidation addition must compare the whole Binding under its lock,
retire only an unchanged pending record, clean its material and retain the normal
terminal receipt. It must not invalidate by session string alone or offer an HTTP
delete/key-export API. If a competing consumer already owns it, no-op/reject safely
without closing that consumer's Material. Report unexpected cleanup failure as
infrastructure failure; do not conceal an uncertain admission behind a new intent.

## 5. Minimal persistence and migration

Use the existing embedded Goose migration mechanism. Generate a new timestamped
migration during **implementation**; do not edit the initial or shipped migrations.
This spec does not create/apply a migration. Migrate existing Development history
without deleting rows, changing cursors or rewriting artifact files.

### 5.1 Schema additions

Add `run_groups.execution_kind TEXT NOT NULL DEFAULT 'DEVELOPMENT'` with the two
values DEVELOPMENT and PRODUCT. Existing rows classify as Development. Add one
one-to-one `product_run_provenance` table, in the same SQLite database:

| Column | Type | Source / purpose |
| --- | --- | --- |
| run_group_id | TEXT PK, FK run_groups.id, delete restricted | Prepared executionId and actual group ID. |
| product_id | TEXT NOT NULL | Verified Binding.Package.ProductID. |
| release_id | TEXT NOT NULL | Verified Binding.Package.ReleaseID. |
| release_version | TEXT NOT NULL | Verified package version. |
| package_hash | TEXT NOT NULL | Exact verified encrypted ZIP hash. |
| runtime_ir_hash | TEXT NOT NULL | J8 exact authenticated plaintext hash; later reload comparison only. |
| package_root_hash | TEXT NOT NULL | SHA-256 of the existing normalizer's UTF-8 normalized root; checks changed-root replay without storing the path. |
| runtime_session_id | TEXT NOT NULL | Verified initial session ID. |
| lease_family_id | TEXT NOT NULL | Verified stable Backend family. |
| lease_sequence | INTEGER NOT NULL | Initial verified sequence, 1; later J12 can advance. |
| refresh_after | INTEGER NOT NULL | Signed refresh time converted to existing UTC Unix milliseconds. |
| expires_at | INTEGER NOT NULL | Signed expiry converted to UTC Unix milliseconds. |

This is one provenance row per group, not a second execution model or event store.
The discriminator permits efficient/fail-closed ownership checks even if a
provenance row is missing/corrupt. Services validate UUID/hash/version/time
contracts before writing. Keep SQLite checks to kind, PK/FK, positive sequence and
refresh-before-expiry; do not duplicate cryptographic/business validation there.
No extra indexes are required beyond the provenance PK and current request/active
indexes. A migration rollback must not silently drop Product classification and
expose retained Product history as Development. Reject downgrade while Product
rows exist; running a pre-J11 binary against a Product-bearing store is unsupported. No per-device provenance copy or per-node authorization query is needed.

Do not persist normalized root, packageRef, Customer access token/user profile,
full input map, scoped-variable map, detached continuation, IR, config/bindings,
compact lease, envelope, signing key, RSA key or content key. J11 keeps existing
D4/D5 internal attempt/result/artifact records; they are not an input/variable
snapshot or a supported restoration source. Never add bulk input/state dumping
for replay comparison. Safe Product reads never expose those internal records.

### 5.2 Atomicity and recovery

- Insert group kind, provenance, **all** device rows and existing admission events
  in the same existing admission transaction, using current batched inserts.
- Existing request replay must verify kind inside that transaction too. Never
  create a Product group, commit, then classify it in a later write.
- Reconcile unknown commit with expected request/group/kind/provenance/device
  identity. Finding only a group row is not proof the complete admission matches.
- Product snapshot reads combine group/devices/provenance and cursor under the
  existing consistent read transaction, not N+1 calls per device.
- Existing one-active-group index applies unchanged. A user-paused, budget-held
  or expired PAUSED group occupies the slot until cancelled/terminal.
- D6 marks unfinished Product and Development work INTERRUPTED before readiness;
  Product view becomes ENDED. Safe metadata survives; no key, lease, input state
  or continuation is restored. Old start replay returns that saved result.
- Never reclassify a Product row as Development when production is disabled.
  Historical safe reads/controls classification remains enforced even without an
  enabled issuer trust configuration or live session service.

J13 owns adding durable authorization-state transitions and the two new Product
authorization event types. J11 uses current four event types and does not rebuild
the event table for those future types. J12/J13 must extend this provenance model,
not create another parallel record for the same group.

## 6. Actual attempt authorization

One protected group owns one J9 Controller and one joined monitor. Each device
uses that controller and its own existing node timeout; no per-device lease/timer.
Development work has no Product hook and keeps its existing behavior.

| Point | Required check | Failure behavior |
| --- | --- | --- |
| Initial admission | CheckInitial(actual entry TimeoutMS) immediately before commit. | 422 AUTHORIZATION_INVALID; no admission if insufficient. |
| Loop/retry/Resume boundary | Locate actual next node, check BeforeAttempt with its full TimeoutMS. | HOLD returns to owner park path without attempt increment, RUNNING row or invocation. |
| After binding/preparation | Recheck directly before BeginAttempt. | Same clean pre-begin park; do not persist binding/preparation failure under an expired grant. |
| After confirmed begin | Recheck live generation/revision/time/budget immediately before invocation. | No handler call on denial; settle exact begin evidence or fail the lifecycle. |
| During invocation | Existing timeout + owner/authorization cancellation context. | Hard expiry fences immediately and cancels/joins work; no reduced declared timeout. |

Budget is full node timeout plus existing ProductAttemptBudgetMargin (2 seconds).
Exact equality fits. Preflight, binding, persistence and queue delay consume lease
time; repeated checks are required even after initial success. A benign refresh
revision may reacquire an ALLOW decision, but an old/non-ALLOW token is never a
permit. Gate mutexes must not span SQLite, handler calls, owner callbacks or waits.

Apply the checks to control-flow handlers, variable writes, screenshot callbacks
and every retry as well as Android commands. A second device cannot escape a
sticky group budget hold because its node happens to need less time. Scheduled
refresh alone does not pause work that still fits. In J11 there is no renewal API;
a budget-held run stays paused until expiry/cancel, and later J12 adds renewal.

Do not turn a pre-attempt authorization HOLD into COMMAND_FAILED, an error-policy
edge, a retry decision or a new attempt status. After a BeginAttempt commit or
unknown outcome, it is no longer the clean HOLD case: invocation remains forbidden
and only the existing exact checkpoint/fatal rules can establish a next boundary.

## 7. Continuation and protected-owner adaptation

### 7.1 Explicit execution-state ownership

Refactor Runner's local live state into a private continuation owned by one
device execution. Keep the normal Run entry point for Development; use the same
loop/coordinator for protected execution rather than copying its routing logic.

The continuation records:

| Retained state | Required meaning |
| --- | --- |
| Group/device/serial identity and next node ID | Same admitted device and already-confirmed position. |
| Latest attempt ref/sequence, began/finished evidence, expected device status | Exact SQLite acknowledgement, never invented progress. |
| Next attempt number and previous attempt link | Preserve retry sequencing; do not restart attempt 1. |
| Workflow inputs, committed output snapshots and visited node IDs | Existing RAM execution values; no re-reading saved output history for resume. |
| Flow/RunGroup variable-store references | Existing live store belongs to the group, not to a graph epoch. |
| Pending retry decision and monotonic due instant | Resume waits max(0, due-now), not a fresh full backoff. |

A parked continuation must contain no ir.Node/Document, configuration/binding map,
routing index, Runner/Coordinator reference, closure capturing a graph, lease,
envelope or key. Node IDs and primitive retry metadata are allowed. Definition
ownership is a separate epoch that can be joined/closed. Carrying just nextNodeId
is insufficient to preserve outputs, retries and visited-path checks.

Expose a typed internal parked outcome distinct from terminal runner.Result and
from an infrastructure error. A parked outcome has no terminal device status and
must not cause group aggregation/retirement/store closure. Store it only in the
live group. No HTTP DTO, SQLite continuation table or process-restart resume API
is added. Terminal results continue through normal H cleanup. Track logical unfinished
members separately from currently registered goroutines: a group whose members
are all parked still owns the active slot and store. Do not mark its queue members
terminal, close its group done channel or let the current final worker Wait retire
it. Joining a definition epoch and retiring a terminal group are distinct events.
Use that distinction for the later J14 reattachment; preserve admission ordering
and device identity rather than dispatching an entirely new group.

### 7.2 Owner methods and cancellation authority

Implement J9's existing Owner port inside the execution lifecycle ownership
boundary, where group locks, work registration and controls already live:

| Method/mode | Required effect |
| --- | --- |
| Quiesce BUDGET | Fence new begins, let already-authorized attempts finish, park unfinished members at confirmed boundaries; retain definition and store. |
| Quiesce EXPIRY | Fence, cancel cancellable attempt/retry work without forging user Cancel, join original workers and accepted controls, detach graph-free continuations and return exact unfinished boundaries. |
| ReleaseDefinition | For that exact execution/generation, after confirmed pause and all joins, detach every runner/routing/config borrower and close Loaded once. |
| Fail | Synchronously publish existing fatal lifecycle fence; never wait on the controller/worker invoking Fail. |

A retry wait has no active command: budget/expiry parking may interrupt that
wait immediately, retaining its due instant and confirmed failed-attempt link.
It must not wait out or restart the backoff while keeping a graph borrower alive.

Maintain independent user-pause, budget-hold and expiry fences. Group cancellation
and owner shutdown have their existing stronger settlement authority. Expiry must
not set GroupCancellation merely to turn an interrupted action into CANCELLED.

Avoid lifecycle/controller lock inversion: snapshot identity/fences under the
relevant mutex, release it, call the other component/checkpoint service, then
revalidate generation and group identity. Join workers/controls outside locks.
The monitor must be stopped/joined before disposing its owner. Never synchronously
join the calling worker or a control while holding a lease that only it releases.

### 7.3 Safe expiry and release order

1. J9 enters private EXPIRING and fences all future attempts immediately.
2. Expiry quiescence joins the actual attempt, retry waits, user-pause borrowers
   and pending controls. Terminal completion or accepted Cancel may win.
3. Every unfinished member supplies complete exact boundary evidence and its
   graph-free continuation. Confirm the existing atomic PauseGroup checkpoint.
4. Only after confirmed pause, detach and join every definition borrower, close
   Loaded, clear graph-bearing candidates/closures and acknowledge release.
5. J9 publishes settled EXPIRED. Keep group/continuations/inputs/outputs/variables
   alive for later J14; no ordinary Resume or fresh START may replace that group.

If an in-flight Android action or Delay cannot produce a proven final outcome
and safe next boundary after cancellation, report failure to J9. Do not retry,
restart the Delay, fabricate success or claim a resumable PAUSED result. Use the
existing bounded fatal-stop path, then D6 on next startup. J11 does not promise
that every forced mid-command expiry is resumable.

Settlement uses existing CheckpointTimeout and any earlier shutdown deadline;
necessary checkpoint cleanup may detach cancellation but never permission to
execute. A callback ignoring cancellation is not abandoned in an unjoined worker.
If borrowers cannot join, leave their bytes owned and fail/exit; do not race a
clear with active use and claim secure cleanup.

### 7.4 Resource ownership table

| Resource | Before commit | Admitted/live | Settled expiry | Terminal/cancel/owner end |
| --- | --- | --- | --- | --- |
| J5 captured package/RSA Material | Exclusive start pipeline; Close on any exit. | Already closed after load. | None. | None. |
| J7 content-key borrow / plaintext parse buffer | Synchronous load only; clear on callback/Load exit. | None. | None. | None. |
| Loaded/runner/routing graph epoch | Candidate with deferred cleanup. | Protected owner; immutable borrow by workers. | Joined/detached/closed. | Joined then closed. |
| Live inputs/output/visited/retry state | Candidate; clear on failed admission. | Group/device owner. | Retained graph-free in RAM. | Clear/release after joins. |
| Scoped-variable store | Created by existing group registration. | One group store. | Retained. | Existing Close after all borrowers join. |
| J9 monitor/controller | Candidate, not dispatching. | One process-owned monitor. | Fence remains; no runnable definition. | End, cancel and join once. |

Go cleanup is best effort, not a guarantee against host memory inspection or
unobservable copies in Go/crypto internals. The contract is explicit ownership,
no intentional persistent protected payload and no use-after-clear.

## 8. Product snapshot, reads and controls

### 8.1 Exact safe projection

ProductSnapshot contains exactly cursor/runGroup/deviceExecutions/product/
authorization. Construct a dedicated DTO; do not embed execution.Snapshot or
DeviceExecution and rely on omitempty to hide protected fields.

```json
{
  "cursor": "123",
  "runGroup": {
    "id": "55555555-5555-4555-8555-555555555555",
    "requestId": "77777777-7777-4777-8777-777777777777",
    "status": "RUNNING",
    "createdAt": "2026-11-27T10:00:01.000Z",
    "finishedAt": null,
    "summary": { "total": 1, "queued": 0, "running": 1, "paused": 0,
      "succeeded": 0, "failed": 0, "cancelled": 0, "interrupted": 0 }
  },
  "deviceExecutions": [
    {
      "id": "88888888-8888-4888-8888-888888888888",
      "adbSerial": "192.168.240.112:5555",
      "status": "RUNNING",
      "createdAt": "2026-11-27T10:00:01.000Z",
      "startedAt": "2026-11-27T10:00:01.010Z",
      "finishedAt": null,
      "terminalError": null
    }
  ],
  "product": {
    "productId": "11111111-1111-4111-8111-111111111111",
    "releaseId": "22222222-2222-4222-8222-222222222222",
    "version": "0.1.0",
    "packageHash": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  },
  "authorization": {
    "executionId": "55555555-5555-4555-8555-555555555555",
    "state": "ACTIVE",
    "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
    "leaseFamilyId": "99999999-9999-4999-8999-999999999999",
    "sequence": 1,
    "refreshAfter": "2026-11-27T10:20:00.000Z",
    "expiresAt": "2026-11-27T10:30:00.000Z"
  }
}
```

runGroup retains G13 fields and aggregation. Device fields are exactly the seven
shown; there is no nextNodeId. Preserve only known safe selected-device error
codes/messages and EXECUTION_INTERRUPTED. Map every other terminal failure to
`{code:"COMMAND_FAILED",message:"Product execution failed.",retryable:false}`.
The allowlist is DEVICE_NOT_FOUND, DEVICE_UNAUTHORIZED, DEVICE_OFFLINE,
DEVICE_NOT_READY, DEVICE_DISCONNECTED and EXECUTION_INTERRUPTED. Map each to the
existing fixed public message for that code and retryable=false; never pass
through a CommandError merely because it has a familiar code and arbitrary
message. All other terminal codes/messages use the generic Product error.

For a live group derive authorization from the matching J9 controller, checking
execution/session/family/generation consistency. Add a narrow Observe(ctx) read
that samples its existing anchored clock and advances time fences under the
controller mutex, then returns a snapshot. Current Snapshot() only copies state;
it must not let a delayed monitor make a passed hard deadline appear ACTIVE.
Observe wakes the existing monitor but performs no SQLite/owner callback and
does not create a budget hold by probing an invented node timeout. Map ACTIVE/RENEWAL_REQUIRED/
settled EXPIRED directly. During private EXPIRING return safe 503 rather than
claim completed unload. A terminal group always projects ENDED using last safe
stored identity/times. Recovery guarantees no orphan nonterminal group is served
after startup. If the owner retires between the saved read and live lookup,
perform one bounded consistent reread: a now-terminal group returns ENDED. A
still-active saved Product with no matching live owner is an integrity failure,
not a fabricated ACTIVE/EXPIRED view.

J11's live authorization portion is a safe current projection, not a durable
Product-event acknowledgement. The cursor is the existing committed execution
watermark. J13 later atomically persists authorization transitions/events and
provides its observation endpoint; do not synthesize those events in GET handlers.

### 8.2 Route isolation

| Surface | Required Product behavior |
| --- | --- |
| GET /runs/active | 404 if the single active group is Product. |
| GET /runs/{id}, POST /runs/{id}/actions | 404 for a Product ID before returning internal snapshot or accepting action. |
| POST /runs replay | 409 for a saved Product start requestId. |
| Product read/action routes | 404 for Development ID; Product actions use safe snapshots only. |
| GET /device-executions/{id}/attempts | 404 for Product-owned device, including terminal/restarted history. |
| GET /artifacts/{id} | 404 for Product-owned artifact before staging/opening/streaming its file. |
| GET /events | Suppress every Product row, including admission, attempt, retry, shutdown and recovery events. |

Execution kind is trusted internal metadata, never a caller query/header flag.
Resolve device/artifact ownership with joins inside existing repository reads;
no per-row service query loop. If ownership/provenance is corrupt, fail closed.
Apply checks when production is disabled and after a replacement owner launches.

For Development SSE, supply internal row classification in the existing page
read, not a DB query per delivered event. Suppressed rows advance the internal
scan cursor across the whole page, preserving More/watermark/retention behavior.
They produce no frame or Last-Event-ID; heartbeats have no ID. Visible Development
events retain their original global IDs; gaps are correct. Do not create another
cursor sequence, periodically dump Product snapshots or send placeholder events.
J13 later reuses this filtering seam for a Product-only stream.

### 8.3 Control behavior

Reuse H13 parsing, pending operations, whole-group atomic checkpoints and status
codes, with Product ownership guards and projection:

| Action/condition | Result |
| --- | --- |
| PAUSE while runnable | 202 pending; finish accepted attempts then confirm exact pause; duplicate pending action remains 202. |
| PAUSE already user-paused | 200 achieved; expiry clock still runs. |
| RESUME user pause, grant usable and every actual next attempt fits | 202 pending/200 achieved through H semantics; gate rechecks before work. |
| RESUME while budget-held or expiry settlement pending | 409 INVALID_EXECUTION_STATE with safe snapshot when available; no clearing authorization holds. |
| RESUME after settled expiry | 409 AUTHORIZATION_EXPIRED with safe snapshot; fresh reauthorization remains unavailable until J14. |
| CANCEL active/user-paused/budget-held/expired live group | Existing accepted cancellation settles whole group, joins monitor/work, clears retained RAM and leaves Runtime alive. |
| Opposing pending action, terminal/unsupported state | Existing H13 409 plus safe snapshot; never return an internal H DTO. |

PAUSE must not remove a budget hold; RESUME must not recreate a released graph.
The Product action adapter must use the same lifecycle authority, not open-code a
second pause/cancel transaction. A parked protected group with no registered
worker is still live: CANCEL settles its unfinished devices and releases its
continuations/store, rather than treating zero active goroutines as completion.
Cancellation registration must remain possible during EXPIRING even when a
snapshot is temporarily unavailable. If acceptance succeeds but the subsequent
Product projection fails, return the mapped read error without withdrawing the
accepted action; retry/poll must resolve it, as with existing H13 read failures. A user cannot cancel another execution kind via
the Product family. Owner shutdown still exits Runtime with existing H14 policy.

## 9. Error mapping, logging and process composition

| HTTP/code | Cause / required behavior |
| --- | --- |
| 400 INVALID_REQUEST; 413 PAYLOAD_TOO_LARGE | Public transport/field/root/body error. No crypto details or workflow diagnostics. |
| 401 UNAUTHORIZED | Existing local authentication failure. |
| 404 RESOURCE_NOT_FOUND | Unknown/cross-kind read, device history or artifact. |
| 409 IDEMPOTENCY_CONFLICT | Saved cross-kind start or changed saved root. |
| 409 RUNTIME_BUSY | Existing active group or competing fresh admission pipeline. |
| 409 AUTHORIZATION_SESSION_UNAVAILABLE | No current pending session; no implicit new preparation. |
| 409 AUTHORIZATION_EXPIRED / INVALID_EXECUTION_STATE | Product control conflict as above; only controls attach safe snapshot. |
| 422 AUTHORIZATION_INVALID | J6/J7 binding/signature/time/envelope or initial budget invalid; fixed message `Product authorization could not be accepted.` |
| 422 VALIDATION_FAILED | J8 package/IR/input validation failure; fixed message `Product package could not be used.` No C/G validation array. |
| 422 DEVICE_NOT_FOUND / DEVICE_UNAUTHORIZED / DEVICE_OFFLINE / DEVICE_NOT_READY / DEVICE_DISCONNECTED | Selection preflight rejection; report the first issue in input order with fixed public message, no internal validation/unavailable-node data. Whole selection rejected. |
| 503 ADB_UNAVAILABLE | Shared discovery/readiness infrastructure unavailable, not a partial-selection admission. |
| 500 PERSISTENCE_FAILED / INTERNAL_ERROR | Unknown commit, read/handoff/integrity failure. Retain start identity; no safe redispatch claim. |
| 503 INTERNAL_ERROR | Disabled/unavailable production execution or temporary expiry settlement; generic safe message. No Development fallback. |

New Product authorization codes/messages live in `pkg/constants`; errors live in
`pkg/x-error`, following the current project layout. Product responses default to
retryable false, including uncertain admission. Reusing an existing ADB transport
code must not copy Development's blanket retryable=true policy into Product start.

Record one ERROR at the existing owning boundary with safe operation/reason,
request/group/device IDs when known, code and duration. Preserve contextual error
wrapping internally; do not log lease/envelope, public/private key material,
request body, inputs, graph/config/bindings, raw package directory or decrypted
bytes. Public-key material is unnecessary operational data too. Ensure actual
handler/coordinator/checkpoint error logs use this Product disclosure context;
redacting only the HTTP response is insufficient. Keep Development logs unchanged.

Compose dependencies in `cmd/agent` using Wire; regenerate wire_gen.go through
`make wire`, not manual edits. Extend the existing lifecycle with explicit trusted
Product registration. Start the execution owner before HTTP readiness, and keep
session shutdown/drain integrated with current supervisor ordering. Product-run
shutdown must fence admission, stop/join monitors/controls/attempts and complete
necessary checkpoints before SQLite closes. Readiness must not advertise Product
start with missing required owner/privacy dependencies. Enabled malformed trust
continues to fail startup through J10; disabled mode leaves Development/J4 usable.
Construct provenance readers and Development privacy guards unconditionally;
only new start/authentication-material dependencies are feature-gated. Disabling
production cannot remove historical Product classification or disclosure guards.

Linux and Windows use the same Go services, crypto, SQLite and native path rules.
Do not add shell-based key/decrypt/unzip helpers or Linux-only lifecycle logic.
Cross-build evidence and native execution evidence must be reported separately.

## 10. Implementation map and complexity limits

| Location | Intended change |
| --- | --- |
| `internal/api/productruns/` | Dedicated DTOs/strict decoding, start/read/action handlers and safe error/projection helpers. Split by responsibility, not one file per tiny type. |
| `internal/services/productrun/` | Initial start orchestration and Product snapshot/control facade, consuming existing services. No graph interpreter, timer engine or Backend client. |
| `internal/services/productsession/session.go` | Matching-binding invalidation for the failed owned admission; keep current session ownership/tombstones. |
| `internal/services/runadmission/` | Shared checked-preparation/admission seam; preserve Development validation and fixed Product group identity. |
| `internal/execution/runner/` | Continuation ownership and typed park handling using existing loop. |
| `internal/execution/attempts/` | Optional trusted authorization checks at real begin/invoke points; Development behavior unchanged. |
| `internal/services/executionlifecycle/` | Protected registration, J9 Owner implementation, hold reasons, parked group retention and bounded cleanup. |
| `internal/execution/` | Typed execution kind/provenance, Product read contracts and trusted work/control extensions. |
| `internal/repositories/` | Atomic Product provenance, kind-aware replay/snapshot/history/artifact/event reads and commit reconciliation. Keep SQL here. |
| `internal/services/eventdelivery/` | Suppression with scan advancement; reuse observer, page bounds and shutdown. |
| `internal/platform/sqlitestore/migrations/` | One new embedded Goose provenance migration. No Backend migration. |
| `pkg/constants/`, `pkg/x-error/` | Shared kinds, Product errors and named constants only where needed. |
| `internal/api/router.go`, `cmd/agent` | Register four routes, inject dependencies and regenerate Wire. |
| Launcher/shared integration docs | Verified exact endpoint usage, requests, replay/errors and manual start acceptance after implementation. |

Do not duplicate full IR validation or package decryption per device: load once,
preflight once, then launch the complete selected group with isolated per-device
input/Flow state and shared existing RunGroup variables. There is no commercial
or arbitrary concurrency ceiling. Bound transport/work memory and reuse existing
SQL batching without silently truncating the selection.

Authorization checks are RAM/clock operations; never issue a lease/provenance SQL
query for each node. SQLite still receives ordinary D4 attempt/checkpoint writes.
One monitor per Product group, existing coalesced notifications and no new polling
loop are sufficient. Resource cleanup must release candidate copies on every
precommit exit and join borrowed copies before clearing them.

## 11. Verification matrix and acceptance criteria

Discuss additions before writing tests under Runtime AGENTS.md. Reuse existing
J5–J9, G/H, SQLite, API and owner/process fixtures. This spec defines the required
coverage, not permission to silently add a large new test harness now.

| ID | Case | Required observable assertion |
| --- | --- | --- |
| J11-01 | Fresh valid START, one and multiple devices with distinct inputs | 201; group ID equals prepared executionId; one provenance row; all selected devices admitted; actual actions/outcomes are observable. |
| J11-02 | Fast terminal run | Start may already report terminal; no artificial RUNNING response, duplicate dispatch or leaked monitor. |
| J11-03 | Saved replay live/terminal/restarted, missing file, expired session/lease | 200 safe saved snapshot; no crypto/preflight/new attempts; current root fingerprint still required. |
| J11-04 | Changed saved root and cross-kind start request collisions in both directions | 409; no snapshot disclosure, session transfer or redispatch. Other well-formed body changes follow saved-ID replay semantics. |
| J11-05 | Concurrent same start, same session under different start IDs and independent starts | At most one consumed/admitted group; loser never destroys winner's material; one-active-group invariant holds. |
| J11-06 | Strict body/header/auth/query/size failures | Expected 400/401/413; nested duplicate/escaped keys rejected; no J5/DB/dispatch side effects. |
| J11-07 | Wrong signature, kid, binding, session, initial sequence/time or envelope | Generic mapped failure; no plaintext/IR diagnostics, admitted rows or invocation; pipeline-owned pending material invalidated safely. |
| J11-08 | Wrong GCM key/tag, incompatible IR/schema or invalid per-device input | Generic 422; all candidates/keys cleared; no partial admission. Use real J8 validator. |
| J11-09 | One unavailable device, duplicate/malformed serial, large valid selection | Reject invalid whole selection; no filtering/count ceiling; valid large selection uses existing batched atomic writes. |
| J11-10 | HTTP cancellation before commit / after confirmed commit / after handoff | Before commit no admission; after commit owned work survives and replay resolves it; no detached request-owned work. |
| J11-11 | Commit failure, unknown commit, provenance failure and handoff failure | Rollback or confirmed exact reconciliation; unknown/impossible state invokes fatal fence; never optimistic dispatch/recreation. |
| J11-12 | Initial budget just below/equal/above timeout plus margin | Reject below; equality allowed; final precommit and dispatch checks still enforced. |
| J11-13 | Time consumed by binding/checkpoint/queue; expiry after begin before invoke | Counters prove no unauthorized handler call; clean HOLD has no attempt; post-begin denial is settled exactly or fatal. |
| J11-14 | Scheduled refresh versus insufficient budget | Refresh permits fitting work; shortage holds whole group, including shorter sibling; stable first reason. |
| J11-15 | Retry wait then budget hold/expiry | Exact attempt links/count/output/visited state retained; retry due unchanged; no restart or repeated failed command. |
| J11-16 | Actual owner unload at safe boundary, user Pause and no active action | Confirm pause; all graph borrowers join; Loaded/runner/routing references released; live store/continuations remain. A fake J9 Owner is insufficient. |
| J11-17 | Expiry during unsettled Android/Delay, failed join/pause/release | No forged CANCELLED/success/resumable claim; bounded fatal stop, no use-after-clear or redispatch. |
| J11-18 | Product Pause/Resume/Cancel duplicates, opposing controls and expiry races | H status semantics; independent holds; expired Resume rejected; Cancel closes retained state while Runtime stays alive. |
| J11-19 | Existing Development run and history after migration | Byte-compatible public shapes; old rows Development; unchanged normal execution/control/observability. |
| J11-20 | Privacy across every existing read/replay/action surface, enabled/disabled and restart | No Product node ID/nextNodeId/output/artifact/private error/body from Development APIs; cross-kind Product reads 404. |
| J11-21 | Mixed Product/Development SSE pages, hidden-only pages and recovery events | No Product bytes/IDs framed on /events; scan advances, no busy replay loop; visible global IDs/order and heartbeats unchanged. |
| J11-22 | Provenance missing/corrupt or active Product missing live owner | Fail closed; never classify by absence or restore live authorization from disk. |
| J11-23 | Product screenshot and internal output bindings | Existing internal nodes/artifacts work; customer artifact/history API remains denied; no input/variable snapshot added to SQLite. |
| J11-24 | Real managed agent owner loss/shutdown/crash/reopen | No background child, monitors or orphan callbacks; committed results survive; unfinished rows INTERRUPTED/ENDED before ready; old start replay never dispatches. |
| J11-25 | Response/log sentinel and secret cleanup checks | No supplied lease/key/input/graph/path sentinel in public DTO/errors/logs; exclusive key/candidate cleanup and joined resource lifetime verified. |

Use injected clocks/checkpoint blockers for timing races, plus at least one real
runner/coordinator/lifecycle/SQLite path to prove hook placement. Avoid flaky
wall-clock sleeps for exact-equality tests. Crypto fixtures may reuse Backend v3
and J8 known answers, but fixed expired fixture timestamps are not a live test.
Fixture-only crypto checks do not prove the actual execution/cleanup integration.

Required verification during implementation: focused tests for changed layers,
race checks for owner/session/runner/events interactions, Development/API/storage
regressions, `make fmt`, `make build`, `go vet` and `git diff --check`; regenerate
Wire if its graph changed. Cross-build the agent and relevant tests for Windows.
Use disposable SQLite/test-process data; do not mutate a user's execution store.
Report pre-existing missing G22/H14/H15 process harnesses separately if still
absent. J15 owns restoring those known missing broad acceptance harnesses; a
focused J11 actual-agent check is still required and cannot be skipped because
an unrelated harness is absent. Never label a failing full suite as passed.

### 11.1 Manual protected-start acceptance after implementation

Use the unified [protected execution walkthrough](../integration/protected_execution_manual_test.md)
for setup, preparation, authorization and protected-start acceptance.
Its preparation steps stay reusable; do not mark its pending live acceptance as
complete from automated fixtures. The manual execution should:

1. Select a real Backend Release, verify download/inspection, prepare real Runtime
   session and obtain its real matching Backend authorization. Configure exact
   trust and a compatible Runtime version as in that guide.
2. Use an editable workflow with a visible app launch/tap/swipe and enough Delay
   to observe execution. Connect one real ADB device, then repeat with two devices
   when available. Keep input values and selected serials readable in Postman.
3. Send Product start with a fresh fixed start ID, original encoded root/session,
   the inner Backend authorization object and selected devices/inputs. Expect
   201 promptly and group ID equal to prepared executionId.
4. Poll Product snapshot without waiting for completion; observe actual device
   behavior, changing status/cursor and terminal aggregation. Inspect one Product
   provenance row and existing device/attempt/artifact records in DataGrip.
5. Repeat original start: 200, same group and no new actions/attempts. Remove the
   package path after capture and verify saved replay still works. Change root:
   409. Do not create a new ID to repair an uncertain response.
6. Exercise Pause/Resume while authorized and Cancel while active/paused. Observe
   whole-group checkpoints, no completed action repeated and fresh scoped state
   in a later intentional run. Runtime stays alive after Cancel.
7. For controlled short test leases, observe budget hold/hard expiry, rejected
   ordinary Resume and safe unload/fatal fallback. A Developer cannot fabricate
   a new signed deadline by editing the JSON or J6 clock.
8. Attempt every Development read/history/artifact/action/replay bypass and watch
   /events: no protected workflow material or Product event is returned. Repeat
   safe reads after normal shutdown and crash/reopen.
9. Record Linux and native Windows outcomes separately, exact builds, safe IDs,
   HTTP statuses, scoped DB observations and whether real Backend/device checks
   ran. No screenshots/notes containing tokens, leases, keys or input secrets.

Acceptance requires the actual node attempt checks, whole-selection atomicity,
safe expiry ownership, saved replay, cross-kind privacy and process cleanup—not
just a 201 response or passing crypto vectors. Native Windows/real Backend/manual
results remain explicitly pending until executed.

## 12. Handoff to later phases and MVP limits

| Consumer | What J11 leaves ready | Work still owned there |
| --- | --- | --- |
| J12 | One live controller/group, safe provenance, independent holds and reusable graph while merely budget-paused. | Verify/install advancing renewal and persist metadata atomically; no repeated decrypt. |
| J13 | Safe ProductSnapshot, classified durable execution events and filtering seam. | Durable authorization transitions/events, authorization read and Product SSE with global cursor semantics. |
| J14 | Joined expired group with graph-free continuation, same package/IR hash and scoped RAM state. | Supply J5 reauthorization source, verify fresh family binding, load same definition and reattach live continuation. |
| J15 | Product APIs and focused real-owner acceptance. | Full real-Backend package/authorization/renewal/denial integration and missing broad harness restoration. |
| J16 / Launcher developer | Exact verified guide for start, poll and controls after implementation. | Final native Linux/Windows UI flow, renewal/reauthorization integration and acceptance evidence. |

Until J12–J14 are delivered a Product can execute, be user-paused/resumed while
its original grant remains usable, be cancelled and be safely stopped at expiry.
A budget-held or expired group cannot be recovered through a new plain start or
Development actions. Cancel it and explicitly prepare a new intentional run if
needed. Existing run history is retained; no old run automatically resumes after
a process restart. No Product SSE or public screenshot/step inspection is implied.

### Specification review

| Review question | Decision recorded here |
| --- | --- |
| Does start preserve prepared identity without double validation? | Fixed executionId, J5 → J8 callback ownership and shared checked admission in sections 4–5. |
| Are replay, root changes and commit uncertainty deterministic? | Saved-kind/root lookup first; one owned fresh pipeline; confirmed handoff and exact reconciliation in section 4. |
| Can expiry actually release the graph without destroying variables? | Real begin/invoke hooks, graph-free continuations, parked membership and joined release in sections 6–7. |
| Can existing APIs disclose Product logic after restart or disablement? | Durable kind/provenance plus every read/replay/action/artifact/event guard in sections 5 and 8. |
| Does this require speculative later APIs or Backend changes? | No; START issuer is already present. J12–J14 contracts remain explicit future handoffs. |
| Is there implementation and observable acceptance guidance? | Existing source mapping, four review checkpoints, 25 coverage cases and real manual flow. |

The implementation and focused test additions were approved. Verification
evidence and remaining manual/host limits are recorded below.


## 13. Implementation evidence — 2026-11-27

Implemented the four Product routes, one-time J5/J6/J7/J8 admission composition,
fixed prepared execution ID, matching-root replay, atomic provenance migration,
real runner/coordinator permission hooks and the protected lifecycle owner.
Development snapshot/action/replay/history/artifact/SSE guards use durable kind
classification, including after production disablement or process replacement.
No new dependency or Backend migration was introduced.

The lifecycle adapter lives in `executionlifecycle/product.go`,
`product_owner.go` and `product_control.go`. It reuses Runner/attempt/checkpoint
logic and the process lifecycle admission/stop authority. Parked continuations are
separate from graph epochs; terminal cleanup joins the monitor/controls, releases
graph and live values, and retires the existing active slot. Safe expiry releases
graph references while retaining scoped RAM state; uncertain post-begin expiry
fails closed rather than fabricating resumability.

| Verification | Evidence / limit |
| --- | --- |
| Real J5–J9 + runner/lifecycle/SQLite | Two-device execution and saved replay, signature/envelope/input/readiness failures, pending-material cleanup, concurrent starts, Pause/Resume/Cancel, budget hold and settled expiry pass. |
| Actual expiry/dispatch boundary | A real BeginAttempt acknowledgement is stalled until expiry: no handler invocation; owner failure fences uncertain progress. Actual safe-expiry checks confirm Loaded/Runner removed while store/continuations remain. |
| Hook/continuation cases | Pre-begin hold makes no row, post-begin denial never invokes, output/visited state survives park/resume, retry number/link/due instant is preserved. Queued members own isolated inputs before the first epoch. Existing J9 clock/budget boundaries remain passing. |
| Privacy/persistence | Atomic provenance rollback and corruption checks, cross-kind admission, Product-owned artifact/history denial, hidden-row cursor advancement and strict API/error/action tests pass. |
| Built Linux agent | Two controlled devices: authenticated start/replay, cross-kind POST/action/history reads and SSE suppression, Cancel, intentional shutdown, owner EOF and forced crash/reopen with retained replay pass. Controlled ADB and synthetic issuer only. |
| Regressions/races | Internal/pkg regressions and focused owner/session/authorization/runner/attempt/repository/event/API race checks pass. |
| Build/static checks | make fmt/build, go vet and Windows agent/relevant-test cross-builds pass. Native Windows execution is not claimed. |
| Full-suite limitation | go test ./... still fails for missing cmd/agent/testdata/g22_acceptance.py, h14_acceptance.py and h15_acceptance.py. No other new suite failure was observed; J15 retains their restoration task. |
| Integration handoff | Launcher inventory and ordered usage, shared local API boundary and protected-execution Postman/DataGrip walkthrough updated. |

Native Windows, live Backend-signed customer/Release exchange, actual Android
commands and Launcher UI acceptance remain pending. The real preparation/manual
row and protected-execution manual row require their own recorded evidence.
Renewal, Product SSE/authorization transitions and fresh reauthorization remain
J12–J14; no later endpoint was implemented here.

## 14. Changed-file review inventory

These are the files changed by the J11 delivery, compared with the checkout
snapshot taken before implementation. Existing J10 work was preserved; a file
shared with J10 lists only an additional J11 change here. Nothing was staged or
committed. Wire output was regenerated with make wire.

| File | Review area |
| --- | --- |
| [cmd/agent/j11_acceptance_linux_test.go](../../../../a2matex-runtime/cmd/agent/j11_acceptance_linux_test.go) | Focused verification. |
| [cmd/agent/product.go](../../../../a2matex-runtime/cmd/agent/product.go) | Process composition. |
| [cmd/agent/wire.go](../../../../a2matex-runtime/cmd/agent/wire.go) | Process composition. |
| [cmd/agent/wire_gen.go](../../../../a2matex-runtime/cmd/agent/wire_gen.go) | Process composition. |
| [internal/api/artifacts/handler_test.go](../../../../a2matex-runtime/internal/api/artifacts/handler_test.go) | Focused verification. |
| [internal/api/artifacts_integration_test.go](../../../../a2matex-runtime/internal/api/artifacts_integration_test.go) | Focused verification. |
| [internal/api/events_integration_test.go](../../../../a2matex-runtime/internal/api/events_integration_test.go) | Focused verification. |
| [internal/api/productpackages_test.go](../../../../a2matex-runtime/internal/api/productpackages_test.go) | Focused verification. |
| [internal/api/productruns/decode.go](../../../../a2matex-runtime/internal/api/productruns/decode.go) | Public API and isolation. |
| [internal/api/productruns/handler.go](../../../../a2matex-runtime/internal/api/productruns/handler.go) | Public API and isolation. |
| [internal/api/productruns/handler_test.go](../../../../a2matex-runtime/internal/api/productruns/handler_test.go) | Focused verification. |
| [internal/api/productsessions_test.go](../../../../a2matex-runtime/internal/api/productsessions_test.go) | Focused verification. |
| [internal/api/router.go](../../../../a2matex-runtime/internal/api/router.go) | Public API and isolation. |
| [internal/api/router_test.go](../../../../a2matex-runtime/internal/api/router_test.go) | Focused verification. |
| [internal/api/runs/actions.go](../../../../a2matex-runtime/internal/api/runs/actions.go) | Public API and isolation. |
| [internal/api/runs/handler.go](../../../../a2matex-runtime/internal/api/runs/handler.go) | Public API and isolation. |
| [internal/api/runs/start.go](../../../../a2matex-runtime/internal/api/runs/start.go) | Public API and isolation. |
| [internal/api/runs_test.go](../../../../a2matex-runtime/internal/api/runs_test.go) | Focused verification. |
| [internal/api/start_test.go](../../../../a2matex-runtime/internal/api/start_test.go) | Focused verification. |
| [internal/execution/admission.go](../../../../a2matex-runtime/internal/execution/admission.go) | Protected ownership and execution. |
| [internal/execution/attempts/authorization_test.go](../../../../a2matex-runtime/internal/execution/attempts/authorization_test.go) | Focused verification. |
| [internal/execution/attempts/coordinator.go](../../../../a2matex-runtime/internal/execution/attempts/coordinator.go) | Protected ownership and execution. |
| [internal/execution/events.go](../../../../a2matex-runtime/internal/execution/events.go) | Protected ownership and execution. |
| [internal/execution/product.go](../../../../a2matex-runtime/internal/execution/product.go) | Protected ownership and execution. |
| [internal/execution/repository.go](../../../../a2matex-runtime/internal/execution/repository.go) | Protected ownership and execution. |
| [internal/execution/runner/continuation.go](../../../../a2matex-runtime/internal/execution/runner/continuation.go) | Protected ownership and execution. |
| [internal/execution/runner/continuation_test.go](../../../../a2matex-runtime/internal/execution/runner/continuation_test.go) | Focused verification. |
| [internal/execution/runner/runner.go](../../../../a2matex-runtime/internal/execution/runner/runner.go) | Protected ownership and execution. |
| [internal/platform/productpackage/reader.go](../../../../a2matex-runtime/internal/platform/productpackage/reader.go) | Shared contract or service composition. |
| [internal/platform/sqlitestore/migrations/20261127163214_product_run_provenance.sql](../../../../a2matex-runtime/internal/platform/sqlitestore/migrations/20261127163214_product_run_provenance.sql) | Persistence and classification. |
| [internal/platform/sqlitestore/store_test.go](../../../../a2matex-runtime/internal/platform/sqlitestore/store_test.go) | Focused verification. |
| [internal/repositories/artifacts.go](../../../../a2matex-runtime/internal/repositories/artifacts.go) | Persistence and classification. |
| [internal/repositories/execution_admission.go](../../../../a2matex-runtime/internal/repositories/execution_admission.go) | Persistence and classification. |
| [internal/repositories/execution_events.go](../../../../a2matex-runtime/internal/repositories/execution_events.go) | Persistence and classification. |
| [internal/repositories/execution_history.go](../../../../a2matex-runtime/internal/repositories/execution_history.go) | Persistence and classification. |
| [internal/repositories/execution_test.go](../../../../a2matex-runtime/internal/repositories/execution_test.go) | Focused verification. |
| [internal/repositories/product_runs.go](../../../../a2matex-runtime/internal/repositories/product_runs.go) | Persistence and classification. |
| [internal/repositories/product_runs_test.go](../../../../a2matex-runtime/internal/repositories/product_runs_test.go) | Focused verification. |
| [internal/services/eventdelivery/product_filter_test.go](../../../../a2matex-runtime/internal/services/eventdelivery/product_filter_test.go) | Focused verification. |
| [internal/services/eventdelivery/session.go](../../../../a2matex-runtime/internal/services/eventdelivery/session.go) | Shared contract or service composition. |
| [internal/services/executionlifecycle/cancellation.go](../../../../a2matex-runtime/internal/services/executionlifecycle/cancellation.go) | Protected ownership and execution. |
| [internal/services/executionlifecycle/control.go](../../../../a2matex-runtime/internal/services/executionlifecycle/control.go) | Protected ownership and execution. |
| [internal/services/executionlifecycle/group.go](../../../../a2matex-runtime/internal/services/executionlifecycle/group.go) | Protected ownership and execution. |
| [internal/services/executionlifecycle/lifecycle.go](../../../../a2matex-runtime/internal/services/executionlifecycle/lifecycle.go) | Protected ownership and execution. |
| [internal/services/executionlifecycle/product.go](../../../../a2matex-runtime/internal/services/executionlifecycle/product.go) | Protected ownership and execution. |
| [internal/services/executionlifecycle/product_control.go](../../../../a2matex-runtime/internal/services/executionlifecycle/product_control.go) | Protected ownership and execution. |
| [internal/services/executionlifecycle/product_owner.go](../../../../a2matex-runtime/internal/services/executionlifecycle/product_owner.go) | Protected ownership and execution. |
| [internal/services/executionlifecycle/product_owner_test.go](../../../../a2matex-runtime/internal/services/executionlifecycle/product_owner_test.go) | Focused verification. |
| [internal/services/productauthorization/gate.go](../../../../a2matex-runtime/internal/services/productauthorization/gate.go) | Shared contract or service composition. |
| [internal/services/productrun/service.go](../../../../a2matex-runtime/internal/services/productrun/service.go) | Protected ownership and execution. |
| [internal/services/productrun/service_test.go](../../../../a2matex-runtime/internal/services/productrun/service_test.go) | Focused verification. |
| [internal/services/productrun/snapshot.go](../../../../a2matex-runtime/internal/services/productrun/snapshot.go) | Protected ownership and execution. |
| [internal/services/productsession/session.go](../../../../a2matex-runtime/internal/services/productsession/session.go) | Shared contract or service composition. |
| [internal/services/runadmission/checked.go](../../../../a2matex-runtime/internal/services/runadmission/checked.go) | Shared contract or service composition. |
| [internal/services/runadmission/preparation.go](../../../../a2matex-runtime/internal/services/runadmission/preparation.go) | Shared contract or service composition. |
| [internal/services/runadmission/service.go](../../../../a2matex-runtime/internal/services/runadmission/service.go) | Shared contract or service composition. |
| [internal/services/runadmission/start.go](../../../../a2matex-runtime/internal/services/runadmission/start.go) | Shared contract or service composition. |
| [pkg/constants/product_run.go](../../../../a2matex-runtime/pkg/constants/product_run.go) | Shared contract or service composition. |
| [pkg/x-error/product_run.go](../../../../a2matex-runtime/pkg/x-error/product_run.go) | Shared contract or service composition. |

Documentation updated: this spec, J1 current API availability, phase_j.md,
plan.md, phase_j_implementation.md, local_api_v1.md, Launcher integration, the
preparation walkthrough and the new protected-execution manual walkthrough.
