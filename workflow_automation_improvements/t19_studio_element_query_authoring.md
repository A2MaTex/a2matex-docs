# T19 — Studio Read Text and Check Element authoring

## Overview

T19 lets a publisher configure and connect the two implemented Android query
nodes in Studio without editing JSON. Read Text returns one element's text;
Check Element checks immediately or waits for an element and returns a boolean.
The publisher selects a Resource ID, chooses any supported binding source and
uses the declared output in later nodes.

Backend T16 owns the definitions; Runtime T17/T18 already execute them. Studio
already loads catalogs, edits typed bindings, picks Android elements, saves
configuration drafts and starts/observes runs. This phase connects those pieces
and fixes the small authoring gaps described below. It adds no Runtime API or
Studio polling engine. Publisher messages remain T20–T22; Wait Variable remains
deferred.

```mermaid
flowchart TD
    C[T16 catalog and current Runtime supported nodes] --> P[Studio palette and configuration]
    P --> B[Resource ID binding and optional Check wait]
    I[Existing device inspector] -->|Explicit pick applies a string| B
    B --> V[Local draft validation]
    V -->|Invalid edit| X[Show field issue and block Save]
    V -->|Save| D[Existing document persistence and serializer]
    D --> R[Existing Runtime validation and compilation]
    R -->|Unsupported build or invalid graph| X
    R --> E[Existing Test Run and observation]
    E --> T[T17 text or T18 exists output]
    T --> N[Input Text or Set Variable or Switch]
    E -->|Cancel or owner stop| S[Existing lifecycle settlement]
    N -.-> F[T20-T22 publisher messages are separate]
```

**Status:** implemented and focused automated acceptance verified. Interactive
GUI/device, live catalog/Cloud round trips and native Windows acceptance remain
pending. See section 13 for executed evidence.
**Owner:** Studio developer. **Target Runtime:** **0.3.0**, unchanged through T24.
The implementation updates Studio authoring and its existing Runtime resources.
No Backend catalog publication or live device/database operation was performed.

## 1. Scope and current implementation gaps

| Already available                                                    | T19 responsibility                                                                                        |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Catalog loading/cache and schema normalization                       | Verify both definitions survive normalization; add suitable palette icons and readable field presentation |
| Generic binding controls and typed output options                    | Reuse all five source kinds and existing producer/type checks for the two query nodes                     |
| String resource-ID picker used by selector targeting                 | Make it available to query nodes whose config stays empty                                                 |
| Draft/command/persistence/serialization pipeline                     | Preserve omission, explicit values and references across every authoring path                             |
| Runtime readiness, unsupported-node checks, compile/run/observe APIs | Verify integration with the actual matching build and existing UI errors                                  |

The implementation addresses these three source gaps:

1. `selectorTargetSpec` currently requires `targetMode === 'SELECTOR_ID'`. Query
   nodes have no target mode; they need picker eligibility based on their type
   and required string `selector_id` input.
2. New-node creation and draft/commit helpers automatically materialize catalog
   defaults. Check Element's omitted `waitMs` must remain omitted; its effective
   zero is a display/Runtime default, not a reason to rewrite source.
3. The generic integer editor currently converts an invalid numeric edit into
   `undefined`. An invalid optional wait must not silently become an omitted wait
   and therefore a successful check-once configuration.

Keep the implementation narrow. Reuse the existing inspector and binding fields;
do not build two independent complete forms, a second output picker or a selector
representation. Do not loosen Backend/Runtime validation to accommodate a UI bug.

## 2. Authoritative contracts and serialization

| Property                   | Read Text                                | Check Element                            |
| -------------------------- | ---------------------------------------- | ---------------------------------------- |
| Type / runtimeHandler      | `android.read_text`                      | `android.check_element`                  |
| Minimum Runtime            | 0.3.0                                    | 0.3.0                                    |
| Config                     | `{}`                                     | `{}`                                     |
| Required binding           | `selector_id`: string resource ID        | `selector_id`: string resource ID        |
| Optional binding           | None                                     | `waitMs`: integer, 0..300000 ms          |
| Default invocation timeout | 30000 ms                                 | 330000 ms                                |
| Required output            | `text`: string                           | `exists`: boolean                        |
| Ports                      | success/error under current error policy | success/error under current error policy |

Both selector and wait use the normal allowed sources: LITERAL, WORKFLOW_INPUT,
NODE_OUTPUT, FLOW_VARIABLE and GLOBAL_VARIABLE. Get requiredness, bounds, pattern,
defaults, output types and timeouts from the catalog; do not maintain a second
production schema in the UI. Presentation labels/help may be specific to these
known node types and field names without changing catalog hashes or contracts.

Valid Editor Graph fragments:

```json
{
  "id": "read-balance",
  "type": "android.read_text",
  "config": {},
  "bindings": {
    "selector_id": { "kind": "LITERAL", "value": "com.example:id/balance" }
  },
  "errorPolicy": "STOP",
  "editor": { "x": 200, "y": 0 }
}
```

```json
{
  "id": "check-submit",
  "type": "android.check_element",
  "config": {},
  "bindings": {
    "selector_id": { "kind": "WORKFLOW_INPUT", "inputName": "resourceId" },
    "waitMs": { "kind": "LITERAL", "value": 10000 }
  },
  "errorPolicy": "STOP",
  "editor": { "x": 400, "y": 0 }
}
```

These are node fragments, not complete API requests. Studio serializes `kind`
bindings; Runtime compilation produces `source` bindings in IR. Never put the
selector/wait inside config/editor, insert `targetMode`, or replace the string
with the older `AndroidSelectorV1` object. No schema-version change is required.

## 3. Catalog and Runtime readiness

Use the existing catalog load/refresh path and its authenticated Backend route:
`GET /api/v1/node-catalog?runtimeVersion=0.3.0`, under the configured API prefix.
Keep its current response/cache/auth handling. Definitions must come from that
catalog; no hardcoded production fallback nodes should hide missing publication.

Before interactive acceptance, verify:

- The catalog includes both node definitions with the T16 schemas/defaults.
- The actual Studio-owned Runtime reports both types/handlers in
  `runtime-info.supportedNodes`, not merely a 0.3.0 version string.
- Studio is loading the intended resource binary/config/ADB path through its
  existing owner-managed lifecycle.

The current native service already performs readiness plus supported-type checks
before validation/compilation. Reuse that behavior and its `RUNTIME_INCOMPATIBLE`
error. Runtime compilation/admission remains authoritative for installed handler
and version compatibility. Do not add another startup flag or compatibility
framework. Surface an unsupported/missing build clearly instead of presenting a
failed run as an element-not-found result.

If catalog publication or a matching binary is missing, report that deployment
prerequisite separately from Studio code acceptance. Do not bypass it by seeding
a database automatically. Runtime build/packaging scripts already default to
0.3.0; use their existing workflow when binary replacement is authorized. Do not
raise the Runtime version or change the Studio application version for T19.
Wait Variable must remain subject to actual supported-node checks.

## 4. Publisher form layout

Reuse the current configuration drawer and its spacing, typography, field errors,
Save/Discard actions and common Behavior and execution section. Do not introduce
a modal form flow for ordinary typed entry.

| Area               | Required UI                                                                                                                                    |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Palette/header     | Read Text and Check Element names/descriptions from catalog; appropriate existing icon-library icons                                           |
| Resource ID        | Required string input, friendly label **Resource ID**, current source selector and **Pick from device** affordance                             |
| Read Text help     | Reads exposed text from exactly one visible match. Empty text is valid; missing/ambiguous matches fail. No OCR or automatic numeric conversion |
| Check Element wait | **Wait up to (ms)**, effective default 0, normal source selector and bounds/errors                                                             |
| Check Element help | Zero checks once; positive waits check immediately and wait two seconds after completed absent captures. Capture time is included              |
| Common execution   | Existing timeout/retry/error/post-delay controls; display the correct catalog timeout, with no new cross-field clamp                           |

Show selector source controls once. The device-picking card supplements the same
binding field; it must not become an independent second selector value. Avoid
showing a Resource ID, a legacy selector object and a target-mode dropdown for
the same node.

Keep form and accessible labels consistent. Field errors identify what to fix;
for example, “Enter a full resource ID such as com.example:id/submit” and
“Enter a whole number from 0 to 300000 ms.” Imported invalid data stays invalid;
do not silently repair it to an empty selector or zero wait.

## 5. Resource-ID device picking

Extend the existing `selectorTargetSpec` helper and inspector call site. A simple
optional node-type argument is sufficient to retain current selector-targeting
callers. For Read Text/Check Element, select the known string `selector_id`
binding from the normalized definition even with empty config. Keep current Tap
and Long Press selector behavior unchanged. Do not broadly infer query support
from any similarly named string field.

Reuse `SelectorTargetCard` and `CoordinatePickerDialog`'s existing element mode:

1. Open the existing picker, select a device and capture/refresh through its
   current inspection service. Do not issue a Read/Check workflow execution.
2. Let the publisher inspect an element and see its resource ID. A missing or
   malformed ID cannot be applied; retain normal inspector/device error UX.
3. An explicit **Use this resource ID** action writes a LITERAL string into the
   current configuration draft's `bindings.selector_id` and closes the picker.
4. Save commits the draft through the existing command. Cancel/close the picker
   alone leaves the binding untouched; Discard restores the committed node.

Applying a pick can intentionally replace a workflow-input/output/variable
binding with a literal, but only through that explicit action. Opening, changing
devices, recapturing, selecting an element or cancelling must not overwrite it.
For a dynamic current binding, display its source/reference rather than falsely
claiming the Resource ID is “Not set”; keep the normal binding editor available.
Do not add a second confirmation dialog beyond the existing explicit Apply.

Use the catalog pattern with JavaScript RegExp; preserve exact case and string
contents. Do not trim an invalid value into a different valid selector. The old
object-selector control is not compatible with these string contracts.

A picked element is an authoring aid, not an executability guarantee. Read Text
still needs one visible match at execution; Check Element accepts any visible
match. Explain this without adding another live query/uniqueness service. Games
without exposed IDs/text need a different supported automation approach; this
phase does not add OCR or automatic selector disambiguation.

## 6. Wait editing, defaults and numeric validation

Keep these states distinct throughout the authoring pipeline:

| Source state/action                                       | Display and saved result                                                              |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| waitMs binding absent                                     | Show effective **0 — check once**; remain absent after open, unrelated edits and Save |
| Explicit literal 0                                        | Display 0; preserve `{ kind: LITERAL, value: 0 }`                                     |
| Explicit positive literal                                 | Display/save that integer within catalog bounds                                       |
| Workflow input/output/variable binding                    | Display its source and reference; preserve without adding a literal default           |
| User selects Default/clears a literal                     | Remove the binding; display effective zero                                            |
| User explicitly enters 0                                  | Save an explicit literal zero                                                         |
| Fractional, negative, oversized or otherwise invalid edit | Show a field issue and block Save; do not replace with omission/zero                  |

The optional-source entry can read **Default (0 ms — check once)** instead of
“Not set.” Show zero as a placeholder/effective value when omitted; never store a
fake LITERAL binding just to render it. Selecting an actual source uses existing
binding controls. Changing an explicit reference to Default is a deliberate
removal; merely opening the form is not a source change.

Fix default materialization at both current helper locations:

- `src/domain/workflow/node-catalog.ts`: new-node defaults currently arise from
  both the property-default pass and the binding-input pass.
- `src/domain/workflow/node-configuration-draft.ts`: draft initialization and
  `configurationCommitPayload` both call `withBindingDefaults`.

The shared rule for schema-backed binding inputs is: missing **optional** inputs
are not automatically materialized; missing required inputs may keep their
existing authoring defaults. Preserve supplied bindings and all config-default
behavior. Keep legacy-only property defaults unchanged when no schema-backed
binding input exists. The current installed source catalog has only `check_element.waitMs`
as an optional input with a default; test required defaults and unrelated nodes
so this focused correction does not change their creation/configuration.
Do not remove the catalog's default metadata or auto-prune existing saved zeroes.
Preserve binding-map ownership; helpers return independent maps rather than
mutating shared catalog definitions when adding instance fields.

Numeric controls require special care. The current `SchemaValueField` maps a
fractional integer edit to undefined; that would erase an optional wait. Keep an
invalid finite number/raw edit available to validation, or use the same small
raw-text/invalid-state pattern already used for post-delay editing. A nonempty
invalid edit must never take the valid-clear path. Existing domain schema/binding
validation stays authoritative for numeric bounds/integrality. If an invalid
intermediate browser value cannot be represented as JSON, retain a local invalid
flag and block Save until corrected, cleared or discarded.

Keep any numeric presentation change limited and regression-tested; no general
form framework is needed. A label/help/default-display option or small literal
editing hook on the existing field is sufficient. Display units explicitly as
milliseconds. Entering `1000.0`/`1e3` may normalize to numeric 1000, matching the
Backend/Runtime integer-valued-number semantics; do not accept string bindings.

Very short positive waits may end before a valid capture completes. The existing
advanced node timeout can end a longer search early; do not clamp it upward or
add a rule requiring timeoutMs to exceed waitMs. Runtime's default is 330000 ms,
its internal capture cap is 30 seconds, and the interval is not user-configurable.
Pause remains node-boundary behavior; Cancel interrupts checking/waiting. These
rules belong in concise contextual help, not additional timers in Studio.

## 7. Typed output picker and connections

Use `outputSchema`, `nodeOutputOptions` and the existing success-path producer
checks. A consumer may use any eligible earlier producer, not just its immediate
predecessor. Do not offer self/future producers or claim that canvas position
proves execution order. Preserve current controlled-cycle binding rules and the
Runtime's per-visit output availability/invalidation semantics.

| Producer output            | Example consumer   | Required picker behavior                                                     |
| -------------------------- | ------------------ | ---------------------------------------------------------------------------- |
| read-node.text, string     | Input Text.text    | Available when producer is eligible                                          |
| read-node.text, string     | Set Variable.value | Available as an ordinary string scalar                                       |
| check-node.exists, boolean | Switch.value       | Available; recommend **Is true** for found/default routing                   |
| check-node.exists, boolean | Set Variable.value | Available as an ordinary boolean scalar                                      |
| check-node.exists, boolean | Input Text.text    | Not offered as a compatible string source; imported mismatch remains invalid |

Use readable node label plus field name, such as `Read balance · text` and
`Check submit · exists`, retaining stable node ID/field in storage. The existing
picker already derives type filtering from normalized schemas; extend only if
a concrete query-node test identifies a gap. Do not add output controls to Tap,
Swipe or other handlers that return no value.

Both Check outcomes follow success. Switch's **Is true** branch handles true;
Default handles false. If using Equals instead, its operand must be literal
boolean true, not string `"true"`. Error routing handles actual query failure,
not ordinary absence. No publisher message feature belongs to this task.

## 8. Save, persistence and validation boundaries

Continue through `createNodeConfigurationDraft`, normal draft validation,
`configurationCommitPayload`, workflow commands and the existing serializer.
Save/Discard and stale-revision handling remain unchanged. Ensure the same source
survives undo/redo, duplication, local save/reopen and existing Cloud draft/export
paths. Imported malformed data produces normal diagnostics; no SQLite repair,
migration or silent source rewrite is required.

Check these invariants after every relevant operation:

- Config stays empty; no targetMode, package metadata, UI snapshot or selector
  object is added to either query node.
- Existing binding kind/value/reference is preserved unless the user changes it.
- Omitted wait, explicit zero and explicit positive/dynamic wait remain distinct.
- Labels/descriptions remain editor presentation metadata under current rules;
  captions and effective defaults are not executable fields.
- Local validation agrees with strict input/config/output types. Runtime receives
  one graph/schema revision through existing authenticated validate/compile APIs.

Backend and Runtime remain the contract authority. No generic workflow-input
`pattern` support, default injection, new schema version, asset file or endpoint
is introduced. The existing workflow-input creator can expose string resource IDs
and bounded integer waits using its supported schema dialect. A binding to an
unprovided optional workflow input fails at runtime; it is not the same as an
omitted wait binding. Show that distinction in field help when applicable.

## 9. Planned source mapping and implementation order

Use existing files first; introduce a focused component only if it improves
responsibility/readability over a few presentation hooks. Do not reorganize the
whole editor or change other platforms.

| Order | Studio location                                                                                                                        | Planned work                                                                                                                |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| 1     | `src/application/node-catalog/to-workflow-node-catalog.ts`, current catalog models                                                     | Verify normalization of selector/wait/default/output metadata and add palette icon mappings                                 |
| 2     | `src/domain/android-inspector/coordinate-targets.ts`                                                                                   | Recognize query-node string selectors without a targeting mode; retain action regressions                                   |
| 3     | `src/domain/workflow/node-catalog.ts`, `node-configuration-draft.ts`                                                                   | Preserve optional omission at creation/draft/commit; preserve required/config defaults and existing references              |
| 4     | `src/presentation/features/workflow-editor/NodeConfigurationInspector.tsx`, `BindingSourceField.tsx`, `SchemaValueField.tsx` as needed | Friendly labels/help/default display, numeric-invalid handling and existing draft commit flow                               |
| 5     | `src/presentation/features/android-inspector/CoordinatePicker.tsx`                                                                     | Reuse picker; accurate dynamic-reference summary and explicit string application                                            |
| 6     | `src/domain/workflow/binding-options.ts`, `workflow-validator.ts` only if needed                                                       | Verify typed output selection/validation; avoid unnecessary changes when existing behavior passes                           |
| 7     | Current serializer/persistence/runtime bridge and managed smoke                                                                        | Verify unchanged round trips, readiness/errors and actual handler support; add focused tests rather than rewriting services |
| 8     | This spec, plan and existing Studio integration guide                                                                                  | Record verified implementation, manual walkthrough and remaining deployment/device checks                                   |

`src/domain/workflow/node-definition.ts` already models the required schemas and
binding kinds; extend it only for a concrete necessary presentation contract.
Likewise, current catalog/Runtime service models already carry the new types as
strings. Do not invent a separate query catalog, synchronizer, API client or
permissions flow. No dependencies/lock-file changes are expected.

## 10. Focused automated acceptance

Agree on test additions before the code phase. Reuse existing fixtures where
present, adding small controlled catalog/inspector fixtures when necessary.
The current checkout has unit tests under `tests/unit` and Vitest includes
contract/integration/component locations; do not claim historical suites exist
or repair/rebuild the test harness without evidence and approval.

| Group                            | Required evidence                                                                                                                                                                                                            |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Catalog and selector eligibility | Both T16 definitions normalize with string/boolean outputs, optional default 0, bounds and timeouts; query picker works with empty config; Tap/Long Press selector modes still work; no legacy selector object is emitted    |
| Wait and binding lifecycle       | New-node/draft/commit preserve omitted/zero/positive/dynamic states; all five binding sources survive; invalid optional numeric edits block Save; required/config defaults and shared catalog ownership remain intact        |
| Components and picker            | Friendly/accessibly named fields, source summaries, explicit Apply, Cancel/Discard, invalid/no-ID selection and invalid-wait correction work without device commands; no phantom default binding appears                     |
| Output and serialization         | Eligible string/boolean sources appear in correct consumers; incompatible/self/future sources do not; Read→Input Text and Check→Switch graphs survive save/load/undo/duplicate/export/compile shape without config pollution |
| Runtime integration              | Existing managed lifecycle reports actual query handlers; representative serialized graphs compile; an older 0.3.0 build lacking handlers fails clearly; no real ADB/device or live catalog/database operation is needed     |

Prefer a few acceptance-oriented tests over repeating every T15/T18 timing and
XML case. Use public controlled fixtures independent of sibling checkouts in CI.
For catalog fixtures, preserve the Backend field metadata instead of replacing it
with a bespoke test-only contract. Do not expose private screenshots/credentials
or mutate a user's local project database in tests.

Run touched suites, then the existing Studio tests and relevant typecheck/lint/
web/electron build checks. Use the existing managed Runtime smoke with a temporary
store/config when it supports the new representative graph check. Do not change
its meaningful existing post-delay coverage. No real-device command, catalog seed,
new dependency or Runtime engine test expansion is required for automated T19.
Report native Windows, actual GUI/device and live Cloud round-trip acceptance
separately from controlled Linux/build evidence.

## 11. Manual Studio acceptance and handoff

The code phase updates the existing Studio integration guide with the actual UI
steps in user order. It must not require the publisher to edit workflow JSON or
know task numbers. This specification supplies the acceptance checklist:

1. Confirm the Backend catalog includes both definitions, and Studio uses a
   matching Runtime binary/config. Open a disposable test project and confirm
   both nodes appear in the palette. A source definition alone is not evidence
   that the live catalog or bundled binary was updated.
2. Connect a READY test device through the existing picker. Open an authorized
   screen with exposed IDs and harmless ASCII text such as `1250`. Explain that
   game surfaces may expose neither IDs nor text.
3. Add Read Text. Manually enter an ID, then use Pick from device and Apply.
   Save/reopen and confirm the field/source. Cancel a different pick and verify
   it does not alter the value. Repeat with a workflow-input binding and confirm
   merely opening/cancelling the picker preserves that reference.
4. Build `Start → Read Text → Set Variable → Tap destination → Input Text → End`
   on an appropriate test form. Select `Read Text · text` for both the variable
   value and Input Text.text, even though Input Text is not the immediate next
   node. Run and observe committed text in Development attempts and the expected
   destination text. Focus/navigation is prepared by the workflow, not T19.
5. Build `Start → Check Element → Switch → found/missing → End`. Use **Is true**
   and two distinguishable Set Variable steps. With wait 0, test a visible ID and
   a well-formed absent ID; expect true/found versus false/missing.
6. Set wait to 10000. Reveal an initially absent element before expiry; repeat
   with a stable absent screen. Observe one Check attempt for each run, not one
   attempt per capture. Capture time adds to the fixed gap; precise timing is
   covered by Runtime tests rather than a UI stopwatch requirement.
7. Remove the wait binding, Save/reopen, edit another setting and Save again.
   Inspect the normal serialized source/request to confirm omission remains.
   Explicitly enter 0 and verify it is preserved. Repeat with a variable/input
   reference, then exercise undo/redo, duplication and reopen.
8. Enter `1.5`, `-1` and `300001`: each blocks Save and shows a field error rather
   than switching to zero. Clear or correct the edit, then Save. Cancel/Discard
   must restore the committed valid state.
9. Confirm missing/ambiguous Read failures and Check capture/timeout failures are
   errors rather than successful empty/false values. Set a shorter advanced node
   timeout for a long Check search and observe the existing timeout behavior.
   Pause remains node-boundary; Cancel/owner exit uses current controls.
10. Verify an unavailable Runtime handler produces the existing compatibility
    error, and inaccessible/missing-ID UI gives an honest limitation rather than
    a fabricated successful selector. Perform native Windows/Cloud round-trip
    checks on their intended environments or record them as pending.

Use new run request identities through the existing Test Run flow; replayed run
results must not be mistaken for a fresh element query. Existing monitoring shows
committed results; T19 adds no per-probe progress or value-preview endpoint.

## 12. Performance, privacy and completion

Catalog normalization, schema/type lookup and configuration editing remain local.
Do not add periodic inspection or background Read/Check calls while a field is
open. Picking uses existing captures only on explicit inspector actions. Reuse
normal binding-option computation; do not introduce repeated graph scans on every
keystroke beyond the current editor pattern without a measured need.

Runtime owns search timers, ADB queries, attempt persistence and retention. Studio
must not create another wait timer or write progress rows per probe. Keep tokens
in the native boundary; no screenshots, XML, captured text or binding values are
added to logs/telemetry or sent to the Backend by a new T19 request. Existing
explicit workflow save/sync behavior remains unchanged. Device-picker capture is
authoring-only data; store just the chosen literal ID, not the captured hierarchy.

**Code complete when:** both catalog-driven forms are implemented, picker output
is the correct string, omission/invalid-edit/binding invariants pass focused
acceptance, typed consumers and serialized graphs work with the installed Runtime,
and checks/results are reported with a usable UI walkthrough. Update status only
after implementation is verified. Track live catalog publication, real GUI/device,
Cloud and native-host acceptance explicitly; do not present them as executed from
unit tests or cross-build evidence.

Deferred: new selectors/attributes, OCR, automatic duplicate disambiguation,
inline Read/Check execution previews, Studio polling/probe progress, mid-node
Pause/Resume, Wait Variable, publisher messages, new Runtime APIs and automatic
catalog publication. Runtime remains 0.3.0; no Runtime engine code was changed.

## 13. Implementation verification

Implemented in the existing Studio architecture: query-node icons and picker
eligibility, readable fields/help/source summaries, raw wait editing with invalid
state, and optional binding-default preservation at creation/draft/commit. The
existing type/dominance output picker, serializer, Runtime support guard and
persistence services were reused without production rewrites. The public catalog
fixture preserves the T16 field metadata; the managed smoke graph is also checked
through authoring/serialization helpers.

| Evidence                          | Result                                                                                                                                                                                            |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Catalog/authoring unit acceptance | Both contracts normalize; selector eligibility/action regression, all wait/reference states, invalid values, required defaults, independent binding maps and typed outputs pass                   |
| Component acceptance              | Full configuration drawer tests verify effective-zero display, invalid text blocking Save, correction/clear/Discard, dynamic references, picker Cancel/Apply and missing-ID rejection             |
| Persistence/compatibility         | In-memory project repository/store verifies commit, undo/redo, save/reopen and Cloud payload serialization; same-version Runtime without advertised handlers fails before compilation             |
| Existing regressions              | All 28 tests across four files pass, including the two existing suites                                                                                                                            |
| Static/build                      | Studio typecheck, focused test TypeScript check, lint and web/Electron desktop build pass; Vite still reports the large-chunk advisory                                                            |
| Actual Linux managed Runtime      | Copied binary starts under Studio ownership using a disposable store; existing post-delay tests and typed query compilation/default omission/explicit-zero checks pass, then the child shuts down |

Runtime was built using `make build`; the exact Linux output remains at
`a2matex-runtime/bin/a2matex-runtime` and was copied to Studio's
`resources/runtime/linux-x64/a2matex-runtime`. `make build-windows-x64` produced
the Windows binary retained under Runtime `bin/win32-x64/` and copied to Studio's
`resources/runtime/win32-x64/a2matex-runtime.exe`. Both copies match their source
SHA-256 hashes and target version 0.3.0. Windows was cross-built, not executed.
Restart an already-running Studio to use the copied binaries.

The managed smoke needs loopback listening, which is denied by the restricted
sandbox; it passed with local-listener permission using temporary stores and
public fixtures. No device commands, live database writes, Backend publication,
real Cloud request or native Windows/interactive GUI acceptance was performed.
These deployment/hardware checks remain pending, not inferred from the unit tests.

The [Studio integration guide](../components/a2matex-runtime/integration/studio.md#read-text-and-check-element-publisher-configuration)
now gives the actual field/picker/Save/output routing steps. No dependency,
migration, secret/config-file or generated-source changes were needed. Nothing
was committed by this task.

## References

- [Improvements plan](../workflow_automation_improvements_plan.md#t19--studio-query-node-forms-and-output-picker)
- [T16 Backend definitions](t16_backend_element_query_definitions.md)
- [T17 Runtime Read Text](t17_runtime_read_text.md)
- [T18 Runtime Check Element](t18_runtime_check_element.md)
- [T14 existing common execution editing](t14_studio_post_delay.md)
- [Studio catalog normalization](../../a2matex-ide/src/application/node-catalog/to-workflow-node-catalog.ts)
- [Node creation defaults](../../a2matex-ide/src/domain/workflow/node-catalog.ts)
- [Configuration drafts and commit payloads](../../a2matex-ide/src/domain/workflow/node-configuration-draft.ts)
- [Selector targeting helper](../../a2matex-ide/src/domain/android-inspector/coordinate-targets.ts)
- [Configuration inspector](../../a2matex-ide/src/presentation/features/workflow-editor/NodeConfigurationInspector.tsx)
- [Typed binding fields](../../a2matex-ide/src/presentation/features/workflow-editor/BindingSourceField.tsx)
- [Typed output options](../../a2matex-ide/src/domain/workflow/binding-options.ts)
- [Native Runtime readiness/support checks](../../a2matex-ide/electron/main/runtime/create-runtime-services.ts)
- [Existing Studio integration guide](../components/a2matex-runtime/integration/studio.md)
