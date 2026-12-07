# Workflow automation improvements — implementation and assignment plan

## Overview

Deliver conditional/forever loops, node pacing, Android element queries and
publisher-written customer messages before returning to the protected-execution
roadmap. A forever loop must remain controllable without growing detailed history
or RAM indefinitely. Publishers should not have to duplicate action/delay nodes.

Reuse the existing EventRetention worker and its global 10,000-event window.
The missing storage work is completed-attempt retention and screenshot retention;
deleting an event does not delete either. Prepare and verify these before calling
forever execution ready. Keep run/device summaries; no seven-day purge is added.

```mermaid
flowchart TD
    C[T01 Contracts and budgets] --> B[T02 Measure current execution]
    B --> M[T03 Attempt identity migration]
    M --> A[T04 Attempt cleanup]
    A --> F[T05 Artifact cleanup]
    C --> V[T06-T07 Backend and Runtime validation]
    V --> R[T08 Repeated visits]
    M --> R
    F --> L[T09 Functional loop acceptance]
    R --> L
    V --> S[T10 Studio loop authoring]
    L --> P[T11 Performance and overnight gate]
    P --> D[T12-T14 Post-node delay]
    P --> Q[T15-T19 Read Text and Check Element]
    P --> U[T20-T22 Publisher messages and Studio editing]
    D --> I[T23 Integrated acceptance and handoff]
    Q --> I
    U --> I
    S --> I
    I --> J[J13 Product SSE implemented]
    J --> H[Phase J step 26 including T24 Launcher messages]
    W[Wait Variable H6-H8] -. Deferred .-> J
```

**Status — 2026-11-30:** T01 specified; T02 controlled Linux baseline recorded;
T03–T05 implemented and Linux-verified; T06 Backend implementation/acceptance verified.
T07 validation/compiler parity and T08 repeated execution are implemented and
Linux-verified. The normal Runtime build is 0.2.0. T09 examples/guide and controlled
Linux acceptance are implemented; actual Android acceptance and T11 performance/
overnight acceptance remain pending. Keep Runtime at 0.2.0 through
T09, T10 and T11; these tasks do not introduce another application version.
T10 Studio authoring is implemented and automated checks pass; the bundled
Linux Runtime reports 0.2.0 through the managed startup check. GUI acceptance
remains pending with the Studio owner.
The [T11 measurement and sustained-run specification](workflow_automation_improvements/t11_loop_performance_and_soak.md)
now has an implemented harness, passing controlled Linux short measurements and
a [recorded results report](workflow_automation_improvements/t11_results.md).
Real Android, native Windows and 8–12-hour acceptance remain pending.
Native Windows execution remains pending.
**Version decision — 2026-12-02:** T12–T24 target a single Runtime application
version, **0.3.0**, with no per-task bumps. The recorded T01–T11 implementation
and measurements remain 0.2.0 evidence. T12 specifies the Backend post-delay
contract; T13 updates Runtime build/demo defaults alongside actual support, and
Studio/Launcher consume matching builds. A target version is not proof that
unimplemented handlers or message APIs are available. Positive post-delay requires
at least 0.3.0; workflows without it retain their actual feature-derived minimum.
The [T01 contract specification](workflow_automation_improvements/t01_contracts_and_acceptance.md)
is prepared in the dedicated automation-spec folder. It fixes loop/version,
retention and performance targets; real-device/T11 measurements and game-hierarchy
evidence are still pending. Creating the spec does not mark application tasks complete.
The [T02 controlled Linux baseline](workflow_automation_improvements/t02_baseline.md)
now records the benchmark harness and 20 repeated samples. Real ADB, native
Windows, HTTP transport, CPU-profile analysis and overnight evidence remain
unverified; no loop implementation or T11 acceptance is claimed.
Existing J12 work and the prepared J13 spec remain intact. Existing count-based
event retention, T04 completed-attempt cleanup and T05 artifact retention are
implemented; loop implementation is delivered as recorded above. T20 Backend
message contracts/compilation and T22 Runtime emission are implemented. The
[T04 attempt-cleanup spec](workflow_automation_improvements/t04_completed_attempt_cleanup.md)
and [T05 artifact-retention spec](workflow_automation_improvements/t05_artifact_retention.md)
record delivered attempt and artifact retention. Task numbers
belong to this assignment plan, not
new Runtime phases. No application code, live catalog, database or release is
changed by this document.

**Deferred extension — 2026-12-05:** T25–T37 record exact Android list-item
finding, dynamic action bindings and bounded collection. They are backlog work
to revisit after the currently prioritized tasks, not prerequisites for T20–T24
or the return to Phase J. Existing task numbers and the T12–T24 Runtime 0.3.0
decision stay unchanged. The extension's release version and estimates must be
agreed when work resumes; it is not advertised as part of the existing build.
See [the deferred implementation sequence](#9-deferred-list-item-finding-and-collection-t25t37).

## 1. Delivery boundaries and estimates

1. Agree the loop/storage contracts and measure the existing write path.
2. Fix visit identity; extend existing maintenance to attempts and artifacts.
3. Implement graph validation and repeated execution, then functional acceptance.
4. Verify sustained performance/storage and Studio loop authoring.
5. Add post-delay, selector nodes and optional publisher messages in small tasks.
6. Accept the combined Runtime/Studio features, then implement J13 Product SSE.
7. Launcher consumes customer messages after J13 exposes the safe event contract.

Conditional and forever execution use the same Switch/return-edge mechanism.
No separate While/Forever node, artificial iteration/device ceiling, expression
language, execution endpoint, Backend client in Runtime or background daemon is
required. History limits are storage policy, not device-count or duration limits.

| Budget                                                                       | Provisional estimate and boundary                                                                                                   |
| ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Loop Runtime/API work, including storage and sustained gate: T01-T09 and T11 | **15-27 working hours**, budget roughly **2-4 working days**, plus overnight observation. Studio T10 is separately owned.           |
| Backend/Runtime/active QA for T01-T23, excluding Studio tasks                | **29-50 working hours**, roughly **4-7 working days** allowing integration/review overhead.                                         |
| Studio T10/T14/T19/T21                                                       | **4-8 working hours**, overlapping stable contracts where practical.                                                                |
| Launcher T24, after J13                                                      | **1-2 working hours** for message consumption/handoff checks; J13 implementation and broader Launcher integration are not included. |
| Overnight observation                                                        | **8-12 elapsed hours** in T11; active setup/review is included above.                                                               |
| Native Windows                                                               | Needs a Windows member/host. Cross-build evidence does not replace native execution/storage acceptance.                             |

The earlier one-day loop target is withdrawn. These are estimates, not measured
capacity or guaranteed chat times. Re-estimate after T02 if per-attempt durability
cannot meet the agreed workload. A persistence redesign, emulator installation,
OCR, unrelated regressions and J13 implementation are outside these estimates.
Do not silently drop checkpoints or lower SQLite durability to meet a deadline.

The historical Studio/form-only budget above does not include T21's newly mapped
native event compatibility and bounded monitoring work. Re-estimate that task
before implementation; do not treat the earlier combined estimate as a delivery
commitment for the expanded inspected scope.

## 2. Assignment board

T01 is **Specified**; T02 is **Controlled Linux baseline recorded**; T03 is
**Implemented and Linux-verified**, with native Windows execution pending. T04 is
also **Implemented and Linux-verified**, as is T05; native Windows acceptance is
pending. The baseline reports state
their measurement limitations. T06 is **Implemented and Backend-verified**;
T07 Runtime parity and T08 repeated execution are **Implemented and Linux-verified**.
T08 raises the normal build to 0.2.0; T09/T11 acceptance remains pending.
T09 examples/guide and controlled Linux acceptance are **Implemented**; actual
Android repetition/stop acceptance remains pending. Runtime stays at 0.2.0 through T11.
T10 is **Implemented and automated-verified**, with GUI acceptance pending.
T11 is **Harness implemented and controlled Linux checks verified**; real-device,
native Windows and sustained acceptance remain pending, so the full delivery gate has not passed.
T12 is **Backend implemented and focused acceptance verified**; T12–T24 target Runtime **0.3.0**.
T13 is **Implemented and focused Linux-verified**, including 0.3.0 build/readiness,
post-delay controls, Product expiry and Windows cross-builds. Its spec records an
independently reproduced pre-existing zero-delay protected-loop timing regression;
full Product/native/UI acceptance must not be inferred from the focused result.
T14 is **Implemented and focused automated-verified**, covering Studio post-delay
authoring, persistence, serialization and Runtime 0.3.0 defaults/bundles. All 19
Studio tests and the actual Linux managed compilation smoke pass; interactive
GUI/device, Cloud service round-trip and native Windows acceptance remain pending.
T15 is **Implemented and focused Linux-verified** for the shared one-shot query
adapter. Parser/adapter tests, selector action regressions, focused race checks,
build/vet and Windows cross-builds pass; real-device timing/native Windows remain
pending. T17/T18 add both query handlers below; T19 still owns Studio integration.
T16 is **Backend implemented and focused acceptance verified**: 248 tests across
13 files, build and lint pass (unrelated warnings remain). Source definitions,
input-name schema alignment and Runtime parity vectors are ready. Live catalog
publication still requires explicit authorization; Studio integration remains pending.
T17 is **Implemented and focused automated-verified**: thin Read Text handler,
installed contract/registration, exact Backend parity, committed output bindings
and editable smoke/API examples. Linux tests/race/build/vet and Windows cross-build
pass; real-device/native Windows acceptance remain pending. Check Element stays T18.
T18 is **Implemented and focused automated-verified**: immediate/waiting Check
Element, deadline/error precedence, Backend parity, single-attempt persistence
and committed Switch routing pass. Linux tests/race/build/vet and Windows
cross-build pass; real-device/native Windows acceptance and T19 remain pending.
T19 is **Implemented and focused automated-verified**: catalog-driven query forms,
Resource ID picking, optional-wait/reference preservation, invalid numeric edits
and typed outputs pass. All 28 Studio tests, typecheck/lint/build and the actual
Linux managed compilation smoke pass. Runtime 0.3.0 binaries were retained in
Runtime bin and copied into Studio resources; real-device/Cloud/native Windows
acceptance and live catalog publication remain pending.
T20 is **Backend implemented and focused acceptance verified**: static message
schema/UTF-8 limits, canonical live/frozen compilation and 0.3.0 feature floor,
revision/hash and controlled encrypted-package preservation pass. Focused suites
pass 241 tests; broader non-PostgreSQL regressions pass 379 with one existing skip.
Build/lint/format/diff checks pass; full test typechecking retains five reproduced
baseline diagnostics. No live database/catalog operation was performed. Runtime
emission is implemented under T22; Studio implementation is recorded below. Exact evidence and handoffs are in the
[T20 specification](workflow_automation_improvements/t20_backend_publisher_messages.md).
T21 is **Studio implemented and controlled automated-verified**: common message
fields, persistence/shared serialization, strict Development event consumption,
admission-cursor replay and the bounded 100-message view pass focused acceptance.
All 39 Studio tests, typecheck, lint and desktop build pass. Evidence and the
remaining live-delivery boundary are recorded in the
[T21 specification](workflow_automation_improvements/t21_studio_publisher_messages.md).
Runtime compilation/emission is controlled-verified under T22. Installed-Studio
acceptance still requires a matching bundle and T23 observations.
T22 is **Implemented and controlled Linux-verified**: Runtime policy parity,
atomic publisher messages, the five-type migration, Development SSE and the
frozen CREATED startup cursor pass acceptance. Full regressions, focused race
checks, build/vet and Windows cross-build pass; short measurements retain the
10,000-event budget. Evidence and remaining gates are recorded in
[T22](workflow_automation_improvements/t22_runtime_publisher_messages.md). Its
implementation captures CREATED state/cursor inside admission before handoff,
preventing fast startup messages from being skipped. Migration checks used only
disposable stores; no user database, Studio resource or real device was changed.
T23 acceptance tooling is implemented; its host/sustained gates remain open as
recorded in [T23 results](workflow_automation_improvements/t23_results.md).
**J13 implementation update — 2026-12-06:** safe Product SSE and authorization
reads are now implemented; see [J13 evidence](components/a2matex-runtime/j_protected_execution/j13_authorization_state_signals.md#15-implementation-evidence--2026-12-06).
Launcher step 26/T24 can integrate the verified contract in the existing guide.
Its UI acceptance remains planned. The reproduced pre-existing protected-loop
begin/dispatch boundary race and T23 host/load/sustained gates remain open.

**Resumption decision — 2026-12-06:** continue implementation at Phase J step
25 / J13. Open T23 acceptance is carried forward explicitly, not passed or waived;
relevant host/device checks accompany steps 27, 31 and 34, while applicable
8–12-hour evidence remains separately required for overnight readiness. T24 is
assigned within step 26, avoiding a duplicate Launcher message task.
Other remaining tasks are **Planned** and assignees **Unassigned**. Rows give the recommended sequence; explicit
dependencies permit parallel work by different members. T25–T37 are explicitly
**Deferred / Unassigned**; numbering does not make them a prerequisite for J13
or require waiting for the separately scheduled Launcher T24 before resumption.

| Task | Responsibility                                                                                                                      | Platform owner                   | Depends on                          | Effort       |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- | ----------------------------------- | ------------ |
| T01  | [Specified contracts, fixtures and workload](workflow_automation_improvements/t01_contracts_and_acceptance.md)                      | Technical lead / specs           | None                                | 1.5-2.5 h    |
| T02  | [Recorded controlled execution/storage baseline](workflow_automation_improvements/t02_baseline.md)                                  | Runtime / QA                     | T01                                 | 1-2 h        |
| T03  | [Implemented repeated-visit identity and migration](workflow_automation_improvements/t03_repeated_visit_identity.md)                | Runtime                          | T02                                 | 1.5-2.5 h    |
| T04  | [Implemented bounded completed-attempt cleanup](workflow_automation_improvements/t04_completed_attempt_cleanup.md)                  | Runtime                          | T03                                 | 2-4 h        |
| T05  | [Implemented screenshot byte budget and cleanup](workflow_automation_improvements/t05_artifact_retention.md)                        | Runtime                          | T04                                 | 2-4 h        |
| T06  | [Implemented Backend loop validation/compiler](workflow_automation_improvements/t06_backend_controlled_cycles.md)                   | Backend                          | T01; parallel T02-T05               | 1-1.5 h      |
| T07  | [Implemented Runtime validation/compiler parity](workflow_automation_improvements/t07_runtime_loop_validation.md)                   | Runtime                          | T01, T06 fixtures                   | 1-1.5 h      |
| T08  | [Implemented repeated visits, outputs and controls](workflow_automation_improvements/t08_repeated_runtime_visits.md)                | Runtime                          | T03, T06, T07                       | 3-5 h        |
| T09  | [Implemented examples/controlled acceptance; Android pending](workflow_automation_improvements/t09_loop_acceptance_and_api_demo.md) | Runtime / Backend / QA           | T04, T05, T08                       | 1-2 h        |
| T10  | [Implemented Studio loop authoring; GUI acceptance pending](workflow_automation_improvements/t10_studio_loop_authoring.md)          | Studio member                    | T01, T06, T07; parallel T08-T09     | 1-2 h        |
| T11  | [Implemented measurement harness; sustained acceptance pending](workflow_automation_improvements/t11_loop_performance_and_soak.md)  | Runtime / QA                     | T09; T10 for Studio acceptance      | 1-2 h active |
| T12  | [Implemented Backend post-delay source/IR contract](workflow_automation_improvements/t12_backend_post_delay.md)                     | Backend                          | T01, T11                            | 1-1.5 h      |
| T13  | [Implemented Runtime post-delay continuation](workflow_automation_improvements/t13_runtime_post_delay.md)                           | Runtime                          | T11, T12                            | 2-3.5 h      |
| T14  | [Implemented Studio post-delay editing/persistence](workflow_automation_improvements/t14_studio_post_delay.md)                      | Studio member                    | T12; parallel T13                   | 1-2 h        |
| T15  | [Implemented shared Android element queries](workflow_automation_improvements/t15_shared_android_element_queries.md)                | Runtime                          | T01, T11; parallel T12-T14          | 2-3 h        |
| T16  | [Implemented Backend query-node definitions](workflow_automation_improvements/t16_backend_element_query_definitions.md)             | Backend                          | T01, T11; parallel T15              | 0.5-1 h      |
| T17  | [Implemented Runtime Read Text handler](workflow_automation_improvements/t17_runtime_read_text.md)                                    | Runtime                          | T15, T16                            | 1.5-2 h      |
| T18  | [Implemented Runtime Check Element with optional waiting](workflow_automation_improvements/t18_runtime_check_element.md)              | Runtime                          | T15-T17                             | 2-3 h        |
| T19  | [Implemented Studio query forms/output picker](workflow_automation_improvements/t19_studio_element_query_authoring.md)                | Studio member                    | T16; parallel T17-T18               | 1-2 h        |
| T20  | [Implemented Backend publisher-message contracts and compilation](workflow_automation_improvements/t20_backend_publisher_messages.md) | Backend / specs                  | T01, T11; parallel delay/query work | 1-2 h        |
| T21  | [Implemented Studio messages; integrated acceptance T23](workflow_automation_improvements/t21_studio_publisher_messages.md) | Studio member                    | T20; live delivery requires T22    | Re-estimate |
| T22  | [Implemented Runtime messages and Development SSE](workflow_automation_improvements/t22_runtime_publisher_messages.md)       | Runtime                          | T04, T20                            | 2-4 h        |
| T23  | [Implemented integrated acceptance tooling; host/soak gates open](workflow_automation_improvements/t23_integrated_acceptance_and_handoff.md) | Runtime / QA and platform owners | T10-T22                             | 2-3 h        |
| T24  | Launcher customer-message integration within Phase J step 26                                                                         | Launcher member                  | T23 handoff and implemented J13 Product SSE | 1-2 h        |
| T25  | Deferred: Find Element contracts and Backend definition                                                                             | Backend / specs                  | T15–T19 baseline; explicit resumption | Re-estimate |
| T26  | Deferred: Backend/Runtime dynamic targeting bindings                                                                                | Backend / Runtime                | T25                                 | Re-estimate |
| T27  | Deferred: Studio dynamic targeting inputs                                                                                           | Studio member                    | T26                                 | Re-estimate |
| T28  | Deferred: Runtime hierarchy matcher                                                                                                 | Runtime                          | T25, T15                            | Re-estimate |
| T29  | Deferred: Runtime Find Element search and scrolling                                                                                 | Runtime                          | T26, T28                            | Re-estimate |
| T30  | Deferred: Studio selector builder                                                                                                  | Studio member                    | T25; T28 for matcher parity         | Re-estimate |
| T31  | Deferred: Studio Find Element configuration and output integration                                                                  | Studio member                    | T27, T29, T30                       | Re-estimate |
| T32  | Deferred: Find-and-act acceptance and integration guide                                                                              | Runtime / Studio / QA            | T25–T31                             | Re-estimate |
| T33  | Deferred: Collection/extraction contracts and Backend definition                                                                     | Backend / specs                  | T32                                 | Re-estimate |
| T34  | Deferred: Runtime collection-value support                                                                                          | Runtime                          | T33                                 | Re-estimate |
| T35  | Deferred: Runtime collection search                                                                                                | Runtime                          | T29, T34                            | Re-estimate |
| T36  | Deferred: Studio collection authoring                                                                                               | Studio member                    | T33–T35                             | Re-estimate |
| T37  | Deferred: Collection acceptance and integration guide                                                                               | Platform owners / QA             | T33–T36                             | Re-estimate |

T24 is explicitly after J13; it cannot block the return to J13. A functional API
demo is not the overnight-ready milestone. API loop acceptance does not wait for
Studio availability, but publisher-facing loop acceptance does.

## 3. Shared contracts and storage/performance decisions

| Area                  | Direction and implementation prerequisite                                                                                                                                                                                                                                                                                                                    |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Loop representation   | Existing Switch plus return edge. Forever uses literal true and structural default-to-End fallback, not an iteration cap. Each cycle passes a Switch; no direct self-edge, return to Start or outgoing End edge. Retain structurally reachable End and existing port rules.                                                                                  |
| Validation cost       | Check topology once at validation/admission. Prefer checking that removing Switch control points leaves no cycle, plus existing checks; do not enumerate all cycles or compile per visit.                                                                                                                                                                    |
| Visits versus retries | Same run/device/scopes. Fresh attempt UUID and increasing sequence per visit; retry number resets per visit. T03 fixes the database uniqueness rule and retry guards.                                                                                                                                                                                        |
| Output freshness      | Replace latest output per node on successful revisit. Failed visits cannot expose an old output as fresh. T01 pins invalidation timing, first-use producer rules and error branches. Flow variables carry explicit loop state.                                                                                                                               |
| RAM                   | Keep graph/current continuation/current outputs, not iteration history. Preserve existing variable name/value/scope byte limits; memory may scale with selected devices and graph size, not elapsed iterations.                                                                                                                                              |
| Event retention       | Keep existing **10,000 events globally**, not per run; reuse existing **512-row** prune batches and replay-floor behavior. This is an asynchronous target with bounded backlog, not an exact cap after every commit. No age-based replacement policy.                                                                                                        |
| Attempts              | T01 uses the retained event journal as the recent-history root; no independent 10,000-attempt quota. Delete finalized attempts only after retained event/artifact references and current checkpoint/retry needs are gone. Batch 128; healthy eligible backlog target 1,024. Preserve increasing sequences and report pruned history.                         |
| Artifacts             | T01 specifies 256 MiB and 1,024 owned-file budgets, coordinated with metadata/attempt references and in-flight downloads. Stage/deferred-removal files count. Startup orphan reconciliation is not historical retention; see the spec's capacity/removal semantics.                                                                                          |
| Permanent data        | Keep run/device summaries and existing replay/provenance records. No seven-day purge, run deletion or new restart/resume support. Total summaries can grow with new runs; the bounded claim concerns per-iteration detail, not a constant lifetime database size.                                                                                            |
| Maintenance           | Extend existing event-maintenance approach with attempt/artifact operations; prefer one owned maintenance lifecycle. Use indexed bounded batches, current writer coordination and error logs. No second database, full-table scan per node or per-node VACUUM.                                                                                               |
| Durability            | Existing begin/finish checkpoints remain the starting design. Retention bounds retained data, not commits or bytes written. Benchmark before claiming fast tapping; no silent switch to RAM-only execution or relaxed synchronous settings.                                                                                                                  |
| Publisher text        | Optional common node messages.success/messages.failure; static plain text only in MVP. Survives Editor Graph, frozen revision, IR and encrypted packaging. Not editor-only metadata or a handler output/binding.                                                                                                                                             |
| Message outcomes      | Emit success after committed successful visit; failure only after retry decisions finish, including handled error branches. No final failure message for a transient retry. Cancel/expiry use existing lifecycle signals. T20 pins timeout/error wording.                                                                                                    |
| Message privacy       | Text is intentionally customer-visible. No variable interpolation, raw errors, outputs, coordinates, node IDs or hierarchy in Product delivery. Empty/absent means no message; default disabled avoids automatic Tap spam.                                                                                                                                   |
| Message persistence   | Use the same bounded journal and outcome transaction; no separate permanent log table or extra commit just for a message. Repeated visits may each emit a configured message. Reconnect deduplicates by cursor; history is not unlimited.                                                                                                                    |
| Product delivery      | Current Development SSE hides Product events. J13 Product SSE is implemented; Launcher consumption/acceptance remains T24. T20 updates its allowed event contract; T22 does not expose raw Product events early. Customer delivery/Launcher acceptance follows J13 in T24.                                                                                                                  |
| Pacing                | Common postDelayMs beside timeout/retry; absent/zero means no delay. After committed success, before successor, outside completed action timeout/retry. Saved RAM deadline survives Pause; paused time counts. Keep flow.delay.                                                                                                                              |
| Selector nodes        | Only android.read_text and android.check_element. Read Text returns text from exactly one visible match; empty text is valid, missing/ambiguous matches fail, no currency parsing or content-description fallback. Check Element returns exists boolean; any visible match is true, absence is false.                                                        |
| Check Element timing  | selector_id plus optional waitMs (default zero); zero means one capture, positive means immediate first probe and a 2-second gap after each unsuccessful completed probe. Search-window absence returns false; transport/XML/overall-timeout failures remain errors. Boundary Pause and immediate Cancel/owner stop remain; no Wait Variable implementation. |
| Compatibility         | New minimum Runtime support must cover core features, not only new node definitions. Align actual build/runtime-info and fixtures. T01/T20 settle optional-field encoding and schema/version implications.                                                                                                                                                   |

### Performance and size model

The current store uses WAL, synchronous(FULL) and one database connection.
Normal attempts commit begin and finish. A Tap/Switch loop therefore has roughly:

```text
node visits/second = device count * taps/second/device * 2
checkpoint commits/second ~= node visits/second * 2
retained detail bytes ~= retained attempts * measured indexed attempt size
                      + retained events * measured indexed event size
                      + retained screenshot bytes
```

Five devices at two taps/second imply about 20 node visits and 40 checkpoint
commits/second before maintenance. This is arithmetic, not measured host capacity.
Include control nodes, retries and other actions when calculating the workload.
Payload limits, indexes, SQLite pages/WAL and files must be measured; row counts
alone are not a disk-size estimate. Deleting rows permits page reuse and need not
shrink the database file. Read transactions/downloads can delay cleanup; account
for bounded backlog and actual WAL behavior. Maintenance cannot promise a healthy
storage ceiling if it continually fails; report and handle that state explicitly.

The T01 spec records exact workload, checkpoint/API/control latency, memory,
history/artifact budgets and backlog targets. They are design goals, not measured
results. T02 measures baseline; T11 verifies them on a named host. Any revision
must be explicit rather than picked after seeing favorable results.
If full checkpointing cannot meet them, stop the throughput claim and propose a
separately reviewed persistence change. No hidden iteration cap or mandatory
sleep is introduced as a substitute for measuring overhead.

### Customer-message example

Proposed common node source metadata, exact schema settled by T20:

```json
{
  "messages": {
    "success": "Submit command sent successfully.",
    "failure": "Unable to submit. Please check the device."
  }
}
```

Proposed Product event, only available after J13 implementation:

```json
{
  "cursor": "1205",
  "type": "PUBLISHER_MESSAGE",
  "occurredAt": "2026-11-29T10:00:00Z",
  "runGroupId": "...",
  "deviceExecutionId": "...",
  "payload": {
    "outcome": "SUCCESS",
    "message": "Submit command sent successfully."
  }
}
```

A successful Tap proves the handler's command contract, not application/business
success. Put "Submission confirmed" on a node reached through the
Check Element `exists: true` Switch branch if that is the actual condition.
Check Element's own successful attempt may instead have returned false.
Publisher messages can repeat rapidly;
keep rapid Tap messages optional, bound payloads/UI buffers and test the fully
enabled case. No invisible throttling or promise of every historical message.

## 4. Parallel work and approval boundaries

- T01 fixes shared contracts. T06 Backend validation can overlap Runtime baseline
  and storage work; T07 follows shared fixtures. T08 needs the identity change,
  and T09/T11 must not bypass missing cleanup.
- Studio members can start against stable contracts, but execution acceptance
  waits for the matching Runtime. This task edits documentation only; do not
  change Studio/Launcher source on their member's behalf.
- After T11, Backend/Runtime/Studio delay, selector and message tasks can overlap
  with clear file ownership. Avoid simultaneous edits to common models,
  constants, registry and compiler fixtures without coordination.
- T20/T22 prepare message contracts/emission. T24 needs actual J13 Product SSE;
  there is no circular prerequisite requiring T24 before J13 can start.
- Use existing tests/fixtures first. Agree additional tests under each repo's
  rules when implementation begins; this plan is not blanket test/code approval.
- Preserve uncommitted J12/J13 and other work. No staging, commits, migrations,
  live catalog sync, deployment or dependency installation is authorized here.
  Keep each task small and list changed files and evidence at handoff.

## 5. Task sketches

### T01 — Agree contracts and inspect the target UI

**Specification prepared:**
[T01 — Automation contracts and loop acceptance](workflow_automation_improvements/t01_contracts_and_acceptance.md).
It includes a UUID-based forever graph, finite-flag fixture procedure, invalid
cycle matrix, 0.2.0 loop minimum, event-root attempt cleanup, concrete storage
defaults and performance targets. Actual game XML and measurements remain
unverified. This is a specification delivery, not executable loop completion.

**Owner:** technical lead/specs. **Output:** updated authoritative contracts,
small shared fixtures and a clear game-feasibility note.

- Pin the loop/storage budgets, benchmark targets and publisher-message direction,
  then the loop rules, first-use/repeated-output semantics, retry distinction,
  exact post-delay range/default, read/missing/ambiguous behavior and wait timeout.
- Define Runtime minimum-version calculation for core graph features as well as
  new node definitions. Existing node-only version aggregation is insufficient
  to signal loop support without a new node type.
- Decide source/IR optional-field encoding so unchanged zero-delay workflows do
  not acquire unsupported fields unnecessarily. Review schema/format versions
  explicitly; do not increment them accidentally or promise compatibility without tests.
- Use one real hierarchy capture of the target game if available. Record whether
  the money/control values have usable resource IDs. Missing access/data leaves
  game-specific selector acceptance pending, not all loop work blocked.
- Prepare fixture descriptions: conditional exit, forever graph, invalid cycles,
  repeated outputs/failure, zero/nonzero delay and selector outcomes.

**Baseline contracts mapped by T01, updated by the owning implementation tasks
before their code:** [Backend validation](components/a2matex-backend/studio_project_workflow/workflow_validation.md),
[node catalog](components/a2matex-backend/studio_project_workflow/node_catalog.md),
[Runtime topology](components/a2matex-runtime/local_workflow_validation/c3_topology_validator.md),
[IR](components/a2matex-runtime/contracts/runtime_ir_v1.md),
[bindings](components/a2matex-runtime/contracts/workflow_bindings.md),
[execution state](components/a2matex-runtime/contracts/execution_state_v1.md),
and the [Studio catalog/draft handoff](components/a2matex-studio-v2/node_definition_to_project_draft_guide.md).
Record additional authoritative source-shape references discovered there rather
than creating another competing Editor Graph contract.

**Done when:** platform owners can implement the same fixtures without making
new policy decisions. Unavailable game XML and native-host checks are explicit.
This plan alone does not change the existing validators' accepted behavior.

**Decisions fixed by the spec:** event-root attempt eligibility instead of a
second count quota; artifact byte/file budgets; cleanup cadence/batch/backlog,
protected references, history truncation and maintenance-failure behavior.
Keep the existing 10,000-event policy and 512-event prune batch. No seven-day
purge or automatic run-summary deletion. Measurement evidence is T02/T11.

**Storage source map:** [event worker](../a2matex-runtime/internal/services/event_retention.go),
[event pruning](../a2matex-runtime/internal/repositories/execution_event_retention.go),
[checkpoint constraints](../a2matex-runtime/internal/platform/sqlitestore/migrations/20261105065253_initial_execution_store.sql),
[artifact references](../a2matex-runtime/internal/platform/sqlitestore/migrations/20261117141014_screenshot_artifacts.sql),
[history API repository](../a2matex-runtime/internal/repositories/execution_history.go)
and [store configuration](../a2matex-runtime/internal/platform/sqlitestore/store.go).

### T02 — Baseline execution cost before optimization

**Controlled Linux results recorded:**
[benchmark, reproduction and results](workflow_automation_improvements/t02_baseline.md)
with [all 20 raw samples](workflow_automation_improvements/t02_linux_baseline.txt).
The test-only harness uses the current validated acyclic runner/checkpoints and
real event maintenance. It confirms event pruning without attempt cleanup and
separately measures retained bytes versus Linux write accounting. Real ADB/HTTP,
native Windows, paced workloads and profile attribution remain pending; this is
not actual-loop throughput or T11 acceptance. T03 is now implemented; T04 is
the next Runtime implementation.

**Owner:** Runtime/QA. **Sources:** store configuration, checkpoint begin/finish,
existing runner integration fixtures and [transaction wrapper](../a2matex-runtime/internal/repositories/execution_transaction.go).

Measure the existing acyclic/controlled-fixture path before loops are enabled:
separate ADB duration, begin/finish commits, CPU/allocations and event delivery.
Use fresh valid identities so current uniqueness checks do not invalidate the
baseline; do not call this real-loop proof. Record hardware, OS, filesystem,
device endpoint, graph, payload sizes and selected workers.

**Done when:** T01's workload has reproducible baseline numbers and disk-growth
evidence for database/WAL/files, including slow readers/SSE. Confirm whether the
current write path can plausibly meet the target. If not, propose/re-estimate a
focused persistence change before advertising a rapid-tapping delivery date.
No durability setting, checkpoint or control guarantee changes here.

### T03 — Repeated-visit identity and compatibility migration

**Implemented and Linux-verified:**
[T03 — Repeated-visit identity and compatibility migration](workflow_automation_improvements/t03_repeated_visit_identity.md).
It defines the exact schema delta, narrowly scoped Goose/FK rebuild, internal
expected-sequence fence, retry/duplicate/unknown-commit behavior and 25 focused
acceptance cases. The code and timestamped migration are implemented; upgrade,
rollback and sequence-fence tests use disposable stores. The spec records the
T02 comparison, observer follow-up and verification commands. Native Windows
execution remains pending; no user database was migrated during implementation.

**Owner:** Runtime. **Sources:** initial execution migration, checkpoint
repository/begin guards, attempt types and existing Goose migration conventions.

Current UNIQUE(device_execution_id,node_id,attempt_number) prevents another
visit with retry number one. Replace that lifetime-per-node assumption with the
agreed visit identity while preserving unique attempt IDs, increasing per-device
sequence and at most one active attempt. Carry the worker's expected sequence
through coordinator/begin to reject stale requests after a loop return, without
adding a database visit column. Review insert deduplication, predecessor
guards and history projection together. Add only the necessary schema/index
changes; no variable table or persisted RAM continuation.

**Done when:** existing databases upgrade without losing records; old acyclic
behavior and retry/idempotency remain valid; repeated same-node visits can be
represented; old sequences never reset after pruning. Follow migration approval
rules. This task does not yet expose graph loops to customers.

### T04 — Extend maintenance to completed attempts

**Status:** implemented and Linux-verified; native Windows acceptance pending. See the
[implementation spec](workflow_automation_improvements/t04_completed_attempt_cleanup.md).

**Owner:** Runtime. **Sources:** existing EventRetention/PruneEvents, checkpoint
writer coordination, execution_history repository and attempt/event foreign keys.

Keep the existing event journal/window/floor. Add indexed bounded attempt-prune
operations using T01's event-root eligibility to the same owned maintenance
approach, outside individual node
checkpoints. Work while runs are active/paused and after completion. Retain the
latest/active/retry evidence and any attempt still referenced by retained events
or artifacts. Event pruning releases references first; T05 removes eligible
artifact references before their attempts can be reclaimed. Never silently
cascade away retained events or live checkpoint state.

Define how history readers detect a pruned range; do not report an apparently
complete history after removing its prefix. Keep current watermark/sequence
semantics and no post-close database work. Rate-limit retry of maintenance
failures, log operation/count/duration and expose a meaningful failure rather
than claiming storage is bounded while cleanup is permanently behind.

**Done when:** completed-attempt detail remains within the agreed window/budget
and bounded eligible backlog; active execution, retry, Pause/Cancel and SSE
continue correctly. Include referenced-row protection, failure/restart and
expired-pagination cases. T05 is required to close artifact-pinned retention.

### T05 — Bound screenshot storage and coordinate eviction

**Status:** implemented and Linux acceptance verified; native Windows pending. See the
[implementation spec](workflow_automation_improvements/t05_artifact_retention.md).

**Owner:** Runtime. **Sources:** existing
[ArtifactService](../a2matex-runtime/internal/services/artifacts.go),
[artifact repository](../a2matex-runtime/internal/repositories/artifacts.go),
[artifact store](../a2matex-runtime/internal/platform/artifactstore),
artifact migration/download path and current startup reconciliation.

Add the T01 byte budget and eviction policy to the existing maintenance/storage
path. Protect staging/active checkpoint work; evict only eligible committed
artifacts and release attempt references safely. Filesystem deletion and SQLite
commit are not one atomic transaction: define a retryable, crash-recoverable
order using existing reconciliation, with honest missing/expired retrieval.
Do not use a simple CASCADE that leaves files behind or delete every old file
without checking metadata/ownership. Account for in-flight reads and Windows
open-file deletion behavior; no unbounded deferred-delete queue.

**Done when:** repeated screenshots stay within the agreed byte/file budgets,
including protected/in-flight and deferred-removal usage, or reach the agreed
safe capacity error. No extra per-device disk allowance is added.
Verify failed removal/commit, restart reconciliation and artifact downloads.
Together T04/T05 bound loop detail; startup orphan cleanup alone is insufficient.

### T06 — Backend controlled-cycle validation and compilation

**Status:** implemented and Backend acceptance verified; Runtime parity (T07)
and repeated execution (T08) are now also implemented. See the
[implementation spec](workflow_automation_improvements/t06_backend_controlled_cycles.md).

**Primary locations:**
[editor-graph validator](../a2matex-be/src/routes/workflow-validation/validator/editor-graph.validator.ts),
[binding validator](../a2matex-be/src/routes/workflow-validation/validator/node-binding.validator.ts),
[compiler](../a2matex-be/src/routes/workflow-compiler/workflow-compiler.service.ts),
[compiler model](../a2matex-be/src/routes/workflow-compiler/workflow-compiler.model.ts)
and existing validation/compiler constants/tests.

Replace blanket cycle rejection with the accepted controlled-cycle policy.
Retain Start/End, duplicate identity, port, reachability and binding checks.
Compile return edges without expanding the body or duplicating node IDs.
Apply the agreed core-feature Runtime minimum. Check both live compilation and
frozen WorkflowRevision/submission compilation through their existing shared path.

**Done when:** valid conditional/forever fixtures compile, invalid cycle fixtures
fail deterministically, first-use binding rules hold and unchanged acyclic graphs
retain their behavior. No new Backend module or database schema is expected.

### T07 — Runtime validation/compiler parity

**Status:** implemented and Linux acceptance verified; native Windows execution
pending. T07 delivered with a 0.1.1 execution hold; T08 now implements repeated
execution and raises normal builds to 0.2.0.
See the
[implementation spec](workflow_automation_improvements/t07_runtime_loop_validation.md).

**Primary locations:**
[topology](../a2matex-runtime/internal/validation/topology/validator.go),
[local compiler](../a2matex-runtime/internal/validation/service/compile.go),
[Runtime IR validation](../a2matex-runtime/internal/validation/runtimeir),
and existing Backend/Runtime parity fixtures.

Implement the same graph policy for Studio content validation, local compilation
and executable IR admission. Preserve structural bounds and registered-handler
checks. Align deterministic diagnostics and core-feature minimum versions with T06.
Do not make an IR admission bypass just because authoring validation accepted it.
Derive the 0.2.0 loop requirement, but keep the actual shipped build at 0.1.1
until T08 implements execution. Use the existing injected validator version for
positive 0.2.0 acceptance; public old-build admission must reject loops safely.
T08 owns the actual version/runtime-info/demo alignment, not a new feature flag.

**Done when:** Backend and Runtime agree on shared source fixtures; local and
Backend-compiled IR validate consistently with injected compatible versions;
normal pre-T08 builds reject loop starts before admission/dispatch.

### T08 — Repeated Runtime visits and live state

**Status:** implemented and focused Linux acceptance verified; native Windows
execution and real-device acceptance remain pending. See the
[implementation spec](workflow_automation_improvements/t08_repeated_runtime_visits.md)
for source changes, confirmed-begin output invalidation, retry/continuation
rules, focused acceptance and release ownership. Normal builds now advertise
0.2.0; T09/T11 retain broader manual/demo and performance/overnight ownership.

**Release ownership:** after execution acceptance, raise buildinfo/Makefile
defaults and runnable smoke version sources to 0.2.0. T07 prepares the requirement
but does not advertise executable loops before this task is complete.

**Primary locations:**
[runner](../a2matex-runtime/internal/execution/runner/runner.go),
[continuation checks/output publication](../a2matex-runtime/internal/execution/runner/state.go),
[continuation](../a2matex-runtime/internal/execution/runner/continuation.go),
[attempt coordinator](../a2matex-runtime/internal/execution/attempts/coordinator.go),
[checkpoint begin](../a2matex-runtime/internal/services/checkpoint_begin.go)
and [finish](../a2matex-runtime/internal/services/checkpoint_finish.go).

Replace once-only visit/duplicate-output assumptions with the agreed visit
semantics. Preserve fresh attempt IDs, checkpoint-before-publication, latest
available outputs and bounded per-node RAM storage. Check predecessor/retry guards
without permitting a retry to masquerade as another loop visit. Keep binding
availability and output failure/invalidation rules explicit.

The same group, selected devices and scoped variables survive repetition.
Pause/Resume preserves next position/retry state; Cancel/owner exit and protected
authorization checks run through the existing path on every attempt. Do not hide
a loop inside a Tap handler, create another RunGroup per iteration, reload/decrypt
a package per iteration or request a new lease for each node.

**Done when:** a repeated body runs well past the retry-count limit as separate
visits, conditional routing can exit, output changes are visible, retry limits
still apply per visit, and no unbounded output/visited history is retained in RAM.

T03 owns the migration and visit-identity rules; do not implement a second
identity scheme here. Use prepared node/routing maps and iterative execution.
No recursive runner, per-visit compilation, goroutine-per-iteration or growing
visited/output history. Exercise cleanup concurrently with checkpoints.

### T09 — Loop milestone acceptance and API demo

**Status:** examples/guide implemented and controlled Linux acceptance verified;
actual Android acceptance pending. See the
[implementation specification](workflow_automation_improvements/t09_loop_acceptance_and_api_demo.md)
for planned artifacts, exact API observations, reusable evidence, focused
acceptance and completion gates. Keep Runtime at 0.2.0 through T11.

**Owners:** Runtime/Backend implementers with QA. **Artifacts:** readable editor
Graph/input schema and run examples, expected observations and recorded tests.

- Verify a conditional loop that updates a Flow variable and exits; use controlled
  changing-output fixtures to exercise multiple visits and failure freshness.
- Run a literal-true Tap/Switch loop on a test device and Cancel it. No artificial
  maximum iteration count is introduced. Prove Pause/Resume and owner shutdown.
- Check fresh visits versus retry, error routing and SQLite sequence/attempt IDs.
- Exercise the shared Product runner with synthetic authorization: renewal keeps
  progress; expiry fences new actions. Development looping is not proof that
  protected execution can run beyond an unrenewed lease.
- Test at least two logical device workers with existing fixtures for isolation;
  real-device proof can start with the available single Android endpoint.

**Done when:** Backend + Runtime loop support is demonstrable using existing
validation/compile/run/control APIs and its focused acceptance passes. Label
Studio/native Windows/overnight acceptance separately until executed. Do not start
post-delay changes to conceal an unfinished loop milestone.

This is functional acceptance only. Retention T04/T05 must be present, and T11
is still required before claiming overnight/performance readiness. Validate
history-expiry behavior rather than expecting all visits to remain queryable.

### T10 — Studio loop authoring and validation

**Status:** Studio implementation and automated acceptance complete; GUI
acceptance pending. See the
[implementation handoff](workflow_automation_improvements/t10_studio_loop_authoring.md)
for connection/reconnect policy, local validation, Switch UI, persistence,
Runtime 0.2.0 defaults and focused acceptance. The old capped Loop Controller
proposal in Studio's loop notes is replaced by the Switch/return-edge contract.

**Owner:** Studio. The existing canvas and monitoring paths are reused; no
Backend or Runtime engine changes are part of this task.

**Primary locations:**
[connection commands](../a2matex-ide/src/domain/workflow/workflow-commands.ts),
[local validator](../a2matex-ide/src/domain/workflow/workflow-validator.ts),
[document schema](../a2matex-ide/src/domain/project/workflow-document-schema.ts),
and the existing canvas/validation request path.

Remove the unconditional connection-time/local cycle block only for the accepted
pattern. Preserve invalid connection feedback. Save/load return edges and round-trip
them through validation/compilation. Existing Switch UI expresses both conditional
and literal-true forever behavior; no new loop designer is required.

**Done when:** a publisher can draw, save, reopen and compile the shared examples;
invalid edges still fail. Execution through Studio is accepted after T09/matching
Runtime availability, without manually patching serialized graph JSON.

### T11 — Performance, storage and overnight loop gate

**Status:** harness implemented; controlled Linux short measurements, T02 rerun
and focused verification pass. Real Android, native Windows, UI and sustained
acceptance remain pending. See the [results report](workflow_automation_improvements/t11_results.md).
The
[implementation specification](workflow_automation_improvements/t11_loop_performance_and_soak.md)
defines the minimal harness, opt-in short/Android/soak modes, source mapping,
measurement boundaries, unchanged T01 targets, operator sequence and evidence
requirements. The implemented harness does not itself establish overnight readiness.

**Owner:** Runtime/QA. **Depends:** functional API T09. Studio T10 is additionally
required for publisher-authoring acceptance, not for API benchmark execution.

Run the agreed Tap/Switch and longer-action workloads with the same environment
as T02. Measure achieved action/visit rate, p50/p95 checkpoint/API/control latency,
CPU/RAM/allocations, database/WAL bytes, retained attempts/events, artifact bytes
and cleanup duration/backlog. Include multiple controlled device workers,
SSE on/off, screenshot production, pure control-node cycles and concurrent history
reads. Pure control cycles must still check cancellation without allocating
iteration history or spawning workers. Real independent
device evidence must be distinguished from fixtures.

Observe 8-12 hours after warm-up. Counts/retained bytes must settle within policy
plus documented protected/in-flight/backlog allowances, not grow with iteration
count. Database files may retain reusable pages; no per-node VACUUM. Verify no
iteration-proportional RAM growth, responsive Cancel/owner shutdown and protected
renewal/expiry fencing. Never claim a forever authorization grant.

**Done when:** T01 targets pass with reproducible evidence and named host limits.
If persistence/cleanup dominates or backlog grows indefinitely, the gate fails;
measure and propose the smallest fix before further feature rollout. No hidden
checkpoint sampling, mandatory sleep or new device ceiling as a workaround.

### T12 — Backend post-delay contracts and compiler

**Status:** Backend implemented and focused acceptance verified. See the
[implementation spec](workflow_automation_improvements/t12_backend_post_delay.md).
Positive `postDelayMs` requires Runtime **0.3.0**; absent/zero is omitted from
compiled IR and does not raise an otherwise lower workflow minimum. T12–T24 use
the same 0.3.0 target build; Runtime execution/version defaults change in T13.

**Primary locations:**
[Editor Graph model](../a2matex-be/src/routes/workflow-validation/workflow-validation.model.ts),
[IR model](../a2matex-be/src/routes/workflow-compiler/workflow-compiler.model.ts),
[compiler](../a2matex-be/src/routes/workflow-compiler/workflow-compiler.service.ts),
and shared bounds/constants/fixtures.

Add the agreed common postDelayMs property next to timeout/retry policy. Validate
its integer/range/default and preserve it through live/frozen compilation.
Apply the chosen optional encoding and feature Runtime minimum. It is not a new
targetMode, per-handler action input or global Runtime config.yaml setting.

**Done when:** zero/absent values preserve zero pacing, nonzero values survive
compilation, invalid values reject and source/compiled fixtures match Runtime.

### T13 — Runtime post-delay ownership

**Status:** implemented and focused Linux-verified; Windows cross-build only.
An existing zero-delay protected-loop regression remains open. See the
[implementation spec](workflow_automation_improvements/t13_runtime_post_delay.md).
Target Runtime **0.3.0** through T24. The spec defines zero-default contract/parity,
graph-free deadline ownership, prompt Development Pause wakeup, Product parking/
expiry races, five focused acceptance groups and the editable API demo handoff.

**Primary locations:**
[Editor Graph model](../a2matex-runtime/internal/validation/editorgraph/model.go),
[compiler](../a2matex-runtime/internal/validation/service/compile.go),
[IR model](../a2matex-runtime/internal/execution/ir/model.go),
[IR decoder](../a2matex-runtime/internal/validation/runtimeir/decode.go),
runner/continuation and existing lifecycle permission adapters where necessary.

After final successful completion of a visit, publish its confirmed output and
remember the next node and settling deadline before parking can return ownership.
Wait before the successor using an interruptible existing-style helper. Resume
waits only until the saved deadline; it must not dispatch the successful action
again. Failed retries retain their own retry delay and do not each apply post-delay.

Pin End/no-successor handling from T01. Existing Delay nodes retain their duration;
an authored post-delay on them is additional explicit pacing. Protected expiry
can fence/park during the wait. Pending deadline remains graph-free RAM state;
no restart-resume or SQLite continuation snapshot is introduced.

**Done when:** zero/nonzero delay, repeated visits, Pause during waiting, Cancel,
owner exit and authorization expiry pass. Observed command ordering proves no
duplicate completed action. No handler-specific copy of this logic is added.

### T14 — Studio post-delay editing and persistence

**Implementation specification:**
[T14 — Studio post-delay authoring and persistence](workflow_automation_improvements/t14_studio_post_delay.md).
Implemented; focused automated acceptance and Linux managed compilation pass.
Interactive Studio/device, real Cloud sync and native Windows checks remain
pending. Target Runtime is 0.3.0; Linux and Windows resource binaries are rebuilt.

**Primary locations:**
[node configuration draft](../a2matex-ide/src/domain/workflow/node-configuration-draft.ts),
[command types](../a2matex-ide/src/domain/workflow/workflow-command.types.ts),
[commands](../a2matex-ide/src/domain/workflow/workflow-commands.ts),
[document schema](../a2matex-ide/src/domain/project/workflow-document-schema.ts)
and existing node settings UI/serialization.

Add the common field with default zero and clear units/validation. Preserve it
through editing, copy/paste, save/load and compilation. A bulk apply-to-selected
control is optional if it would delay required persistence/form work; record it
as follow-up rather than making Runtime interpret hidden editor preferences.

**Done when:** the publisher can set 1000 ms, save/reopen and observe pacing with
the matching Runtime. Changing delay does not alter targetMode or existing bindings.

### T15 — Shared Android element query adapter

**Implementation specification:**
[T15 — Shared Android element query adapter](workflow_automation_improvements/t15_shared_android_element_queries.md).
Implemented; focused Linux adapter/selector regression and race checks pass, as
do build/vet and Windows cross-builds. Real-device timing and native Windows
acceptance remain pending; no new workflow handler is registered in T15.
T15–T19 deliver Read Text plus one combined Check Element node. Check Element's
first probe is immediate; subsequent unsuccessful probes have a **2-second gap**.
Runtime remains 0.3.0. Polling belongs to T18, not this foundation task.

**Primary location:**
[existing hierarchy capture/parser](../a2matex-runtime/internal/platform/adb/hierarchy.go)
and its current tests/process runner seam.

Separate reusable capture/matching from Tap's coordinate resolution. Read bounded
XML once per probe; expose the accepted visible match/text result to callers.
Keep resource-ID validation, deadline propagation and temporary-resource cleanup.
Do not make Read Text/Check Element ask for screen size just to obtain a Tap coordinate.

Preserve current Tap/Long Press selection behavior. Define unique-read ambiguity
versus any-visible-match existence; malformed hierarchy/ADB failure is not absence.
Avoid stale global snapshots shared across actions/devices. Start with a fresh
capture per explicit query; optimize only after measuring it.

**Done when:** text, empty text, absent/duplicate/hidden nodes, malformed/oversize
XML, cancellation and device failure have deterministic results, and existing
selector-based action regressions still pass on the supported code path.

### T16 — Backend node definitions and publication contract

**Implementation specification:**
[T16 — Backend Read Text and Check Element contracts](workflow_automation_improvements/t16_backend_element_query_definitions.md).
Backend source and focused acceptance implemented; 248 selected tests, build
and lint pass. Database publication remains pending the matching T17/T18 Runtime
handlers and explicit authorization. See the spec evidence for limits.

**Primary locations:**
[Android definitions](../a2matex-be/src/routes/node-catalog/definitions/android-node-definitions.ts),
[node-definition contract](../a2matex-be/src/routes/node-catalog/node-definition.model.ts),
[capabilities](../a2matex-be/src/routes/node-catalog/definitions/capability-definitions.ts),
and existing definition validation/catalog sync tests and workflow compiler.

Add only Read Text (`android.read_text`) and Check Element
(`android.check_element`) definitions with exact inputs, outputs, capabilities,
defaults, timing bounds and required Runtime version. Check Element accepts
`selector_id` plus optional `waitMs` (default zero) and returns `exists` boolean.
Zero performs one capture; positive wait enables sequential probes. Absence is
false, while transport/XML errors and overall attempt timeout are node failures.
The T16 spec pins wait to 0..300000 ms, the Check Element default attempt timeout
to 330000 ms and an internal 30000 ms capture cap for T18. Its explicit search
expiry rules distinguish a prior valid absence from an initial capture timeout;
attempt/control cancellation always wins. Reuse catalog
schema/editor hints; do not create a parallel Studio field-definition map or a
new Backend module. Existing Set Variable/Input Text/Switch consume typed outputs.

Definition source can be reviewed before all handlers finish. Coordinate actual
catalog database sync/release publication with a Runtime build that implements
the claimed nodes. Do not seed/deploy a live catalog automatically from this plan.
No Prisma migration is expected for ordinary definition/JSON contract updates.

**Done when:** catalog/validation/compiler fixtures accept supported bindings and
reject wrong types, and a reproducible catalog handoff is ready for Runtime/Studio.
Wait Variable's existing definition is not a claim of executable support.

### T17 — Runtime Read Text node

**Implementation specification:**
[T17 — Runtime Read Text node](workflow_automation_improvements/t17_runtime_read_text.md).
Implemented and focused automated-verified: handler, registration, Backend parity,
committed Input Text/Set Variable bindings and editable examples pass. Runtime
stays 0.3.0; Check Element remains T18. Manual device/native Windows checks remain
pending; see the [demo guide](../a2matex-runtime/examples/t17/README.md).
The spec includes ordinary-input selector-pattern normalization so Unicode
whitespace validation agrees with the Backend and the T15 adapter.

**Primary locations:** new focused handlers under `internal/handlers`, the existing
[registration](../a2matex-runtime/cmd/agent/handlers.go),
[Runtime catalog snapshot](../a2matex-runtime/internal/validation/nodecontract/catalog_v1.json),
registry/output validation tests and existing editable demo location.

Add the thin Read Text handler over T15. Return the declared string from exactly
one visible match and preserve empty/missing text as an empty string without
content-description fallback. Resolve normal input bindings and
validate outputs using current services. Sync the Backend definition snapshot and
advertise only actual handlers in runtime-info. Do not add an independent parser
or HTTP endpoint per node.

Check Element registration belongs to T18; do not advertise a partial handler
that ignores positive `waitMs` values.

**Done when:** Read Text feeds Input Text/Set Variable
through declared output fields. Missing/ambiguous reads and ADB errors behave as
specified. Product privacy remains intact; raw hierarchy is not an event/log payload.

### T18 — Runtime Check Element, including optional waiting

**Implementation specification:**
[T18 — Runtime Check Element with optional waiting](workflow_automation_improvements/t18_runtime_check_element.md).
Implemented and focused automated-verified: handler, catalog/registration, Backend
parity, committed Switch routing and editable examples pass. Runtime stays 0.3.0;
Studio integration stays T19. Real-device/native Windows checks remain pending;
see the [manual guide](../a2matex-runtime/examples/t18/README.md).

**Primary locations:** focused handler beside the query-node family, current
[invocation](../a2matex-runtime/internal/execution/invocation/invoker.go),
registration/catalog/output fixtures and T15 query adapter.

Implement both immediate checking (`waitMs: 0`) and positive waiting in one
`android.check_element` handler. Probe immediately, then pause **2 seconds after
each completed unsuccessful probe** before the next capture. Use a named shared
constant and context-aware timers capped by remaining search/attempt time. No
public interval setting, overlapping/catch-up captures or retry-based polling.
Return `exists: true` on a visible match and `exists: false` on valid absence
through the search window; transport, XML and overall attempt failures stay
errors. Follow T16's explicit in-flight-capture deadline contract.

**Done when:** one-shot presence/absence, delayed appearance and search-window
false results are deterministic; actual failure stays distinguishable and
Cancel/owner stop interrupts promptly. One invocation creates one attempt, not
one attempt/event/database record per probe. Register/advertise the complete
handler and matching catalog snapshot, not the former Exists/Wait pair.
Existing node-boundary Pause behavior is documented; this task does not resume H6–H8.

### T19 — Studio query-node forms and output picker

**Implementation specification:**
[T19 — Studio Read Text and Check Element authoring](workflow_automation_improvements/t19_studio_element_query_authoring.md).
Implemented and focused automated-verified: forms, omission/reference preservation,
numeric validation, typed outputs, 28 tests and Linux managed compilation smoke
pass. Runtime stays 0.3.0; matching Linux/Windows resource binaries are copied.
Live catalog publication, actual-device GUI/Cloud and native Windows acceptance
remain separate pending deployment checks.

**Primary locations:** existing catalog loading/form renderer, node-definition
model, output picker and [local validator](../a2matex-ide/src/domain/workflow/workflow-validator.ts).

Consume T16 definitions, render selector input and Check Element's **Wait up to**
duration (zero means check once), with existing attempt timeout as an advanced
safety override. Explain the fixed two-second gap plus actual capture time. Expose declared
boolean/string outputs. Make the same source/binding types survive save/load and
Runtime compilation. Display supported-handler/version incompatibility; do not
show Wait Variable as executable just because this family contains another Wait.

**Done when:** publisher authors Check Element-to-Switch and Read-to-Input Text without
manual JSON changes, and can configure immediate versus waiting behavior. Verify against the
matching Runtime build after T17/T18; record failures caused by inaccessible game UI.

### T20 — Publisher-message contract and Backend compilation

**Status:** Backend implemented and focused acceptance verified. Studio is
implemented under T21; Runtime emission is implemented under T22. See
[T20 — Publisher-message contracts and Backend compilation](workflow_automation_improvements/t20_backend_publisher_messages.md)
for exact source/IR normalization, UTF-8 bounds, outcome semantics, event shape,
source mapping, focused acceptance and the T22/J13 event-union handoff.

**Owners:** Backend/specs. **Sources:** common Editor Graph/IR models, validators,
live/frozen compiler, node-configuration handoff and
[prepared J13](components/a2matex-runtime/j_protected_execution/j13_authorization_state_signals.md).

Specify optional common messages.success/messages.failure, plain-text byte/length
bounds, empty/default encoding, final failure/timeout behavior and Runtime minimum.
No variable/secret interpolation or expressions. Preserve messages through draft,
frozen compilation and encrypted package build. Do not create a new node, module,
per-handler field map or targeting mode.

Update authoritative event/privacy/IR contracts and J13's explicit public allowlist
for a PUBLISHER_MESSAGE shape carrying only run/device correlation, timestamp,
cursor, outcome and approved text. Keep raw technical events private. Define
atomic outcome publication, retry suppression and reconnect deduplication.

**Done when:** invalid/oversized values reject, absent values preserve current
behavior, Backend/local fixtures agree and J13 implementation has a clear public
contract. Package text is intentionally disclosed; it is not arbitrary device
data. This task does not implement Product SSE or modify Launcher code.

### T21 — Studio publisher-message editing

**Status:** Studio implemented and controlled automated acceptance verified;
installed-Studio acceptance with the matching T22 Runtime remains pending T23. See
[T21 — Studio publisher-message authoring and monitoring](workflow_automation_improvements/t21_studio_publisher_messages.md).
Common authoring, strict document/serializer support, the Development SSE union,
native bounded observation and the Run-panel display are implemented. The four
approved acceptance groups pass; the complete Studio suite has 39 passing tests.
Typecheck/lint/desktop build pass. No resource binaries were changed. Actual
Runtime compilation/emission is controlled-verified under T22; installed-Studio
acceptance still requires a matching build and T23 observations.

**Owner:** Studio member. **Sources:** common node-settings draft/commands,
document schema and existing save/load/compiler integration.

Add optional success/failure text inputs, limits and clear customer-visible labels.
Default to disabled/absent. Preserve through editing, copy/paste and save/load;
do not store solely in canvas metadata. Explain that action success is command
success; use verification nodes for application/business assertions. No automatic
message on every Tap and no parallel catalog/handler configuration map.

Extend the closed Development event union for PUBLISHER_MESSAGE without weakening
existing event validation. Reuse the native observation and RunStatusPanel to
retain at most 100 recent group messages, filter by selected device and preserve
cursor/snapshot/reconnect behavior. No new log transport/table or silent replacement
of technical step events. Coordinate Runtime emission with T22.

**Done when:** a publisher authors/reopens a message and observes it with T22's
Development stream. Controlled Studio and Runtime acceptance are complete;
installed-Studio observations remain T23. Customer delivery remains J13/T24.

### T22 — Runtime committed publisher messages

**Status:** implemented and controlled Linux acceptance verified. See
[T22 — Runtime committed publisher messages](workflow_automation_improvements/t22_runtime_publisher_messages.md)
for exact source/IR parity, final-outcome selection, atomic ordering/idempotence,
the data-preserving five-type Goose migration, Development/Product boundaries,
bounded retention, the required frozen CREATED snapshot/cursor correction, source
mapping, executed evidence and remaining integration gates. Runtime remains
0.3.0; no second Studio SSE connection is introduced. Installed-Studio, native
Windows, real-device and sustained acceptance remain separate under T23/T11.

**Owner:** Runtime. **Sources:** source/IR decode/compile, runner/attempt
coordinator, finish checkpoint, event validation/journal, Development event delivery
and API tests. Add a necessary event-union migration under existing conventions.

Implement message emission in the shared execution path, not each handler. Add
one configured success event with the confirmed outcome, or one failure after
retry decisions are exhausted/handled. Transient retry failure, Cancel and expiry
do not masquerade as final action failure. No message before commit, no duplicate
on checkpoint replay and no extra commit solely for text. Post-delay does not
reclassify an already successful action.

Reuse the 10,000-event journal, including enabled messages in retention pressure.
Bound message size and consumer buffers; test rapid repeated messages. Extend
Development delivery through its explicit contract while retaining Product
suppression. Prepare durable safe Product messages for J13, but do not bypass the
unimplemented Product endpoint/privacy projection or copy raw node events.

**Done when:** Backend/local compilation, retry/rollback/replay/final failure and
repeated visits produce correct bounded events with no sensitive substitution.
Both message-enabled/disabled performance is recorded. Product streaming remains
pending J13 even when these durable events exist.

### T23 — Integrated acceptance, documentation and handoff

**Status:** acceptance tooling/examples implemented; full host/sustained gates
remain open. See
[T23 — Integrated acceptance, measurements and handoff](workflow_automation_improvements/t23_integrated_acceptance_and_handoff.md)
for the canonical combined graph, four focused acceptance groups, opt-in T11
integrated-profile extension, exact performance/storage gates, manual observations
and J13/T24 handoff. The user has observed Studio message delivery; this is partial
manual evidence, not combined or sustained acceptance. Runtime remains 0.3.0.
Four focused groups, compiler parity and regression/race/build checks are recorded
in [T23 results](workflow_automation_improvements/t23_results.md). Short measurement
results are recorded separately; native Windows, real-device and sustained
acceptance must not be inferred from tooling completion. No engine/API change,
migration, dependency, device command or other-platform source edit is included.

**Owners:** Runtime/QA; each platform member owns its integration evidence.

- Run a combined loop with Tap, post-delay/Check Element, Read Text, variable use,
  conditional exit/Cancel and configured messages. Verify outcomes, fresh values,
  no duplicate completed action and checkpoint/message publication ordering.
- Re-run T11's representative workloads with these features, messages enabled
  and disabled, SSE connected/disconnected and screenshot eviction. Record the
  effect on throughput, p95 latency, RAM, database/WAL and artifact files.
- Verify Backend/local compiler/Studio parity, migrations and cleanup under
  active/paused execution, replay-floor/history gaps and retained screenshots.
- Run appropriate existing/focused/race checks, Linux build/vet and Windows
  cross-builds. Record native Windows and real Android evidence separately;
  one Waydroid endpoint is not independent multi-device proof.
- Update the existing Studio/Launcher integration guides and authoritative
  contracts with exact implemented versus pending APIs. Product message APIs are now implemented under J13; Launcher UI acceptance
  remains separate. Never use Development SSE for Product data.
- Review prepared J13 against T20's public message contract, bounded retention,
  payload privacy and renewal/expiry behavior. Resume Phase J step 25 afterward.

**Done when:** Runtime/Studio acceptance is recorded, performance/storage targets
are met on named hosts and the Launcher owner has a concrete J13/T24 handoff.
Do not mark customer-message streaming complete before J13 and T24 acceptance.

### T24 — Launcher customer-message integration after J13

**Owner:** Launcher member. **Dependencies:** delivered T23 handoff and implemented J13; Launcher code/acceptance remains planned.
This is the message-consumption portion of [Phase J step 26](phase_j_implementation.md),
scheduled after J13, not another task after the broader Launcher integration.
T23's controlled handoff is delivered; its outstanding host/sustained acceptance
remains open and must not be inferred from T24 completion. Keep the 1–2-hour
estimate scoped to message consumption, not all authorization/renewal integration.

Use the existing Launcher integration guide's now-implemented Product observation
APIs and safe publisher-message kind. Render static text with device identity from
the safe snapshot mapping. Deduplicate by processed cursor, bound displayed log
entries and follow snapshot/reconnect repair when replay history expires.
Reconnect must never start another run or re-dispatch a completed node.

No raw node/ADB details, access tokens in SSE URLs or fabricated business-success
claims. Missing publisher text does not hide run failure/authorization signals.
Test mixed authorization/state/message traffic, disconnect/replay, rapid messages
and truncation. Full history is not promised; do not add an export/archive service.

**Done when:** the Launcher member records real Product message delivery and
reconnect/expiry acceptance against J13. Until then label customer-visible
messages pending, even if Studio/Development tests pass.

## 6. Platform ownership and implementation boundaries

| Platform    | Required work                                                                                                   | Boundary                                                                                        |
| ----------- | --------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Backend     | Cycle/binding/compiler parity, feature minimum versions, post-delay/messages in frozen IR, selector definitions | Existing modules/shared compiler; no execution service or lease redesign                        |
| Runtime     | Visit migration, bounded maintenance, runner/controls, pacing/queries/messages, performance evidence            | Existing SQLite/checkpoint/event infrastructure; no new daemon, database or persisted variables |
| Studio      | Loop edges, common delay/message settings, catalog forms/output picker, validation and save/load                | Studio member owns source and acceptance; no second node schema map                             |
| Launcher    | Existing Product controls/renewal continue; customer-message consumption after J13                              | No loop authoring or new loop-start endpoint; use safe Product APIs                             |
| QA/operator | Baseline, retention/migration/fault acceptance, sustained run and named host/device evidence                    | No production-data cleanup, unapproved deployment or cross-build-as-native claim                |

Runtime migrations are expected for visit identity and the new persisted message
event union; exact SQL is reviewed in those implementation tasks. Preserve
existing data and follow migration approvals. Ordinary Backend JSON/catalog
changes do not require a Prisma migration unless a real schema need is found.
Coordinate catalog publication with actual handler builds; no live seed/deploy
is authorized here. Do not force existing installed Products to update merely
because new capabilities are available for newly authored workflows.

## 7. Acceptance and completion records

| Milestone                   | Required evidence                                                               |
| --------------------------- | ------------------------------------------------------------------------------- |
| Functional loop API         | T01-T09 accepted; cleanup included, not merely a return edge demo               |
| Publisher-authored loop     | Functional API plus T10                                                         |
| Overnight-ready loop        | T11 meets agreed performance/storage targets; native/live gaps explicitly named |
| Runtime/Studio improvements | T12-T23 accepted; customer-message Product streaming still pending J13/T24      |
| Customer-message delivery   | J13 implemented and T24 accepted against actual Product APIs                    |

Do not merge these into one Completed checkbox. Every task starts Planned with
an Unassigned owner name; record In progress, Ready for review and Accepted only
with reviewable evidence. Use this record at handoff:

```text
Assignee / platform:
Started / completed:
Files / review reference:
Tests / manual observations / host and devices:
Performance / RAM / database and WAL / artifact measurements:
Compatibility / migration / catalog publication:
Remaining limitations / acceptance decision:
```

T01's exact budgets and workload targets are a prerequisite for implementation,
not values to guess inside services or tune after acceptance. Baseline and soak
are both required; one cannot replace the other. If the game exposes no usable
resource ID, accept generic selector behavior against an accessible app and mark
game-specific money reading unsupported pending separate image/OCR work.

## 8. Return to Phase J and deferred work

Resume [Phase J step 25 / J13](phase_j_implementation.md) using the delivered
T23 controlled evidence and handoff. Full T23 acceptance remains open: carry
installed-Studio, real-device and native-Windows observations into the applicable
manual acceptance at steps 27, 31 and 34; record the applicable 8–12-hour runs
separately. Continuing implementation does not waive a gate, imply overnight
readiness or close T23.
The [prepared J13 spec](components/a2matex-runtime/j_protected_execution/j13_authorization_state_signals.md)
is retained, not cancelled/renumbered/implemented by this plan. T20/T22 message
contracts and emission are implemented; J13 extends the five-type event journal
with safe Product delivery. T24 follows inside Launcher step 26. Keep steps 25–34
in order, with no new Runtime phase or Backend module. Steps 27–34 cover the
combined loop/query/delay/message workload, fresh-session reauthorization,
live-only RAM continuation and verified Launcher guidance as detailed there.

Forever does not grant forever authorization. Protected runs need timely Backend
renewal plus local J12 submission; expiry fences further actions. Keeping the
owner open/minimized is allowed; closing it shuts Runtime down. Restart does
not resume old runs or restore scoped variables. Verify existing cleanup/expiry
and later J14 reauthorization rather than adding another renewal engine here.

Wait Variable H6-H8 remains lowest-priority deferred. Image/OCR, formatted-number
parsing, a dedicated rapid-tap/batched execution mode, full archival logs, seven-day
run purging and richer loop UI are separate proposals. A persistence optimization
is considered only if measurements fail the agreed gate; bounded attempt/artifact
retention itself is required now and is no longer deferred.

The deferred T25–T37 extension below does not change the return-to-J13 sequence
or delay the currently prioritized tasks. Resume it only when explicitly chosen.

## 9. Deferred list-item finding and collection (T25–T37)

### Overview

Find an exact item even when its card/row has no resource ID: identify the list,
define the repeating item boundary, match attributes of descendants within that
item, and resolve the configured action target. Return scalar screen coordinates
so existing Tap/Long Press nodes can act through node-output bindings. Collection
is a second milestone because the existing binding/variable model is scalar-only.

**Status:** all thirteen tasks are Deferred / Unassigned. These are implementation
sketches, not completed implementation specs. Inspect the current code, finalize
contracts, release compatibility and focused acceptance before starting each task.
No new node type identifier, endpoint, release or live catalog is published here.

```mermaid
flowchart TD
    P[Current priorities and Phase J] -. Resume later .-> C[T25 Contracts and Backend definition]
    C --> B[T26-T27 Dynamic action bindings]
    C --> M[T28 Hierarchy matcher]
    M --> F[T29 Runtime search and scrolling]
    F -. Not found or error .-> E[Stop or configured error branch]
    B --> A[T30-T32 Studio authoring and find-and-act acceptance]
    F --> A
    A --> Q[T33-T37 Bounded collection and acceptance]
```

### Shared behavior and boundaries

- **Selector:** configure list container, repeating item boundary, AND-combined
  conditions and a target inside the matching item (or the item itself). Support
  ID, exact/contains text, content description, class and explicitly exposed
  states as applicable. Container selection must also work without a resource ID.
  Keep literal/reference bindings for expected scalar values; do not require an
  unreviewed generic object-valued binding engine just to express selector rules.
- **Item scope:** a title and seller must match within the same item. Do not
  combine descendants of different cards, infer arbitrary ancestors, or persist
  snapshot node IDs, absolute hierarchy depth or item indices as business identity.
  Publisher-confirmed structure may be app-specific; there is no built-in Shopee
  or Messenger adapter and no assumption that opaque descriptions are stable IDs.
- **Matching policy:** First match means first encountered from the current list
  position in the configured direction. Require one rejects multiple matches in
  the captured view; it cannot establish uniqueness across unseen pages. Multiple
  targets inside a selected item must also be handled explicitly, not picked
  silently. No OCR, XPath or formatted-price parsing in this extension.
- **Single-result output:** require integer `x`, `y`, `left`, `top`, `right`,
  `bottom` plus string `text` and `contentDescription` on success. Coordinates
  refer to the selected target's visible screen-pixel bounds, not the Studio
  canvas. Missing attributes are empty strings. Not found within search limits is
  a distinct error using existing STOP/error-branch handling; do not combine this
  contract with the earlier optional-coordinate `found: false` proposal.
- **Coordinate lifetime:** the result is a snapshot, not a durable Android handle.
  Find leaves the target visible. Tap/Long Press consume its scalar outputs;
  after scrolling/navigation/layout changes or a pause that permits movement,
  publishers must find again. Per-device outputs remain isolated, and failed
  revisits must not expose stale coordinates as fresh successful output.
- **Search controls:** publisher configures direction, maximum scrolls, total
  search timeout, gesture distance/duration and settling delay. Zero maximum
  scrolls means one initial view search. Compute gestures from fresh visible
  container bounds, with edge margins and overlap; distance is container-relative
  finger movement, not guaranteed content displacement. Advanced gesture-area
  override handles overlays/unusual layouts; no silent whole-screen fallback.
- **Efficiency/lifecycle:** capture once per pass and match locally; do not issue
  ADB calls per child or repeatedly traverse entire subtrees for every predicate
  when a bounded traversal/index can be reused. Release old snapshots. Bound XML,
  nodes, predicates, search time and results; choose concrete budgets in the specs.
  No per-probe XML/screenshots, DB rows or events. Preserve existing attempt
  checkpoints, controls, device isolation and Product authorization gates; do not
  hide repeated gestures from cancellation/expiry checks or redispatch taps.
- **Failure:** distinguish absence from ambiguous containers/targets, invalid
  selector structure, malformed XML, device failure and overall attempt timeout.
  Identical captures may indicate stalled/loading content, not proven list end.
  Exactness is limited by exposed attributes, duplicates and app layout changes.
- **Collection:** extract named fields, not whole XML trees or reusable element
  handles. Require result/byte limits and a declared deduplication key. Return
  records, count and an explicit stop reason, with partial/limit semantics pinned
  in T33. No claim of exhaustive collection from a dynamic/infinite list; earlier
  pages' coordinates are stale. Acting on an old record requires re-finding it.
  A general For Each/array-iteration node is separate work, not implied here.

### T25 — Find Element contracts and Backend definition

**Owner:** Backend/specs. **Depends:** T15–T19 baseline and explicit resumption.

Merge shared-contract design with the Backend catalog/validator/compiler task.
Define the node identifier, selector representation, expected-value bindings,
search policies, outputs/errors, exact budgets and feature-derived minimum Runtime
version. Reuse existing node-catalog/workflow-validation modules and frozen IR
paths; produce shared parity fixtures. Map target bindings to both Editor Graph
and Runtime IR without treating executable selector rules as loose editor metadata.

**Done when:** definitions compile/freeze deterministically, invalid scope/policies
are rejected, and Runtime/Studio owners can implement from the fixtures. Database
publication waits for the matching installed handler; no publication in this task.

### T26 — Backend/Runtime dynamic targeting bindings

**Owners:** Backend/Runtime. **Depends:** T25.

Remove literal-only restrictions consistently for supported targeting fields of
Tap, Long Press, Swipe and Screenshot. Reuse scalar binding resolution and existing
handlers. Preserve mode-specific fields, types, limits and literal diagnostics;
validate producer references/types statically and actual resolved values before
dispatch. Screenshot start/end ordering must be checked after resolution when
either endpoint is dynamic; retain compile-time checks when values are literal.

**Done when:** shared fixtures agree across both validators/compilers and actual
action execution consumes valid node outputs; missing/wrong-type/out-of-range
values fail before device dispatch. No generic new binding engine or target mode.

### T27 — Studio dynamic targeting inputs

**Owner:** Studio. **Depends:** T26.

Use existing binding controls for literal, workflow input, node output, Flow and
Global variables wherever the catalog permits. Preserve device picking as an
explicit literal assignment; opening/cancelling the picker must not overwrite a
reference. Keep save/load/undo/serialization and compatible output filtering.

**Done when:** a publisher configures X/Y from a preceding producer and both values
survive reopen/compile; incompatible outputs and invalid resolved values remain
rejected by the platform that owns each check.

### T28 — Runtime hierarchy matcher

**Owner:** Runtime. **Depends:** T25 and existing T15 adapter.

Extend the shared hierarchy parser with required attributes and parent/descendant
relationships. Implement bounded item-scoped matching against one capture, with
explicit container/item/target uniqueness and visibility rules. Reuse existing
query infrastructure and preserve Read Text/Check Element/resource-ID action
behavior; expanding their public selectors is not automatic scope for this task.

**Done when:** controlled hierarchies cover ID-less cards, nested labels, duplicate
titles, separate-row conditions, nested lists and ambiguous targets; no ADB call
is needed per item/child and prior selector regressions remain passing.

### T29 — Runtime Find Element search and scrolling

**Owner:** Runtime. **Depends:** T26, T28.

Add the handler/registration/installed contract over the matcher. Search first,
then gesture within the selected container, settle and recapture until the policy
is satisfied or a budget stops the search. Recompute bounds, enforce deadline/
cancellation/authorization precedence, and keep all probes within one attempt.
Return target coordinates and attributes only after a confirmed successful visit.

**Done when:** controlled devices demonstrate first/unique matching, zero-scroll
search, small/horizontal containers, nested scrolling, no-progress handling and
safe cancellation/expiry. Retained detail is per attempt, not per search pass.

### T30 — Studio selector builder

**Owner:** Studio. **Depends:** T25; T28 matching fixtures for semantic parity.

Expand the existing inspector to pick elements without resource IDs and inspect
their hierarchy. Let the publisher confirm list container, item boundary,
descendant predicates and target. Preview highlighted matches and ambiguity using
the shared matching semantics; preview must not scroll or execute actions silently.

**Done when:** an ID-less product card or conversation row can be described and
previewed without writing JSON or storing snapshot IDs/index-based identity.

### T31 — Studio Find Element configuration and output integration

**Owner:** Studio. **Depends:** T27, T29, T30.

Compose the selector builder with policy/direction/scroll/timeout/settling controls
and typed output selection. Explain current-position search, first-match ordering,
visible-view uniqueness and coordinate freshness. Preserve bindings and selectors
through Save/Discard, undo, reload and Cloud payload serialization.

**Done when:** author Find → Tap and Find → Long Press entirely in the UI, with
correct success/error branches and compatible scalar coordinate bindings.

### T32 — Find-and-act acceptance and guide

**Owners:** Runtime/Studio/QA. **Depends:** T25–T31.

Deliver an editable example and an onboarding guide: prepare the device, inspect
hierarchy, pick item structure, compile, run and observe search/actions/errors.
Verify duplicates, missing items, scrolling/loading, small containers, stale
coordinates, Pause/Resume/Cancel, device isolation and protected expiry. Measure
capture/search latency and bounded RAM/storage; distinguish controlled fixtures,
real Android, native Windows and cross-build evidence.

**Done when:** exact-item search followed by an observable Tap/Long Press is
accepted independently of collection. Update existing integration guides and
coordinate source catalog publication, matching Runtime builds and Studio bundles.

### T33 — Collection/extraction contracts and Backend definition

**Owner:** Backend/specs. **Depends:** T32.

Define collection mode, named per-item field selectors/attributes, extraction
types, missing-field policy, explicit deduplication keys and bounded result/byte
budgets. Pin record/count/stop-reason output and partial-result/error behavior.
Extend catalog, validation and frozen compilation with parity fixtures. Do not
use generic duplicate text as a guaranteed identity or rename limited search to
an exhaustive "all items" promise.

**Done when:** owners agree exact collection schema, typed access and empty/partial/
limit behavior; compatibility impact is explicit before shared engine changes.

### T34 — Runtime collection-value support

**Owner:** Runtime. **Depends:** T33.

Extend output validation/storage and binding access only as required by the T33
collection contract. Cover bounded arrays/records, typed field/index access,
missing/out-of-range failures, copying/ownership and existing output/event limits.
Preserve scalar consumers and scalar variable limits; no automatic arbitrary
object variables, JSON-string workaround or silent output truncation.

**Done when:** declared collection outputs and supported consumers work through
the real execution path with bounded memory and existing scalar behavior intact.

### T35 — Runtime collection search

**Owner:** Runtime. **Depends:** T29, T34.

Reuse the search/matcher for item extraction over successive captures. Deduplicate
overlap using the declared key, bound the key set and records, and stop according
to result/byte/scroll/time/no-progress policy. Release captures and never persist
an internal probe history. Preserve cancellation, errors and Product privacy.

**Done when:** repeated pages do not multiply collected records, all limits have
explicit outcomes, and no element handle/old coordinate is presented as actionable
after moving to another page.

### T36 — Studio collection authoring

**Owner:** Studio. **Depends:** T33–T35.

Add extraction names/field pickers, deduplication configuration, result/byte limits
and supported typed collection bindings. Make partial results and stop reasons
clear. Preserve selector/policy serialization and existing scalar output picking;
do not expose an unimplemented For Each action or imply collected items remain
visible. Broader array iteration requires a separate approved plan.

**Done when:** a publisher authors, saves and consumes a bounded collection using
only supported binding operations against a matching Runtime build.

### T37 — Collection acceptance and guide

**Owners:** platform owners/QA. **Depends:** T33–T36.

Extend the accepted guide/example with multi-page extraction, overlap, duplicate
keys, dynamic/infinite lists, missing fields, partial results, cancellation and
result/byte/deadline limits. Observe output-size enforcement, RAM and retained
SQLite/event detail; verify Product delivery does not expose raw protected fields.
Document re-finding before actions and the lack of implicit collection iteration.

**Done when:** bounded collection works end-to-end with measured limits, explicit
stop reasons and documented platform/device evidence. Keep unverified native
Windows, live catalog and app-layout coverage separately pending.
