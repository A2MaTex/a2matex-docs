# T10 — Studio controlled-loop authoring and validation

## Overview

T10 lets a publisher draw, save and run a loop directly in Studio. Backend and
Runtime already accept Switch-controlled return edges. Studio previously
rejected every cycle when connecting nodes and in its local Problems validation.
T10 replaces those blanket rejections with the accepted graph policy and reuses the
existing Switch form, project persistence, compilation and Test Run controls.

The publisher connects a body back to Switch. A Flow/Global condition can end
the loop; a literal true condition repeats until existing controls or authorization
stop execution. This is ordinary graph routing, with no new Loop node, loop
counter or mandatory maximum duration/iterations.

```mermaid
flowchart TD
    P[Publisher configures existing Switch and body] --> C[Drag or reconnect return edge]
    C --> L{Local connection policy permits edge?}
    L -->|No| F[Show feedback and preserve original graph]
    L -->|Yes| S[Existing command, undo and save paths]
    S --> V[Local Problems and Runtime validation]
    V -->|Invalid or incomplete| E[Display actionable diagnostics]
    V -->|Valid| I[Compile original edges to Runtime IR]
    I --> R{Active Runtime supports compiled minimum?}
    R -->|Older build| U[Display compatibility error]
    R -->|0.2.0| T[Existing Test Run and Pause, Resume, Cancel]
    T -. Separate acceptance .-> A[Actual Android and overnight evidence]
```

**Status — 2026-11-30:** Studio implementation and automated acceptance are
complete. Domain/history/serialization checks, typecheck, targeted lint and the
desktop build pass. Bundled Linux/Windows Runtime binaries rebuild at **0.2.0**;
the managed Linux startup/runtime-info/shutdown check confirms that version.
GUI authoring and live execution acceptance remain pending. Runtime remains
**0.2.0 through T11**; Studio's own application version is independent and is
not bumped to match Runtime.

Contract sources: [T01](t01_contracts_and_acceptance.md),
[Backend T06](t06_backend_controlled_cycles.md),
[Runtime T07](t07_runtime_loop_validation.md),
[Runtime T08](t08_repeated_runtime_visits.md),
[T09 examples/acceptance](t09_loop_acceptance_and_api_demo.md), and the
[binding contract](../components/a2matex-runtime/contracts/workflow_bindings.md).
This contract replaces the old dedicated/capped Loop Controller proposal in
[Studio's loop notes](../components/a2matex-studio-v2/5_conditional_branch_and_loop.md#74-loop).

## 1. Deliverable and boundaries

| Surface                  | Required result                                                                                                  |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Drawing and reconnecting | Allow a return edge that satisfies controlled-cycle policy; retain all unrelated connection checks               |
| Problems                 | Valid controlled loops produce no unsupported-cycle issue; uncontrolled cycles remain actionable errors          |
| Switch configuration     | Existing ordered rules, binding sources, IS_TRUE and literal boolean support express finite/forever behavior     |
| Persistence              | Return edges, rule IDs, bindings, policies and metadata survive save/reopen, undo/redo and serialization         |
| Runtime integration      | Bundle/request catalog defaults for Runtime 0.2.0; actual readiness/version and compiled IR remain authoritative |
| Acceptance               | A publisher authors and tests the examples without manually repairing serialized JSON                            |

No new node/catalog definition, loop designer, hidden counter, iteration ceiling,
mandatory delay, new execution endpoint, IR version, database migration or
dependency is needed. Retain current project/draft schema versions and local
editor metadata. Do not edit Backend/Runtime engine code or add later post-delay,
selector, publisher-message or Wait Variable functionality.

Do not turn the two topology fixes into a general Studio validator rewrite.
Runtime remains authoritative for complete graph limits, node contracts,
first-use bindings and executable compatibility. Studio should give immediate
feedback without duplicating every Backend rule.

## 2. Inspected source map and smallest implementation

Paths are relative to `a2matex-ide/`. The observed-behavior column records the
pre-implementation baseline; the directions below are now applied. Existing
canvas, binding, persistence and monitoring paths were retained.

| Location                                                                                             | Observed behavior                                                                                                       | Implementation direction                                                                                                       |
| ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `src/domain/workflow/workflow-commands.ts`                                                           | `wouldCreateCycle` rejects any path back to source; `assertValidConnection` is shared by connect/addConnected/reconnect | Replace the blanket cycle check with candidate controlled-cycle policy; preserve existing duplicate/port checks                |
| `src/domain/workflow/workflow-validator.ts`                                                          | Recursive `cycleNodeIds` reports cycles and can mark upstream nodes too                                                 | Replace with deterministic iterative filtered-cycle diagnostics; retain independent property/edge/binding/permission findings  |
| `src/domain/workflow/workflow-command.error.ts`                                                      | Existing command errors include GRAPH_CYCLE and port/identity errors                                                    | Reuse current error shape and codes where appropriate; provide clear rule-specific messages rather than rename all diagnostics |
| `src/presentation/features/workflow-editor/WorkflowCanvas.tsx`                                       | Connection preview calls `assertValidConnection`; reconnect preview excludes the original edge                          | Reuse the same policy for preview/commit; preserve original edge on rejected reconnect                                         |
| `src/presentation/features/workflow-editor/react-flow-adapter.ts`                                    | Maps logical Switch rule ports and chooses connect versus reconnect                                                     | Preserve rule IDs/default ports and selected-edge behavior; no second canvas cycle implementation                              |
| `src/presentation/features/workflow-editor/NodeConfigurationInspector.tsx` and `node-definition.ts`  | Existing Switch rules, operator arity and binding controls are supported                                                | Reuse existing controls; ensure boolean literal/Flow-condition setup is understandable and saved correctly                     |
| `src/domain/workflow/binding-options.ts`                                                             | Producer-success bypass reachability already uses a visited set                                                         | Retain cycle-safe first-use behavior; test body-first versus first-read-invalid graphs                                         |
| `src/domain/project/workflow-document-schema.ts`                                                     | Persists edge arrays without an acyclicity refinement                                                                   | No schema extension or version bump; verify round-trip rather than add a second graph validator                                |
| `src/application/runtime/to-runtime-editor-graph.ts`                                                 | Copies nodes/edges in array order, including editor metadata; shared Runtime/Cloud boundary                             | Preserve return edges and existing fields; no sorting, flattening or loop unrolling                                            |
| `src/presentation/pages/MainWorkflowPage.tsx` and `electron/main/runtime/create-runtime-services.ts` | Existing local Problems plus Runtime validate/compile paths                                                             | Reuse readiness, stale-revision handling, compilation and admission error presentation                                         |
| `src/domain/node-catalog/node-catalog.ts`                                                            | DEFAULT_NODE_CATALOG_RUNTIME_VERSION is 0.1.1                                                                           | Change the default to 0.2.0; retain actual version compatibility checks and existing cache scoping                             |
| `scripts/build-runtime.mjs`                                                                          | Explicitly stamps bundled Go builds with default 0.1.1                                                                  | Change default to 0.2.0; preserve trusted explicit override and both Linux/Windows targets                                     |

Use one small domain topology helper for shared filtered adjacency/traversal if
needed, for example `src/domain/workflow/workflow-topology.ts`. First check for
an equivalent helper. One focused helper is preferable to two diverging graph
policies; no new service, repository, state store or external graph library.

The inspected Studio worktree already has a modification to
`src/application/runtime/runtime.schema.ts`. Preserve that work and review its
owner's changes before touching the same file. T10 does not inherently require
an API/schema change there.

## 3. Accepted graph policy

1. Every directed cycle passes at least one node whose type is `flow.switch`.
2. Direct self-edges are invalid, including Switch-to-itself.
3. Start cannot accept an incoming edge; End cannot have an outgoing edge.
4. Retain current source-port, duplicate-edge, target-port and error-policy
   checks. Switch rule UUID ports and default remain distinct; Switch has no
   success port. ERROR_BRANCH still requires its error route when configured.
5. Complete executable graphs require one matching Start/entry, a structurally
   reachable End and reachable authored nodes under existing contracts.
6. Multiple incoming edges and multiple controlled cycles are allowed. There is
   no separate nested-loop stack or requirement to prove eventual termination.

For whole-graph cycle detection, remove Switch nodes and all their incident
edges. Any remaining cycle is uncontrolled. Merely finding one Switch somewhere
inside a strongly connected region is insufficient: an internal action-only
subcycle must still be rejected.

Accepted shapes include:

```text
While-style: Start → Switch → Body → Switch; default → End
Body-first:  Start → Body → Switch → Body; default → End
Forever:     Switch uses IS_TRUE on literal true; default → End still exists
```

The forever default is structural, not an iteration/time cap. No new config
fields, loop flags or extra node types are serialized for these shapes.

## 4. Connection and reconnect behavior

Interactive editing must allow incomplete graphs. Drawing a return edge does
not require the publisher to have finished every Switch output or added End
already. Full validation/Test Run can report incomplete structure afterward.
Do not call whole-graph Runtime validation on every pointer move or reject a
connection merely because another component is unfinished.

After existing identity/endpoint/port checks, evaluate the proposed edge:

```text
reject source == target
reject target.type == flow.start or source.type == flow.end
if source.type == flow.switch or target.type == flow.switch:
    this edge cannot close a Switch-free cycle; allow this topology check
else:
    build adjacency excluding Switch nodes/incident edges
    reject if target can reach source in that filtered graph
```

The final allow still depends on duplicate/port checks. The short-circuit is not
permission to ignore an unrelated error or accept an invalid complete workflow.
Use the candidate's endpoints, not whether any Switch exists elsewhere.

For reconnect, run this check on the graph **without the old edge**, as the
current command and canvas preview already do. Otherwise the old route can cause
false cycle/duplicate rejection. If accepted, retain that edge ID and replace
its endpoints/port in the existing array position. If rejected, do not delete
the original edge, change selection/history or leave a preview as persisted data.
Undo and redo must restore the exact before/after graph, not create another edge.

Canvas preview and command commit must use the same domain policy. The preview
can return false; a committed command must supply an understandable error such
as “Return edges must pass through Switch,” “Start cannot accept incoming
connections,” or “A node cannot connect to itself.” Keep the current error model;
no new server diagnostic format is introduced.

Candidate checks should examine only whether the new edge introduces a forbidden
cycle. An existing invalid/imported component must remain repairable; do not
block an unrelated valid edit just because full validation still finds another
cycle. Whole-graph Problems remains responsible for all components.

## 5. Local validation, bindings and efficiency

Replace `cycleNodeIds` with iterative three-color traversal of the filtered
graph. Build node/type and adjacency indexes once for this analysis. Skip edges
with unresolved endpoints after their normal diagnostics; duplicate IDs retain
the existing identity diagnostics and must never cause a crash.

- Diagnose self-edges explicitly, once per offending edge, including Switch
  self-edges. Skip them in the filtered DFS to avoid duplicate cycle findings.
- Cover disconnected components, not only nodes reachable from Start.
- Report a concrete offending edge/target for a back edge rather than mark all
  its upstream ancestors as cyclic. Reuse WorkflowIssue's nodeId/edgeId and
  stable sorting/IDs so the Problems panel can select the offending connection.
- Preserve independent Start/End/port/binding/property/permission errors. Do
  not suppress those because the surrounding cycle is controlled.
- Keep Studio's existing local GRAPH_CYCLE shape where suitable. Runtime's
  GRAPH_CYCLE_DETECTED and other wire diagnostics keep their original codes and
  paths. Functional policy parity does not require a global local-code rename.

The cycle analysis is O(nodes + edges), with bounded maps/sets/stack; do not
enumerate paths/cycles, recurse once per visit, or make HTTP/database requests
inside traversal. Reuse existing memoization/debounce around local/remote
validation; no execution work is added to the authoring path.

`binding-options.ts` already terminates reachability with a visited set and
excludes producer success edges to determine availability. Preserve that first-use
rule: a loop cannot assume a producer ran on an earlier lap before its first
execution. Body-first producer success followed by Switch can be valid; a
Switch entered before that producer must not offer its output as available.
Self NODE_OUTPUT reads remain invalid. Keep manual Flow/Global names and existing
runtime existence/type checks; do not introduce declaration-before-use validation
or a per-loop variable scope.

Existing binding traversal optimizations can be reused; do not rewrite the full
binding engine as part of the topology fix. Studio's draft storage limits and
Runtime's 500-node/1,000-edge execution limits are separate existing boundaries.
Do not change storage schema caps or silently remove nodes to make a graph fit;
show authoritative Runtime limit diagnostics through the existing path.

## 6. Publisher UI and persistence

### Conditional loop

Use the existing Switch property editor:

1. Initialize a Flow boolean with Set Variable, or use another already supported
   condition source. Do not require a new variable declaration table.
2. Select FLOW_VARIABLE as Switch value source and enter the condition name.
3. Add/select IS_TRUE. It is unary: do not show/save an extra operand for that rule.
4. Connect its rule output to the body and the body's exit back to Switch input.
   Connect default to End. A body Set Variable can clear the flag to exit.

### Forever loop

Select LITERAL boolean true for the same Switch value and IS_TRUE for the rule.
Connect body → Switch and keep default → End. Default need not execute. Show a
short contextual hint, when necessary, that repeated execution can be stopped
using Pause/Cancel or Runtime shutdown; add no mandatory confirmation dialog,
new While panel or safety-counter configuration.

The existing Rule ID ports must remain stable when labels/operators reorder.
Do not persist rendered labels such as “true” as a sourcePort. Preserve operator
arity cleanup, config.rules, bindings.value, errorPolicy, timeoutMs/retryPolicy
and existing editable names/descriptions. Current Tap percentages remain literal
integers edited on the node; T10 does not enable dynamic targeting bindings.

Save/reopen/export and the Cloud/Runtime shared serializer must preserve every
return edge and ID in authored order. There is no DAG normalization or loop
unrolling. Undo/redo, deleting a return edge and reconnecting it use existing
commands and save queues. No SQLite schema, cloud DTO or project-file version
change is required solely because edges form a controlled cycle.

Verify the existing edge rendering remains understandable: the return line and
its direction are visible/selectable, and selecting it allows reconnect/delete.
Use the current visual design and routing first. Only adjust a concrete display
defect; do not add an automatic layout engine or redesign the canvas.

## 7. Runtime 0.2.0 and Test Run integration

Set the catalog request default and bundled-runtime build-script default to
0.2.0 at the two source locations above. Keep the Runtime Go version/minimum at
0.2.0 through T11. Do not change Studio's package.json version, Backend catalog
definitions, historical fixtures or existing explicit build override behavior.
The catalog cache already includes runtimeVersion in its scope; use that path
without deleting user data or migrating the cache format.

Rebuild/restart the actual bundled Runtime when verifying; changing a build
script cannot change an already running/copied 0.1.1 binary. Confirm the active
authenticated runtime-info reports 0.2.0. Preserve per-request readiness, process
ownership, ADB selection and token handling from the current integration.

Use `toRuntimeEditorGraph` for Runtime validation/compilation and Cloud mapping.
Pass inputSchema from the same captured document revision. The cyclic compiled
minimum is 0.2.0, including core graph semantics; an acyclic Switch alone does
not raise that minimum. An old Runtime may validate/compile a loop but reject
execution. Preserve the existing compatibility/admission error path; show that
the installed Runtime needs updating, not that the graph must lose its return edge.

Discard stale validation/compilation responses when the editor revision changes.
Do not start from IR compiled before the latest edge/config edit. A valid local
connection is not an execution guarantee; Runtime still validates the complete
workflow, inputs and selected devices at admission.

Test Run uses existing POST /runs, snapshots/events, history and action APIs.
Repeated node IDs are expected across attempts; monitoring must not treat a new
attempt UUID/sequence as a duplicate merely because that node was seen before.
Verify this using existing monitoring code; do not build a separate loop log,
progress counter or execution controller. Pause/Resume preserves the same run;
Cancel/owner shutdown stops it. T10 does not add Product SSE or another API.

## 8. Focused acceptance and implementation order

Use a few focused tests and the existing UI for manual acceptance. The inspected
Vitest config references `tests/setup.ts`, which is absent, and the available
test tree currently contains only `tests/unit/workflow-inputs.test.ts`. Establish
the actual test baseline before claiming a run passes. Explain any minimal
test-only harness repair; do not add dependencies or a second test framework.
Agree on new test scope with the user/owner before implementation.

| Group                      | Acceptance                                                                                                                                                                                                                                                                                                        |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A — Domain policy          | Connect/reconnect allow while-style, body-first and two-Switch loops. Action-only cycle, Switch self-edge, incoming Start and outgoing End remain invalid. A Switch-containing region with an action-only subcycle fails. Preview and committed command agree; rejected reconnect preserves the old graph.        |
| B — Validation and binding | Whole validation reports no unsupported-cycle issue for valid examples and covers a disconnected invalid component. First-read-unavailable NODE_OUTPUT remains invalid; body-first producer success remains eligible. Duplicate ports/edges, missing default and invalid config still report their normal errors. |
| C — Round-trip and history | Save/reopen, undo/redo and Runtime/Cloud serializer preserve IDs, rule ports, bindings, metadata and return edges. Reconnect retains the original edge ID. Draft/schema versions and stored graph order are unchanged.                                                                                            |
| D — UI/runtime handoff     | Publisher configures conditional/forever Switch using existing controls, authors/saves/reopens each graph, compiles and Test Runs through an actual 0.2.0 Runtime. Repeated attempt highlighting/history works; Pause/Resume/Cancel operate on the same run. An older Runtime shows compatibility feedback.       |

Use the T06 policy cases and
[T09 editable examples](../../a2matex-runtime/examples/t09/README.md) as reference
data. Pure Studio tests must be self-contained: construct small typed fixtures
or check in the required small fixture data, rather than depend on a sibling
Runtime/Backend checkout or a live server. Preserve exact catalog contracts;
test doubles must not invent a Loop node or unsupported binding source.

Prefer one focused `tests/unit/workflow-loops.test.ts` for the shared policy,
command and serializer cases, reusing current domain/catalog types. Reuse the
existing workflow-input tests for their unchanged behavior. Group D can use a
recorded GUI walkthrough; no new Electron browser-test framework is required.

Recommended implementation sequence:

1. Introduce/reuse the small shared topology helper and focused domain fixtures.
2. Update command and local validator callers; reuse the current canvas preview/
   reconnect delegation. Keep all other command behavior intact.
3. Verify round-trip/binding behavior and existing Switch form. Apply only a
   small help/display correction if the current UI needs it.
4. Align the two Runtime version defaults, rebuild the selected bundled binary
   and verify actual runtime-info; do not commit generated binaries as source.
5. Run touched tests, typecheck and targeted lint/format/build checks. Use the
   existing package scripts; distinguish failures caused by pre-existing work
   from T10 changes and preserve unrelated files/lockfiles.
6. Record the GUI walkthrough with the tested build/OS, diagram/graph and result.
   T09's manual guide supplies the underlying API observations. Verify local
   save/reopen and the shared Cloud payload in tests; label live Cloud sync
   acceptance separately if the environment is unavailable.

The minimum GUI walkthrough is finite Flow-flag exit, literal-true repetition,
reconnect + undo/redo + reopen, one deliberately invalid action-only return, and
Pause/Resume/Cancel. A Delay-only loop can check controls without Android actions;
public admission still requires a READY device. Actual Android and native Windows
evidence are recorded separately from controlled tests and cross-builds.

## 9. Completion and deferred work

### Recorded implementation evidence

- Added `workflow-topology.ts`: iterative candidate reachability and full-graph
  filtered DFS share the same Switch-removal policy. Commands and Problems use
  it; the canvas already delegates previews to the command validator.
- Kept the existing Switch form and added contextual return-edge/Pause/Cancel
  help. No Loop node, counter, execution API or storage schema was added.
- Added seven focused cases in `tests/unit/workflow-loops.test.ts`, including
  first-use bindings, reconnect preservation, self/sub/disconnected cycles,
  serializers and the actual project-store undo/redo/flush/reopen flow using an
  in-memory repository. This does not claim a native filesystem or live Cloud test.
- `npm test`: **12 tests pass** across the loop suite and existing input suite.
  `npm run typecheck`, targeted ESLint and `npm run build:desktop` pass. Vite
  reports the existing large-chunk advisory; the build succeeds.
- Removed Vitest's reference to absent `tests/setup.ts`; no dependency or test
  framework change. Preserved unrelated `runtime.schema.ts` work.
- `npm run build:runtime` builds Linux and Windows x64 bundles at 0.2.0. The
  existing managed-runtime smoke passes on Linux with isolated temporary XDG
  state: `Managed Runtime 0.2.0 is ready on linux.` It checks readiness/version
  and owner shutdown, without Android discovery or commands.
- Monitoring source inspection confirms cursor-based replay filtering and
  attempt-ID-based live state, rather than suppressing repeat node IDs. End-to-end
  repeated highlighting remains part of the GUI acceptance below.

Acceptance groups A–C are automated. Group D is partially verified by the build
and managed process check; its GUI walkthrough, older-build UI feedback, actual
Android execution, live Cloud sync and native Windows execution are **pending**.
T11 performance/storage/overnight acceptance is not claimed.

T10 implementation is ready for acceptance when the domain/round-trip checks
pass, a compatible bundled Runtime is used, and the publisher can create the
graphs through Studio without editing serialized JSON. Record automated and GUI
acceptance separately; do not claim a UI walkthrough from a passing TypeScript
test or a Runtime API demo. Keep live Cloud, actual Android, native Windows and
overnight results explicitly pending until exercised.

At completion update this spec and the assignment board with evidence/limitations;
link the supported Switch-loop policy from the existing Studio loop notes. Client
guides should describe the behavior/version without requiring knowledge of T task
numbers. Runtime remains 0.2.0 through T11.

Deferred: dedicated Repeat/For Each/Loop Controller nodes, iteration budgets,
automatic post-delay, selector/OCR/Wait nodes, publisher messages, new execution
visualization, broad graph-layout changes and performance/overnight acceptance.
T11 owns the measurement gate. A screenshot of a game or successful command
dispatch alone is not proof of an all-night farming workflow.
