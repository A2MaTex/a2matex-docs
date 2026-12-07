# Execution Authorization Module Feature Spec

## Overview

**Status:** START, Backend renewal and fresh-session REAUTHORIZE are implemented. [Section 15](#15-backend-lease-renewal-implementation-contract) records renewal; the focused [reauthorization spec and evidence](execution_reauthorization.md#10-implementation-evidence--2026-12-07) records the new delivery. Runtime protected start, renewal acceptance (J12) and signals (J13) are implemented; Runtime J14/live continuation remain pending. Launcher integration has a separate [handoff](../../a2matex-runtime/integration/runtime_product_execution.md).
**Module group:** 04 — Commerce, Entitlement, and Execution.  
**Review:** START evidence remains dated 2026-11-27; renewal evidence 2026-11-28. Reauthorization implemented and verified on 2026-12-07 with HTTP/crypto/disposable PostgreSQL checks, production build/lint and Backend regressions. The two-table schema remains unchanged. Whole-project test typing has errors in untouched suites; live/native integration and permission deployment remain pending.
**Owner:** Backend. Runtime verifies grants locally; Launcher transports authorization responses.

Execution Authorization gives one authenticated customer temporary permission to execute one exact installed Product Release. Backend checks current access, binds the decision to the Runtime execution/session/public key and signs a short-lived lease. It does not execute workflows, inspect Android devices or receive a plaintext workflow.

The START issuer constructs the signed lease and encrypted Release content key
**inside the same issuance pipeline**, before final commit, and exposes one
complete START API.
It reuses KeyService and the applied two-table schema. This document now also
defines Backend renewal using the same module and tables.
The renewal path signs an advancing grant without opening the Release key.
Fresh-session reauthorization is implemented under its focused specification.
Runtime renewal submission and Product observation are implemented; actual
Launcher and live/native acceptance remain separately owned.

```mermaid
flowchart TD
    L[Launcher forwards prepared Runtime bindings] --> H[START API with existing Backend auth and permissions]
    H --> R[Transaction 1 checks access and reserves or resolves replay]
    R -->|Denied or conflict| X[Safe error without authorization]
    R --> K[Outside transactions sign lease and wrap Release key for Runtime]
    K -->|Crypto failure| X
    K --> C[Transaction 2 rechecks access time key snapshot and ownership]
    C -->|Rejected| X
    C --> O[Commit then return lease envelope and server time]
    O --> V[Implemented Runtime J6 to J11 verification loading and execution]
    V -.-> N[Implemented Backend renewal in section 15]
    N --> D[Implemented Runtime J12 acceptance and J13 signals]
    D --> F[Implemented Backend reauthorization]
    F -.-> P[Later Runtime J14 live acceptance]
```

### Reading and implementation order

1. Sections 1–4 define ownership, identities and persistence.
2. Section 5 defines migration preparation and the separate user-owned application gate.
3. Sections 6–9 define initial issuance, transaction boundaries, replay and signing.
4. Section 4.4 fixes the START HTTP delivery; sections 7.4 and 9.3 fix envelope
   placement and key ownership. These extend the existing issuer, not a second flow.
5. Sections 10–13 define errors, source mapping, staged acceptance and manual checks.
6. Section 14 records consumer ownership and deferred implementation.
7. [Section 15](#15-backend-lease-renewal-implementation-contract) defines the implemented Backend renewal delivery: exact API, unchanged schema, renewal timing, transaction/replay rules, source mapping and acceptance. Read it together with sections 3, 6–10; START evidence does not count as renewal acceptance.
8. [Fresh-session reauthorization](execution_reauthorization.md) is the focused
   implementation spec and evidence for the additive delivery. Earlier START-only exclusions are
   historical delivery boundaries; that spec defines the additive REAUTHORIZE
   change without duplicating the module design.

Shared wire authority: [Runtime production contracts](../../a2matex-runtime/j_protected_execution/j1_production_contracts.md#5-matching-backend-contracts). Database shape: [group 04 schema, section 5](../db_design/04_commerce_entitlement_execution.md#5-execution-lease). Product key ownership: [Key Service](../security/key_service.md). Business overview: [Production Execution Authorization v1](../../../specifications/production_execution_authorization_v1.md).

## 1. Delivery boundary and existing components

| Component | Existing behavior | Responsibility of the module |
| --- | --- | --- |
| SharedUserRepository | `hasActiveCustomer()` checks current User and active Customer role | Reuse it. Do not duplicate customer queries in the authorization repository |
| EntitlementService / EntitlementRepo | Existing checkUsage policy and lockForAuthorization expose checked access and its period | Reuse the implemented policy/lock method; do not create another eligibility validator |
| Product / ProductRelease | Exact immutable Release identity, package hash, publication and disable state | Read minimal eligible package metadata inside issuance admission and final recheck |
| KeyService | Existing global provider; withKey exposes a temporary scoped Release key and wipes it | Keep this service unchanged; step 15 uses it outside issuance transactions |
| TransactionService | Joins transaction context; repositories use `PrismaService.getClient()` | Reuse for short reservation/decision transactions |
| ExecutionLease / request receipts | Applied SQL-first schema and transaction-aware repositories | Reuse unchanged; no migration or response-ciphertext persistence |
| Ed25519 lease signing | Implemented provider/startup validation with canonical signed v2 fixtures | Preserve signing/replay; reuse validated RSA key for the envelope |
| Customer HTTP authorization | Protected START route implemented | Complete lease/envelope response; deployment permission assignment and real-customer acceptance remain pending; renewal implemented in section 15, reauthorization deferred |

No dependency addition is expected: Node `crypto` provides Ed25519 and public-key parsing; the Backend already depends on `canonicalize` for RFC 8785 serialization. Do not reuse login JWT signing configuration.

### Approved START API delivery boundary

| Delivered already | Add in step 15 | Keep deferred |
| --- | --- | --- |
| Applied schema, request receipts/ownership, START eligibility and lease signing, cleanup, signed v2 fixtures; Runtime J6 consumes all 22 cases. | Read the existing wrapped Release key, encrypt it for the validated Runtime RSA key before final commit, add strict HTTP DTO/controller/permission integration and manual acceptance instructions. | Backend RENEW/REAUTHORIZE behavior, Runtime J7–J14 composition, Launcher source, storage/download changes, cloud reporting or license/device ceilings. |

There is **no migration, Prisma regeneration, new npm dependency, new module or
new secret** in this delivery. KeyService is already globally provided/exported
by SharedModule and already validates MASTER_KEY at application initialization.
Do not create a KeyModule or another key repository. A permission seed/Customer
assignment is a separate deployment data operation requiring authorization.

## 2. Domain identities and invariants

| Identity | Source and meaning |
| --- | --- |
| `userId` | Authenticated caller context, never a body-selected customer |
| `requestId` | Caller-generated UUID v4 identifying one operation across retries |
| `executionId` | UUID v4 allocated by Runtime preparation; future Runtime RunGroup ID |
| `leaseFamilyId` | Backend-generated `ExecutionLease.id`; stable for the lifetime of that execution |
| `leaseId` | Backend-generated ID of one signed grant; stored as `currentLeaseId` |
| `runtimeSessionId` | UUID v4 from the prepared Runtime authorization session |
| `runtimeKeyThumbprint` | Lowercase 64-character SHA-256 of exact Runtime SPKI DER bytes |
| `productId`, `releaseId`, `packageHash` | Validated against the exact immutable Backend Release; not resolved to the newest Release |
| `sequence` | Initial value 1, later advances in the same family; maximum 2,147,483,647 |

One execution has one globally unique family. A different customer cannot claim an existing execution ID. A fresh START request ID cannot allocate another family for an already authorized execution, even when its old lease expired. The later REAUTHORIZE operation must use that family explicitly.

These are identity/concurrency rules, **not device licensing**. There is no device list, machine identifier, installation binding, maximum lease count, customer execution count or concurrent-device ceiling in issuance.

A Backend grant does not prove that Runtime started, paused or completed a workflow. Runtime remains responsible for local admission, live-owner checks and node dispatch. Offline revocation is bounded by the signed expiry, not instantaneous.

## 3. Persistence contract

### 3.1 ExecutionLease: one durable family

The SQL in the group database design is the migration target. Both entities extend the existing `src/entities/base.model.ts` **Base**, not BaseWithUserFields. Include `id`, `createdAt`, nullable `updatedAt` and nullable `deletedAt` in their SQL and entity schemas. Extending a Zod model does not create SQL columns. These fields do not introduce delete/restore endpoints.

| Fields beyond Base | Rules |
| --- | --- |
| `executionId` | Globally unique UUID; Runtime RunGroup identity, not a device execution ID |
| `entitlementId`, `userId`, `productId`, `productReleaseId` | Required foreign keys, NO ACTION; retain direct user/Product ownership reads and validate agreement with Entitlement and Release |
| `packageHash` | Exact validated lowercase hash of the installed Release artifact |
| `runtimeSessionId`, `runtimeKeyThumbprint` | Current session/public-key binding; unchanged by ordinary renewal |
| `currentLeaseId`, `sequence`, `signingKeyId` | Current grant ID, increasing version and signing-key identifier, updated atomically |
| `issuedAt`, `refreshAfter`, `expiresAt` | UTC timestamps representing integer Unix seconds |

`id` is the stable lease-family ID. There is no separate stored `notBefore`: reconstruct the signed claim as `notBefore = issuedAt`. Keep the existing wire field so Runtime verifies the same explicit time contract. The signing-key ID belongs only to the current family, not duplicated on request receipts.

No family `status`, eligibility JSON snapshot, `renewedAt`, completion or lease-specific revocation fields are required for Phase J. Expiry follows `expiresAt`; current User/Entitlement/Product/Release checks govern new grants and replay. Backend does not know local completion/cancellation and must not invent that state. Runtime rejects controls/reauthorization of terminal or lost-owner runs. Administrative family revocation/cloud reporting is deferred.

Initial issuance inserts the family only at final commit. An initial signing failure leaves no family. No expiry cron is needed. Family records remain business data; receipt cleanup never deletes a family or Runtime SQLite execution history. FKs do not cascade.

Direct `userId`/`productId` columns simplify ownership reads and claim construction, but never replace current Entitlement eligibility/period checks. An Entitlement's owner/Product identity is immutable. Signed `releaseId` maps to database `productReleaseId`.

### Soft-delete behavior

Keep `deletedAt` nullable and unused by current business operations. Family `executionId` and request `(userId, requestId)` uniqueness are unconditional, not filtered by deletedAt. A soft-deleted row cannot make an old execution/request identity available again. Do not restore/recreate such a family; reads/admission/replay deny it. A soft-deleted receipt cannot authorize replay or be replaced while retained. Cleanup may hard-delete retention-expired receipts, including soft-deleted ones, but never families. This avoids turning a compatibility column into a second authorization lifecycle.

### 3.2 ExecutionAuthorizationRequest: short-lived request receipt

Use one small feature-owned table, not a generic idempotency/jobs framework.

| Fields beyond Base | Meaning |
| --- | --- |
| `userId`, `requestId` | Unique together across START, RENEW and REAUTHORIZE |
| `operation`, `requestFingerprint` | Validated operation and SHA-256 of canonical normalized public request |
| `state` | RESERVED or COMMITTED |
| `ownerToken`, `reservedUntil` | Opaque attempt UUID/deadline; required only while RESERVED |
| `leaseFamilyId`, `leaseId` | Null while RESERVED; required at COMMITTED, identifying the exact published grant |
| `retainUntil` | Indexed deadline for bounded receipt cleanup |

Receipt leaseId is a comparison value, not an FK to mutable family.currentLeaseId: old receipts must survive a family advance long enough to return a conflict. The stable leaseFamilyId has the FK. No receipt `claimsSnapshot`, signing-key ID or base-grant columns are needed. On committed replay, its lease ID must still equal the linked family's current lease ID. Reconstruct all 15 claims and the header from that family, including derived notBefore and stored signing-key ID. A superseded receipt conflicts instead of reconstructing history, which is why no historical claim snapshot is needed.

No table stores compact signed leases, envelopes, plaintext Release keys, Runtime private keys, Runtime public-key blobs, login credentials, decrypted workflows, local directories or device inputs. An envelope retry uses the identical validated request public key whose fingerprint/thumbprint still matches the committed family. All grant/key-binding fields are immutable while currentLeaseId remains unchanged, including signingKeyId: rotation advances a grant, never silently rewrites it.

### 3.3 Durable constraints and indexes

- Unique `ExecutionLease.executionId`, unique `currentLeaseId`, positive INTEGER sequence and required foreign keys.
- Unique `(userId, requestId)` across all operation types and including soft-deleted rows.
- RESERVED requires owner/deadline and null family/grant references. COMMITTED requires family/grant references and null owner/deadline.
- Service Zod schemas validate exact hashes, IDs, keys, timestamps, cross-record identity and policy. Database constraints protect durable uniqueness, FKs and state pairing; no triggers or cryptographic database validation.
- Index receipts by retainUntil. No active-status/entitlement analytics index is needed by the Phase J request paths: lookup uses execution ID, family ID or user/request identity. Add other query indexes only with a real consumer.

### 3.4 Retention and abandoned reservations

| Constant | Value / reason |
| --- | --- |
| `EXECUTION_AUTHORIZATION_RESERVATION_SECONDS` | 60 seconds. Bounds one in-flight reservation; not an authorization lifetime |
| `EXECUTION_AUTHORIZATION_RECEIPT_RETENTION_SECONDS` | 300 seconds beyond grant expiry, matching the shared retry contract |
| `EXECUTION_AUTHORIZATION_RECEIPT_CLEANUP_BATCH_SIZE` | 500 rows per cleanup invocation, limiting DB work |

A RESERVED receipt initially retains until `reservedUntil + 300 seconds`. Reclaim after the reservation expires replaces its opaque owner and starts a fresh bounded attempt **only for the same operation/fingerprint**. It does not revive an old signature or silently accept a changed body.

A COMMITTED receipt retains through its signed `expiresAt + 300 seconds`. Replay does not extend this deadline. Terminal noncommitted failure may release its reservation immediately using the current owner token, while retaining the fingerprint for the remaining retry window. A later same-request attempt can reclaim it; a changed request still conflicts.

Cleanup uses database time and one bounded delete over expired eligible rows, with `FOR UPDATE SKIP LOCKED` where necessary. Recheck expiry in that operation so cleanup cannot delete a newly reclaimed reservation. Reuse the existing cron runner, once per minute by default, with the batch-size constant. Multiple instances may run safely. No full-table in-memory scan, per-row DB loop, active-grant deletion or family deletion. A delayed cron retains more metadata; it never extends authorization.

After receipt retention ends, request replay is no longer guaranteed. The family execution-ID uniqueness still prevents duplicate START grants. Clients must use fresh operation request IDs after their retry window and may not repurpose an old request ID for another body.

## 4. Internal input and output

### 4.1 Initial issuance input

The implemented internal issuer accepts the future START request shape plus trusted `userId` context. It accepts only START until later operations are implemented.

```text
issueInitial(userId, request):
  requestId: UUID v4
  purpose: "START"
  executionId: UUID v4
  productId: UUID v4
  releaseId: UUID v4
  packageHash: lowercase SHA-256 hex
  runtimeSessionId: UUID v4
  runtimePublicKey: canonical padded Base64 of RSA SPKI DER
  runtimeKeyThumbprint: lowercase SHA-256 hex
  previousLeaseFamilyId: null
```

Reject unknown fields. Validate UUIDs consistently with existing entity Zod models. Hashes are raw lowercase hex without `sha256:` prefixes. Verify that public key DER parses completely as RSA, modulus is exactly 3072 bits, exponent is 65537, and SHA-256 of the original DER equals the supplied thumbprint. Canonical Base64 must round-trip without extra whitespace/trailing bytes. Do not accept PEM, certificates, private keys or caller-selected algorithms.

The request remains at most 32 KiB when its later HTTP DTO is added. This internal delivery validates input shape/cryptographic key metadata but does not invent a temporary HTTP transport or rate limiter.

Normalize through the strict input schema and RFC 8785 serialization, then SHA-256 the complete normalized request including purpose, explicit null previous family, IDs, public key and thumbprint. Store that fingerprint. Customer scoping is supplied by the receipt unique key. Signing configuration and random response ciphertext are not client request fields.

### 4.2 Result

Return an internal typed result containing:

```text
requestId
executionId
leaseFamilyId
leaseId
sequence
lease                  compact signed JWS
serverTime             current UTC ISO timestamp
replayed               boolean
```

Step 13 returns this lease-only internal result. Step 15 extends it with a
required typed `keyEnvelope` built before final commit; keep `replayed` and grant
metadata internal. It is not the HTTP response contract. Envelope construction uses private grant/Release metadata, not complete
database records or the public response projection. Identical replay returns the same grant claims, header/key ID and deterministic signature; `serverTime` may be refreshed. A retry must not advance the sequence, expiry or family identity.

Later HTTP responses remain the exact shared shape `{requestId, executionId, authorization:{lease,keyEnvelope,serverTime}}`, wrapped by Backend as `{data,statusCode}`. New decision is 201; identical replay is 200. Do not expose `replayed` or extra internal metadata as undeclared HTTP fields.

### 4.3 Complete Backend endpoint shapes and delivery ownership

Paths are relative to configured API_PREFIX. All new routes require Backend Bearer authentication and permissions; userId is taken from authenticated identity, never accepted in the body. Current Customer-role/access policy remains enforced, independently of field naming. Existing Entitlement/Order customerId columns and APIs are unchanged.

| Endpoint | Owner and availability |
| --- | --- |
| GET /products/{productId}/package-download?releaseId=... | Existing Product module; no new implementation in this delivery |
| POST /execution-authorizations | START and REAUTHORIZE implemented; see the [focused reauthorization contract](execution_reauthorization.md) |
| POST /execution-authorizations/{leaseFamilyId}/renew | Implemented in section 15; permission deployment/live customer acceptance and Runtime submission pending |

No grant-list/status, generic decrypt/key-download or temporary lease-only HTTP
endpoint is required. The START HTTP/envelope contract below is implemented;
renewal has a separate implementation boundary in section 15.

**Initial request** — POST /execution-authorizations:

```json
{
  "requestId": "88888888-8888-4888-8888-888888888888",
  "purpose": "START",
  "executionId": "55555555-5555-4555-8555-555555555555",
  "productId": "11111111-1111-4111-8111-111111111111",
  "releaseId": "22222222-2222-4222-8222-222222222222",
  "packageHash": "09ec3f0a6a578539e18362027fa907be68257a5590d6a8b8eb6072481ad71d01",
  "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
  "runtimePublicKey": "<canonical padded Base64 RSA SPKI DER>",
  "runtimeKeyThumbprint": "<64 lowercase hexadecimal characters>",
  "previousLeaseFamilyId": null
}
```

For REAUTHORIZE use the same closed body with purpose REAUTHORIZE and previousLeaseFamilyId equal to the existing family ID. Use a fresh Runtime session/key, the same execution/user/entitlement/Product/Release/package and an expired current grant. Backend checks expiry and ownership but cannot prove that a local worker is safely paused; Runtime J14 checks that live boundary.

**Initial/reauthorization response**, 201 new decision / 200 identical replay:

```json
{
  "data": {
    "requestId": "88888888-8888-4888-8888-888888888888",
    "executionId": "55555555-5555-4555-8555-555555555555",
    "authorization": {
      "lease": "<compact signed JWS>",
      "keyEnvelope": {
        "releaseId": "22222222-2222-4222-8222-222222222222",
        "algorithm": "RSA-OAEP-SHA256",
        "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
        "runtimeKeyThumbprint": "<64 lowercase hexadecimal characters>",
        "encryptedKey": "<padded Base64 of 384 RSA ciphertext bytes>"
      },
      "serverTime": "2026-11-26T12:00:00.000Z"
    }
  },
  "statusCode": 201
}
```

The placeholder key/thumbprint/lease strings describe shape, not executable cryptographic fixtures. On replay statusCode is 200. The global interceptor wraps the inner service result once.

**Renew request** — POST /execution-authorizations/{leaseFamilyId}/renew:

```json
{
  "requestId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "executionId": "55555555-5555-4555-8555-555555555555",
  "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
  "currentLeaseId": "77777777-7777-4777-8777-777777777777",
  "sequence": 1
}
```

Sequence is the caller's current version. Require an unexpired current grant and exactly matching session/currentLeaseId/sequence. Atomically advance sequence and both refresh/expiry deadlines, preserving family/user/entitlement/Product/Release/hash/session/key. Allow early renewal for attempt budget. Deny nonadvancing deadlines at a finite entitlement cap; normal renewal cannot revive expiry.

**Renew response**, same 201/200 rules:

```json
{
  "data": {
    "requestId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "executionId": "55555555-5555-4555-8555-555555555555",
    "authorization": {
      "lease": "<new compact signed JWS>",
      "serverTime": "2026-11-26T12:20:00.000Z"
    }
  },
  "statusCode": 201
}
```

No new envelope or RSA key is needed for normal renewal. Neither endpoint accepts device lists, local package paths, userId, entitlementId, requested sequence increments, expiry or signing keys. Requests are at most 32 KiB. See section 10 for typed errors.

### 4.4 START API implementation contract

Use the existing `src/routes/execution-authorization` module. Add its controller
and thin DTO file; do not create a module for this endpoint. The complete body
and response appear once in section 4.3 and are normative.

| Concern | Required implementation |
| --- | --- |
| Route | `@Controller('execution-authorizations')` plus `@Post()`, under the configured API_PREFIX. START remains its strict branch; REAUTHORIZE uses the additive [focused contract](execution_reauthorization.md). |
| Authentication | Existing Bearer guard and `@ActiveUser('userId')`; the token is the Backend customer token, not the local Runtime token. |
| Permission | Existing route permission for POST plus `API_PREFIX_PATH + '/execution-authorizations'`. No IsPublic or SkipPermissionCheck. The service separately requires current active Customer membership and usable access. |
| Input model | Reuse strict InitialAuthorizationRequest unchanged, including explicit null previousLeaseFamilyId. User ID is trusted context. Reject unknown fields, including directory/packageRef, launcherVersion, device lists, client algorithms, private/content/signing keys or claimed userId. |
| Transport | Standard Backend JSON semantics and validation/error envelopes. A route-family JSON parser enforces 32 KiB before JSON decoding; authentication and DTO checks follow normal Nest order. Malformed/oversized JSON can fail before guards. |
| New success | HTTP 201 and global statusCode 201. |
| Committed replay | HTTP 200 and global statusCode 200. Replayed is internal metadata, not a public field. |
| Output | Exactly requestId, executionId and authorization containing lease, keyEnvelope and serverTime. The global interceptor wraps once as data/statusCode. No family row, sequence, replayed, signing config or private fields are added. |
| Cache | Cache-Control: no-store, including parser/guard/domain failures. Do not add ETags or response caching for this endpoint. |
| Operation selection | Strict public START/REAUTHORIZE union; service issueInitial remains START-only. RENEW is rejected here and uses the nested route in section 15. Never silently reinterpret another purpose as START. |

The normal create-response convention `{id}` has an explicit approved exception
here: clients need the complete cryptographic authorization response. Declare
strict Zod response models and thin createZodDto adapters; reuse existing UUID,
hash and time rules. Declare nested objects strict and fix the algorithm literal.
The encryptedKey schema must describe canonical standard Base64 of exactly 384
bytes (512 encoded characters); that length naturally needs no literal `=`.
It must not accept Base64URL, whitespace or extra envelope fields.

The thin controller explicitly dispatches START to issueInitial and REAUTHORIZE
to reauthorize in the existing service, then chooses 201/200
from its trusted internal replay flag using Response passthrough, then returns
only the public projection. Set the status before returning so TransformInterceptor
uses the same statusCode as the actual HTTP response. Document both statuses in
OpenAPI; test through the actual serializer/interceptor stack. Never call
response.json manually, double-wrap, or put the replay flag into a response DTO. A serialization/
connection failure after commit is an uncertain response, not permission to
remove the grant: retry the identical request to recover the committed decision.

#### Body-limit and permission integration

The current global JSON parser is configured in `src/main.ts`; a service check of
canonical request bytes does not reject whitespace-heavy/chunked oversized JSON.
Register standard Express JSON middleware for the configured
`/execution-authorizations` route family **before** the global JSON parser, using
EXECUTION_AUTHORIZATION_BODY_MAX_BYTES. Set no-store in that same early route
scope. Reuse the existing Express dependency and global response conventions.
The current CatchEverythingFilter maps unknown non-HttpException failures to
500: convert this scoped parser's malformed JSON and entity-too-large errors to
safe Nest BadRequestException/PayloadTooLargeException before next(error),
without retaining/logging their raw body/provider details. Other parser errors
follow existing safe handling; do not globally change unrelated filters.
Ensure the body
is parsed once, no rawBody copy is retained, and the normal global transport cap
for workflow/other routes is unchanged. Never rely on Content-Length alone or
hard-code `/api/v1`; test declared and chunked bodies at the boundary. No custom
raw-JSON/duplicate-key framework is introduced: strict Zod validates the parsed
object using the Backend's existing JSON semantics.

Permission rows are derived by `src/seed/create-permissions.ts`, not invented
names or hard-coded IDs. Its seed automatically assigns routes to Admin only;
that does **not** authorize a normal Customer. After code review, deployers must
run the existing permission seed against an explicitly approved environment and
assign this route to the active Customer role through existing role/permission
management, including existing cache invalidation. Admin permission alone still
fails domain eligibility without current Customer membership. Do not bypass the
guard to make a manual demonstration work, auto-grant all Customer permissions,
or run a seed as part of application startup.

The request's Product/Release/hash/key fields are copied from one Runtime
prepared-session result. They identify the exact installed Release, which may
be older than currentReleaseId. Backend does not receive the package directory,
local filename or encrypted ZIP, and does not resolve a newest Release or call
R2/Runtime while authorizing.

## 5. Migration preparation and manual application gate

### 5.1 Backend preparation deliverable

Inspect applied migration history before generating a **new forward SQL migration** containing only the two lease/receipt tables, their types, indexes and FKs. The schema in the group design is proposed SQL, not proof of an applied migration. Do not copy the group's Offer, Order, Report or other planned entities into this migration.

Use repository SQL-first conventions and a Prisma-generated timestamp when preparing the migration. Do not begin by hand-editing `prisma/schema.prisma`; do not edit an old shared migration. Review `NO ACTION` FKs, coupled-state checks, retention indexes, table-name collisions and lock impact. Both new tables start empty; no existing entitlement/order/release data is converted or deleted.

Deliver the migration and repository contract review before applying anything. At this point generated types and running issuer behavior remain unavailable. The next user-owned gate must be completed before implementing repositories against those generated types.

### 5.2 User-owned database gate

Apply the reviewed migration only after explicit user authorization, on the intended database with the expected history. The user may execute the commands or explicitly delegate their execution; the 2026-11-26 application below was delegated by the user. From the Backend directory:

```bash
npx prisma migrate status --config prisma7.config.ts
npm run prisma:migrate:deploy
npx prisma db pull --config prisma7.config.ts
npm run prisma:generate
npx prisma migrate status --config prisma7.config.ts
```

Before deploy, review **all pending migrations**, not only the lease file: deploy applies pending migrations in order. Stop if unrelated pending migrations have not been approved. Use backup/staging procedures appropriate to the target. Never use `migrate reset`, destructive sync, or bookkeeping-only `resolve --applied` as a substitute for executing the SQL.

Inspect the actual two tables, indexes, constraints and foreign keys after application. Review introspection output for unrelated drift; preserve supported partial indexes/check constraints and generated client conventions. SQL generation, Prisma validation and TypeScript compilation alone do not establish database readiness.

Acceptance evidence records target environment, migration ID/status and verified schema shape, without secrets. This specification does not apply a migration or read/change a live database.

### 5.3 Persistence preparation snapshot — before application approval

The Backend README create-only workflow generated
[20261126155128_add_execution_authorization/migration.sql](../../../../a2matex-be/prisma/migrations/20261126155128_add_execution_authorization/migration.sql).
The timestamp came from Prisma, not a manually selected folder name:

```bash
npx --no-install prisma migrate dev --create-only --name add_execution_authorization --config prisma7.config.ts
```

Prisma created an empty migration without applying it; the approved SQL-first table/enum/constraint design was then added to that file. It contains only two new tables, two enums, the required uniqueness/foreign-key/state/time constraints and the receipt retention index. An explicit BEGIN/COMMIT wraps the additive SQL. Both tables include Base fields, including nullable deletedAt; no token/key/claims snapshot or device limits are introduced.

Review checks passed: exact semantic match to the approved group-design SQL (explicit TIMESTAMPTZ(6)/NO ACTION formatting aside), expected 18 lease and 14 receipt columns, six non-cascading FKs, and unchanged existing migration/schema/config/package/README checksums. The existing Prisma schema validates; that check does not execute or validate the new SQL against PostgreSQL.

Read-only target checks before/after generation confirm unchanged migration-history records and absence of both new tables/enums. Prisma migrate status reports **only this migration pending**. No deploy, reset, introspection or client generation was run. The migration's PostgreSQL execution/constraint behavior is not yet verified because application is intentionally deferred for user review.

That was the preparation-only snapshot. The user subsequently approved deployment and the internal issuer; the current application/implementation evidence is recorded below.

### 5.4 User-approved application and generated schema — 2026-11-26

Following explicit user authorization, the approved migration was deployed using the README commands:

```bash
npx --no-install prisma migrate deploy --config prisma7.config.ts
npx --no-install prisma db pull --config prisma7.config.ts
npx --no-install prisma generate --config prisma7.config.ts
npx --no-install prisma migrate status --config prisma7.config.ts
```

The local PostgreSQL target reports the migration applied and no pending migrations. Read-only
checks confirm 18 lease and 14 receipt columns. Introspection added only the two models/enums and
related reverse relations semantically; alignment whitespace is Prisma-generated. Existing CHECK
constraints remain in PostgreSQL even though Prisma warns that it does not represent them fully.
No old migration, secret/environment file or package lock was changed.

The application-schema gate is complete. Internal issuer and signed fixture evidence is in section
13.1; the public API/key-envelope and Runtime J6 consumers remain separate deliveries.

## 6. Eligibility and grant timing

### 6.1 Complete authorization decision

Evaluate all of the following at preparation and final decision. Replay also rechecks current eligibility before returning a signed lease.

| Check | Required behavior |
| --- | --- |
| Issuer availability | Feature enabled and valid configured signing key available |
| Customer | Existing `SharedUserRepository.hasActiveCustomer()` succeeds |
| Entitlement | Same customer/Product, ACTIVE and not revoked, `startsAt <= now`, expiry null or strictly later than now |
| Product | Not deleted or suspended; ARCHIVED preserves existing access; do not add an ACTIVE-only download/execution rule |
| Exact Release | Belongs to requested Product, PUBLISHED, not disabled, complete immutable package metadata |
| Package | Supplied hash equals that exact Release's stored package hash; published package reference exists |
| Runtime binding | Valid session/execution IDs and validated public key/thumbprint |
| Execution | START has no existing family with the execution ID |

Current `checkUsage()` is insufficient by itself: it does not expose starts/expiry and its query does not test a future `startsAt`. Expose a transaction-aware checked access-period result from the existing EntitlementService and share its eligibility policy with checkUsage rather than maintaining a parallel validator. Keep authorization-specific grant timing and exact Release/hash binding in the issuer. The Entitlement service can retain its existing customerId parameter/column internally; map it from this module's authenticated userId without renaming existing Entitlement/Order contracts. Existing purchase/download behavior is outside this change unless separately approved.

All published non-disabled Releases currently count as supported; no support-window table exists. An eligible older installed Release remains usable even when `currentReleaseId` changes. Do not compare package hashes with the newest Release, fetch the ZIP again from storage, or require another R2 HEAD/download for every issuance/replay. Eligibility uses immutable publication metadata and current revocation controls. The later KeyService stage will separately require usable wrapped-key fields.

### 6.2 Timestamp calculation

Sample authoritative Backend database wall time for a candidate, floor once to integer Unix seconds, and use:

```text
i = floor(databaseNow / 1000)
e = min(i + durationSeconds, floor(entitlementExpiresAt / 1000))
    # no entitlement bound when permanent
lifetime = e - i
lead = min(configuredRenewalLeadSeconds, floor(lifetime / 2))
issuedAt = notBefore = i
expiresAt = e
refreshAfter = e - lead
```

Deny if fewer than two whole seconds remain. Require `issuedAt == notBefore < refreshAfter < expiresAt`. The grant lifetime cannot exceed 604800 seconds. Timestamp integers must be safe and between zero and 253402300799.

At final recheck, sample PostgreSQL `clock_timestamp()` after acquiring the required locks, not transaction-start `now()` captured before waiting. Keep conversion in the repository and return a typed Date/seconds value to the service. Do not recompute already signed candidate claims. If time/entitlement changes make the candidate invalid, discard the signature and fail safely; a subsequent bounded retry may construct a new uncommitted candidate. A committed replay can never replace its recorded deadlines.

Example: database time 12:00:00, duration 1800 and permanent access yield expiry 12:30:00 and refresh 12:20:00. If access ends at 12:00:10, expiry is 12:00:10 and refresh 12:00:05. Access ending in one whole second yields no grant.

## 7. Reservation, signing and atomic publication

### 7.1 Two transactions with crypto between them

The outer issuer orchestrator must **not** be decorated with `@Transactional()`. It rejects an ambient caller transaction before any crypto work; later envelope/controller callers must not wrap the entire operation in a transaction. Only the specific persistence helpers open short transactions.

1. **Transaction 1 — check and reserve.** Check current customer/access/Product/exact Release/family eligibility, then insert or inspect the user/request receipt. Changed operation/fingerprint conflicts. An unexpired same-request reservation returns retryable unavailable without polling. An expired same-request reservation can be reclaimed with a fresh opaque owner UUID and 60-second deadline. A committed receipt takes the replay path. Return the candidate eligibility/binding data to RAM; do not store unsigned proposed claims.
2. **Outside transactions — construct authorization.** Use the candidate grant/family IDs and times returned from transaction 1's
   existing preparation, and sign those fixed claims in RAM. Step 13 builds the lease only; step 15 extends this stage with KeyService.withKey
   and RSA wrapping for the already validated Runtime public key, before final commit. No network/crypto work holds row locks. A discarded unsigned/unpublished candidate needs no database recovery.
3. **Transaction 2 — recheck and commit.** Acquire the same business locks, sample fresh database wall time, and recheck eligibility, candidate lifetime/cap, receipt owner/deadline, exact identities and execution uniqueness. Insert/update the family and mark the receipt COMMITTED atomically with the candidate lease ID. Clear owner/deadline and set receipt retention to signed expiry plus 300 seconds. Return the prebuilt response only after this commit succeeds.

Resolve an identical COMMITTED receipt before applying **new-operation** guards: a START replay already has a family, a RENEW replay carries the old base sequence, and a REAUTHORIZE replay now has an unexpired new session. None should fail merely because its original successful operation changed that state. Match the receipt fingerprint/current grant and recheck current eligibility/expiry instead. If no committed replay applies, enforce START family absence, RENEW base-grant match or REAUTHORIZE expired-base rules normally. An initial unlocked receipt probe may select the branch, but locked final checks remain authoritative and retain the shared lock order.

There are two transactions, not a separately persisted proposal stage. If the process crashes between them, only a reclaimable reservation exists. If a candidate or envelope cannot be completed, no new family/grant commits. A later retry can build a fresh candidate only while no decision committed.

Use transaction-aware repositories and shared lock helpers, including ProductLockRepository rather than a duplicate Product locking query. Preserve the order Product, exact ProductRelease, Entitlement, existing family when present, then receipt. A new START family's absence is protected by executionId uniqueness, not a nonexistent-row lock. All branches that acquire multiple locks follow this order.

RENEW uses the request's expected currentLeaseId/sequence as an atomic update guard; keep those expected values in the operation, not extra receipt columns. REAUTHORIZE captures the checked expired base grant in RAM and conditionally replaces that exact grant. If another operation advances the family, the losing candidate conflicts rather than signing/committing another sequence. Refuse INTEGER sequence overflow.

Recheck current user roles/status through the existing shared repository in final commit. This module uses role-neutral userId naming, while current Customer eligibility remains the existing policy until separately changed. The decision uses the eligibility observed at that final check; subsequent account/resource revocation denies later issuance/replay/renewal, while already issued offline grants expire normally. No global identity-lock framework is introduced.

### 7.2 Losing, failing or interrupted attempts

Every write/cleanup of a RESERVED receipt predicates on its ID, state and exact owner token. It also checks its unexpired deadline when preparing/committing. A late signer cannot publish after ownership replacement or reservation expiry. A losing cleanup cannot release another attempt's reservation or alter a committed receipt.

Signing failure commits no family. Clear/release only the current attempt reservation and return unavailable. A business denial similarly commits no family and returns its safe domain error. Avoid persisting raw error text or stack traces in the receipt. Failure to perform best-effort reservation release does not authorize anything; the deadline permits later reclaim.

A crash before commit leaves only an expiring reservation. A crash after commit but before response leaves a committed replayable decision. On an uncertain commit result, do not delete or compensate a possibly committed family: recover by reading the same receipt and retrying with the same request ID. Database uniqueness/transaction guards are authoritative across Backend instances; Redis locks alone cannot provide these guarantees.

### 7.3 Concrete concurrency outcomes

| Requests | Expected result |
| --- | --- |
| Same customer/request/body concurrently | One grant; other caller sees bounded in-progress unavailable or committed identical replay |
| Same customer/request with changed key, package, operation or ID | 409 request conflict; no replacement |
| Different START request IDs for the same execution | At most one family/sequence-1 decision; loser conflicts and receives no lease |
| Different executions for the same customer/Product | Independent eligible grants, no licensing count limit |
| Old owner finishes after reservation takeover | Cannot commit or clean up the new owner's reservation |
| Eligibility revoked while signing | Final check rejects candidate; no newly committed grant |
| Response lost after commit | Retry reconstructs that exact grant without issuing another |

### 7.4 Extend the existing pipeline for a complete authorization

Do not expose the current lease-only method and then build an envelope after it
has committed. That can publish a family even when its required key material
cannot be returned. Extend issueInitial itself, keeping the existing two
transactions and owner-safe cleanup:

1. Validate/normalize the START request as today. Have validateRuntimeKey return
   its validated Node KeyObject instead of discarding it; reuse it for wrapping.
   This is an internal return-value extension, not a change to the request.
2. In transaction 1, keep current eligibility/replay/reservation order. Extend
   ProductReleaseRepository.lockForAuthorization's existing select with
   wrappedKey, contentKeyNonce and algorithm. Return a small private Release-key
   snapshot with the prepared grant, for both new issuance and committed replay.
   Do not add a separate unlocked Release query after this transaction.
3. Outside all transactions, sign the selected grant with its selected/stored
   kid, then invoke withKey and wrap for the validated Runtime key as section
   9.3 defines. Construct the complete candidate envelope in RAM. Keep the
   initial ambient-transaction refusal so no caller accidentally holds locks
   through crypto. Neither crypto callback performs I/O or queries.
4. In transaction 2, perform today's business/family/receipt/time/owner checks.
   Reuse the newly locked Release projection to compare package identity/hash,
   wrapping algorithm, wrappedKey and contentKeyNonce with the captured snapshot.
   A changed key snapshot is unavailable, not a silent switch to another key.
   No additional database lookup or per-field database query is required.
5. New issuance atomically inserts family and commits receipt; replay writes
   neither. Return the prebuilt lease/envelope/serverTime only after transaction
   completion. Do not regenerate grant IDs/deadlines after crypto or commit.
6. On failure before a new commit, discard the candidate and release only this
   operation's owned reservation, as today. On committed replay failure, do not
   release/delete the existing receipt/family. On unknown commit, do not compensate
   a possibly committed family; the identical request recovers it.

A private snapshot may contain encrypted wrapped bytes, never plaintext K.
Read/copy only needed fields; do not spread a Prisma Release row into results.
The wrapped fields are immutable after building. Comparing them in the existing
final locked read protects against a changed snapshot without adding a new
lock/version framework or schema constraint.

Do not add an optional caller callback or public skipEnvelope/leaseOnly switch
to select behavior. There is one complete initial issuance path. The existing
fixture signer remains independently usable for lease-only vectors because it
never invokes this database-backed service.

## 8. Committed replay

On receipt lookup, validate the user/operation/fingerprint before exposing family state. Require both rows to be non-deleted, the family user to equal authenticated userId, and receipt leaseId to equal family currentLeaseId. Reject superseded receipts even if their former expiry has not passed. There is no historical token reconstruction.

Recheck current user/access and exact Release eligibility, require an unexpired grant and ensure its stored expiry still fits the current entitlement deadline. Shortened access cannot be repaired by replay; extended access cannot extend a replayed grant. Backend need not track Runtime completion: the local Runtime rejects terminal/lost-owner admission or resume.

Reconstruct claims from the current family and `notBefore = issuedAt`, then sign outside transactions with that family's signingKeyId, not the newly active configuration key. Missing old key returns unavailable without mutating the family. Because no family fields may change under an unchanged currentLeaseId, this reproduces the exact canonical header/claims/signature.

After signing and, for START/REAUTHORIZE only, fresh envelope construction, perform the short final replay guard again. Reject an intervening family advance, deletion, expiry or eligibility denial observed there. No replay database write is needed. Do not claim a response in transit can be recalled after a later revocation. The step 15 envelope may have fresh OAEP randomness while retaining the same
recorded public-key binding and identical lease. Compare stable identities/claims
and successful opening to the same content key; do not require byte-identical
encryptedKey values on retry. Never cache/persist ciphertext just to reproduce it.

## 9. Ed25519 signing and configuration

### 9.1 Configuration

| Setting | Validation |
| --- | --- |
| `EXECUTION_AUTHORIZATION_ENABLED` | Boolean, default false; disabled issuer returns safe unavailable |
| `EXECUTION_LEASE_SIGNING_KEY_ID` | Active `kid`, 1–64 ASCII letters/digits/dot/underscore/hyphen |
| `EXECUTION_LEASE_SIGNING_KEY_FILES` | JSON map of valid kid to readable Ed25519 PKCS8 PRIVATE KEY PEM file paths, relative to Backend working directory or absolute; active key must exist |
| `EXECUTION_LEASE_DURATION_SECONDS` | Integer 2–604800, default 1800 |
| `EXECUTION_LEASE_RENEWAL_LEAD_SECONDS` | Integer 1 through configured duration minus one, default 600 |

See the [Backend setup guide](../../../../a2matex-be/docs/execution-authorization-setup.md) for file provisioning and Runtime public trust. Remove the obsolete inline `EXECUTION_LEASE_SIGNING_KEYS` env setting.

Read PEM files and validate once at enabled issuer startup. Reject wrong key type, malformed/duplicate key IDs and missing active key. Disabled authorization must not require signing secrets to run ordinary Backend modules or package downloads. Enabling invalid configuration fails startup rather than producing unsigned grants. Named constants hold fixed wire limits, algorithm/type, timestamp/sequence bounds and receipt policy; service bodies contain no unexplained numbers.

Keys belong to normal secret provisioning. This specification changes no `.env`, commits no private key and adds no customer key-management endpoint. Retain previous private signing keys while current retained grants require replay, and corresponding Runtime public trust through served grant/retry lifetimes. Never replace key material under an existing kid. Deploy Runtime trust for a new kid before Backend starts signing with it. The issuer does not download trust or accept a caller's verification key.

### 9.2 Exact JWS

Protected header has exactly:

```json
{"alg":"EdDSA","kid":"execution-lease-test-v1","typ":"a2matex-execution-lease+jws"}
```

Claims have exactly these 15 fields, no JWT-library additions:

```json
{
  "leaseId":"77777777-7777-4777-8777-777777777777",
  "leaseFamilyId":"99999999-9999-4999-8999-999999999999",
  "executionId":"55555555-5555-4555-8555-555555555555",
  "sequence":1,
  "entitlementId":"33333333-3333-4333-8333-333333333333",
  "userId":"44444444-4444-4444-8444-444444444444",
  "productId":"11111111-1111-4111-8111-111111111111",
  "releaseId":"22222222-2222-4222-8222-222222222222",
  "packageHash":"09ec3f0a6a578539e18362027fa907be68257a5590d6a8b8eb6072481ad71d01",
  "runtimeSessionId":"66666666-6666-4666-8666-666666666666",
  "runtimeKeyThumbprint":"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "issuedAt":1795694400,
  "notBefore":1795694400,
  "refreshAfter":1795695600,
  "expiresAt":1795696200
}
```

The displayed hash/IDs/time/thumbprint are explanatory fixture values; the real issuance test must bind them to its verified test package/key and actual test database identities.

Serialize header and claims separately with RFC 8785, UTF-8 encode, then unpadded base64url encode each. Sign the ASCII `headerSegment.payloadSegment` with Node `crypto.sign(null, bytes, ed25519PrivateKey)`. Signature is exactly 64 bytes; encode unpadded base64url and join the three segments. Maximum compact lease length is 8192 bytes. Do not add `iat`, `exp`, `iss`, `aud`, `jti`, embedded keys or an arbitrary JWT algorithm/header.

Validate signing configuration at startup and verify signatures using exact signing bytes in tests/fixtures. Do not self-verify every freshly generated signature on the request path. START envelopes use RSA-OAEP-SHA256; RSA must not replace Ed25519 lease signing. A Runtime RSA key is not a Backend signing key.

### 9.3 Release key access and RSA envelope construction

The current storage and KeyService names differ. Use this exact mapping:

| Source | Use |
| --- | --- |
| ProductRelease.id | releaseId argument/AAD identity when calling withKey; equals signed releaseId. |
| ProductRelease.wrappedKey | Existing MASTER_KEY-wrapped content key; 48 bytes. |
| ProductRelease.contentKeyNonce | Existing 12-byte nonce passed as the **keyNonce** argument to withKey. |
| ProductRelease.nonce | Workflow encryption nonce. **Never use it to unwrap the content key.** It is already in the package manifest and is not needed for envelope generation. |
| ProductRelease.algorithm | Existing `AES-256-GCM` wrapping/build contract; reject unsupported/missing metadata safely. |
| Validated request runtimePublicKey | RSA-3072 public KeyObject, exponent 65537, exact DER/thumbprint already validated by the existing signer. |

Reuse WRAPPED_CONTENT_KEY_BYTES, AES_GCM_NONCE_BYTES and AES_256_GCM_KEY_BYTES
from `key.constant.ts`. Add only the RSA-envelope wire algorithm/hash/ciphertext
constants to `execution-authorization.constant.ts`; no magic sizes in services.
Missing/malformed wrapped metadata, unwrap/authentication failure or encryption
failure maps to Error.ExecutionAuthorizationUnavailable (503). Exact Release
eligibility/hash mismatch retains ProductPackageUnavailable (404). Do not expose
which private key field failed, generate a replacement content key, or rebuild
an immutable Release to repair an authorization attempt.

The cryptographic operation is:

```text
KeyService.withKey(releaseId, wrappedKey, contentKeyNonce, async K =>
  publicEncrypt(
    key = alreadyValidatedRuntimePublicKey,
    padding = RSA_PKCS1_OAEP_PADDING,
    oaepHash = sha256,
    oaepLabel = empty bytes,
    plaintext = K
  )
)
```

K is exactly the existing 32-byte Release content key, not MASTER_KEY or the
workflow. Node's oaepHash controls OAEP and MGF1; both must use SHA-256. The
ciphertext is exactly 384 bytes. Encode it once as canonical standard Base64.
Use Node crypto already present in the project, not a new RSA/JWT dependency,
manual padding, RSA PKCS#1 v1.5, alternate hash, nonempty label or double encryption.

Keep envelope construction simple: service owns withKey/transaction orchestration
and assembles the exact five-field KeyEnvelope from section 4.3. The existing
signer already owns Runtime public-key validation; a small pure
`encryptContentKey` method there can wrap the borrowed key with the validated
KeyObject. Keep its constructor configuration-only: do not inject KeyService
into the signer and break offline fixture/prepare modes. No additional module,
factory, generic crypto framework or key repository is needed.

withKey owns best-effort wiping of K in its finally block. The callback must not
return K, retain it in a closure/cache, make a defensive plaintext copy, write it
to disk, log it or pass it into a DTO. It returns ciphertext only. On success or
exception, borrowed plaintext is cleared by the existing service. Release
snapshots/candidate references are discarded after the operation; do not wipe
shared Prisma buffers or promise complete managed-memory erasure.

Envelope fields match the verified grant/request: releaseId, runtimeSessionId
and runtimeKeyThumbprint. There is no separate executionId/packageHash/leaseId
field or envelope signature in J1's closed envelope. Those bindings come from
the signed lease and the package's authenticated encryption. Runtime verifies
J6 first, then J7 compares envelope fields and opens with that session's private
key; J8 authenticates/decrypts the workflow. No additional signed claim or package
manifest field is introduced here.

Replay reads the same wrapped Release key, signs with the family's stored kid,
wraps for the same fingerprint-validated public key, and performs the final
locked guard. Random RSA ciphertext may change while K and the lease do not.
If key access fails on replay, return unavailable and keep the committed grant
unchanged. Never extend expiry, advance sequence or allocate another family to
work around a failed response.

## 10. Failure and logging contract

| Condition | Stable Backend key / HTTP status |
| --- | --- |
| Invalid input/public-key encoding/binding | Existing strict-Zod field validation / 422 |
| Authentication or permission failure at the START route | Existing guards / 401 or 403 |
| Customer/access denied, revoked or unavailable Product | `Error.ExecutionAuthorizationDenied` / 403 |
| Exact Release unavailable/disabled, incomplete package metadata or hash mismatch | `Error.ProductPackageUnavailable` / 404 |
| Changed request, execution ownership conflict or superseded receipt | `Error.AuthorizationRequestConflict` / 409 |
| Remaining lifetime too short, expired replay or later nonadvancing grant | `Error.ExecutionAuthorizationExpired` / 409 |
| Disabled issuer, reservation in progress, signing/DB failure, missing replay key | `Error.ExecutionAuthorizationUnavailable` / 503 |

The authorization controller uses these mappings; internal methods retain the existing
feature exception types. Standard malformed JSON/body-limit errors
are 400/413; DTO/key errors are 422. Do not translate Backend errors into Runtime
A6 response envelopes. Do not leak another customer's family, SQL/OpenSSL messages, entitlement internals or exact secret/config values in response errors.

Use existing centralized request/error logging and safe feature context. Failed operations use ERROR, with operation/reason, request/execution/family IDs where safe and duration. Preserve the existing contextual logging format. Avoid duplicate boundary logs, raw error stacks or routine success logs. Useful fixed reasons include `customer_ineligible`, `release_unavailable`, `package_mismatch`, `request_conflict`, `reservation_busy`, `reservation_lost`, `grant_expired`, `eligibility_changed`, `signing_unavailable` and `database_unavailable`.

Never log request bodies, runtime public-key blobs, signed leases, envelope bytes, MASTER_KEY, signing PEM, content keys, decrypted workflows or customer inputs. Public keys are not secrets but blob logging is unnecessary and creates unsafe habits for the later sensitive response. Cleanup may report aggregate deleted counts; it must not dump receipts.

## 11. Implementation map and efficiency

The original rows below describe the delivered internal issuer. The step 15
extension table fixes the bounded code changes; it does not authorize adjacent
Backend or Runtime feature implementation.

| Location | Implementation responsibility |
| --- | --- |
| `prisma/migrations/<generated_timestamp>_execution_authorization/migration.sql` | SQL-first family/receipt schema only |
| `prisma/schema.prisma`, generated client | Derived only after user applies migration and introspection/generation runs |
| `src/routes/execution-authorization/execution-authorization.module.ts` | Feature-owned orchestration, issuer and repository providers; export only the concrete service needed by later API/envelope work |
| `execution-authorization.service.ts` in that folder | Initial issuance/replay with two transactions, RAM candidate ownership and safe error mapping |
| `execution-authorization.repo.ts` | Typed minimal reads, ownership/CAS writes, family/receipt atomic commit and bounded cleanup |
| `execution-authorization.model.ts`, `.error.ts` | Strict internal inputs, claim/result types and feature errors |
| `src/shared/constants/execution-authorization.constant.ts` | Fixed protocol, sequence/time, reservation and cleanup constants |
| `src/shared/config.ts` | Enabled/key/duration/lead validation; no real secret changes |
| EntitlementService and its existing repository | Narrow transaction-aware grant eligibility and period read; reuse current access policy |
| Existing Product/Release repositories | Minimal selection/locking reuse as needed, avoiding customer-policy duplication |
| Existing cron registration | One bounded receipt cleanup job following current cron runner conventions |
| Focused feature tests / fixture generator | Approval-scoped race/replay/signing tests and inspectable public-key/signed fixture output |

Use one feature module because this owns durable grant lifecycle and multiple later operations, not a one-endpoint wrapper around Product. Keep signing helpers in the feature unless an actual second consumer justifies a shared service. Do not create generic policy engines, outboxes, key-management modules, session job queues or repository interfaces for every private helper.

Resolve Prisma through the existing call-time client getter. Prefer ORM for normal queries/updates. Parameterized raw SQL is justified only for row locks, database wall-time sampling and bounded locked cleanup/CAS behavior unavailable in the generated API. Never concatenate caller SQL.

No file/archive reads, R2 requests, node catalog loading, RSA generation, plaintext workflow processing or per-device loop belongs in issuance. Each request uses a fixed number of small point reads/transactions independent of device/node count. DB locks never enclose Ed25519 signing or later `KeyService.withKey`. Key objects are parsed once at startup. There is no full-receipt cache or new database write on identical committed replay.

### START API and envelope implementation map

| Existing location / new file inside existing feature | Required change |
| --- | --- |
| execution-authorization.model.ts | Extend internal issuance result with required KeyEnvelope; add strict public response schemas while reusing the unchanged START input and fifteen claims. |
| execution-authorization.dto.ts (new) | Thin input/output createZodDto adapters; no business logic. |
| execution-authorization.controller.ts (new) | START action, ActiveUser, public projection, no-store/OpenAPI and trusted replay status selection. Renewal now extends this same controller in section 15. |
| execution-authorization.service.ts | Inject already-global KeyService, capture Release snapshot in transaction 1, construct envelope outside locks, compare snapshot in transaction 2, return complete internal result after commit. Keep one issuance flow. |
| execution-authorization.signer.ts | Return validated Runtime KeyObject and provide pure fixed-algorithm public-key wrapping; keep offline construction and Ed25519 behavior unchanged. |
| shared/repositories/product-release.repo.ts | Extend the existing locked minimal projection; keep getClient at call time. No new repository or extra query loop. |
| shared/constants/execution-authorization.constant.ts | Named envelope algorithm/hash/384-byte ciphertext constants; reuse existing AES/RSA and 32 KiB constants. |
| execution-authorization.module.ts | Register controller; use globally available KeyService. AppModule already imports this module. |
| execution-authorization.cli.ts | Issue mode constructs/initializes KeyService for the extended issuer; fixture/prepare modes stay offline and do not load application env. No new private-key output mode is needed. |
| src/main.ts | Early route-scoped no-store/32 KiB standard JSON middleware under configured API prefix; unrelated transport behavior unchanged. |
| Existing signer/PostgreSQL tests and feature-local API tests | Extend fixture constructor dependencies, use valid wrapped-key test fields, and test complete route/status/crypto/transaction behavior after focused test approval. |

Do not create a second authorization service/controller module, duplicate User or
Release eligibility queries, add a table or modify the applied migration. Reuse
existing exceptions and response/logging middleware. The permission seed script
already discovers controller routes; do not hard-code this route into it.

### Repository and service seams

Keep these responsibilities concrete without requiring a separate helper class for each method:

| Seam | Input and returned decision |
| --- | --- |
| Entitlement checked access period | user/Product plus transaction; shared policy returns entitlement identity and starts/expiry or denial |
| Check and reserve | Authenticated user/request/fingerprint, business selection and owner; returns eligibility data plus reservation, replay candidate, conflict or in-progress |
| Commit initial decision | Receipt/owner and RAM candidate; final eligibility checks, family insert and receipt COMMITTED transition in one transaction |
| Guard replay | User/request/fingerprint and expected grant; returns matching eligible current family or typed rejection |
| Release failed reservation | Receipt/owner; conditional RESERVED update never alters a committed grant |
| Cleanup expired receipts | Database cutoff and fixed batch size; returns aggregate count |

Services own policy and transaction scope; repositories return typed rows/affected-row outcomes. Zero-row ownership/CAS writes mean lost attempt, not an unbounded retry loop. Read a unique-conflict winner in a fresh valid transaction if PostgreSQL aborted the failed insertion; do not continue querying an aborted transaction. No candidate persistence or separate proposal repository method is required.

## 12. Signed fixture and manual verification deliverables

Before Runtime J6 starts, deliver an inspectable fixture set containing: fixture version, protected header, exact claims, compact lease, trusted Ed25519 SPKI PUBLIC KEY PEM/kid, expected acceptance/rejection, fixed verification time and expected package/session bindings. Deliver a new signed fixture set (v2) before J6. Existing immutable [v1 vectors](../../a2matex-runtime/j_protected_execution/fixtures/v1/README.md) sign the historical customerId claim and are not valid positives for the revised closed userId claim set. Preserve v1 bytes/digest and re-sign the current claim set into v2; editing JSON claims without re-signing cannot produce a valid vector. Use the Backend issuer to generate actual-service fixtures when available. The delivered [v2 set](../../a2matex-runtime/j_protected_execution/fixtures/v2/README.md) is generated with the actual Backend signing provider and synthetic identities. Backend digest/signature checks and all 22 Runtime J6 consumer cases pass;
real customer/package HTTP exchange remains J15 acceptance.

Generate any test signing key in an isolated test process; never export a production key. A committed golden fixture may retain only the public key and precomputed signed strings. Negative fixtures distinguish a tampered signature from a **correctly signed** but invalid claim: unknown kid, wrong package/session/thumbprint/execution, expired/future times, bad ordering, excessive lifetime, invalid sequence and unexpected fields. No private key or encrypted workflow is needed for J6 verification.

Supply a repeatable Backend-side harness using seeded or explicitly selected valid customer/Product/Release/Entitlement records and a RAM-generated test Runtime RSA public key. Print readable safe decision metadata and save public fixture output to a user-selected local file. The harness calls the internal service, not a temporary public endpoint. Use actual available IDs; never present illustrative IDs as live data.

Manual acceptance after migration and issuer implementation:

| Scenario | Action | Observable result |
| --- | --- | --- |
| First eligible issue | Run harness with new request/execution IDs | One family, one COMMITTED receipt, sequence 1; public-key signature verification succeeds |
| Lost-response replay | Repeat identical request | Same family/lease/claims/signature/deadlines; no new family or sequence |
| Same-request conflict | Change session/key or package under same request ID | Safe conflict; committed data unchanged |
| Competing starts | Launch two harness calls sharing execution ID but distinct request IDs | Exactly one family; other call conflicts and returns no authorization |
| Reservation race | Synchronize signing behind a harness barrier, retry same request | One owner; busy or committed replay; never two grants |
| Eligibility changes | Pause before final commit, revoke access/disable Release through existing APIs | Candidate discarded; no new family |
| Deadline/replay denial | Use controlled test clock or wait for short configured test grant | Expired replay rejected, no extension |
| Key rotation | Commit with old kid, activate new kid, replay while old secret remains provisioned | Old receipt uses old kid; unrelated new grant uses new kid |
| Cleanup | Inspect expired receipts, invoke bounded cleanup | Only retention-expired receipts removed; family/history retained |

Race/expiry barriers and clocks belong to tests/harness injection, not exposed production endpoints. Do not alter database clocks or customer access in production to test expiry. Until this internal issuer exists, Postman cannot test it; the later complete API introduces customer HTTP acceptance.

### Internal CLI: inspect a real initial issuance

The source is [execution-authorization.cli.ts](../../../../a2matex-be/src/routes/execution-authorization/execution-authorization.cli.ts).
It offers fixtures, prepare and issue modes. Only **issue** loads the normal Backend environment
and touches its configured database. Use a valid Backend environment with authorization enabled
and your own Ed25519 signing configuration from section 9. Do not use fixture keys as deployment
secrets. No real .env was changed by this implementation.

Create selection.json using **actual existing data**: authenticated-eligible User ID, entitled
Product, exact published/non-disabled Release and its Backend package hash. The illustrative IDs
below are not seeded records and must be replaced:

```json
{
  "userId": "<existing User UUID>",
  "productId": "<entitled Product UUID>",
  "releaseId": "<eligible installed Release UUID>",
  "packageHash": "<that Release package SHA-256>"
}
```

From the Backend root:

```bash
node --import tsx src/routes/execution-authorization/execution-authorization.cli.ts prepare selection.json request.json
node --import tsx src/routes/execution-authorization/execution-authorization.cli.ts issue request.json result.json
node --import tsx src/routes/execution-authorization/execution-authorization.cli.ts issue request.json replay.json
```

Prepare writes a readable public request with fresh request/execution/session IDs and an RSA public
key. Its throwaway private key is not saved: this harness can inspect leases, not decrypt an envelope
or execute a Product. Issue validates actual current access and commits a family/receipt, returning
safe decision metadata on the console and the full test lease result in the chosen local output.
Keep these inspectable files as local test artifacts, not Launcher token storage. Each output must
be a new filename. The two issue calls must retain the same request file: expect the same lease,
family, grant, sequence and deadlines, with replayed false then true. serverTime may differ.

In DataGrip, inspect ExecutionLease by executionId and ExecutionAuthorizationRequest by userId plus
requestId: one family, sequence 1, one COMMITTED receipt, null owner/deadline and matching leaseId.
Changing a valid request field under the same requestId returns a conflict. To inspect competing
STARTs, use two request files with the same executionId but distinct requestIds and launch issue
concurrently; at most one family commits. An in-progress same-request retry may return unavailable;
retry the identical file after the first call finishes. Successful calls create real authorization
metadata; choose an intended test account/Product and do not manually mutate production access.

The START HTTP endpoint is now available as described in sections 4.3–4.4. Issue
mode also returns the envelope, but prepare deliberately discards its private key.
Full Backend .env validation still applies to issue mode, including unrelated
existing OAuth settings. Fixture/prepare modes work without those settings.

## 13. Acceptance criteria and completion evidence

### Internal issuer acceptance — delivered step 13

The original criteria below describe the lease-only delivery. EA-16 is its
historical boundary, not a prohibition on the approved step 15 extension.

| ID | Required evidence |
| --- | --- |
| EA-01 | New additive migration includes both tables, uniqueness/FKs/state constraints/indexes; unrelated data/tables untouched |
| EA-02 | User-owned application, introspection and generation recorded separately from code/build checks |
| EA-03 | Enabled invalid config fails startup; disabled issuer leaves download and unrelated modules operational |
| EA-04 | Initial grant binds exact authenticated customer/access/Product/Release/hash/execution/session/key and starts sequence 1 |
| EA-05 | Active-role/access start/expiry, archived-versus-suspended, disabled Release, older eligible Release and hash mismatch cases behave as specified |
| EA-06 | Same-request replay returns identical committed grant; changed body/operation conflicts across request types |
| EA-07 | Concurrent distinct START requests for one execution yield one family, never duplicate authorization |
| EA-08 | Crash before/after commit, expired reservation takeover and stale-owner cleanup cannot publish or release another grant |
| EA-09 | Two-transaction flow keeps lease/envelope crypto outside locks; final eligibility/time/ownership recheck discards stale RAM candidates |
| EA-10 | Seconds-based timing, two-second minimum, finite entitlement cap and short-lifetime refresh calculations verified |
| EA-11 | Canonical userId header/claims, derived notBefore, exact signature bytes/length and old-key replay produce current v2 Runtime-consumable fixtures |
| EA-12 | Expired/denied/superseded replay cannot extend deadlines or resurrect authorization |
| EA-13 | Bounded cleanup removes only expired receipts, never family/history; delayed cleanup does not extend grants |
| EA-14 | Errors/logs reveal no credentials, keys, tokens, private workflow or raw provider/DB failures |
| EA-15 | No device/installation/concurrent-run license limit; independent executions remain independently eligible |
| EA-16 | Step 13 delivered no public endpoint/envelope and changed no Runtime/Launcher source; step 15 adds only the complete Backend START API/envelope |

Discuss focused test additions before writing tests under Backend AGENTS.md. Reuse current fixtures and transaction/mock patterns. Required verification covers service/signing tests, real PostgreSQL uniqueness/commit-race checks after the manual migration gate, and a public fixture check that does not depend on Backend DB availability. A mock-only test cannot prove atomicity across Backend instances.

Run appropriate focused Vitest checks, TypeScript build and diff/format checks. Check cleanup and transaction behavior with a real database only when explicitly authorized. Record which checks actually ran, including fixture signature verification, and which remain pending. Native Runtime trust/admission verification is J6 acceptance, not something a passing Backend build proves.

Completion is staged: persistence prepared, user-approved schema application, then internal issuer
and signed fixtures. These stages and the step 15 START API/envelope extension are
implemented. Deployment permission assignment and live Production integration remain pending.

### 13.1 Implementation evidence — 2026-11-26

- Migration deployed, schema introspected and Prisma Client 7.10.1 generated. Migration status is up
  to date; no synthetic acceptance rows were written into the application database.
- Internal START issuer, explicit signing configuration/provider, two-transaction request ownership,
  committed replay, expiry/cap checks, safe errors/logging and bounded receipt cron are implemented.
  Normal existing download/purchase behavior is preserved; no controllers or permission rows added.
- 10 focused signing/policy/fixture checks pass. PostgreSQL acceptance runs in a separately created
  disposable database using the actual feature migration/repositories/transactions. Its FK parent
  tables and eligibility ports are controlled stand-ins; the shared Entitlement policy has separate
  focused checks. This proves persistence/race behavior, not the full cloud package/customer flow.
- PostgreSQL checks include concurrent same/different requests, rollback after receipt failure,
  lost commit acknowledgement, stale owner fencing, ambient transaction rejection, eligibility
  change, superseded/deleted/expired replay, finite/two-second timing and cleanup/constraints.
- Build, focused lint and formatting/diff checks pass, apart from an existing wrapper Object lint
  warning in ProductReleaseRepository. Repository-wide no-emit typecheck still reports the existing
  test/app.e2e-spec.ts import of missing supertest/types; the production build passes.
- Full Vitest regressions pass with loopback sockets enabled. The opt-in PostgreSQL suite is skipped
  in the ordinary run and executed separately. Its disposable database is removed afterward.
- New v2 fixture bytes/digest are vendored in Backend tests and shared in Plan; no private fixture
  keys are saved. Generator and public-request preparation CLI modes run without DB/environment.

This step 13 evidence includes no envelope, authorization/renew HTTP handler or
live Production app/Launcher exchange. Runtime J6 was subsequently implemented
on 2026-11-27 and consumes all 22 v2 cases; J15 still owns actual package/customer
HTTP integration. Real application startup was not acceptance-tested here; its existing environment
requires a valid OAuth redirect allowlist. This implementation changes no deployment secrets.


### 13.2 START API and envelope acceptance — delivered step 15

Discuss this focused test scope before adding tests. Reuse the existing signer,
actual TransactionContext/Service and disposable PostgreSQL fixtures. Extend their
minimal ProductRelease stand-in with wrappedKey, contentKeyNonce and algorithm;
that test-fixture change is **not** a production migration. Use disposable test
MASTER_KEY/RSA/Ed25519 material, never a deployment key or production account.

| ID | Acceptance and observable proof |
| --- | --- |
| EA-17 | Exactly one new protected START route under configured prefix. Anonymous/invalid-token and missing-permission requests fail before issuer work; admin permission alone does not bypass active Customer/access checks. |
| EA-18 | Strict DTO rejects extra/missing/wrong fields, invalid keys/thumbprints, REAUTHORIZE/RENEW and non-null previous family. Standard malformed JSON is 400, field errors 422, oversized actual JSON 413. Test a nondefault prefix and declared/chunked 32 KiB boundaries; other routes keep their existing cap. |
| EA-19 | First eligible request returns HTTP 201/global statusCode 201 with exactly the approved nested authorization payload. No internal replay/row metadata or unwrapped key is serialized. |
| EA-20 | Runtime-private-key OAEP opening with SHA-256/MGF1/empty label recovers exactly the selected Release's existing K; ciphertext is 384 bytes in canonical 512-character Base64. Wrong private key/hash/label fails to open. |
| EA-21 | Actual KeyService use passes contentKeyNonce rather than workflow nonce. Callback plaintext is zeroed on success and wrapping failure; a missing/corrupted wrapped key returns safe 503 without a new family/committed receipt. |
| EA-22 | Signing and withKey/publicEncrypt run with TransactionContext.hasTransaction false. The final locked read rejects changed eligibility, Release key/hash snapshot, owner or candidate deadline before publication. Existing transaction/replay guards remain authoritative. |
| EA-23 | Identical successful retry returns HTTP 200/statusCode 200, the exact same signed lease, family/sequence/deadlines and equivalent K for the same session. Fresh ciphertext is allowed; receipt retention is unchanged. |
| EA-24 | Different key/body under the same request conflicts before grant/key disclosure. Concurrent same/different START tests still produce at most one family for an execution. An expired/superseded/deleted grant cannot return an envelope through replay. |
| EA-25 | Wrapping failure during committed replay returns 503 without changing that grant. Stale-owner cleanup cannot release another reservation. Lost commit acknowledgement/response is recovered with the identical request, without compensating the committed family. |
| EA-26 | The real controller/guard/serializer/interceptor stack proves both statuses, exact response schema and no-store on success and failure. Error logs stay ERROR with safe context and contain no tokens, compact leases, PEM/key blobs, envelopes, raw provider exceptions or workflow. |
| EA-27 | Existing Product download, internal signer/v2 vectors, CLI offline modes, cleanup and issuer regressions pass. No new dependency, migration, application-module hierarchy, R2 lookup, Runtime HTTP call or device-count policy is introduced. |
| EA-28 | New v3 fixtures are generated by actual Backend providers with synthetic/public test-only inputs; digest/signature/OAEP/GCM checks pass. Backend and Plan copies match; v1/v2 remain byte-identical. Go J7 consumption is explicitly pending. |

A mock-only crypto assertion is insufficient: use actual RSA privateDecrypt and
KeyService wrapping with synthetic test secrets. A mock-only concurrency result
is insufficient: retain real PostgreSQL owner/commit race tests. Endpoint guard
and response tests may reuse isolated fixtures; distinguish them from a live
signed-in customer/real Release manual acceptance. Later Go J7 opening and J15
package execution are separate proof, not implied by successful Node decryption.

#### Manual API acceptance after implementation

1. Run a verified Backend build with valid existing application env, MASTER_KEY
   and enabled lease signing/trust rollout. Confirm the reviewed migration is
   already applied; do not create/reset/reapply it for this feature. Obtain a
   real active Customer token, entitled Product and exact eligible Release/hash.
2. Seed/assign the route permission only in an explicitly approved environment.
   Ensure the test Customer, rather than only Admin, receives it. Check permission
   cache invalidation using the existing role-management mechanism.
3. For real Runtime preparation → Backend authorization, follow the
   [manual integration walkthrough](../../a2matex-runtime/integration/protected_execution_manual_test.md).
   It prepares matching trust, real Customer/Release data, Postman requests and
   scoped database observations. For isolated Backend API checks only, the CLI
   prepare mode from section 12 still creates a synthetic request: send its inner
   `data` object, not the wrapper containing userId, as that eligible user. Keep
   requestId unchanged for retries.
4. POST `<configured Backend base>/execution-authorizations`, with Backend Bearer
   and application/json. Send no Runtime local token, directory header or package
   bytes. Expect the exact response from section 4.3, HTTP/statusCode 201 and
   Cache-Control no-store. Inspect one ExecutionLease row and one COMMITTED
   receipt using the request executionId/userId/requestId.
5. Resend the identical body: expect 200/200 and unchanged lease/sequence/expiry/
   receipt retention. encryptedKey may differ. Change runtimeSessionId under the
   same requestId: expect 409, no replacement. Use a fresh requestId with that
   same executionId: expect conflict, not a second family.
6. Check unauthenticated/missing-permission access, invalid public-key/thumbprint,
   denied entitlement and disabled Release using controlled test accounts/data.
   Expect the mapped status/key from section 10, no authorization payload and no
   new family. Never mutate production access to manufacture a test failure.
7. Confirm normal package download and the 22 unchanged J6 lease vectors remain
   usable. Record actual response/status/DB evidence without pasting credentials,
   leases or envelopes into logs/issues. Do not claim Runtime execution yet.

The current CLI prepare deliberately discards its private RSA key; its synthetic
request can obtain an inspectable envelope but cannot open it or run a Product.
Actual decryptability is proven by the automated RAM-key tests above. Full
Postman preparation → Backend authorization now uses the genuine RAM-owned
Runtime session from the walkthrough. Real-environment manual acceptance remains
pending until executed; protected-start/decryption acceptance follows separately.
No temporary public key-export/decrypt endpoint is needed for acceptance.

#### Backend-to-J7 fixture handoff

Deliver an additional **v3 envelope fixture set** with this implementation; do
not leave J7 dependent on a live HTTP API or a sibling Backend checkout. Existing
v1/v2 JSON/ZIP bytes and pinned digests remain immutable. Plan's current v2 set
has no Runtime private key, so it cannot by itself prove OAEP opening in Go.

Use the deliberately public test-only RSA pair, Backend signing key, content key
and package from the existing v1 set as synthetic test inputs. Generate **new**
current fifteen-claim userId leases and new envelopes through the actual Backend
signer/encryption provider and KeyService callback, rather than reusing historical
customerId signatures. The content key must still decrypt that unchanged package;
do not attach a new random content key to the old package hash. A synthetic
wrapped-key row uses a disposable test MASTER_KEY and the existing Release-AAD
wrapping contract. No real database/account/key material is read.

The deliverable contains version/testOnly notice, fixed verification clock,
exact current request/lease/header/claims, trusted Backend public key/kid,
matching Runtime test key material, package identity/hash, expected content key,
envelope cases and a SHA-256 manifest. All private/content key material in this
fixture is **already intentionally public v1 test material**, never deployment
trust, a customer key export or a newly captured application private key.

Required cases: successful envelope; a second OAEP wrapping of the same K/lease;
wrong envelope release/session/thumbprint/algorithm; malformed Base64 and wrong
ciphertext length; corrupted ciphertext; SHA-1 OAEP ciphertext falsely labelled
as SHA-256; and nonempty-label ciphertext. Each has expected open/reject behavior
and the same signed binding context. The generator must verify the positive
lease signature, RSA opening and package GCM plaintext/hash consistency itself.
Additional wrong-private-key checks may generate a temporary key in RAM in tests.

Generate only on explicit fixture-generation invocation into a new directory,
using a focused Vitest harness with mocked shared/config, disposable test
MASTER_KEY and actual KeyService/signer providers. Do not refactor global key
initialization or require real env secrets just for generation. Ordinary tests
read accepted fixtures and never overwrite/regenerate them. Publish identical
bytes under Backend `test/fixtures/execution-authorization/v3` and Plan
`components/a2matex-runtime/j_protected_execution/fixtures/v3`, with a short README
and digest manifest. Runtime J7 will vendor and consume them in its own phase;
this Backend task edits no Runtime source. Existing CLI fixtures/prepare modes
and the accepted v2 lease-only vectors remain unchanged and offline.

### Implementation verification — 2026-11-27

- The existing module now registers one protected START controller with strict
  request/response DTOs, 201/200 replay status, safe public projection and no-store.
  The configured-prefix scoped parser enforces 32 KiB for declared and chunked JSON;
  unrelated routes retain their existing transport cap.
- The issuer reads wrappedKey/contentKeyNonce/algorithm in the existing locked
  Release projection. Actual KeyService and RSA wrapping run outside transactions;
  the final transaction checks that key snapshot before publication. Existing
  owner, receipt, replay and uncertain-commit behavior is preserved.
- 19 HTTP tests pass using real JWT verification, auth/permission guards, pipes,
  serializer/interceptor/filter and contextual logger. User/device/permission ports
  are controlled fixtures; this is not full live application/customer acceptance.
- 17 opt-in tests pass in a freshly created disposable PostgreSQL database using
  the actual feature migration, repository/transaction code, actual shared Release
  projection and KeyService. Other FK parents/eligibility ports remain controlled
  stand-ins. Success/replay/failure opening, buffer wiping, snapshot changes and
  existing reservation/commit races pass. The disposable database was removed.
- 10 existing signer checks and two envelope checks pass. The latter verify all
  11 [v3 envelope vectors](../../a2matex-runtime/j_protected_execution/fixtures/v3/README.md),
  exact signature/package hashes, RSA/GCM opening and callback cleanup. The explicit
  fixture-generation test is skipped during ordinary runs; it was run separately
  to generate the accepted set. Backend and Plan JSON copies match.
- Full ordinary Vitest: 29 files / 279 tests pass; 18 opt-in/generation tests skip.
  Build and formatting pass. Focused lint has only existing CLI unused imports and
  ProductReleaseRepository Object-wrapper warnings. Repository-wide no-emit checking
  retains the existing test/app.e2e-spec.ts missing supertest/types import; the
  production build succeeds.
- Existing CLI fixture generation and request preparation also pass without
  application configuration or database access.
- No new dependency, migration, generated client, .env, application data/permission
  seed or Runtime/Launcher source change. Customer route permission deployment,
  real signed-in customer/Release manual acceptance, Runtime J7 consumption and
  later Runtime preparation/start composition remain pending.

### 13.3 Specification review — 2026-11-27

This review is documentation/source inspection, not implementation or runtime
acceptance. Re-check after editing against the following authorities:

| Check | Resolution |
| --- | --- |
| Wire/J6 agreement | Existing fifteen userId claims and exact five-field J1 envelope are preserved; J6 remains signature verification, J7 owns opening. |
| Current issuer integration | Extend the existing issueInitial before its final transaction; never wrap a previously committed lease-only response. |
| Key source/cleanup | Real KeyService and ProductRelease fields checked; contentKeyNonce is the unwrap nonce, workflow nonce is not. Callback ownership and zeroing are explicit. |
| Transactions/replay | Snapshot fields join existing locked projections; crypto stays outside both transactions; new/replay/unknown-commit behavior and random ciphertext semantics are specified. |
| HTTP delivery | DTOs, permission setup, prefix, body parser order and safe parser-error conversion, dynamic 201/200/global wrapping, no-store and post-commit failure semantics have explicit owners and tests. |
| MVP scope | No schema/dependency/new module, remote storage read, generic crypto/idempotency framework, Runtime/Launcher change or early renewal/reauthorization behavior. |
| Acceptance | Node crypto/real transaction tests, inspectable Postman/DB steps and a self-checked Backend v3 fixture handoff are defined; Go J7/live Runtime preparation/execution remain separate acceptance. |

Implementation readiness requires these decisions and the existing reviewed
schema; no new design decision or migration is outstanding for START delivery.
Code implementation/test additions still require their own approval and the
normal Backend test-scope discussion.

## 14. Later consumers and deferred work

| Later delivery | Reuses this work | Adds later |
| --- | --- | --- |
| Runtime J6 — delivered | Signed fixtures and claim/header/time/identity contract | Already implemented; all 22 v2 cases pass, live application remains later |
| Backend START envelope/API — delivered | Existing issuer, reservations, Release wrapped key and validated session public key | Protected START route, complete envelope response and public v3 fixture handoff; deployment permission assignment and live customer acceptance pending |
| Backend renewal — implemented | Same family/current grant, receipt unique key and owner/CAS protocol | Section 15: protected renew route, unexpired base-grant guard, advancing sequence/deadlines, no envelope; live/Runtime acceptance pending |
| Backend fresh-session reauthorization — implemented | Same durable execution/family and receipt model | [Focused evidence](execution_reauthorization.md#10-implementation-evidence--2026-12-07): expired-base checks, fresh session/key, advancing grant/envelope, atomic replay/CAS and J14 fixtures; live acceptance remains downstream |
| Runtime protected execution through J13 — implemented | Signed lease/envelope, renewal and safe observation | Protected start, RAM-only loading, attempt/expiry gates, renewal acceptance and Product SSE are available; live reauthorization remains J14 |
| Launcher integration — handoff ready | Implemented preparation/START/renewal/Product observation | [Implementation guide](../../a2matex-runtime/integration/runtime_product_execution.md): transport bindings, renew and monitor without plaintext keys; Launcher code/acceptance separately owned |

RENEW and REAUTHORIZE atomically replace the exact recorded base grant. No sequence overflow, cross-customer transfer, package replacement, family recreation, deadline rollback or stale-receipt replay is permitted. Both reuse the existing schema. RENEW is implemented in section 15; REAUTHORIZE is [implemented](execution_reauthorization.md) with Runtime J14 consumption still pending.

Cloud ExecutionReport, instant offline revocation, restart-and-resume, device licensing, remote trust discovery, automatic key rotation infrastructure, administrative lease-management APIs and generic audit/outbox systems are outside this module's current scope.


## 15. Backend lease renewal implementation contract

### Overview

**Delivery:** ordered Backend renewal task, before Runtime J12. **Status:**
implemented; automated Backend/API/real-PostgreSQL checks pass. Live Customer
acceptance, deployment permission assignment and Runtime J12 submission remain pending.
This extends ExecutionAuthorizationModule. It does not introduce another module,
a third table, a migration, a dependency or a generic authorization framework.

A running Product needs a later authorization deadline without starting another
execution. Launcher sends the current family's grant identity to Backend.
Backend rechecks access, replaces that exact current grant once and returns a
new signed lease. The execution, package, session and content key stay the same.
No Release key is opened or wrapped on this path.

```mermaid
sequenceDiagram
    participant L as Launcher or Postman
    participant B as Existing Backend authorization module
    participant D as PostgreSQL
    participant R as Runtime J12 later
    L->>B: Renew with request ID and expected current grant
    B->>D: Transaction 1 checks access and reserves or resolves replay
    D-->>B: Fixed candidate or current committed replay
    B->>B: Sign fixed claims outside the transaction
    B->>D: Transaction 2 rechecks access time ownership and base grant
    alt Checks still hold
        B->>D: Update family and commit receipt atomically
        B-->>L: 201 new lease or 200 identical replay
        L->>R: Later forward lease and serverTime
        Note over L,R: Backend success alone does not renew Runtime
    else Denied expired stale or unavailable
        B-->>L: Classified error with no new grant
    end
```

The chosen approach reuses the existing two-transaction issuer, shared eligibility
and signer. A second renewal module would repeat those responsibilities. A new
lease row per renewal would require history/replay machinery that this MVP does
not need. Retain the single-family/current-grant model already approved in section 3.

### 15.1 Scope and persistence

| Resource | Renewal behavior |
| --- | --- |
| ExecutionLease | Update the existing owned family only. Never insert a family or change executionId. |
| Stable family fields | Keep id, userId, productId, entitlementId, productReleaseId, packageHash, runtimeSessionId and runtimeKeyThumbprint unchanged. |
| Changed grant fields | Fresh currentLeaseId; sequence = checked base sequence + 1; selected signingKeyId; issuedAt, refreshAfter, expiresAt and updatedAt. notBefore is derived from issuedAt. |
| ExecutionAuthorizationRequest | One existing-shape RENEW receipt per authenticated userId/requestId, with the same RESERVED/COMMITTED ownership and retention rules. |
| Other rows | No Runtime execution/device records, entitlement changes, package changes or receipt schema changes. Base createdAt/deletedAt are preserved. |

RENEW already exists in the applied operation enum. All constraints, uniqueness
including deleted rows, owner fencing, cleanup and receipt retention from section 3
remain in force. Do not regenerate schema/lock files or deploy a migration for
this task. Keep family history; normal receipt cleanup is reused unchanged.

Backend has no live Runtime completion, pause or owner-liveness channel. An owned
unexpired eligible family may be renewed even if its local run has already ended.
Do not add a Runtime call, device count, completion flag or licensing policy to
infer that state. Runtime J12 will reject use for an ended/lost-owner execution.

### 15.2 Exact API and transport

```http
POST <Backend API prefix>/execution-authorizations/{leaseFamilyId}/renew
Authorization: Bearer <Customer access token>
Content-Type: application/json
```

The path parameter and all IDs below use the existing AuthorizationId contract:
lowercase UUID v4. The closed JSON body has exactly five fields:

```json
{
  "requestId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "executionId": "55555555-5555-4555-8555-555555555555",
  "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
  "currentLeaseId": "77777777-7777-4777-8777-777777777777",
  "sequence": 1
}
```

sequence is a JSON integer from 1 through EXECUTION_LEASE_MAX_SEQUENCE, not a
string, desired next sequence or device count. A valid maximum sequence still
cannot be advanced: classify it as a business conflict, never overflow it.
Do not accept product/release/hash/public key/thumbprint, purpose, inputs,
requested deadlines, userId, entitlementId or package-directory header as renewal
input. Existing family metadata supplies resource bindings. There are no query
parameters in this API; validate supplied query fields with a closed empty schema
and the existing Zod pipe rather than silently interpreting them as input.

Reuse the existing controller, ActiveUser, permission guard, DTO validation,
serializer and configured prefix. Register the permission for
`POST <prefix>/execution-authorizations/:leaseFamilyId/renew`; the START permission
does not automatically grant access. Seed/assign it through the existing approved
permission workflow, preserving other grants and normal cache invalidation.
Do not make it public, bypass Customer eligibility or add special auth middleware.

The existing executionAuthorizationTransport is mounted at the authorization
route prefix before the global JSON parser. It must cover this nested route too:
32 KiB actual-byte limit including chunked input, safe 400/413 parser failures and
Cache-Control no-store on success/errors. Preserve other routes' parser limits.
Path/body/query schema errors are 422 through existing validation. Backend's
Express parser has its existing duplicate-key behavior; do not promise Runtime's
stricter raw duplicate-key rejection here.

**Public response:** 201 for the newly committed renewal; 200 for an identical
committed replay. The global interceptor wraps the inner result once:

```json
{
  "data": {
    "requestId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "executionId": "55555555-5555-4555-8555-555555555555",
    "authorization": {
      "lease": "<renewed compact signed JWS>",
      "serverTime": "2026-11-28T12:20:00.000Z"
    }
  },
  "statusCode": 201
}
```

The inner object is exactly requestId, executionId and authorization; authorization
is exactly lease and serverTime. No keyEnvelope, replayed flag, family row or
extra metadata is added. Keep signing algorithm/header, canonical claims and
all fifteen signed fields from section 9. Internal typed results may include
family/lease/sequence/replayed metadata to select the trusted response status.
Use the active signer for a new decision; replay uses the recorded signingKeyId.
Runtime trust must already contain any newly active Backend public signing key;
automatic discovery/rotation infrastructure is outside this delivery.

### 15.3 Admission, ownership and exact bindings

Apply the shared policy from section 6 in both decision transactions and replay:
active Customer, usable current access period, Product not deleted/suspended,
exact published non-disabled Release and matching stored package metadata/hash.
An eligible older Release is still valid; currentReleaseId is not a renewal target.

Resolve the route family only for the authenticated user, non-deleted. Absent,
foreign or deleted family returns 409 Error.AuthorizationRequestConflict without
revealing which case occurred. A successful identity lookup is not authorization:
locked/final checks must still enforce current access and grant state.

For a new decision the checked family must match route leaseFamilyId, body
executionId, runtimeSessionId, currentLeaseId and sequence. The entitlement returned
by the shared policy must have the same id as the family's entitlementId. Do not
substitute a replacement access row or silently rebind session/package/family.
Require current issuedAt not to be in the future and current expiry strictly
later than fresh database time. No expired-grant clock grace is granted by Backend.

Reuse eligibility logic while separating START-only key material validation from
the common access/Release decision. Renewal must not call KeyService.withKey,
validate a new RSA key, open wrapped content keys, encrypt an envelope, read ZIP/R2
or fetch workflow data. START must retain all its current key snapshot/final
recheck guarantees. The existing Release projection may still contain key fields;
no new renewal-specific key query/provider is required merely to avoid that.

### 15.4 Timing and advancing grant rules

Use the section 6.2 calculation with fresh PostgreSQL clock_timestamp() sampled
after acquiring locks. Do not take client dates or application-start time:

```text
i = floor(databaseNow / 1000)
e = min(i + configuredDuration, floor(currentEntitlementExpiry / 1000))
    # omit entitlement cap for permanent access
lead = min(configuredRenewalLead, floor((e - i) / 2))
candidate.issuedAt = candidate.notBefore = i
candidate.refreshAfter = e - lead
candidate.expiresAt = e
candidate.sequence = base.sequence + 1
```

Require the existing two-second minimum, maximum lifetime/timestamp bounds and
`issuedAt == notBefore < refreshAfter < expiresAt`. In addition:

- New currentLeaseId differs from the base; sequence advances by exactly one.
- issuedAt/notBefore cannot decrease from the base values.
- Both refreshAfter and expiresAt must be strictly greater than the base values.
- At final publication both the old base and new candidate must remain unexpired;
  candidate still has at least two whole seconds and fits the latest access cap.
- Never recompute signed candidate dates inside the final transaction. If they
  no longer fit, discard the unpublished candidate and fail safely.

Early renewal is allowed before refreshAfter when a next attempt needs more
budget. It is not restricted to a scheduled window. However, a same-second request
or a finite access cap can make one/both deadlines nonadvancing: return
409 Error.ExecutionAuthorizationExpired with no publication. Do not mint a
same-deadline grant, shorten deadlines or lie about successful extension.
Clients must not busy-loop on this result; only a later changed time/access
condition may permit a fresh explicit renewal while the base is still valid.

| Example with 1800-second duration / 600-second lead | Expected |
| --- | --- |
| Base issued 12:00, refresh 12:20, expiry 12:30; renew 12:20 with permanent access | Sequence 2, issue 12:20, refresh 12:40, expiry 12:50. |
| Same base; renew early at 12:05 with permanent access | Allowed: issue 12:05, refresh 12:25, expiry 12:35. |
| Same-second renewal computes the same deadlines | 409 nonadvancing; no new grant. |
| Base expiry already equals finite access expiry | 409 unless access was extended enough to advance both deadlines. |
| Base expired when final transaction gets its locks | 409; ordinary renewal cannot revive it. |
| Clock moved backward enough to decrease issuedAt | 409; no rollback of signed time. |
| Base at max integer sequence | 409 AuthorizationRequestConflict; no wraparound. |

Changing signing key does not relax the same family/session/package/time rules.
A renewed grant may be rejected by Runtime if it arrives after Runtime's existing
hard-expiry fence, even when Backend issued it earlier. Plan to renew promptly;
Backend does not promise local acceptance or automatic Resume.

### 15.5 Fingerprint, replay and supersession

Fingerprint canonical normalized renewal identity:
`{operation: RENEW, leaseFamilyId: <route>, ...validatedBody}` with SHA-256 and
existing RFC 8785 canonicalization. Include the route family to detect a changed
URL under the same retained user/request ID. Exclude authentication tokens,
serverTime, signature bytes and random output IDs. Preserve START's existing
body fingerprint so already-retained START receipts continue to match.

Shared receipt matching/reservation must accept the expected operation explicitly;
the current hardcoded START check/insert is not sufficient. Reuse the existing
unique userId/requestId key across START, RENEW and later REAUTHORIZE.

Resolve identical COMMITTED replay **before new-decision base matching**. The
original renewal request intentionally carries the old currentLeaseId/sequence;
a successful renewal changed them. Replay requires:

1. Same authenticated user, RENEW operation, route/body fingerprint, owned family
   and unchanged execution/session/resource binding.
2. Non-deleted COMMITTED receipt whose family and leaseId equal the currently
   recorded family/currentLeaseId. A later renewal or reauthorization supersedes it.
3. Current eligibility, same entitlement and an unexpired grant still within the
   current access cap. Replay does not require a newly advancing candidate.
4. Reconstruct the exact stored claims/header and sign with stored signingKeyId
   outside locks; fresh final checks confirm the same grant still owns the family.

Return 200 with the **same compact lease, sequence, grant ID and deadlines**.
serverTime may change. No family/receipt/retention update is needed on committed
replay. Missing stored signing key returns 503, never a newly signed grant with a
new kid or fresh expiry. Superseded/changed/other-operation receipt returns 409;
expired current grant returns 409 ExecutionAuthorizationExpired. Access denial
still denies replay. No historical signed grant reconstruction is supported.

### 15.6 Transactions, races and uncertain outcomes

Keep the outer service free of @Transactional and reject ambient transactions
as today. Do not put signing, waiting/retry loops or network work under DB locks.
A minimal unlocked owned-family lookup may discover Product/Release identity,
but it must not reserve the receipt or authorize the operation by itself.

**Lock order in both transactions:** Product → exact ProductRelease → Entitlement
→ existing family → request receipt. Reuse ProductLockRepository, shared Release
and Entitlement methods, existing lockLease(executionId) and lockReceipt. Compare
the locked family with the route/discovered identity; do not lock the family first
then attempt the Product locks. This preserves START's order and avoids a new
lock inversion. An unlocked receipt probe may classify changed retained requests
before looking up another resource; locked checks remain authoritative.

| Stage | Required actions |
| --- | --- |
| Transaction 1 | Recheck business eligibility; lock/match owned family and receipt. Resolve committed replay first. Otherwise check base identity/expiry/overflow; reserve/reclaim RENEW intent with existing owner deadline; calculate one fixed candidate and remember the exact base in RAM. |
| Outside transactions | Sign candidate claims, or reconstruct/sign the replayed current grant. No key envelope work. |
| Transaction 2 | Acquire same locks; resample DB time; recheck user/access/resource/bindings, matching fingerprint, owner and reservation deadline. For a new grant require the exact old base still current and unexpired, validate fixed candidate and conditional-update family, then COMMIT receipt in the same transaction. For replay require the same recorded signed grant still current and valid, with no writes. |
| Return | Return only after confirmed commit. HTTP 201/200 comes from internal replay metadata, not caller input. |

The new repo family update must condition on family/user/execution/session,
non-deleted row and expected currentLeaseId/sequence, updating only the allowed
grant fields. Check affected count equals one. Expected base/candidate values
live in service RAM, not new receipt columns. Family update and receipt commit
roll back together on a guard failure before commit. Unknown commit outcomes
are handled separately below; never assume a missing acknowledgement proves
rollback. Fresh access cap is checked while the Entitlement row is locked.

Use exact receipt ID/state/owner predicates for cleanup. A late failed signer
must not release a reclaimed reservation. A lost commit acknowledgement is an
uncertain outcome: return unavailable if it cannot be confirmed; do not compensate
by restoring/deleting the family or erasing a COMMITTED receipt. An identical
retry resolves the receipt/current family. Transport cancellation/lost response
after commit does not undo the decision.

| Race | Expected result |
| --- | --- |
| Same user/request/body concurrently | At most one commit. Contender gets 503 while reservation is active, or 200 once the winner is committed. |
| Different request IDs, same expected base | At most one sequence increment; loser is 409 stale-base conflict. |
| First renewal replay races a later renewal | Return first grant only if still current at its final guard; otherwise 409. A response already in transit cannot be recalled. |
| Same request ID changes route family/body/operation | 409; no second operation or cross-family disclosure. |
| Expiry/access revocation occurs while signing | Final check denies; no new grant publishes. |
| Ownership deadline expires/reclaimed while signing | Old candidate cannot publish; old cleanup cannot affect the winner. |
| Response lost after family/receipt commit | Identical retry returns 200 current result, without another increment. |
| START replay after renewal | 409 superseded receipt; never regenerate the initial envelope to revive an old grant. |

### 15.7 Errors, observability and bounded work

Reuse section 10 exceptions and the Backend error wrapper, not Runtime error DTOs.
Missing/foreign/deleted family, wrong base/session/execution, overflow and changed
or superseded receipt use 409 AuthorizationRequestConflict. Actual expiry,
insufficient/invalid/nonadvancing lifetime use 409 ExecutionAuthorizationExpired.
Current access denial uses 403 ExecutionAuthorizationDenied; exact disabled or
unavailable Release uses 404 ProductPackageUnavailable. Disabled signer, busy/lost
reservation, DB/signing failure or missing replay key uses 503
ExecutionAuthorizationUnavailable. No raw provider/SQL/OpenSSL data reaches users.

Use existing ERROR request/feature logs with safe operation, fixed reason,
request/execution/family IDs, base sequence and duration where useful. Reasons
should distinguish renew validation, reserve, sign, commit, stale base,
nonadvancing deadline, expiry and owner loss. No request/response bodies, compact
leases, signing secrets, input values or key material in logs. Keep constants in
the existing shared constants file; reuse all existing limits and timers.

Work per request is bounded: minimal identity discovery, two short transactions,
one Ed25519 signature and fixed selected-row updates. No database operation per
device/node, periodic family scan, per-lease background timer, polling lock wait,
new retry scheduler, cloud callback or new caching layer. Current receipt cleanup
already handles RENEW rows by state/retention and remains the sole cleanup job.

### 15.8 Concrete implementation map

Paths below are relative to a2matex-be. Reuse existing files/providers; the symbols
are responsibility names, not permission to introduce another abstraction layer.

| Existing file | Change |
| --- | --- |
| src/routes/execution-authorization/execution-authorization.model.ts | Closed RenewalAuthorizationRequest/renew route-ID and empty-query schemas, renewal-only output schema and typed service result. Reuse AuthorizationId and shared sequence bounds; do not make START keyEnvelope optional. |
| execution-authorization.dto.ts in the same folder | Add DTOs generated from those schemas using existing createZodDto. |
| execution-authorization.controller.ts | Add renew action to existing controller, validated Param/Body/Query and ActiveUser. Strict lease/serverTime projection, 201/200, Swagger and existing no-store transport. |
| execution-authorization.service.ts | Add renew use case. Share common eligibility/timing/replay ownership checks, retain START-specific RSA/key/envelope work, and orchestrate reserve → sign → guarded commit. |
| execution-authorization.repo.ts | Add minimal owned family lookup and conditional family advance; pass operation into existing reserve. Reuse transaction-aware Prisma, locks, receipt commit/reclaim/release and clock. |
| Existing signer and shared constants | Reuse sign/claimsForGrant and bounds. No crypto provider, algorithm or protocol version change. |
| Existing permission registration/seed mechanism | Include nested POST route and assign its permission through approved environment setup. No new role or automatic broad access. |
| Existing tests in this module | Extend controller, signer/service/envelope and disposable PostgreSQL suites. Existing START/CLI/download/package regressions remain required. |

main.ts already mounts the authorization transport at the route prefix; verify
nested route behavior before adding redundant middleware. Module wiring should
need no new providers/imports. Schema, KeyService, Product download and Runtime
code are outside this Backend task unless a demonstrated defect needs separate
approval. Avoid refactoring unrelated START behavior for symmetry alone.

### 15.9 Required verification and J12 handoff

Use focused tests in the existing suites/fixtures. Focused additions were approved before code work as required by Backend
AGENTS.md. Verification evidence is recorded below; no live database mutation
or migration deployment was performed. Tests requiring PostgreSQL use the
existing disposable database approach, never the user's configured business data.

| ID | Acceptance criterion |
| --- | --- |
| RN-01 | Eligible renewal gives 201, correct single data/statusCode wrapper, exact lease/serverTime output and no-store; actual Ed25519 verification succeeds. |
| RN-02 | One family preserved; sequence +1/new lease ID, both deadlines advance, stable user/entitlement/Product/Release/hash/session/thumbprint and no envelope/key access. |
| RN-03 | EARLY renewal works before refreshAfter when deadlines can advance; no scheduled-window or device licensing restriction. |
| RN-04 | Exact 200 replay works with the request's old base values, produces byte-identical JWS, fresh allowed serverTime, no increment/write/retention extension. |
| RN-05 | Missing/foreign/deleted family and wrong execution/session/base fail safely; no family existence disclosure. |
| RN-06 | Changed body/URL family or reused START requestId conflicts; overflow does not mutate rows. |
| RN-07 | Locked time boundaries cover same-second/nonadvancing deadlines, finite cap, shortened/extended access, two-second minimum, future base time, base expiry during signing/final lock wait and backward clock. |
| RN-08 | Current user/Customer/entitlement/Product/Release denial is checked at reservation, final publication and replay. ARCHIVED access and eligible older Release behavior remain unchanged. |
| RN-09 | Same-ID concurrent requests publish once; different-ID same-base requests have one winner. Use real PostgreSQL transactions and inspect persisted family/receipts. |
| RN-10 | Signing failure, lost/reclaimed reservation and late cleanup do not publish or modify another owner's grant. Exact-owner predicates are exercised. |
| RN-11 | Family update/receipt commit roll back together on guard failure. Lost commit acknowledgement/HTTP response resolves via identical replay, with no compensating family rollback. |
| RN-12 | Replay racing a newer renewal conflicts at final guard; superseded START and earlier renewal receipts cannot reproduce old grants. Missing replay key returns 503 without mutation. |
| RN-13 | Actual auth/permission/controller stack covers 401/403, strict path/body/query, 422 types/extra fields, malformed 400, nondefault prefix, declared/chunked 32 KiB cap and no-store on errors. |
| RN-14 | KeyService/unwrap/RSA encryption are never called by new or replayed renewal. Existing START envelope opening, key snapshot, replay and cleanup tests still pass. |
| RN-15 | Controller/service/error logs expose no bodies, compact leases, PEM or key material. New constants use the existing shared location. |
| RN-16 | Actual renewed signed claims agree with Runtime J6 renewal predicates: same bindings, larger sequence/new grant ID, nondecreasing issue/notBefore, strictly advancing refresh/expiry. |

Reuse the existing v2 valid-renewal predicate cases but do not edit frozen v2/v3
fixtures. Supply a small new renewal fixture set under
`test/fixtures/execution-authorization/renewal/`, mirrored under Runtime Plan
`j_protected_execution/fixtures/renewal/`, with a manifest/README and public test
trust only. Generate it from the actual renewal use case/signer using isolated
synthetic public identities and fixed clock. It should cover initial → renewal,
identical current replay, a second advance that supersedes the first, and expected
API failures for stale/expired/nonadvancing bases. Denial cases have no invented
successful signed output. Never commit test private signing keys or live grants.

Fixture metadata records clocks, previous/current lease bindings and expected
outcomes so J12 can consume it without reconstructing Backend internals. Verify
canonical signatures/digests and copy identity. Existing J6 predicate agreement
is not a claim that Runtime's public renewal endpoint exists; its implementation
and acceptance belong to J12.

### 15.10 Manual API verification after implementation

The existing [unified protected Product walkthrough, Appendix F](../../a2matex-runtime/integration/protected_execution_manual_test.md#appendix-f-test-backend-renewal-before-runtime-submission-is-available)
now contains the exact renewal Postman request, public-signature comparison
helper, scoped SQL and negative cases. No separate guide was created. Real
Customer manual acceptance remains pending and follows this order:

1. Reuse a real Runtime preparation and Backend START authorization from that
   guide. Keep the same running Runtime and a dedicated test Product/access.
   Save initial signed claims/expiry and safe family metadata. Backend renew can
   be tested before J12 without starting another local execution.
2. Obtain leaseFamilyId, leaseId and sequence from the latest saved Backend signed
   lease claims (the optional public verifier also prints these). Decoding alone
   is not signature verification; use the guide's verifier if independently
   checking trust. Customer auth, ownership and base checks remain authoritative
   in Backend. Public snapshots currently expose family/sequence but not leaseId;
   do not add leaseId or another lookup endpoint merely for the test.
3. Create a new fixed RENEW_REQUEST_ID distinct from prior authorization/start/
   preparation IDs. Save
   the exact route/body with the last committed currentLeaseId/sequence. Wait
   beyond the original issue second and verify expected advancing dates; normal
   scheduled renewal uses refreshAfter. Send the section 15.2 request with Customer
   Bearer and no local-directory header. Expect HTTP/statusCode 201 and only
   lease/serverTime authorization.
4. Verify signature/unchanged bindings/new leaseId/sequence +1 and both advancing
   deadlines. The initial-grant-only optional verifier asserts sequence 1; do not
   treat that assertion as a failed renewal. Use Appendix F's separate readable
   verify-renewal.mjs helper with the previous/new Backend responses and public trust.
5. In DataGrip run the read-only evidence queries below, replacing safe IDs.
   Expect one unchanged family identity and one COMMITTED RENEW receipt pointing
   at its new currentLeaseId, with owner/reservation cleared. No envelope/token
   columns, access mutation or extra family rows appear.
6. Resend the identical request before expiry: expect 200 and identical signed
   lease/deadlines. Then use a new request ID with stale base: expect 409 and no
   additional family advance. For another genuine renewal, use the latest grant's
   base values and a new request ID after time has progressed enough.
7. Test dedicated access denial, expiry/nonadvancing cap, concurrent requests,
   changed-route/body and missing permission as in RN criteria. Never edit shared
   signing/access settings to produce a failure. Record unavailable cases as
   Not run with reason; restore dedicated access through normal APIs.

```sql
SELECT id, "executionId", "userId", "productId", "entitlementId",
       "productReleaseId", "runtimeSessionId", "runtimeKeyThumbprint",
       "currentLeaseId", sequence, "signingKeyId", "issuedAt", "refreshAfter", "expiresAt"
FROM "ExecutionLease"
WHERE id = '<LEASE_FAMILY_ID>'::uuid AND "userId" = '<USER_ID>'::uuid;

SELECT id, "requestId", operation, state, "leaseFamilyId", "leaseId",
       ("ownerToken" IS NULL) AS "ownerReleased", "reservedUntil", "retainUntil"
FROM "ExecutionAuthorizationRequest"
WHERE "userId" = '<USER_ID>'::uuid AND "requestId" = '<RENEW_REQUEST_ID>'::uuid;
```

A 201 Backend renewal **does not update Runtime's current authorization**. Before
J12, do not POST it as a new Product start, repeat preparation, overwrite the
session key or expect an existing run's original expiry to change. After J12,
Launcher forwards the inner renewal authorization to the planned local
`POST /product-runs/{runGroupId}/authorization/renew` with its own fixed local
mutation request ID and current session. J13 signals/Launcher integration/expiry
acceptance follow later; this task adds no Runtime or Launcher routes.

### 15.11 Specification readiness review — 2026-11-28

| Review question | Resolution |
| --- | --- |
| Existing authority or new spec? | Extend this existing module spec; section 15 is the renewal delivery entry point. |
| Schema sufficient? | Existing family, RENEW enum, owner receipt, Base fields and unique keys suffice; no migration. |
| Existing-code gaps resolved? | reserve/matchReceipt now take operation; service renew, owned-ID lookup/CAS, renewal DTOs/output/controller are implemented in the existing files. START output still requires its envelope. |
| Responsibility repeated? | Common access/claims/time/signing/receipt behavior reused; START-only Release-key/RSA work excluded from renewal. No second module/key service/session manager. |
| Runtime compatibility? | J1 wire shape and J6 predicates are preserved and checked by the new public fixture tests; Runtime J12 endpoint consumption remains separate and pending. |
| Race/expiry/replay ambiguity? | Locked base at both decisions, old-value committed replay before base check, fixed candidate/final cap validation, exact-owner cleanup and unknown-commit behavior specified. |
| Scale/MVP boundary? | Bounded per-request DB/signing work; no per-device/step loop, family-history table, cloud callback or new scheduler. |
| Acceptance runnable now? | Automated Backend/API/PostgreSQL checks pass and public fixtures/manual renewal instructions are delivered; real Customer/environment acceptance and Runtime application are still pending. |


### 15.12 Implementation and verification evidence — 2026-11-28

- Added renew to the existing controller/service/model/DTO/repository files. The
  prefix-scoped existing parser handles nested requests; controller decorators
  allow the existing permission seed to discover the route without seed changes.
- Common resource eligibility, grant-time calculation, receipt reservation and
  safe failure handling are shared. START preserves its exact RSA/key-envelope
  path and final key snapshot checks. Renewal/replay calls no key-opening provider.
- Family updates use conditional Prisma updateMany and the existing caller-owned
  transaction. Current-grant replay is resolved before stale-base checks. No
  schema, migration, dependency, generated file or environment-secret change.
- Full `npm test -- --reporter=dot` with the disposable authorization test database:
  **30 test files passed; 334 tests passed, 2 optional fixture generators skipped**.
  This includes actual PostgreSQL row-lock/uniqueness/CAS/rollback/owner tests and
  the real HTTP auth/permission/serializer stack with controlled service responses.
  Eligibility ports in PostgreSQL tests use existing controlled fixtures; this is
  not a live signed-in Customer/deployed-database acceptance claim.
- Actual-service fixture-generation run: **4 focused files passed, 86 tests passed,
  1 unrelated optional v3 generator skipped**. Six public renewal cases were
  generated from real issuer/renewal transactions. The pinned subsequent fixture
  test verifies signatures, closed DTOs, stable binding/time/sequence predicates.
  Backend/Plan fixture bytes match; frozen v2/v3 fixtures remain untouched.
- `npm run build` passes. `npm run lint` exits successfully with existing warnings;
  no warnings from changed renewal implementation/test files. Formatting and
  `git diff --check` pass. Manual-guide JSON/templates, links, helper syntax and
  the public renewal-verification helper were checked separately.
- The existing unified manual guide and Launcher API inventory distinguish
  available Backend renewal from unavailable local Runtime renewal submission.
  No Runtime/Launcher source was edited. No permission seed was executed against
  the user's database. Live Customer/real-package/manual Windows acceptance and
  actual Runtime deadline extension remain pending their integration steps.
