# Cloud Workflow Validation Feature Spec

**Status:** Backend core implemented, including T06 controlled-cycle validation/compilation

**T06 update — 2026-11-30:** Backend controlled-cycle validation and compilation
are implemented and verified with focused acceptance tests. Runtime parity and
repeated execution remain T07/T08. See the
[implementation/fixture contract](../../../workflow_automation_improvements/t06_backend_controlled_cycles.md).

**Phase:** `a2matex-be/phase4.md` / Studio workflow checklist phase 7

## 1. Purpose

Validate Editor Graph content and return deterministic diagnostics. The same service supports:

1. a temporary authenticated Backend testing endpoint; and
2. a future background worker processing immutable submitted workflow content.

Studio editing validation runs locally through the Go Runtime Agent. Cloud save does not require a
valid workflow.

## 2. Scope

Included:

- Editor Graph schema version 1 contract/type validation;
- graph topology;
- active Node Catalog type and source-port checks;
- static node `config` validation;
- workload limits and deterministic diagnostics.

Accepted by the next compiler slice but not implemented by the current validator:

- optional node-level timeout and retry settings;
- Runtime IR consistency and compilation.

Deferred:

- binding values and references;
- Runtime loop execution and future expression forms;
- assets and credentials;
- result persistence, queue orchestration, encryption, packaging, and execution.

## 3. Service contract

```ts
validate(editorGraph: unknown): Promise<WorkflowValidationOutput>
```

Pipeline:

1. enforce the workflow byte limit;
2. parse the strict graph contract internally;
3. return contract/type problems as diagnostics;
4. run topology checks;
5. load distinct active Node Definitions in one batched query;
6. run catalog, source-port, and config checks; and
7. sort/cap diagnostics and derive status.

## 4. Temporary HTTP adapter

```http
POST /api/v1/workflow-validation
Authorization: Bearer <access-token>
Content-Type: application/json
```

```json
{
  "editorGraph": {}
}
```

The outer request contains exactly one JSON-object `editorGraph`. Missing/invalid outer fields
return `400`/`422`. `@SkipPermissionCheck()` skips route RBAC only; the global guard still requires
a valid token, active session, active user, active role, and active device.

## 5. Result semantics

```json
{
  "status": "INVALID",
  "errors": [
    {
      "code": "EDGE_SOURCE_PORT_NOT_FOUND",
      "message": "Edge source port does not exist on the source node definition",
      "nodeId": "start_01",
      "edgeId": "edge_01",
      "path": ["edges", 0, "sourcePort"]
    }
  ],
  "warnings": [],
  "truncated": false
}
```

- `VALID`: no diagnostics.
- `VALID_WITH_WARNINGS`: warnings and no errors.
- `INVALID`: contract, topology, catalog, port, or config errors.
- HTTP `200`: validation completed, including `INVALID`.
- HTTP `400`/`422`: malformed outer request.
- HTTP `401`: authentication/session failure.
- HTTP `413 Error.EditorGraphPayloadTooLarge`: graph exceeds 1 MiB.
- HTTP `500`: unexpected catalog, database, or server failure.

## 6. Graph contract and schema version

**Updated 2026-11-30, Backend and local Runtime:** `editor` is a required JSON
object with opaque presentation metadata. Accept Studio's `name`, `labelMode`,
`description`, coordinates and additional JSON properties without a field
allowlist or field-specific type/required rules. An empty object is valid;
missing, null, array and scalar editor values are not. Existing graph payload
limits remain. Studio owns validation of its canvas fields.

Saving/syncing preserves the metadata, and both compilers omit the entire
`editor` object from Runtime IR. Graph/node/edge fields outside this metadata
remain strict. Source draft hashes still include the saved editor JSON; excluding
it from executable IR does not change source hash rules.
`editor.x` and `editor.y`, when supplied by Studio, describe canvas coordinates.
Android targeting uses the action's target mode and input bindings.

Verified on 2026-11-30 with representative Studio metadata and an empty editor
object: both Backend compilation and the Runtime validation/compilation APIs
accept them and produce identical IR to the original graph. Missing/null/array/
scalar editor containers and unexpected execution fields remain invalid. The
existing Backend validation suites and full Runtime regression suite pass.

Editor Graph v1 requires:

- positive integer `schemaVersion` with supported value `1`;
- bounded identifiers and valid node type names;
- `entryNodeId`, node array, and edge array;
- JSON-object `config` and `bindings`;
- optional `timeoutMs` integer from 1 to 600,000;
- optional node-level `postDelayMs` integer from 0 to 300,000 milliseconds;
- optional strict `retryPolicy` with optional `maxAttempts` from 1 to 3 and optional `delayMs` from
  0 to 60,000;
- `STOP` or `ERROR_BRANCH` policy;
- a required JSON-object `editor`, with its properties left to Studio;
- strict graph/node/edge fields.

Contract/type failures use `EDITOR_GRAPH_CONTRACT_INVALID`. Another positive schema version uses
`GRAPH_SCHEMA_VERSION_UNSUPPORTED`.

Runtime compilation and IR admission now use this same identifier contract:
trim outer ECMAScript whitespace, require non-empty text, and enforce 100 UTF-16
code units. Spaces/Unicode inside an ID are valid. Apply this consistently to
nodes, edges, entry/endpoints and node-output references; preserve UUID rules for
Switch rules and Runtime-created execution records. No Backend rule change is
needed for this alignment.

Compilation resolves missing execution settings without mutating the Editor Graph:

```text
timeoutMs = node.timeoutMs ?? nodeDefinition.defaultTimeoutMs
maxAttempts = node.retryPolicy.maxAttempts ?? 1
delayMs = node.retryPolicy.delayMs ?? 0
```

The Runtime IR node always contains all three effective values. For
`flow.wait_variable`, `config` contains only the Global key `name`; the effective
node-level `timeoutMs` is the wait deadline.

[T12 Backend post-delay support](../../../workflow_automation_improvements/t12_backend_post_delay.md)
is implemented. The compiler omits absent/zero `postDelayMs` and preserves a
positive value on the executable node. Any positive value, including an encoded
End-node value, raises `minimumRuntimeVersion` to at least `0.3.0`; higher trusted
definition requirements win. Without positive post-delay, the existing node and
controlled-loop minimums remain unchanged. Schema/IR versions stay `1`.

Invalid values are not coerced and produce `EDITOR_GRAPH_CONTRACT_INVALID` at
`nodes[index].postDelayMs` through the existing diagnostic envelope. This is
common execution policy, not a binding, targeting mode, editor property or catalog
setting. Backend validation/compilation never waits. Actual waiting after committed
success is T13 Runtime work; Studio configuration is T14. Do not run positive-delay
IR on the current 0.2.0 Runtime. T12–T24 target a single Runtime release, `0.3.0`.

`schemaVersion` versions the graph JSON structure, not the Node Catalog. Adding node types keeps
existing graphs on version `1`. A future breaking graph-format version should have its own parser
and normalize to the shared internal representation before semantic validation.

### Planned targeting in Editor Graph v1

**Stage 1:** Backend and local Runtime validate explicit targeting modes.
Studio integration, submission gating, and executable targeting have separate
delivery gates.

Keep `schemaVersion: 1` and the existing node envelope. The supported authoring
`config.targetMode` values for Tap, Swipe, and Long Press are
`ABSOLUTE_PIXELS`, `SCREEN_PERCENT`, and `SELECTOR_ID`, where supported by the
node. Tap, Swipe, and Long Press all require an explicit mode. Pixel drafts
must specify `ABSOLUTE_PIXELS` and supply the required pixel literal bindings.
Omitting the mode produces `NODE_CONFIG_INVALID` at `config.targetMode`.
Put the mode's input bindings in the existing `bindings` object. For example,
a selector Tap uses `config: { "targetMode": "SELECTOR_ID" }` and a
`bindings.selector_id: { "kind": "LITERAL", "value": "com.example.app:id/login" }`.
Do not save the
UI hierarchy or dummy pixel values.

Validate exactly one allowed mode per node against its current
`editorHints.targeting.modes` definition from the active Node Catalog. The
[catalog targeting matrix](node_catalog.md#targeting-modes-and-long-press)
summarizes those schemas.
Require all input bindings for that mode and reject target fields from other
modes. A Swipe uses one mode for both endpoints. Keep the action's duration
binding where required. Explicit modes require strict literal objects.
Invalid mode configuration yields `NODE_CONFIG_INVALID`. Invalid target
bindings yield `NODE_BINDINGS_INVALID` with the binding path.

The revised Screenshot definition requires its own explicit `targetMode`.
`FULL_SCREEN` takes zero bindings. `ABSOLUTE_PIXELS` and `SCREEN_PERCENT`
each require the four literals for their own coordinate unit. Validate the
leading edge is strictly before the trailing edge on each axis when the
fields are individually valid. Report bad ordering at the trailing edge's
`value` with `NODE_BINDINGS_INVALID`. F7 checks absolute edges against the
captured frame during execution. See the
[F7 mode contract](../../a2matex-runtime/f_device_commands/f7_screenshot.md#1-node-contract).

Every node accepts `STOP`. `ERROR_BRANCH` is valid only when the active Node
Definition declares the static `error` output-port key. Otherwise Backend and
Runtime return `NODE_ERROR_POLICY_INVALID` at the node's `errorPolicy` path.

Authoring validation can accept these drafts before Runtime can execute them.
Studio must identify unsupported execution modes, invalidate any stale
compiled IR after a targeting change, and prevent test runs and submission
until supported. Backend submission must independently reject planned nodes
and modes; saving a draft is not approval to execute it. No new graph or
Runtime IR version is introduced by this update.

## 7. Semantic rules

Stage 3 adds direct output and Flow variable binding checks and Set Variable
authoring validation. The existing batched catalog lookup also loads input
and output schemas. See the
[shared binding contract](../../a2matex-runtime/contracts/workflow_bindings.md).

- Unique node and edge IDs.
- Exactly one Start matching `entryNodeId`, with no incoming edge.
- Existing edge endpoints and source ports.
- No outgoing edge from End.
- Every node reachable from Start.
- At least one reachable End.
- Every directed cycle must pass through `flow.switch`. Direct self-edges,
  including Switch-to-itself, are invalid. Removing Switch nodes and their
  incident edges must leave an acyclic graph; a Switch elsewhere in the same
  strongly connected region does not authorize an action-only subcycle.
- Every node type active in the current catalog.
- Static config required/type/range/pattern/additional-property checks.

An incoming Start edge returns `START_NODE_HAS_INCOMING_EDGE` at
`["edges", i, "targetNodeId"]`. Direct self-edges and uncontrolled DFS back-edges
retain `GRAPH_CYCLE_DETECTED` at their original `["edges", i]` path. Topology uses
iterative authored-order traversal and existing deterministic sorting/capping.
Literal-true forever loops are valid when an End is structurally reachable;
validation does not prove eventual exit or impose an iteration count.

NODE_OUTPUT first-use checks remain unchanged: a consumer reachable from Start
without its producer's success edge is invalid even if a later loop iteration
could produce the value. Cache the visited-set analysis per producer; do not
assume array order/topological ordering. Flow/Global variable declaration checks
are not introduced.

The shared Backend compiler preserves return edges without unrolling and emits
minimumRuntimeVersion at least `0.2.0` for cyclic graphs, or a higher referenced
Node Definition minimum. Acyclic Switch graphs retain their existing minimum.
Both live draft and frozen Submission compilation use this same build path.
No schema version, node definition, database migration or new route is needed.

## 8. Limits, access, and safety

- Maximum serialized Editor Graph: 1 MiB.
- Maximum nodes: 500.
- Maximum edges: 1,000.
- Maximum returned diagnostics: 100 with deterministic sorting and `truncated` flag.
- One Node Definition query regardless of repeated node instances.
- Validators perform no database operations.
- No migration, write, transaction, lock, cache, or queue is required.
- No feature success logs or graph/config/binding payload logging.

## 9. Implementation map

| File                                  | Responsibility                            |
| ------------------------------------- | ----------------------------------------- |
| `workflow-validation.controller.ts`   | Authenticated testing adapter             |
| `workflow-validation.service.ts`      | Reusable validation pipeline              |
| `workflow-validation.repo.ts`         | Batched active Node Definition query      |
| `validator/editor-graph.validator.ts` | Topology, catalog checks, result assembly |
| `validator/node-config.validator.ts`  | MVP config-schema interpreter             |
| `workflow-validation.model.ts`        | Request, graph, and response contracts    |
| `workflow-validation.constant.ts`     | Limits, codes, statuses, safe messages    |
| `guidance/README.md`                  | Module behavior and invariants            |
| `guidance/HOW_TO_READ.md`             | Code-reading path                         |
| `guidance/MANUAL_TESTING.md`          | Postman payloads and expected results     |

## 10. Verification

- [x] Contract, topology, catalog, config, repository, service, and controller tests pass.
- [x] Full Backend suite passes: 18 files, 79 tests.
- [x] TypeScript build passes.
- [x] Type-aware lint completes with only unrelated existing warnings.
- [x] `git diff --check` passes.
- [x] Manual Postman cases documented for tester execution.

Manual test guide:
[`a2matex-be/src/routes/workflow-validation/guidance/MANUAL_TESTING.md`](../../../../a2matex-be/src/routes/workflow-validation/guidance/MANUAL_TESTING.md).
