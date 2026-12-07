# Android Key Event — Studio Implementation Spec

## Overview

Let a publisher add **Key Event** to a workflow and choose Enter, Search, Tab,
Back or Home. Studio saves that choice; Runtime sends the corresponding Android
key event to each selected device. This is useful after Input Text when an app
accepts Enter or Search to start a search.

The current Studio already renders catalog string enums, validates static config,
saves node edits atomically and calls Runtime for compilation/execution. Reuse
those paths. The implementation updates the two 0.1.0 version defaults, adds an
icon mapping and makes the key labels readable.

```mermaid
flowchart TD
    B[Backend publishes Key Event catalog definition] --> C[Studio loads catalog for 0.1.1]
    C --> P[Publisher adds Key Event and selects a key]
    P --> V{Required selection valid?}
    V -->|No| F[Show field error and prevent Save]
    V -->|Yes| S[Save config through existing node command]
    S --> R{Installed Runtime supports Key Event?}
    R -->|No| U[Show incompatibility and prevent execution]
    R -->|Yes| E[Existing compile and run APIs dispatch the key]
    E --> M[Existing monitoring reports command outcome]
    M --> A[Publisher checks actual app response]
```

**Status — 2026-11-29: Studio code implemented; checks and limitations recorded
in section 11.** Backend and Runtime code are implemented. Backend catalog
publication and real-device acceptance remain separate checks. This document specifies Studio work only;
it does not enable loops, add IME editor actions or change the Launcher.

Contract sources:

- [Backend definition and publication contract](../a2matex-backend/studio_project_workflow/android_key_event.md).
- [Runtime implementation and verification](../a2matex-runtime/f_device_commands/key_event_node.md).
- [Studio Runtime integration](../a2matex-runtime/integration/studio.md).

## 1. Current checkout and the smallest change

Inspected Studio checkout: `a2matex-ide`, commit `add01a9`. These are source
findings, not evidence that the feature has been exercised through the UI.

| Existing behavior                                                               | Source                                                                                                                                                                    | Decision                                                                                       |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Catalog load and Refresh both pass a shared default version                     | `src/presentation/pages/MainWorkflowPage.tsx`                                                                                                                             | Keep this flow; change its shared default from 0.1.0 to 0.1.1.                                 |
| Catalog cache identity includes server, account and Runtime version             | `src/application/node-catalog/node-catalog.ts`; `electron/main/adapters/catalog/file-node-catalog-cache.ts`                                                               | Reuse it. The new version uses its own scope; no cache format migration or deletion is needed. |
| Remote parser accepts schema enums and empty editor hints                       | `electron/main/api/node-catalog.api.ts`                                                                                                                                   | No parser extension is needed.                                                                 |
| Adapter preserves config schema, handler and minimum version                    | `src/application/node-catalog/to-workflow-node-catalog.ts`                                                                                                                | Add only the Key Event icon mapping.                                                           |
| Generic editor renders a string enum as a select                                | `src/presentation/features/workflow-editor/SchemaValueField.tsx`                                                                                                          | Reuse the control; make Android key labels readable without changing option values.            |
| Draft validation, atomic Save and local persistence already exist               | `src/domain/workflow/node-configuration-draft.ts`; `src/domain/workflow/workflow-commands.ts`; `src/presentation/features/workflow-editor/NodeConfigurationInspector.tsx` | Exercise them with the new definition; add no node-specific command or repository.             |
| Runtime source is built for Linux and Windows, but explicitly stamped 0.1.0     | `scripts/build-runtime.mjs`                                                                                                                                               | Change the script's default to 0.1.1; retain the existing explicit version override.           |
| Local validation/compilation checks supported node types before calling Runtime | `electron/main/runtime/create-runtime-services.ts`                                                                                                                        | Reuse the existing incompatibility path and Runtime's authoritative IR admission.              |

Do not create a dedicated Key Event panel. Copying the Backend enum into a local
node definition would create another source of truth. A larger redesign to bind
catalog loading to every Runtime status transition is also unnecessary for this
additive feature: use the current release's catalog version and keep actual
Runtime compatibility checks in the existing execution path.

The existing dirty `package-lock.json` is unrelated. Preserve it; this feature
requires no dependency or lockfile change.

## 2. Catalog contract

Studio continues to use the Backend access token through the existing Electron
main-process catalog client:

```http
GET /api/v1/node-catalog?runtimeVersion=0.1.1
Authorization: Bearer <backend-access-token>
If-None-Match: "<same-scope-catalog-hash>"
```

The response remains the existing `{ data: { catalogHash, nodes }, statusCode }`
envelope. The relevant node has this contract:

| Field                          | Value                                                                |
| ------------------------------ | -------------------------------------------------------------------- |
| `type` / `runtimeHandler`      | `android.key_event`                                                  |
| `name` / `category`            | `Key Event` / `ANDROID`                                              |
| `minimumRuntimeVersion`        | `0.1.1`                                                              |
| `defaultTimeoutMs`             | `30000`                                                              |
| `configSchema`                 | Required string `keyCode`, enum below, `additionalProperties: false` |
| `inputSchema` / `outputSchema` | Empty object schemas, `additionalProperties: false`                  |
| `outputPorts.ports`            | `success`, `error`                                                   |
| `editorHints`                  | `{}`; no targeting metadata                                          |
| Capability                     | Existing `android.device.control`                                    |

Render options in the returned enum order. The current Backend definition returns:

| Display label | Persisted option value | Meaning                                                          |
| ------------- | ---------------------- | ---------------------------------------------------------------- |
| Enter         | `KEYCODE_ENTER`        | Inject Enter; the focused app decides submission versus newline. |
| Search        | `KEYCODE_SEARCH`       | Inject the Android Search key; apps may ignore it.               |
| Tab           | `KEYCODE_TAB`          | Inject Tab; focus behavior depends on the app.                   |
| Back          | `KEYCODE_BACK`         | Inject Back. Existing Press Back remains available.              |
| Home          | `KEYCODE_HOME`         | Inject Home. Existing Press Home remains available.              |

This table documents the contract; it is not a second application allowlist.
Options must come from `configSchema.properties.keyCode.enum`. Do not add Power,
numeric codes, free text, command arguments or a binding-source selector.

Preserve existing authenticated refresh, ETag/304 and offline-cache behavior.
Never fall back from the 0.1.1 cache scope to a 0.1.0 or another account's scope.
A valid catalog without Key Event must remain valid: do not synthesize a local
entry. Check publication and version filtering when the node is absent.

## 3. Publisher experience

### 3.1 Add and configure

1. Show Key Event in the Android palette, searchable by its existing name/type.
2. Map `android.key_event` to the existing `keyboard` icon. Reuse `NodeIcon`;
   no new icon dependency or rendering branch is needed.
3. On a newly added node, show **Key Code** with the existing **Select…** blank
   option. There is no schema default and no automatic Enter selection.
4. Render one static enum control through the ordinary-node editor path.
   Show no target mode, coordinates, resource selector or input-binding fields.
5. Use the existing help description, which explains that Enter may insert a
   newline and Search depends on app support.
6. Keep existing timeout, retry and error-policy controls. Do not introduce an
   extra automatic retry or delay for this node.

For labels, extend the existing `SchemaValueField` enum-label formatter to remove
the leading `KEYCODE_` presentation prefix before its current casing/spacing
formatting. Keep all non-key enum labels unchanged. The `<option value>` and
change callback must still carry the original enum string. There is no need for
a hardcoded five-item label map or a new editor-hints field.

### 3.2 Save, cancel and reopen

Selection changes stay in the existing configuration draft. Save is blocked when
the selection is missing, unsupported, non-string, or the draft is stale.
Use the current `config` field diagnostics and atomic
`node.commitConfiguration` command. No database call is made by the select.

One Save commits one semantic edit and uses existing undo/redo, derived-state
invalidation and autosave. Cancel/discard retains the last committed selection.
Reopening and duplication preserve the exact selected string without sharing
mutable instance state.

A saved obsolete value must remain available in the underlying graph/draft for
correction. The current select may display its blank choice when the value is
not among the options; show the existing invalid-value diagnostic and prevent
Save. Never silently replace the value with Enter or delete the node.

### 3.3 Connections and outputs

Reuse the existing success/error routing and error-policy presentation. This
feature does not redesign physical handles or branch selection. With `STOP`,
normal flow uses `success`; `ERROR_BRANCH` follows the existing error-edge rules.

The node has no data output fields. It must not appear as a selectable data-field
source merely because it has a control-flow success port. Preserve both existing
Press Back and Press Home types; do not convert instances to Key Event.

## 4. Data boundaries

### 4.1 Local Studio node

The existing local `WorkflowNode` has Studio-owned fields such as version and an
instance `inputSchema`. Keep that local schema unchanged. For Key Event, clone
the definition's empty input schema using the ordinary node factory. Do not copy
the config enum into `bindings` or store the catalog definition in the node.

### 4.2 Runtime/Cloud Editor Graph

Continue to use `toRuntimeEditorGraph` at the external boundary. Unlike the local
Studio record, the current serializer omits per-node `inputSchema` and local
version. A serialized Key Event node is:

```json
{
  "id": "a31227f8-f4a8-49bc-afb0-eaf013375fe9",
  "type": "android.key_event",
  "config": { "keyCode": "KEYCODE_ENTER" },
  "bindings": {},
  "errorPolicy": "STOP",
  "editor": { "x": 600, "y": 200 }
}
```

The example is one node, not a complete graph. Connect it between existing
Start/End or action nodes using valid unique node/edge IDs and `success` edges.
The workflow-level input schema does not gain a key selection: the publisher
configures this static action, not the customer.

### 4.3 Compilation and execution

Use the existing Studio Runtime integration without a new route:

| Operation            | Existing Runtime route                                | Key Event requirement                                                                                   |
| -------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Runtime capabilities | `GET /api/v1/runtime-info`                            | Actual supporting Runtime reports version at least 0.1.1 and the `android.key_event` type/handler pair. |
| Editor validation    | `POST /api/v1/workflow-validation`                    | Config is validated against the installed node contract.                                                |
| Compilation          | `POST /api/v1/workflow-compilation`                   | Pass the committed Editor Graph and workflow-level input schema.                                        |
| Test Run             | `POST /api/v1/runs`                                   | Submit the returned IR through the existing run coordinator, with the selected devices/inputs.          |
| Monitoring           | Existing run snapshots, attempts and `/api/v1/events` | Reuse current observer/reconnect/control behavior.                                                      |

Backend catalog requests use the Backend token. Local requests use the
Runtime-generated session token managed by Electron; do not mix the credentials
or expose either to the node config.

The compiled node must preserve `config.keyCode`, have `inputs: {}` and handler
`android.key_event`. The IR's derived minimum Runtime version is at least 0.1.1;
other nodes may require a higher version. Studio must not hand-build or patch IR
to evade version/admission checks.

Command success means Android accepted the dispatched command under the existing
Runtime contract. It does not prove the app submitted a form, changed focus or
loaded results. Do not display a new “search succeeded” message from this node's
empty output.

## 5. Runtime packaging and compatibility

Update `DEFAULT_NODE_CATALOG_RUNTIME_VERSION` to `0.1.1`; its existing callers
then use the new catalog scope. This is the release's authoring catalog version,
not a claim about whichever executable is running on the machine.

Update `scripts/build-runtime.mjs`'s default to `0.1.1`. It currently overrides
the Runtime Go default through linker flags, so updating the Go repo alone is
insufficient. Keep `A2MATEX_RUNTIME_VERSION` override semantics. Build from the
actual Runtime source containing the handler; stamping an older binary/source
with 0.1.1 does not add support.

Run the existing `npm run build:runtime` release preparation for Linux x64 and
Windows x64. Verify the packaged/executed Runtime's runtime-info rather than
relying on a filename. Studio's own package version may remain unchanged; it is
not the Runtime capability version. Do not edit generated binaries during the
spec-writing step or add them to this feature's source diff.

An older or overridden Runtime remains subject to existing compatibility errors.
The palette may show a node from the 0.1.1 catalog while the actual installed
Runtime cannot execute it. Preserve the existing visible incompatibility path;
do not downgrade the graph, swap in Back/Home, or dispatch directly from Studio.
Retain all existing owner-managed startup/shutdown and per-request readiness
behavior.

## 6. Ordered implementation tasks

| Order | File in `a2matex-ide`                                            | Change and review boundary                                                                                               |
| ----- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 1     | `src/domain/node-catalog/node-catalog.ts`                        | Change only the default catalog Runtime version to 0.1.1.                                                                |
| 2     | `scripts/build-runtime.mjs`                                      | Change only the default bundled Runtime version to 0.1.1; retain explicit overrides and both build targets.              |
| 3     | `src/application/node-catalog/to-workflow-node-catalog.ts`       | Add `android.key_event: keyboard` to the existing icon map. Preserve generic enum/config normalization.                  |
| 4     | `src/presentation/features/workflow-editor/SchemaValueField.tsx` | Strip the Android key presentation prefix in the existing label formatter; preserve actual values and other enum labels. |
| 5     | Existing editor, serializer, cache and Runtime integration paths | Verify the cases below. Edit these paths only if a reproducible feature defect requires it; explain any expanded diff.   |
| 6     | This spec                                                        | Record actual files/checks, publication state and platform/device limitations after implementation.                      |

Expected production diff: **four existing files**, plus approved tests and the
status update. No new module, node-definition registry, IPC channel, API,
repository, dependency, migration or general Runtime version-management system.
If inspection during implementation changes this estimate, explain the concrete
reason before expanding the work.

## 7. Failure, security and efficiency

| Situation                                  | Required result                                                                        |
| ------------------------------------------ | -------------------------------------------------------------------------------------- |
| Catalog not published or filtered by 0.1.0 | Node absent; use publication/version checks. Do not manufacture it locally.            |
| Refresh fails or returns malformed data    | Existing safe error/same-scope cache fallback; no partial catalog installation.        |
| Missing/invalid key config                 | Existing field diagnostic; Save/run validation fails; no default substitution.         |
| Runtime lacks the handler                  | Existing incompatibility error; no key dispatch.                                       |
| ADB/device error or command timeout        | Existing attempt error and workflow error policy; no Studio fallback command.          |
| Command succeeds but app ignores it        | Show command outcome honestly; publisher changes the key or uses a Tap on Submit.      |
| Cancel, Pause or Runtime shutdown          | Existing lifecycle owns the request/run; this node adds no timer, process or observer. |

Only catalog strings and the selected static value travel through the existing
schema/config pipeline. Never accept raw shell fragments, arbitrary numeric
keycodes or command flags. Studio continues to send HTTP requests, not direct
ADB commands. Do not log auth tokens, input text, full workflow payloads or
device UI contents to diagnose this feature.

The dropdown is local state until Save. There is no request per key selection,
no new autosave path, no additional SQLite query per node and no new background
poller. Existing debounced validation and catalog in-flight coalescing remain.

## 8. Verification plan and test approval

The Studio implementation was approved with **existing tests only**. No new
test cases, test files or repository test-harness repairs were added. Obtain new
approval before extending the test scope described below.

Recommended focused cases after approval: catalog enum normalization; static
required selection/Save/Cancel; exact serialization; non-key enum-label
regression; preservation of Back/Home. Reuse existing infrastructure rather than
creating a second feature framework or a full application harness.

This checkout's `vitest.config.ts` references `tests/setup.ts`, but that file was
absent at inspection; only `tests/unit/workflow-inputs.test.ts` was found under
`tests`. Check the actual checkout before running tests. Report missing harness
files as a verification limitation, and obtain agreement before unrelated test
infrastructure repairs. Do not claim a passing suite merely from source review.

Run applicable existing commands after code implementation:

```bash
npm run typecheck
npm run lint
npm run build:desktop
npm test
git diff --check
```

Use targeted formatting for touched files. Run `npm run build:runtime` when
verifying the bundled Runtime; it invokes Go and creates build artifacts. Record
which host was exercised. A Windows cross-build is not native Windows UI/ADB
acceptance.

## 9. Manual acceptance: prepare, execute, observe

### 9.1 Preparation

1. Backend operator publishes the implemented catalog in the intended
   environment using its existing `npm run seed:node-catalog` command. This is
   an explicit operator operation, not something Studio runs automatically.
2. Confirm authenticated catalog reads for 0.1.1 include Key Event and both old
   navigation nodes. Confirm 0.1.0 omits Key Event.
3. Build the current supporting Runtime and Studio. Launch Studio normally and
   sign in. Refresh its catalog through the existing UI.
4. Start/connect an Android emulator/device using the existing setup guide;
   refresh devices in Studio. Use an installed app with an editable field. For
   Enter submission acceptance, choose a form already known to submit on Enter.

### 9.2 Author and inspect

1. Add Key Event from Android. Confirm a keyboard icon and blank Key Code select.
2. Attempt to save without a selection: Save is prevented and `keyCode` is
   identified as required. Confirm there are no targeting/input-binding fields.
3. Select Enter. Save, reopen, then duplicate the node. Both instances retain
   `KEYCODE_ENTER`; changing one leaves the other unchanged.
4. Change to Search and cancel/discard. Reopen: Enter is still committed.
5. Build a valid graph such as:

   `Start -> Tap search field -> Input Text -> Key Event -> Delay -> End`

   Configure Tap/Text/Delay through their existing editors. Use existing valid
   success edges and device inputs; no loop or new observation node is required.

6. Inspect exported/external graph data: config contains the raw selected key,
   bindings are empty and no enum/schema/credentials were added to the payload.

### 9.3 Run and compare

1. Compile through the existing Test Run flow. Inspect the returned IR: exact
   handler/config, empty inputs and minimum Runtime version at least 0.1.1.
2. Run on one selected device. Observe the normal attempt outcome and the app.
   Enter submits only where the chosen app supports that behavior.
3. Repeat with Search, Tab, Back and Home in appropriate app/device contexts.
   Each key dispatches once per attempt; app behavior is recorded separately.
4. Run a multiline-input case: Enter may add a newline. The Runtime can still
   report command success. Use Tap on the visible Submit button for submission.
5. Close/reopen the project and, where configured, Sync/reopen the cloud draft.
   The exact static selection survives; no customer input field is introduced.
6. Verify Press Back/Home still appear and existing saved nodes execute without
   conversion. Repeat supported-host acceptance on Linux and Windows before
   claiming both platforms verified.

### 9.4 Acceptance matrix

| ID    | Check                                   | Passing result                                                                                                              |
| ----- | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| SK-01 | Published catalog and new version scope | Key Event visible at 0.1.1; previous navigation nodes retained; no old-scope cache reuse.                                   |
| SK-02 | Editor initialization                   | Required blank enum select; no automatic Enter, targeting controls or data inputs.                                          |
| SK-03 | Option labels and values                | Five readable labels in catalog order; persisted values remain exact `KEYCODE_*` strings. Other enum labels are unchanged.  |
| SK-04 | Draft lifecycle                         | Missing/unsupported key blocked; Save commits atomically; Cancel and stale-edit guards preserve committed data.             |
| SK-05 | Persistence and duplication             | Reopen, duplicate, undo/redo, local save and Cloud round trips preserve independent selections through existing paths.      |
| SK-06 | External graph/IR                       | Static config, empty bindings/IR inputs, exact handler and derived minimum version; no local-only schema leak.              |
| SK-07 | Old or unsupported Runtime              | Visible incompatibility; no dispatch and no graph downgrade.                                                                |
| SK-08 | Device execution                        | Each selected key reaches the selected device through Runtime; command outcome and actual app behavior assessed separately. |
| SK-09 | Existing navigation                     | Press Back/Home remain available and existing instances are unchanged.                                                      |
| SK-10 | Invalid/unavailable states              | Malformed catalog, obsolete selection and device failure follow existing safe diagnostics/error policies.                   |
| SK-11 | Scope and overhead                      | No new API/dependency/migration/per-selection request; unrelated lockfile changes preserved.                                |
| SK-12 | Supported hosts                         | Linux and Windows Runtime build paths covered; actual host/device checks recorded rather than inferred from cross-build.    |

## 10. Completion and deferred work

Mark Studio implementation complete only after recording the four-file change,
applicable automated results and which manual acceptance cases actually ran.
Keep external publication, native-host and real-app gaps explicit. A specified
feature is not an integrated feature merely because the generic editor can render
its schema.

Deferred: direct IME actions, arbitrary keycodes, long/repeated key presses,
automatic submission detection, resource-ID query/wait nodes, loops, publisher
messages and a general runtime-update/version-management redesign. These are
independent features and are not prerequisites for this Key Event integration.

## 11. Implementation verification — 2026-11-29

All four production changes in section 6 are implemented. The enum still comes
from the catalog, the Key Code selection remains a static config value, and
the current configuration panel, Save/Cancel, persistence, serialization and
Runtime communication paths are reused. Press Back/Home mappings are unchanged.
No new dependencies, endpoints or migrations were introduced.

| Check                                           | Recorded result                                                                                                                                                                                                                                                 |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `npm run typecheck`                             | Passed.                                                                                                                                                                                                                                                         |
| `npm run lint`                                  | Passed.                                                                                                                                                                                                                                                         |
| `npm run build:desktop`                         | Passed, including Electron compilation. Vite reported its existing large-chunk advisory.                                                                                                                                                                        |
| `npm run build:runtime`                         | Passed for Linux amd64 and Windows amd64 with CGO disabled. Generated binaries were restored afterward to keep the source change reviewable; rebuild them for local use/distribution.                                                                           |
| Normal `npm test`                               | Blocked before test collection by the pre-existing missing `tests/setup.ts`.                                                                                                                                                                                    |
| Existing tests with a temporary configuration   | The existing `workflow-inputs.test.ts` passed all five tests, using the same aliases/environment and no setup file. This is a regression check, not new Key Event coverage. The temporary config lives outside the repo.                                        |
| Existing Key Code control in a headless browser | Rendered with Studio's built CSS and options read from Backend constants. Confirmed blank initial selection, readable labels and exact `KEYCODE_SEARCH` option value after selection. This checks the control in isolation, not the complete Electron workflow. |
| Touched-file formatting and `git diff --check`  | Passed.                                                                                                                                                                                                                                                         |

The full signed-in palette/configuration/Save/compile/run flow, native Windows
behavior, cloud round trips and real Android app responses were not exercised
in this implementation session. These remain manual acceptance items; no live
catalog publication, account access or Android command was performed.
The pre-existing dirty Studio `package-lock.json` was preserved.
