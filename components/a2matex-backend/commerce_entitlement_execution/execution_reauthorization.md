# Execution authorization — Fresh-session reauthorization

## Overview

Allow the customer to recover permission for the **same expired execution**.
Launcher supplies a fresh Runtime session/public key; Backend rechecks access,
advances the existing lease family and returns a signed lease plus a new key
envelope. It does not create another execution or resume Android actions.

```mermaid
sequenceDiagram
    participant L as Launcher
    participant R as Runtime
    participant B as Backend authorization module
    participant D as Existing PostgreSQL tables
    L->>R: Prepare fresh session for the expired live run
    R-->>L: Same execution and package, fresh session and public key
    Note over L,R: Fresh preparation and local acceptance are Runtime J14 work
    L->>B: POST authorization with purpose REAUTHORIZE
    B->>D: Check expired family and access, reserve request
    B->>B: Sign advancing lease and wrap Release key outside transactions
    B->>D: Recheck and atomically update family plus receipt
    alt Denied, stale base or crypto failure
        B-->>L: Safe error, no new authorization published
    else Commit succeeds
        B-->>L: 201 lease and envelope, or 200 identical current replay
        L->>R: Submit replacement authorization
        Note over L,R: J14 verifies live owner and continues without repeating completed actions
    end
```

**Status — 2026-12-07:** Backend implemented and verified with focused HTTP/crypto/
disposable PostgreSQL tests and existing regressions. START/renewal and Runtime
support through J13 remain available. Fresh Runtime preparation/acceptance is J14;
live Launcher/device continuation is not claimed by this Backend delivery.

Read this file for the new delivery. Reuse the [existing persistence rules](execution_authorization.md#3-persistence-contract),
[key-envelope implementation](execution_authorization.md#93-release-key-access-and-rsa-envelope-construction)
and [shared production contract](../../a2matex-runtime/j_protected_execution/j1_production_contracts.md#52-issue-initial-or-fresh-session-authorization).
The same tables, endpoint, signing configuration and key-envelope protocol remain.

## 1. Scope and ownership

| Backend delivers here | Owned elsewhere |
| --- | --- |
| Strict REAUTHORIZE request on the existing endpoint | Runtime J14: prepare a fresh session for a safely parked live group |
| Exact-family ownership/expiry/access checks | Runtime J14: decrypt/reload and preserve RAM variables, inputs, outputs and continuations |
| Advancing grant and envelope bound to the new key | Launcher: transport authorization and present explicit recovery UI |
| Atomic publication, committed replay and focused fixtures | Runtime: reject ended/lost-owner/restarted groups; no old-run recovery after process restart |

Renewal extends an **unexpired** family without changing session/key or returning
an envelope. Reauthorization replaces an **expired** family's session/key and
returns an envelope. Neither operation creates another family for the execution.
Backend has no callback proving a Runtime is parked; it checks durable permission
and leaves live execution safety to J14. Do not add cloud execution status/device
limits or claim that Backend success means the workflow resumed.

## 2. API contract

Reuse POST /execution-authorizations under configured API_PREFIX, its Backend
Bearer authentication, route permission, 32 KiB JSON transport and no-store headers.
Do not create another route/module/permission or send the local Runtime token.

```json
{
  "requestId": "88888888-8888-4888-8888-888888888888",
  "purpose": "REAUTHORIZE",
  "executionId": "55555555-5555-4555-8555-555555555555",
  "productId": "11111111-1111-4111-8111-111111111111",
  "releaseId": "22222222-2222-4222-8222-222222222222",
  "packageHash": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
  "runtimePublicKey": "<fresh canonical standard Base64 SPKI DER>",
  "runtimeKeyThumbprint": "<SHA-256 of that DER, lowercase 64-character hex>",
  "previousLeaseFamilyId": "77777777-7777-4777-8777-777777777777"
}
```

| Field | Rule |
| --- | --- |
| requestId | Fresh lowercase UUID v4 per operation; retain it and exact body on uncertain response |
| purpose / previousLeaseFamilyId | REAUTHORIZE and existing family UUID; START still requires explicit null |
| executionId / package fields | Existing execution and exact installed Product/Release/hash, not cloud latest |
| runtimeSessionId | Fresh UUID v4, different from the current family's session |
| runtimePublicKey / thumbprint | Fresh RSA-3072, exponent 65537, validated by existing signer; thumbprint must also differ from current family |
| userId | Trusted authenticated context only; never a body-selected identity |

Keep strict discriminated START/REAUTHORIZE schemas; do not make fields optional
across both cases. Reject RENEW here; its existing nested route is unchanged.
Reject extra fields such as directory/packageRef, launcherVersion, device/input
lists, currentLeaseId/sequence, key material or claimed userId. Preserve existing
START transport/query behavior; no new query-based selection is introduced.

Return the existing START output shape, wrapped once by the global interceptor:

```json
{
  "data": {
    "requestId": "88888888-8888-4888-8888-888888888888",
    "executionId": "55555555-5555-4555-8555-555555555555",
    "authorization": {
      "lease": "<compact signed lease>",
      "keyEnvelope": {
        "releaseId": "22222222-2222-4222-8222-222222222222",
        "algorithm": "RSA-OAEP-SHA256",
        "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
        "runtimeKeyThumbprint": "<same new thumbprint>",
        "encryptedKey": "<canonical Base64, 384 ciphertext bytes>"
      },
      "serverTime": "<UTC timestamp with milliseconds>"
    }
  },
  "statusCode": 201
}
```

201 means a new Backend grant committed; 200 means identical current replay.
Actual HTTP status and statusCode must agree. No replayed flag, family row, extra
sequence/leaseId fields or plaintext key is added to the response. Metadata for
renewal remains inside the signed lease.

## 3. Existing database: update, do not insert a family

No migration, Prisma regeneration or new dependency is required. The applied
ExecutionAuthorizationOperation already contains REAUTHORIZE.

| Record | Required update |
| --- | --- |
| ExecutionLease stable fields | Preserve id, executionId, userId, entitlementId, productId, productReleaseId, packageHash, createdAt and deletedAt |
| Current grant fields | New currentLeaseId; sequence = checked base + 1; active signingKeyId; fresh issuedAt/refreshAfter/expiresAt; updatedAt |
| Session/key fields | Replace runtimeSessionId and runtimeKeyThumbprint with the validated fresh values in that same atomic update |
| ExecutionAuthorizationRequest | Existing RESERVED → COMMITTED row, operation REAUTHORIZE; bind to the published family/currentLeaseId |
| Other storage | No lease/envelope/public/private/content-key blobs, workflow, device inputs or execution-state records |

Reuse reservation 60s, receipt retention through grant expiry + 300s, owner
fencing and existing bounded cleanup. Replay extends neither lifetime nor
retention. Families remain durable; receipt cleanup never deletes them.

## 4. Decision rules and time boundaries

Resolve owned family by previousLeaseFamilyId; under locks verify its executionId
and requested package. Missing/foreign/soft-deleted family is a conflict, never a
reason to insert one. Check these rules in preparation **and final commit**:

1. Existing SharedUserRepository and entitlement policy approve the user now.
   Product/Release checks reuse the issuer: ARCHIVED retains access, suspended/
   deleted Product or disabled/unpublished/mismatched Release does not.
2. Family user/entitlement/Product/Release/hash are unchanged. A different active
   entitlement is not transferred into the family; require a new execution instead.
   An eligible older installed Release remains valid without forcing an update.
3. For a fresh decision, current family expiresAt <= authoritative database time.
   Equality is expired. RefreshAfter or Runtime's early attempt-budget hold is
   insufficient: use renewal while Backend's current grant is unexpired.
4. Fresh session **and** key thumbprint differ from the expired current binding.
   A new request ID alone is not key rotation. Both values are checked against
   the locked family, not a cached discovery result.
5. Sequence has room to advance and the exact checked base grant still owns the
   family. Reject changed ownership, package or intervening family advancement.

Do not apply rules 3–4 to a matching COMMITTED replay: that successful operation
already installed the requested new session and an unexpired grant.

Reuse grantTime/access-cap calculations and existing time constants. Sample
PostgreSQL clock_timestamp() after locks. Claims use integer Unix seconds:
issuedAt = notBefore and issuedAt < refreshAfter < expiresAt. At final commit,
floor(expiresAt / 1000) - floor(databaseNow / 1000) must be at least two, using
stored Date values; expiry must stay inside the current entitlement cap.
Require issuedAt >= base.issuedAt and both new deadlines strictly greater than
the expired base deadlines. Never recompute claims after signing.

Example: old sequence 4 expires at 12:30:00. At 12:29:59 fresh reauthorization
conflicts; at 12:30:00 an eligible fresh session may obtain sequence 5. If access
itself ended, signing is denied until the same entitlement becomes eligible
again. Runtime may still need to finish its expiry boundary before J14 accepts.

## 5. Reuse the two-transaction pipeline

Keep the outer orchestration outside any transaction; reject ambient transactions
as today. Reuse lock order Product → exact Release → Entitlement → family → receipt.
Keep crypto/key opening and any external work outside row locks.

| Stage | Concrete behavior |
| --- | --- |
| Parse/discover | Validate closed request, canonical fingerprint and retained receipt operation/body first; validate fresh public key; use existing owned-family lookup for discovery only |
| Transaction 1 | Recheck current resources/access and locked family; resolve COMMITTED replay first, otherwise enforce fresh-decision rules and reserve/reclaim receipt with owner token |
| Candidate in RAM | Copy stable family identity, capture full base grant/binding, assign one new lease ID/sequence/times/signing key and requested new session/key |
| Outside transactions | Sign fixed candidate; use existing KeyService.withKey and signer.encryptContentKey to wrap the exact Release key to the validated new public key |
| Transaction 2 | Recheck eligibility/entitlement and wrapped-key snapshot, locked exact base, time/cap, receipt fingerprint/owner/deadline; conditionally advance family and commit receipt atomically |
| Response | Return prebuilt authorization only after confirmed commit; map replay to 200 |

The conditional family write must test the captured currentLeaseId/sequence and
old session/thumbprint, plus existing family/ownership guards. It must persist
the **new** session/thumbprint with the grant. Existing advanceFamily now
writes session/key and grant/timing fields together; RENEW must still write
its unchanged session/key values and retain existing behavior.

Final wrapped-key comparison uses the same algorithm/wrappedKey/contentKeyNonce
snapshot checks as START. Any family or receipt failure rolls back both writes.
Do not persist candidate claims/public key/envelope between transactions.

A late candidate cannot use a newly discovered base and increment it again.
Another renewal/reauthorization advancing the family makes that candidate lose.
If old renewal arrives after session rotation, its old session/base conflicts.
Request completion order, not an application mutex, must be safe across instances.

Reuse owner-fenced cleanup: it may release only a still-RESERVED receipt belonging
to this exact attempt, never a COMMITTED receipt or family. On uncertain commit,
do not compensate/delete a possibly committed decision; same-ID retry resolves
it. A failed cleanup leaves a reclaimable reservation, not extra authority.

## 6. Fingerprint, replay and conflicts

Use SHA-256 of canonical validated REAUTHORIZE body, including purpose, existing
family and new key/session. Keep START's current body fingerprint unchanged and
RENEW's route-bound fingerprint unchanged. All operations share userId/requestId;
a retained ID reused across purpose/body/family conflicts.

A COMMITTED replay requires the same user/operation/fingerprint, owned exact
execution/family/package, same entitlement, requested new session/thumbprint,
and receipt.leaseId == family.currentLeaseId. Current access and unexpired grant
must still pass. Superseded, deleted or expired receipts/grants do not recover
historical authority. Missing replay signing key is unavailable, not key rotation.

Reconstruct the stored claims/header and sign with stored signingKeyId; rebuild
the envelope using the identical request public key. Final short locked recheck
must confirm identical current claims/signing key, receipt, key snapshot and access.
Return the same compact lease, grant ID, sequence and deadlines. OAEP randomness
and diagnostic serverTime may differ. No replay writes or retention refresh.

| Race / retry | Required result |
| --- | --- |
| Same retained request/body concurrently | One publication; peer gets bounded in-progress 503 or exact 200 replay |
| Different request IDs competing for same expired base | At most one advances that base; loser conflicts, never sequence + 2 using the winner's unexpired grant |
| Grant changes during signing/wrapping or replay | Candidate/replay conflicts; no response for a superseded binding |
| Role/access/Release/key changes during crypto | Final recheck denies/fails; no partial family/receipt publication |
| Response lost after commit | Same body/ID returns current replay; no second family or sequence increment |
| Old START/renewal/reauthorization receipt after rotation | 409 superseded; cannot restore the previous session |
| Reservation expires/is reclaimed | Old owner cannot publish or release replacement owner's work |

After receipt retention, replay is not guaranteed. A fresh request still needs
an expired family and a fresh binding. Without storing historical sessions/keys,
Backend compares freshness to the **current** binding only; J14 additionally
requires an actual pending session of the same live owner.

## 7. Errors, logging and cost

Reuse existing exceptions, wrapper and no-store transport; never return Runtime
error DTOs or leak raw SQL/crypto errors.

| Status / existing error | Meaning |
| --- | --- |
| 400 / 413 / 422 | Existing malformed JSON, >32 KiB or strict field/key validation failures |
| 401 / 403 permission guard | Existing authentication/route access denied |
| 403 Error.ExecutionAuthorizationDenied | Current user/entitlement denied or entitlement replacement |
| 404 Error.ProductPackageUnavailable | Exact Release/hash unavailable, disabled or ineligible |
| 409 Error.AuthorizationRequestConflict | Missing/foreign/deleted family, mismatched identity, unexpired base, reused session/key, stale/superseded request, or sequence overflow |
| 409 Error.ExecutionAuthorizationExpired | Candidate/replayed grant expired, insufficient or nonadvancing lifetime/access cap |
| 503 Error.ExecutionAuthorizationUnavailable | Disabled/missing signer/key, busy/lost reservation, key/DB/crypto or uncertain publication failure |

Log safe operation, fixed reason, request/execution/family IDs, sequence and duration
using existing failure handling. Distinguish validation, base-not-expired, binding
reuse, signing/wrapping, commit and owner loss. Never log body/public-key blobs,
leases, envelopes, Release keys or inputs. Put any new reason/value constants in
the existing constants file; do not scatter magic numbers.

Cost is per authorization request: indexed discovery, two short transactions,
one signature and one scoped envelope operation. No DB-per-node/device work,
ZIP/R2 fetch, polling lock loop, new timer/cron/cache, automatic retry daemon or
generic idempotency framework. Existing cleanup remains unchanged.

## 8. Source changes and focused verification

Paths are relative to a2matex-be; reuse existing module files.

| Source | Intended change |
| --- | --- |
| src/routes/execution-authorization/execution-authorization.model.ts | Add strict ReauthorizationRequest and public discriminated union; retain START-only internal schema/type and existing response/envelope/claim schemas |
| execution-authorization.dto.ts / controller.ts in that folder | Point public input DTO at union, explicitly dispatch START vs REAUTHORIZE to existing service; preserve projection/status/auth/parser/OpenAPI behavior |
| execution-authorization.service.ts | Add cohesive reauthorize use case with focused prepare/commit helpers; reuse eligibility, grantTime, replay, failure and KeyService pipeline; keep issueInitial START-only |
| execution-authorization.repo.ts | Extend existing guarded advanceFamily to rotate session/key; reuse discovery/locks/receipt reserve/reclaim/commit/release |
| execution-authorization.signer.ts | Reuse validation/signing/encryption; narrow validateRuntimeKey parameter to its two consumed key fields rather than requiring a START-specific type |
| Existing constants/module/permissions/Prisma | Reuse; no new provider, route, migration, secret or dependency |
| Existing module test suites / public fixture directory | Extend focused controller/envelope/PostgreSQL coverage and add reauthorization handoff material |

Agree test additions before implementation under Backend instructions. Four
acceptance groups are sufficient; use existing suites/disposable databases:

| Group | Required assertions |
| --- | --- |
| API and policy | Actual 201/200 wrapper/no-store, strict union/auth/body limits; expiry equality; ownership/package/entitlement rules; both key/session must change; existing START/RENEW regressions |
| Crypto and persistence | Real Ed25519 and RSA opening with new fixture key; old key cannot open new envelope; one family, sequence +1, correct changed/stable fields and cleanup |
| Replay and races | Byte-identical lease replay with unchanged row/retention; one winner per expired base; late owner/signing/access/key changes; atomic rollback and uncertain commit recovery |
| Consumer handoff | Backend-generated valid/replay/old-binding/superseded examples verify through existing Runtime verifier/opener with controlled clocks; no live J14 continuation claim |

Deliver public test-only manifest/protocol-vectors/README under
test/fixtures/execution-authorization/reauthorization, following existing v3/
renewal conventions. Include expired-base and replacement bindings, verification
public keys, controlled server time, lease/envelope, expected outcome and
test-only key material needed by the existing crypto harness. No real keys,
customer data or permanently live tokens; policy denials belong in Backend tests,
not fabricated Backend-issued invalid authorizations.

## 9. Manual acceptance and J14 handoff

In an isolated test environment, enable existing signer/auth/permission setup and
use an eligible installed Release plus actual persisted family. Do not expire
rows manually in business data: use a short test lease and wait for its deadline.
Until J14 exists, use the implementation's clearly labelled Backend-only fresh-key
fixture; a START Runtime preparation does not prove live REAUTHORIZE support.

1. Save START family/execution/session/sequence and expiry. Reauthorize before
   expiry: 409, original family untouched.
2. After expiry send fresh request/key/session for that same family/package:
   201, same family/execution, one higher sequence and rotated binding. Verify
   signature, exact claims and envelope opening with the fixture's new private key.
3. Replay identical body: 200, same lease/deadlines; no extra family/receipt or
   sequence/retention update. Do not compare randomized ciphertext for equality.
4. Use a changed body under that ID or a foreign family: 409 without publication.
   Test reused-key/new-session and reused-session/new-key separately against
   isolated expired bases, so an unexpired-base rejection cannot mask the binding
   check. A failed candidate must not change the family; only its own reservation
   may be reclaimed/released under the existing cleanup policy.
5. Deny current access or disable the Release in test setup: no new grant. Exercise
   two competing requests and transaction failures using focused controlled tests.

Record Backend build, safe IDs/statuses and before/after selected rows, not
credentials/leases/envelopes/private keys. Completion requires focused checks,
Backend build/lint and existing START/renewal regressions; record actual evidence
when implemented. This spec alone closes no test or deployment gate.

J14 may then prepare/consume the fresh Runtime session, verify the advancing
same-family replacement, reload the same package and preserve live state. Launcher
must retain exact retry identities and not issue a new run for recovery. Backend
can publish a replacement even if Runtime subsequently cancels/exits; no rollback
callback is added, and local acceptance must reject that ended/lost-owner run.

## 10. Implementation evidence — 2026-12-07

- Existing POST endpoint accepts a closed START/REAUTHORIZE union; START-only
  service parsing and ordinary renewal remain unchanged. The union uses a thin
  DTO factory and explicit ApiBody because TypeScript cannot extend a union-return
  constructor. OpenAPI generation is tested; the existing empty renewal query
  keeps its strict pipe without generating an invalid Swagger root parameter.
- Family CAS rotates session/key with the grant; receipt commit is in the same
  transaction. Tests cover expiry equality, both freshness checks, ownership/
  entitlement, replay, same/different-request races, rollback, lost acknowledgement,
  owner fencing and post-crypto access/key/base changes.
- Full Backend regression run: 29 files passed, 382 tests passed, 23 skipped;
  PostgreSQL was intentionally disabled for that run. Separate focused run with
  isolated PostgreSQL: 4 files passed, 57 tests passed, one opt-in generator skipped.
- Backend production build, lint and focused authorization source/test typechecking
  pass. Lint retains warnings in untouched files. Whole-project test typechecking reports five errors in untouched
  submission/workflow-validation/e2e tests; this is not a passing check.
- Backend-generated [J14 fixture handoff](../../../../a2matex-be/test/fixtures/execution-authorization/reauthorization/README.md)
  includes real signed replacement/replay/superseding grants and synthetic old/new
  Runtime keys. Node verifies the pinned digest, signatures and new-key opening.
  Actual Go/J14 consumption and live continuation remain downstream acceptance.
- No schema/dependency/deployment/business-database change; only a task-owned,
  disposable PostgreSQL database was used. Runtime and Launcher source untouched.

Endpoint/DTO, expiry/replay ordering, fresh-binding CAS and acceptance were reviewed
against this contract. Native/live customer integration and existing Phase J/T23
release gates remain open; Backend completion does not waive them.
