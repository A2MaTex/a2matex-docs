# T14 — Studio post-delay authoring and persistence

## Overview

T14 lets a publisher configure the time to wait after a node succeeds, without
placing a separate Delay node after every action. Studio provides one common
**Delay after success** field, saves it with the node and sends it unchanged to
the Backend and Runtime. The Runtime owns the actual wait.

[T12](t12_backend_post_delay.md) already implements the Backend contract;
[T13](t13_runtime_post_delay.md) implements Runtime execution and continuation.
Before T14, Studio lacked the field in its node model, strict document schema,
configuration form and explicit Runtime serializer. Adding only the form would
therefore lose the value during saving or compilation.

```mermaid
flowchart TD
    P[Publisher edits Delay after success] --> D[Studio configuration draft]
    D --> V{Valid and current revision?}
    V -->|No| E[Show field or revision error; keep draft]
    D -->|Discard| U[Keep saved node unchanged]
    V -->|Save| C[Existing atomic configuration command]
    C --> S[Local document and existing Cloud save]
    S --> R[Shared Editor Graph serializer]
    R --> A[Existing validation and compilation APIs]
    A --> T[Runtime 0.3.0 commits successful attempt]
    T --> W[Runtime waits before successor; controls remain available]
    W -->|Cancel or owner exit| X[Existing stop and cleanup]
    W -->|Deadline reached| N[Next node]
    P -.-> F[Deferred: bulk editing and delay countdown]
```

**Status:** implemented and focused automated acceptance verified on 2026-12-03;
interactive GUI/device, Cloud service round-trip and native Windows acceptance
remain pending. See section 11 for evidence.
**Owner:** Studio developer. **Target Runtime:** **0.3.0**, unchanged through T24.

## 1. Scope and ownership

| Platform          | Responsibility                                                                                                                                  |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Studio, this task | Common field, draft validation, Save/Discard, document persistence, serialization, compatible build defaults and focused acceptance             |
| Backend, T12      | Authoritative source validation, compilation, frozen revision support and derived Runtime minimum                                               |
| Runtime, T13      | Successful-attempt commit, device-owned wait deadline, Pause/Resume/Cancel and Product authorization behavior                                   |
| Launcher          | No new endpoint, request field or form control required for this authoring task; executes the compiled policy through the existing product flow |

Do not add a node definition, input binding, targeting mode, endpoint, dependency,
database column/migration or workflow schema version. Keep existing `flow.delay`
available. Do not implement Android element queries, publisher log messages,
Wait Variable or the deferred Product reauthorization flow here.

## 2. Exact node contract

`postDelayMs` is an optional common property directly on a workflow node:

```json
{
  "id": "tap-submit",
  "type": "android.tap",
  "config": { "targetMode": "ABSOLUTE_PIXELS" },
  "bindings": {
    "x": { "kind": "LITERAL", "value": 410 },
    "y": { "kind": "LITERAL", "value": 450 }
  },
  "postDelayMs": 1000,
  "errorPolicy": "STOP",
  "editor": { "x": 200, "y": 0 }
}
```

This is a node fragment, not a complete compilation or run request.

| Property                | Required behavior                                                                                               |
| ----------------------- | --------------------------------------------------------------------------------------------------------------- |
| Type                    | Finite integer number, `0..300000` milliseconds inclusive                                                       |
| Missing                 | Effective zero; display `0` in the form without modifying the document                                          |
| Explicit zero on import | Accepted; no pacing and no new feature minimum                                                                  |
| Positive                | Persist and serialize exactly, including `1` and `300000`                                                       |
| Invalid source          | Reject null, strings, booleans, fractions, negative/oversized values and non-finite internal values             |
| Placement               | Sibling of `timeoutMs`, `retryPolicy` and `errorPolicy`; never inside config, bindings or editor                |
| Versions                | Editor Graph schema 1 and Runtime IR format 1 stay unchanged                                                    |
| Feature minimum         | Positive policy requires Runtime at least 0.3.0; Backend/Runtime derive this, including a positive field on End |

Use an exported named maximum in the existing workflow model/contract layer,
for example `MAX_NODE_POST_DELAY_MS` beside the common node model. Reuse it in
document schema, draft/command validation and UI attributes. Avoid a new service
or general policy framework for this field.

JSON numbers `1000.0` and `1e3` decode to the valid integer 1000. JSON string
`"1000"` is invalid. Runtime and Backend remain authoritative for incoming API
payloads; local Studio validation must agree with their accepted numeric range.

### Zero normalization

- Newly added nodes keep the property absent; showing the field does not create it.
- Opening, closing or discarding a form does not dirty the workflow or backfill zero.
- Saving a positive value includes the property in the configuration command.
- Saving zero, including clearing the input, removes an old positive property.
- The shared Editor Graph serializer omits missing/zero and includes positive values.
- Existing persisted explicit zero may remain until that node is saved. No global
  document rewrite or migration is needed.

Do not implement the reset with a truthy merge that leaves the previous positive
value on the node. The command must explicitly remove/clear that property.

## 3. Settings UI

Reuse `NodeConfigurationInspector` and its existing **Behavior and execution**
section. Put this common field after On error and before the collapsed
**Execution overrides**, so publishers can find routine UI pacing easily.

```text
Behavior and execution
  On error                 [Stop workflow] [Use error branch]

  Delay after success      [ 1000 ] ms
  Wait before the next step. 0 means no delay.

  Execution overrides      Optional v
```

Use the current label, input, helper/error, focus and disabled styles. Provide an
associated accessible label and visible `ms` unit. Use a numeric control with
minimum 0, maximum the shared limit and step 1; browser constraints supplement
domain validation and cannot replace it. Do not add a binding picker: this policy
is a publisher-configured number, not an evaluated input.

The input may be temporarily empty while typing; clearing then saving means zero.
Invalid intermediate text must not become a silent zero or a clamped value.
Use component-local input state if needed to retain an invalid numeric edit;
do not write strings or NaN into the workflow document. An out-of-range or
fractional edit shows **Enter a whole number from 0 to 300000 ms.** and disables
Save through the existing draft issue path.

Keep the field available consistently for common node settings. Add these
contextual helper details where applicable:

| Node                                 | Helper/meaning                                         |
| ------------------------------------ | ------------------------------------------------------ |
| Ordinary action, Start, Set Variable | Wait after success before the next step                |
| Delay                                | This wait is added after the Delay node's own duration |
| Switch                               | Wait before following the selected branch              |
| End                                  | End has no next step, so this delay has no effect      |

End remains editable for contract consistency; do not silently strip an imported
positive value just because the inspector opens. Explain its lack of effect.
Do not add a waiting state, per-node countdown, canvas badge or execution overlay
redesign. Existing status follows actual Runtime attempts/events.

## 4. Draft, Save and command behavior

Extend `NodeConfigurationDraft`, draft creation, validation and
`configurationCommitPayload`. Preserve absent-versus-zero normalization at the
commit boundary; the visible default is not a schema default that rewrites old
documents.

Use the existing `node.commitConfiguration` command and its `baseRevision`
check. Add the optional property to its payload and validate it again in the
command handler: programmatic callers must not bypass the form's range checks.
Do not partially apply a configuration when the new value is invalid or the
draft is stale.

Save remains one existing undoable configuration operation. Discard restores
the committed configuration. Undo/Redo restores the previous positive value or
its absence. Do not turn each keystroke into a saved command.

Changing only the delay must preserve config, input bindings, editor metadata,
timeout, retry policy, error policy, node IDs and edges. Existing port filtering
must not remove valid Switch branches or error edges because the delay changed.
Do not mutate cached catalog definitions/input maps while processing this field;
each node's edits remain independent, including multiple Switch nodes.

## 5. Persistence and transport

Extend the optional field in `WorkflowNode` and the strict `workflowNodeSchema`.
The existing JSON document encode/decode path then carries it through local
SQLite storage without schema changes. Verify project/import/Cloud decoding
uses that node schema rather than silently discarding unknown fields.

Preserve positive values through local Save/reopen, Cloud draft upload/download,
existing export/import and duplicate/copy operations supported by the current
editor. The existing `node.duplicate` clone should carry it without bespoke copy
logic; do not add a new clipboard feature. Independent copies must not share
mutable configuration objects.

Update `toRuntimeEditorGraph` explicitly: its node allowlist currently copies
timeout/retry but would drop this new property. Both local Runtime requests and
`createCloudDraftPayload` must continue using that shared serializer. Do not
create a second serialization path or locally compile Runtime IR.

Existing API shapes remain:

| Operation                           | Relevant payload                                              |
| ----------------------------------- | ------------------------------------------------------------- |
| `POST /api/v1/workflow-validation`  | Existing `editorGraph`, whose nodes may contain `postDelayMs` |
| `POST /api/v1/workflow-compilation` | Existing `editorGraph` and `inputSchema`                      |
| Cloud project save                  | Existing payload with the same serialized Editor Graph        |
| `POST /api/v1/runs`                 | Existing compiled `runtimeIr`; no parallel delay parameter    |

Never work around an older server by dropping a positive policy or making Studio
sleep between requests. Surface the existing validation/compatibility error and
keep the saved graph available for correction or a compatible Runtime.

## 6. Runtime version and integration

Change Studio's default catalog Runtime target and Runtime build-script default
from 0.2.0 to **0.3.0**. Keep the existing explicit build-version override;
Studio's own package version is independent and need not change.

Build from a Runtime checkout containing T13. A version string alone does not
prove pacing support: acceptance must compile a positive delay and observe the
Runtime behavior. Keep loop-only workflows' authoritative minimum at 0.2.0 where
appropriate; do not force every workflow IR minimum to the application version.

Use existing managed startup, real readiness checks, local authentication,
relaunch and owner shutdown. Do not add another Runtime process, connection
file, token store or client timer. Check the actual `/runtime-info` version of
the managed process rather than relying on an old UI-ready flag.

The existing build script produces the Linux and Windows resource binaries.
Record which artifact was built and tested; a Windows cross-build is not native
Windows GUI acceptance. This task does not change ADB path resolution, packaging
layout, resource download policy or auto-update behavior.

## 7. Implementation map and sequence

Paths below are relative to `a2matex-ide/`.

| Order | Existing source                                                                                      | Change                                                                                  |
| ----- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| 1     | `src/domain/project/project.ts`                                                                      | Optional node field and shared limit in the existing contract layer                     |
| 1     | `src/domain/project/workflow-document-schema.ts`                                                     | Optional strict numeric field; no coercion/default insertion                            |
| 2     | `src/domain/workflow/node-configuration-draft.ts`                                                    | Draft creation, execution issues and normalized commit payload                          |
| 2     | `src/domain/workflow/workflow-command.types.ts`                                                      | Existing configuration payload field                                                    |
| 2     | `src/domain/workflow/workflow-commands.ts`                                                           | Guard, set/remove and existing undo/duplicate behavior                                  |
| 3     | `src/presentation/features/workflow-editor/NodeConfigurationInspector.tsx`                           | Common visible field, helper/error and Save/Discard integration                         |
| 4     | `src/application/runtime/to-runtime-editor-graph.ts`                                                 | Positive-value serialization; omit zero                                                 |
| 4     | `src/domain/project/workflow-persistence.ts` and `src/application/project/cloud-project-document.ts` | Verify existing schema/serializer reuse; edit only if a real field-dropping path exists |
| 5     | `src/domain/node-catalog/node-catalog.ts` and `scripts/build-runtime.mjs`                            | 0.3.0 defaults                                                                          |
| 6     | Existing unit tests and managed Runtime smoke path                                                   | Focused acceptance and actual artifact/version evidence                                 |

Do not add files merely to mirror each row. Prefer extending the existing
model/draft/command/serializer and test fixtures. No Backend or Runtime engine
changes are expected; report a discovered cross-platform defect before expanding
implementation scope.

## 8. Focused automated acceptance

Agree on added test scope before implementation. Reuse existing fixtures in
`tests/unit/workflow-loops.test.ts` and `tests/unit/workflow-inputs.test.ts` where
they exercise the relevant path. A small dedicated inspector test is appropriate
only if approved and needed; avoid a large test harness redesign.

| Group                | Required observations                                                                                                                                                                          |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Contract and draft   | Missing/0/1/300000 accepted; string/null/fraction/negative/300001 rejected; positive edit and reset-to-zero; field issue blocks commit                                                         |
| Command and document | Positive Save/reopen, zero removal, stale/invalid command leaves original intact, Discard and Undo/Redo, duplicate independence; changing delay preserves Switch rules/edges/bindings          |
| Serialization        | Local and Cloud output contain the same positive common property; zero omitted; existing no-field documents remain unchanged; no value leaks into config/bindings/editor                       |
| Form and integration | Visible default/unit/helper, invalid edit, Save/Discard, actual Runtime 0.3.0 compilation preserves positive value and raises the derived minimum; zero remains compatible with existing rules |

Prefer these four acceptance groups over repeating T13's runner, retry, timer,
Product authorization or shutdown race suites. Run the relevant Studio tests,
typecheck, lint and desktop build. Run `npm run build:runtime` and the existing
managed Runtime smoke when preparing the bundled artifact; report prerequisites
or environment failures separately from application failures.

## 9. Manual publisher acceptance

1. Launch Studio with the updated managed Runtime. Confirm actual Runtime version
   0.3.0 and device readiness using existing diagnostics; do not start a competing
   standalone Runtime against its store.
2. Open an existing workflow with no post-delay fields. Open and close a node
   inspector: it shows 0 ms and does not make the document dirty.
3. Create `Start → Tap A → Tap B → End` on a test screen. Configure valid points
   for the selected device. Set Tap A to 1000 ms and Tap B to 0 ms; keep retries
   disabled for this check.
4. Save, close and reopen the project. Tap A still shows 1000. Inspect the
   compilation response: Tap A has `postDelayMs: 1000` and the derived minimum
   is at least 0.3.0; zero is omitted from Tap B.
5. Run. Tap A succeeds once; Tap B begins at least 1000 ms after Tap A's committed
   completion, allowing normal scheduling overhead. Use attempt timestamps or
   existing monitoring, not only visual impression. The wait creates no extra
   Delay node, attempt or synthetic waiting event.
6. Set Tap A to 0, save and compile again: its property disappears. Enter -1,
   1.5 and 300001 separately: each shows the field error and cannot be saved.
   Discard leaves the previously saved node intact.
7. With a longer delay, Pause after the action succeeds and Resume after the
   deadline. The completed action is not repeated and the next node may proceed
   immediately. Cancel during the wait stops continuation. These confirm the
   existing T13 integration; do not require a Studio countdown.
8. Change only a Switch node's delay. Its comparison, branch connections and
   other nodes remain unchanged after Save/reopen and compilation. Confirm the
   same persisted field through the existing Cloud sync flow when available.

Optional no-device timing check: use the editable
[T13 compilation example](../../a2matex-runtime/examples/t13/compile-post-delay.json)
and its [usage guide](../../a2matex-runtime/examples/t13/README.md). It exercises
Delay nodes and pacing; it does not replace the Studio form/persistence check.

## 10. Efficiency, risks and completion

The field adds one scalar per configured node. Reuse current draft validation and
serialization passes; no polling, local pacing timers, extra SQLite writes per
keystroke, graph traversal or hierarchy captures are needed. Persistence stays
at the existing command/save boundary. No new telemetry or workflow/credential
logging is needed for this field.

The important integration risks are a strict schema rejecting the field, an
allowlist dropping it, a reset retaining an old positive value, form-only
validation being bypassed, or a stale bundled Runtime reporting readiness.
The acceptance groups above target these paths.

T13 records a pre-existing intermittent zero-delay protected-loop control race.
T14 does not fix it or turn its focused post-delay evidence into a claim that the
entire Product suite is clean. Preserve that limitation in delivery reporting.

**Complete when:** the authoring, persistence, local/Cloud serialization and
positive/zero behavior pass focused checks; a real compatible Runtime compiles
and executes the policy; edited files and build/test evidence are reported; and
pending GUI, Cloud or native Windows checks are explicitly identified.

Bulk apply, per-workflow default delay, bindable delay expressions, delay
countdowns, canvas decoration and additional monitoring states are deferred.
The field is per node and defaults to zero; do not introduce an implicit global
delay preference in this implementation.

## 11. Implementation and verification evidence

Implemented the common optional field and shared limit, strict schema, draft and
command guards, positive-value serialization and removal on zero. The inspector
shows **Delay after success** above Execution overrides, keeps invalid numeric
edits local, blocks Save, supports Discard and explains End/Delay/Switch behavior.
Existing persistence, Cloud payload and undo/duplicate paths carry the policy.

A focused regression exposed an existing shared-input-map mutation: Switch
validation/commit could add rule bindings to the cached catalog and contaminate
another node's draft. `bindingInputsFor` now returns a fresh input map for
non-targeted definitions. The acceptance check configures independent Switch
rules, verifies catalog immutability and checks delay-only preservation of edges
and bindings. No node definition or binding contract changed.

| Check                             | Result                                                                                                                                                                                                                                          |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `npm test -- --reporter=dot`      | All 19 tests across three files pass; includes bounded contract values, strict invalid types, command rejection, stale revision, reset, duplicate isolation, save/reopen, Undo/Redo, shared local/Cloud serialization and inspector interaction |
| `npm run typecheck`               | Passed                                                                                                                                                                                                                                          |
| `npm run lint`                    | Passed                                                                                                                                                                                                                                          |
| `npm run build:desktop`           | Passed; Vite reports its large-chunk advisory                                                                                                                                                                                                   |
| `npm run build:runtime`           | Linux amd64 and Windows amd64 resource binaries rebuilt at 0.3.0 from the sibling Runtime checkout containing T13                                                                                                                               |
| `npm run smoke:runtime`           | Actual Linux managed process reports 0.3.0; positive delay compiles with minimum 0.3.0; zero is omitted and does not retain that feature minimum; owner shutdown completes                                                                      |
| Formatting and `git diff --check` | Passed                                                                                                                                                                                                                                          |

The build used the installed `/snap/go/current/bin/go` directly and a writable
temporary `GOCACHE`, because the sandbox cannot use the Snap wrapper or write the
normal Go cache. The smoke ran with loopback permission after the sandbox denied
`listen`; the script creates temporary state/config/local-app-data directories
and cleans them after managed shutdown. No personal device command or live
application database operation was performed.

Focused tests extend `tests/unit/workflow-loops.test.ts` and add
`tests/component/node-post-delay.test.tsx`. `scripts/smoke-managed-runtime.mjs`
reuses the real manager/client with a small no-device compilation graph. It
checks compilation and normalization, not Android action timing. Actual wait and
control semantics remain T13's existing verified implementation.

**Remaining acceptance:** use section 9 for interactive Studio/device pacing and
real Cloud sync. Windows binary build succeeded, but native Windows managed/UI
behavior has not been run here. The pre-existing T13 protected-loop timing
regression remains outside this Studio change; no full Product-suite claim is
made.
