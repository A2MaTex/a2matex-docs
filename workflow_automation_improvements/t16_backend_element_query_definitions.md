# T16 — Backend Read Text and Check Element contracts

## Overview

T16 adds the Backend catalog definitions for **Read Text** and **Check Element**,
so Studio, workflow validation, compilation and frozen product revisions agree on
their inputs and outputs. The Backend validates contracts; it does not contact
Android or determine whether a resource ID currently exists.

[T15](t15_shared_android_element_queries.md) already supplies the Runtime's
one-shot XML query adapter. T17 implements Read Text; T18 implements the combined
Check Element handler. Check Element replaces the separately proposed Exists and
Wait Element nodes: it can check once or wait with a **2-second gap after each
completed unsuccessful probe**. T19 provides Studio configuration and output
selection. Runtime remains **0.3.0** through T24.

```mermaid
flowchart TD
    D[T16 source definitions] --> V[Existing catalog contract validation]
    V -->|Invalid system definition| X[Internal contract failure]
    V --> C[Existing authoring validation and compiler]
    P[Publisher Editor Graph and input schema] --> C
    C -->|Invalid publisher input| E[Existing validation diagnostics]
    C --> I[Typed Runtime IR and frozen definition snapshot]
    I -.-> R[T17 and T18 Runtime handlers]
    R --> Q[T15 implemented XML query adapter]
    Q --> O[Text or exists result]
    O --> S[Existing bindings and Switch]
    D -.-> G[Manual catalog publication gate]
    G -.-> U[T19 Studio forms; requires matching handler build]
```

**Status:** Backend source implemented and focused acceptance verified on
2026-12-03. Database publication, Runtime handlers and Studio integration remain
pending. See section 10 for evidence.
**Owner:** Backend. Live publication requires separate authorization and a
Runtime build implementing both handlers.

## 1. Scope and existing integration gap

Add two entries to the existing Android definitions, shared policy constants,
focused tests and a reusable Runtime parity fixture. Reuse current binding,
compilation, hashing, snapshot and catalog-publication paths. There is no new
module, endpoint, DTO family, dependency, capability, Prisma schema or migration.

One small schema change is necessary: ordinary `NodeObjectSchema` currently
allows camel-case field names but rejects `selector_id`. Targeting schemas
already allow that name. Publishing a plain query input without fixing both
definition validation layers would fail before workflow compilation.

Export a `NodeInputObjectSchema` from `node-definition.model.ts`, using the
existing targeting-input field-name pattern `^[a-z][a-zA-Z0-9_]*$` and the same
object-schema factory. Reuse it for ordinary `inputSchema`, targeting binding
schemas, and `WorkflowNodeDefinition.inputSchema` in
`workflow-validation.model.ts`. Preserve maximum name length, declared/required
checks and strict object structure. Leave config/output `NodeObjectSchema` rules
unchanged. Do not widen every field-name pattern or add a special target mode
just to permit this one already established input name.

## 2. Exact node definitions

### 2.1 Common metadata

| Property        | Both definitions                                                                          |
| --------------- | ----------------------------------------------------------------------------------------- |
| Category        | `NodeCategory.ANDROID`                                                                    |
| Runtime minimum | `0.3.0`                                                                                   |
| Handler         | Exactly the node type                                                                     |
| Config          | Existing strict empty object schema; no `targetMode`                                      |
| Ports           | Existing `success` and `error`; no true/false ports                                       |
| Capability      | Existing `NodeCapability.ANDROID_DEVICE_CONTROL` only                                     |
| Binding kinds   | Existing five kinds: LITERAL, WORKFLOW_INPUT, NODE_OUTPUT, FLOW_VARIABLE, GLOBAL_VARIABLE |
| Extra fields    | Rejected by current strict input/config/output contracts                                  |

Reuse `SELECTOR_ID_FIELD` in `android-node-definitions.ts` without modifying its
existing action behavior. It is a string with exact pattern
`^[^\\s:]+:id/[^\\s/]+$`. Examples are `com.example:id/balance` and
`org.example.app:id/submit`. No trimming, partial matching, XPath, text selectors,
OCR or JSON selector objects are accepted by these Runtime input contracts.

Querying is covered by the existing sensitive device-control capability. Do not
claim it captures image pixels or add the screenshot capability. A dedicated UI
inspection permission can be considered separately; it is not needed for this
MVP definition change.

### 2.2 Read Text

| Property                | Value                                                             |
| ----------------------- | ----------------------------------------------------------------- |
| Type / runtimeHandler   | `android.read_text`                                               |
| Name                    | `Read Text`                                                       |
| Description             | Read exposed text from one visible Android element by resource ID |
| Default attempt timeout | Existing `DEFAULT_ANDROID_NODE_TIMEOUT_MS`, 30000 ms              |
| Input                   | Required `selector_id` string                                     |
| Output                  | Required `text` string                                            |

Exact input/output schema shapes:

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "selector_id": { "type": "string", "pattern": "^[^\\s:]+:id/[^\\s/]+$" }
    },
    "required": ["selector_id"],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": { "text": { "type": "string" } },
    "required": ["text"],
    "additionalProperties": false
  }
}
```

At execution, exactly one visible match succeeds. Empty/missing `text` attributes
produce `""`; missing matches and multiple visible matches fail. There is no
fallback to content description or descendant text, whitespace trimming or
currency/number conversion. Existing Runtime output/variable budgets still
apply; do not introduce silent truncation or another string limit in this task.

### 2.3 Check Element

| Property                | Value                                                                  |
| ----------------------- | ---------------------------------------------------------------------- |
| Type / runtimeHandler   | `android.check_element`                                                |
| Name                    | `Check Element`                                                        |
| Description             | Check once or wait for a visible Android element by resource ID        |
| Input                   | Required `selector_id`; optional integer `waitMs`, 0..300000 inclusive |
| Missing wait            | Effective zero, one fresh probe                                        |
| Output                  | Required `exists` boolean                                              |
| Default attempt timeout | 330000 ms, derived as described in section 3                           |

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "selector_id": { "type": "string", "pattern": "^[^\\s:]+:id/[^\\s/]+$" },
      "waitMs": {
        "type": "integer",
        "minimum": 0,
        "maximum": 300000,
        "default": 0
      }
    },
    "required": ["selector_id"],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": { "exists": { "type": "boolean" } },
    "required": ["exists"],
    "additionalProperties": false
  }
}
```

The default is authoring metadata and the Runtime handler's omission rule.
Current compilers preserve bindings; they do not materialize optional input
defaults. Keep that behavior: omitted wait stays omitted in source/IR; explicit
zero remains an explicit binding. T18 must default only an absent resolved
`waitMs`, never null or another invalid supplied value. No generic compiler or
binding-resolver default-injection feature is required.

Accept integer-valued JSON numbers, including `1000.0`/`1e3`; reject string
`"1000"`, boolean, null, negative, fractional and oversized values. A malformed
literal produces the current binding diagnostic, not a silently coerced value.

## 3. Timing constants and timeout ownership

Add named constants under the existing `node-catalog.constant.ts`:

```text
ANDROID_ELEMENT_QUERY_MIN_RUNTIME_VERSION = '0.3.0'
MAX_ANDROID_ELEMENT_WAIT_MS = 300_000
DEFAULT_ANDROID_CHECK_ELEMENT_TIMEOUT_MS =
    MAX_ANDROID_ELEMENT_WAIT_MS + DEFAULT_ANDROID_NODE_TIMEOUT_MS
```

Read Text uses the existing 30-second Android timeout. Check Element's default
is 330 seconds: the maximum supported five-minute search plus the existing
30-second allowance. This avoids silently cutting off longer valid searches
with the ordinary 30-second default and requires no dynamic timeout derivation
in the compiler. It remains below the existing 600000 ms node-timeout maximum.

T18 applies an internal **30-second maximum per capture**, reusing the existing
Android timeout value in the Runtime constants layer. This keeps `waitMs: 0`
bounded to one capture rather than allowing a stalled ADB call to consume the
full 330-second default. It is not a public input or another catalog setting.

| Clock/policy                  | Meaning                                                                                                        |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `waitMs`                      | Search window measured monotonically from handler entry; zero has the special single-probe meaning             |
| Existing compiled `timeoutMs` | Overall attempt deadline established by the current invoker                                                    |
| Internal capture cap          | At most 30000 ms per query; also bounded by search deadline when positive, and by the overall attempt deadline |
| Internal probe gap            | 2000 ms after an unsuccessful completed query, capped by remaining search/attempt time                         |

The search window includes capture/read/cleanup/parsing, not just the pauses.
The first probe starts immediately. No catch-up or overlapping probes. A valid
zero result from a completed query permits waiting for the next probe; a failed
query does not.

Publishers may explicitly choose a shorter overall `timeoutMs`. Preserve current
compiler behavior: use the authored value or the definition default, without
clamping or silently extending it. If it expires before the search finishes,
the normal node-timeout outcome wins. No new cross-field source validator is
needed, especially when `waitMs` comes from a runtime binding.

These values are policy bounds, not a capture-speed SLA. They do not guarantee
that an Android hierarchy can be collected within any particular search window.

## 4. Search-expiry and error contract for T18

T16 fixes these externally observable semantics; T18 implements them using T15.
Only a valid no-match query completed **before** the positive search deadline
establishes a confirmed absence observation. Keep only that fact, not a history
of XML trees. A match is accepted only before that deadline and while the
overall attempt remains live.

| Situation                                                                                                | Result                                                                             |
| -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Zero wait, one valid capture with any visible match                                                      | Successful `exists: true`                                                          |
| Zero wait, one valid capture with no visible match                                                       | Successful `exists: false`                                                         |
| Positive wait, visible match observed before search expiry                                               | Successful `exists: true` immediately                                              |
| Search expires while waiting between probes, with a prior valid no-match result                          | Successful `exists: false`                                                         |
| Search expires during a later capture, with a prior valid no-match result and overall attempt still live | Cancel that probe; discard partial/late data and return successful `exists: false` |
| Search expires before any valid capture has completed                                                    | `COMMAND_TIMED_OUT`; no evidence of absence, so no boolean output                  |
| Capture hits its own 30-second cap before search/attempt expiry                                          | `COMMAND_TIMED_OUT`, even if an earlier capture was absent                         |
| ADB unavailable/disconnected, dump/read failure or malformed XML                                         | Existing classified error, even after an earlier absent result                     |
| Overall attempt deadline expires                                                                         | Existing node-timeout error; it must never become successful false                 |
| User Cancel, owner stop or existing authorization cancellation                                           | Existing lifecycle/control outcome; no query output or further probe               |

Distinguish a query cancelled **by search-window expiry** from genuine capture
failure. Only that internal search-expiry cancellation can use the confirmed
absence rule. Do not catch every `DeadlineExceeded` and return false. Check the
parent attempt/control deadline before accepting any successful output; discard
late matches. The existing invoker's post-handler checks remain authoritative.
If deadlines coincide, attempt/control expiry wins. Otherwise search expiry takes
precedence over an equal per-capture deadline; an earlier capture deadline is a
capture timeout, not normal absence.

Both boolean outcomes use the `success` port. Publishers route `exists` into
Switch to select found/not-found behavior; the `error` port is for actual node
failure. A publisher message claiming an element was found must be placed on the
verified-true branch, not merely on Check Element's successful attempt.

Retries remain retries of a failed invocation; polling is internal to one
attempt. Preserve node-boundary Pause semantics and prompt cancellation. T13
post-delay applies after either successful boolean result and remains separate
from the internal two-second gap. T15's cancellation/cleanup policy is unchanged.

## 5. Source bindings, compilation and frozen snapshots

These are complete node fragments, not full graph requests:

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
    "selector_id": {
      "kind": "WORKFLOW_INPUT",
      "inputName": "submitResourceId"
    },
    "waitMs": { "kind": "LITERAL", "value": 10000 }
  },
  "errorPolicy": "STOP",
  "editor": { "x": 400, "y": 0 }
}
```

Use the existing five binding kinds and generic declared-input validation for
both inputs. Required-field checks, producer-output declarations and successful
first-use reachability stay unchanged. The Backend cannot verify current device
state or RAM variable values. Runtime resolves dynamic values and enforces their
types/ranges before querying.

Compilation remains generic: `kind` becomes `source` inside IR `inputs`, config
stays empty, timeout defaults come from the definition, and node/edge order is
preserved. Either node derives a minimum Runtime version of at least 0.3.0;
higher referenced node minima still win. Editor Graph 1 and Runtime IR 1 remain
unchanged. No extra polling fields or query results are compiled into IR.

Read Text's `text` can feed Input Text or Set Variable; Check Element's `exists`
can feed Switch or Set Variable. Reject unknown output fields, boolean-to-text
connections and references not allowed by existing first-use rules. Checking an
element and then reading it are separate observations; compilation cannot
guarantee the element remains present for the second action.

The same definition and input-model support must work for live catalog
validation and frozen submission scanning/compilation. Keep snapshots complete,
including optional wait metadata, output schema, capability, timeout and minimum
version. Do not replace a frozen definition with the latest catalog to make it
parse. Malformed system definitions remain internal contract failures rather
than publisher diagnostics.

## 6. Implementation map

Paths are relative to `a2matex-be/`.

| Source                                                                   | Required change                                                                      |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `src/routes/node-catalog/node-catalog.constant.ts`                       | Named version, maximum wait and derived default Check timeout                        |
| `src/routes/node-catalog/definitions/android-node-definitions.ts`        | Two definitions reusing selector, empty schemas, ports, binding kinds and capability |
| `src/routes/node-catalog/node-definition.model.ts`                       | Export/reuse input-only schema allowing the existing underscore field convention     |
| `src/routes/workflow-validation/workflow-validation.model.ts`            | Use the same input schema for the validation projection                              |
| Existing catalog/model/service/compiler tests                            | Focused contract, filtering/hash and live/frozen compilation evidence                |
| `src/routes/workflow-validation/test/fixtures/element-query-parity.json` | Reusable source/expected IR/error cases for T17/T18                                  |

`basic-node-definitions.ts` already combines Android definitions. Catalog output
DTOs already derive schemas from `NodeDefinitionContract`. Compiler and
submission scanner already use shared contracts: edit those production paths
only if tests reveal a concrete field-dropping/rejection gap. Do not add query
branches to the compiler, new repositories or a node-specific Backend service.

## 7. Focused acceptance and parity handoff

Agree on test additions before implementation. Prefer four acceptance groups in
the existing suites and one fixture, without a database/e2e harness expansion.

| Group                | Required proof                                                                                                                                                                                                                                                |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Definitions/models   | Both definitions parse through complete and projected models; exact types/ports/schemas/defaults/version/capability; input `selector_id` accepted, malformed field names rejected, config/output naming still unchanged                                       |
| Bindings/diagnostics | Required selector; valid full IDs and five binding kinds; missing wait accepted; literal zero/1/300000 accepted; wrong type, null, fraction, negative, 300001, unknown config/input/output and type-incompatible consumers rejected with existing paths/codes |
| Compiler/snapshot    | Read→Input Text and Check→Switch fixtures; empty config; exact explicit/default timeout; absent/explicit-zero wait preserved correctly; at least 0.3.0 minimum, higher minima respected; live and frozen-source compilation agree without mutating inputs     |
| Catalog/handoff      | Older Runtime versions filter out both definitions; compatible queries include them only when records are present; canonical hashes reflect additions while existing definitions remain unchanged; fixture is reusable without credentials or local paths     |

The parity fixture should contain two complete valid Editor Graphs with empty
or explicitly declared input schemas, expected IR and focused invalid variants.
Use UUID Switch rule IDs and the existing first-use rules. Include omission,
explicit zero, positive wait, dynamic selector/wait bindings, typed output use
and an explicit short attempt timeout. Keep handler-clock outcomes from section
4 as clearly labelled future T18 acceptance; Backend tests do not simulate ADB
or claim elapsed-time behavior.

Reuse the immediate compiler-repository mock boundary used by current pure
tests, so focused tests do not import real config/Prisma connections or require
a developer `.env`. Run touched suites, Backend build/lint and diff checks;
report unrelated baseline failures separately. No database seed, permission
seed, migration command or real-device command is required for T16 acceptance.

## 8. Publication and integration gate

Source definitions and fixtures can be implemented before handlers. Actual
`seed:node-catalog` publication is a separate authorized operation against a
named environment. This task must not execute it automatically. The publisher
reconciles the source list; do not add a speculative activation flag/table or
partial-sync system to bypass this release gate.

Before publishing the combined source list, have both T17 and T18 handlers,
matching Runtime catalog snapshots, `runtime-info.supportedNodes` entries and
their focused acceptance ready in the distributable 0.3.0 build. A version
string alone is not evidence of handler support. Existing T15-only builds remain
0.3.0 but do not execute either new node.

T19 consumes the normal catalog contract. Resource ID is a string field; **Wait
up to** defaults to zero and uses milliseconds with clear units. No target-mode
selector or public polling interval control is needed. Expose declared text and
boolean outputs in the existing picker. Explain that very short positive waits
may expire before a capture completes, and that the ordinary advanced timeout
can deliberately end a search early.

The catalog API remains `GET <API_PREFIX>/node-catalog?runtimeVersion=0.3.0`
with its existing authentication and `{ data, statusCode }` envelope. Manual
post-publication checks compare 0.2.0 and 0.3.0 filtered catalogs and inspect the
two schemas/defaults. Actual Read/Check execution and Studio UX are T17–T19;
Backend definition acceptance does not imply those integrations passed.

## 9. Efficiency, security and completion

Keep validation/compilation in the existing in-memory passes. No per-node
database lookup, device probe, new cache, queue or success log is needed. Hash
definitions through current canonicalization; do not manually stamp hash
strings. Protect screen text under the existing Runtime output/Product privacy
rules. No selector value or captured UI is sent to the Backend by these contracts
beyond publisher-authored workflow input already in the existing request.

**Complete when:** the two exact definitions parse through all required Backend
projections, focused tests/build/lint pass or baseline limitations are identified,
the Runtime parity fixture and publication handoff are ready, and docs/status
distinguish source implementation from database publication and Runtime/Studio
execution. No migration or live catalog publication is part of completion.

Deferred: T17/T18 Runtime code, T19 Studio code, additional read attributes,
OCR/image matching, Wait Variable, automatic publication and a persistent
Android-side inspection service.

## 10. Implementation and verification evidence

Added the two Android definitions and named version/wait/default-timeout constants.
Ordinary and targeting inputs now reuse `NodeInputObjectSchema`, including the
workflow-validation projection; config/output naming remains unchanged. The
Backend source catalog now contains 18 definitions. No compiler, controller,
repository, capability, dependency, generated schema or database migration change
was needed.

Four focused acceptance groups reuse existing test files. The new
`element-query-parity.json` contains two complete source graphs, their expected
IR and 22 cases for typed consumers, omitted/zero/bounded/dynamic wait values,
explicit timeouts, version derivation and existing diagnostic paths. Valid
vectors also pass the frozen-definition validation/compiler entry without
mutating source data. A stored-draft check confirms one catalog read and source
version preservation. Catalog tests verify filtering, stable older-version
hashes, deterministic publisher payloads and unchanged navigation hashes.

| Check                                                                                      | Result                                                        |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------- |
| Catalog and workflow-validation suites plus existing frozen-submission scanner regressions | 248 tests passed across 13 files                              |
| `npm run build`                                                                            | Passed                                                        |
| `npm run lint`                                                                             | Passed with 23 warnings outside touched files; no lint errors |
| Formatting, JSON examples and `git diff --check`                                           | Passed                                                        |
| Database publication/migration and device execution                                        | Not performed; not required for Backend source acceptance     |

The controller tests initially hit sandbox `listen EPERM`; rerunning the same
mock-backed suites with loopback permission passed. Test publisher logs use a
mock repository, not a live catalog seed. No `.env`, secrets, lock files,
Runtime/Studio code or user database data changed.

Runtime handoff uses the fixture's Read Text subset in T17 and its Check Element
subset in T18. Do not advertise a partial Check Element handler or infer query
execution support from an existing 0.3.0 version string. Real handler timing,
Android data and Studio interaction remain acceptance for their owning tasks.

## References

- [Shared query adapter and T15 evidence](t15_shared_android_element_queries.md)
- [Task sequence](../workflow_automation_improvements_plan.md#t16--backend-node-definitions-and-publication-contract)
- [Current Android definitions](../../a2matex-be/src/routes/node-catalog/definitions/android-node-definitions.ts)
- [Full definition contract](../../a2matex-be/src/routes/node-catalog/node-definition.model.ts)
- [Validation projection](../../a2matex-be/src/routes/workflow-validation/workflow-validation.model.ts)
- [Shared compiler](../../a2matex-be/src/routes/workflow-compiler/workflow-compiler.service.ts)
- [Frozen submission scanner](../../a2matex-be/src/routes/submission/scan/submission-scanner.service.ts)
