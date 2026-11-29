# J10 — Session-preparation API

## Overview

J10 lets Launcher prepare an installed Product for authorization after the customer
confirms Run. It exposes J5's existing session service as
`POST /api/v1/product-sessions`. Runtime checks the selected encrypted package,
creates temporary execution/session identities and an RSA key pair, and returns
the public information Launcher needs for the Backend authorization request.
Preparing a session does not authorize, decrypt or execute a workflow.

This phase also loads the approved production trust settings, validates them with
J6, and attaches the session service to the owned Runtime process lifecycle.
Without enabled, valid trust, session preparation is unavailable; existing
Development APIs and package-schema inspection continue to work.

```mermaid
sequenceDiagram
    participant L as Launcher native client
    participant H as Authenticated local API
    participant S as J5 session service
    participant P as J3 package verifier
    L->>H: POST product-sessions with frozen installed selection
    H->>H: Check local Bearer, transport and configured trust
    alt Invalid request or unavailable feature
        H-->>L: Fixed safe error; no preparation
    else Preparation available
        H->>S: Prepare using request context
        S->>P: Verify new package selection
        P-->>S: Verified encrypted capture or classified failure
        S->>S: Create or replay owner-bound pending session
        S-->>H: Safe prepared fields and internal replay indicator
        H-->>L: 201 new or 200 pending replay
    end
    Note over L,S: Owner stop cancels preparation and releases pending material
    Note over L,H: Backend authorization exchange is manual acceptance next; protected start is J11
```

**Status: implemented and verified on Linux — 2026-11-27.**
J5–J9 internal services are implemented. This document specifies HTTP, trust
configuration and process composition only. REAUTHORIZE's wire shape is decoded,
but its live-run source remains absent until J14; no customer execution becomes
available through this endpoint.

Read with [J1 preparation and identity](j1_production_contracts.md#41-prepare-a-session-and-establish-identity-before-admission),
[J5 session ownership](j5_authorization_sessions.md),
[J6 trust verification](j6_lease_verification.md),
[J9 integration boundary](j9_authorization_gate_hard_expiry.md#13-concrete-j11-handoff-and-later-extensions),
[owned Runtime integration](../integration/managed_runtime.md), and the
[ordered implementation plan](../../../phase_j_implementation.md).

## 1. Delivery boundary and pre-J10 gaps

| Area | Baseline before J10 | J10 change |
| --- | --- | --- |
| Pending sessions | `productsession.Service.Prepare`, bounded RAM receipts, key generation, expiry and one-time transfer already exist. | Compose one service per process; use it instead of a second HTTP-owned session map. |
| New versus replay | Prepare currently returns only Prepared; identical pending replay returns the same public result. | Add a private-JSON per-call replay indicator so HTTP can reliably choose 201 or 200. |
| Package selection | J2/J3 accept the encoded directory and two-segment reference, derive manifest Release identity and verify an expected ZIP hash. | Forward the approved selection unchanged; no filesystem/parser/hash implementation in the handler. |
| Signing trust | J6 validates supplied Ed25519 keys/skew, but production settings are absent from Config and process composition. | Load the J1 settings and construct one trusted J6 Verifier at startup when enabled. |
| Local API | J4 inspection uses the common authentication, request logging, no-store response and error envelope. | Add a sibling product-sessions handler and one router registration. |
| Process owner | Supervisor owns component startup, readiness, cancellation and reverse shutdown. | Start/drain J5 as a named component before HTTP/readiness when enabled. |
| Protected engine owner | J9 is internal; real owner/dispatch/continuation adapters are still J11. | Do not install or simulate those adapters in J10. |

No new dependency, database migration, session table, Backend client, polling
endpoint, key-export endpoint or global Production mode is required. In
particular, preparing a session does not query devices, reserve a running group,
consume J5 material or write execution/event/artifact records.

## 2. Endpoint and strict transport

| Property | Contract |
| --- | --- |
| Method/path | `POST /api/v1/product-sessions`, registered inside the existing `/api/v1` group. |
| Authentication | Existing exact local Bearer authentication; the Backend access token cannot substitute for it. |
| Content-Type | Exactly one `application/json`, optionally `charset=utf-8`, following J4 parsing. |
| Directory | Exactly one `X-A2MaTeX-Package-Directory`, following existing encoded-directory validation. |
| Query | No query, including an explicit empty trailing `?`. |
| Content encoding | No nonempty Content-Encoding; no gzip/ZIP HTTP request body. The package is read from disk. |
| Body bound | New shared `ProductSessionRequestMaxBytes = 4 * 1024`; enforce for declared and streamed/chunked bodies. Header bounds remain separate. |
| Response | Bare JSON DTO or existing `{error:{code,message,retryable}}`; `Cache-Control: no-store`; no Backend `data` wrapper. |

Reject absent bodies, invalid UTF-8/JSON, trailing JSON values, root arrays/null,
duplicate decoded keys, unknown keys, incorrect types and missing/empty required
strings. Check duplicates/closed keys at **both** root and nested package levels;
ordinary struct unmarshalling alone does not supply that contract. Escaped aliases
of the same decoded property count as duplicates. Do not log offending values.

Reuse J4's strict parsing approach and the common response helpers. Keep decoding
local to the new handler unless a small existing helper genuinely fits; do not
refactor all APIs into a new generic decoder framework for this endpoint.

After local authentication, process transport/selection errors before the
disabled-feature response. A well-formed request with disabled preparation is
503. Authentication still precedes reading/validating the protected body.
Selection validation may call pure ResolveLocation; it must not open the file or
create a receipt/key while feature availability is being checked.

## 3. Request DTO and installed selection

### 3.1 START

```json
{
  "requestId": "33333333-3333-4333-8333-333333333333",
  "purpose": "START",
  "package": {
    "packageRef": "11111111-1111-4111-8111-111111111111/package.a2m",
    "packageHash": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "launcherVersion": "0.1.0"
  }
}
```

This root has exactly three fields. `runGroupId` is forbidden for START, including
null or empty values. Runtime allocates executionId; it is never a request field.

### 3.2 REAUTHORIZE wire shape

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

This root has exactly four fields. The requested group ID must be a canonical
lowercase UUID v4. In J10 compose J5 with a nil ReauthorizationSource: a new,
otherwise valid request reaches J5's existing invalid-execution-state rejection
before package verification/key generation. Do not implement a fake eligibility
source from SQLite PAUSED alone. J14 will supply live authorization-expired owner
state and its revision. Retained/in-progress receipts still obey J5 ordering;
replaying a failed request is not a promise of the same initial error forever.

### 3.3 Field rules and source

| Field | Rule/source |
| --- | --- |
| requestId | Canonical lowercase UUID v4, fresh for one explicit preparation intent. Keep unchanged for a retry of that intent in the same Runtime process. |
| purpose | Exact START or REAUTHORIZE; no aliases or case folding. |
| packageRef | Exactly `<productId>/<fileName>.a2m`, using `/` on the wire. Reuse J2's canonical Product UUID and safe filename checks. A renamed file is valid; Release folders/IDs are not accepted. |
| packageHash | Exact lowercase 64-hex SHA-256 of the selected ZIP bytes, normally the packageHash returned with J4's current form/schema. |
| launcherVersion | Launcher's actual numeric version, validated by existing package/session contracts. |
| runGroupId | REAUTHORIZE only; the existing execution identity, never a new client-selected execution ID. |

Do not send a separate productId, releaseId, previousLeaseFamilyId, Runtime
version, key, lease, workflow, schema, device list or input values. The Product ID
comes from packageRef; Release/version come from the verified manifest.

The package hash is a **local selection binding**, not a comparison against the
Backend's newest Release. It ensures the bytes prepared are the bytes whose form
the customer used. An older eligible installation remains usable. Replacing or
repacking its ZIP after inspection causes a hash mismatch; refresh the form and
make a new explicit preparation intent. Never silently substitute a new hash.

### 3.4 Directory header on Linux and Windows

The header names the selected products root; the Product subfolder belongs in
packageRef. Use the existing one-pass UTF-8 percent decoding and native path
validation; do not expand environment variables or interpret shell syntax.

| Host | Directory selected by Launcher | Header value |
| --- | --- | --- |
| Linux | `/home/dino/Documents/a2matex/products` | `%2Fhome%2Fdino%2FDocuments%2Fa2matex%2Fproducts` |
| Windows | `C:\Users\Admin\OneDrive\Documents\a2matex\products` | `C%3A%5CUsers%5CAdmin%5COneDrive%5CDocuments%5Ca2matex%5Cproducts` |

The resulting local file is `<root>/<productId>/<fileName>.a2m`; sibling Launcher
files are allowed. Fully qualified UNC selections follow existing Windows rules.
Reject missing/repeated/malformed headers, control characters, relative or device
namespace paths, traversal and the old three-segment package reference.
Launcher resolves the OS Documents location and makes cloud-backed files locally
readable; Runtime does not download OneDrive placeholders.

## 4. Success DTO, HTTP status and service seam

New preparation returns **201 Created**. Identical still-pending replay returns
**200 OK** with byte-equivalent public fields and the original deadline/key.

```json
{
  "requestId": "33333333-3333-4333-8333-333333333333",
  "purpose": "START",
  "executionId": "55555555-5555-4555-8555-555555555555",
  "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
  "runtimePublicKey": "<canonical padded Base64 DER SubjectPublicKeyInfo>",
  "runtimeKeyThumbprint": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
  "previousLeaseFamilyId": null,
  "package": {
    "productId": "11111111-1111-4111-8111-111111111111",
    "releaseId": "22222222-2222-4222-8222-222222222222",
    "version": "0.1.0",
    "packageHash": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  },
  "expiresAt": "2026-11-27T12:05:00.000Z"
}
```

Example IDs, hashes, key text and time illustrate shape; successful manual tests
must use the actual selected package/hash and returned public key. Keep the
existing nine public fields and four PublicPackage fields exactly. There is no
Location URI, session-read API, receipt token or private owner-generation field.

The session ID and execution ID are different UUID v4 values. The eventual group
ID equals executionId, but no group exists yet. previousLeaseFamilyId is explicit
null for START. J14 later returns the known family for eligible REAUTHORIZE.
The RSA public key is 3,072-bit SPKI Base64, not PEM or PKCS1; use J5's existing
encoding/thumbprint. Private key material never leaves Runtime.

expiresAt is the existing UTC millisecond timestamp. Its monotonic lifetime is
300 seconds **from J5's reservation**, not from response delivery; verification
and RSA work consume that lifetime. HTTP replay never refreshes it.

### 4.1 Minimal new/replay indicator

Keep the existing single public Prepare method and its Prepared return type.
Extend Prepared with `Replayed bool` tagged `json:"-"`, used only as per-call
metadata. A new successful publication returns false. The still-pending replay
branch sets true on its **returned copy**, after J5's existing final pending/owner
checks. Do not change the stored original public receipt or fingerprint.

The API maps false to 201 and true to 200, then serializes an explicit public
response DTO (or a reviewed alias preserving the exact same JSON). This avoids
both an HTTP replay cache and a racy Lookup-before-Prepare probe. Existing service
tests comparing full Prepared values must compare the public fields separately
and assert this per-call distinction. All public JSON remains unchanged.

Use a narrow HTTP Preparer interface with the existing Prepare signature.

```go
type PackageSelection struct {
    PackageRef      string `json:"packageRef"`
    PackageHash     string `json:"packageHash"`
    LauncherVersion string `json:"launcherVersion"`
}

type PrepareRequest struct {
    RequestID  string                          `json:"requestId"`
    Purpose    constants.ProductSessionPurpose `json:"purpose"`
    RunGroupID *string                         `json:"runGroupId,omitempty"`
    Package    PackageSelection                `json:"package"`
}

type Preparer interface {
    Prepare(context.Context, productsession.Request) (productsession.Prepared, error)
}
```

The duplicate-aware decoder enforces field presence/purpose/null rules before
constructing this DTO; pointer omission is not permission to accept JSON null.
Map directory headers separately to Request.DirectoryHeaderValues and package
fields to J5's flat Request. Keep semantic selection checks in J5 as well; the
HTTP boundary validates DTO syntax, it does not replace the trusted service gate.

Do not call Lookup, Consume, Material.Use, key-envelope opening, workflow loading,
the J9 gate or run admission from this handler.

## 5. Replay, failures and client intent

J5 remains the sole authority for receipt identity, capacity and lifetime.
Preparation receipts are scoped to process owner generation and purpose;
requestId is not a global shared key across Backend authorization and start.

| Retained state / request | HTTP result and effect |
| --- | --- |
| New valid intent with capacity | Verify package and create session; 201. |
| Same purpose/requestId, normalized root and selection; still pending | 200 original public result; no filesystem re-read or new RSA key. |
| Same scoped ID but changed root/reference/hash/version/group | 409 IDEMPOTENCY_CONFLICT before new package/key work. |
| Identical request while its preparation is in progress | 409 RUNTIME_BUSY; no queue, waiter or second generator. |
| Another preparation owns the one expensive-work permit | 409 RUNTIME_BUSY. Existing completed pending replay still works. |
| Four preparing/pending sessions or 256 retained receipts | 409 RUNTIME_BUSY without eviction of live identity. |
| Retained expired, consumed or failed intent | 409 AUTHORIZATION_SESSION_UNAVAILABLE; do not create new keys under that retained ID. |
| Receipt retention has elapsed or process has been replaced | No durable replay guarantee. Launcher must not treat an old ID/result as the same intent/session. |

Normalize the root with existing pure selection logic; different percent-escape
spellings of the same native normalized root are not different installations.
Do not resolve a replay through current package contents or the Backend's current
Release. Existing J5 reauthorization eligibility rechecks remain unchanged.

On an HTTP timeout/disconnect, keep the request ID and exact frozen selection.
Probe readiness of the same owned process, then retry that preparation intent
when appropriate. A response-write failure after J5 publication does not undo a
pending session; the lost reply is recovered by its same-process replay.
Cancellation before successful publication retains J5's cleanup/tombstone rules.
The handler must not promise that an interrupted request always created nothing.

After process replacement, do not silently re-prepare an uncertain old start as
though it were a continuation. Later J11 saved-start reconciliation owns that
ambiguity. Only explicit fresh intent uses new prepare/authorization/start IDs.
There is no session listing/delete API; unused pending material expires normally.

## 6. Production configuration and startup trust

Add ProductionConfig to the existing Config and existing Viper loading path.
Do not introduce another config file loader, command-line mode or network trust
discovery. The following names/defaults are already fixed by J1:

| Setting | Default / rule |
| --- | --- |
| production.authorization_enabled | Boolean false. It controls feature availability, not whether verification may be bypassed. |
| production.verification_keys | Map of allowed kid to Ed25519 SPKI PUBLIC KEY PEM. Required and nonempty when enabled; J6.New validates exact key format and identifiers. |
| production.clock_skew | Go duration 30s; range 0s–30s. Future issuance/not-before tolerance only; never hard-expiry grace. |

Illustrative config for the existing `--config <path>` option:

```yaml
production:
  authorization_enabled: true
  verification_key_files:
    execution-test: keys/execution-test.public.pem
  clock_skew: 30s
```

`verification_key_files` maps exact signing IDs to Ed25519 SPKI PUBLIC KEY PEM
files. Relative paths resolve from the selected configuration file's directory;
files are read once at startup. Legacy inline `verification_keys` remains supported,
but nonempty inline and file maps cannot be combined. See the
[Backend key setup guide](../../../../a2matex-be/docs/execution-authorization-setup.md).


The production section is loaded from YAML/JSON files while preserving exact
case-sensitive signing kid names; Viper normally lowercases nested map keys.
Only YAML (`.yaml`, `.yml`) and JSON (`.json`) configuration files are accepted.
Production trust must be supplied through the selected file;
application environment overrides are ignored. Malformed file values still reject.
The already required yaml.v3 module supplies this typed section decode; no new
dependency or separate configuration source is installed.

Use a deployment-approved public key or a
clearly synthetic test key; never copy Backend private signing keys into Runtime.
No real config/env file or deployed trust is changed by spec creation.

Config precedence is explicit applicable CLI override, file, then defaults.
No environment variable can enable authorization, replace trust or change skew.
Reject malformed/duplicate map entries and nonstring values without echoing the
payload. File loading must preserve the typed map/J6 policy.

Preserve strict unknown-field decoding. Do not accept arbitrary coercions such as
a string-valued YAML authorization_enabled. Viper map-section handling must not
hide misspelled/unknown production settings or invalid empty values. Validate
duration syntax/range and structural types before publishing config. Disabled
trust may omit the map; unused key contents need not be cryptographically parsed
while disabled, but malformed config structure still fails loading.

### 6.1 Composition and availability decision

Provide one `*executionlease.Verifier` through a small composition-root provider:
return nil when disabled, otherwise call existing J6.New with the typed keys/skew.
Failure when enabled aborts startup **before** HTTP binding and readiness
publication. Never silently downgrade an enabled invalid trust configuration.
Retain the constructed verifier in the composed handler/dependency graph so J11
can reuse the same process trust; do not construct a probe token or call Verify
from this preparation endpoint.

Compose one J5 Service using the existing J3 verifier, nil reauthorization source
and Runtime logger. The handler receives the Preparer and the constructed
verifier/availability dependency; a nil verifier means disabled and returns the
fixed 503 after strict request validation. The nonnil verifier comes only from
the trusted composition provider, never caller keys or request headers.

When disabled, the service may be constructed for the common Wire graph, but do
not start its reaper/component. No RSA work or pending session can occur. J4
inspection, Development validation/compilation/runs and existing reads retain
their availability. Do not add production fields to runtime-info in this phase.

## 7. Runtime owner lifecycle, cancellation and readiness

When enabled, add the J5 service as named supervisor component `product_sessions`
after the existing execution lifecycle component and before local_http_server.
Readiness publication remains last. The exact same service instance must be used
by the HTTP handler and later internal consumers; no per-request service/Start.

Startup validates config/J6 trust during composition, then starts J5 with the
Runtime owner context. A session-component failure prevents readiness and uses
existing startup rollback. Its normal component-ready log contains no keys,
package paths or prepared/session payload. Disabled mode must not log this
component ready as though it had started.

For HTTP Prepare, pass the request context. J5 already links each call to owner
cancellation; published pending material belongs to the process owner, not to the
request. Do not create a detached request worker or retain the Gin context.
Do not add an independent HTTP-session lifetime timer.
After Prepare returns, recheck request cancellation before writing success.
Preserve any already-published pending session for replay; do not undo publication
because the connection disappeared. Do not attempt a second response after a
failed/disconnected write.

Use existing owner-stop cancellation and supervisor reverse shutdown: discovery
withdraws, HTTP stops accepting/drains, and the session component fences operations,
stops its reaper, closes owned pending material and joins preparation epilogues.
Actual owner cancellation may reach J5 before HTTP finishes draining; that is
expected. Preserve the existing shutdown deadline and error propagation.

RSA generation itself is synchronous and not forcibly cancellable; J5 checks
cancellation around it, limits it to one, wipes the candidate and joins before
reporting cleanup complete. Do not abandon a generation goroutine to fake a fast
shutdown. A missed overall shutdown bound uses existing Runtime failure/exit
behavior and is reported honestly.

No SQLite record, connection-file secret, new key file or session receipt is
written by preparation. Process exit discards all pending authorization state.
Do not replace existing local Bearer creation or private managed readiness with
the new runtimeSessionId; they are distinct mechanisms.

## 8. Public errors and contextual logging

All rows use the existing A6 envelope, with retryable **false** for this endpoint.
Client-directed, same-process preparation replay is a separate decision from
automatic HTTP retries. Use fixed shared strings/constants and preserve safe
OperationError context for the request logger.

| Cause | HTTP / code | Fixed message |
| --- | --- | --- |
| Missing/invalid/repeated local Bearer | 401 UNAUTHORIZED | Existing `local session token is missing or invalid`. |
| Transport, purpose/UUID/hash/version, selection/location invalid | 400 INVALID_REQUEST | Existing `request is invalid`. |
| Body exceeds 4 KiB | 413 PAYLOAD_TOO_LARGE | Existing `request payload is too large`. |
| Disabled preparation, package temporarily unreadable, request/owner cancellation or deadline when a response is still writable | 503 INTERNAL_ERROR | Existing `internal server error`. |
| ErrProductPackageNotFound; future unknown reauthorization target | 404 RESOURCE_NOT_FOUND | Existing `resource was not found`. |
| ErrProductPackageInvalid or ErrProductPackageIncompatible | 422 VALIDATION_FAILED | J1 Product message `Product package could not be used.` |
| ErrProductSessionBusy | 409 RUNTIME_BUSY | `product session preparation is busy`. Do not reuse the misleading existing “another workflow run is active” message. |
| ErrProductSessionConflict | 409 IDEMPOTENCY_CONFLICT | `request identity conflicts with a previous operation`. |
| ErrProductSessionUnavailable | 409 AUTHORIZATION_SESSION_UNAVAILABLE | `authorization session is unavailable`. |
| ErrExecutionControlState, including absent live reauthorization source | 409 INVALID_EXECUTION_STATE | `product operation is not valid for the current execution state`. |
| ErrProductSessionKeyGeneration, unexpected service/verifier contract failure | 500 INTERNAL_ERROR | Existing `internal server error`. |

New session code/message constants belong beside existing shared API constants.
Reuse existing codes where present; do not change J4's established error mapping.
An unknown error is 500, not an inferred invalid package. Constructor/config
errors go to startup logging instead of an HTTP response.

Never attach validation diagnostics, a Product snapshot, supported-node lists,
decoded manifest/workflow values, raw filesystem paths, JWS/envelope details or
Backend responses. A preparation error is not AUTHORIZATION_INVALID or a known
live run's AUTHORIZATION_EXPIRED; neither lease verification nor an expired live
run has been accepted here.

Use AbortWithCause so existing middleware logs one ERROR for each failed HTTP
operation with safe operation/reason/duration. Keep J5's existing boundary logs;
do not log again at every decoder return or dump a request/result. Fixed operations
may include decode_product_session_request, prepare_product_session and
configure_product_authorization. Success can use normal request-completion INFO.
Backend/local tokens, directory headers, public-key strings and private material
are absent from request and startup payload logs.

## 9. Implementation map and efficiency

| Runtime location | Required change |
| --- | --- |
| internal/api/productsessions/dto.go | Closed request and exact safe response DTOs. |
| internal/api/productsessions/handler.go | Strict bounded decode, availability gate, Prepare call, 201/200 selection and fixed errors. No execution logic. |
| internal/api/router.go | Add POST `/product-sessions` inside the current grouped prefix; inject the handler. |
| internal/services/productsession/preparation.go | JSON-hidden per-call Replayed metadata and correct replay branch; preserve existing session algorithms. |
| internal/config/config.go and focused production.go | Typed production fields/defaults and strict YAML/JSON loading/validation. Application environment overrides are ignored. No second loader. |
| cmd/agent/product.go | Small J6/J5 composition providers; no business orchestration or Backend HTTP client. |
| cmd/agent/wire.go and generated wire_gen.go | Bind the single Preparer/service/verifier and handler; regenerate through `make wire`, never hand-edit generated output. |
| internal/supervisor/supervisor.go | Optional named session component in established lifecycle order; reuse owner cancellation/rollback. |
| pkg/constants/api.go and existing product_session.go as appropriate | Fixed body limit, safe codes/messages; production default/range constants follow config conventions. |
| Existing API/config/supervisor/J5 tests plus focused new tests | Verify only the new HTTP/composition behaviors; reuse existing crypto/package/session fixtures. |

One new non-replayed preparation performs J3's bounded encrypted ZIP verification
and one RSA generation. HTTP adds only a small JSON decode and DTO projection.
Pending replay does no repeated filesystem/crypto work and never allocates a
second retained package. Existing J5 bounds protect pending keys/receipts; they
are not device/concurrency/licensing limits. Preserve the single expensive-work
permit, monotonic TTL, existing package bounds and no request wait queue.

There is no per-node I/O, session database query, new schema cache or Backend
freshness check. Do not integrate the J9 monitor simply because its package now
exists: no Product group or verified lease has been admitted at preparation time.

## 10. Manual acceptance and Launcher handoff

The **existing Launcher guide** is updated with the verified endpoint: API inventory
first, then its integration-order table, then the corresponding preparation
instructions after installation/input-form/device selection, followed by Backend
authorization, optional diagnostics and acceptance. Keep Run-to-execution marked
unavailable until J11. The implementation evidence below records the verified
endpoint and its host/integration limits.

The implementation guide must include Linux and Windows headers/paths, local
Bearer retrieval, exact JSON, 201/200 replay, expiry/busy/conflict, owner replacement
and the following sequence. Launcher owns Backend HTTP calls; Runtime performs
no entitlement request during preparation.

| Order | Manual operation | Observable result |
| --- | --- | --- |
| 1 | Configure approved test trust and start an owned test Runtime with a known fixture/package; ADB can be absent. | Readiness follows product_sessions and HTTP startup. Disabled trust instead leaves J4/Development working and preparation 503. |
| 2 | Call J4 inspection using the actual selected root/ref/version. | Copy returned packageHash and keep its schema/selection together; do not use the sample `aaaa…` hash. |
| 3 | In Postman call `POST {{apiBaseUrl}}/product-sessions` with local Bearer, encoded directory header and the START JSON using a fresh requestId. | 201 with future execution ID, session ID, public key, thumbprint, actual package identity and deadline. No Android action. |
| 4 | Repeat the exact request in the same process. | 200 with identical public result/deadline; no extra key or group. |
| 5 | Keep requestId and change a fingerprint field, such as valid launcherVersion. | 409 IDEMPOTENCY_CONFLICT; original pending result remains unchanged. |
| 6 | Use a fresh requestId but wrong actual ZIP hash, or a missing package ref. | Generic 422 or 404; no successful session/group. |
| 7 | With a separate pending session, wait beyond 300 seconds and replay it. | 409 AUTHORIZATION_SESSION_UNAVAILABLE; no new key under the retained ID. |
| 8 | Close the owner or use Stop and exit, then launch a fresh Runtime generation. | Old local Bearer fails; old Runtime session/key is not restored. Use fresh explicit intent, not a transparent replay. |
| 9 | Capture the SQLite baseline after startup recovery, then compare after preparing, replaying and stopping with no active run. | No execution, device-execution, node-attempt, event or artifact writes from preparation. Existing terminal history remains unchanged; D6 startup recovery is outside this comparison. |

The subsequent real Backend authorization test uses the returned executionId,
runtimeSessionId, runtimePublicKey and thumbprint plus returned package Product/
Release/hash, current customer access token and a **different** authorization
requestId. It does not send the local directory header or Runtime Bearer to the
Backend. A returned lease/envelope is not sent to `/runs` and cannot start Product
execution until J11 exists. Backend permission/key deployment and real customer
eligibility remain that manual integration test's prerequisites.

## 11. Acceptance criteria and proposed tests

Agree on focused new tests before code edits under Runtime AGENTS.md. Reuse J5
tests for TTL/capacity/key ownership rather than reproducing the entire internal
state suite at HTTP level. Stub only the narrow Preparer for transport/mapping;
retain a small actual-service/package/agent path to verify composition.

| ID | Scenario | Observable acceptance |
| --- | --- | --- |
| J10-01 | New START and same-process replay | 201 then 200; exact public shape and unchanged key/IDs/deadline; no Replayed or private generation JSON. |
| J10-02 | Atomic replay indicator | Concurrent new/in-progress/pending calls preserve J5's busy/replay semantics; no Lookup-before-Prepare race, second receipt store or TTL extension. |
| J10-03 | Strict body | Missing/extra/duplicate/escaped-duplicate keys at both levels, null/array/type errors, purpose-specific runGroupId, invalid JSON/UTF-8 and trailing values reject before Prepare. |
| J10-04 | Transport and auth | Missing/invalid/repeated Bearer is 401; query/Content-Type/encoding errors are 400; over-bound declared/chunked bodies are 413. No service call on rejection. |
| J10-05 | Host selection | Encoded Linux/Windows/UNC examples reuse reader rules; malformed/duplicate headers, traversal, old reference shape reject; renamed package and sibling files work. Native host behavior remains separately labeled. |
| J10-06 | Hash/form identity | Correct installed hash succeeds; changed ZIP/hash mismatch gives generic 422. No comparison to newest Backend Release or forced upgrade. |
| J10-07 | HTTP errors/privacy | Every approved internal error maps to the table; all retryable flags are false; no validation/snapshot/path/key/token fields or payload logs. |
| J10-08 | Disabled configuration | Defaults keep preparation 503 with no RSA/reaper work; J4 and Development routes remain functional. Malformed transport still rejects normally. |
| J10-09 | Enabled configuration | File booleans, key maps and duration load strictly; application environment overrides are ignored. Valid J6 trust composes once; unknown fields, bad types/keys/skew fail before HTTP/readiness. No fixture trust is compiled into the build. |
| J10-10 | Reauthorization boundary | Exact REAUTHORIZE shape accepted for decoding; fresh otherwise-valid intent rejects through nil source without package/key work. User PAUSED/SQLite alone cannot enable it. |
| J10-11 | Replay/resource failures | Same retained ID with changed selection conflicts; in-progress/capacity busy and expired/consumed/failed receipts remain unavailable as J5 defines. Adapt existing J5 tests to assert per-call metadata separately from public equality. |
| J10-12 | Cancellation/response loss | Request/owner cancellation cannot publish a false success; generation epilogue cleans candidates. Lost write after publication retains replayable pending identity instead of deleting it. |
| J10-13 | Lifecycle/readiness | Enabled service starts before HTTP/handoff, shares the handler instance, reports one safe component-ready log, and is drained on owner loss, startup rollback and normal shutdown. Disabled component is not falsely ready. |
| J10-14 | Actual package/service/API | Real fixture and RSA response pass through authenticated HTTP; decoded public key/thumbprint and exact public package match J5/J3 contracts. No Backend, ADB, decryption, Consume or engine dispatch. |
| J10-15 | SQLite isolation | Actual built-agent test verifies preparing/replaying/stopping adds no execution/event/artifact records, preserves prior history and exits with its owner. |
| J10-16 | Existing behavior | Internal/API/config/supervisor/J5–J9 regressions pass; common local authentication, inspection, Development runs and owner handling are unchanged. |
| J10-17 | Host/build evidence | Focused race/vet, Wire generation, formatting, Linux build/process evidence and Windows agent/API-test cross-builds pass. Native Windows and live Backend/Launcher acceptance are explicitly separate. |

Run focused config/productsessions/API/supervisor/J5 tests first, including race
checks where they own shared lifecycle/metadata, then the existing internal/pkg
regressions. Reuse existing managed-agent fixtures for one built-process check;
do not add production-only test flags or another process-control protocol.
Use disposable state/config/package locations; never mutate a customer's real
database, package or signing trust to run acceptance.

The existing missing G22/H14/H15 Python harnesses remain a recorded broader
process-suite issue. Report it if still present; it does not substitute for the
new focused J10 process check or justify claiming the whole suite is green.

## 12. Readiness review and deferred work

| Question | Decision |
| --- | --- |
| Is J10 implemented? | Yes. The local HTTP endpoint, new/replay metadata, configured trust and owned-process lifecycle have focused and actual-agent Linux evidence. Native/live integration limits remain explicit below. |
| Is another Backend module required for the endpoint? | No. Preparation is offline. Real authorization acceptance needs the already implemented Backend issuer plus deployed public-key/permission alignment. |
| What is the smallest session-service change? | A JSON-hidden, per-call Replayed field; retain one public Prepare method and current receipt/key algorithms. |
| Can REAUTHORIZE execute now? | No. J14 supplies the real live-run source. Its strict wire branch is future-compatible and safely unavailable. |
| Does success mean entitlement or execution admission? | No. It allocates temporary local material only. Backend signs authorization; J11 admits through the protected engine owner. |
| What is intentionally reduced? | Reuse the current service, J6 trust parser, Viper, middleware, supervisor and Wire. No new backend client, session persistence, API version, runtime-info capability scheme, generic decoding framework or engine implementation. |

J11 reuses these exact pending sessions and the configured verifier for protected
start, one-time material transfer, J7/J8 loading, J9 enforcement and provenance/
privacy. J12 adds renewal acceptance, J13 customer-safe monitoring and J14 fresh-
session live reauthorization/resume. This phase adds none of their endpoints.
Customer Run is enabled only when the complete protected-start integration and
its acceptance are ready; native Windows and actual Launcher UI acceptance remain
explicit integration work.

## Implementation evidence — 2026-11-27

The authenticated POST endpoint is registered in the existing `/api/v1` group.
It uses the same local Bearer/no-store/request-logging middleware, a bounded
duplicate-aware root/package decoder, pure native location validation and the
single J5 service. New publication is 201; confirmed pending replay is 200 with
identical public JSON. J5's replay indicator is JSON-hidden and per-call only.

Production settings load through the existing configuration path. Exact signing
kid spelling is preserved for YAML/JSON key maps; application environment overrides
are ignored. Malformed types, duplicate settings and invalid enabled trust fail
before HTTP readiness. A J6
verifier is created once and retained by composition. Disabled preparation has
no running session component/reaper and does not disable J4/Development APIs.
Enabled product_sessions starts before HTTP and is joined through the established
owner shutdown/rollback path. No new library, migration or Backend call was added.

| Evidence | Verified result |
| --- | --- |
| `internal/api/productsessions_test.go` | 201/200 and exact nine-field public shape; strict auth/transport/nested duplicate/selection/body limits; all public error mappings and privacy; disabled precedence; cancellation and REAUTHORIZE wire forwarding. |
| Existing J5 replay test | New/replay metadata differs while public fields, key/IDs/deadline and verification/generation counters remain unchanged. Existing session cancellation/capacity/cleanup tests also pass. |
| `internal/config/config_test.go`, `internal/config/production_test.go`, `cmd/agent/product_test.go` | Defaults, CLI/file precedence, ignored application environment, case-sensitive/dotted kid preservation, malformed/duplicate/null rejection, safe errors, disabled trust and valid/invalid enabled J6 composition. |
| `internal/supervisor/product_sessions_test.go` | Optional component placement before HTTP and startup rollback that joins the real J5 service; disabled/unavailable state is preserved. |
| `TestJ10ProductSessionAgentAcceptance` | Actual managed Linux child with synthetic Ed25519 trust and a real encrypted package: inspection when disabled, new/replayed preparation, same-child replay after file removal, renamed package/sibling file, conflict/hash/missing-file errors, unsupported REAUTHORIZE, fresh child/key/local Bearer after replacement, owner EOF/intentional stop and invalid enabled trust without readiness. No Backend/Android is needed. |
| SQLite observation | The built-agent test seeds terminal execution/attempt/event history first and compares all run/device/attempt/event/artifact/stream rows before and after preparation, replay and owner shutdown. Retained history is unchanged. |
| Regressions and static checks | `go test -count=1 ./internal/... ./pkg/...`, config/API/session/supervisor race checks, focused vet, Wire generation, formatting and Linux build pass. HTTP/process tests requiring loopback were run outside the socket-restricted sandbox. |
| Windows | amd64 agent and complete API-test binaries cross-compile. This is not native Windows/UNC or Launcher UI acceptance. |

The existing full agent process suite still fails its three absent scripts:
g22_acceptance.py, h14_acceptance.py and h15_acceptance.py. The focused J10
actual-agent test passes separately; the whole process suite is not claimed green.
The [Launcher guide](../integration/launcher.md#prepare-a-product-session) now
contains the verified API/configuration, Linux/Windows/Postman usage, replay/error
rules and the subsequent Backend exchange in integration order. Real entitled
Backend authorization and native Launcher/Windows acceptance remain the next
manual integration work. No protected-start/renewal/monitoring endpoint or J14
live-run eligibility source was implemented by J10.
