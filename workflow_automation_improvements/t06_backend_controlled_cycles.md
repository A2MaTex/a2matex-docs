# T06 — Backend controlled-loop validation and compilation

## Overview

T06 lets the Backend validate and compile workflows that return through an
existing Switch node. Previously its topology validator rejected every directed cycle.
The new rule accepts a cycle only when every trip around it passes a Switch;
direct self-edges and action-only cycles remain invalid.

The compiler keeps the same nodes and return edges, with no body expansion or
new loop node. Cyclic Runtime IR requires Runtime 0.2.0 or newer. The same rules
apply to live draft compilation and immutable Submission source. This phase
prepares Backend output; T07/T08 provide Runtime admission and execution.

```mermaid
flowchart TD
    D[Existing draft validation or compilation] --> V[Shared Backend validator]
    F[Frozen revision source and definitions] --> V
    V --> C{Cycle policy and ordinary contracts valid?}
    C -->|No| E[Existing deterministic diagnostics]
    C -->|Yes| B[Existing compiler preserves graph edges]
    B --> M[Apply 0.2.0 floor only for cyclic graphs]
    M --> I[Runtime IR format 1]
    I -. T07 admission and T08 execution later .-> R[Runtime loop support]
```

**Status — 2026-11-30:** implemented and Backend acceptance verified. Focused
validator/compiler and frozen Submission suites, build and lint pass. Runtime
parity/execution remains T07/T08; see section 10 for evidence and handoff.
Read [T01 sections 2–3](t01_contracts_and_acceptance.md), the
[assignment plan](../workflow_automation_improvements_plan.md),
[Backend validation](../components/a2matex-backend/studio_project_workflow/workflow_validation.md)
and [Runtime IR](../components/a2matex-runtime/contracts/runtime_ir_v1.md).
The current implementation of T03–T05 does not itself admit or execute loops.

## 1. Scope and implementation boundary

| Included in T06                                                  | Owned elsewhere or unchanged                                  |
| ---------------------------------------------------------------- | ------------------------------------------------------------- |
| Replace blanket cycle rejection with controlled-cycle validation | T07 mirrors rules in Go; T08 enables repeated execution       |
| Explicit incoming-Start and direct-self-edge diagnostics         | Existing node/edge shapes, Start/End and port contracts       |
| Preserve first-use NODE_OUTPUT checks on cyclic graphs           | T08 owns output invalidation and replacement during execution |
| Derive loop feature minimum 0.2.0                                | T07 updates Runtime build/version advertisement               |
| Apply shared compiler to draft and frozen Submission paths       | No new Submission orchestration, queue or publication state   |
| Small reusable acceptance fixture set                            | T09/T11 own execution, throughput and overnight acceptance    |

Editor Graph schemaVersion remains 1 and Runtime IR formatVersion remains 1.
There is no iteration cap, loop flag, While node, per-device setting, database
migration, catalog migration, new capability, endpoint, Nest module or dependency.
Switch remains a normal catalog-controlled node with existing rule-ID ports and
default. No node definition minimum is raised merely because that node can
participate in a cyclic graph; acyclic uses keep their existing compatibility.

Do not implement pacing, selector-query nodes, publisher messages or Wait
Variable while changing loop validation. Retain opaque `editor` metadata and
the current canonical identifier contract; do not reintroduce positional/editor
field restrictions or UUID-only graph identifiers.

## 2. Current code and exact change locations

Backend source paths are relative to `a2matex-be/`.

| Location                                                             | Observed current behavior                                                                                                      | T06 responsibility                                                                               |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `src/routes/workflow-validation/validator/editor-graph.validator.ts` | Builds first-occurrence node indexes and adjacency; reachability uses a visited set; pass 7 recursively rejects all back-edges | Preserve existing passes; add explicit Start/self checks and iterative controlled-cycle analysis |
| `src/routes/workflow-validation/validator/node-binding.validator.ts` | `reachableWithoutSuccess` uses a visited set and caches one traversal per producer                                             | Preserve this first-use rule; add no topological-order assumption                                |
| `src/routes/workflow-validation/validator/switch.validator.ts`       | Rule UUIDs, unary/binary operands and rule/default/error port counts                                                           | Reuse unchanged; cyclic topology does not excuse invalid Switch config                           |
| `src/shared/constants/workflow-validation.constant.ts`               | Stable codes/messages, 500 nodes, 1,000 edges, 100 diagnostics                                                                 | Add incoming-Start code/message; preserve existing cycle code/message                            |
| `src/routes/workflow-compiler/workflow-compiler.constant.ts`         | IR version/size and input-schema limits                                                                                        | Add shared named loop minimum `0.2.0`                                                            |
| `src/routes/workflow-compiler/workflow-compiler.service.ts`          | `compileWorkflow` validates then compiles; `buildRuntimeIr` maps nodes/edges; minimum derives from referenced definitions      | Add actual-cycle feature floor using existing numeric SemVer comparison                          |
| `src/routes/workflow-compiler/workflow-compiler.model.ts`            | Existing format-1 graph/result contracts                                                                                       | No public fields needed; leave shapes unchanged                                                  |
| `src/routes/workflow-validation/workflow-validation.service.ts`      | Live catalog snapshot and shared topology/catalog checks                                                                       | Consume updated validator; no per-node catalog query                                             |
| `src/routes/submission/scan/submission-scanner.service.ts`           | `validateFrozenSource` calls `validateWorkflow`; `compileFrozenSource` calls `compileValidatedWorkflow`                        | Verify shared behavior on frozen content without adding another compiler                         |
| `src/routes/workflow-validation/test/`                               | Validator/compiler examples and parity fixture files already coexist                                                           | Extend existing tests and add a small shared loop fixture file if useful                         |
| `src/routes/submission/scan/test/submission-scanner.service.spec.ts` | Existing frozen-source compiler coverage                                                                                       | One focused frozen-source acceptance case; reuse existing fixtures                               |

Prefer a small reusable cycle helper beside the existing topology code. Do not
introduce a graph framework or generic execution planner. The helper may remain
in `editor-graph.validator.ts` unless a focused sibling file makes that module
clearer. The compiler must reuse its traversal semantics rather than implement
another independent cycle definition.

The current draft compiler route is `POST /projects/:projectId/draft/compile`
under the configured API prefix; it currently has `@IsPublic()`. T06 neither
changes that annotation nor adds a new permission/auth policy. The existing
workflow-validation adapter retains its own authenticated request behavior.
Source inspection is not evidence of deployed API/catalog availability.

## 3. Accepted graph contract

### 3.1 Ordinary rules still apply

1. Exactly one `flow.start`, equal to `entryNodeId`, with no incoming edges.
2. At least one End structurally reachable from Start; End has no outgoing edges.
3. Every authored node is reachable from Start. Reachability considers all
   authored control edges, including error branches and return edges.
4. Node/edge IDs remain unique after existing normalization; endpoints must exist.
5. Existing ordinary-node success/error port cardinality, error policy,
   catalog/config, targeting, bindings, timeouts and retry settings stay valid.
6. Switch rule ports and default each have exactly one outgoing edge; an error
   port follows its current ERROR_BRANCH contract. Switch has no success port.
7. Existing 500-node, 1,000-edge, 32-rule and diagnostic/payload limits remain.

Topology is shallow contract checking. It does not prove business termination,
screen behavior, condition reachability, variable existence or eventual success.
Invalid Switch config still fails catalog validation even if removing a node of
type `flow.switch` breaks a topology cycle.

### 3.2 Loop-specific rules

| Graph shape                                                                        | Decision                                                             |
| ---------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Start → Switch → body → Switch; default → End                                      | Valid while-style loop                                               |
| Start → body → Switch; rule → body, default → End                                  | Valid body-first loop                                                |
| Always-true Switch rule with structurally connected default → End                  | Valid forever loop; no proof that default will be selected           |
| Several return edges or cycles, each crossing a Switch                             | Valid if all ordinary port/identity rules hold                       |
| Nested-looking/shared cycles                                                       | Same graph rule; no loop stack or special nesting mode               |
| Action → itself, or Switch → itself                                                | Invalid direct self-edge                                             |
| Any edge into Start                                                                | Invalid, including a return edge from a Switch                       |
| Action-only cycle with no Switch on that cycle                                     | Invalid                                                              |
| Strongly connected region containing a Switch plus an action-only subcycle         | Invalid; the mere presence of a Switch in the region is insufficient |
| No structurally reachable End, including a literal-true cycle with no default exit | Invalid                                                              |

Both success and error edges participate in cycle analysis. A condition cannot
authorize hidden direct self-loops or let an error branch bypass all Switches.
Keep authored edge/node order and original indexes for deterministic diagnostics.

## 4. Bounded topology algorithm

### 4.1 Analysis sequence

Keep the existing graph-limit short circuit **before** building traversal state.
Do not invoke a new helper on oversized content before that guard.

1. Build the current first-occurrence node index and endpoint-valid adjacency in
   authored order. Keep each edge's original array index.
2. During edge inspection, report incoming-Start and direct self-edge errors.
   A self-edge is excluded from the later uncontrolled-back-edge diagnostic pass,
   so that edge gets one GRAPH_CYCLE_DETECTED diagnostic rather than two copies.
3. Run existing Start reachability and structurally reachable End checks using
   the original graph, with a visited set.
4. Run iterative three-color DFS on the graph induced by **non-Switch nodes**,
   excluding Switch nodes and incident edges. Any remaining back-edge identifies
   an uncontrolled cycle. Visit roots in node order and outgoing edges in authored
   edge order, matching current deterministic traversal semantics.
5. Preserve existing catalog/binding validation and final diagnostic sorting/cap.
   Only existing graph-size failures stop before downstream validation.

Use stack frames `(nodeId, nextOutgoingIndex)` so iterative DFS has the same
back-edge choices as the current recursive traversal. A node merely queued for
later traversal must not be colored VISITING early; that would misclassify joins
and parallel paths. Mark a node VISITED after all outgoing edges are examined.
Traverse disconnected regions too, so an unreachable action cycle receives its
cycle diagnostic as well as ordinary unreachable-node diagnostics.

An equivalent implementation may use the same helper for a full-graph pass that
reports whether any directed cycle exists. The compiler needs that full-graph
answer for compatibility; the filtered graph alone cannot distinguish a valid
loop from an acyclic graph. Do not decide feature minimum from the presence of a
Switch, edge array order, multiple incoming edges or an invalid-cycle diagnostic.

### 4.2 Reuse and cost

Topology work is O(V + E), with O(V + E) indexes and O(V) traversal state. Two
bounded passes—filtered validity and original-graph cycle presence—are acceptable.
Run feature analysis once per validated compilation, outside the node map/reduce.
Passing an internal result through the validation/compile handoff is optional;
it must not become a public graph/IR field or a mutable service-global cache.

Do not enumerate cycles, enumerate paths, compute every pair's reachability,
unroll iterations or access PostgreSQL/Redis during traversal. Keep existing
batched live-catalog loading and frozen-definition inputs. There is no asynchronous
per-node job or new request cancellation protocol; traversal remains bounded
synchronous Backend work.

### 4.3 Diagnostic contract

| Error                                         | Code                           | Path                                          | References/message                                                                        |
| --------------------------------------------- | ------------------------------ | --------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Incoming edge into Start                      | `START_NODE_HAS_INCOMING_EDGE` | `["edges", i, "targetNodeId"]`                | edgeId and target Start nodeId; message `Start node cannot have incoming edges`           |
| Direct self-edge                              | `GRAPH_CYCLE_DETECTED`         | `["edges", i]`                                | edgeId and target nodeId; preserve current message `Graph contains an uncontrolled cycle` |
| Filtered DFS back-edge                        | `GRAPH_CYCLE_DETECTED`         | `["edges", originalIndex]`                    | edgeId and target nodeId; same existing message                                           |
| First-use NODE_OUTPUT bypass                  | `NODE_VALUE_BINDING_INVALID`   | `["nodes", consumerIndex, "bindings", field]` | Existing consumer nodeId and current safe message                                         |
| Invalid Switch rule/port or ordinary contract | Existing code                  | Existing path                                 | Preserve current references/message                                                       |

Add the incoming-Start code to the existing constants, message map and any closed
response-code schema that consumes them. No new exception or HTTP status is
needed for invalid workflow content. An edge can produce distinct valid errors
(for example End outgoing plus incoming Start); do not suppress ordinary errors
merely because the cycle pass also detects a problem. Preserve bytewise stable
code/nodeId/edgeId/path sorting and the existing 100-diagnostic truncation policy.

The two Runtime-only version diagnostics in T01 remain T07 admission work.
The Backend derives its own emitted minimum; it does not add a caller-supplied
minimum field or a new Runtime compatibility validation endpoint here.

## 5. NODE_OUTPUT and first-use safety

Reuse `reachableWithoutSuccess(producer)`: remove every outgoing `success` edge
of that producer, then determine whether the consumer is still reachable from
Start. A visited set terminates on return edges; cache the result once per unique
referenced producer within this validation call.

- If the consumer is reachable without the producer's success, reject the
  binding. A possible later iteration does not supply the first value.
- Otherwise preserve existing required-output-field/type checks and accept the
  structurally safe binding. Self NODE_OUTPUT references remain invalid.
- Do not replace the rule with “producer occurs earlier in nodes[]” or with a
  topological sort, since neither represents execution on cyclic graphs.
- Existing FLOW_VARIABLE/GLOBAL_VARIABLE bindings remain dynamic; do not start
  validating declaration/existence or invent initial values to make a loop valid.

Examples using `flow.delay`'s required numeric `durationMs` output:

| Source shape and consumer                                                       | Decision                                                                          |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Start → Switch, rule → Delay → Switch; Switch reads Delay output                | Invalid: first Switch occurs before Delay succeeds                                |
| Start → Delay → Switch, rule → Delay; Switch reads Delay output                 | Valid: first Switch requires Delay's successful edge                              |
| Producer success → consumer, producer error → consumer; consumer reads producer | Invalid: error route bypasses success                                             |
| Consumer reads its own prior output on a return visit                           | Invalid self-reference; use an explicit Flow variable if previous state is needed |

Binding checking remains a contract approximation. T08 still invalidates old
outputs at confirmed begin and publishes replacement only after confirmed
success. T06 does not guarantee that every later dynamic read will resolve.

Cost remains O(P × (V + E)) for P distinct referenced producers, bounded by the
existing graph limits, with per-producer caching. Do not rerun a traversal per
consumer field or introduce a general dominance/SSA framework for this feature.

## 6. Compilation and version compatibility

### 6.1 Graph preservation

For valid source, use existing `buildRuntimeIr` behavior:

- Preserve one IR node per authored node and one IR edge per authored edge in
  the existing order, with original IDs/endpoints/ports.
- Preserve effective timeouts, retry/error policies, bindings, input schema,
  installed/frozen handler mappings and capability-union ordering.
- Omit the entire editor object as before, including names/descriptions and
  unknown presentation metadata. These never affect loop execution semantics.
- Emit no loop count, jump opcode, expanded body, iterator state or extra node.
- Keep current IR validation, canonical/hash ownership and content-size limits.
  Return no partial IR when any validation/compilation error occurs.

### 6.2 Minimum Runtime version

Add a named constant such as `RUNTIME_IR_CONTROLLED_LOOP_MINIMUM_VERSION = '0.2.0'`
to the existing compiler constants file. Reuse `compareVersions`, which compares
numeric major/minor/patch parts. Do not add a SemVer package or compare strings
lexicographically.

```text
definitionMinimum = current maximum over referenced trusted node definitions
minimumRuntimeVersion = hasDirectedCycle(validatedGraph)
    ? maxSemVer(definitionMinimum, 0.2.0)
    : definitionMinimum
```

| Graph / referenced minimum                   | Emitted minimum                  |
| -------------------------------------------- | -------------------------------- |
| Acyclic, including an ordinary Switch; 0.1.0 | 0.1.0                            |
| Valid controlled cycle; 0.1.1                | 0.2.0                            |
| Valid controlled cycle; 0.3.0                | 0.3.0                            |
| Valid controlled cycle; 0.10.0               | 0.10.0, using numeric comparison |

The first loop-capable build remains the T01-approved 0.2.0. T06 output advertises
that **requirement**, not the capability of the currently installed Runtime.
Do not label Runtime 0.1.1 as loop-compatible or lower the floor to get an early
demo running. T07 owns actual build/runtime-info/default version alignment.
Previously frozen/stored IR is not rewritten or backfilled by T06.

### 6.3 Live and frozen source

Live draft compilation may load the current active catalog through its existing
repository. Frozen Submission compilation must continue using that revision's
frozen Editor Graph, input schema and definition snapshot via `toCompilerDefinitions`.
It must never substitute a current ProjectDraft or mutable live catalog.

Both `compileWorkflow(...)` and the `validateWorkflow(...)` →
`compileValidatedWorkflow(...)` handoff must apply the same loop floor. Place the
version derivation in their shared build path; a wrapper-only change would miss
Submission compilation. Keep malformed system-owned definition snapshots as
technical failures under the existing contract, and publisher-authored invalid
graphs as validation findings. Do not change scan retries, publication or Kafka
behavior while adding this feature.

## 7. Small acceptance set and reusable fixtures

Prefer the existing validator/compiler suites and one frozen-source regression.
Do not create a new test harness, exhaustive topology suite, stress benchmark or
live database fixture solely for T06. Discuss the code/test scope before editing
Backend files, as required by its AGENTS.md. The focused implementation/test scope
was approved on 2026-11-30; executed checks are recorded in section 10.

| Group                       | Fixture/check                                                                                                                         | Expected result                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| A — Valid loops and version | Appendix A forever graph; T01 F02 conditional/Flow-flag variant; body-first variant; acyclic Switch; cyclic higher-definition minimum | Valid; edges not expanded; floors 0.2.0/current/higher as appropriate |
| B — Unsafe cycles           | Existing action self/multi-node cases; Switch self-edge; action-only subcycle inside a Switch-containing region                       | Deterministic GRAPH_CYCLE_DETECTED at original edge indexes           |
| C — Structural guards       | Incoming Start; missing Switch default; missing reachable End; existing node/edge bounds                                              | Exact ordinary/new diagnostics, unchanged bounds and cap              |
| D — Bindings                | First-read-before-producer, valid body-first output, error bypass and self-reference                                                  | Exact NODE_VALUE_BINDING_INVALID cases; no traversal hang             |
| E — Shared compile path     | Same frozen source/definitions through both compiler entry paths, with live draft/catalog changed independently                       | Same IR/floor; frozen source wins; existing acyclic output unchanged  |

Use one table-driven fixture bundle in the existing validation fixtures directory
if it improves the T07 handoff. Each case needs a stable name, source/input schema,
definition source or declared override, expected status/errors (code, path and
references), and expected minimum for valid cases. Expectations are authored
from this contract, not generated by whichever implementation ran first.
Record all expected diagnostics for deliberately isolated cases; a graph with
extra ordinary errors must not be called valid merely because its loop is legal.

For the action-only-subcycle case, use node order Start, Switch, A, B, End and:

```text
edge 0: Start.success -> Switch
edge 1: Switch.rule   -> A
edge 2: Switch.default -> End
edge 3: A.success     -> B
edge 4: A.error       -> Switch     (A uses ERROR_BRANCH)
edge 5: B.success     -> A
```

The filtered traversal reaches A then B and diagnoses edge 5 at `["edges",5]`,
even though the larger strongly connected region contains Switch. Configure A/B
with valid ordinary inputs/ports so unrelated binding errors do not mask this
case. This distinguishes the required policy from an incorrect SCC shortcut.

Implementation verification should run the touched Vitest files, Backend build,
lint and whitespace checks. Reuse existing no-env import mocks to keep pure
compiler tests independent of `.env`/Prisma startup. Broaden checks only if a
failure or a changed integration path warrants it. T09/T11 handle execution and
performance; no real device is required here.

## 8. Manual observation after Backend implementation

1. Use Appendix A with the existing validation adapter. Its body is only
   `{"editorGraph": ...}`; do not send the outer compilation request unchanged.
   Under the configured prefix, `POST /workflow-validation` should return VALID
   in the existing global `{data,statusCode}` response envelope. It dispatches
   nothing and does not prove that a Runtime can execute this graph.
2. Save the graph/input schema through the normal ProjectDraft flow, then call
   `POST /projects/{projectId}/draft/compile` under that same prefix. Reuse the
   current project/version protocol rather than adding a scratch compile API.
   Observe `data.success: true`, complete `data.runtimeIr`, unchanged draft-version
   metadata and `minimumRuntimeVersion: "0.2.0"` unless a higher definition wins.
3. Inspect IR: exactly four nodes and four edges; `body.success` still targets
   `switch`; Switch default targets End; editor metadata is absent. Compilation
   does not create runs, select devices or store iteration state.
4. Remove the return edge and connect body.success to End. This acyclic variant
   still contains Switch but its minimum reverts to the referenced definition
   maximum; it must not be forced to 0.2.0 just for containing Switch.
5. Change the return into a self-edge or add the action-only subcycle above.
   Observe INVALID with the pinned cycle diagnostic; draft compilation must
   return no successful/partial IR. A validation failure is content feedback,
   distinct from transport/auth or system-definition failures.
6. Observe one existing frozen Submission fixture/check using its frozen
   source/definitions. No production Submission or live catalog mutation is
   required merely to accept T06.

The pure shared compiler/fixture checks are sufficient for the T06 core gate if
the cloud adapter cannot be exercised locally; record HTTP/environment checks
as unverified rather than inventing IDs or changing permissions. Starting the
workflow in Runtime remains a later integration check after T07/T08.

## 9. Definition of done and handoff

T06 is complete when the shared Backend validator/compiler accept the allowed
graphs, reject unsafe cycles deterministically, preserve first-use bindings,
retain the graph in IR and apply the 0.2.0 floor through both live/frozen paths.
The focused acceptance groups pass and delivered contract text/fixtures are
updated. No catalog publication or migration is required for this core feature.

During code implementation update the relevant Backend validation/revision docs
and Runtime IR planned feature sections without claiming Go support early.
Keep this spec's status and the assignment board synchronized with actual checks.

| Consumer                   | Handoff                                                                                                                                |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| T07 Runtime member         | Fixture JSON/diagnostic expectations; incoming-Start code; full-cycle minimum 0.2.0; original edge indexes and filtered DFS order      |
| T08 Runtime member         | Admitted topology, no self-edge, original return edges and first-use binding rule; repeated outputs/controls remain its responsibility |
| T10 Studio member          | Return-edge authoring uses existing graph schema and Switch forms; preserve server diagnostics, source IDs and default End route       |
| Submission/packaging owner | Frozen compile uses the same floor and source; no package-layout or key/lease protocol change                                          |

## 10. Delivered acceptance and remaining integration

The implementation reuses one iterative DFS helper for filtered topology checks
and full-graph cycle presence. The compiler applies the floor in its shared
`buildRuntimeIr` path through the existing numeric SemVer comparator. Binding
analysis already uses cached visited-set traversal and required no code change.
No module, endpoint, dependency, database operation or catalog publication was
added. No Runtime or Studio source was changed.

### Executed checks

| Check                                                                 | Result                                                                                                                                                   |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Existing validator/compiler suite with eight loop acceptance fixtures | Pass: valid forever/Flow-flag/body-first graphs, acyclic Switch, Switch self-edge, incoming Start, hidden action-only subcycle and premature output read |
| Higher node minimum and live draft compile acceptance                 | Pass: 0.3.0/0.10.0 preserved numerically; cyclic draft emits 0.2.0 and preserves source draft version                                                    |
| Existing frozen Submission suite plus loop case                       | Pass: frozen loop emits 0.2.0, preserves four edges and frozen timeout after a separate draft edit                                                       |
| Existing port-edge parity suite                                       | Pass; prior cardinality and acyclic behavior retained                                                                                                    |
| Combined touched suites                                               | 3 files, 164 tests passed; no database, live cloud or device required                                                                                    |
| Backend build                                                         | `npm run build` passed                                                                                                                                   |
| Backend lint                                                          | `npm run lint` passed; existing unrelated warnings remain                                                                                                |
| Formatting and diff checks                                            | Touched source/fixture formatting and whitespace checks passed                                                                                           |

Reusable fixture handoff:
[loop-parity.json](../../a2matex-be/src/routes/workflow-validation/test/fixtures/loop-parity.json).
It contains a base Editor Graph and input schema plus eight named cases. Apply
`omitNodes`, shallow node-ID `nodeOverrides`, then `extraNodes`; an `edges` array
replaces the complete edge array. Every case pins the full validation result,
including diagnostic path/references/message, and valid cases pin the expected
minimum. Both Backend tests and T07 should use the trusted Basic Node Definitions;
do not derive expected results from the current Go implementation.

**T06 is complete.** Cloud HTTP/manual Submission processing were not exercised;
live catalog and deployed endpoints are not claimed. Runtime local validation,
IR admission and actual repeats remain T07/T08. The 0.2.0 field is a compatibility
requirement and does not advertise the current Runtime as loop-capable.

Before publishing a protected loop product, its release/package
`minimumRuntimeVersion` must also be at least the compiled IR minimum. The current
Backend package builder copies the release request's minimum; Runtime already
rejects an understated manifest. Ensure that release setting is at least 0.2.0
(or the higher IR minimum). An automatic package-floor guard is a separate
packaging-owner follow-up, not a change to T06's compiler or lease/key protocols.

## Appendix A. Minimal forever-loop source

This compile input uses Delay as a harmless body so Backend acceptance needs no
Android target. It demonstrates an intentional forever graph, not an iteration
unroller. After execution support lands, the owner must Cancel/stop it. To test
rapid game tapping later, use T01's coordinate-Tap fixture and existing controls.

```json
{
  "editorGraph": {
    "schemaVersion": 1,
    "entryNodeId": "start",
    "nodes": [
      {
        "id": "start",
        "type": "flow.start",
        "config": {},
        "bindings": {},
        "errorPolicy": "STOP",
        "editor": { "x": 0, "y": 0, "name": "Start" }
      },
      {
        "id": "switch",
        "type": "flow.switch",
        "config": {
          "rules": [
            {
              "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
              "operator": "IS_TRUE"
            }
          ]
        },
        "bindings": { "value": { "kind": "LITERAL", "value": true } },
        "errorPolicy": "STOP",
        "editor": { "x": 200, "y": 0, "name": "Repeat" }
      },
      {
        "id": "body",
        "type": "flow.delay",
        "config": {},
        "bindings": { "durationMs": { "kind": "LITERAL", "value": 10 } },
        "errorPolicy": "STOP",
        "editor": { "x": 400, "y": 0, "description": "Example loop body" }
      },
      {
        "id": "end",
        "type": "flow.end",
        "config": {},
        "bindings": {},
        "errorPolicy": "STOP",
        "editor": { "x": 400, "y": 180 }
      }
    ],
    "edges": [
      {
        "id": "entry",
        "sourceNodeId": "start",
        "sourcePort": "success",
        "targetNodeId": "switch"
      },
      {
        "id": "continue",
        "sourceNodeId": "switch",
        "sourcePort": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "targetNodeId": "body"
      },
      {
        "id": "return",
        "sourceNodeId": "body",
        "sourcePort": "success",
        "targetNodeId": "switch"
      },
      {
        "id": "exit",
        "sourceNodeId": "switch",
        "sourcePort": "default",
        "targetNodeId": "end"
      }
    ]
  },
  "inputSchema": {
    "type": "object",
    "properties": {},
    "required": [],
    "additionalProperties": false
  }
}
```
