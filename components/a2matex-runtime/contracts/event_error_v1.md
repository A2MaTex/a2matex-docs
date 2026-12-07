# Event and Error v1 Contract

**Status:** Accepted

**Phase:** A6 — Event and error schemas

**Product extension status:** J11 classification/privacy and J12 renewal are
implemented. [J13](../j_protected_execution/j13_authorization_state_signals.md)
implements the two additional persisted authorization types, atomic public state
and Product-only SSE.
The Development stream implements five event types: its original four technical
types plus PUBLISHER_MESSAGE, persisted and delivered under
[T22](../../../workflow_automation_improvements/t22_runtime_publisher_messages.md).
Product messages are durable but remain suppressed from Development SSE.
J13 Product delivery is implemented; Launcher consumption/UI acceptance remains separate.

## 1. Purpose

A6 defines durable notifications for committed A5 state changes and one safe
error value shared by execution records, events, and later API envelopes. It
does not define operational logging or SSE wire framing.

```text
A5 state transaction
        -> persisted A6 event
        -> committed Runtime-wide cursor
        -> A7 SSE delivery
```

A5 remains authoritative. Events let a client update its view after a known
cursor; an A7 current-state snapshot repairs an expired or unknown client
view.

## 2. ExecutionEvent

Every persisted execution event contains exactly:

| Field | Type | Rule |
|---|---|---|
| `cursor` | String | Positive decimal, opaque to clients, strictly increasing Runtime-wide |
| `type` | EventType | Five implemented types including PUBLISHER_MESSAGE; J13 plans two authorization types |
| `occurredAt` | Timestamp | A1 UTC RFC 3339 millisecond format |
| `runGroupId` | UUID | Required on every event |
| `deviceExecutionId` | UUID | Required except for RunGroup events and the planned two group-only authorization types |
| `nodeAttemptId` | UUID | Required for attempt and retry events |
| `nodeId` | String | Required for attempt and retry events |
| `payload` | Object | Exact object defined by `type` |

The complete UTF-8 JSON event is limited to 16 KiB. Unknown fields are
rejected. Optional correlation fields are omitted rather than set to null.
There is no separate event UUID, severity, generic message, ADB serial, or
per-device event sequence.

The A6 cursor and A5 `NodeAttempt.sequence` have different purposes:

- `cursor` orders all persisted Runtime events for replay.
- `NodeAttempt.sequence` orders attempts within one DeviceExecution.

## 3. Event types and payloads

The implemented Development event set is the following four technical types plus
PUBLISHER_MESSAGE below. J13 authorization/Product extensions remain planned:

### `RUN_GROUP_STATE_CHANGED`

Requires only `runGroupId`. Payload:

```json
{
  "status": "RUNNING"
}
```

`status` must be an A5 RunGroup status.

### `DEVICE_EXECUTION_STATE_CHANGED`

Requires `runGroupId` and `deviceExecutionId`. Payload:

```json
{
  "status": "RUNNING",
  "nextNodeId": "start_01"
}
```

`status` must be an A5 DeviceExecution status. `nextNodeId` is a string or
null and must match the committed A5 record. `error` is allowed only when the
committed DeviceExecution contains a terminal A6 error.

### `NODE_ATTEMPT_STATE_CHANGED`

Requires all correlation fields. Payload:

```json
{
  "status": "SUCCEEDED",
  "attemptNumber": 1,
  "output": {}
}
```

Rules:

- `status` must be an A5 NodeAttempt status.
- `attemptNumber` is 1 through 3 and matches the A5 record.
- `RUNNING` has neither `output` nor `error`.
- `SUCCEEDED` requires the validated A2 output and has no `error`.
- `FAILED`, `TIMED_OUT`, and `INTERRUPTED` require `error` and have no
  `output`.
- `CANCELLED` has neither `output` nor `error`.

### `NODE_RETRY_SCHEDULED`

Requires all correlation fields and refers to the completed failed attempt.
Payload:

```json
{
  "nextAttemptNumber": 2,
  "delayMs": 1000
}
```

`nextAttemptNumber` is 2 through 3. `delayMs` is 0 through 60,000 and must
match the admitted A2 retry policy.

### Publisher-message type (T20/T22)

PUBLISHER_MESSAGE requires runGroupId and deviceExecutionId, but omits nodeId
and nodeAttemptId, including internally. Its exact payload is:

```json
{
  "outcome": "SUCCESS",
  "message": "Submit button tapped"
}
```

Outcome is exactly SUCCESS or FAILURE. Message is a nonempty configured static
string, at most 1024 UTF-8 bytes, valid Unicode with no NUL. No extra keys, raw
error, output, interpolation or technical node metadata. Text is explicitly
publisher-approved for customer disclosure; it is the narrow intentional
exception to the ban on arbitrary protected workflow content in public events.

T22 appends at most one eligible message in the existing finish transaction,
after the attempt-state event and before any device/group terminal events. Retry
failures emit nothing until final; controls/crash recovery fabricate no message.
Rollback emits nothing and finalized-attempt replay appends nothing. No new log
table/receipt/attempt FK. Ordinary cursor, payload-size and retention rules apply.
This is implemented by T22, using the semantics and cross-platform fixtures from
[T20](../../../workflow_automation_improvements/t20_backend_publisher_messages.md).
Migration `20261206013159_publisher_messages.sql` preserves existing rows, cursors,
replay state and the attempt index; Down refuses while publisher rows remain.

### J13 authorization types and Product projection

These types are **implemented**. Their exact shared object,
validation, migration, state transitions and publication ownership are defined
in [J13](../j_protected_execution/j13_authorization_state_signals.md#4-exact-product-event-contract).

| Additional persisted type | Exact payload | Correlation |
| --- | --- | --- |
| AUTHORIZATION_STATE_CHANGED | Bare AuthorizationView with executionId, state, runtimeSessionId, leaseFamilyId, sequence, refreshAfter and expiresAt | Group only; no device, attempt or node fields |
| AUTHORIZATION_RENEWAL_REQUIRED | Exactly `{authorization: AuthorizationView, reason}`; reason is SCHEDULED or ATTEMPT_BUDGET and the view state is RENEWAL_REQUIRED | Group only; no device, attempt or node fields |

A real accepted grant produces STATE_CHANGED even when the preceding grant was
ACTIVE. Entering the public renewal-required projection produces only REQUIRED,
at most once per grant, preserving the first persisted reason. A superseded,
never-committed RAM hint can coalesce. Exact J12 receipt replay and same-current
grant no-op emit no event. EXPIRED is published only after existing settlement
and definition-release confirmation. ENDED shares the existing terminal/recovery
transaction. No new per-node persistence or operational-log event is introduced.

The implemented journal permits seven persisted types. The dedicated
`/product-events` stream delivers Product group events
with `{status}`, Product device events with `{status}` and optional fixed safe
terminal error, the two authorization types and safe PUBLISHER_MESSAGE: five
public Product kinds. It strips nextNodeId and all node/attempt/output/crypto
fields. Publisher messages are rebuilt with their exact two-field payload and
device correlation. It suppresses Product attempt/retry rows and
all Development rows. The existing `/events` stream suppresses all Product rows
and delivers the original four types plus Development publisher messages. J13 must preserve that five-type Development contract.

Both streams use the same global journal/cursor/floor and I3/I4 delivery bounds.
Known hidden rows advance only the internal scan position; visible frame IDs can
have gaps. A heartbeat never exposes a hidden cursor. Unknown type/kind or a
corrupt allowed payload fails closed rather than falling back to raw JSON.

A committed ACTIVE event records accepted grant metadata, before J12 completes
RAM installation. It neither resumes user-Paused work nor proves a node ran.
Coherent reads can briefly be 503 during commit/install/publication. The full
ProductSnapshot supplies the atomic watermark for client repair; the bare
authorization GET adds no cursor or event version.

## 4. Persistence, replay, and expiry

Every state-change event is written in the same transaction as its A5 state
change. The event is broadcast only after commit. A cursor is unique and
strictly increasing, but cursors need not be contiguous.

On reconnection, Runtime returns persisted events whose cursor is greater than
the client's last cursor and then continues with live events. A requested
cursor outside retained history produces `EVENT_CURSOR_EXPIRED`.

Recovery from expiry is:

1. Client requests the authoritative A7 current execution snapshot.
2. Runtime returns the current A5 projection and the event cursor included by that
   snapshot's transaction watermark.
3. Client subscribes after that cursor.

This watermark prevents an event from being lost between snapshot retrieval
and SSE subscription. D1/B2 decide retention duration; A7 defines request,
response, `Last-Event-ID`, and SSE framing.

## 5. RuntimeError

Every A6 error contains exactly:

| Field | Type | Rule |
|---|---|---|
| `code` | ErrorCode | Stable closed machine-readable code |
| `message` | String | Sanitized user-facing text from 1 through 500 characters |
| `retryable` | Boolean | Whether this occurrence is proven safe to retry |

The envelope contains no category, boundary, timestamp, correlation ID,
arbitrary details, stack trace, wrapped cause, HTTP status, or raw process
output. Those concerns are either implied by `code`, supplied by the owning A5
record/event, or owned by A7/B4.

## 6. MVP error codes

The closed MVP set is:

| Area | Codes |
|---|---|
| API transport | `INVALID_REQUEST`, `UNAUTHORIZED`, `RESOURCE_NOT_FOUND`, `PAYLOAD_TOO_LARGE` |
| Admission and state | `RUNTIME_BUSY`, `RUNTIME_INCOMPATIBLE`, `VALIDATION_FAILED`, `INVALID_EXECUTION_STATE`, `EVENT_CURSOR_EXPIRED` |
| ADB and device | `ADB_UNAVAILABLE`, `DEVICE_NOT_FOUND`, `DEVICE_UNAUTHORIZED`, `DEVICE_OFFLINE`, `DEVICE_NOT_READY`, `DEVICE_DISCONNECTED` |
| Node and command | `COMMAND_START_FAILED`, `COMMAND_INPUT_UNSUPPORTED`, `COMMAND_FAILED`, `COMMAND_TIMED_OUT`, `NODE_TIMED_OUT`, `NODE_OUTPUT_INVALID` |
| Runtime infrastructure | `PERSISTENCE_FAILED`, `EXECUTION_INTERRUPTED`, `INTERNAL_ERROR` |

Validation diagnostics remain the bounded C1/A7 diagnostic list;
`VALIDATION_FAILED` is only its top-level error code. Cancellation normally
uses the A5 `CANCELLED` state and is not an error.

Connector, observation, OCR, selector, license and other deferred feature codes
are not reserved in v1. The J1 Product extension adds
`IDEMPOTENCY_CONFLICT`, `AUTHORIZATION_SESSION_UNAVAILABLE`,
`AUTHORIZATION_EXPIRED` and `AUTHORIZATION_INVALID` with the exact HTTP/retry
semantics in [J1 section 9](../j_protected_execution/j1_production_contracts.md#9-runtime-failures-retry-and-lifecycle-response-semantics).
These Product error codes are implemented by J11/J12; J13 reuses their fixed
read/error behavior. Product projections
must never expose internal NodeAttempt errors through a Development route.

The four API transport codes are produced only by the A7 boundary before or
while resolving a request. They do not become execution events or persisted
NodeAttempt errors.

## 7. Retryability

`retryable: true` means the producer proved that retry cannot duplicate an
uncertain side effect. It does not instruct Runtime to retry by itself. G8 also
checks the admitted A2 policy, remaining attempts, and lifecycle state.

For Android commands, a failure before process/command dispatch may be marked
retryable. A timeout, ambiguous result, non-zero result after possible
dispatch, invalid output, persistence failure, or interruption is not safely
retryable. The error message never controls this decision.

## 8. Sanitization

An event or error must not contain:

- workflow inputs, credentials, session tokens, or authorization material;
- protected Runtime IR or decrypted package content;
- ADB serials or unrelated device metadata;
- raw stdout/stderr, stack traces, or external-service responses;
- artifact bytes, uncontrolled paths, or arbitrary local filenames; or
- values copied from untrusted input into a message.

The planned PUBLISHER_MESSAGE is the explicit exception for validated static
publisher-authored text copied from admitted common node policy. It never permits
runtime input/variable/error interpolation or arbitrary raw workflow disclosure.
Its text can intentionally describe a workflow step; authors must treat it as
customer-visible rather than secret content.

Node output is allowed only in `NODE_ATTEMPT_STATE_CHANGED` after A2 output
validation. Screenshot output contains only `artifactId`.

## 9. Logs and excluded notifications

A6 is not a generic logging protocol. B4 owns structured operational logs and
redaction. Process diagnostics stay with E1/B4 and do not enter events.

The MVP has no durable command-started, command-finished, artifact-created,
device-discovery, lifecycle-request, heartbeat, observation, or business-
confirmation event. State-change events already express their committed
effects; A7 owns transient SSE heartbeats.

Publisher-authored `utility.log` event persistence is deferred until its
workflow-input and sensitive-data rules are approved before F8. It is not an
arbitrary A6 payload escape hatch.

## 10. Checkout condition

A6 is complete when Runtime and clients can identify committed state changes,
replay them from one cursor, recover from cursor expiry using a watermarked A5
snapshot, classify failures without parsing messages, and make retry decisions
without exposing protected data.

A8 provides the [portable event and error cases](./contract_fixtures_v1.md)
that later Go and TypeScript tests must decode consistently.
