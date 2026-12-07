# T22 — Runtime committed publisher messages

## Overview

T22 makes the Runtime execute the optional Run messages configured in Studio.
When a node finishes successfully, it can report its configured success text.
When a node finally fails, it can report its configured failure text. For example,
“Submit button tapped” describes a completed command; it does not prove the app
accepted a form. A Check Element or another explicit check establishes that result.

The Backend already preserves this policy in compiled workflows under
[T20](t20_backend_publisher_messages.md). Studio editing and the bounded display
are implemented under [T21](t21_studio_publisher_messages.md). Before T22 the
Runtime rejected the new field. T22 implements local decoding/compilation, outcome selection,
atomic event persistence and Development delivery through the **existing SSE
connection**. It does not introduce a second message stream.

```mermaid
flowchart TD
    S[Studio graph or decrypted package IR] --> V[T22 shared message validation]
    V -->|Invalid| X[Existing bounded diagnostics; no run]
    V -->|Valid| A[Existing attempt, normalization and retry decision]
    A -->|Retry or lifecycle stop| N[Existing signals; no publisher message]
    A -->|Eligible final outcome| P[Choose configured static text]
    P --> C[Same finish transaction: outcome, message and state events]
    C -->|Rollback or unconfirmed commit| F[Existing checkpoint reconciliation; no speculative delivery]
    C -->|Confirmed commit| J[Existing bounded event journal]
    J --> D[Development events SSE: technical events plus publisher text]
    D --> U[T21 Studio Run panel]
    J -. Product delivery deferred to J13 and T24 .-> L[Launcher Product stream]
```

**Status:** implemented and controlled Linux acceptance verified — 2026-12-06.
See section 14 for evidence, measurement limits and the remaining integration gates.
**Owner:** Runtime. **Prerequisites:** T03 repeated-visit identity, T04/T05
retention, T13 pacing, T20 contracts and the existing G/H/I/J execution paths.
T21 is ready for controlled consumption; live acceptance requires this build.
**Release:** Runtime **0.3.0**, unchanged through T24. Editor Graph schemaVersion
and Runtime IR formatVersion remain 1.

Sections 1–13 preserve the approved implementation contract and inspected starting
point. Section 14 records the implementation and executed checks. Migration tests
used disposable stores; no user-store migration, real device, live Backend or
Studio/Launcher source/binary update was performed.

## 1. Scope and boundaries

| T22 delivers | Reuse / later responsibility |
| --- | --- |
| Common source/IR message model, strict decoding and canonical compilation | T20 is the contract reference; no node-catalog change |
| Independent message-feature minimum during IR admission | Existing numeric version reduction and runtime-version rejection |
| One outcome-to-message selection in shared attempt completion | No changes to individual Android/control handlers |
| Atomic optional event in the existing finish transaction | Existing sequence fence, retry decisions and commit reconciliation |
| One embedded event-union migration | Existing Goose provider, startup ownership and migration reporting |
| Development publisher events on `GET /api/v1/events` | Preserve all four technical event types and Product suppression |
| Bounded retention and focused measurements | Existing maintenance; T23 owns combined/longer acceptance |
| Durable Product message preparation and safe handoff | J13 exposes Product SSE; T24 implements Launcher consumption |

No new endpoint, subscription, message table, delivery receipt, visit identity,
durable variable, broker, background message writer, config.yaml option, dependency,
handler registration or message capability is needed. Wait Variable, Log execution,
Find Element and the other deferred tasks remain deferred. Defining message policy
on a catalog node must not make an unsupported handler executable.

## 2. Inspected implementation seams

Paths in source tables are relative to `a2matex-runtime/` unless named otherwise.

| Source | Current behavior / required extension |
| --- | --- |
| `internal/validation/editorgraph/model.go`, `decoder.go` | Optional common policies, strict node keys and raw-field decoding; add messages without weakening `editor` metadata flexibility |
| `internal/execution/ir/model.go`, `identifiers.go` | Executable node policy and `Node.MinimumRuntimeVersion`; add optional message policy and compose its independent floor |
| `internal/validation/service/compile.go` | Builds canonical IR; copy nonempty policy before reducing the node minimum |
| `internal/validation/runtimeir/decode.go`, `compatibility.go` | Independent strict IR admission; accept/validate policy and reject a forged declared minimum |
| `internal/execution/attempts/completion.go` | Normalizes evidence, selects retry/route, then resamples control; choose text only after those decisions |
| `internal/execution/attempts/variables.go`, `coordinator.go`, `screenshot.go` | Set Variable candidate rejection and Screenshot pairing can recompute completion; keep the final policy attached to the recomputed finish |
| `internal/execution/checkpoint.go` | Internal finish DTO carries approved outcome data; add an optional selected message, not the full graph/policy |
| `internal/services/checkpoint_finish.go`, `checkpoint_events.go` | Already-finalized guard, state/artifact writes, event batch and read-back predicate; extend the same batch |
| `internal/repositories/execution_admission.go`, `execution_history.go`, `internal/execution/repository.go` | CREATED currently returns no frozen snapshot; reuse transaction-local snapshot mapping to capture the admission boundary |
| `internal/services/runadmission/types.go`, `service.go`, `start.go` | Current starter dispatches before reading the HTTP snapshot; carry the frozen CREATED snapshot through confirmed handoff so startup text cannot be skipped |
| `internal/execution/event_validation.go`, `events.go` | Closed four-type envelope; admit exactly the fifth type with strict device-only correlation |
| `pkg/constants/execution.go`, `runtime_ir.go` | Event names, limits and feature minima; add named message constants here |
| `internal/platform/sqlitestore/migrations/` | Current event CHECK permits four types; add a new timestamped migration |
| `internal/repositories/execution_events.go` | Existing transaction-owned append, monotonic watermark, run-kind classification and bounded replay; reuse unchanged unless a concrete five-type assumption needs correction |
| `internal/services/eventdelivery/session.go`, `internal/api/events/writer.go` | Ordered generic delivery and framing; reuse, retain `Product` filtering |
| `internal/services/event_retention.go` and event/attempt retention repositories | Bounded asynchronous pruning; messages participate in the same budget without pinning attempts |

The current event table has no inbound foreign keys in the inspected migrations.
Its rebuild is therefore different from T03's referenced `node_attempts` rebuild.
Do not automatically broaden T03's special foreign-key-disable path in
`internal/platform/sqlitestore/migrations.go`.

## 3. Exact authored and executable contract

### Placement and shape

`messages` is optional common policy beside `errorPolicy`, `timeoutMs`,
`retryPolicy` and `postDelayMs`. It is not a binding or Node Definition field.

```json
{
  "id": "tap-submit",
  "type": "android.tap",
  "config": { "targetMode": "ABSOLUTE_PIXELS" },
  "bindings": {
    "x": { "kind": "LITERAL", "value": 410 },
    "y": { "kind": "LITERAL", "value": 450 }
  },
  "errorPolicy": "STOP",
  "messages": {
    "success": "Submit button tapped",
    "failure": "Could not tap the submit button"
  },
  "postDelayMs": 1000,
  "editor": { "x": 200, "y": 0, "name": "Submit" }
}
```

The corresponding IR node uses its usual `runtimeHandler`, `inputs`, effective
timeout/retry fields and the same optional `messages` shape. Preserve source/IR
aggregate limits; a valid per-message value does not bypass the graph byte cap.
No plaintext package entry, manifest change or package-format change is needed.

| Input | Result |
| --- | --- |
| Missing `messages` | Disabled; no generated defaults |
| `{}` or both outcomes `""` | Accepted; canonical compiled IR omits `messages` |
| One empty outcome and one nonempty outcome | Canonical IR retains only the nonempty outcome |
| Optional `success` / `failure` | Exact lowercase keys; values must be strings |
| Each decoded string | At most **1024 UTF-8 bytes**, valid Unicode, no decoded NUL |
| Explicit null, array, scalar object replacement, unknown key or non-string outcome | Existing contract diagnostic; no executable result |
| Whitespace, newlines, Vietnamese, emoji | Preserve exactly; do not trim or normalize |
| `${value}`, `{{value}}`, `<b>text</b>` | Ordinary literal text, never templates or markup execution |
| `editor.messages` | Ordinary editor metadata; never read as executable policy |

Add `MaxNodeMessageUTF8Bytes = 1024` and
`RuntimeIRPublisherMessagesMinimumVersion = "0.3.0"` to the existing constants
package. Reuse them for validation, compilation and events. Do not copy limits
into handlers or add an application configuration knob.

### Small shared model and decoder

Use one value type such as `ir.NodeMessages` with optional `success`/`failure`
JSON string fields and `omitempty`. Both source and IR nodes can hold
`Messages *ir.NodeMessages`. A nil pointer is disabled. Canonicalization returns
a fresh nonempty copy or nil; it must not mutate a caller's admitted source.

Keep the small shared policy implementation in a responsibility-named file such
as `internal/execution/ir/messages.go`. It may provide raw-policy decoding, decoded
text validation and canonical copying. It must not import API, repository,
service or validation-diagnostic packages. Source and IR adapters own diagnostic
paths; event validation reuses the text rule rather than a second Unicode policy.
Use current safe-error conventions; do not return the authored text in errors.

### Unicode handling before Go replaces invalid escapes

`utf8.Valid(raw)` alone is insufficient: JSON `"\ud800"` contains ASCII bytes,
and `encoding/json` can replace a lone UTF-16 surrogate with U+FFFD. Reject that
raw token before unmarshalling to a Go string. Do not reject a genuinely authored
U+FFFD character, which is valid Unicode.

The shared decoder must:

1. Distinguish an absent raw field from present null; validate a closed object.
2. Require each present outcome to be a JSON string. Inspect raw string escapes
   before conversion: a high surrogate needs an immediately following escaped
   low surrogate; an unpaired low surrogate is invalid. Respect escaped
   backslashes: JSON `"\\ud800"` decodes to literal backslash-u text, not a surrogate.
3. Decode the valid string, reject decoded NUL, check valid UTF-8 and use
   `len(decoded)` for its byte budget. JSON-escaped size is not this budget.
4. Preserve the exact decoded string and canonicalize only empty outcomes.

Keep this inspection local to message values. Do not replace all workflow JSON
parsing, introduce a generic JSON framework or alter unrelated duplicate-key
behavior. Invalid examples must be sent to Go as raw JSON bytes; a test fixture
loader that has already replaced a lone surrogate cannot test this boundary.

### Diagnostics and minimum version

Source errors use `EDITOR_GRAPH_CONTRACT_INVALID` at
`["nodes", index, "messages", ...]`. IR errors use
`RUNTIME_IR_CONTRACT_INVALID` under `["runtimeIr", "nodes", index, "messages", ...]`.
Reuse existing bounded paths, ordering and diagnostic collection. Unknown keys
and invalid outcome values identify their field where the current adapters can;
never echo the rejected string.

Any preserved nonempty outcome activates 0.3.0, including failure-only policy or
policy on End. Missing/empty forms add no minimum. Compose numerically with the
definition minimum, loop floor 0.2.0 and positive post-delay floor 0.3.0.
For example, a definition requiring 0.10.0 remains at 0.10.0.

Set policy on the compiled node **before** calling `Node.MinimumRuntimeVersion`.
Keep IR admission's exact computed-minimum comparison; forged lower declarations
still produce `RUNTIME_IR_MINIMUM_VERSION_INVALID`, and an older running build
produces the existing version incompatibility diagnostics. Direct IR admission
accepts valid empty forms but treats them as disabled.

The application version remains 0.3.0. An earlier binary with that same version
can still lack T22: matching builds must be verified by compilation/execution,
not the number alone. `runtime-info.supportedNodes` describes handlers and does
not advertise support for this common policy. Do not silently strip messages.

## 4. Outcome selection in the existing coordinator

Keep one selection point in `Coordinator.completion`, after output checks,
retry/route selection, latest control sampling and final normalization. Build
the selected message from the admitted immutable node policy only.

Add a small internal `execution.PublisherMessage` value containing the selected
`Outcome` and `Message`, and an optional `PublisherMessage` field on
`FinishAttemptRequest`. The finish request must not carry both configured strings,
node configuration, variables, outputs repackaged as text or a callback to read
the graph during the database transaction.

| Frozen outcome / context | Selection |
| --- | --- |
| `SUCCEEDED`, no lifecycle stop | Configured nonempty success, once |
| Ordinary final `FAILED` / `TIMED_OUT`, retry nil | Configured nonempty failure, once |
| Failure has a scheduled retry | None, even when failure text is configured |
| Retry eventually succeeds | Success on the successful final attempt, no earlier failure messages |
| Unsafe-to-repeat failure with attempts remaining | Failure is eligible; never schedule an unsafe retry for messaging |
| Error-branch continuation after ordinary failure | Failure is eligible even though execution continues |
| Check Element returns `exists:false` | Success; existence is a separate boolean result |
| Switch routes through rule/default | Success; no special per-port message |
| Attempt-local timeout | Final failure if not retried; this is different from parent/authorization timeout |
| Cancellation, owner stop, parent deadline/authorization fence or parked-before-attempt work | None; preserve existing lifecycle signals |
| Internal/persistence/integrity stop or crash recovery | None; do not present an infrastructure stop as a publisher's action result |
| Later post-delay Cancel, expiry or pause | Keep an already committed success; no replacement/failure message |
| Empty/absent selected outcome | None; never invent default text |

Do **not** use `outcome.Stop` alone as the eligibility predicate. The normalizer
also sets it for final device failures such as disconnect. A normal committed
device failure can report configured failure; a parent/lifecycle/infrastructure
stop must not. Preserve that distinction from the existing normalized evidence,
control snapshot and error classification; do not parse error message strings.

The existing completion path can be called again for Screenshot artifact pairing
or a Set Variable candidate rejection before persistence starts. The recomputed
finish must replace its selected message too. No earlier success selection may
survive a final ordinary failure or cancellation. Set Variable's publication gate
and Screenshot artifact staging/settlement keep their existing ordering.

No handler emits messages and no message changes retry safety, routing, node
outputs, variable publication or post-delay timing. The sequential runner and
multi-device scheduler require no independent message loop.

## 5. Atomic finish, ordering and idempotence

### Internal request guard

`validFinish` must reject a malformed selected message before opening the write:
unknown outcome, empty/invalid/oversized text, a success/failure mismatch, a
message with `Retry != nil`, or any message with accepted group cancellation.
SUCCESS requires `SUCCEEDED`; FAILURE requires `FAILED` or `TIMED_OUT`.
The coordinator owns provenance and stop eligibility, just as it owns validated
output and sanitized errors today. This internal DTO is not an HTTP input.

### Existing transaction is the only writer

Extend `finishEvents` to build this ordered batch:

```text
NODE_ATTEMPT_STATE_CHANGED
PUBLISHER_MESSAGE              only for an eligible configured final outcome
DEVICE_EXECUTION_STATE_CHANGED  only when state/next node changes
RUN_GROUP_STATE_CHANGED         only when state changes
```

Scheduled retries keep their current attempt/retry/device event ordering and
have no publisher message. All events in this finish share `request.Now` and
the usual transaction-owned monotonically increasing cursor allocation.

Use the same `WithCheckpointTx` that finalizes the attempt, optionally inserts
the artifact, updates device/group state and appends its events. No second
transaction, text-only update, synchronous prune or best-effort insert is allowed.
The optional text adds at most one event row to an already-required finish batch.
Observers wake only after commit; message serialization/append failure rolls back
the whole finish and follows existing checkpoint failure policy.

The last returned cursor includes any message and subsequent state events.
Do not move the message after a terminal group event: a client that stops following
on terminal state must have received the last configured text first.

### Duplicate, uncertain commit and repeated visits

- Reuse the existing attempt UUID, device sequence and state fence. The
  `ALREADY_FINALIZED` branch returns before producing another event batch. A
  duplicate finish cannot change committed text, even if the caller supplies a
  different valid string.
- Keep current unknown-commit read-back of exact finalized state and the batch's
  final cursor/watermark. State and message share one atomic transaction; no
  separate message receipt, last-message pointer or attempt FK is required.
  Never retry the handler or append a repair message when commit is uncertain.
- Confirmed read-back can wake the normal observer; unconfirmed read-back stops
  safely under the existing fatal policy. Rolled-back transactions expose no
  publisher event or committed watermark advance.
- A later loop visit has a new attempt/sequence and may emit the same text again.
  Do not deduplicate by node ID, string contents, elapsed time or device serial.
- A crash may leave a committed message available for normal replay. Recovery
  emits its existing interruption/state events, not reconstructed publisher text,
  and never resumes an old execution.

## 6. Exact event and privacy boundary

```json
{
  "cursor": "1205",
  "type": "PUBLISHER_MESSAGE",
  "occurredAt": "2026-12-06T10:00:00.000Z",
  "runGroupId": "11111111-1111-4111-8111-111111111111",
  "deviceExecutionId": "22222222-2222-4222-8222-222222222222",
  "payload": {
    "outcome": "SUCCESS",
    "message": "Submit button tapped"
  }
}
```

`outcome` is exactly SUCCESS or FAILURE. The payload has exactly two fields.
Message text must be nonempty and satisfy section 3. Correlation/time/cursor
follow the existing event contract; the device must belong to the run group.

Require `DeviceExecutionID`; require empty `NodeID` and `NodeAttemptID`. Omit
those fields on the wire. No handler/type, coordinates, attempt number, selected
port, ADB serial, artifacts, outputs, errors or arbitrary metadata may be added.
The internal Product classification remains `json:"-"` and is derived from
durable `run_groups.execution_kind`, never a client-provided message flag.

Extend `ValidEvent`'s closed switch and correlation rules explicitly; the fifth
event is device-only, not an attempt event. Keep the old four types strict.
Validate raw message string escapes before accepting a persisted event payload,
and keep the complete serialized event under `MaxEventBytes` (16 KiB), reserving
the widest valid cursor as the current validator does. Do not assume a 1024-byte
string occupies only 1024 bytes after JSON escaping.

Configured text is intentionally disclosed content. In a protected run it stays
inside encrypted workflow content until loaded, but an eligible configured text
is deliberately persisted in plaintext in the event journal. This is the explicit
public-message exception, not permission to persist decrypted IR, variables,
raw device text or cryptographic material. Publishers must avoid secrets; Runtime
does not attempt to infer whether arbitrary prose contains a business secret.

Validation, migration and execution logs use safe operation/code/path context,
never rejected text, configured text, raw policy or an entire protected event.
Consumers render text literally. There is no variable interpolation, prefixing,
localization engine, HTML execution or appended error detail.

## 7. Embedded Goose migration

Create one new real-timestamped `*_publisher_messages.sql` under the existing
embedded migration directory when implementing T22. Do not edit deployed SQL,
invent a historical version or require customers to install a Goose executable.
The built Runtime contains the migration; existing startup / `make migrate-up`
applies it under the store lock and reports its filename/version.

### Up

Rebuild `execution_events` transactionally to extend only the event-type CHECK:
the original four types plus `PUBLISHER_MESSAGE`. Preserve its STRICT table,
columns, primary key, ownership foreign keys, JSON object check and correlation
checks. The existing device-null rule can remain group-only, while message rows
require device correlation and null attempt/node correlation.

Copy every old row with its exact cursor, timestamp and payload. Recreate
`execution_events_node_attempt_id`, introduced by T04, and preserve any other
indexes present in the actual migration chain at implementation time. Leave
`event_stream_state.last_committed_cursor`, `replay_floor`, run kind, attempt
sequence and Product provenance/renewal receipts unchanged. Do not synthesize
historical messages, reset the stream or backfill node policies.

Prefer the normal Goose transaction with foreign keys kept on: the inspected
event table has no inbound foreign keys. Re-check that assumption before writing
SQL. Reuse existing provider/startup behavior rather than adding a migration
framework or extending T03's FK-disable wrapper without a demonstrated need.

### Down and failure

Down is permitted only when no publisher-message rows remain and the four-type
schema can represent all retained data. Use a transactional guard that fails
closed before destructive work when incompatible rows exist. Do not silently
delete messages, advance replay_floor to conceal deletion or reset the watermark
to make a downgrade pass. Normal retention may eventually remove those rows;
removing application records manually is not part of a rollback guide.

When allowed, Down restores the four-type table and required indexes while
preserving retained rows and stream state. Up/Down failure leaves schema, data,
foreign-key enforcement and the Goose ledger consistent. Disposable migration
checks cover old populated databases and an empty database, not a user store.

J13 later extends this **five-type** table to seven persisted types by adding
its two authorization events. Its five-type Product projection remains distinct
from the five-type Development stream. Do not implement J13 migration/state/API
work during T22 or restore its obsolete four/six-type assumptions.

## 8. One Development SSE connection; Product delivery deferred

The existing authenticated `GET /api/v1/events` carries the original four
technical event types **plus** Development `PUBLISHER_MESSAGE`. Keep current
Accept/header/body validation, heartbeats, write deadlines, cancellation, ordered
replay and cursor-expired handling. No `message-events` endpoint or second Studio
subscription exists. Snapshots and attempt-history APIs do not gain a message
archive or a last-message field.

The generic writer should already frame the fifth event correctly:

```text
id: 1205
event: PUBLISHER_MESSAGE
data: {"cursor":"1205","type":"PUBLISHER_MESSAGE","occurredAt":"2026-12-06T10:00:00.000Z","runGroupId":"11111111-1111-4111-8111-111111111111","deviceExecutionId":"22222222-2222-4222-8222-222222222222","payload":{"outcome":"SUCCESS","message":"Submit button tapped"}}

```

JSON escaping keeps embedded message newlines inside this one data line. The
same cursor is the SSE id and envelope cursor. Reconnect can redeliver a committed
event; client deduplication is by processed cursor, not text. No exactly-once
network delivery is promised.

Preserve `eventdelivery.Session.Run` suppression of **every Product row**, including
publisher messages. Its internal scan cursor advances past hidden rows without
delivering their payloads or inventing cursor-bearing heartbeats. A page containing
only hidden Product messages must not stall replay or trigger an unbounded loop.

Product runs may persist the same safe message when they execute, but neither
Development SSE nor a new T22 endpoint exposes it. [J13](../components/a2matex-runtime/j_protected_execution/j13_authorization_state_signals.md)
owns the protected Product stream and authorization projection. That stream will
carry safe run/device status, authorization signals **and** publisher text, not
messages alone. Launcher T24 remains pending J13; raw attempt/retry events stay
private. Do not implement Launcher code or send its cloud token to Runtime.

### Required startup-cursor correction

The inspected `runadmission.StartService.Start` currently dispatches workers and
then calls `SnapshotByID`. That snapshot can already contain completed nodes and
a watermark after their messages. T21 remembers the cursor of a CREATED response;
its controlled tests assume that cursor precedes execution. Passing a later
snapshot cursor through that bridge would still skip startup messages. This is
an implementation requirement, not evidence that current Runtime replay works.

Use a frozen admission snapshot without adding an HTTP field or another read API:

1. Extract/reuse the existing snapshot mapping in `execution_history.go` as a
   transaction-local helper. After `insertAdmission` has appended admission events,
   read the new group's snapshot through that **same write transaction**. Its
   device rows are QUEUED and its cursor is the admission batch watermark.
   Do not open a nested transaction or issue per-device queries.
2. Return the owned snapshot as internal CREATED data, for example an optional
   `Snapshot` on `execution.AdmissionResult`. `runadmission.Service.Admit` carries
   it with `Work` for CREATED. Update the current internal Result comment/guards
   that describe Snapshot as EXISTING-only; EXISTING still uses a fresh snapshot.
3. In `StartService.Start`, validate the frozen snapshot's group/request/device
   identities, perform the existing committed-work handoff and release the start
   lease. Return the captured snapshot only after confirmed handoff. Do not replace
   it with a post-dispatch read. A read failure **inside admission** rolls back
   admission; request cancellation after commit must still not abandon work.
4. HTTP remains the existing snapshot body: 201 for CREATED, 200 for an idempotent
   EXISTING result. A CREATED response now represents its stable admission point,
   even if workers finish before the client receives it. Later GET snapshots show
   current progress. Do not overwrite a current snapshot's cursor with an older
   number; the body and cursor must describe the same transaction boundary.

This adds one bounded snapshot mapping per new admission, not per node/visit and
not an event-history query. Preserve Product admission, idempotent replay, admission
failure settlement and owner shutdown fencing; this internal optional result must
not expose Product snapshots through Development APIs. No Studio IPC/consumer
change is expected: T21 already validates and carries the CREATED cursor with its
Runtime session generation.

After removing the post-dispatch read, remove StartService's obsolete
`SnapshotReader` dependency rather than retaining an unused reader or making
another latest-snapshot read. Update its internal constructor callers/fixtures;
the admission service/repository still owns normal snapshot reads for EXISTING.
Regenerate `cmd/agent/wire_gen.go` with `make wire` for this constructor change,
using the existing `cmd/agent/wire.go` provider set; never edit generated calls
by hand. This does not add a Runtime component or change the HTTP body.

The later observation bootstrap snapshot can have a higher watermark; it cannot
replace the initial processed cursor. With the corrected CREATED cursor, replay
includes fast startup text before that bootstrap snapshot. Opening old history
without an admission cursor does not reconstruct earlier messages. After retention
expiry, repair the snapshot and mark a history gap.

## 9. Storage, memory and performance

| Resource | Required behavior |
| --- | --- |
| Disabled policy | No message event, timer, queue, task or additional database commit |
| Enabled eligible outcome | At most one extra event row in the existing finish batch |
| Policy RAM | One bounded admitted policy per graph node; no per-visit message history |
| Delivery RAM | Existing bounded pages/writes; no unbounded producer or per-subscriber message buffer |
| Journal | Existing global 10,000-event retention target includes publisher events |
| Attempt retention | Messages have no attempt FK; preserve T04 pruning, latest sequence and in-flight protections |
| Artifact retention | T05 budgets and lifetime rules remain unchanged |
| Client window | Studio keeps its existing maximum 100 group messages; no Runtime mirror of that window |

Pruning is asynchronous and batched. Do not describe 10,000 as a synchronous
hard limit at every instant or issue a delete for each message. Maintenance must
keep up with the measured workload and converge after production stops. The
extra events shorten the time span represented by the same count budget; they
do not authorize an unbounded archive. Permanent run/device summary accumulation
is separate from forever-loop event retention and is not redesigned here.

For scale, 10,000 decoded 1 KiB strings alone are about 9.8 MiB before row/index
overhead. JSON escaping can expand permitted control characters up to sixfold.
The real window mixes technical events and messages, so measure its actual byte
cost; a count limit is not an exact disk-size guarantee. Prefer short configured
text in rapid loops, without adding an undisclosed rate limit or truncation rule.

SQLite page/file size can reach a reusable high-water mark without shrinking
after deletes. Measure live rows, freelist, database/WAL bytes and maintenance
backlog together; physical non-shrinkage alone is not evidence of a retention leak.
Do not add per-message VACUUM/checkpoint calls, sampling or silent message drops.

Reuse the existing runner benchmark / T11 measurement fixtures for a small
controlled enabled-versus-disabled comparison. Same host, Go/SQLite settings,
graph/device count, execution policy and workload rate; report differences in
attempt rate, p95 finish/event latency, allocations/live RAM, retained rows and
database/WAL bytes with SSE connected and disconnected. Enabled text adds one
logical event, not an extra finish transaction or handler dispatch. Cross the
retention window and drain maintenance before claiming storage convergence.

T22 needs this focused comparison, not another overnight acceptance campaign.
The wider feature matrix, real Android/native Windows and sustained/overnight
targets remain [T23](../workflow_automation_improvements_plan.md#t23--integrated-acceptance-documentation-and-handoff)
and the existing T11 gates. Record limitations and measured regressions rather
than inventing throughput/latency guarantees from a short run.

## 10. Reviewable implementation sequence and file map

These are review groups within T22, not new numbered phases. Implement in this
order and keep the diff for each responsibility reviewable.

| Order | Work | Main sources / acceptance seam |
| --- | --- | --- |
| 1 | Shared policy type/decoder/constants, source/IR adapters, compilation/version floor | `ir/model.go`, new `ir/messages.go`, `ir/identifiers.go`, editorgraph files, validation service/runtimeir files, constants; T20 parity fixture |
| 2 | Fifth event validation and data-preserving migration | `execution/event_validation.go`, `execution/events.go`, `pkg/constants/execution.go`, one new migration; current migration and event suites |
| 3 | Final outcome selection and atomic finish batch | `attempts/completion.go`, `execution/checkpoint.go`, `services/checkpoint_finish.go`, `checkpoint_events.go`; audit recompletion paths without moving logic to handlers |
| 4 | Frozen CREATED cursor, Development delivery/privacy and repeated visits | Admission/result/start files listed in section 2; existing `services/eventdelivery`, `api/events`, runner/Product fixtures; reuse generic framing/filtering |
| 5 | Editable examples, concise results and integration/status updates | New `examples/t22/` files, existing benchmark/T11 fixtures, existing Studio guide and authoritative IR/event contracts |

Use package responsibility boundaries already present. Constants belong under
`pkg/constants`; reusable errors use existing `pkg/x-error` conventions. Do not
create a publisher-message service/repository/module or split small helpers into
many one-function packages. The frozen-snapshot change removes the starter's
unused reader constructor parameter; regenerate Wire for that change rather
than hand-editing generated code. Application/version/build defaults remain 0.3.0.

Implementation must update the relevant IR/event contracts and existing Studio
guide to say what the verified build actually supports. This spec-creation task
edits only this file and its plan reference; those later status/contract changes
must not claim implementation before code and acceptance exist.

## 11. Focused acceptance, reusing existing suites

Agree on test additions before implementation under Runtime AGENTS.md. Prefer
the current test files/fixtures and a few acceptance groups, not a new test
framework or dozens of near-identical cases. No tests run as part of writing this
spec; the following is the implementation owner's verification scope.

| Group | Required observations | Existing seam to reuse |
| --- | --- | --- |
| Contract/compiler parity | All 20 T20 cases and six byte recipes; source/IR shape, null/type/unknown fields, raw lone-surrogate rejection, canonical empty forms, literals, no mutation, aggregate limits and independent minimum enforcement | `editorgraph/decoder_test.go`, `runtimeir/validator_test.go`, `service/compile_test.go`, `parity_test.go` |
| Finish/identity | Success, ordinary final failure/timeout, retry suppression/eventual success, error branch, Check Element false, control/infrastructure suppression, same-text repeated visits, device isolation, duplicate and unknown-commit safety | Existing attempts/coordinator, runner, checkpoint and variable/artifact fixtures |
| Migration/transaction | Populated Up preservation, strict fifth-event correlations, rollback guard, index/FK/ledger/floor preservation, failed append rollback and post-commit wakeup ordering | Existing sqlitestore migrations, execution events, checkpoint/repository suites |
| Streaming/privacy/performance | Actual fifth SSE framing plus all old events, frozen CREATED snapshot/startup cursor, cancellation/write failure, hidden-only Product pages, no private fields, retention convergence and controlled enabled/disabled comparison | Existing admission/start/repository, event API/delivery, Product-run and T11/runner measurement fixtures |

Copy Backend's public fixture from
`a2matex-be/src/routes/workflow-validation/test/fixtures/publisher-message-parity.json`
to Runtime's existing validation testdata directory with provenance recorded in
its compilation reference. Runtime tests must not require a sibling Backend
checkout. Expand text recipes as specified; preserve invalid raw escapes when
testing the Go decoder. Do not regenerate expected results from the implementation
being tested.

Critical combined cases:

- A zero/short Delay can finish before the HTTP response is handled. The 201
  snapshot must retain its admission cursor; replay after it contains Start/body/
  End messages even when the observer bootstrap is already terminal. Existing
  admission read-failure/stop tests must still prove no abandoned committed work.
- A successful End message precedes terminal device/group events.
- A known-safe first failure followed by success emits no failure message; an
  exhausted retry sequence emits one final failure. Android timeout does not
  redispatch an uncertain command simply because a message is enabled.
- Set Variable candidate rejection/Screenshot pairing recompletion cannot leak a
  previously selected success. A successful screenshot still commits its artifact
  and optional message atomically with the usual failure settlement behavior.
- Cancel/owner stop/authorization fence before finish produces no invented node
  text; a success committed before a post-delay stop remains exactly once.
- Two devices and repeated Switch-controlled visits produce distinct cursors even
  for equal text. Stopping one observer does not block execution or another client.
- A duplicate finalized finish, confirmed unknown commit and ordinary SSE replay
  never insert a second message. An append failure rolls back attempt/state/text.
- Product text exists in the local journal when eligible, but no Product frame
  reaches Development SSE. No changes to J13 endpoints are needed to prove this.

Run relevant Go suites, focused race checks, `make fmt`, `make build`, `go vet`
and a Windows cross-build under existing conventions. A cross-build is not native
Windows or real-device acceptance. Use disposable stores and controlled handlers
for automated checks; real-device/manual operations need explicit scope.

## 12. Editable examples and manual observations after implementation

Deliver readable files under `a2matex-runtime/examples/t22/`:

| File | Purpose |
| --- | --- |
| `compile-messages.json` | Start → Delay → End; success text on Delay and End, no Android action required |
| `compile-failure.json` | Ordinary missing FLOW_VARIABLE binding on Delay with final failure text; editable STOP/error-branch variant |
| `compile-loop-messages.json` | Existing Switch-controlled repeat example with static text; positive delay permits observing/controlling it |
| `run-request.template.json` | Existing requestId/devices/runtimeIr shape with explicit replacement instructions |
| `README.md` | Prepare, compile, admit, observe, reconnect and inspect SQLite using the actual build |

Do not rely on an opaque temporary program. The failure fixture must validate
structurally and fail during ordinary input resolution; do not use an unknown
node, forged IR or a never-installed package to make a misleading failure demo.
Automated retry tests can use the existing controlled handler; manual examples
do not require unreliable network/device failures to demonstrate retries.

### Standard manual flow

1. Build/start the T22 Runtime using the existing configured launch procedure.
   Startup owns/applies the embedded migration; stop an existing owner before
   running `make migrate-up` separately. Use disposable data for migration rollback
   exercises. Read base URL and local session token through the existing
   [authentication guide](../components/a2matex-runtime/integration/local_authentication.md).
   Never paste credentials into examples.
2. Refresh devices using the existing inventory API and select an exact READY
   serial. A Delay-only workflow does not send Android actions, but existing
   run admission still requires a ready selected device. No readiness bypass.
3. Send `compile-messages.json` to `POST /api/v1/workflow-compilation` with local
   Bearer authentication. Expect VALID IR with preserved nonempty messages and
   minimumRuntimeVersion 0.3.0. Compile empty-policy and invalid variants to
   compare omission and existing diagnostic paths before starting a run.
4. Paste the returned IR into the run template, use a **new UUID requestId** and
   the exact serial, then send `POST /api/v1/runs`. Expect 201 for CREATED, with
   the frozen admission snapshot; 200 means idempotent EXISTING, not another run.
   Record the HTTP status, runGroupId, deviceExecutionId and returned cursor.
   There is no HTTP disposition field. Reusing requestId may replay an existing
   result and must not be treated as a new test run.
5. Open `GET /api/v1/events` in Postman or another SSE client. Send local
   `Authorization: Bearer ...`, exactly `Accept: text/event-stream`, and
   `Last-Event-ID: <admission cursor>`. Send no query string or body. The stream
   is global Development traffic; correlate frames by runGroupId/deviceExecutionId.
   Capturing admission cursor allows replay even if the short run already ended.
6. Observe the old technical events **and** configured text in the same stream.
   Delay success and End success each appear once; End text precedes terminal
   group state. Verify snapshot `GET /api/v1/runs/{runGroupId}` independently.
   This GET is a snapshot API, not another SSE request.
7. Disconnect and reconnect after the last processed cursor. Legitimate replay
   uses the original stored cursors; it does not create rows or execute nodes.
   An expired cursor follows the existing gap/snapshot repair contract; do not
   promise recovered message history outside the retention window.
8. Run the ordinary failure fixture with a new requestId. Observe configured
   failure once. With a valid connected error branch, the run can continue after
   that message; the message itself does not set group failure.
9. Run the editable loop, observe repeated equal text with increasing cursors,
   Pause/Resume and Cancel through existing actions. Cancel has its lifecycle
   events and no synthetic failure text. Inspect Studio's bounded Run display
   using the same build, including hover help and selected-device filtering.

The examples guide must contain actual request bodies and response fields from
this build. Explain the frozen CREATED boundary, idempotent replay and later
terminal polling; a workflow may already have finished while its admission
snapshot is travelling to the client. Do not invent a disposition response field
or treat an EXISTING terminal response as another execution.

### Read-only SQLite checks

Open the selected Runtime SQLite file in DataGrip or an equivalent read-only
connection. Do not guess its location or edit user rows. The examples guide must
explain obtaining that configured store location.

```sql
SELECT cursor, event_type, run_group_id, device_execution_id,
       node_attempt_id, node_id, payload_json
FROM execution_events
WHERE run_group_id = :runGroupId
ORDER BY cursor;
```

Expected: publisher rows have only run/device correlation, exact configured text
and two payload fields; attempt/node columns are NULL. They sit between eligible
attempt and subsequent terminal state events. Replay does not change counts.
Unconfigured outcomes produce no publisher row. Retention may remove old rows;
this query is not a full-history promise.

```sql
SELECT last_committed_cursor, replay_floor FROM event_stream_state WHERE id = 1;
SELECT count(*) AS retained_events FROM execution_events;
PRAGMA foreign_key_check;
PRAGMA index_list('execution_events');
```

After controlled pruning drains, retained events meet the existing count budget,
floor remains monotonic, foreign-key check has no violations and the T04 attempt
index is present. Stopping/restarting marks unfinished work interrupted under
existing recovery; it never restarts the loop or fabricates configured messages.

## 13. Completion and handoff

T22 is implementation-complete only when source/local IR matches T20, eligible
outcomes emit atomically and idempotently, migration/retention are safe, actual
Development SSE reaches T21 without breaking progress, Product suppression holds,
the frozen CREATED cursor preserves startup messages, and the focused enabled/
disabled performance result is recorded with limitations.

Record separately: automated controlled Linux checks, migration preservation,
Studio/built-agent integration, actual Android observations, native Windows and
long/overnight evidence. Do not mark unexecuted categories passed. Version 0.3.0
alone, fixture parsing or a Windows cross-build is not integrated acceptance.

Update existing contracts/guides and plan status after verification. Preserve
the explicit Product boundary: safe status/authorization/message streaming remains
J13, Launcher integration remains T24, combined acceptance remains T23. No new
authorization protocol, run restart/resume design or deferred node is part of T22.

## 14. Implementation and verification record — 2026-12-06

### Implemented

- One shared NodeMessages model/raw decoder rejects lone escaped surrogates before
  Go can replace them, enforces decoded UTF-8 bounds, and canonicalizes empty forms.
  Source/IR adapters, compilation and independent admission match T20's policy.
- The coordinator selects only static admitted text after final normalization,
  route/retry/control decisions. Checkpoint validation and ordered batching commit
  the optional fifth event atomically; duplicates, retries and lifecycle stops
  do not create a second or synthetic outcome message.
- Embedded migration `20261206013159_publisher_messages.sql` preserves retained
  rows/cursors/FKs/indexes; its Down guard refuses retained publisher rows.
- CREATED snapshots are captured through existing snapshot mapping inside the
  admission transaction. Starter returns that snapshot after handoff, removes its
  obsolete reader dependency and uses regenerated Wire. HTTP/Studio DTO shape is
  unchanged; 201 admission and 200 current replay semantics are documented.
- The existing generic SSE writer/replay delivers Development messages and keeps
  Product rows hidden. An actual encrypted Product fixture commits six messages
  across two devices while a Development observer sees none of those frames.
- Readable examples and instructions live in `a2matex-runtime/examples/t22/`.
  Runtime remains 0.3.0; the built binary is retained in `bin/a2matex-runtime`.

### Executed checks

| Check | Evidence |
| --- | --- |
| Full Runtime regression suite | `go test -buildvcs=false ./...` passed; 64 tested packages in the captured run |
| Final targeted examples/SSE/loop checks | Passed; real localhost HTTP replay includes fast startup/terminal text; repeated equal text survives distinct loop visits until Cancel |
| Final protected-run assertion | Existing actual crypto/engine test passed with six durable Product messages, idempotent replay and zero Development disclosure |
| Contract parity | All 20 Backend fixture cases and six byte-boundary recipes passed; independent IR/minimum rejection and raw surrogate boundaries pass |
| Checkpoint/storage | Ordinary outcome/control selection, two-device ordering, duplicate suppression, fault rollback, unknown-commit read-back and pruning passed |
| Migration | Populated Up preservation, FK/index checks, safe Down/reapply and retained-message downgrade refusal passed |
| Focused race checks | Passed for messages, checkpoints, startup/cancellation, API/SSE, migration and protected execution; final API/SSE/loop checks also passed a focused race rerun |
| Formatting / build / vet / diff | `make fmt`, `make build`, `go vet ./...` and diff checks passed |
| Windows | amd64 cross-build passed; no native Windows execution claimed |

The sandbox's Snap command launcher could not execute `go`/`gofmt`. Checks used
its already-installed toolchain binaries directly via PATH, a task-local cache
under `/tmp`, and readonly module flags. `make wire` regenerated the existing
file; no generated file was hand-edited, dependency changed or env file modified.
Localhost test servers used the required tool permission with disposable stores.

### Focused measurement, not sustained capacity

The existing runner baseline was extended with optional messages and observer
latency accounting. Each sample admits 60 acyclic runs with one controlled device,
66 visits per run, fake Tap dispatch and messages on every node when enabled.
Two samples were recorded per mode on Linux amd64, Intel i5-11400H, Go 1.27.4,
GOMAXPROCS=12, SQLite WAL / synchronous FULL / 4096-byte pages.

| Mode | Visits/s range | Finish p95 ms range | Final DB + WAL MiB | Live heap after GC MiB |
| --- | --- | --- | --- | --- |
| Disabled, no observer | 403.10–593.70 | 1.10–3.30 | 7.18–7.35 | 1.42–1.59 |
| Enabled, no observer | 479.60–561.60 | 1.21–1.27 | 6.96–7.13 | 1.44–1.59 |
| Disabled, one observer | 348.60–412.90 | 1.49–2.17 | 7.23–7.27 | 1.48–1.67 |
| Enabled, one observer | 411.50–421.20 | 1.52–1.58 | 6.94–6.96 | 1.50–1.63 |

All modes crossed the replay window and converged to 10,000 retained events with
zero eligible-attempt backlog after a bounded explicit drain outside timing.
Observers received 12,120 events per disabled sample and 16,080 with messages:
exactly 3,960 additional events for 3,960 completed visits. This is a journal
observer, not HTTP/ADB/game response latency. Observer p95 includes millisecond
stored timestamp quantization and test instrumentation.

The measured ranges are noisy; the first samples overlapped broader regressions.
They do not establish statistical overhead, optimization gains or a hardware
capacity guarantee. Initial heap includes setup garbage, so a negative heap delta
is not an improvement claim. Physical DB/WAL snapshots differ with retained
attempt mix and reusable pages; smaller enabled files do not prove lower write
cost. Longer same-run, multi-device, actual Android/native Windows and overnight
acceptance remain T23/T11. No throttling, additional commit or history archive was
introduced to achieve these results.

Reproduce the controlled comparison (no Android commands):

```bash
go test -buildvcs=false ./internal/execution/runner -run '^$' \
  -bench '^BenchmarkRunnerBaseline/(one|one_messages|one_observer|one_observer_messages)$' \
  -benchtime=60x -count=2
```

The byte-identical Backend parity fixture SHA-256 is `b3ae9f433fafe7b53ca8893ac5b9142d1eba267f41edc9c9ea3bce074af84e36`.
Actual installed-Studio bundle acceptance and real-device/native Windows remain
unclaimed. J13/T24 Product streaming is still pending; messages are not a reason
to expose Product events through Development SSE.
