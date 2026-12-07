# Android Key Event — Backend Feature Spec

## Overview

Add one `android.key_event` node. The publisher selects an Android key from a
fixed list, for example Enter after entering a search query. Studio builds the
dropdown from the Backend catalog; Runtime later sends the selected key to the
selected device through its existing ADB dispatcher.

**Keep `android.press_back` and `android.press_home` unchanged.** Key Event is an
additional node, including Back/Home options for publishers who prefer a single
configurable node. Existing graphs, compiled IR and packages need no conversion.

```mermaid
flowchart TD
    B[Backend publishes Key Event and its enum] --> S[Studio renders a Key dropdown]
    S --> G[Graph stores config.keyCode]
    G --> V[Backend validates and compiles]
    V -->|Invalid key| E[Field diagnostic returned to Studio]
    V -->|Valid key| I[Runtime IR keeps the selected constant]
    I --> R[Separate Runtime implementation dispatches one key event]
    R --> A[Android app decides the effect]
```

**Status — 2026-11-29: Backend code implemented and automated checks verified;
catalog database publication has not been run. Runtime 0.1.1 support is now
implemented with existing regressions and controlled smoke verification. Studio
code is implemented; full Studio-to-device and native/live-device acceptance
remain pending.** This spec owns the Backend contract and the Studio handoff.
It does not change the loop/retention tasks.

Read with [Node Catalog](node_catalog.md),
[Workflow Validation](workflow_validation.md), and the
[Studio Node Definition guide](../../a2matex-studio-v2/node_definition_to_project_draft_guide.md).

The separate [Runtime implementation spec](../../a2matex-runtime/f_device_commands/key_event_node.md)
covers local validation, typed dispatch, registrations, version defaults and
Runtime acceptance and its remaining verification limits. Existing navigation
nodes remain available.

## 1. Scope and decisions

| Area                             | Decision                                                                                                    |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| New type and runtime handler     | `android.key_event`                                                                                         |
| Publisher name/category          | Key Event / Android                                                                                         |
| Configuration                    | Required, case-sensitive string `config.keyCode`                                                            |
| Allowed list                     | Five constants in section 2; one key per node execution                                                     |
| Bindings                         | Empty; the key is static publisher configuration                                                            |
| Outputs                          | Empty object; no output-picker data fields                                                                  |
| Ports                            | `success`, `error`; reuse STOP/ERROR_BRANCH behavior                                                        |
| Timeout                          | Existing `DEFAULT_ANDROID_NODE_TIMEOUT_MS` (currently 30,000 ms)                                            |
| Capability                       | Existing `android.device.control`                                                                           |
| First supporting Runtime version | Reserve `0.1.1` for this feature; current 0.1.0 is insufficient                                             |
| Formats                          | Editor Graph v1 and Runtime IR v1 remain unchanged                                                          |
| Storage/API                      | Existing NodeDefinition JSON fields and existing endpoints; no migration, new table, permission or endpoint |
| Existing navigation nodes        | Retain both source definitions, active catalog rows and current contracts                                   |

This is a key-event feature. IME editor actions such as `IME_ACTION_SEARCH`,
automatic form submission, key combinations, repeated/long-held keys and arbitrary
numeric keycodes are outside its contract. Input Text remains a separate node.

## 2. Shared constant list

Add an `AndroidKeyCode` constant object to the existing
[node-catalog.constant.ts](../../../../a2matex-be/src/routes/node-catalog/node-catalog.constant.ts),
following the existing `SwitchOperator` constant pattern. Suggested object keys
are ENTER, SEARCH, TAB, BACK and HOME; their values are the strings below.

Add `ANDROID_KEY_EVENT_MIN_RUNTIME_VERSION = '0.1.1'` in the same constants
file and use it in the definition. Use `Object.values(AndroidKeyCode)` for the
definition enum. Do not duplicate a
literal list in the definition, controller or workflow validator. These are
Android key names, not a new enum defined by the ADB client.

| Saved value      | Suggested Studio label | Meaning publishers must understand                                              |
| ---------------- | ---------------------- | ------------------------------------------------------------------------------- |
| `KEYCODE_ENTER`  | Enter                  | The focused app/field may submit or insert a newline.                           |
| `KEYCODE_SEARCH` | Search                 | Sends the hardware Search key; the app may handle or ignore it.                 |
| `KEYCODE_TAB`    | Tab                    | Sends Tab; focus navigation depends on the app.                                 |
| `KEYCODE_BACK`   | Back                   | Same key as the existing Press Back node; may dismiss the keyboard or navigate. |
| `KEYCODE_HOME`   | Home                   | Same key as the existing Press Home node.                                       |

List order is Enter, Search, Tab, Back, Home. No default is declared: the publisher
must choose. Reject aliases such as `ENTER`, lowercase names, numbers such as 66,
numeric strings, empty/whitespace strings and unlisted Android keys. Do not trim,
case-normalize or silently replace a value during validation or compilation.

Future additions change the catalog contract and require matching Runtime
allowlist support and compatibility review. Studio must not offer every Android
key automatically or maintain another authoritative list.

For reference, [Android KeyEvent](https://developer.android.com/reference/android/view/KeyEvent#KEYCODE_SEARCH)
defines `KEYCODE_SEARCH` as a key event. It is separate from
[IME_ACTION_SEARCH](https://developer.android.com/reference/android/view/inputmethod/EditorInfo#IME_ACTION_SEARCH).

## 3. Exact Node Definition

Append this definition to the existing
[android-node-definitions.ts](../../../../a2matex-be/src/routes/node-catalog/definitions/android-node-definitions.ts).
Keep the current Press Back and Press Home definitions in that array. Reuse the
existing empty-object, success/error-port and device-control-capability helpers.

The following is the source definition projection. The read API retains its
existing capability-object enrichment and catalog envelope; it does not return
this JSON as a new endpoint or introduce a new response shape.

```json
{
  "type": "android.key_event",
  "name": "Key Event",
  "description": "Send one supported Android key event to the selected device. Enter may submit or insert a newline; Search depends on app support.",
  "category": "ANDROID",
  "runtimeHandler": "android.key_event",
  "minimumRuntimeVersion": "0.1.1",
  "defaultTimeoutMs": 30000,
  "configSchema": {
    "type": "object",
    "properties": {
      "keyCode": {
        "type": "string",
        "enum": [
          "KEYCODE_ENTER",
          "KEYCODE_SEARCH",
          "KEYCODE_TAB",
          "KEYCODE_BACK",
          "KEYCODE_HOME"
        ]
      }
    },
    "required": ["keyCode"],
    "additionalProperties": false
  },
  "inputSchema": {
    "type": "object",
    "properties": {},
    "required": [],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": {},
    "required": [],
    "additionalProperties": false
  },
  "outputPorts": { "ports": ["success", "error"] },
  "editorHints": {},
  "capabilities": ["android.device.control"]
}
```

In TypeScript, use the existing timeout constant instead of introducing the
literal 30000 into business logic. No targeting metadata applies: this node has
no coordinates, selector, target mode or additional binding-source selector.

## 4. Validation and compilation

### 4.1 Reuse current validators

The existing Backend string config validator already checks `schema.enum`.
Adding a node-specific validator or hard-coded `android.key_event` branch is
unnecessary. The general catalog/config/binding pipeline must handle the new
definition and retain its existing diagnostic envelope and ordering.

| Instance data                                                     | Result                                                            |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| Exact allowed `config.keyCode`, empty bindings                    | Valid, subject to ordinary graph rules                            |
| Missing key, wrong type, null, unsupported/empty/normalized alias | `NODE_CONFIG_INVALID` at `nodes[index].config.keyCode`            |
| Additional config property                                        | Existing `NODE_CONFIG_INVALID` at that property                   |
| Any binding, including a literal `bindings.keyCode`               | Existing `NODE_VALUE_BINDING_INVALID`; this is not an input field |
| NODE_OUTPUT binding reading a field from Key Event                | Existing output-contract diagnostic; no output field is published |
| Success/error edges or policy invalid                             | Existing topology/port diagnostics; no special exemption          |

Do not turn validation errors into HTTP 500 responses. Authentication, request
envelope validation, access rules, graph limits, node IDs and normal diagnostic
truncation stay under the existing endpoint contracts.

### 4.2 Instance and IR projections

This is an Editor Graph **node fragment**, not a complete validation request:

```json
{
  "id": "8f8138a5-39d1-4d23-b0ef-f5c1ba1b2c34",
  "type": "android.key_event",
  "config": { "keyCode": "KEYCODE_ENTER" },
  "bindings": {},
  "errorPolicy": "STOP",
  "editor": { "x": 400, "y": 0 }
}
```

The compiler preserves `config.keyCode` exactly and produces `inputs: {}` through
its normal mapping. With timeout/retry omitted in the graph, the corresponding
Runtime IR node is:

```json
{
  "id": "8f8138a5-39d1-4d23-b0ef-f5c1ba1b2c34",
  "type": "android.key_event",
  "runtimeHandler": "android.key_event",
  "config": { "keyCode": "KEYCODE_ENTER" },
  "inputs": {},
  "timeoutMs": 30000,
  "retryPolicy": { "maxAttempts": 1, "delayMs": 0 },
  "errorPolicy": "STOP"
}
```

The document's `minimumRuntimeVersion` is the maximum of the normal compiler
floor and all used node requirements: at least 0.1.1 when Key Event is used, or
higher when another feature requires it. Do not raise requirements for workflows
that contain only existing Press Back/Home nodes. Editor positions and display
metadata stay out of Runtime IR.

The Backend never dispatches ADB or verifies that a particular app submitted a
form. Both direct workflow compilation and compilation from the frozen submission
source must consume the same definition/config contract through existing paths.

## 5. Catalog publication and compatibility

1. Implement the definition/constants and pass the agreed Backend tests.
2. Run the existing `npm run seed:node-catalog` publication command against the
   intended environment as a separate operator action. This spec executes no seed.
3. The publisher inserts the new definition and capability relation using existing
   synchronization, content hashing and logging. It must not disable, delete,
   rename or modify either navigation-node definition as part of this feature.
4. The supporting catalog contains one extra definition: the inspected 15-node
   source becomes 16. Press Back/Home keep their prior content hashes. The new
   definition has its own computed hash; no hard-coded digest is introduced.
5. Existing version filtering hides Key Event for runtimeVersion 0.1.0 and includes
   it for 0.1.1 or higher. Both navigation nodes remain available at their existing
   minimum versions. A version string is a declared compatibility target, not
   proof that the caller has an executable handler installed.
6. A compatible catalog's hash/ETag changes when the new node becomes visible.
   Repeating that same request with its current ETag returns the existing 304
   behavior. A 0.1.0 filtered catalog does not need a changed hash when its returned
   definitions are otherwise identical. Re-publishing unchanged sources is
   idempotent and preserves hashes.

Runtime must ship the handler/allowlist and report the reserved supporting build
before publishers are told this feature is ready for local execution. The
Backend need not block independent catalog/API tests while Runtime work is pending.
No database schema, role, permission seed, new module or dependency is needed.

## 6. Studio integration handoff

The checkout-specific [Studio implementation spec](../../a2matex-studio-v2/android_key_event.md)
maps this contract to the current editor, catalog version, Runtime build script
and acceptance checks. Studio code is implemented; its verification section
records the existing-test and full integration acceptance limitations.

This section is the consumer contract for the Studio developer. Studio source is
owned by that developer; Backend implementation does not edit the Studio repo.

### 6.1 Publisher setup

1. Read the active Runtime version/capabilities through the existing integration.
   Fetch the Backend `GET /api/v1/node-catalog?runtimeVersion=X.Y.Z` with the
   Backend access token. Cache by the existing catalogHash/ETag contract.
2. Retain the existing Press Back and Press Home palette entries. Add **Key Event**
   from its catalog definition when it is returned. An icon fallback is acceptable
   until the Studio icon mapping includes the new type.
3. Render `configSchema.properties.keyCode.enum` as one required dropdown. Show
   a blank selection initially. No text box, numeric keycode entry, target controls,
   binding selector or automatic Enter default is offered.
4. Derive readable labels such as Enter or Enter (KEYCODE_ENTER) from each enum
   string; always preserve the original string as the option value. Do not copy
   the supported list into Studio application/domain constants.
5. Save `config: { keyCode: selectedValue }` and `bindings: {}`. Save only instance
   data; do not copy the definition/schema/options/capabilities into the graph.
   Reopening, duplicating and saving the graph preserve that exact selection.
6. Keep the two standard output ports and existing error-policy controls. Since
   the output schema is empty, this node contributes no data-field output picker
   options. A success edge still connects it to the next workflow node.
7. Mark a missing or obsolete selection invalid and show field diagnostics.
   Preserve an obsolete saved value for correction; never silently substitute
   Enter. Do not automatically convert existing Back/Home nodes.
8. Use existing local validation/compile/run integration for Test Run. Check
   installed Runtime support as well as catalog compatibility; if the new handler
   is absent, show an update-required/unavailable state rather than claiming the
   graph can execute. Do not redirect the graph to an old navigation node.

The current Studio already has schema-driven string-enum controls in
[SchemaValueField.tsx](../../../../a2matex-ide/src/presentation/features/workflow-editor/SchemaValueField.tsx),
fed by [the catalog adapter](../../../../a2matex-ide/src/application/node-catalog/to-workflow-node-catalog.ts).
Reuse that path. This contract introduces no new editorHints extension or special
node configuration panel. The broader setup/save/Test Run flow remains in the
[existing Studio guide](../../a2matex-studio-v2/node_definition_to_project_draft_guide.md).

### 6.2 Publisher examples and honest outcome wording

```text
Tap search field -> Input Text -> Key Event (KEYCODE_ENTER) -> Wait for results

Tap multiline input -> Input Text -> Tap the app's Submit button
```

The results wait is a workflow author's subsequent action; the planned element
query/wait features are separate work and are not prerequisites for adding this
node to the Backend. Existing delay/manual inspection can be used during initial
testing. Input focus must stay on the intended field until the key is sent.

Show help that Enter can insert a newline and Search may be ignored. Neither
the catalog name nor success messaging should promise universal form submission.
Runtime success means dispatch completed under its current command contract;
application-level results need observation. Do not automatically retry a different
key or tap a guessed submit location when the app ignores the event.

## 7. Backend implementation map

| Location                                                                                                              | Change                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [node-catalog.constant.ts](../../../../a2matex-be/src/routes/node-catalog/node-catalog.constant.ts)                   | Add the shared five-value AndroidKeyCode object and ANDROID_KEY_EVENT_MIN_RUNTIME_VERSION                                |
| [android-node-definitions.ts](../../../../a2matex-be/src/routes/node-catalog/definitions/android-node-definitions.ts) | Append the definition using existing helpers; retain Back/Home unchanged                                                 |
| [node-config.validator.ts](../../../../a2matex-be/src/routes/workflow-validation/validator/node-config.validator.ts)  | Reuse its existing enum validation; no new production branch expected                                                    |
| Existing catalog publisher/repository/controller/service                                                              | Reuse current synchronization, filtering, hashing and response paths; no new API/service expected                        |
| Existing node catalog, workflow validation and compiler test suites                                                   | Adapt inventory assertions and add the approved cases below using current helpers                                        |
| Existing catalog/Studio guide references                                                                              | Record the additive contract and implementation status; retain the existing node inventory until publication is verified |

No implementation change is justified solely to make every row in this map an
edited file. The expected production diff is principally constants plus the node
definition. Any newly found shared-validator/compiler defect needs a focused fix,
not a parallel implementation of those responsibilities.

## 8. Tests, manual acceptance and completion

These are the proposed test cases for implementation; this document adds no
tests. Agree on additions under the Backend AGENTS rules before writing tests.
Reuse the existing catalog/model/publisher/service, editor-graph validator and
workflow-compiler fixtures. Do not invent a fake successful device submission in
Backend tests or require an emulator for Backend acceptance.

| ID    | Check                                                            | Expected observation                                                                                                                                 |
| ----- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| KE-01 | Definition/model and source inventory                            | Exactly one Key Event definition; 16 total for the inspected source; existing Back/Home definitions unchanged                                        |
| KE-02 | Config schema                                                    | Exact five-value enum, key required, no default, empty input/output schemas, correct ports/capability/timeout/version                                |
| KE-03 | Each allowed key                                                 | Valid config through shared validation; exact value preserved through compilation                                                                    |
| KE-04 | Missing/null/number/empty/whitespace/lowercase/alias/unknown key | Field-level NODE_CONFIG_INVALID; no coercion or compilation success                                                                                  |
| KE-05 | Extra config or any key binding                                  | Existing config/binding diagnostics point to the offending field                                                                                     |
| KE-06 | Compiler defaults and explicit policy                            | Inputs empty, editor omitted, timeout/retry/error-policy rules unchanged; required Runtime version at least 0.1.1                                    |
| KE-07 | Existing Back/Home workflows                                     | Still validate/compile with unchanged source/config/version requirements; no automatic conversion                                                    |
| KE-08 | Version-filtered reads                                           | 0.1.0 omits only the new node; 0.1.1 includes it; Back/Home returned in both                                                                         |
| KE-09 | Publication and cache                                            | Additive upsert/capability relation, retained navigation rows/hashes, compatible ETag change, current ETag returns 304, repeat publication unchanged |
| KE-10 | Invalid graph ports/output-field reads                           | Existing topology/output validation applies without bypass                                                                                           |
| KE-11 | Frozen-source compilation fixture                                | New definition and config use the normal immutable-source compiler path; no live-catalog lookup introduced inside compilation                        |
| KE-12 | Studio handoff, separate member acceptance                       | Enum dropdown/save/reopen/diagnostics match section 6; no duplicated list; all three node types remain visible when compatible                       |
| KE-13 | Runtime handoff, separate acceptance                             | Each key dispatched to the selected serial; unknown key rejected; old navigation nodes continue; app effect checked separately                       |

### Manual Backend checks after implementation

1. Start the configured Backend and publish the complete source catalog with the
   existing seed command. Use a development/test environment and its normal
   operator authorization; do not insert catalog rows by hand.
2. In Postman, use a Backend access token with the existing catalog permission.
   Call `GET /api/v1/node-catalog?runtimeVersion=0.1.1`. Find one Key Event node,
   inspect its complete enum, and confirm both existing navigation nodes remain.
3. Repeat with runtimeVersion 0.1.0: Key Event is absent while Back/Home remain.
   Test ETags within the same version-filtered request as section 5 describes.
4. Build a complete `Start -> Key Event -> End` graph with normal valid edges.
   Send `{ "editorGraph": ... }` to `POST /api/v1/workflow-validation` using the
   existing Backend authentication. Test the five constants, then each invalid
   variation in KE-04/05. Inspect the existing validation response, particularly
   the nodeId and `nodes[index].config.keyCode` diagnostic path.
5. Save that graph in an authorized Project Draft with the existing empty object
   input schema, then call `POST /api/v1/projects/{projectId}/draft/compile`.
   Inspect the emitted key/config, inputs, defaults and document minimum version.
   Repeat with existing Press Back and Press Home graphs and compare their output.
6. Re-run catalog publication without source changes: no duplicate node or
   changed hash should appear. Existing navigation definitions must stay ACTIVE.

**Backend completion:** code/tests pass, catalog publication/filtering/hashing
and compiler projections are verified, and the Studio developer can implement
the UI from this contract. Record actual publication/test evidence then update
the feature status. Studio and Runtime readiness remain separate until those
owners verify KE-12/13. No new IME or automatic submission capability is implied.

## 9. Implementation verification — 2026-11-29

Production changes are confined to the existing node-catalog constants and
Android definition array. The new node publishes the exact five-value enum,
required static key selection, empty input/output schemas, existing device-control
capability and minimum Runtime version 0.1.1. Shared validators, compilers,
controllers, repositories and publication behavior were reused without adding
production branches, modules or dependencies.

The existing Press Back/Home definitions and their deterministic content hashes
are unchanged. Focused tests cover allowed/rejected values, diagnostic paths,
unsupported bindings/output reads, compilation/defaults/error routing, frozen
submission-source compilation, Runtime-version filtering, catalog hashes and
stable repeated publisher payloads. Existing controller/ETag tests also pass.

One clarification from source inspection: ordinary unsupported bindings report
`NODE_VALUE_BINDING_INVALID`, not the targeting-specific `NODE_BINDINGS_INVALID`.
The feature uses the existing diagnostic instead of changing unrelated APIs.

| Check                                                                | Recorded result                                                                                                                             |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Catalog, workflow validation/compiler and submission scanner suites  | 13 files, 198 tests passed                                                                                                                  |
| Configured Backend regression suites excluding real PostgreSQL tests | 29 files passed; 305 tests passed, 1 conditional fixture-generation test skipped                                                            |
| `npm run build`                                                      | Passed                                                                                                                                      |
| `npm run lint`                                                       | Passed with existing warnings outside the edited files                                                                                      |
| Type-aware lint on all seven edited TypeScript files                 | Passed without warnings                                                                                                                     |
| `tsc --noEmit --incremental false`                                   | Blocked by existing TS2307 in unchanged test/app.e2e-spec.ts:4, importing supertest/types; no remaining errors reported in the edited files |
| Prettier on edited TypeScript files; git diff --check                | Passed                                                                                                                                      |

The controller tests required permission to open local test sockets; the initial
restricted invocation could not bind them. The successful rerun includes those
tests. The first automatic permission review timed out; its retry completed.
No live PostgreSQL test suite, database seed, migration, catalog publication,
Studio change or Runtime/Android command was performed.

The Backend code can now be reviewed/committed independently. An operator still
needs to publish the catalog in the intended environment and perform the manual
read/cache checks in section 8. Catalog visibility is not proof of Runtime handler
availability: Studio/Runtime acceptance KE-12/13 remains with those platform owners.
