# T21 — Studio publisher-message authoring and monitoring

## Overview

Publishers configure optional success/failure text in the existing node inspector.
Studio saves that text with the executable node policy and sends it through the
same Editor Graph serializer used for Backend synchronization and local Runtime
compilation. When T22 starts emitting the configured text, the existing Test Run
panel shows a small recent-message list alongside technical execution status.

[T20](t20_backend_publisher_messages.md) implements Backend validation/compilation.
T21 implements Studio authoring, preservation and the consumer for its agreed
Development event. T22 owns Runtime local compilation, execution and emission;
J13/T24 own Product streaming and Launcher consumption. No message is invented
locally from a successful HTTP request or a node highlight.

```mermaid
flowchart TD
    P[Publisher edits common node messages] --> D[Existing configuration draft]
    D -->|Invalid or stale| E[Keep draft and show errors]
    D -->|Save| C[One undoable configuration command]
    C --> S[Local document and shared Editor Graph serializer]
    S --> B[T20 Backend save and compilation]
    S -. T22 Runtime support required .-> R[Runtime commits final outcome and message]
    R -. T22 Development SSE .-> N[Existing native parser and observation]
    N --> U[Bounded messages in existing Test Run panel]
    N -->|Malformed event| X[Existing protocol error and stale status]
    R -. J13 and T24 deferred .-> L[Launcher customer monitoring]
```

**Status:** Studio implemented and controlled automated acceptance verified —
2026-12-06. T22 now implements Runtime compilation/emission and controlled HTTP/SSE
acceptance. Installed-Studio bundle/manual acceptance remains under T23; no Runtime
binary was copied into Studio by T22. See section 14 for the original Studio evidence.
**Owner:** Studio. **Depends:** implemented T20 and existing T14/T19 authoring /
I5–I7 observation infrastructure. T22 is required for actual Runtime compilation
and live-message acceptance, not for implementing/testing Studio with fixtures.
Runtime application version remains **0.3.0**; no schema-version bump.

The approved implementation changes Studio source/tests and the existing feature
documentation. Studio was clean when implementation began. No Backend/Go Runtime
code, resource binaries, dependencies or migrations were changed.

## 1. Deliverables and boundaries

| Studio delivers | Reuse / boundary |
| --- | --- |
| Common message type, bounds and strict document acceptance | Existing WorkflowNode and workflowNodeSchema, not per-node catalog fields |
| Optional success/failure settings | Existing NodeConfigurationInspector, draft, Save/Discard and command |
| Persistence and serialization | Existing local JSON/SQLite repository, Cloud/import/export paths and shared serializer |
| Strict PUBLISHER_MESSAGE event support | Existing native SSE parser and execution event union |
| Small bounded Test Run display | Existing observation view, bridge, hook and RunStatusPanel |
| Focused fixtures and manual guide | Controlled Studio acceptance now; actual T22 integration later |

No new endpoint, Log node, catalog seed, dependency, database migration, local
event table, monitoring subscription, IPC channel, generic logging service or
per-handler message map. Keep existing technical events, attempt history, canvas
overlays and lifecycle controls. Static publisher text supplements those signals.
Do not repair unrelated observer/control behavior while implementing this feature.

## 2. Current gaps and implementation flow

The current checkout has these relevant seams:

| Existing code | Gap / required extension |
| --- | --- |
| `src/domain/project/project.ts`, `workflow-document-schema.ts` | WorkflowNode and strict persisted node schema omit messages |
| `src/domain/workflow/node-configuration-draft.ts` | Draft creation, execution validation and commit payload omit messages |
| `src/domain/workflow/workflow-command.types.ts`, `workflow-commands.ts` | Existing node.commitConfiguration needs validated set/remove of common messages |
| `src/presentation/features/workflow-editor/NodeConfigurationInspector.tsx` | Common behavior/pacing exists; no publisher message inputs |
| `src/application/runtime/to-runtime-editor-graph.ts` | Explicit node allowlist drops any new policy until extended |
| `src/domain/project/workflow-persistence.ts` | Reuses strict node schema; opaque JSON is not enough if schema rejects new fields |
| `src/application/project/cloud-project-document.ts` | Uses shared Runtime serializer; preserve that single boundary |
| `src/application/runtime/runtime.schema.ts`, `runtime.types.ts` | Closed four-type Development event union rejects a fifth message event |
| `electron/main/runtime/events/runtime-sse-parser.ts` | Validates through that union; otherwise a valid T22 message breaks observation |
| `electron/main/runtime/events/runtime-observation-manager.ts` | Coalesces complete views; messages need a bounded retained window, not last-event-only IPC |
| `src/presentation/features/test-run/useTestRunExecution.ts`, `RunStatusPanel.tsx` | No publisher-message state/display |

Implement in this order: domain/schema → draft/command validation → inspector →
shared serialization/persistence tests → event union and bounded native view →
hook/display → focused acceptance. Keep changes within these existing paths.

## 3. Exact node policy and browser-safe validation

The root-level node field is:

```json
{
  "messages": {
    "success": "Submit button tapped",
    "failure": "Could not tap the submit button"
  }
}
```

Both outcomes and the object itself are optional. Extend the common WorkflowNode
type, not config/bindings/editor. It applies to Start, End, Delay, Switch, ordinary
actions and variable nodes without modifying catalog definitions.

Match T20 exactly:

| Input | Required treatment |
| --- | --- |
| Omitted, empty object, empty outcome | Disabled; no automatic event/default text |
| Nonempty string | Preserve exactly; at most 1024 decoded UTF-8 bytes per outcome |
| Whitespace-only / newlines | Valid and preserved; do not trim or silently disable |
| NUL or lone UTF-16 surrogate | Invalid before an encoder can replace it |
| Null, primitive object value, array, unknown outcome, binding object | Reject; no coercion |
| `${value}`, `{{value}}`, `<b>text</b>` | Literal text, no variable interpolation or rich rendering |

Use a shared named `MAX_NODE_MESSAGE_UTF8_BYTES = 1024` in the common contract
layer. Use TextEncoder in browser-compatible validation/counting, not Node Buffer
imports in renderer/domain code. Explicitly detect malformed surrogate sequences
and NUL before trusting encoding. A JS string length or textarea maxLength is not
the byte rule. Reuse one small validation/normalization helper across document,
draft/command, serialization and event policy where appropriate; no dependency.

Add a helper beside existing workflow helpers only if no equivalent exists, for
example `src/domain/workflow/node-messages.ts`. Avoid importing a feature UI or
runtime service into the domain. Domain returns bounded field issues, never logs
authored text. Event validation additionally requires a nonempty message.

Accept exactly 1024 ASCII bytes or 256 four-byte emoji; reject the next character.
Vietnamese can exceed the byte budget while JS `.length` is below 1024. Do not
normalize Unicode, silently truncate, or rewrite imported text while opening it.

## 4. Common inspector UI

Place a collapsed **Run messages — Optional** group in **Behavior and
execution**, after Delay after success and before Timeout & retries. Keep the
current section/layout, control styles and Save/Discard footer.

```text
Behavior and execution       ⓘ
  On error                   ⓘ  [Stop workflow] [Use error branch]
  Delay after success        ⓘ  [1000] ms

  Run messages               ⓘ  Optional   v
    On success               ⓘ
    [Submit button tapped                              ]
    21 / 1024 bytes

    On failure               ⓘ
    [Could not tap the submit button                   ]
    31 / 1024 bytes

  Timeout & retries          ⓘ  Optional   v
    Timeout                  ⓘ  [     ] ms
    Max attempts             ⓘ  [     ]
    Retry delay              ⓘ  [     ]
```

Use audience-neutral labels for business and public workflows. The **Timeout &
retries** group explains: “Adjust how long this node can run and when it may
retry. Leave blank to use defaults.” Show guides in a reusable circled **i**
tooltip beside each section or field, not as permanent explanatory paragraphs.
Hover, keyboard focus or click opens help; Escape, blur/outside interaction or
scrolling the surrounding inspector dismisses it. Tooltips are portalled and
clamped to the viewport so the scrolling inspector does not clip them. Their own
content can scroll and stays open while the pointer is over it. Keep errors,
required markers, units, byte counts and connection status visible.

Use these short field guides:

| Field | Help text |
| --- | --- |
| Timeout | Maximum time for each attempt, in milliseconds. 1000 ms = 1 second. |
| Max attempts | Includes the first attempt. 1 means no retries. Only eligible failures are retried. |
| Retry delay | Time between eligible attempts, in milliseconds. |

These are presentation changes; stored `messages`, `timeoutMs` and `retryPolicy`
fields and execution behavior remain unchanged.

Byte counts in this sketch are illustrative; calculate actual counts from the
text. Use plain multiline textareas with associated labels, help and errors.
No enable switch or separate enabled flag: an empty field disables its outcome.
Collapsed/open state is component presentation state, not workflow policy.

Show errors such as “Use at most 1024 UTF-8 bytes” or “Remove invalid Unicode or
NUL characters”. Keep the user's invalid edit visible and disable Save through
the existing issue path. Do not block keystrokes, truncate pasted text or interrupt
IME composition. A temporary invalid draft is not an invalid committed document.

No editing happens merely by displaying blank defaults or expanding/collapsing.
Keep fields available on End and Switch. Explain where relevant that successful
Check Element can return exists=false, Switch success means routing completed,
and a Tap success is command success rather than proof of form submission.
No mandatory template, placeholder interpolation or automatic message per Tap.

### Inspector-wide guidance coverage

Catalog descriptions remain authoritative. Studio presentation copy fills missing
field/option explanations without adding schema fields, catalog mutations or
Runtime behavior. The same circled-i control is used in schema/binding/legacy
fields, Switch controls, common settings and the device picker.

| Current node family | Guidance audited / supplied |
| --- | --- |
| Start / End | Catalog purpose; End has no next step for post-success delay |
| Delay | Duration, units and timeout interaction |
| Tap / Long Press / Swipe | Available targeting modes, coordinate axes/units, resource ID, gesture duration and device picking |
| Screenshot | Full screen versus crop; start/top-left and end/bottom-right points, pixels versus percentages |
| Launch App | Installed package identifier versus display name; pick inside the target app rather than its launcher icon |
| Input Text | Focus first, text does not guarantee submit; use Key Event or the app's submit button |
| Key Event / Press Back / Press Home | All five allowed Key Event options and app-dependent effects; dedicated Back/Home purpose |
| Read Text / Check Element | Resource ID requirements, read ambiguity/empty text, exists result, immediate versus two-second-gap polling, wait/timeout/cancel behavior |
| Switch | All fourteen operator meanings, type/case sensitivity, first-match order, default/error routing and controlled-loop behavior |
| Set Variable / Wait for Variable | Variable name, per-device versus run-group scope, RAM lifetime and deferred Wait for Variable execution support |
| Log | Development log purpose versus configured Run messages |
| Shared value sources | Literal, workflow input, already-completed node output, flow and run-group variables; unset/default behavior and literal types |

The existing component tests are updated in place for tooltip visibility and
keyboard dismissal. No additional test files or test cases are introduced by
this UI follow-up; the existing 39-test suite is reused.

## 5. Draft, command and normalization

Extend NodeConfigurationDraft, createNodeConfigurationDraft,
validateNodeConfigurationDraft and configurationCommitPayload. Clone nested
message objects so drafts/duplicates cannot mutate a committed node or another
node. Use field paths `messages.success` / `messages.failure` under common execution
issues so errors focus the matching textarea and local Problems integration.

Preserve the original strings in the draft. On successful Save, remove outcomes
whose strings have length zero and omit the messages object when none remain.
Whitespace-only strings are not zero-length strings. This is the same compiler
canonicalization as T20, not a new trim policy.

The node.commitConfiguration payload represents the complete desired common
settings, as it already does for pacing/timeout/retry. Validate messages again at
the command boundary: programmatic calls cannot bypass the form. When both fields
are cleared, explicitly remove the previous policy; a truthy merge must not leave
old text on the node. Reject invalid or stale commands atomically.

| Action | Observable behavior |
| --- | --- |
| Open/close unchanged inspector | No document dirty state or save command |
| Type or paste text | Only pending draft changes; no per-keystroke history operation |
| Discard | Restore committed text and clear errors |
| Save | One existing undoable command; normalized messages persisted |
| Clear one outcome and Save | Remove only that outcome, preserve the other |
| Clear both and Save | Remove messages from the node and serialized graph |
| Undo/Redo | Restore previous text or absence as part of the same configuration change |
| Duplicate | Copy policy by value; editing duplicate cannot change original |
| Revision changed while editing | Existing stale-draft rejection; do not overwrite newer configuration |

Changing messages alone preserves node IDs, graph edges, Switch rules, bindings,
target modes, pacing, retries, timeout and editor metadata. Do not mutate shared
catalog maps. Existing duplicate/copy operations are reused; no new clipboard
feature is part of T21.

## 6. Persistence, Cloud and Runtime handoff

Add messages to workflowNodeSchema without a default. Existing documents remain
valid without migration/backfill. Encode/decode and supported legacy adapters
preserve the field through the shared node schema; invalid imports reject rather
than silently losing executable policy. Existing stored empty forms may survive
load until an explicit node Save; there is no global rewrite.

Extend `toRuntimeEditorGraph` explicitly to include a fresh canonical nonempty
message object. Both Runtime validation/compile requests and createCloudDraftPayload
must still use it. Do not compile IR in Studio, copy raw document fields with a
wide spread, or create separate Cloud/Runtime normalization policies.

Local SQLite stores workflow JSON, so this requires no schema migration. Verify
local Save/reopen, supported import/export, duplicate/undo and Cloud payload encode/
decode. A controlled Cloud round-trip test is not evidence of live server sync;
real Cloud acceptance must be recorded separately.

T20 already validates/compiles messages and derives minimum Runtime 0.3.0. T21
keeps its 0.3.0 target and does not bump build/resource versions. The current
Runtime lacks T22 support despite reporting 0.3.0. Do not strip messages, disable
strict validation or claim runtime-info's supportedNodes proves common policy
support. Preserve the existing error/diagnostic path if that build rejects them.

Before T22, authoring/persistence and Backend handoff can be accepted independently;
message-bearing local compile/Run is pending and must be labeled accordingly.
Do not silently execute an altered message-free graph. Real Runtime acceptance
and managed smoke extensions wait for T22 and a matching bundled binary.

## 7. Strict Development event compatibility

Extend RuntimeExecutionEvent and runtimeExecutionEventSchema with exactly this
T20 event, reusing cursor/timestamp/UUID validation:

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

Outcome is SUCCESS or FAILURE. Message is nonempty and obeys the same 1024-byte/
Unicode/NUL rule. No nodeId/nodeAttemptId/handler/output/error/coordinate/private
fields; unknown keys fail. Do not weaken existing four event branches to accept
arbitrary objects, nor misclassify the message as an attempt event.

Existing SSE parser still checks frame ID/type against JSON cursor/type, handles
split UTF-8/frames and bounds buffers. Unknown or malformed events remain protocol
errors, not silently acknowledged frames. Reuse the native authenticated `/events`
connection; no renderer token, browser EventSource or Product endpoint in Studio.

The new event must not change run/device/attempt status, fabricate a node highlight,
increment attemptsRevision or trigger an attempt-history fetch. A FAILURE message
may describe a handled error while the overall run continues. A SUCCESS message
does not override a subsequent failure status.

## 8. Bounded observation and minimal Run panel display

Extend the existing native observation view and renderer hook, not a second
event stream. Add `publisherMessages` and `publisherMessagesTruncated` fields.
A retained entry contains only cursor, occurredAt, deviceExecutionId, outcome and
text; runGroupId is already owned by the observation. Keep its shape typed and
clone the array/entries at the IPC envelope boundary.

Use one named `MAX_RUNTIME_PUBLISHER_MESSAGES = 100` in the existing Runtime
contract layer, shared by native and renderer. Retain at most the most recent
100 records across devices for the observed group, not 100 per device. At 1024
bytes per text this bounds raw retained message text to approximately 100 KiB,
plus metadata. JSON escaping can expand that text to roughly 600 KiB on the wire;
the existing outstanding/pending view copies remain bounded too. Do not describe
100 KiB as a total-process or IPC-payload bound. No unbounded seen-cursor set or
per-device queues; use the existing monotonically processed cursor for dedupe.

On a valid new event:

1. Apply the existing exact cursor comparison. Already processed events do nothing.
2. If the event belongs to another run, filter it and advance the processed cursor
   as usual; do not retain it in the selected run's list.
3. For the observed group, require device correlation with its known snapshot.
   An unknown member is an integrity problem, not a new device inferred from text.
4. Append the entry immutably, evict oldest above 100 and mark truncation if evicted.
5. Advance the stream cursor only after processing/filtering, then publish through
   the existing one-unacknowledged/one-latest-pending coalesced view.

Coalescing must retain the bounded window in the complete latest view: forwarding
only the last message would lose intermediate entries even below the cap. Rapid
messages can evict old entries according to the explicit limit; no new unbounded
IPC queue or wait for renderer acknowledgements in Runtime execution.
Measure rapid message traffic with a slow and a responsive renderer; sending
complete windows has a real serialization cost. Reuse existing view coalescing
and do not introduce an extra per-event queue or unreviewed throttling service.

In RunStatusPanel add a simple **Publisher messages** list, showing time, outcome
and literal text. Filter by the existing selected device, with identity taken
from the run snapshot. The global 100-entry budget remains unchanged on selection.
No node name is inferred because the safe event has no node ID. Preserve technical
attempt details, controls and artifacts beside it. Use text rendering with visible
newlines and wrapping; no HTML/Markdown execution, clickable command or toast storm.

Empty state: **No publisher messages received for this device.** After eviction
or a replay gap, explain **Only recent messages are available.** Do not claim the
node had no configuration merely because none was observed.

## 9. Reconnect, snapshot and lifecycle behavior

### New-run bootstrap must not skip startup messages

The current observer fetches a new snapshot and starts replay after that latest
watermark. A fast node can emit text between admission and that fetch, so copying
this behavior unchanged would lose startup messages even without a disconnect.

For a freshly admitted Test Run, retain the cursor from its successful admission
response and pass it through the existing typed observeRun call as optional
`afterCursor`. Validate it as a positive int64 decimal string and require it not
to exceed the bootstrap snapshot watermark. Scope it to the same run and Runtime
session generation; do not borrow another run's latest cursor or persist it in
the workflow. Extend the existing bridge/types/schema plumbing, not a new channel
or Runtime endpoint. Keep the caller's captured admission cursor stable while
snapshot polling changes current state.

Bootstrap may display the latest run snapshot, but its processed stream cursor
starts at this admission cursor so subsequent messages replay. State events at
or below the snapshot watermark cannot regress state; publisher text still gets
collected because the snapshot has no message history. If the start cursor has
expired, use normal repair and visibly mark the gap. Exact replay/recovery without
that original cursor cannot promise prior text. No extra persistent cursor table.

Without afterCursor, observing a previously saved run retains the current latest-
snapshot bootstrap behavior. This is explicit best-effort recent observation,
not a hidden full-history lookup. Test a node finishing before observer startup
and verify its retained message is received from the fresh admission cursor.

| Situation | Required behavior |
| --- | --- |
| Normal snapshot refresh | Preserve retained messages and processed stream cursor; snapshot watermark must not skip pending text events |
| Message cursor at/below snapshot watermark but above processed cursor | Retain it; snapshots contain state, not message history |
| Duplicate replay | Existing processed cursor deduplicates; equal text at different cursors remains two entries |
| Device selection change | Filter retained group window; do not restart observation or clear all group messages |
| Terminal group event | Keep received messages visible, including the preceding final message |
| Pause/Resume/Cancel | Do not clear messages or invent new ones; only Runtime events append text |
| Ordinary reconnect | Preserve window and replay from last processed cursor |
| Replay cursor expired / process generation changed | Use existing snapshot repair, retain prior received rows only for the same observed group, mark history incomplete; do not fabricate missing messages |
| Start observing an old/finished run | Current bootstrap starts at its snapshot watermark; prior messages are not reconstructed and no new history endpoint is invented |
| New run, project close or observation disposal | Clear/release the prior window through existing ownership cleanup |

Use the current observation publication version independently of SSE cursor so
renderer updates with equal cursor/control changes still apply. A snapshot alone
cannot recover messages pruned from the bounded journal. No persistent Studio
message archive or automatic history download is part of T21.

## 10. File map and review boundaries

All application paths are relative to `a2matex-ide/`. Preserve dirty T19 changes.

| Area | Existing location / intended work |
| --- | --- |
| Model/persistence | `src/domain/project/project.ts`, `workflow-document-schema.ts`; common type/bound and strict optional field |
| Shared policy helper | Existing suitable helper, or one small `src/domain/workflow/node-messages.ts`; byte/Unicode validation and canonicalization |
| Draft/command | `src/domain/workflow/node-configuration-draft.ts`, `workflow-command.types.ts`, `workflow-commands.ts`; clone, validate, set/remove |
| Local diagnostics | `src/domain/workflow/workflow-validator.ts`; ensure common policy issues map to message fields without replacing existing checks |
| Inspector | `src/presentation/features/workflow-editor/NodeConfigurationInspector.tsx`; optional fields, counts/errors and existing Save/Discard |
| Shared serializer | `src/application/runtime/to-runtime-editor-graph.ts`; canonical policy copied for both transports |
| Verify passthrough | `src/domain/project/workflow-persistence.ts`, `src/application/project/cloud-project-document.ts`, existing local JSON repository; edit only for an actual field-dropping seam |
| Event/view contract | `src/application/runtime/runtime.schema.ts`, `runtime.types.ts`; strict fifth event, bounded message entry/view and shared retention constant |
| Existing observe bridge | `src/infrastructure/electron/studio-host-api.ts`, `electron/main/ipc/register-runtime-handlers.ts`, `electron/main/runtime/create-runtime-services.ts`, `electron/preload/index.cts`; optional validated afterCursor through current types/schema, no additional channel |
| Native observer | `electron/main/runtime/events/runtime-observation-manager.ts`; group-scoped window, cursor/reconnect/snapshot preservation and envelope cloning |
| SSE parser | `electron/main/runtime/events/runtime-sse-parser.ts`; reuse existing schema, only change if a concrete new event assumption requires it |
| Renderer consumer | `src/presentation/features/test-run/useTestRunExecution.ts`, `RunStatusPanel.tsx`; preserve fresh admission cursor, consume full typed view and show recent literal messages |
| Public guide | Existing `components/a2matex-runtime/integration/studio_observability.md` and authoring guide; implemented versus T22-pending behavior |

Keep authoring/persistence and protocol/monitoring changes as distinct reviewable
groups inside this task, using existing modules. Do not add a generic renderer log
store, broker, service, new modal, canvas badge system or custom log transport.

## 11. Focused automated acceptance

Agree test additions before code edits. Reuse current unit/component fixtures;
do not reproduce T22 checkpoint/migration/retry engine tests in Studio.

| Group | Minimum evidence |
| --- | --- |
| T21-A: contract/draft/command | Missing/defaults unchanged; strict fields, null/type/Unicode/1024-byte boundaries match T20; positive edit/clear-one/clear-both; invalid/stale command leaves source intact; Save is one undoable operation and duplicate is independent |
| T21-B: persistence/serialization | Reopen, supported import/export, undo/redo and controlled Cloud round-trip preserve text; shared serializer canonicalizes empty forms; message-only edits survive while all unrelated fields/edges/Switch rules remain unchanged |
| T21-C: inspector | Existing styling/labels, collapsed default, byte count, invalid paste/IME-safe editing, accessible errors and Save blocking; Discard restores text; no auto-dirty/backfill or catalog mutation |
| T21-D: event/view/display | Strict fifth event, wrong correlation/fields/text rejection; fragmented UTF-8/frame parsing; old four event branches still update steps; equal-text/different-cursor messages retained, duplicate cursors ignored; bounded 100-entry/coalesced view, selected-device filtering, terminal ordering, fresh-admission bootstrap and snapshot-before-message races, reconnect gap indication |

Use T20's Backend fixture as reference for source/IR policy semantics and its six
byte-boundary recipes. Copy a minimal public Studio fixture where needed; tests
must not require the Backend checkout to be present. Runtime frame fixtures carry
only fake IDs/static text and no real local token or private workflow content.

Run relevant `npm test`, `npm run typecheck`, `npm run lint`, touched-file formatting
and `npm run build:desktop`. No test harness/dependency repair unless separately
necessary and explained. Unit fixtures can prove protocol compatibility before
T22, but are not actual Runtime delivery evidence.

After T22 lands, extend the existing managed Runtime smoke to compile a graph with
nonempty messages and verify canonical preservation/minimum 0.3.0. Verify a real
Development run delivers its configured messages without breaking node progress.
Resource builds/copies require actual compatible T22 code; no binary copy is part
of creating this specification and no application-version bump is needed.

## 12. Manual acceptance and completion gates

**Authoring gate — can be exercised before T22:**

1. Open an existing workflow, open/close common settings and confirm no dirty state.
   Hover/focus/click a circled i; verify help is hidden otherwise and Escape
   dismisses it without closing the inspector or picker. Scroll near the bottom
   and confirm help stays inside the viewport. Check option explanations too.
2. Configure success/failure on a Tap, Save, reopen and compare exact text.
3. Edit then Discard; clear one then both; Undo/Redo and duplicate. Verify changes
   affect only that node's policy and leave coordinates/edges/pacing intact.
4. Paste Vietnamese/emoji near the byte limit and over it. Confirm accurate counter,
   visible error and disabled Save, with no silent truncation or HTML rendering.
5. Save/reopen locally and inspect export/controlled Cloud payload. Confirm root
   `messages`, no empty outcomes, and no leakage into editor/config/bindings.
6. With the pre-T22 Runtime, record expected unsupported-field diagnostics rather
   than claiming live-message support or stripping the configured policy.

**Delivery gate — only after T22 and matching Runtime resources:**

1. Start a controlled workflow containing a configured success and a deliberate
   final failure with an error branch. Observe one appropriate message per final
   outcome, while technical step status and controls still work.
2. Run a short repeated workflow with messages and verify same text can appear
   repeatedly at distinct cursors; no text is emitted from local UI assumptions.
3. Feed more than 100 controlled events, delay renderer acknowledgement and verify
   the recent window/truncation notice without growing an unbounded queue.
4. Observe two devices, switch selection and verify correct identity/filtering.
   A FAILURE message must not falsely mark the entire group failed when handled.
5. Disconnect/reconnect, refresh snapshots ahead of incoming text and exercise
   cursor expiry. Preserve actual received messages and show history gaps.
6. Cancel/close the owning app and reopen a finished run. No background Runtime,
   fabricated cancellation message, automatic redispatch or restored message archive.

Record authoring and controlled protocol acceptance independently from actual
Runtime delivery. Full T21 acceptance requires the latter after T22; until then
report **Studio implemented / live T22 integration pending**, not all complete.
Cloud/native Windows/real Android results must be named separately from fixtures
and Linux builds. Launcher customer delivery remains J13/T24.

## 13. Review and deferred work

Reviewed against the current Studio model/draft/commands/serializer and native
observer. Adding only textareas would fail document parsing or drop messages at
serialization. Updating only the event union would keep the stream alive but lose
messages through last-view coalescing or provide no visible output. The bounded
existing-view extension closes those gaps without a new log subsystem.

Do not widen scope to current unrelated inspector/observer defects, missing node
catalog publication or T25–T37 selector work. Dynamic interpolation, rich text,
per-branch text, localization, message search/export/archive, persisted customer
logs and Launcher UI remain deferred. Runtime retry/commit/migration behavior is
T22; T21 must never emulate it to make a demonstration appear complete.


## 14. Implementation and acceptance record

Studio implementation and controlled automated acceptance were verified on
2026-12-06. This original Studio-only record does not claim Runtime emission,
real Android, Cloud or native Windows acceptance. The T22 handoff update below
records subsequent controlled Runtime evidence.

### Implemented behavior

- Common document, draft and command support validates static success/failure
  messages with the shared UTF-8 contract. Save remains one undoable command;
  duplication clones the nested policy. Clearing both outcomes removes it from
  serialized JSON. Local reopen and the shared Cloud/Runtime serializer preserve
  nonempty text literally.
- The existing inspector adds a collapsed Run messages section with byte
  counts, accessible errors and Save blocking. Discard retains saved values.
- The strict Development event union accepts the agreed fifth event. Native
  observation deduplicates by cursor, retains 100 group messages, publishes an
  immutable complete window and marks history gaps without changing step status.
  The Run panel filters by device and renders literal text/time/outcome.
- Native startup remembers the CREATED response cursor together with the existing
  process-session generation. The optional observeRun hint must match that
  remembered admission and current session, and cannot exceed the bootstrap
  watermark. Existing/recovered runs omit the hint; explicit renderer recovery
  clears it. No new endpoint, IPC channel or durable cursor table was added.

### Verification evidence

| Check | Result |
| --- | --- |
| Four approved acceptance groups | 11 focused tests passed across three files |
| `npm test` | 7 files, 39 tests passed |
| `npm run typecheck` | Renderer and native checks passed |
| `npm run lint` | Passed |
| `npm run build:desktop` | Passed; existing Vite chunk-size advisory remains |
| Changed-file formatting and diff checks | Passed |
| Additional mixed browser/Node test typecheck | Two baseline diagnostics reproduced against HEAD; no T21 test diagnostics |

The extra test-typecheck diagnostics are the existing timer type in
`src/presentation/features/test-run/run-overlay.ts` and bindingInputs fixture
inference in `tests/unit/workflow-loops.test.ts`. They do not fail the standard
project typecheck and were not expanded into this feature's scope.

Focused evidence is in `tests/unit/publisher-messages.test.ts`,
`tests/unit/publisher-message-observation.test.ts` and
`tests/component/publisher-messages.test.tsx`, using
`tests/fixtures/publisher-messages.json`. The existing loop observation fixture
only adds the two required view fields. Observation checks use controlled streams,
HTTP/session boundaries and clocks with the actual manager/service wiring.
Persistence checks use the existing in-memory repository/store; they are not
live Cloud or user-database operations.

No Runtime build/copy, application version change, dependency, migration, live
Cloud/database operation or real-device command was performed. Runtime remains
0.3.0. T22 now provides a matching implementation; execute section 12's live
acceptance with the installed bundle under T23 before reporting integrated
completion. Product delivery remains J13/T24.

### Runtime handoff update — T22

Runtime local compilation/admission, committed publisher events, frozen CREATED
snapshot/cursor and actual local HTTP/SSE replay are implemented and verified.
These are Runtime controlled tests, not a claim that this Studio checkout's
bundled binary or a user's desktop session has been updated. The existing T21
consumer needs no source change for the fifth event or admission cursor.
Use the [Runtime examples](../../a2matex-runtime/examples/t22/README.md) with the
matching binary, then record installed-Studio acceptance under T23. J13/T24
Product streaming remains pending.
