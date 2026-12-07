# J14 — Reauthorization and live resume

## Overview

J14 lets Launcher replace expired authorization and continue the **same live
Product run**. Runtime prepares a fresh key/session, verifies the Backend grant,
reloads the same protected definition, commits safe authorization metadata and
reattaches the existing parked execution. It never creates a replacement run.

```mermaid
sequenceDiagram
    participant L as Launcher native client
    participant P as Runtime session and Product APIs
    participant O as Existing parked ProductGroup
    participant B as Backend authorization API
    participant S as SQLite and Product events
    L->>P: Prepare REAUTHORIZE for existing group and package
    P->>O: Resolve coherent expired live target
    P-->>L: Fresh session and public key, same execution and family
    L->>B: Authorize REAUTHORIZE with fresh bindings
    B-->>L: Advancing lease and new key envelope
    L->>P: Submit replacement under fixed local request ID
    P->>O: Own mutation, verify, consume session and reload same IR
    O->>S: Atomically rotate provenance, save receipt and ACTIVE event
    alt Owner remains live and installation succeeds
        O->>O: Attach definition, preserve state and release only expiry hold
        P-->>L: 200 current Product snapshot
    else Cancel, owner loss or uncertain installation
        O->>O: Keep dispatch fenced and settle or fail closed
        P-->>L: Safe result or error, never another run
    end
    Note over O,S: Restart recovery stays INTERRUPTED, RAM state is never restored from SQLite
```

**Status — 2026-12-07:** J14 is implemented with focused controlled acceptance
and race verification. No migration, dependency or version bump: use the current
0.3.0 build identity. Real Backend/package/device and native Windows acceptance
remain open; the existing protected-loop release gate is not waived.

Read with [J1](j1_production_contracts.md#7-renewal-expiry-reauthorization-and-ram-ownership),
[J12 commit/install ownership](j12_renewal_acceptance.md),
[J13 public observation](j13_authorization_state_signals.md) and
[Backend reauthorization](../../a2matex-backend/commerce_entitlement_execution/execution_reauthorization.md).

## 1. Deliverables and reuse

| Deliver in J14 | Reuse / leave outside |
| --- | --- |
| Enable REAUTHORIZE on existing preparation API with a real live-target source | J5 already implements pending material, target revision, replay, expiry and consumption |
| Add one local authorization/reauthorize endpoint | Existing local auth, strict decoding, Product facade and safe snapshot |
| Reload and reattach the exact definition to the parked owner | J6 REAUTHORIZE verification, J7 key opening, J8 loader and G/H runner |
| Rotate safe provenance plus receipt/event atomically | Existing SQLite tables and J12/J13 transaction/event plumbing |
| Preserve state, user Pause and cancellation authority | No Backend client/scheduler, new execution engine, changed devices/inputs or restart resume |
| Focused acceptance and verified API-guide update after implementation | Launcher recovery UI remains its own delivery; real cross-platform acceptance stays open |

This is live recovery after hard expiry. An unexpired budget hold uses renewal.
A user Pause alone is not permission to replace a live grant. Backend success
proves eligibility, not that a local owner still exists.

Backend may have issued a renewed/replacement grant that Runtime never accepted.
Its current grant can therefore be ahead and still unexpired when Runtime is EXPIRED. Backend then
rejects fresh reauthorization under its existing policy until that grant expires;
J14 does not bypass this rule. Launcher must reconcile pending delivery early and
surface the conflict afterward, not loop on new request IDs. A valid replacement
may skip local sequence values: require higher, not exactly local sequence + 1.
If consumption/load/commit fails before local acceptance and the private session is
gone, a fresh prepare does not bypass that Backend expiry guard. Keep the run
parked for later recovery or let the user Cancel and explicitly start anew; do not
promise immediate replacement-key recovery under an unexpired Backend grant.

## 2. Exact local APIs

Both operations use the owned Runtime base ending in /api/v1, its local Bearer,
JSON and no-store responses. Require the existing encoded package-directory header.
No query, duplicate/unknown JSON keys, alternate encodings, raw workflow, devices,
inputs, Backend token or caller-selected cryptographic algorithm is accepted.
Reuse preparation's 4 KiB and authorization mutation's 32 KiB body limits.

### Prepare the replacement session

POST /product-sessions:

```json
{
  "requestId": "44444444-4444-4444-8444-444444444444",
  "purpose": "REAUTHORIZE",
  "runGroupId": "55555555-5555-4555-8555-555555555555",
  "package": {
    "packageRef": "11111111-1111-4111-8111-111111111111/package.a2m",
    "packageHash": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "launcherVersion": "0.1.0"
  }
}
```

201 new / 200 identical still-pending replay returns the existing PreparedSession:
requestId, purpose, executionId, runtimeSessionId, runtimePublicKey,
runtimeKeyThumbprint, previousLeaseFamilyId, package and expiresAt. executionId
equals the requested group; previousLeaseFamilyId is its existing family. The
private key stays in Runtime; replay extends neither the 300s lifetime nor capacity.

Launcher sends that result to Backend's existing REAUTHORIZE API. Backend retains
execution/user/entitlement/package/family, advances sequence and wraps the Release
key for this fresh public key. Runtime makes no Backend request.

### Accept the replacement

POST /product-runs/{runGroupId}/authorization/reauthorize:

```json
{
  "requestId": "99999999-9999-4999-8999-999999999999",
  "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
  "authorization": {
    "lease": "<Backend data.authorization.lease>",
    "keyEnvelope": {
      "releaseId": "22222222-2222-4222-8222-222222222222",
      "algorithm": "RSA-OAEP-SHA256",
      "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
      "runtimeKeyThumbprint": "<fresh prepared thumbprint>",
      "encryptedKey": "<Backend encryptedKey>"
    },
    "serverTime": "<Backend UTC serverTime with milliseconds>"
  }
}
```

Use a fixed local mutation UUID distinct from preparation; Backend's request ID
is independent and is not sent here. Forward the inner authorization unchanged,
without the Backend data/statusCode wrapper. Nested envelope fields/types/encoding
follow J7; serverTime is validated diagnostic data, never authority to change time.

Success is always **200 bare ProductSnapshot**: cursor, product, authorization,
runGroup and deviceExecutions, as in J11/J13. It can show PAUSED, RUNNING or a
terminal outcome that won concurrently. 200 is not a promise that an explicitly
user-paused run resumed. Do not add key material, node IDs or a validation report.

The acceptance header must match this new preparation's normalized root. Different
root before acceptance is 400; changed root under a retained mutation ID is 409.
The root can differ from original admission if fresh preparation verifies the
same package. Original provenance.RootHash remains the original admission-replay
identity; the new mutation fingerprint separately binds its preparation root.

## 3. Resolve an eligible live target

Replace nil in cmd/agent/product.go with a small productsession.ReauthorizationSource
adapter in the existing productrun package. It reads ProductAuthorizationState,
then asks the lifecycle owner to validate that saved state against its current
parked group and return execution/family/package/IR hash and stable Revision.
Do not make the owner read SQLite under its mutex or inject productrun.Service
into sessions: that would introduce a dependency cycle. The adapter depends on
the existing repository/owner only, not on sessions or the facade constructor.

Preparation and fresh acceptance require:

- The same current ProductGroup and process owner; group is durably PAUSED and
  authorization is coherently EXPIRED in the controller and J13 projection.
- Old graph/runner released, unfinished members present, original epoch joined
  (or never started), no pending control, cancellation, failure or shutdown.
- Existing continuations have confirmed boundaries; no begun-but-unfinished
  attempt. Completed/failed/cancelled device members remain terminal.
- Same Product/Release/version/package hash and original decrypted IR hash.
  A newer installed Release, changed schema or repacked ZIP is not a substitute.
- Fresh pending session/key, correct purpose/group/family and unchanged live
  target revision. A terminal/restarted/Development/other-owner run cannot qualify.

An expiry settlement still in progress is not ready; return a safe state/busy
error and retry only after the public view is coherent. Do not run settlement or
wait for controls from Resolve. It is a read of trusted owner state, not a lock
held throughout package reading/RSA generation.

Derive current session/sequence/deadlines from the controller and stable package/IR
identity from the owner; do not compare against a stale initial-admission sequence.
Use the existing controller revision plus owner/session generation and grant
sequence, not another persisted version counter. A cancellation or accepted
rotation invalidates other pending targets. Registering this mutation must not
invalidate its own target: Resolve must still work during the owner's registered
mutation while the captured expired state is unchanged.

J5 rechecks the target before publishing/consuming material. Acceptance additionally
checks the captured target under the live owner before commit and installation;
a pending RSA key alone never proves execution ownership.

Capture controller and group snapshots without reversing existing lock order;
recheck the captured revision/fence at the owned mutation boundary. A saved-state
read that raced cancellation or another acceptance cannot establish a new target.

## 4. Retry identity and classification

Reuse the existing local mutation namespace shared with RENEW. No global request
registry across Backend, preparation and admission is added. After strict decode:

1. Read Product classification/provenance and the mutation receipt by request ID.
   Missing/Development is 404, never a Development projection.
2. For an existing receipt, match REAUTHORIZE, route group, new session and
   fingerprint. Compare receipt family/sequence/session with current provenance;
   changed or superseded identity is 409 IDEMPOTENCY_CONFLICT.
3. Return the current coherent snapshot for a matching receipt **before** looking
   up the consumed preparation, checking expiry, opening files or doing crypto.
   Settling durable/live state may return 503. Replay performs no install,
   resume, timer reset, receipt write or extra event.
4. Without a receipt, require the eligible live expired target and pending session,
   then execute section 5. Never reinterpret missing material as a new prepare.

Fingerprint a deterministic encoding of operation, route group, new session,
normalized preparation root hash, SHA-256 of exact compact lease bytes and SHA-256
of the decoded fixed-field envelope representation. Do not hash raw JSON order/
spacing or serverTime, and persist only the digest. Reuse J7 parsing for canonical
envelope field/encoding validation; expose a narrow public-envelope parser if needed.

**Local retries retain the exact envelope.** A Backend replay may freshly OAEP-wrap
the same key; forwarding that changed ciphertext under an already-used local ID
is a changed local payload and conflicts. Retry the retained original body or
reconcile safe reads; Backend replay and local mutation replay are different.
A fresh local ID cannot reinstall an already-consumed session or current grant.

Like J12, a matching current saved receipt may return later EXPIRED/ENDED or
INTERRUPTED history after stop/restart. It is read-only acknowledgement, never
restored permission. Superseded receipts conflict; history requires no old key
or currently available package. No J6 fresh verification is performed on replay.

## 5. Owned verify → load → commit → install

Use one mutation slot shared with renewal, registered in ProductGroup.controls
under its owner lock before cleanup can join it. Duplicate/in-progress fresh work
returns bounded RUNTIME_BUSY; Cancel/owner loss must still fence it. Do not hold
p.mu during crypto/filesystem/SQLite I/O, or call controls.Wait from an operation
already registered in that WaitGroup.

| Stage | Required implementation |
| --- | --- |
| Capture | Resolve saved replay first; register live operation; capture exact old grant/fence, target revision, immutable identity and joined nonterminal continuations |
| Verify | Lookup matching J5 binding; J6 REAUTHORIZE with Current from the same configured Verifier and Expected from the new binding; require same family/user/entitlement/package, higher sequence, fresh session/thumbprint and advancing times |
| Consume/open | Check route/root/preparation-ID distinction; consume once, close material on every path; J7 opens the fresh envelope only inside its scoped content-key callback |
| Load/build | J8 validates captured package plus copies of retained nonterminal inputs; verify original IR hash; build one runner using existing dependencies, without new admission/device preflight/IDs |
| Commit | Under checkpointMu, recheck owner/fence/revision, paused EXPIRED provenance and candidate validity; atomically rotate metadata, insert receipt and append ACTIVE event |
| Install | Still serialized, transfer candidate graph/runner and verified grant to the same owner; update its provenance/controller, clear expiring, keep userPause and hold until normal safe resume |
| Wake/result | Signal existing owner/authorization loops; release only the expiry hold when next-attempt budgets permit; return current coherent ProductSnapshot |

Keep the same authorization Controller and monitor. Add an opaque reauthorization
candidate/fence similar to Renewal; do not reconstruct an active controller using
New and reset its clock/revision. Install new RuntimeSessionID, sequence/deadlines,
ACTIVE state and a revision change under its mutex. Existing owner generation
checks remain consistent; higher sequence/revision fence old callbacks. No second
monitor or old park-channel reopening is allowed.

Bound work by caller cancellation, live owner and **new** grant expiry; an already
expired old deadline cannot bound reauthorization work. After confirmed commit,
finish installation using existing bounded owner cleanup context, independent of
HTTP disconnect. It must still honour owner stop and the candidate deadline.

| Failure/race | Exact disposition |
| --- | --- |
| Before commit | Close candidate/material/input copies; retain original expired parked state and all continuation values. Consumed/invalidated preparation requires a fresh explicit intent. |
| Known commit rollback | No new provenance/receipt/event and no dispatch; original run stays parked. |
| Commit unknown / contradictory acknowledgement | One bounded receipt + provenance readback. Exact committed target permits finalization; otherwise invoke existing fatal lifecycle fence. No compensating write or another admission. |
| Request disconnect after commit | Finalize once through owner lifetime; later same-ID replay acknowledges it. |
| Cancel/owner stop wins | Never install runnable authority; discard candidate and settle existing terminal cleanup. If commit won first, retain receipt/history and let terminal projection use the new stored binding. |
| Committed candidate expires or cannot install safely | No dispatch; existing bounded fatal-stop/recovery path, not an assumed success or restored old graph. |
| Old expiry/publication callback completes late | Treat proven old-sequence supersession as benign; it cannot overwrite new session/projection, unload new definition or end the replacement authority. |

During commit/install, J13 reads must keep returning transient 503 for incoherence.
Atomic ACTIVE event acknowledges accepted authorization, not that workers resumed.
Checkpoint serialization must cover commit through RAM installation so an old
publisher cannot act on the commit gap. Review session-changing supersession in
publication acknowledgement checks; do not weaken arbitrary integrity checks.

## 6. What survives, and what is reloaded

| Resource | J14 behavior |
| --- | --- |
| Group/device IDs, serials, terminal flags | Preserve original order/identity; never reselect or create devices, never resume terminal members |
| Continuation inputs and Flow/Global store | Preserve existing objects in RAM; scope remains the original execution |
| Confirmed output map and visit/attempt counters | Preserve; normal next-visit invalidation still occurs only at confirmed begin |
| Next node / previous attempt evidence / retry number | Resume confirmed position; no entry-node fallback, retry reset or repeated completed action |
| RetryDue / PostDelayDue | Preserve absolute deadlines: elapsed pause/expiry time counts; wait only remaining time, not the original full duration |
| Old in-flight handler | Must already be joined/settled; never resurrect a cancelled ADB call, query poll or unconfirmed attempt |
| Definition/runner and fresh key material | Reload same IR, build one runner; release candidate on failure, remove temporary plaintext/key material after scoped use |

ReleaseDefinition clears old Loaded inputs and request.WorkflowInputs, but
Continuation.Initialize already copied typed inputs independently. Read those
copies only after epoch join. Deep-copy/serialize nonterminal members for J8
validation in original device order; do not require already-terminal input maps.
Discard J8's additional validated input copies rather than overwriting existing
continuations. Keep original states/store; never call PrepareProduct, Admit,
DispatchProduct or fresh identity preparation for recovery.

Add a narrow checked-runner factory on existing runadmission.Service to reuse
its runner.Dependencies without PrepareChecked's new admission/preflight work.
Check every unfinished next node exists; missing/inconsistent boundary is a
fatal contract failure, not permission to restart at entry. Clear all temporary
input copies and close Loaded on rejected/abandoned candidates.

After install, expiring must be false even if userPause stays true so ordinary
Resume can work. Existing resumeAuthorization checks budgets and commits
ResumeGroup before exposing a fresh epoch. If user Pause remains, keep PAUSED.
If authorization budget still fails, keep held and publish REQUIRED normally;
do not shorten timeout or silently dispatch. Disconnected devices follow existing
per-device failure isolation; recovery does not add an all-device preflight gate.

## 7. SQLite, events and cost

No schema change: product_authorization_mutations already admits REAUTHORIZE.
Add a focused reauthorization commit entry point beside CommitProductRenewal;
share transaction helpers and the existing change/ack shape, not a bulk rename
or a generic persistence framework.

Inside one write transaction, require Product kind, PAUSED group, explicit EXPIRED
authorization and matching expected provenance. ProductProvenance.Equal ignores
authorization state/reason: compare those explicitly. Rotate runtime_session_id,
sequence/deadlines and ACTIVE/empty reason; insert REAUTHORIZE receipt; append
one J13 AUTHORIZATION_STATE_CHANGED. Preserve package/IR/admission RootHash/family.
No SQL update of group/device progress occurs in this transaction.

Subsequent ResumeGroup independently validates exact member boundaries and commits
its existing state events before dispatch. No new event kind or SSE endpoint:
existing Product stream carries safe seven-field authorization and status/messages.
Development SSE remains suppressed. Identical replay adds nothing to the journal.

One operation owns at most one candidate graph/runner and bounded input copies;
old definition is already absent. Reuse J5 capacities, package/IR/input budgets
and CheckpointTimeout. No new device ceiling, per-node timer/query, history scan,
plaintext persistence, background polling or per-visit receipt write. Existing
receipt retention and event/detail/artifact policies remain unchanged.

## 8. Source mapping and implementation sequence

Paths are relative to a2matex-runtime. New focused files stay in existing packages.

| Location | Change |
| --- | --- |
| internal/services/executionlifecycle/product_reauthorization.go; product.go / product_owner.go / product_control.go | Resolve live target against supplied saved state; register mutation, preserve parked state, adopt candidate and coordinate Cancel/Resume/cleanup |
| internal/services/productauthorization/reauthorization.go; gate.go / expiry.go / publication.go | Prepare/check/install verified replacement on same controller; wake existing monitor and fence old sequence/session callbacks |
| internal/services/productrun/reauthorization.go | Session-source adapter over repository/owner without facade/session cycle; strict request/fingerprint, receipt-first replay, J5/J6/J7/J8 composition and safe snapshot |
| internal/api/productruns/{decode,handler}.go; internal/api/router.go | Exact body/envelope/root decoding, service port and route; existing auth/no-store/error mapping |
| internal/services/productsession | Reuse target/pending replay/consume; verify live source integration without another session store |
| internal/services/runadmission/checked.go | Extract/reuse checked runner construction without new identities or preflight |
| internal/execution/product.go; internal/repositories/product_renewal.go | Reauthorization change/commit port and atomic safe provenance/receipt/event write; preserve renewal behavior |
| internal/validation/keyenvelope/envelope.go | Reuse strict envelope parser for normalized fingerprint; no new crypto protocol |
| cmd/agent/product.go / wire.go | Construct the source adapter from repository/owner and pass it into sessions; regenerate Wire only when implementing, never edit generated output manually |
| Existing owner/controller/session/API/repository tests and fixture folders | Focused additions; import unchanged Backend reauthorization vectors, with manifest/digest checks |

Review code in three checkpoints within J14: target/session and opaque candidate;
receipt/commit/install owner handoff; HTTP/wiring plus acceptance/guide updates.
Do not expose acceptance before the owned transition is wired and verified.

## 9. Acceptance and manual observations

Agree focused test additions before implementation. Reuse existing fixtures and
controlled clocks/handlers; four acceptance groups cover the actual boundaries:

| Group | Required evidence |
| --- | --- |
| Protocol/API | Strict preparation/acceptance/auth/header/body cases; actual Backend vectors through J6/J7 under one configured verifier and controlled expiry clock; same family/fresh binding; wrong package/key/IR denied; correct safe 200 |
| Persistence/replay | Atomic receipt/provenance/ACTIVE event, rollback and commit-unknown readback; consumed-session replay before crypto; no extra events/writes; changed envelope/root/route/operation and superseded receipts conflict; restart replay is history only |
| Continuation/control | Two-device controlled encrypted workflow across two expiry/reauthorization cycles; loop visits, variable/output/input preservation, retry/post-delay absolute timing, terminal-peer isolation and explicit user Pause; persistent dispatch journal proves no completed action repeats |
| Races/owner lifecycle | Duplicate and competing submissions, expiry-publication overlap, HTTP disconnect, Cancel/shutdown before/after commit, lease expiring during installation and stale callbacks; joined cleanup, one controller/monitor and bounded candidate memory |

Backend fixtures contain signed grants/envelopes, not an encrypted runnable package.
Use them for actual J6/J7 compatibility. Use existing J11/J13 encrypted-package
helpers for loader/engine composition; real Backend-built package acceptance
remains J15. The known protected-loop begin/dispatch boundary issue remains a
named release gate unless separately fixed and verified; do not relax dispatch
or timeout rules to make acceptance pass.

Manual flow after implementation: run a real short-lease Product, let it reach
coherent PAUSED + EXPIRED, prepare fresh REAUTHORIZE, call Backend, then submit
the local acceptance. Observe the same group/device IDs, new public session/
sequence/deadlines, one ACTIVE event, and normal continuation/status/messages.
Repeat while user-paused: authorization updates but execution stays PAUSED until
explicit Resume. Replay lost responses without another key opening or action.

For negative checks use copied requests/fresh isolated expired groups: changed
envelope under the same local ID, wrong root/purpose/family, tampered package,
Cancel during loading and child replacement. Assert no new run, no private
material in SQLite/SSE/logs and no old-run resume after process restart.
Windows acceptance must use native Windows; cross-build is separate evidence.

Production build/vet, focused/race checks, existing J11–J13/control/loop regressions
and Windows cross-builds are implementation checks, not evidence claimed here.
After verification update the existing Launcher API guide/manual material with
actual supported requests; do not announce J14 support before code is delivered.
Launcher consumes events from its retained processed cursor, not the later
reauthorization response cursor, so immediate continuation messages are not lost.

## 10. Errors and readiness review

| Result | Required mapping |
| --- | --- |
| 400 / 401 / 413 | Existing invalid request/header/body, local authentication or size errors |
| 404 RESOURCE_NOT_FOUND | Missing/Development target; preserve Product disclosure boundary |
| 409 IDEMPOTENCY_CONFLICT | Changed retained mutation, wrong receipt operation/route or superseded binding |
| 409 RUNTIME_BUSY | Another owned mutation or unsettled expiry/control boundary |
| 409 AUTHORIZATION_SESSION_UNAVAILABLE | Expired/consumed/wrong-purpose/changed-target preparation, unless saved replay already applies |
| 409 INVALID_EXECUTION_STATE | Fresh request for unexpired, terminal or lost-owner run; ordinary Resume cannot revive expiry |
| 422 AUTHORIZATION_INVALID / VALIDATION_FAILED | Rejected signed grant/envelope versus invalid package/IR; no private report |
| 503 INTERNAL_ERROR / 500 PERSISTENCE_FAILED | Transient projection/owned publication or persistence/integrity failure, per existing Product mapping; uncertain writes are not assumed absent |

Log safe operation/reason, execution/request/family/sequence and duration; omit
paths, tokens, envelope, graph, inputs, variables and selector values. Reuse
constants/errors and contextual boundaries; no generic trace dump.

Self-review resolves: receipt-before-session ordering, RootHash versus fresh
preparation root, exact local envelope identity versus Backend OAEP replay,
safe cloned-input reuse, no self-WaitGroup deadlock, explicit EXPIRED SQL guard,
old callback fencing and preservation of user Pause. No new schema, state-reset
policy or restart recovery is implied. Implementation evidence follows; live acceptance remains pending.

## Implementation evidence — 2026-12-07

- Live target adapter is wired into J5; the new local reauthorize route composes
  J6/J7/J8 and reattaches the same owner/controller. Existing receipt schema is reused.
- Focused checks cover strict API/error mapping; actual Backend J6/J7 fixture
  verification/opening; controller revision/session/expiry fences; atomic SQLite
  metadata/receipt/event rollback; and replay without pending keys/files.
- Controlled encrypted two-device loop crosses two expiry/reload cycles. Inputs,
  Flow/Global variables, committed outputs, visit identity and absolute post-delay
  survive. Separate checks cover retry deadlines, a terminal peer, user Pause,
  concurrent pending-key ownership, disconnect, Cancel/owner stop, unknown commits
  and candidate expiry during installation. Focused race checks pass.
- Linux build, vet and Windows cross-build are recorded separately from native
  Windows execution. No business database, real Android device or Backend call
  was used. Updated Launcher instructions are in the existing integration guides.
- Broad regressions are not wholly green: `j1-valid.a2m` is absent from the checkout,
  blocking standalone package/session tests. The existing protected-loop
  begin/dispatch failure and concurrent-START teardown cancellation also reproduce
  in an untouched HEAD snapshot; neither is silently accepted or fixed by J14.
  Carry these gates into J15 and distinguish controlled acceptance from rollout.
