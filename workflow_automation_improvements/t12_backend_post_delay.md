# T12 — Backend post-action delay contracts and compilation

## Overview

Publishers often need to let an Android screen settle after an action. Adding a
Delay node after every Tap makes an otherwise simple workflow hard to author.
T12 introduces optional `postDelayMs` on the common workflow node contract, so a
publisher can request a pause after that node succeeds without adding another node.

The Backend validates this field and preserves positive values in both draft and
frozen Submission compilation. It does not execute the delay. T13 implements the
Runtime wait and T14 adds Studio configuration. Existing `flow.delay` remains useful
and unchanged.

```mermaid
flowchart TD
    S[Source node with optional postDelayMs] --> V[Backend source validation]
    V -->|Invalid| X[Existing diagnostics; no executable IR]
    V -->|Valid| C[Shared live and frozen compiler]
    C --> I[IR v1; positive delay requires Runtime 0.3.0]
    I -. T13 implementation .-> R[Commit node success, then wait before successor]
    R -->|Deadline reached and execution permitted| N[Next node]
    R -->|Cancel or authorization expiry| P[Existing stop or parking path]
    U[Studio field; T14] -. Authors .-> S
```

**Status:** Backend implemented and focused acceptance verified on 2026-12-02.
Source paths and compiler behavior were checked against this implementation.
Runtime execution support remains T13; Studio configuration remains T14.
**Owner:** Backend. **Prerequisites:** [T01](t01_contracts_and_acceptance.md),
the existing compiler and the T11 measurement/release decision. Outstanding
real-device/native/sustained acceptance remains recorded separately; a compiler
change does not close those gates.

**Release decision:** Runtime **0.3.0** is the single target application version
for T12–T24. Do not bump it for each task. Earlier 0.2.0 loop evidence remains valid
for its recorded scope; 0.3.0 is not evidence that every planned feature is ready.

## 1. Scope and ownership

| T12 delivers                                                          | Owned elsewhere                                                                           |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Common Editor Graph node field and bounds                             | T13 Runtime source/IR parsing, compilation and waiting                                    |
| Runtime IR node schema and canonical compiler output                  | T14 Studio settings, serialization and persistence                                        |
| Feature-derived minimum Runtime version                               | Runtime build/default/smoke version update in T13; client bundle refresh with integration |
| Matching live and frozen compilation                                  | Existing Submission hashing, encryption and package building                              |
| Focused contract/compiler/frozen-source acceptance and parity fixture | Actual command spacing and lifecycle acceptance under T13/T23                             |

Reuse the existing validation/compiler modules. No new API, module, dependency,
Node Definition property, capability, targeting mode, Prisma field or migration.
The field is execution policy shared by all nodes, beside `timeoutMs`,
`retryPolicy` and `errorPolicy`; it is not an Android handler input.

## 2. Exact source and IR contracts

### 2.1 Editor Graph v1

Add this optional field to `EditorGraphNode`:

| Property         | Contract                                                              |
| ---------------- | --------------------------------------------------------------------- |
| Name             | `postDelayMs`                                                         |
| Type             | JSON number that is an integer                                        |
| Accepted range   | Inclusive `0..300000`, in milliseconds                                |
| Missing or zero  | No additional pacing                                                  |
| Positive value   | Wait after final successful completion, before its selected successor |
| Dynamic bindings | Not supported; the value is authored static policy                    |

Use a shared named maximum such as `WORKFLOW_NODE_MAX_POST_DELAY_MS = 300_000`
in `src/shared/constants/workflow-validation.constant.ts`. Both source and IR
schemas import it. Do not duplicate the numeric limit or reuse a timeout constant
merely because its value happens to match.

Accept `0`, `1`, `1000` and `300000`. Reject negative values, `300001`, fractions,
strings, booleans, null, arrays and objects. No coercion, rounding or clamping.
Keep the outer node contract strict and leave flexible `editor` metadata unchanged.

For example, this is one complete source node, not an entire graph:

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
  "editor": { "x": 200, "y": 0, "name": "Submit" }
}
```

`editor.postDelayMs` is presentation metadata and does not configure execution.
The supported field is directly on the node. Do not infer execution settings from
`editor`, `config`, `bindings` or Runtime `config.yaml`.

### 2.2 Runtime IR v1 and canonical encoding

Add optional `postDelayMs` with the same integer bounds to `RuntimeIrNode`.
Keep Editor Graph `schemaVersion: 1` and Runtime IR `formatVersion: 1`.
Use application-version compatibility for this additive feature; do not introduce
another IR format, handler version or catalog capability.

| Source value | Compiled node                    |
| ------------ | -------------------------------- |
| Absent       | Property omitted                 |
| `0`          | Property omitted                 |
| `1..300000`  | Exact positive integer preserved |

The IR schema accepts zero for cross-platform contract consistency, but Backend
compiler output always omits zero. Do not set `.default(0)` in a way that inserts
zero into every parsed compiled node. Zero and absent inputs compile to identical
IR when the rest of the source is equal.

The source example produces this node projection; the effective timeout comes
from the actual referenced definition, rather than a new delay-specific default:

```text
id/type/runtimeHandler/config/inputs: existing mapping
timeoutMs/retryPolicy/errorPolicy: existing effective policy
postDelayMs: 1000
editor: omitted
```

Preserve existing authored node/edge order, inputs, targeting, capability order
and output contracts. Do not insert synthetic Delay nodes or rewrite graph edges.

## 3. Minimum Runtime version

Add a compiler constant such as
`RUNTIME_IR_POST_DELAY_MINIMUM_VERSION = '0.3.0'`.

Derive the result as the numerically compared maximum of:

1. Referenced Node Definition minimum versions.
2. The existing controlled-loop minimum `0.2.0`, when the graph contains a cycle.
3. `0.3.0`, when any source node has `postDelayMs > 0`.

| Workflow                                                      | Expected minimum, assuming ordinary definitions require 0.1.0 |
| ------------------------------------------------------------- | ------------------------------------------------------------- |
| Acyclic, no delay or only explicit zero                       | `0.1.0`                                                       |
| Controlled loop, no delay or only explicit zero               | `0.2.0`                                                       |
| Acyclic or cyclic with positive post-delay                    | `0.3.0`                                                       |
| Positive delay and a referenced definition requiring `0.10.0` | `0.10.0`                                                      |

The target shipped build and a workflow's minimum requirement are different.
Do not force every compiled workflow to require 0.3.0, lower a higher definition
minimum, change historical loop fixtures to 0.3.0, or compare versions as strings.

For simplicity the feature floor applies to any preserved positive field,
including End. End ignores the wait because it has no successor, but its encoded
field still requires a decoder that understands it. No compiler optimization or
extra End-only validation is needed.

T12 must not advertise a handler, seed a live catalog, or change Runtime binaries.
T13 updates the Runtime build/default and demo version sources to 0.3.0 alongside
actual support. T14 aligns Studio's target/bundle integration. T15–T24 keep that
application version and advertise only features actually implemented so far.

## 4. Execution semantics handed to T13

These are contracts T12 must encode consistently; Backend does not run timers.

| Situation                                       | Required interpretation                                                                                        |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Successful action or flow node with a successor | Commit success/output/next position, publish confirmed RAM effects, then wait before dispatching the successor |
| Switch success                                  | Wait before its chosen rule/default successor; Switch need not have a port named `success`                     |
| Failed attempt eligible for retry               | Apply existing retry delay; do not also apply post-delay                                                       |
| Final failure, including handled error route    | No success post-delay; preserve existing failure/error routing                                                 |
| Delay node                                      | Its requested duration runs normally; configured post-delay is additional                                      |
| End/no successor                                | No post-delay wait                                                                                             |
| Repeated node visit                             | Apply its delay after each successful visit, not once per workflow                                             |
| Pause during post-delay                         | Retain its RAM deadline; paused time counts; Resume waits only the remainder                                   |
| Cancel or owner exit                            | Interrupt waiting and settle through existing lifecycle ownership                                              |
| Product authorization expiry                    | Fence successor dispatch and use existing authorization parking; do not repeat the completed action            |
| Process restart                                 | No old-run continuation; retain existing interruption behavior                                                 |

Post-delay is outside the completed attempt's timeout and retry budget. It does
not change a committed SUCCEEDED result into TIMED_OUT or create another attempt,
node event, database row or transaction solely to represent the wait. It is pacing,
not proof that the app has navigated or a business operation succeeded; Wait
Element and explicit verification remain separate features.

Example: five Tap nodes each with `postDelayMs: 1000` add approximately five
seconds of settling time per loop, in addition to command/checkpoint costs. A
single Delay node after the fifth Tap still represents a pause between batches.

## 5. Source map and implementation sequence

All application paths below are relative to `a2matex-be/`.

| Existing file                                                           | Required change                                                                                     |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `src/shared/constants/workflow-validation.constant.ts`                  | Add the shared post-delay maximum                                                                   |
| `src/routes/workflow-validation/workflow-validation.model.ts`           | Add optional bounded static field to `EditorGraphNode`; inferred types follow automatically         |
| `src/routes/workflow-compiler/workflow-compiler.constant.ts`            | Add named 0.3.0 feature minimum; retain existing loop minimum                                       |
| `src/routes/workflow-compiler/workflow-compiler.model.ts`               | Accept optional bounded field on strict `RuntimeIrNode` without default insertion                   |
| `src/routes/workflow-compiler/workflow-compiler.service.ts`             | Preserve positive values in `buildRuntimeIr`; include feature minimum in existing version reduction |
| `src/routes/workflow-validation/test/workflow-validation.model.spec.ts` | Extend common-policy boundary checks                                                                |
| `src/routes/workflow-validation/test/editor-graph.validator.spec.ts`    | Extend existing real compiler tests for canonical encoding, diagnostics and version derivation      |
| `src/routes/submission/scan/test/submission-scanner.service.spec.ts`    | One focused frozen-source case proving the shared compiler preserves the field                      |

Implement constants/schema first, then compiler mapping/version derivation, then
the focused acceptance groups below. Reuse existing fixtures and test doubles.
Do not introduce a second post-delay validator or compiler service.

Inspection confirmed `ProjectDraft` already stores source as JSON. The scanner's
`compileFrozenSource` calls `compileValidatedWorkflow`; keep that shared path.
Production changes in draft persistence, scanner, hashing or package-builder
modules are unnecessary unless a focused check exposes a field-dropping boundary.
Report such a defect before expanding implementation scope.

## 6. Frozen source, hashes and Product packages

The cloud authoring cache is not executable authority. Submission must continue
to compile the frozen source and referenced definitions, not a newer draft or an
uploaded cached Runtime IR. Positive post-delay must survive that same compiler.

Use `finalizeWorkflowRevisionContentHash` unchanged. It hashes the existing source
and Runtime IR envelope, so changed positive delay semantics change finalized
content naturally. Do not remove the policy before hashing or create a separate
delay hash. Source graphs with absent versus explicit zero can still have distinct
revision hashes because the source is part of that envelope, even though their
compiled IR is identical.

Existing encryption and package building receive the finalized IR unchanged.
There is no new ZIP member, manifest field, lease claim, key operation or package
layout. Do not rewrite already finalized revisions, releases or stored hashes.

## 7. APIs and failure behavior

Existing endpoints retain their routes, authentication and envelopes:

| Boundary                                          | Expected behavior                                                                                                        |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `POST /api/v1/workflow-validation`                | Valid field participates in existing checks; invalid node policy returns the normal HTTP 200 INVALID diagnostic envelope |
| `POST /api/v1/projects/{projectId}/draft/compile` | Read saved draft; successful result includes positive policy and derived minimum; preserve `sourceDraftVersion`          |
| Submission frozen compiler                        | Same accepted/rejected contract and compiled policy using frozen source                                                  |

Use the configured API prefix if different. A malformed outer request still
follows existing HTTP validation; do not convert transport errors into graph
diagnostics. Invalid policy uses existing `EDITOR_GRAPH_CONTRACT_INVALID` with
path `['nodes', nodeIndex, 'postDelayMs']`. Preserve diagnostic ordering/caps and
normal compile failure envelopes; return no successful partial IR.

No controller DTO duplication, new permission, new endpoint or authentication
policy change is required. Compilation never waits for the authored delay and
never invokes ADB.

## 8. Efficiency, security and storage

- Perform constant-time bounds checks per node. Reuse the current node mapping
  and minimum-version reduction; no nested graph traversal or per-node query.
- Continue batch loading definitions. Source and compiled payload limits remain
  unchanged and include the new field's bytes.
- Keep constant values and source-derived policy separate; a workflow cannot
  configure executable paths, shell arguments or the host scheduler.
- Preserve existing safe diagnostic/logging conventions. Do not log complete
  workflows, bindings, credentials or encrypted/plaintext Product content.
- No database migration, backfill, live catalog publication or real-device action
  is part of T12. Retention budgets and SQLite durability stay unchanged.

## 9. Focused automated acceptance

Use four small groups in existing suites; agree implementation-time test scope
before adding fixtures/tests. This specification itself authorizes no test run or
application-code change.

| Group                         | Required observations                                                                                                                                                                                                                                                                                                               |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A — Field contract            | Missing/0/1/1000/300000 accepted; negative/300001/fraction/string/bool/null rejected. Existing error path and strict unknown execution fields preserved; editor metadata stays flexible.                                                                                                                                            |
| B — Compile and version       | Missing and zero compile to identical IR; positive value appears exactly once on the correct node. Acyclic positive and loop positive require 0.3.0; zero-only loop stays 0.2.0; higher 0.10.0 minimum wins. Preserve edges, bindings, capabilities and schema/format 1. Include a positive End field and explicit Delay-node case. |
| C — Frozen source             | Compile a frozen graph with positive delay while the live draft/cache differs; the frozen value and 0.3.0 floor win. Existing hash finalization includes it, and compilation performs no timer, device command or extra persistence.                                                                                                |
| D — Parity handoff/regression | Extend a small reusable fixture for absent/zero/positive/invalid and loop cases with exact expected IR or ordered diagnostics; existing validation/compiler/scan suites and unaffected loop fixtures pass. T13 consumes the same expectations.                                                                                      |

Reuse the current pure compiler construction and mocked repository boundary so
tests do not accidentally import live Prisma/environment initialization. Store
any new shared fixture under the existing validation test fixtures directory;
do not copy a second standalone compiler test framework.

Suggested verification, scoped to touched suites:

```bash
npx vitest run src/routes/workflow-validation/test/workflow-validation.model.spec.ts src/routes/workflow-validation/test/editor-graph.validator.spec.ts src/routes/submission/scan/test/submission-scanner.service.spec.ts
npm run build
npm run lint
git diff --check
```

No live database or Android device is necessary. Broader checks are justified by
an actual failure or additional affected boundary, not by this field alone.

## 10. Manual preparation and observable acceptance

Use an existing development Project and its normal authenticated draft-save flow.
Do not seed or migrate a customer database for this check.

1. Start with a previously valid Start → Tap → End graph and valid input schema.
   Add `postDelayMs: 1000` directly to the Tap node; retain all other fields.
2. Send `{ "editorGraph": <that graph> }` to Backend workflow validation. Expect
   the existing VALID result, with no run, ADB command or artificial one-second wait.
3. Save that graph/input schema through the existing ProjectDraft API, using its
   current version/conflict protocol. Call the existing draft compile endpoint.
4. Inspect the successful response: Tap's IR contains `postDelayMs: 1000`, minimum
   is at least 0.3.0, source version matches the saved draft, and editor data is absent.
5. Replace the field with zero, then remove it. Recompile each saved draft. IR
   omits the field in both cases; otherwise equal inputs produce equal IR.
6. Use `-1`, `300001`, `1.5` and `"1000"` in validation requests. Expect INVALID
   at the Tap field path, no successful compilation and no silently coerced value.
7. Add a valid controlled return edge through Switch. Positive delay still requires
   0.3.0; removing it leaves the original loop requirement, unless definitions demand more.
8. For a prepared Submission test fixture, compare frozen-source compilation with
   its final IR/hash. A later draft edit cannot replace the frozen delay value.
   Do not create/publish a real paid Release just to prove this compiler field.

T12 acceptance is compile-time. Do not instruct users to execute this new IR on
the current 0.2.0 Runtime or claim physical command spacing before T13 passes.

## 11. Platform handoff and completion gate

| Owner         | Handoff                                                                                                                                             |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Runtime / T13 | Same node field/bounds/zero omission, shared parity expectations and feature-derived 0.3.0 floor; implement cancellable wait and saved RAM deadline |
| Studio / T14  | Node-level execution setting labelled in milliseconds, default zero; preserve through copy/paste/save/load/serialization; target Runtime 0.3.0      |
| Launcher      | No new download, authorization or run-request field; pacing travels inside the compiled protected workflow                                          |
| QA / T23      | Check observed action ordering, loop pacing, Pause/Resume, Cancel, expiry and storage/resource behavior on the actual build                         |

T12 is complete only when the schemas, live/frozen compiler, focused acceptance
and reusable parity expectations are delivered, relevant checks pass, and the
existing Backend workflow-validation/revision documentation describes the
implemented field and minimum. Update this spec and the assignment board with
evidence; do not mark T13/T14 or the whole 0.3.0 feature set complete with it.

Deferred: dynamic delay bindings, global defaults, bulk-edit UI, handler-specific
delays, selector polling, publisher messages, Wait Variable, automatic updates
and resume after process restart.

## 12. Implementation and verification evidence — 2026-12-02

Delivered the shared maximum, strict optional source/IR fields, positive-only
compiler mapping and numeric feature-version reduction in the existing five
production files from section 5. The scanner continues using the shared compiler;
no scanner, hash, persistence, controller or package-builder production change
was necessary.

The reusable [Backend parity fixture](../../a2matex-be/src/routes/workflow-validation/test/fixtures/post-delay-parity.json)
contains contract-authored source and expected IR templates for acyclic and
controlled-loop graphs, plus ten cases covering omission, zero, positive/boundary
values, End, loops, higher minimums and invalid input. Its description specifies
the case overlays so T13 can consume identical expectations without generating
expected results from either compiler.

| Check                                      | Result                                                                                                                                  |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| Three touched Vitest suites from section 9 | **178 tests passed**, including source/IR bounds, exact compiled fixtures, live draft version/batch reads and frozen-source/hash checks |
| `npm run build`                            | Passed                                                                                                                                  |
| `npm run lint`                             | Passed with existing warnings outside the edited files; no T12 finding                                                                  |
| Formatting and diff hygiene                | Checked on touched files                                                                                                                |

The frozen-source acceptance uses the existing serialization/snapshot boundary
and verifies that changing the author's separate graph cannot replace the frozen
policy, compilation never calls the live draft service, and the existing hash
finalizer seals the produced IR. This is controlled service evidence, not a live
database, cloud/API deployment or real package execution claim.

No live database, migration, catalog seed, Runtime binary, Studio or Launcher code
was changed. HTTP/manual checks from section 10, physical command-spacing tests
and native-host acceptance were not run; the latter require the T13 integration.
