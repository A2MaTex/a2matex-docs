# J8 — Protected workflow loading

## Overview

J8 turns an authorized package's encrypted workflow into checked executable data
held in RAM. The caller has already verified the lease with J6 and borrowed the
content key through J7. J8 uses that key to authenticate/decrypt the captured
workflow, validate its IR and actual per-device inputs, and check that it agrees
with the package metadata and public input schema.

A successful load returns an owned typed workflow, its internal hash and checked
inputs. It starts no workflow and writes nothing to disk or SQLite. J9–J11 later
apply the live authorization/owner gates and transfer this candidate to execution.
Temporary plaintext and any failed candidate are cleaned before returning.

```mermaid
flowchart TD
    V[J6 verified lease and exact J5 session binding] --> B[J5 Material.Use borrows captured package and private key]
    B --> K[J7 opens a callback-scoped content key]
    K --> D[J8 authenticates and decrypts captured workflow.enc]
    D -->|GCM failure| X[Generic package failure and cleanup]
    D --> C[Existing G1 IR and actual-input validation]
    C --> M[J8 checks schema and manifest consistency]
    C -->|Invalid or incompatible| X
    M -->|Mismatch| X
    M --> O[Owned typed workflow and checked inputs in RAM]
    O --> W[Clear temporary plaintext and RawIR clone]
    X --> W
    W --> R[Caller checks enclosing J7 and Material.Use result]
    R -->|Outer failure| F[Close candidate and return failure]
    R -.-> A[J9-J11 final gates and admission: deferred]
```

**Status: internal Runtime loading implemented and verified on Linux.** Node/Go
GCM known answers, actual G1 input validation, consistency/hash/ownership checks,
J5–J8 composition and race tests pass. Linux build/vet and Windows agent/test
cross-builds pass; native Windows and live Backend/Launcher acceptance remain
pending. Backend authorization is available, while Runtime preparation/start and
execution gates remain later work. J8 adds no new Postman endpoint. See the
[implementation evidence](#implementation-evidence--2026-11-27).

Read with [J1 encryption and hash contract](j1_production_contracts.md#61-package-encryption-and-hashes),
[J3 captured-package ownership](j3_manifest_package_verification.md#3-internal-api-and-ownership),
[J5 material ownership](j5_authorization_sessions.md#7-session-keys-and-private-material),
[J7 key callback](j7_key_envelope_opening.md#3-internal-api),
[Runtime IR v1](../contracts/runtime_ir_v1.md), and the
[ordered implementation plan](../../../phase_j_implementation.md).

## 1. Scope and MVP decisions

| Owner | Responsibility |
| --- | --- |
| Backend — existing | Canonicalize frozen IR/schema, encrypt IR with AES-256-GCM, publish the immutable package, and authorize its exact ZIP hash. |
| J3 / J5 — existing | Verify and retain one bounded package snapshot; own its session and private RSA key; provide exclusive Material.Use. |
| J6 / J7 — existing | Verify signed authorization and open the session-bound Release key without exposing it outside the scoped callback. |
| J8 — this phase | Decrypt/authenticate, reuse G1 validation, cross-check package metadata/schema, calculate the IR hash and return an owned RAM candidate. |
| J9–J11 | Check live authorization and owner state, admit with the prepared execution ID, transfer ownership and release it at the appropriate lifecycle boundaries. |
| J14 | Compare the newly loaded hash/package against retained provenance before reattaching the same live expired execution. |

Implement a small `internal/services/productworkflow` package. Keep crypto/loading
in one file, ownership/cleanup in another, and use a private consistency helper
only where it improves review. Reuse the concrete runtimeir.Validator; do not
create a second IR validator, key service or protected execution engine.

MVP choices are explicit:

- One load per authorization preparation, not per device or node.
- Keep typed checked IR; discard complete plaintext JSON buffers after loading.
- Do not retain K after the J7 callback or RSA/package snapshots after the caller
  finishes their material use. Ordinary renewal reuses the active typed workflow.
- Hash exact authenticated bytes emitted canonically by Backend; no Go RFC 8785
  implementation, dependency or parse/reserialize hash path.
- Separate protected definition ownership from transferable live input state.
- No filesystem reread, database migration/write, HTTP endpoint, Wire change,
  device preflight/selection, execution dispatch, retry, global cache or worker.

## 2. Existing code and integration constraints

| Existing location | Reuse / constraint |
| --- | --- |
| `internal/validation/productpackage/verifier.go` | VerifiedPackage contains public package identity, parsed Manifest, InputSchema, decoded Nonce and the captured Snapshot. |
| `internal/platform/productpackage/reader.go` | Snapshot has ZIPBytes, ManifestBytes, WorkflowBytes and InputSchemaBytes. These are already captured; loading must not reopen the path. |
| `internal/validation/keyenvelope/open.go` | WithContentKey lends exactly 32 bytes synchronously; the callback may return a separately owned loaded candidate, but must not retain K. |
| `internal/validation/runtimeir/validator.go` | Validate(ctx, rawIR, deviceInputs) checks IR and actual inputs together and returns an owned Document, DeviceInputs and a complete RawIR clone on success. |
| `internal/validation/runtimeir/compatibility.go` | Existing handler/catalog/version and capability checks remain authoritative. |
| `internal/execution/ir/model.go` | Typed Document has mutable RawMessage/map/slice fields which need explicit release. |
| `internal/execution/runner/runner.go` | Runner.New borrows a checked Document and retains node/config and routing references. Closing the source while a runner is active is unsafe. |
| `internal/services/runadmission/service.go` | Development Admit validates, creates runner/admission records and persists. J8 must not call it: its side effects and new execution identity belong to later protected admission composition. |

G1 requires at least one input object. J8 therefore accepts the **actual ordered
selected-device inputs**, even though it does not receive serials or inspect
devices. Empty schemas use `{}` for each selected device. Never pass a fabricated
`{}` to bypass required inputs or expand G1 with a separate structural-only mode.
J11 will supply the real selection; J14 later supplies the retained live inputs.

## 3. Internal API and ownership types

```go
package productworkflow

type Request struct {
    Package      *packagevalidation.VerifiedPackage `json:"-"`
    Expected     packagevalidation.PublicPackage    `json:"-"`
    ContentKey   []byte                             `json:"-"`
    DeviceInputs []json.RawMessage                  `json:"-"`
}

type Loader struct {
    validator *runtimeir.Validator
}

func New(validator *runtimeir.Validator) (*Loader, error)
func (l *Loader) Load(ctx context.Context, request Request) (*Loaded, error)

type Loaded struct {
    Document      *ir.Document `json:"-"`
    RuntimeIRHash string       `json:"-"`
    inputs        []runtimeir.InputValues
}

func (l *Loaded) TakeInputs() []runtimeir.InputValues
func (l *Loaded) Close()
```

Use constructor injection with the existing immutable definitions, handlers and
Runtime version already supplied to the IR validator. A nil validator is a
configuration error. No service interface hierarchy, fake clock, separate logger
or dynamic provider registry is required. Tests should use the real validator.

Expected is the current J5 Binding.Package **after J6 matches all signed
execution/package/session fields**. Compare it against Package.Package, including
Product/Release/version/ZIP hash. Do not derive Expected from unverified manifest
JSON or another Launcher body. J8 is an internal loading primitive: it does not
prove Verify/Consume was called, enforce lease deadlines or accept cloud user IDs.
Those ordering guarantees remain the caller's responsibility.

ContentKey is a read-only J7 borrow, never copied into Loader or Loaded. Package
and DeviceInputs are also borrowed read-only during Load. The result owns its
Document and validated input maps; it retains neither caller input buffers nor
the captured package. On any Load error, return nil, never a partial candidate.

Loaded.Document is a trusted internal immutable borrow until Close. Future
runners may retain references for that same lifetime; it is not a public getter
or customer response. All request/output containers must serialize to `{}` and
must not be logged or embedded in transport DTOs.

## 4. Bounds and authenticated decryption

Perform this ordered pipeline with context checks between stages:

1. Check ctx and the constructor/caller contract. Require a usable Loader,
   non-nil Package/Snapshot, canonical Expected identity/version/hash and exactly
   ProductContentKeyBytes bytes. Reject invalid trusted dependencies safely;
   never allow a 16/24-byte key to silently select AES-128/192.
2. Match Package.Package to Expected and confirm its parsed Manifest identity/
   version agrees. Confirm Package.InputSchema equals the captured schema bytes.
   These are cheap captured-data checks, not another ZIP read/unzip/hash pass.
3. Require the verified AES-256-GCM algorithm, 12-byte decoded nonce, 16-byte tag
   declaration and at least 16 ciphertext bytes. Use J3's decoded Nonce and
   Snapshot.WorkflowBytes, not a caller-selected nonce/path or Backend wrapping
   contentKeyNonce. Defensively reject inconsistent lengths before GCM.Open can
   panic. J3 remains responsible for matching raw manifest/member hashes.
4. Calculate plaintextLength = len(workflowBytes) - ProductPackageGCMTagBytes.
   Reject more than RuntimeIRMaxContentBytes **before** allocating a plaintext
   buffer or running GCM. A zero-length authenticated message still fails IR
   validation. Do not add separate configurable package/member limits.
5. Apply the existing G1 combined RunRequestMaxContentBytes budget to plaintext
   plus all DeviceInputs, using subtraction to avoid overflow. Inputs must contain
   at least one actual object; G1 validates their types/required fields. This
   remains a byte budget, not a count/concurrency/device ceiling. A Product start
   transport fitting its HTTP cap is not a guarantee that IR-plus-inputs fits G1.
6. Construct standard AES and GCM using the fixed profile. Allocate a distinct
   owned plaintext destination of the bounded expected size. Register cleanup
   **before Open**, covering its full allocated capacity even if Open returns
   nil/error after overwriting destination bytes. Never decrypt in place over
   captured ciphertext or caller input buffers.
7. Call GCM.Open with the captured nonce and complete `ciphertext || tag`, and
   **nil additional authenticated data**, matching Backend. Wrong key, nonce,
   tag or ciphertext fails generically. Do not parse/use any plaintext before
   authentication succeeds. There is no alternate algorithm, AAD or key fallback.
8. Check ctx again after the bounded crypto operation. GCM is not interruptible;
   do not detach a goroutine that could outlive the J7 callback/key borrow.

If decryption is a private helper returning `([]byte, error)`, it owns and clears
the entire allocated destination on every failure, even when Open returns nil.
Only a successful return transfers that slice to Load, which immediately defers
its clearing. This keeps the private crypto known-answer test possible without
an exported decrypt API or a buffer that loses its cleanup owner.

Reuse ProductContentKeyBytes, ProductPackageNonceBytes, ProductPackageGCMTagBytes,
ProductPackageEncryptionAlgorithm, RuntimeIRMaxContentBytes and
RunRequestMaxContentBytes from shared constants. No unexplained limits live in
the loader. Crypto errors are sanitized/classified, not returned as raw Go text.

## 5. Reuse G1 and publish only a complete candidate

Call the injected validator **once**:

```go
checked, err := l.validator.Validate(ctx, plaintext, request.DeviceInputs)
```

Use real input objects in selection order. Reuse all existing checks: closed
IR structure, supported format/schema versions, graph/entry/ports, node contracts,
bindings, actual input values, registry availability, computed requirements and
Runtime compatibility. Do not recreate these checks in the loader or invoke node
handlers to prove executability.

- Cancellation/deadline remains its context classification.
- An invalid G1 result, including incompatibility, becomes generic protected
  package failure. Do not expose its diagnostics, paths, node IDs, names, types,
  unavailable handlers or Development FailureCode through the Product flow.
- VALID or VALID_WITH_WARNINGS is acceptable with zero errors, a non-nil checked
  Document, one owned non-nil input map per submitted device, and no FailureCode.
  Validate that trusted result shape before transferring it. Do not return or
  store the internal warnings in Loaded.
- Clear checked.RawIR, including on later failure. G1 currently clones the entire
  plaintext on success; retaining that clone alongside Document is unnecessary.
  The original GCM destination also stays under its own deferred cleanup.
- Cross-check section 6 and calculate section 7's hash. Only then transfer the
  owned Document/input maps into Loaded and perform a final ctx check before
  returning. A deferred candidate cleanup must cover any intervening failure.

G1 may allocate temporary decoded strings/maps before rejecting. J8 cannot wipe
unexported partial objects which G1 does not return. Drop references and prevent
publication; do not claim complete physical memory erasure or rewrite G1 solely
to expose those intermediates.

## 6. IR, schema and manifest consistency

Successful cryptographic authentication does not prove that package metadata
truthfully describes the plaintext. Apply these checks to the validated Document:

| Field | Required comparison | Reason |
| --- | --- | --- |
| Document.EntryNodeID | Exactly equals Manifest.EntryNodeID | The public manifest cannot point at a different entry. G1 separately checks its existence/type. |
| Document.InputSchema | Same JSON value as the verified public InputSchema | Launcher collected values against this form; decrypting a different contract must fail. |
| Document.RequiredCapabilities | Same ordered array as Manifest.RequiredCapabilities | Backend copies this exact IR array into the manifest. G1 separately verifies its computed node union and order. |
| Minimum Runtime versions | Manifest.MinimumRuntimeVersion **greater than or equal to** Document.MinimumRuntimeVersion | The release may intentionally require a newer Runtime, but cannot understate the executable IR requirement. |
| Document.FormatVersion / metadata | Existing G1 supported-format/source-graph checks | Manifest has no IR-format-version field; do not invent one or change the package format. |

For schema equality, decode both already validated reduced-schema JSON values
with standard encoding/json and compare their structural values. Object member
order/JSON whitespace and equivalent finite numeric spellings do not change the
schema; array order remains significant. This includes property types, bounds,
required fields and additionalProperties. Comparing only Properties/Required from
WorkflowInputs would miss its private compiled bounds. Do not require byte equality
or introduce a second JSON-schema/canonical-JSON library.

Backend builds manifest.minimumRuntimeVersion from the publisher's Release request,
not necessarily from IR.minimumRuntimeVersion. Equality would wrongly reject a
valid higher release floor. For example, IR 0.1.0 + manifest 0.2.0 is valid on a
Runtime already accepted by J3 for 0.2.0; manifest 0.0.0 + IR 0.1.0 is invalid even
on a newer host. Use the existing ir.CompareVersions. J3 and G1 already verify
host compatibility; no duplicate Runtime-version constructor parameter is needed.

Do not normalize/fix decrypted nodes, add missing targetMode values, reorder IR
capabilities or substitute a newer catalog definition to make a package pass.
Contract-invalid packages fail safely; the publisher must release a corrected one.

## 7. Runtime IR hash without a new canonicalization engine

The current Backend package builder calls toCanonicalBytes(input.runtimeIr),
which uses its existing RFC 8785 canonicalize dependency, before AES-GCM encrypting
those exact bytes. The signed ZIP hash binds that immutable ciphertext. Therefore
the initial internal provenance value is:

```text
runtimeIrHash = lowercaseHex(SHA-256(exact authenticated plaintext bytes))
```

Calculate it before clearing plaintext and publish it only after complete
validation/consistency success. Do not hash a reconstructed Go Document, use
json.Marshal as an RFC 8785 implementation, sort arrays, re-escape strings or
trust a Launcher/manifest-supplied plaintext hash. Those transformations can
change Unicode, HTML escapes, number spelling or serialization order.

This is the hash of **Backend's canonical payload**, not a claim that Runtime
independently certifies canonical serialization. Reuse G1's JSON acceptance;
do not add a general duplicate-key/canonicality framework in J8. The same
authenticated package always decrypts to the same exact bytes, which is the
needed identity for live reauthorization. No wire/package format change or new
Go dependency is required for this MVP.

J11 later retains this safe internal hash in execution provenance. At expiry
J9 drops plaintext while preserving that identity; J14 reloads the same package
and compares its newly computed hash to the trusted previous value. J8 has no
reauthorization mode, caller-supplied expected hash or permission to resume a run.

## 8. Loaded ownership, input transfer and cleanup

Loaded has one owner. It is not a process-wide cache and holds no request context,
K, private RSA key, lease/envelope, captured ZIP, raw plaintext or G1 RawIR clone.
The typed Document includes its needed InputSchema/config/binding data in RAM.
It can be borrowed immutably by multiple device runners for its owned lifetime.

TakeInputs transfers the validated ordered input maps once and sets the private
inputs field to nil. It returns nil after transfer or Close. This separates
customer execution state from the protected definition: future J9 hard expiry
must release the workflow while retaining live inputs/variables/checkpoints for
J14. The new owner must clean transferred inputs on failed admission, terminal
completion/cancel or owner exit; Loaded.Close must not wipe a transferred map.

Close is nil-safe and idempotent under exclusive ownership. It must:

1. Clear owned RawMessage buffers: Document.InputSchema, each node Config/Inputs
   value and all untransferred input-map values.
2. Clear/remove owned maps and slice elements so nested references are released;
   zero the typed Document, then nil its pointer and the inputs field.
3. Drop RuntimeIRHash from this handle. The later caller may retain its value
   separately as trusted provenance; it is not the workflow plaintext.

The typed model contains immutable Go strings and shared borrowed references.
Cleanup drops references and overwrites the mutable bytes this owner can reach;
it cannot guarantee erasure of string/GC/crypto scratch copies or OS paging.

No per-handle mutex or concurrent Close promise is required. Load calls on the
immutable Loader are independent and can run concurrently. For a particular
Loaded, ownership transfer, TakeInputs and Close are serialized by its caller.
Never close/mutate it concurrently with a reader. Before active cleanup the
future execution owner must fence/cancel work, **join every borrower**, release
runner/routing/config references, then Close. A runner's copied node index can
retain private fields even after one Document pointer is nilled; J9/J11 must
trace and release those references. J8 does not change the runner lifecycle now.

## 9. Enclosing J5/J7 pipeline and failure after Load

J8 itself does not Lookup/Consume/Close J5 sessions or verify/open envelopes. The
trusted caller composes the existing interfaces in this order:

```text
Lookup binding → J6 Verify → Consume exact binding → immediately defer Material.Close
    Material.Use:
        J7 WithContentKey:
            candidate = J8 Load(captured package, bound identity, K, real inputs)
    inspect the final Material.Use result
    on any outer failure: candidate.Close and return failure
    only after outer success: hand candidate to later final admission gates
```

Keep a deferred candidate-cleanup guard until ownership is explicitly transferred.
J8 may finish successfully and set candidate, then J7's post-callback context check
or Material.Use's owner check may reject the enclosing operation. That candidate
must be closed and never admitted. J7's key wipe does not clean J8's separate IR.
The same guard must run during panic unwinding; do not recover arbitrary panics
as normal validation or add test-only key-export/loading endpoints.

The caller passes an owner-and-request-linked context through the closure.
Material.Use's current callback has no context argument and checks owner state
before/after use; that does not make background use of K/snapshot safe. Loading
and validation remain synchronous within both borrows. Material.Close releases
the captured package/private key after the borrow; Loaded retains neither.

J8 success is a candidate, not an authorization/admission decision. J9/J11 must
still check current owner, lease budget/expiry, selected installation, live target
and one-time/saved-request replay before dispatch. Do not call Development
POST /runs or runadmission.Admit with decrypted JSON as an integration shortcut.

## 10. Errors, privacy and contextual logging

Reuse ErrProductPackageInvalid for GCM failure, plaintext/IR/input rejection,
schema/manifest inconsistency and decrypted compatibility failure. Public Product
start later maps this to J1's fixed 422 VALIDATION_FAILED response:
`Product package could not be used.`, retryable false. A protected package's IR
diagnostics must never be returned as the Development validation response.

Add only ErrProductWorkflowConfiguration in `pkg/x-error/product_workflow.go`
for missing/invalid trusted dependencies, malformed Expected, wrong key length
or an impossible successful-validator result shape. Preserve context.Canceled /
context.DeadlineExceeded through errors.Is. Unexpected operational validator
errors are sanitized to the configuration/internal classification; do not leak
their raw text or mislabel an internal failure as bad user content. Size failures
within this loader are generic package failure, not a new public size-detail API.

Use existing OperationError/WithOperation with fixed operations such as
load_product_workflow, decrypt_product_workflow, validate_product_workflow,
and match_product_workflow, and fixed safe reasons such
as package_binding_mismatch, gcm_invalid, plaintext_too_large, ir_invalid,
schema_mismatch or requirements_mismatch. No caller values in printable Detail.

Return safe context for the future service/API to log one ERROR with duration;
do not introduce per-helper duplicate logs or routine success logs. Never log
plaintext/ciphertext, IR diagnostics/node IDs, input values/names, schemas, keys,
tokens/envelopes, package paths, internal Loaded formatting or raw crypto errors.
Do not create saved events, artifacts or validation reports from this loader.

## 11. Test inputs and interoperability evidence

### 11.1 Keep v3's cryptographic proof separate from workflow validity

The [pinned v3 set](fixtures/v3/README.md), already vendored by J7, contains exact
Backend-produced ciphertext/nonce/K and canonicalRuntimeIrBase64/runtimeIrHash.
Use those unchanged bytes to check the private decryption helper's successful
GCM output and SHA-256. Normal tests must not regenerate or edit v1/v2/v3 vectors.
Tests may read Runtime-local `../../validation/keyenvelope/testdata/v3` relative
to the new service package; production code does no file I/O.

The historical v3 IR is **not** a current full-loader positive. In particular its
Screenshot has config `{}` while today's node contract requires targetMode; it
also includes utility.log, whose executable handler availability must not be
invented by this phase. Test successful authentication/decryption separately,
then require generic full-loader rejection under current contracts. Do not patch
the decrypted graph or enable missing handlers just to accept that fixture.

### 11.2 One small current-valid positive

Reuse `internal/validation/runtimeir/testdata/valid-delay.json` as the starting
current-valid Start → Delay → End IR, with the existing real catalog/flow handler
registrations. Empty schema + one `{}` input gives the smallest loading case.
Add a required input-bound Delay variant and multiple distinct input objects to
prove actual input validation/order/isolation; never execute the handlers.

Use an already supported Set Variable literal-string variant for Unicode/HTML
escaping hash checks and an allowed numeric-schema-bound variant for number
spelling. These are contract-valid data cases; do not enable utility.log or use
an invalid graph just to demonstrate a serialization difference.

For cross-producer known-answer data, create one inspectable test-only
`testdata/loading-v1.json` containing the canonical current-valid IR bytes, public
schema, fixed test nonce/K, Node-produced AES-GCM ciphertext and expected hash.
Generate it once using Backend's existing toCanonicalBytes utility and Node
crypto, record the recipe/source and pin its bytes. No Backend source/.env/DB
change or live signing/customer account is required. Normal Go tests consume
the committed bytes and require no Node/OpenSSL or sibling checkout. This is a
synthetic Node/Go loading fixture, not full live Backend package acceptance.

Tests can build a temporary ZIP around those crypto members using archive/zip
and obtain a real VerifiedPackage through J3, reusing its established fixture
patterns. This exercises current package validation without requiring a file
reader in Loader. Locally encrypt mutated negative IR with test-only keys/fresh
nonces where needed; do not claim Go round trips alone prove producer parity.

Add one J5/J6/J7/J8 composition check using existing session/key/signing helpers:
bind the actual generated package hash/session, verify a synthetic test grant,
Consume once, open/load inside both callbacks and close all temporary material.
The exact Backend v3 lease/envelope handoff remains covered by J7; this synthetic
current-valid composition proves Runtime wiring, not live Customer eligibility.

## 12. Implementation map and review order

| Location | Implemented J8 change |
| --- | --- |
| `internal/services/productworkflow/loader.go` | Concrete validator injection, bounds, GCM helper, ordered validation/hash flow and failure cleanup. |
| `internal/services/productworkflow/loaded.go` | Loaded definition, single-owner TakeInputs and idempotent owned-data cleanup. |
| `internal/services/productworkflow/consistency.go` | Only if useful: small local schema/metadata comparisons; no shared JSON framework. |
| `pkg/x-error/product_workflow.go` | One configuration sentinel; reuse existing package/context errors and OperationError. |
| Package-local tests and `testdata/loading-v1.json` | Actual validator, crypto known-answer, negative/ownership/concurrency cases and committed public synthetic fixture after test-scope approval. |
| Existing J5 session test file | Extend the established lease/envelope borrowing fixture for one current-valid full load and an outer-cancellation cleanup case; no J5/J6/J7 production change. |
| J8 spec, phase_j.md, plan.md and ordered plan | Replace specified status with actual evidence only after tests/builds run. |

Implement/review in this order: API/ownership/errors; bounded crypto; G1 reuse and
metadata/hash checks; cleanup/transfer tests; real J3/J5/J6/J7 composition; host
verification and evidence. Reuse shared constants; no constants file is needed
unless a genuinely new protocol value is discovered and explained.

Do not edit API routes, configuration, Wire generation, node contracts/handlers,
engine scheduling, repositories, migrations or other platform source. J11 will
need a protected checked-content admission seam: current Development Admit takes
raw IR and allocates its own group ID. Document that integration responsibility;
do not refactor admission or enable public start in this phase.

## 13. Acceptance criteria and proposed verification

Agree focused test scope before adding tests under Runtime AGENTS.md. Reuse real
validation/registry/session fixtures; no new emulator or customer DB is needed.

| ID | Case | Observable acceptance |
| --- | --- | --- |
| J8-01 | Current-valid positive | Real J3 capture + Node known-answer GCM + G1 validation returns one owned typed workflow and exact expected hash; no handler dispatch or persisted record. |
| J8-02 | Existing v3 bytes | Private GCM opening matches exact known plaintext/hash; current full loader rejects the historical invalid graph without repairing fixtures/contracts. |
| J8-03 | GCM rejection | Wrong K, changed nonce/tag/ciphertext, missing tag and nonempty-AAD ciphertext fail generically with nil candidate; invalid nonce/key lengths fail safely without panic. |
| J8-04 | Bounds | At-most-1-MiB plaintext and 4-MiB IR-plus-input budgets reuse G1 constants; one-byte overflow rejects before unbounded allocation. Authenticated empty/non-JSON/BOM/invalid UTF-8 plaintext rejects. |
| J8-05 | IR rules | Representative bad graph, bindings, format/minimum/capabilities and unavailable handler cases reuse G1 rejection; no detailed findings/partial data escape. Existing C/G1 contract tests remain authoritative. |
| J8-06 | Real device inputs | Required/wrong-type/unknown values reject; zero inputs rejects; ordered distinct valid inputs pass and remain independent owned maps. No fabricated empty-input bypass. |
| J8-07 | Metadata/schema | Entry/schema/capability mismatch rejects. Schema comparison includes constraints, ignores object order/whitespace and preserves array order. No nonexistent format/hash field is required. |
| J8-08 | Release version floor | Higher manifest floor passes on a compatible host; lower-than-IR floor rejects. No equality assumption against publisher Release metadata. |
| J8-09 | Exact provenance bytes | Hash matches Node-produced authenticated bytes, including Unicode/escaping/numeric representation cases; reserialization is not used. Same immutable payload has stable hash. |
| J8-10 | Cleanup/failure | Temporary GCM allocation and successful G1 RawIR clone have explicit deferred wipe; failures publish nil. Close clears owned RawMessages/maps/references and is nil-safe/idempotent. Caller package/raw input buffers are unchanged. |
| J8-11 | Input ownership transfer | TakeInputs moves once; subsequent calls return nil. Close clears untransferred inputs, but preserves transferred live-state maps for their new owner to clean. |
| J8-12 | Enclosing operation | J5/J6/J7/J8 happy path passes. Cancellation/owner rejection after successful Load closes the captured candidate; no outer failure can admit or retain its definition. |
| J8-13 | Context/concurrency | Already-cancelled/deadline requests fail; cancellation observed after crypto/validation returns no usable candidate. Independent Load calls share no mutable buffers and pass race checks. No concurrent-Close guarantee is invented. |
| J8-14 | Privacy/errors | Loaded/Request JSON exposes no content. Errors/log-safe context contain no IR, input/schema/node diagnostics, keys, tokens or provider details. No disk/SQLite cache or public plaintext endpoint. |
| J8-15 | Regression/hosts | J3/J5/J6/J7, G1 and relevant API regressions/build/vet pass; Windows agent/test cross-build is separate from native execution. The existing missing G22/H14/H15 process harnesses are explicitly reported if still absent. |

After code exists, planned checks from Runtime root include:

```bash
go test -count=1 ./internal/services/productworkflow ./internal/services/productsession ./internal/validation/keyenvelope ./internal/validation/executionlease ./internal/validation/runtimeir ./internal/validation/productpackage
go test -race -count=1 ./internal/services/productworkflow ./internal/services/productsession
go vet ./internal/services/productworkflow ./internal/services/productsession
make build
git diff --check
```

Format changed Go files, run relevant existing API regressions and compile the
Windows amd64 agent/focused test binaries. Do not execute Windows binaries on
Linux or describe compilation as native-host acceptance. Record any full-suite
failure caused by the existing missing process harnesses; their repair remains
the separate J15 gate. Do not implement later phases merely to make acceptance
appear complete.

No new Postman request exists for J8. Its inspectable fixtures, fixed expected
hashes and focused tests verify loading. Real preparation → authorization →
protected start comes after J10/J11 and the intervening manual acceptance rows.

## 14. Readiness review and handoff

| Review question | Decision |
| --- | --- |
| Are upstream primitives ready? | Yes: J3 captures the members, J5 lends them safely, J6 verifies authorization and J7 lends K. Their public HTTP composition is intentionally later. |
| Does current G1 fit? | Yes, with actual per-device inputs. Reuse its concrete validator once; do not split or duplicate structural/semantic validation. |
| Does hash calculation need a new dependency? | No. Backend already canonicalizes the authenticated payload; hashing its exact bytes preserves the required same-package identity. |
| Are metadata comparisons compatible with Backend? | Yes. Entry/schema/capabilities are copied from frozen content; the publisher-selected manifest Runtime floor can be higher than IR's minimum. |
| Is v3 a valid executable positive? | No. Preserve its crypto proof and expected full rejection; use a separate current-valid synthetic positive without weakening node rules. |
| Is input state accidentally lost at hard expiry? | No ownership ambiguity: TakeInputs explicitly transfers live inputs before definition cleanup; J9/J11 own that application lifecycle. |
| What remains for later integration? | J9 attempt/expiry fences and joined borrower cleanup; J10 process/HTTP preparation; J11 protected checked-content admission and privacy; J14 same-hash live reauthorization; J15/J16 live/native acceptance. |

This phase can be implemented with the existing code and the contracts above.
There is no required Backend schema/API or Runtime validator redesign. Its
completion is internal loading/ownership evidence; it does not make customer
Product execution or the entire Phase J complete.


## Implementation evidence — 2026-11-27

- Added productworkflow.Loader with concrete G1 validator injection, bounded
  AES-256-GCM opening of the captured bytes, actual ordered input validation,
  schema/entry/capability/version-floor comparisons and exact-byte SHA-256.
  No second validator, canonicalization dependency or raw JSON retention was added.
- Loaded owns typed definition data and untransferred checked inputs. Close clears
  reachable mutable buffers/maps/references; TakeInputs moves live input ownership
  once so later definition cleanup does not destroy the transferred state. Caller
  captures and raw inputs remain unchanged; single-owner cleanup is explicit.
- The GCM helper owns/clears its destination on failure and transfers it only on
  success. Load clears that plaintext and G1's full RawIR clone, closes failed
  candidates and returns only a complete successful result. J7 continues to own
  the callback key wipe; this loader stores no key/context/package snapshot.
- Committed four public synthetic Node-generated known answers: empty-input and
  required-input Delay workflows, Set Variable Unicode/HTML content, and numeric
  schema bounds. Generation used the existing Backend toCanonicalBytes utility,
  Node GCM and the established three-entry yazl format with fixed test-only K/
  nonces. Normal Go tests pin loading-v1.json to SHA-256
  c7df20df64cc38516fb3ede944f6a953606bcf1d597f83fc469801325c2aed23
  and need no Node or Backend checkout. No application secrets/config/DB were used.
- Real J3 capture/G1 tests pass for current positives, strict IR/input rejection,
  schema/manifest inconsistency, higher release-floor acceptance, size boundaries,
  wrong GCM material, cleanup/transfer, serialization and cancellation/concurrency.
  Unchanged historical v3 decrypts to the exact Backend plaintext/hash but fails
  full loading under current contracts. No historical fixture or node rule changed.
- Extended the J5 session tests with a reused synthetic lease helper. Actual
  Lookup/Verify/Consume/Material.Use/J7 opening/J8 loading succeeds for the current
  package. Request cancellation and owner loss after Load return no candidate and
  close its already-created definition; RSA/K cleanup remains confirmed. These
  tests do not run a workflow or prove live Customer/Backend HTTP eligibility.
- Fresh go test -count=1 passes for all internal and pkg packages, including API,
  package, J5/J6/J7 and G1 regressions. Focused race checks pass for productworkflow,
  productsession, keyenvelope and executionlease. make fmt, make build, focused
  go vet and git diff --check pass using the existing go1.27.4 installation.
- Windows amd64 agent and J8/J5 test binaries cross-build successfully. They were
  not executed on Linux; native Windows acceptance remains pending.
- The unchanged cmd/agent testdata directory still lacks g22_acceptance.py,
  h14_acceptance.py and h15_acceptance.py, which blocked the earlier full-tree
  regression run. This task ran internal/pkg regressions rather than rerunning
  that known-broken full-tree command. No claim of a green complete Runtime suite;
  restoring those harnesses remains the recorded J15 gate.
- No API, execution dispatch/gate, Wire/generated code, dependency, migration,
  application database, real .env or other-platform source change. J7 work already
  present in the checkout was preserved. J9–J11 and live/native acceptance remain
  separate deliveries.
