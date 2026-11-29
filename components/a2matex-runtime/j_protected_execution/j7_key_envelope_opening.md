# J7 — Key-envelope opening

## Overview

J7 recovers the Release content key that Backend encrypted for one Runtime
authorization session. J6 first verifies the signed lease against the installed
package and J5 session. J7 then checks the envelope against those verified
bindings and opens it using that session's private RSA key. Trusted loading code
can use the recovered 32-byte key inside a callback; J7 clears its buffer when
the callback exits.

The result is **temporary access to a key**, not permission to run a workflow.
J8 uses it to authenticate/decrypt the workflow in RAM. J9–J11 later enforce
live authorization, owner/session fences and protected admission.

```mermaid
flowchart TD
    B[Backend START response: signed lease and key envelope] --> V[J6 verifies lease against J5 binding]
    V -->|Invalid lease| X[Safe failure; do not consume or decrypt]
    V --> C[Trusted caller consumes exact J5 binding]
    C --> M[J5 Material.Use borrows private session key]
    M --> O[J7 checks envelope and opens RSA-OAEP-SHA256]
    O -->|Mismatch or opening failure| F[Safe failure; no key callback]
    O --> K[Callback borrows exactly 32 content-key bytes]
    K --> W[Clear content-key buffer on every callback exit]
    F --> D[Caller closes consumed material]
    W --> D
    K -.-> L[J8 workflow loading: deferred]
    D -.-> A[J9-J11 final authorization and admission: deferred]
```

**Status: internal Runtime implementation verified on Linux.** All eleven pinned
Backend v3 envelopes, the actual J6 signed-lease handoff, J5 material borrowing,
focused race checks, vet/build and Windows agent/test cross-builds pass. Native
Windows and live Backend/Launcher acceptance remain pending. The full regression
run still has three pre-existing missing process-harness failures; see the
[implementation evidence](#implementation-evidence--2026-11-27). No new endpoint
or workflow loading is enabled by J7.

Read with [J1 wire contract](j1_production_contracts.md#62-session-key-and-envelope),
[J5 material ownership](j5_authorization_sessions.md#7-session-keys-and-private-material),
[J6 verified results](j6_lease_verification.md#3-internal-api-and-immutable-results),
[Backend START issuance](../../a2matex-backend/commerce_entitlement_execution/execution_authorization.md#93-release-key-access-and-rsa-envelope-construction),
[v3 fixture setup](fixtures/v3/README.md), and the
[ordered implementation plan](../../../phase_j_implementation.md).

## 1. Scope and decisions

| Owner | Responsibility |
| --- | --- |
| Backend — delivered | Check Customer/Release/access, sign the lease, wrap the existing Release K for the Runtime public key, then atomically commit before returning authorization. |
| J5 — delivered | Own private RSA keys and captured packages, check owner/session state and transfer one pending record through exact-Binding Consume. |
| J6 — delivered | Authenticate the lease, all package/execution/session bindings, times and sequence/update rules. |
| J7 — this implementation | Decode the closed envelope, compare its bindings, match the actual RSA key, open OAEP and provide scoped key access with cleanup. |
| J8 | Authenticate/decrypt workflow.enc, validate IR/schema consistency and manage any loaded plaintext. |
| J9–J11 / J14 | Compose live gates, owner-linked cancellation, admission/reauthorization, one-time consumption and full pipeline cleanup. |

Use a small stateless package under `internal/validation/keyenvelope`, beside
the existing executionlease and productpackage validators. It depends on standard
cryptography and shared constants/errors, not services, HTTP, SQLite or the engine.
The calling pipeline projects the already verified identities into its inputs.

Prefer a callback over returning a naked key slice: there is one local owner and
one mandatory cleanup point, including callback failure. Do not introduce a
key-store service, generic crypto provider interface, registry, background worker,
cache or factory/Options hierarchy for one fixed algorithm.

There is no dependency, migration, config.yaml option, Wire provider, Backend
change, device selection limit or new key generation in J7. Backend MASTER_KEY
and signing private keys never enter Runtime. ProductRelease.contentKeyNonce is
Backend's wrapping nonce; it is not an input to Runtime OAEP opening.

## 2. Current code to reuse

| Existing location | Relevant interface / constraint |
| --- | --- |
| `internal/services/productsession/session.go` | Lookup returns a comparable Binding; Consume checks the complete Binding and transfers one Material. |
| `internal/services/productsession/keys.go` | Material.Use borrows `*rsa.PrivateKey` and captured VerifiedPackage exclusively. Close owns private-key/snapshot disposal. |
| `internal/validation/executionlease/verifier.go` | Verify returns `*Verified`; Claims returns a value copy. Verified has private provenance and fixed deadlines, not the original compact token. |
| `internal/validation/executionlease/claims.go` | Local token-based decoding catches duplicate decoded names and exact-case fields. Follow the approach for the smaller five-string object; do not refactor its private parser. |
| `pkg/constants/product_session.go` | Existing RSA-3072 / exponent-65537 constants. |
| `pkg/x-error/operation.go` | OperationError and WithOperation preserve classifications and safe operational context. |

J7 must not add an exported private-key getter to J5 or a test clock setter to
J6. Existing source already provides the necessary production seams.

## 3. Internal API

```go
package keyenvelope

type Expected struct {
    ReleaseID           string `json:"-"`
    RuntimeSessionID    string `json:"-"`
    RuntimeKeyThumbprint string `json:"-"`
}

type Request struct {
    Envelope   json.RawMessage `json:"-"`
    Expected   Expected        `json:"-"`
    PrivateKey *rsa.PrivateKey `json:"-"`
}

func WithContentKey(
    ctx context.Context,
    request Request,
    use func(context.Context, []byte) error,
) error
```

There is no constructor or successful result object. A nil callback is a trusted
caller-contract error. The callback executes synchronously, at most once, only
after successful checks/opening. All request containers exclude their fields
from automatic JSON serialization; they are never transport DTOs.

Expected is a **trusted projection**, not another Launcher-selected body. The
caller builds it from J6 Verified.Claims after verifying against the current J5
Binding. Release/session/thumbprint are the only identities present in the
envelope. Product ID, execution ID, ZIP hash, user/Entitlement, time and sequence
remain J6's responsibility; J7 must not invent unsigned envelope fields for them.

J7 has no clock or expiry policy of its own and does not use Backend serverTime.
The caller must verify the candidate immediately before consumption/opening,
then apply the final live/deadline checks before admission. A previously copied
Expected tuple is not lasting authorization and must not be cached as one.

This primitive does not take a Verified pointer or claim to prove that Verify
was called. Keeping it independent of executionlease avoids a dependency cycle
and allows direct testing. The composition tests and later admission service
must enforce **J6 success before J7**. Passing unverified decoded claims as
Expected is a caller bug and must never occur in the public execution path.

Validate trusted Expected using the existing UUID package: lowercase canonical
RFC UUID v4 for Release/session and 64 lowercase hex characters for thumbprint.
Reuse the J6 local pattern; no UUID regex or cross-package parser framework.

## 4. Wire shape and strict decoding

The complete envelope has exactly five case-sensitive string fields:

```json
{
  "releaseId": "22222222-2222-4222-8222-222222222222",
  "algorithm": "RSA-OAEP-SHA256",
  "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
  "runtimeKeyThumbprint": "<64 lowercase hexadecimal characters>",
  "encryptedKey": "<canonical standard Base64 encoding of 384 bytes>"
}
```

The placeholder strings describe shape, not runnable fixture data.

1. Check ctx before decoding. Reject an empty raw value or more than 32 KiB
   before parsing. This reuses J1's authorization-body budget for the standalone
   nested object; it is not a new user configuration knob. Later start retains
   its separate whole-request cap.
2. Require valid UTF-8, one JSON object and EOF after optional JSON whitespace.
   Reject BOMs, arrays, null, trailing JSON and malformed input.
3. Token-decode the five allowed names with exact case. Reject unknown, missing
   or duplicate decoded names, including escaped duplicates such as releaseId
   and release\u0049d. Reject numbers, booleans, null and nested values.
   DisallowUnknownFields on a struct alone is insufficient for duplicates/case.
4. Require algorithm exactly RSA-OAEP-SHA256 and identities byte-equal to Expected.
   Those equalities also enforce canonical untrusted identities. No trimming,
   case folding, UUID normalization or alternate field aliases.
5. Require encryptedKey to have exactly 512 decoded-JSON characters. Decode with
   strict RFC 4648 **standard Base64**, require exactly 384 bytes and require
   re-encoding to equal the original string. This explicitly rejects whitespace/
   line breaks, Base64URL spellings, extra padding and ignored characters.

The representation is called padded standard Base64, but **384 is divisible by
three**, so a correct 512-character ciphertext naturally has no `=` suffix.
Do not require literal padding characters or accept RawURLEncoding as a fallback.
Normal JSON escaping of an otherwise identical string is allowed; compare the
decoded string, not the spelling of its JSON escape sequences.

Keep the small decoded envelope type private. Do not export a second typed
decoder that later callers might use to bypass binding/crypto checks.

## 5. RSA opening algorithm

Check the trusted Expected/callback contract first. After the raw-size,
structural and envelope-binding checks in section 4 pass, implement these steps
in one synchronous call:

1. Reject missing/malformed trusted key material safely, without panic. Check
   N/D, two non-nil prime values, exact 3,072-bit modulus and exponent 65,537;
   use the standard PrivateKey.Validate before decryption. Reject multiprime or
   inconsistent keys. J5-generated keys satisfy these constraints already.
2. Marshal **only the public part** to DER SubjectPublicKeyInfo using x509.
   SHA-256 it and compare lowercase hex to Expected.RuntimeKeyThumbprint.
   This matches the actual borrowed private key to the verified session, rather
   than trusting the three strings alone. Never marshal/export private DER/PEM.
3. After envelope parsing and all binding checks, check ctx again. Invoke standard
   rsa.DecryptOAEP with SHA-256, the borrowed key, the decoded 384-byte ciphertext
   and an empty label. Use the standard operation whose MGF1 also uses SHA-256.
   No PKCS#1 v1.5, SHA-1, alternate label, key search or retry/fallback path.
4. Register deferred clear of any returned plaintext slice immediately, before
   checking an error or length. If an implementation receives partial bytes with
   an error, clear those too. Reject any plaintext length other than exactly 32.
5. Check ctx after crypto and before invoking use. Call use with the same context
   and a length/capacity-limited borrow of the plaintext buffer. On return check
   ctx again: cancellation/deadline takes precedence over reporting success.
6. Clear the full owned plaintext slice on success, callback error, cancellation
   and stack unwinding. Do not recover arbitrary callback panics or treat panic
   as normal validation; deferred cleanup still runs.

The crypto operation is bounded but not context-interruptible. Do not launch a
detached goroutine to race it against ctx: that could outlive Material.Use and
its borrowed key. Cancellation waits for the operation to finish and rejects
its result. No repeated key.Validate or decryption per selected device/node.

Use the standard library's crypto implementation, not custom modular arithmetic
or manual OAEP decoding. The private key is borrowed read-only; J7 must not mutate
it, call Precompute, clear it or retain it after returning.

## 6. Caller flow and session ownership

The future protected loader/admission caller follows this order; the orchestration
below is **not production implementation work for J7**:

| Order | Operation | Failure / ownership rule |
| --- | --- | --- |
| 1 | J5 Lookup obtains the current exact Binding. | No private material exposed. |
| 2 | J6 Verify compares lease to all six expected execution/package/session fields. | Invalid authorization returns before Consume/opening. |
| 3 | Consume using the complete original Binding. | J5 rechecks owner/session/purpose/target; only one caller wins. Immediately defer Material.Close. |
| 4 | Inside Material.Use, confirm the borrowed snapshot still has the bound Product/Release/ZIP hash, then project verified Release/session/thumbprint into J7 Expected. | Never replace expectations with values from the envelope. |
| 5 | WithContentKey checks/opens and calls the trusted operation. | A J7 failure never invokes that operation; recovered key bytes are wiped on every exit. |
| 6 | J8 later authenticates/decrypts and validates inside the key callback. | Any separately owned candidate IR/plaintext has its own cleanup on pipeline failure. |
| 7 | J9/J11 later recheck owner, expiry, target and final admission state. | J7 success alone cannot install a run or dispatch an action. |

J7 owns neither Lookup nor Consume. It cannot restore a consumed session after
failure, refresh its lifetime or dispose another caller's material. Once the
pipeline has consumed material, a failed opening leaves that session consumed;
close it and use the later API's defined fresh-preparation flow, not a private-key
reuse/reinsertion workaround. Saved successful start replay belongs to J11 and
must not consume/open again.

Material.Use already holds the **material handle's** mutex, not the J5 service
mutex. J7 needs no lock or process-wide serialization. Different material handles
can open concurrently. Never reenter Use/Close from inside its callback.

The current Material.Use callback receives key/snapshot, not its internal merged
context. The future caller must pass its own request-and-owner-linked context
through the closure to J7/J8. Material.Use also checks owner cancellation before
and after the callback; it is not a substitute for that linked context or final
admission fences. J7 changes no J5 signature to solve later composition.

## 7. Key lifetime and cleanup

| Value | Owner | Required lifetime / cleanup |
| --- | --- | --- |
| Envelope JSON | Calling request pipeline | Borrowed read-only for the call; J7 does not store or overwrite caller bytes. |
| Decoded RSA ciphertext | J7 | One bounded temporary slice; not secret plaintext and never cached/logged. |
| RSA private key and captured package | Consumed J5 Material | Exclusive borrowed access inside Use. Caller defers Close after Consume on every outcome. |
| Recovered K | J7 | Exact 32-byte callback borrow; clear the owned plaintext buffer before returning. |
| Any future loaded workflow | J8 / active execution owner | Separate explicit ownership, failure cleanup and hard-expiry/terminal cleanup; no transfer is implicit in J7. |

The callback must not retain the key slice, stringify/Base64 it, log it, serialize
it, start background work with it or use append as a covert ownership transfer.
Tests may retain an alias solely to inspect that J7 cleared it afterward.
J8 can decrypt during the callback; ordinary renewal does not require repeating
decryption or retaining K. Do not add long-lived key retention for hypothetical
consumers. If a later approved feature requires a copy, that feature must name its
new owner and cleanup contract explicitly.

Best-effort clearing covers mutable buffers owned by this code. It does not
guarantee erasure of crypto implementation scratch memory, stack copies, paging,
crash dumps or all Go-managed memory. Do not serialize private material to wipe it,
depend on finalizers/GC for required cleanup or claim secure physical erasure.

## 8. Failure classification and contextual logging

Define the two J7 sentinels in `pkg/x-error/product_key.go`. Use OperationError
for fixed operation/reason context, not raw provider exception text.

| Condition | Classification / future public projection |
| --- | --- |
| Malformed envelope, unsupported algorithm, binding/encoding/length mismatch, OAEP rejection or non-32-byte opened value | ErrProductKeyEnvelopeInvalid; later 422 AUTHORIZATION_INVALID with J1's fixed message. |
| Empty/invalid trusted Expected, nil callback, nil/malformed private key, or actual private key inconsistent with trusted thumbprint | ErrProductKeyEnvelopeConfiguration; internal wiring/configuration failure, never detailed customer validation. |
| Request/owner-linked cancellation or deadline | Preserve errors.Is for context.Canceled / context.DeadlineExceeded; no success result. |
| Trusted callback returns an error | Preserve its existing classification through WithOperation; do not relabel J8 validation or persistence failure as invalid RSA. |
| J5 lookup/consume/closed-material error | Remains a caller/session classification; J7 does not translate or consume again. |

Useful operations: parse_product_key_envelope, match_product_key_binding,
open_product_content_key and use_product_content_key. Reasons are fixed strings
such as object_invalid, binding_mismatch, encoding_invalid, key_invalid,
key_binding_invalid, opening_failed and plaintext_length_invalid.

Opening failures share a generic safe authorization classification. Do not expose
OAEP internals, key bytes, ciphertext, hash values, JSON snippets or raw crypto
errors in Error/Detail. Public invalid-authorization text remains exactly
`Product authorization could not be accepted.`, retryable false. J7 registers no
HTTP mapping and creates no AUTHORIZATION_EXPIRED lifecycle event.

Follow the existing single-boundary logging pattern: the validator returns safe
context and the future calling service/API emits one ERROR with operation/reason
and duration. No helper-level success/error logs, logs of callback values,
printf of internal structs, compact tokens, PEM, envelope text or workflow data.
Callbacks are trusted code and must return existing sanitized classified errors;
J7 does not inspect arbitrary error strings to find/remove secrets.

## 9. Bounds, concurrency and supported hosts

Place new protocol constants in `pkg/constants/product_key.go`:

| Constant | Value / source |
| --- | --- |
| ProductKeyEnvelopeAlgorithm | RSA-OAEP-SHA256 |
| ProductKeyEnvelopeFieldCount | 5 |
| ProductKeyEnvelopeMaxBytes | 32 * 1024; nested authorization budget, checked before decoding |
| ProductContentKeyBytes | 32 |
| ProductKeyCiphertextBytes | ProductSessionRSAKeyBits / 8 = 384 |
| ProductKeyCiphertextBase64Bytes | Standard Base64 encoded length of 384 = 512 |

Reuse existing RSA size/exponent constants. Keep protocol literals out of crypto
business logic; do not confuse AES content-key length with RSA ciphertext length.
Use input length checks before allocating decoded ciphertext or performing RSA.

Each call decodes one small object, hashes one public SPKI and performs at most
one RSA private operation. No disk/SQLite/R2/Backend/ADB call, queue, goroutine,
retry, package re-read or device loop is involved. Memory has no session/run cache;
concurrent independent calls own independent buffers.

All production code uses cross-platform Go APIs. Linux and Windows must use the
same wire/key behavior; this package resolves no paths or platform-specific key
stores. A Windows cross-build proves compilation only. Native Windows execution
and real Launcher acceptance remain separately reported host evidence.

## 10. Backend fixtures and the J6 test-clock seam

Vendor the accepted [v3 set](fixtures/v3/README.md) under
`internal/validation/keyenvelope/testdata/v3`, without depending on a sibling
Backend/Plan checkout at test time. Copy manifest.json and protocol-vectors.json
byte-for-byte; retain the test-only notice and document their source/digest.

Accepted protocol-vectors.json SHA-256:

```text
87141b2bd409b53da2c971c9ee9dc2e3a2e789972592e0aaa36f50d54f143e72
```

Pin that digest in the consumer check as well as validating the manifest. Normal
tests must never regenerate or silently update vectors. v1/v2 bytes stay unchanged;
their historical customerId or lease-only material is not a substitute for v3.
The v3 keys/K are deliberately public test-only values, never production trust.

Run all eleven envelope cases: valid and equivalent-retry open to the same known
K; wrong Release, session, thumbprint, algorithm, Base64, ciphertext length,
corrupted ciphertext, wrong OAEP hash and nonempty label reject. Distinct valid
ciphertexts are expected; ciphertext equality is not a replay rule.

Also prove the **actual J6 → J7 handoff** with the exact v3 Backend compact lease.
The existing J6 test clock fields are private, so do not add a production clock
override or fabricate a Verified value in another package. Add a small
package-executionlease test file that:

1. Reads the same Runtime-local `../keyenvelope/testdata/v3` bytes and pins their
   digest; this is a test-only relative fixture reference, not production I/O.
2. Constructs the real J6 verifier with v3 trust, sets its package-local anchor
   to **2026-11-27T12:00:00.000Z** and uses controlled elapsed time, following the
   current J6 tests. Do not use v2's hardcoded 2026-11-26 anchor for v3.
3. Verifies the unchanged compact lease in INITIAL mode against the fixture
   request's full Expected. Projects the successful Claims into J7 Expected.
4. Calls J7 with the fixture RSA private key and both OPEN envelopes. Checks the
   callback observes the known K, then the retained test alias is zero afterward.
5. Demonstrates tampered/expired J6 input fails before the orchestration invokes
   J7. Keep current J6 v2 tests and their renewal/replay clock behavior unchanged.

keyenvelope must not import executionlease or productsession; that keeps this
test composition acyclic. This proves the Go signature/binding/opening handoff,
not HTTP, current Customer eligibility or workflow loading. GCM/IR acceptance
belongs to J8 even though Backend's v3 generator self-checked the supplied package.

## 11. Implementation map and review order

| Location | Implemented J7 change |
| --- | --- |
| `internal/validation/keyenvelope/envelope.go` | Request/Expected, private exact five-field decoding and binding checks. |
| `internal/validation/keyenvelope/open.go` | WithContentKey, actual RSA public-key binding/opening, scoped cleanup and context/error behavior. |
| `pkg/constants/product_key.go` | Fixed protocol constants above. |
| `pkg/x-error/product_key.go` | Two J7 sentinels; reuse OperationError. |
| `internal/validation/keyenvelope/*_test.go`, `testdata/v3` | Focused parser/crypto/cleanup cases and pinned Backend vectors after test-scope approval. |
| `internal/validation/executionlease/key_envelope_test.go` | Small fixed-clock exact-v3 J6/J7 handoff test; no J6 production change. |
| Existing `productsession/service_test.go` | Extend the existing lease/nonconsumption fixture, if needed, to borrow/open with real Material and verify caller Close; reuse its key/session helpers. |
| This spec, phase_j.md, plan.md and ordered plan | Record actual checks and limits only after implementation; do not label specification delivery as code completion. |

Review the work in this order: contracts/constants/errors; parser/bindings;
RSA/callback/cleanup; fixture parity and J5/J6 seams; documented evidence. Keep
the two implementation files together as one small responsibility. Do not create
one file per field/operator or add a reusable crypto framework.

No Runtime production file in J5/J6, API/router, composition root, engine,
repository or migration needs modification for this phase. If implementation
uncovers a missing seam, report it instead of silently implementing J8–J11.

## 12. Acceptance criteria and proposed verification

Discuss focused test additions before code implementation under Runtime AGENTS.md.
Reuse the existing J5/J6 fixtures and patterns. The table defines required
behaviors, not a mandate to create one separate test file per row.

| ID | Case | Observable acceptance |
| --- | --- | --- |
| J7-01 | Backend v3 parity | Pinned manifest/digest and all eleven cases pass in Go; two OPEN cases yield the exact same known 32 bytes. |
| J7-02 | Actual J6 handoff | Fixed-clock verification of unchanged v3 lease succeeds before opening; invalid/expired lease never reaches opening. No production clock override. |
| J7-03 | Closed JSON | Missing/extra/duplicate/escaped-duplicate/wrong-case fields, wrong value types, malformed UTF-8, BOM, null/arrays and trailing JSON reject without callback. |
| J7-04 | Boundaries / encodings | Empty/over-32-KiB raw objects reject; valid object padded with JSON whitespace to exactly 32 KiB passes. Exact 512-character/384-byte standard Base64 passes; whitespace, URL spellings, extra padding, invalid characters and off-by-one lengths reject. |
| J7-05 | Identity and algorithm | Each changed envelope Release/session/thumbprint or algorithm rejects before callback; expectations remain verified values. |
| J7-06 | Actual key | Correct J5-style RSA key passes; valid different key versus trusted thumbprint fails safely. Nil, wrong size/exponent, missing components or invalid key fails without panic. |
| J7-07 | OAEP and opened length | Corruption, wrong SHA/MGF, nonempty label and valid RSA ciphertext opening to 0/31/33 bytes reject; no fallback or key callback. Synthetic negatives may be generated with standard crypto in tests. |
| J7-08 | Callback success/error | Exactly one invocation after successful opening; same-context callback and errors.Is classification preserved. Nil callback rejected. |
| J7-09 | Cleanup | Borrowed test alias is zero after success, callback error and callback-triggered cancellation; deferred wipe also occurs if a test callback panics and the test recovers. No key is returned by the API. |
| J7-10 | Cancellation/deadline | Already-cancelled/deadline context never invokes callback; cancellation during trusted use cannot report success. No detached crypto worker, timeout sleep or timing-sensitive assertion. |
| J7-11 | J5 ownership | Existing Lookup/Consume/Close and owner-loss checks pass; opening borrows key read-only, caller Close remains responsible. No new pending-session lifetime, consume retry or retained key. |
| J7-12 | Independent calls | Concurrent openings use independent plaintext buffers and pass the race detector; one call's failure/cleanup cannot change another's callback key. Shared private-key concurrent use is not promised outside J5's exclusive Use contract. |
| J7-13 | Safe errors / serialization | Classified errors have fixed safe operation/reason; no raw input/key/provider details. Request JSON exposes no private/envelope fields. Callback errors retain their trusted classification. |
| J7-14 | Scope / host evidence | Existing J3/J5/J6/API regressions remain passing; Linux tests/race/vet/build and Windows cross-build are reported separately from native Windows or live Backend/Launcher acceptance. No endpoint, schema or workflow decryption introduced. |

After code exists, planned commands from the Runtime root include:

```bash
go test -count=1 ./internal/validation/keyenvelope ./internal/validation/executionlease ./internal/services/productsession
go test -race -count=1 ./internal/validation/keyenvelope ./internal/validation/executionlease ./internal/services/productsession
go vet ./internal/validation/keyenvelope ./internal/validation/executionlease ./internal/services/productsession
make build
git diff --check
```

Format changed Go files and run relevant existing package/API regressions. Run a
Windows amd64 cross-build and compile the focused test binaries without trying
to execute Windows binaries on Linux. Use the existing toolchain/build settings;
do not change dependencies/toolchain to make this small package compile. Do not
mark native Windows acceptance complete from cross-compilation.

There is **no new Postman request for J7**. Automated fixed-clock vectors and an
inspectable fixture/result summary are the internal acceptance surface. Full
prepare → Backend authorize → protected start testing comes with J10/J11 and the
ordered manual checks. Never add a temporary public decrypt/private-key endpoint
to demonstrate J7 or return a content key in a smoke-test API response.

## 13. Review conclusions and deferred work

| Review question | Decision |
| --- | --- |
| Can this be implemented with the current checkout? | Yes: J5 provides exclusive private material, J6 provides authenticated claim copies, Backend v3 provides exact opening vectors. No production seam change is required. |
| Does J7 need an issuer/network dependency? | No. It opens already supplied authorization locally; fixture tests are self-contained in Runtime. |
| Does it duplicate J6 or J5? | No. J6 authenticates the full lease; J5 owns sessions; J7 handles one closed envelope and temporary content-key borrow. |
| Is there a fixed-clock fixture blocker? | No. The combined test runs inside package executionlease with its existing private clock seam; no public test hook or duplicated verifier is added. |
| What is deliberately reduced for MVP? | One fixed algorithm, one callback, no constructor/provider registry, retained key cache, key rotation framework, background worker, HTTP route or persistence. |
| What does completion mean? | Go fixture/strict-input/cleanup checks and supported-host build evidence, with explicit pending live/native acceptance. It does not mean customer execution works yet. |

J8 owns AES-GCM, authenticated plaintext/schema/IR validation and loader cleanup.
J9 owns live authorization/attempt budgets and expiry. J10/J11 own process/HTTP
composition and protected start. J12 uses ordinary renewal without opening a new
envelope. J14 reuses J7 for an authorized fresh session after hard expiry, with
same-package/family/live-target checks owned by J6/J14. J15/J16 and the separate
manual rows own actual Backend-issued Product and Launcher/native-host acceptance.


## Implementation evidence — 2026-11-27

- Added the two-file keyenvelope validator and shared constants/errors. The API
  checks the exact five-field object, canonical standard Base64 and actual RSA
  public-key thumbprint before the one OAEP opening. K is callback-scoped and its
  buffer is cleared on success, error, cancellation and panic unwinding. No
  constructor, clock, key cache, service/API integration or persistence was added.
- Vendored exact Backend/Plan v3 manifest and protocol bytes, retaining the public
  test-only notice and pinning SHA-256 in the test source. All eleven vectors pass:
  both valid randomized ciphertexts open to the known K; all nine negatives reject.
  A separate test-only ciphertext rejects MGF1-SHA1 with OAEP-SHA256 independently
  of the Backend wrong-hash case. It was generated once using the public test
  SPKI/K; normal tests need no OpenSSL, live issuer or private deployment material.
- Focused cases pass for strict JSON/duplicate decoded names/case/type/UTF-8/BOM,
  exact 32 KiB boundary, Base64 spelling/lengths, invalid trusted IDs/keys,
  non-32-byte opened values, callback/error preservation, serialization,
  cancellation/deadline, independent concurrent calls and key-buffer wiping.
- The new package-executionlease test uses the exact v3 compact lease with its
  private fixed-clock seam. Actual J6 success precedes both valid envelope opens;
  tampered and expired leases never reach opening. Existing J6 production code,
  v2 fixture bytes and clock/update behavior remain unchanged.
- Extended the existing J5 nonconsumption test: lease checks leave Lookup intact;
  explicit Consume transfers one real Material, opening runs inside Use, J7 clears
  K while leaving the RSA key borrowed, and caller Close clears private material.
  Existing owner-loss/expiry/concurrent-Consume regressions remain passing.
- Fresh focused `go test -count=1` and `go test -race -count=1` pass for keyenvelope,
  executionlease and productsession. `make fmt`, `make build`, focused `go vet`
  and `git diff --check` pass. The existing installed Go toolchain is go1.27.4;
  go.mod/toolchain/dependencies were not changed.
- Windows amd64 agent cross-build and all three focused test-binary cross-builds
  pass. No Windows binary was run on Linux; native Windows execution remains an
  explicit acceptance item.
- Full `go test -count=1 ./...` was run with local HTTP/process access. Every other
  package passed, including package validation and API regressions, but cmd/agent
  failed its three existing G22/H14/H15 process cases because these checkout files
  are absent: cmd/agent/testdata/g22_acceptance.py, h14_acceptance.py and
  h15_acceptance.py. They were absent before this task and no cmd/agent file was
  changed. Their restoration remains the already recorded J15 regression gate;
  this is not evidence that the full Runtime suite is green.
- No Backend/Studio/Launcher source, environment secret, migration, generated Wire
  code, API, runner or J5/J6 production change. No Android action, application DB
  write, GCM workflow decryption or live protected-run acceptance was performed.

J7's internal acceptance is delivered. J8 remains the next implementation scope;
customer preparation/start and full/native-host acceptance remain later work.
