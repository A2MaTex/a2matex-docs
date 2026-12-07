# T07 — Runtime controlled-loop validation and compiler parity

## Overview

T07 makes Runtime understand the same loop graphs that Backend T06 now validates
and compiles. Studio can validate a Switch return edge and compile it locally;
Runtime IR admission independently checks the graph and derives its required
version instead of trusting a client-edited minimum.

Reuse the existing topology validator for Editor Graph and Runtime IR. Preserve
return edges, require at least Runtime 0.2.0 for cyclic IR, and retain first-use
output safety. This phase changes validation and compilation only. T08 enables
actual repeated visits and releases the loop-capable 0.2.0 build.

```mermaid
flowchart TD
    S[Studio Editor Graph] --> V[Shared Runtime topology and node contracts]
    V --> D[Validation diagnostics]
    V --> C[Local compiler preserves edges and derives minimum]
    C --> I[Runtime IR format 1]
    B[Backend T06 compiled IR] --> A[Independent IR admission]
    I --> A
    A --> T[Same topology and binding rules]
    T --> M[Recompute core and node version requirement]
    M -->|Current 0.1.1 build| X[Reject loop execution before admission]
    M -. T08 completes runner and releases 0.2.0 .-> R[Repeated execution later]
```

**Status — 2026-11-30:** implemented and Linux acceptance verified. Native Windows
execution and manual Studio testing remain unverified. T07 shipped validation
with a 0.1.1 execution boundary; [T08](t08_repeated_runtime_visits.md) now implements
repeated execution and raises the normal build to 0.2.0. Read [T01](t01_contracts_and_acceptance.md),
[T06](t06_backend_controlled_cycles.md), the
[assignment plan](../workflow_automation_improvements_plan.md) and
[Runtime IR contract](../components/a2matex-runtime/contracts/runtime_ir_v1.md).

The rollout section explicitly refines the earlier T01/T07 build-bump timing:
T07 prepares and verifies compatibility with injected versions, while T08 raises
the shipped version only when execution works. The required loop minimum remains
0.2.0. No feature flag or alternate admission API is introduced.

## 1. Scope and observable outcome

| Surface             | Delivered by T07                                                                  | Remaining boundary                                          |
| ------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Workflow validation | Controlled Switch cycles accepted with matching Backend diagnostics               | Does not execute or prove eventual exit                     |
| Local compilation   | Existing graph maps to IR without unrolling; cyclic minimum at least 0.2.0        | Installed build can compile a requirement newer than itself |
| IR validator        | Same cycle policy, first-use bindings, handlers and independently derived minimum | Public 0.1.1 build still rejects loops as incompatible      |
| Compatibility tests | Injected 0.2.0 validates valid loop IR consistently                               | No handler/runner invocation as evidence of execution       |
| Runtime build/info  | Existing build version remains truthful; plan records T08 bump                    | T08 owns actual 0.2.0 release/default/smoke alignment       |

Keep Editor Graph schemaVersion 1, Runtime IR formatVersion 1, current endpoint
shapes, auth, device selection, handler registry, capabilities and persistence.
No new node, opcode, While flag, device/iteration cap, migration, dependency,
HTTP endpoint, config option or database call belongs here. Do not implement
runner revisits, output invalidation, pacing, messages or selector nodes.

## 2. Source map and existing reuse

Paths below are relative to `a2matex-runtime/`.

| Source                                                                          | Before T07                                                                            | Implemented delta                                                                       |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `internal/validation/topology/validator.go`                                     | Shared View; iterative DFS rejects all cycles; authored-order indexes; context checks | Explicit incoming-Start/self checks, filtered cycle diagnostics and full-cycle presence |
| `internal/validation/contract.go`                                               | Existing cycle and incoming-Start codes; incoming-Start message differs from Backend  | Reuse code; align message to `Start node cannot have incoming edges`                    |
| `internal/validation/service/service.go`                                        | Editor validation flows through topology then node contracts                          | Reuse topology delta, existing limit/diagnostic behavior                                |
| `internal/validation/service/compile.go`                                        | Minimum is maximum installed node requirement; maps source edges directly             | Add shared loop floor when full graph contains a cycle                                  |
| `internal/validation/runtimeir/validator.go`                                    | Uses topology.View and adds `runtimeIr` prefix; separately calls `checkStartIncoming` | Reuse topology result and remove duplicate incoming-Start pass                          |
| `internal/validation/runtimeir/compatibility.go`                                | Independently derives exact node minimum, checks capabilities/handler/build           | Include core loop floor before comparing declared/effective/build versions              |
| `internal/validation/nodecontract/bindings.go`                                  | Cached producer-success bypass traversal with visited set                             | Preserve first-use rule on cyclic graphs; no topological-sort assumption                |
| `internal/execution/ir/`                                                        | Identifier normalization and numeric SemVer helpers                                   | Reuse existing helpers; no new SemVer parser                                            |
| `pkg/constants/runtime_ir.go`                                                   | Common IR bounds                                                                      | Add named `RuntimeIRControlledLoopMinimumVersion = "0.2.0"`                             |
| `internal/validation/service/parity_test.go`, topology/runtimeir existing tests | Existing Backend fixture conventions                                                  | Small acceptance additions using T06 fixture bundle                                     |
| `internal/validation/testdata/`                                                 | Checked-in parity fixtures                                                            | Add exact copy of T06 loop fixture, with source/hash provenance                         |

Before T07, Runtime already had `CodeStartNodeHasIncomingEdge`, but only IR
admission emitted it. Shared topology now owns it; the separate IR pass is removed
so results contain no duplicate. Keep diagnostic-path privacy filtering unchanged; this task does
not broaden the set of strings allowed in public diagnostic paths.

Constructor signatures and Wire should not need changes. Services continue to
use installed trusted catalog snapshots; authoring requests cannot supply
definitions. Keep constants in `pkg/constants`; do not scatter 0.2.0 literals
through production code. Use project package structure rather than a new graph
service/framework. The existing topology package is the shared owner.

## 3. Controlled topology rules

Mirror T06 exactly:

1. Exactly one Start matches entryNodeId and has no incoming edges.
2. At least one End is structurally reachable; End has no outgoing edges.
3. All nodes are reachable from Start. Existing unique identity, endpoint, port,
   Switch config, error-policy, targeting and binding checks remain.
4. Every directed cycle crosses at least one `flow.switch`.
5. Reject every direct self-edge, including Switch-to-itself.
6. Use all control edges, including error branches. A strongly connected region
   containing Switch is insufficient if an action-only subcycle remains.
7. Forever is an always-true Switch branch with a structural default-to-End path;
   do not require proof that the exit will be selected or add an iteration cap.

### 3.1 Algorithm and shared analysis

Preserve limit checks before index allocation/traversal: 500 nodes, 1,000 edges,
existing graph-byte limits and 100 returned diagnostics. Keep first-occurrence
node indexing and authored root/edge order. Never iterate a Go map to choose
DFS roots or a diagnostic's offending edge.

During edge inspection add incoming-Start and explicit self-edge findings. Keep
only endpoint-valid edges in adjacency. Reachability and End checks use the
original graph. For uncontrolled cycles, run the existing iterative three-color
DFS on the induced graph excluding Switch nodes and incident edges. Skip direct
self-edges in that pass because they were already diagnosed explicitly.

Use stack frames with the next outgoing index, marking VISITING on actual entry
and VISITED only after outgoing edges finish. This preserves T06's original
back-edge indexes and does not confuse a join with a cycle. Cover disconnected
components too, retaining their ordinary unreachable findings.

Also determine whether the **full** graph has a directed cycle. That answer is
needed for compiler/version logic even when filtered traversal has no cycle.
Prefer a `HasCycle bool` field on topology.Result, derived with the same DFS
machinery using the original graph; alternatively use a small context-aware
topology helper reused by the two callers. Do not repeat analysis inside each
node iteration. No public DTO field is added.

Topology remains O(V + E) in CPU and memory for a fixed number of passes; binding
analysis is separately bounded. Check context between traversal steps on the IR
path. `topology.Validate` currently wraps `ValidateView` with Background for
synchronous authoring; T07 does not require a cross-service context API refactor.
No cycle enumeration, graph expansion, all-path search or filesystem/SQLite/ADB
access is needed.

### 3.2 Diagnostic parity

| Failure                                    | Editor Graph path              | IR admission path                        | Code/message                                                          |
| ------------------------------------------ | ------------------------------ | ---------------------------------------- | --------------------------------------------------------------------- |
| Incoming Start                             | `["edges",i,"targetNodeId"]`   | `["runtimeIr","edges",i,"targetNodeId"]` | START_NODE_HAS_INCOMING_EDGE; `Start node cannot have incoming edges` |
| Direct self-edge or filtered DFS back-edge | `["edges",i]`                  | `["runtimeIr","edges",i]`                | GRAPH_CYCLE_DETECTED; `Graph contains an uncontrolled cycle`          |
| First-use output unavailable               | Existing consumer binding path | Existing consumer inputs path            | NODE_VALUE_BINDING_INVALID, current safe message                      |
| Invalid derived IR minimum                 | Not source input               | `["runtimeIr","minimumRuntimeVersion"]`  | RUNTIME_IR_MINIMUM_VERSION_INVALID, current safe message              |
| Build below effective requirement          | Not source input               | `["runtimeIr","minimumRuntimeVersion"]`  | RUNTIME_VERSION_UNSUPPORTED, current safe message                     |

Cycle/incoming-Start findings include the original edgeId and target nodeId.
Keep final deterministic sorting, truncation and current error categorization.
Distinct ordinary errors may coexist; deduplicate only the incoming-Start pass
and explicit-self versus DFS duplicate. Do not suppress invalid port/config
errors merely because the cycle is controlled.

## 4. Local compilation and independent IR compatibility

### 4.1 Effective minimum

Use the same named core minimum in compilation and admission:

```text
effectiveMinimum = highest trusted referenced Node Definition minimum
if graph contains a directed cycle:
    effectiveMinimum = maxSemVer(effectiveMinimum, 0.2.0)
```

Reuse `ir.CompareVersions`/the current compiler wrapper. A Switch in an acyclic
graph does not imply loop support; edge order and multiple incoming edges do not
imply a cycle. A higher definition minimum, including 0.10.0, wins numerically.
If invalid topology has findings, it still fails regardless of the version field.

### 4.2 Local compiler

After normal source validation, build one IR node per source node and retain
edges exactly in the current order. Preserve policies/defaults, bindings,
capability union and inputSchema. Omit all editor metadata. No copied loop body,
synthetic node/edge, iteration counter or new capability is added. On invalid
source retain `validation: INVALID` and null runtimeIr; do not return partial IR.

The compiler may emit a valid IR with minimum 0.2.0 while the running agent still
reports 0.1.1. Compilation establishes the source contract, not current local
executability. Studio must use the existing run compatibility response and avoid
claiming that compile success means an actual loop was executed.

### 4.3 IR admission must not trust source validation

Derive cycle presence from the admitted IR's own nodes and edges. Include its
core minimum in `compatibility`, preserving the current **exact derived minimum**
contract: a caller cannot understate or arbitrarily overstate that field to change
behavior. Preserve capability equality and trusted type/runtimeHandler checks.

| IR minimum           | Effective minimum        | Injected/current build | Expected validation                                                        |
| -------------------- | ------------------------ | ---------------------- | -------------------------------------------------------------------------- |
| 0.2.0                | 0.2.0                    | 0.2.0                  | Valid if other contracts/inputs/handlers are valid                         |
| 0.1.0                | 0.2.0                    | 0.2.0                  | Invalid minimum, even though this build could support the graph            |
| 0.2.0                | 0.2.0                    | 0.1.1                  | Unsupported build; RUNTIME_INCOMPATIBLE with RUNTIME_VERSION_UNSUPPORTED   |
| 0.1.0                | 0.2.0                    | 0.1.1                  | Both minimum and build findings; current semantic-error precedence applies |
| 0.3.0                | 0.3.0, due to definition | 0.2.0                  | Unsupported build                                                          |
| Current node minimum | Same, acyclic graph      | Compatible build       | Existing acceptance unchanged                                              |

Do not compare the installed build only to the client-declared version: a
tampered low field would otherwise bypass the loop requirement. Preserve existing
no-admission/no-dispatch semantics on invalid content and the current distinction
between VALIDATION_FAILED and RUNTIME_INCOMPATIBLE. No special HTTP version
endpoint or 0.2.0 bypass is needed.

Development starts and decrypted Product IR use the same validator. Product
package manifest minimum must also satisfy its IR minimum through existing
package/IR consistency checks; T07 does not change encryption, leases or package
contents. Do not reinterpret development diagnostics as permission to disclose
raw Product graphs or node logic.

## 5. First-use output safety

Keep existing `reachableWithoutSuccess` with a visited set and cache per producer.
Removing the producer's success edge and reaching the consumer proves a bypass,
even on a graph with a return edge. The first Switch in a while-style loop cannot
read a body output that has not yet succeeded. A body-first Switch can read that
body's required output after its success edge. Error bypasses and self NODE_OUTPUT
references remain invalid; existing field/type requirements still apply.

There is no producer-before-consumer array-order rule, topological sort or
“the previous iteration will supply it” exception. Retain variable binding
semantics without checking declaration/existence. Dynamic output freshness and
failed revisit invalidation belong to T08, not this validator.

Keep existing authoring-versus-IR binding paths and current collector behavior
when topology is invalid. Full compile parity uses valid-topology cases to pin
binding errors without inventing unrelated diagnostic parity requirements.

## 6. Safe rollout before T08

This section records the T07-only delivery boundary. T08 has now implemented
repeated execution and raised buildinfo/Makefile defaults to 0.2.0. The old-build
rejection remains covered by injected 0.1.1 admission tests; the public API test
now verifies actual loop execution and Pause/Resume/Cancel on 0.2.0. Do not apply
the temporary 0.1.1 hold below to a completed T08 build.

### 6.1 T07 build policy

The current runner's `Visited` guard and `validContinuation` reject returns to
already visited nodes. Therefore T07 must not bump normal `buildinfo.Version` or
Makefile VERSION to 0.2.0 yet. Leave their current 0.1.1 defaults and existing
runtime-info wire shape. Normal public run admission rejects correctly compiled
loop IR before creating a run or dispatching any node.

For acceptance only, instantiate `runtimeir.New(catalog, handlers, "0.2.0")`, as
existing tests already inject build versions. This checks compatibility/contract
logic and must not be reported as real repeated-execution proof. Do not publish
a 0.2.0 binary by overriding linker flags solely to bypass this boundary.

No new transitional feature flag, stored capability bit, admission toggle or
runner edit is needed. This is a task/release ordering boundary, not a permanent
product mode. A user-built executable with a falsified higher version is outside
this truthful-build guarantee, just as manually falsified version metadata is
today; T08 must land before distributing a loop-capable build.

### 6.2 T08 release handoff

When repeated visits, output freshness and controls pass T08 acceptance:

- raise both `internal/buildinfo/info.go` and Makefile's default to 0.2.0;
- verify admission receives `buildinfo.Current()` and runtime-info reports it;
- align runnable smoke/demo entrypoints that still hard-code 0.1.0 with the
  actual build source, without rewriting historical fixture version assertions;
- test a real finite loop and Cancel on a forever loop before claiming support.

T07 completion is validation/compiler parity with safe old-build rejection.
The assignment plan and T01 now assign actual version advertisement to T08;
this explicitly replaces their earlier T07-bump wording. The first loop-capable
release remains 0.2.0. T09/T11 retain integration/overnight ownership.

## 7. Focused acceptance and T06 fixture handoff

Honor the delivery preference for a few acceptance checks. Reuse the existing
parity/topology/compiler/IR test files and registered test handlers; no new
benchmark harness, real-device fixture or full API matrix is needed. Obtain the
repository-required test-scope approval before implementing test changes.

Copy [T06 loop-parity.json](../../a2matex-be/src/routes/workflow-validation/test/fixtures/loop-parity.json)
exactly to `internal/validation/testdata/loop-parity.json`. Record the source path
and SHA-256 in the parity test or fixture provenance note; do not depend on a
sibling Backend checkout at Go test runtime. Apply the documented omitNodes,
shallow per-ID nodeOverrides, extraNodes and optional complete edge replacement.
Use current installed equivalent Basic Node Definitions for source validation.

| Acceptance group                 | Small required checks                                                                                                                  |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Shared authoring/compiler parity | All eight T06 cases match full expected diagnostics and valid minimum; valid IR preserves nodes/edges and omits editor                 |
| IR compatibility                 | One valid controlled loop on injected 0.2.0; tampered low minimum; old build rejection; matching incoming-Start path with no duplicate |
| Bindings and ordinary graphs     | Body-first output valid, first-read invalid via shared cases; existing acyclic/cardinality fixtures remain unchanged                   |
| Safe delivery                    | Default build/runtime-info remains 0.1.1 at T07; public start with loop IR rejects before run admission/dispatch                       |

Use structural JSON comparison rather than raw object-key ordering when comparing
compiled JSON. Higher-version selection can reuse the existing compiler test
fixture override; do not mutate the real node catalog or generated embedded JSON
merely to test 0.10.0. Preserve existing auth and handler checks.

Run focused validation/IR/API acceptance first, then normal formatting/build/vet
and Windows cross-build. Expand tests only for an actual failure or uncovered
changed integration boundary. No storage migration, real ADB or user DB mutation
is required. Existing T04/T05 status should remain intact.

## 8. Manual API observation after implementation

Use the existing [local authentication guide](../components/a2matex-runtime/integration/local_authentication.md)
and [Studio integration guide](../components/a2matex-runtime/integration/studio.md).
Use the actual build's base URL/token; do not paste credentials into examples.
T06 Appendix A supplies a no-device Delay/Switch forever graph.

1. Send `POST /api/v1/workflow-validation` with only editorGraph. Expect VALID
   for the base controlled loop, using the existing raw Runtime response shape.
2. Send `POST /api/v1/workflow-compilation` with editorGraph and inputSchema.
   Expect VALID, four nodes/four edges and minimumRuntimeVersion 0.2.0. Copy that
   IR; changing editor names/descriptions must not affect emitted execution fields.
3. Turn Switch's rule edge into a direct self-edge and remove the now-unreachable
   body as the shared fixture does. Expect the single pinned cycle diagnostic.
   Add the incoming-Start fixture and check targetNodeId path/reference/message.
4. Inspect `/api/v1/runtime-info`: the normal T07 build still reports 0.1.1.
   Attempt a normal `/api/v1/runs` request with the valid loop IR and otherwise
   valid device/input shape. It must fail compatibility before device preflight
   or new admission. Reuse an API fixture if a local device is unavailable.
5. Do not force VERSION=0.2.0 and demonstrate execution here. Positive injected
   IR acceptance is test evidence; T08 is the first actual execution demo.

Existing request envelopes/content types/token headers remain as documented.
No SSE, history or run-action API change is necessary for T07. Publisher/customer
monitoring continues through the existing Development/Product privacy boundaries.

## 9. Definition of done and documentation updates

Verified on Linux on 2026-11-30:

- All eight Backend T06 fixture cases match complete validation/compilation
  responses, including diagnostic messages, paths and references. Valid graphs
  preserve node/edge order and omit editor metadata from IR.
- Independent IR admission accepts the controlled loop with injected 0.2.0,
  rejects a forged lower minimum and rejects a 0.1.1 build. The API check covers
  validation, compilation, unchanged runtime-info and 422 start rejection with
  no new records, device preflight or handler calls.
- Full `go test ./internal/validation/... ./internal/api` and focused race checks
  (`ControlledLoop|LoopCompilation`) pass. `make fmt`, `make build`, `go vet ./...`,
  `make build-windows-x64` and diff whitespace checks pass.

The copied fixture SHA-256 is
`3d9c41af7ef37caa684260b12c6b38a15349498ddebd23384837cea39de7c642`.
Existing historical topology expectations now include the additional incoming-Start
diagnostic where applicable; historical fixture files were not modified.
Native Windows execution, manual Studio/API runs and real-device loop behavior
were not exercised. The last item belongs to T08 and later execution acceptance.

T07 is complete when Editor Graph validation/local compilation match T06 fixtures,
IR admission independently enforces topology/core minimum and first-use contracts,
current public builds reject loops safely, and focused acceptance/build checks
pass. Record pending native Windows/manual API checks rather than claiming them.

During implementation update C3's cycle policy, Runtime IR compatibility rollout,
the existing Studio integration compatibility notes, this spec status and the
assignment board. Preserve shared code/message parity with Backend. No Backend
code change is expected; report a real divergence rather than silently changing
the approved fixture expectations.

T08 receives the validated graph with original return edges, increasing-sequence
storage support from T03 and bounded retention from T04/T05. It owns removing
once-only runner restrictions, current-output replacement/invalidation, per-visit
retries and control/authorization checks, then the real 0.2.0 version release.
T07 must not quietly implement those execution changes to make its demo run.
