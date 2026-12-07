# T20 — Publisher-message contracts and Backend compilation

## Overview

A publisher can attach a short success or failure message to any workflow node.
For example, a Tap may report “Submit button tapped” instead of exposing technical
coordinates to a customer. The message describes the node's execution outcome;
it does not prove that the application accepted an order or claimed a coupon.
Business confirmation still requires an explicit check and the appropriate branch.

T20 adds the common source/IR contract and Backend validation/compilation. It also
fixes the safe event contract for the later consumers. T21 implements Studio
editing, T22 implements Runtime decoding/compilation and atomic event emission,
and J13/T24 implement Product streaming and Launcher consumption. Creating this
spec does not make those features available in the current Runtime.

```mermaid
flowchart TD
    S[Publisher node with optional messages] --> V[T20 Backend validation]
    V -->|Invalid| X[Existing diagnostics; no executable IR]
    V -->|Valid| C[Shared live and frozen compiler]
    C --> I[IR v1 with canonical messages; minimum Runtime 0.3.0]
    I --> P[Existing frozen revision and encrypted package path]
    I -. T22 .-> R[Execute node and decide retry or final outcome]
    R --> D[Commit outcome and optional message together]
    D -. Development delivery in T22 .-> U[Studio monitoring]
    D -. Product projection in J13 and T24 .-> L[Launcher monitoring]
    R -->|Cancel or authorization stop| N[Existing lifecycle signals; no synthetic failure message]
```

**Status:** Backend implemented and focused acceptance verified — 2026-12-06.
Runtime emission/local compilation and Studio editing remain T22 and T21.
See section 13 for the checks actually run and their limitations.
**Owner:** Backend/specs. **Prerequisites:** existing T01/T12 contracts and shared
live/frozen compiler. Outstanding T11 measurements remain outstanding; Backend
contract work does not close the sustained-performance gate.

**Release:** Runtime remains **0.3.0** through T24. Source schemaVersion and IR
formatVersion remain 1. The actual Runtime needs T22 support before message-bearing
graphs/IR are usable. No live database operation, package publication or source
implementation is authorized by this document.

## 1. Scope and simplest implementation

| T20 owns | Later owner |
| --- | --- |
| Common Editor Graph node `messages` field and validation | T21 Studio draft/form/serialization support |
| Matching IR field, canonical encoding and feature minimum | T22 local source/IR parsing, compiler and admission parity |
| Existing Backend draft/live and frozen compilation preservation | Existing package builder consumes the finalized frozen IR |
| Exact safe event and emission semantics | T22 shared coordinator/checkpoint/event delivery implementation |
| Product event allowlist handoff | J13 Product projection and T24 Launcher UI/reconnect |
| Focused Backend acceptance and reusable parity fixture | T22 Runtime migration/atomicity and T23 integrated measurements |

This is static common node policy, beside timeout/retry/post-delay/errorPolicy.
It is not an input binding, Node Definition property, editor-only label or handler
return value. Reuse existing validation, compiler and revision modules. No new
endpoint, DTO family, service/module, dependency, capability, node type, Prisma
column or Backend migration. Do not add message handling separately to each node.

## 2. Inspected starting point

Paths in this table are relative to their named repository.

| Current source | Verified behavior | Required treatment |
| --- | --- | --- |
| Backend `src/routes/workflow-validation/workflow-validation.model.ts` | Strict EditorGraphNode has timeout/postDelay/retry/error settings and loose JSON-object editor metadata; no messages | Add one optional strict common message object; preserve editor flexibility |
| Backend `src/routes/workflow-validation/validator/editor-graph.validator.ts` | Contract parse issues become safe EDITOR_GRAPH_CONTRACT_INVALID diagnostics with bounded paths | Reuse this route; never include rejected text in diagnostics |
| Backend `src/routes/workflow-compiler/workflow-compiler.model.ts` | Strict RuntimeIrNode has no messages | Add matching bounded field without defaults |
| Backend `src/routes/workflow-compiler/workflow-compiler.service.ts` | One validated builder serves live/frozen compilation; numeric version reduction includes loop/post-delay floors | Preserve canonical messages and include their independent feature floor |
| Backend `src/routes/project-draft/project-draft.model.ts` | Draft Editor Graph/IR are opaque JSON-object caches | Preserve authored JSON; do not introduce a second message DTO or trust cached IR |
| Backend `src/routes/workflow-revision/workflow-revision.util.ts` | Freeze keeps graph JSON; finalized hash includes graph and authoritative compiled IR | Existing hashing covers messages; no new hash algorithm/version |
| Backend `src/routes/submission/scan/submission-scanner.service.ts` | Revalidates/recompiles frozen source using frozen definitions | Preserve frozen text; never read current draft/catalog for message replacement |
| Backend `src/routes/product-release/services/product-release-package.service.ts` | Existing package service handles encrypted Runtime IR | Audit preservation; do not change archive format or add a public message file |
| Runtime `internal/services/checkpoint_finish.go`, `checkpoint_events.go` | Finish and events share a transaction and already-finalized attempts do not append again | T22 extends this path, not a second message writer |
| Runtime `internal/execution/event_validation.go` and event-table CHECK | Closed four-type event union | T22 adds PUBLISHER_MESSAGE with strict validation and a new Goose migration |
| Prepared J13 spec | Adds two authorization types and a closed Product projection | Preserve T22 messages when extending persistence; explicitly allow their safe projection |

T20 makes no claim that the currently strict Runtime accepts this field. T21/T22
must update their respective schema copies before a publisher enables it there.

## 3. Exact source contract

### Placement and fields

Every Editor Graph node may contain:

```json
{
  "messages": {
    "success": "Submit button tapped",
    "failure": "Could not tap the submit button"
  }
}
```

This is a node fragment. Both keys are optional; `messages` itself is optional.
Unknown keys inside this object reject. `messages: null`, arrays, primitives and
non-string outcomes reject. A binding/expression object in either outcome rejects.

| Property | Contract |
| --- | --- |
| `success` | Optional static Unicode string, at most 1024 UTF-8 bytes |
| `failure` | Same bounds and validation |
| Encoding | Well-formed Unicode/UTF-8; reject unpaired surrogate escapes and U+0000 |
| Empty string | Disabled for that outcome; canonical IR omits it |
| Empty object or missing messages | No configured message |
| Whitespace/newlines | Preserve exactly; no trim, newline normalization or coercion |
| Templates/markup | No interpolation or HTML/Markdown execution; render literal text |

The size is the UTF-8 byte length of the decoded string, not JSON source length,
UTF-16 code units or escaped serialization length. Vietnamese and emoji share
the same byte budget. Validating well-formed Unicode must happen before an encoder
can silently replace an unpaired surrogate. `"\\u0000"` as six literal characters
is ordinary text; the decoded NUL character is invalid.

Whitespace-only nonempty text remains valid static text; no hidden normalization
changes its meaning. Studio can warn about unhelpful text, but cannot claim the
Backend discards it. `${value}`, `{{value}}` and `<b>text</b>` are literal text,
not templates or instructions. Do not add an expression parser or denylist.

Add a named shared constant such as
`WORKFLOW_NODE_MESSAGE_MAX_UTF8_BYTES = 1_024` under the existing workflow-validation
constants. Reuse one schema/refinement for source and IR rather than separate
length/Unicode logic. Prefer a local schema helper only if existing schema utilities
do not already cover these checks; no generic new messaging service.

### Example complete source node

```json
{
  "id": "tap-submit",
  "type": "android.tap",
  "config": { "targetMode": "ABSOLUTE_PIXELS" },
  "bindings": {
    "x": { "kind": "LITERAL", "value": 410 },
    "y": { "kind": "LITERAL", "value": 450 }
  },
  "messages": {
    "success": "Submit button tapped",
    "failure": "Could not tap the submit button"
  },
  "postDelayMs": 1000,
  "errorPolicy": "STOP",
  "editor": { "x": 200, "y": 0, "name": "Submit" }
}
```

`editor.messages` is ordinary presentation metadata and never configures Runtime
events. Root-level `messages` is executable policy. Do not read execution messages
from node names/descriptions, config.yaml, handler config or device text.

## 4. IR encoding, compilation and compatibility

### Canonical representation

Add optional `messages` to RuntimeIrNode with the same shape/validation as source.
Do not insert `.default({})` or empty-string defaults. The compiler builds a fresh
object in success/failure order and retains only nonempty strings.

| Source value | Canonical compiled value |
| --- | --- |
| Missing, `{}`, or both outcomes empty | Omit `messages` entirely |
| `{success:"", failure:"Unable to tap"}` | `{messages:{failure:"Unable to tap"}}` |
| `{success:"Tapped"}` | `{messages:{success:"Tapped"}}` |
| Both nonempty | Preserve both strings exactly |

The IR parser may accept the same empty source forms for cross-platform parity;
they have no emission effect and the canonical compiler still omits them.
Do not mutate the parsed source or stored draft to achieve IR normalization.
Absent/empty forms compile identically when all other input is equal, but their
authored source JSON may have different revision hashes. That is existing behavior.

Preserve graph order, bindings, capabilities, policies and complete editor omission.
No synthetic Log node or extra control-flow edge is generated. Standard graph/IR
and revision aggregate byte limits remain; two valid per-node strings do not
override the existing 1 MiB document or 2 MiB revision limits.

### Feature-derived minimum

Add `RUNTIME_IR_PUBLISHER_MESSAGES_MINIMUM_VERSION = '0.3.0'` beside the existing
loop/post-delay compiler constants. Any preserved nonempty outcome activates it,
even if that outcome is unlikely or belongs to End. Empty/missing messages do not.

The final minimum is the numeric SemVer maximum of referenced definitions,
controlled-loop floor 0.2.0, positive post-delay floor 0.3.0 and message floor 0.3.0.
Do not compare version strings lexically or replace a higher definition minimum.

| Ordinary definition minimum 0.1.0 unless stated | Expected minimum |
| --- | --- |
| Acyclic, messages missing/empty, no positive delay | 0.1.0 |
| Controlled loop, messages missing/empty, no positive delay | 0.2.0 |
| Either outcome nonempty, including failure-only | 0.3.0 |
| Message plus definition requiring 0.10.0 | 0.10.0 |

Runtime T22 independently enforces message support/minimum during IR admission,
including forged lower declared minima, and preserves the same encoding locally.
Earlier 0.3.0 builds lack this feature even though the application version matches:
align tested binaries/Studio bundles with T22, and do not claim the existing
runtime-info supported-node list advertises common policy support. No new catalog
capability/version bump is introduced for each task. Older strict decoders reject
unknown fields; never silently strip configured messages to force compatibility.

## 5. Draft, revision and encrypted-package preservation

1. Save/load keeps authored root-level `messages` in existing graph JSON.
2. Existing live compilation validates it and emits canonical executable policy.
3. Revision freeze captures the graph independently of subsequent draft edits.
4. Submission validation recompiles that frozen graph with frozen definitions.
5. Finalized revision hashing covers both the source and authoritative IR.
6. Package build encrypts that finalized IR through the existing path.
7. Later Runtime decryption validates the IR and executes the configured policy.

No plaintext package entry, manifest field or package-format revision is needed.
Messages stay encrypted with workflow.enc content until Runtime consumes it;
only configured outcome text is intentionally disclosed as events at execution.
Changing a message in a new draft must not rewrite a finalized revision/package.
Existing draft IR caches remain untrusted. Hash checks detect changes without
adding a separate message hash, table or duplicate source snapshot.

## 6. Shared execution semantics handed to T22

Backend encodes these rules; it does not execute or persist Runtime events.

| Situation | Required message behavior |
| --- | --- |
| Confirmed SUCCEEDED visit | Emit configured success once, regardless of the selected success/rule/default port |
| Check Element succeeds with `exists:false` | Still a successful check; message does not assert existence |
| Handler failure eligible for retry | No failure message; retain existing attempt/retry events |
| Retry eventually succeeds | Emit success for that final successful attempt only |
| Final FAILED/TIMED_OUT, no retry | Emit configured failure once, including a handled error branch |
| Failure-only/success-only configuration | Emit only for its configured eligible outcome; no default text |
| Retry unsafe despite remaining attempts | It is a final failure and may emit failure; never force a retry for messaging |
| Cancel, owner stop, authorization stop or crash recovery | Existing lifecycle events; no synthetic success/failure message |
| Successful node followed by post-delay cancellation/expiry | Keep committed success message; do not retract or relabel it |
| Binding/output/routing failure finalized as ordinary node failure | May emit failure after the normalizer/retry/control decision is frozen |
| Infrastructure/persistence failure with no confirmed finish | No message claiming a committed outcome; existing fatal/reconciliation policy |
| Repeated loop visit | One eligible message per committed visit; never deduplicate by node ID or equal text |
| Already-finalized checkpoint/replay | No new message; replay returns the same existing event/cursor |

Select text from admitted immutable node policy after final normalization/retry/
route/control decisions. Do not derive it from error strings, outputs or a handler.
Checkpoint replay/unknown-commit reconciliation must reuse the existing attempt
identity and state fence. No separate retry loop or message delivery receipt.

T22 appends the message in the same finish transaction, with event order:

```text
NODE_ATTEMPT_STATE_CHANGED
PUBLISHER_MESSAGE (only when eligible/configured)
DEVICE_EXECUTION_STATE_CHANGED (when changed)
RUN_GROUP_STATE_CHANGED (when changed)
```

A retry-scheduled attempt keeps its original ordering and has no publisher message.
The message uses the same finish timestamp. Notify observers only after commit;
rollback publishes neither state nor text. Append failure rolls back the complete
finish; do not commit state and later insert the message best-effort. Committed
terminal messages precede terminal group events so consumers that stop following
a completed group do not miss its last configured outcome.

## 7. Exact safe event and streaming boundary

The stored publisher event and its Development/Product wire shape have exactly:

```json
{
  "cursor": "1205",
  "type": "PUBLISHER_MESSAGE",
  "occurredAt": "2026-12-05T10:00:00.000Z",
  "runGroupId": "11111111-1111-4111-8111-111111111111",
  "deviceExecutionId": "22222222-2222-4222-8222-222222222222",
  "payload": {
    "outcome": "SUCCESS",
    "message": "Submit button tapped"
  }
}
```

- `outcome` is exactly SUCCESS or FAILURE, not the full internal attempt status.
- `message` is nonempty, valid under section 3, copied exactly from the selected
  admitted policy. No prefix, variable substitution or appended error details.
- UUIDs/timestamps/cursor follow existing A6 validation. Device must belong to
  the indicated run; durable run kind selects Development versus Product delivery.
- No nodeId, nodeAttemptId, handler/type, attempt number, selected port, coordinates,
  ADB serial, outputs, artifact IDs, arbitrary metadata or raw error fields.
- The payload is exactly two fields; unknown/malformed/null/oversized data fails
  closed. Complete serialized JSON must still satisfy the existing 16 KiB cap.

The event deliberately has no attempt FK: idempotence comes from the finish
transaction and existing finalized-attempt guard, not a new message identity.
T22 extends SQL/domain correlation checks to permit this device-correlated,
non-attempt event without weakening the attempt/retry constraints.

| Surface | Allowed behavior after its implementation |
| --- | --- |
| Development `/events` after T22 | Existing four types plus Development PUBLISHER_MESSAGE; continue suppressing every Product row |
| Product `/product-events` after J13 | Existing four safe Product kinds plus Product PUBLISHER_MESSAGE; suppress Development rows and private attempt/retry events |
| Customer payload mapping | Build a fresh allowlisted object; do not serialize raw events and remove fields afterward |
| Snapshot after replay expiry | Repair current run state; no promise of reconstructed historical messages |

Use the existing global cursor, journal retention, replay floor, authenticated
transport and bounded client buffers. SSE consumers deduplicate by processed
cursor, never text or node identity. Two identical texts from two visits are
distinct legitimate events. No heartbeat with a hidden cursor and no new log API.

### T22/J13 migration handoff

T20 writes no SQL. T22 creates the new timestamped embedded Goose migration for
the five-type union (original four plus publisher messages). It preserves cursors,
indexes including T04's attempt index, references, classification and replay state.
No separate message table or schema field storing message history is needed.

J13 subsequently extends that five-type union to **seven persisted types** by
adding its two authorization events. Its Product allowlist becomes **five types**;
Development delivery remains the T22 **five-type, Development-only** view. The
authorization event's group-only correlation stays distinct from publisher
messages' required device correlation. Preserve these constraints when rebuilding
the table; never restore J13's obsolete four/six-type assumptions.

## 8. Security, customer meaning and efficiency

Configured text is intentionally customer-visible workflow content. The publisher
must not put secrets in it. Runtime can validate shape/size, but cannot infer
whether arbitrary static prose discloses a business secret. Do not describe the
event as exposing no workflow content at all; it exposes this explicit exception.

Keep raw inputs, variables, XML, IR, crypto material, errors and operational logs
out of messages. No automatic interpolation. Studio/Launcher render literal text
without HTML execution; URLs or control characters are not executable commands.
Validation logs carry fixed classification/path, never rejected/authored text.

Default disabled means existing workflows add no events. An enabled outcome adds
at most one small event per final visit in the already-required transaction, no
extra commit, timer, logger goroutine, broker or customer-message database.
The unchanged 10,000-event global window includes these messages: enabled rapid
loops shorten retained history. No invisible throttling or guaranteed full logs.
T22/T23 measure enabled/disabled throughput and retained SQLite/WAL/RAM separately.

The per-message limit does not authorize an unbounded graph: preserve aggregate
payload limits and current graph/node limits. Existing permanent run summaries
are not deleted by message retention. The extra publisher event has no attempt
reference, so it must not create a second attempt-retention dependency.

## 9. Backend source map and implementation sequence

Paths below are relative to `a2matex-be/`; confirm actual checkout before edits.

| Existing location | Change |
| --- | --- |
| `src/shared/constants/workflow-validation.constant.ts` | Shared 1024-byte message bound |
| `src/routes/workflow-validation/workflow-validation.model.ts` | Reusable strict message schema; optional common EditorGraphNode field |
| `src/routes/workflow-compiler/workflow-compiler.model.ts` | Reuse exact schema for RuntimeIrNode, no default insertion |
| `src/routes/workflow-compiler/workflow-compiler.constant.ts` | Independent named 0.3.0 message feature floor |
| `src/routes/workflow-compiler/workflow-compiler.service.ts` | Canonical outcome copy and numeric feature-floor reduction for live/frozen paths |
| `src/routes/workflow-validation/validator/editor-graph.validator.ts` | Reuse diagnostics; production change only if refinement paths need alignment |
| `src/routes/project-draft/project-draft.model.ts` and revision freeze utilities | Verify passthrough/hash behavior; no duplicate schema or gratuitous edits |
| `src/routes/submission/scan/submission-scanner.service.ts` | Reuse frozen compiler; change only if an actual preservation gap is found |
| `src/routes/product-release/services/product-release-package.service.ts` | Verify final IR encryption preservation; no archive redesign |
| Existing tests under `src/routes/workflow-validation/test/` | Model, live compiler and shared fixture acceptance |
| Existing revision/submission scanner tests | Frozen-source isolation, deterministic compilation and hash coverage |

Implementation order: constants/schema → IR schema → canonical compiler/version
logic → focused existing-suite acceptance/parity fixture → frozen-source checks →
build/lint/review → status update with exact evidence. Keep new code in existing
modules. Editing tests still requires agreeing on their scope under repository
instructions; this specification is not permission to create or run new tests.

## 10. Focused Backend acceptance and Runtime parity fixture

Use a few table-driven groups in existing test files. No broad new test framework,
new unit test for every helper or live database/package publication is required.

| Group | Minimum acceptance |
| --- | --- |
| T20-A: shape and text | Missing/object/one/both/empty succeed; null, wrong types, unknown keys, NUL, unpaired surrogate and over-1024-byte text reject with safe paths; include ASCII, Vietnamese, emoji, newline and literal template/markup text |
| T20-B: canonical compiler/version | Live compile preserves text, omits empty outcomes/object, leaves unrelated nodes/fields intact; 0.1.0/0.2.0/0.3.0/0.10.0 floors; failure-only config and positive post-delay combinations; authored maps not mutated |
| T20-C: frozen revision/package handoff | Frozen graph text survives compilation after live draft/catalog changes; edited text changes finalized content hash; repeated same frozen scan converges; package service receives the same finalized IR without a plaintext message entry |
| T20-D: limits/parity | Existing graph/IR/revision aggregate limits still apply; fixture contains accepted IR projections and safe diagnostics for T22 to reuse; invalid compilation returns no partial IR |

Boundary data should include exactly 1024 ASCII bytes; 1025 ASCII bytes; 256
four-byte emoji (valid 1024-byte boundary); and a multibyte string crossing the
limit while its JavaScript `.length` is still below 1024. Test actual decoded NUL
separately from literal backslash-u text. Preserve original Unicode without NFC
normalization; escaped and literal equivalent characters decode identically.

Add one public fixture such as
`src/routes/workflow-validation/test/fixtures/publisher-message-parity.json`.
Follow the existing post-delay fixture style: stable case ID, common base graph/
definitions, per-case source override, expected validation diagnostics or canonical
IR projection/minimum. Include source and IR validation variants for malformed
objects, empty canonicalization, text boundaries and independent version floors.
No account data, real package content, credential or private device output.
T22 copies the fixture and compares normalized JSON results, not English parser
error strings, Zod internals or raw object property insertion order.

T20 is complete when these Backend groups, appropriate existing regression suites,
`npm run build`, `npm run lint` and diff checks pass and the evidence is recorded.
For T20 a controlled package-service handoff is enough; real encrypted execution,
SQLite migration and SSE outcome delivery are explicitly not claimed.

## 11. Handoff acceptance for T21, T22 and J13/T24

| Owner | Required later evidence |
| --- | --- |
| T21 Studio | Disabled by default; edit/cancel/save/reopen/duplicate/undo preserve root policy; UTF-8 limits match; common settings do not depend on node catalog entries; parser safely accepts new Development event type when T22 delivers it |
| T22 Runtime | Backend fixture parity; independent IR version enforcement; atomic success/final-failure event, no transient-retry/control message, rollback/replay/unknown-commit safety; message before terminal group event; repeated visits/device isolation; migration preserves old events/indexes/floors |
| T22 Development consumer | Existing technical step/status events remain available; publisher messages are additional, not replacements; no Product event leaks and no schema parse failure hides ordinary progress |
| J13 Product projection | Seven persisted/five public Product/five Development-only types; exact safe publisher payload; hidden private fields stay hidden; original replay/wakeup/cursor semantics preserved |
| T23 performance | Enabled and disabled loops with connected/disconnected SSE; bounded buffers/history and no extra commit per configured message |
| T24 Launcher | Literal text + device identity from safe snapshot mapping; cursor dedupe, bounded UI history and replay-expiry repair; no fabricated business confirmation or promise of complete history |

No new public endpoint is introduced by messages. Existing execution and
authorization status stays visible even when messages are absent or replay history
has expired. Do not release a Studio/Launcher parser that rejects the newly allowed
event while claiming integration is ready.

## 12. Review result and deferred work

The inspected Backend has a single appropriate schema/compiler seam, opaque draft
storage and a frozen recompilation path. The smallest implementation adds common
policy there and reuses revision hashing/encryption. No persistence schema change
or catalog seeding is justified for T20.

The important cross-phase corrections are explicit: J13 must preserve T22's event
union; messages carry no technical attempt/node fields; retry/control outcomes
must be finalized before selecting text; aggregate limits still apply; current
0.3.0 binaries without T22 do not become compatible merely because this spec exists.

Deferred: T21 UI, T22 Runtime implementation/migration, J13 Product transport,
T24 Launcher delivery, live/native/real-device acceptance, dynamic templates,
localization, per-branch custom messages, rich rendering, message search/export,
separate archives, throttling policies, and T25–T37 list-item/collection work.
Each implementation owner must re-check its actual checkout before applying the
handoff. Only Backend T20 is implemented; later consumer tasks are not.

## 13. Implementation and acceptance record — 2026-12-06

The five production changes are the shared message limit, reusable source/IR
schema, message feature floor and canonical compiler mapping. Draft/revision/
scanner/package production paths needed no extra logic: existing frozen JSON,
hashing and canonical encryption input already preserve the admitted policy.
No dependencies, endpoints, catalog rows, Prisma changes or migrations were added.

| Evidence | Result |
| --- | --- |
| Focused source/compiler/service/frozen-scan/revision suites | 5 files, 241 tests passed |
| Broader existing regression run, excluding PostgreSQL suite | 29 files, 379 tests passed, one existing skip |
| `npm run build` | Passed |
| `npm run lint` | Passed; warnings remain in untouched files, none in changed files |
| Touched TypeScript/JSON Prettier and diff checks | Passed |
| Full `tsc --noEmit --incremental false` including tests | Five pre-existing diagnostics remain; a read-only HEAD source overlay reproduces the same five, with no new T20 diagnostics |
| Reusable T22 fixture | `publisher-message-parity.json`: 20 compiler cases and 6 UTF-8 boundary recipes |

The fixture is under Backend `src/routes/workflow-validation/test/fixtures/`.
Tests cover strict source/IR messages, missing/empty canonicalization, Vietnamese/
emoji byte boundaries, NUL/lone surrogates, whitespace/literal markup/templates,
numeric minimum-version composition, no input mutation, live-draft read counts,
aggregate size enforcement, frozen compilation/hash isolation and deterministic
scan results. The real package builder is exercised with a controlled key-service
double: its encryption input equals finalized IR and its archive retains three
entries without plaintext message data. This does not claim real cryptographic
interoperability or live package publication.

The baseline test-type diagnostics are the existing scanner `InputJsonValue.nodes`
access, three existing nullable draft-IR accesses and the e2e `supertest/types`
import. They are outside this feature and were not repaired here. Build excludes
those test-only failures; executable Vitest acceptance above passes.

Not run: PostgreSQL/live database/catalog operations, actual cloud package build,
Runtime parsing/emission/SSE, Studio/Launcher UI, native Windows or Android-device
acceptance. T21/T22/J13/T24 remain pending and existing Runtime 0.3.0 binaries must
not be described as message-capable until the corresponding implementation lands.
