# J15 — Real Backend integration acceptance

## Overview

Prove that a Backend-built encrypted Product can be downloaded, authorized and
executed by the shipped Runtime, then renewed and reauthorized without starting
another run. J1–J14 already implement these capabilities. J15 supplies the missing
live integration evidence and repairs narrowly scoped acceptance gaps.

An opt-in test client performs the Launcher API sequence. The Launcher UI is not
required, so this work can proceed while its developer integrates the handoff.
Runtime never receives the customer's Backend token or calls Backend itself.

```mermaid
flowchart TD
    C[J15 opt-in client acting as Launcher] --> B[Real Backend and published test Release]
    B --> P[Download encrypted package and issue signed permission]
    P --> C
    C --> R[Owned Runtime 0.3.0 over local HTTP]
    R --> D[Controlled ADB journal or explicitly selected Android device]
    R --> S[SQLite safe history and Product SSE]
    S --> C
    C --> V[Compare identity, outcomes, continuation and privacy]
    V --> X[Cancel and stop owned child]
    V -. Separate acceptance .-> L[Launcher UI and native host checks]
    R -. Crash or owner loss .-> I[Exit and retain interrupted history without resume]
```

**Status — 2026-12-08:** opt-in harness, portable controlled ADB, readable examples
and focused local acceptance are implemented. Runtime remains **0.3.0**. See
[J15 results](j15_results.md) for executed checks and open gates. No live Backend,
real Android or native Windows acceptance is claimed by the controlled tests.

## 1. Scope and completion boundaries

| Deliver here | Keep separate |
| --- | --- |
| Opt-in HTTP client using real package-download, START, renewal and REAUTHORIZE responses | Launcher implementation and UI acceptance |
| Actual built Runtime, owned process, real SQLite and real Product SSE | Native Windows execution cannot be replaced by a cross-build |
| Four focused acceptance groups, readable usage and redacted results | Real Android and overnight capacity require their own recorded runs |
| Audit missing fixtures and reproduce known regression failures | No new authorization protocol, API, migration, dependency or engine redesign |

Use a disposable local Backend environment or an explicitly approved test tenant.
Normal issuance writes authorization records even if Android is controlled.
Never point an ordinary test run at business accounts or an existing user store.
Missing credentials, packages or native hosts remain **Pending**, not Pass.

J15 tooling may be delivered before all external acceptance completes. Report
these separately as `tooling implemented`, `live Backend accepted`, and the host/
device gates. Phase J cannot close with an unresolved required regression.

## 2. Prerequisites and test data

Prepare these through existing Backend workflows before running the client.
J15 must not create a second publisher, entitlement or package-build subsystem.

| Resource | Required preparation / preflight |
| --- | --- |
| Backend | Record commit, API prefix and test environment. Enable authorization, database/queue/build/key/storage services, and the three existing route permissions |
| Signing trust | Configure the active Backend signing key normally. Supply only its matching public key ID/PEM to Runtime YAML |
| Eligible user | Active authenticated test user with entitlement/access lasting beyond the scenario and permission for download, authorization and renewal |
| Denied user | Separate test user without entitlement, but with route permission, so eligibility denial is exercised rather than only permission middleware |
| Published Release | Actual build job completed, immutable package uploaded, download available, key retrievable by Backend. Capture Product/Release/version/hash/build provenance |
| Older Release | If available, a still-eligible installed Release different from cloud latest for optional-update acceptance. Otherwise record this case Pending |
| Runtime | Build 0.3.0 from the reviewed checkout. Use a fresh SQLite/artifact root, loopback address and private owner channel |
| Android | Default is controlled ADB with persistent dispatch journal. Real mode requires explicit serial selection and a safe test application/screen |
| Time | Synchronize host clocks. Read signed refresh/expiry values. Backend test configuration may shorten lease duration and renewal lead within its existing limits |

The Backend settings are `EXECUTION_LEASE_DURATION_SECONDS` and
`EXECUTION_LEASE_RENEWAL_LEAD_SECONDS`, with lead strictly less than duration.
Do not edit production settings or introduce test-only Runtime clock bypasses.
The effective grant must fit the next node's timeout plus authorization margin.
An access cap that prevents advancing deadlines is a negative case, not a reason
to weaken this check. Wall-clock expiry tests need an explicit sufficient budget.

Publish one finite and one cyclic workflow using the existing catalog/compiler.
Reuse [T23 examples](../../../../a2matex-runtime/examples/t23/README.md) as the
authoring base, adapting the test app's selectors and coordinates before building.

- Finite workflow: Start, Tap, post-delay, Read Text, Check Element, Switch,
  downstream input/output binding, publisher messages and End.
- Cyclic workflow: controlled Switch back-edge through actions and element
  queries, stable Flow/Global values and committed node output used after a hold.
  Keep it running until explicit Cancel. Avoid an unpaced empty Switch loop.
- Include success and routed failure outcomes so messages are verified as final
  outcomes. Check Element false is a successful boolean result, not a failure.
- For two devices, supply distinct typed inputs and distinguishable dispatches.
  Reuse controlled J14 tests for intricate retry timing instead of duplicating
  every internal interleaving in a slow live test.

Only real Backend build output satisfies package provenance. Locally generated
J11 encrypted packages and signed protocol vectors remain useful regression data
but cannot substitute for this Release.

## 3. Opt-in harness and invocation contract

Add `internal/services/productrun/backend_integration_test.go` in the existing
`productrun_test` package. Reuse process/API helpers where practical; extract a
small shared helper only when needed. Do not build a parallel client framework.

Implemented opt-in entry point:

```sh
go test ./internal/services/productrun -run '^TestJ15BackendIntegration$' -count=1 -timeout=30m -args -j15-config=/absolute/private/j15.json
```

PowerShell uses the same arguments with a quoted absolute Windows config path.
The test file registers `-j15-config`. When absent, skip the live test with a clear
reason. When supplied, invalid configuration, unavailable prerequisites, failed
assertions or timeout fail the invocation. Never silently replace Backend calls
with fixtures. The command is available; live results require the operator-provided prerequisites.

The private harness JSON contains these closed fields:

| Field | Meaning |
| --- | --- |
| backendBaseUrl | Exact Backend base including API prefix. HTTPS except explicitly selected loopback development |
| eligibleTokenFile / deniedTokenFile | Absolute files containing test access tokens. Read into RAM, never copy to reports or child environment |
| productId / finiteReleaseId / cyclicReleaseId | Exact published test selections for the two workflows under one test Product. Explicit Release IDs prevent an accidental cloud-latest change during a run |
| olderReleaseId | Optional still-eligible Release for optional-update verification |
| runtimeBinary / runtimeConfig | Absolute agent binary and selected YAML with trusted public keys and ADB configuration |
| deviceMode / adbSerials | CONTROLLED or ANDROID. ANDROID requires a nonempty explicit list, never auto-select all connected devices |
| deviceInputs | Object keyed by Release ID, then by selected serial, containing each typed input object matching that Release's schema |
| outputDirectory | Dedicated private evidence root. Refuse an existing nonempty scenario directory |
| scenarioTimeout | Positive overall bound, large enough for actual expiry and reauthorization |

Secrets and machine settings are not committed examples. Supply a token-free
configuration template and explain how to create the token files manually. This
test-client configuration does not change Runtime's YAML configuration policy.
No new Runtime application environment overrides are introduced.

Install each selected Release in a separate scenario root so the finite and
cyclic versions never overwrite a live installation. Never update the package
while its preparation or run remains in use.

The harness creates an isolated child state directory using existing supported
OS/test isolation, preserving isolation from Studio/Launcher stores. Run the
agent with `--config <yaml> --owner-stdio` and a loopback listener. Retain stdin
as the owner channel, parse the private readiness handoff, then authenticate
`GET /runtime-info` before each operation. Readiness failure invalidates the
session; never silently launch a replacement and resume its predecessor's run.

Use bounded HTTP bodies, per-request deadlines within the scenario budget,
context cancellation and streamed SSE parsing. Do not auto-follow authenticated
redirects. Download through the existing HTTPS storage/redirect policy without
forwarding the Backend token to object storage. Do not log raw HTTP bodies.
Use a ten-second connection/header bound, the existing local API guide's operation
timeouts, and at most one same-body transport/5xx retry per mutation. Never retry
a definite 4xx blindly. Access-token expiry fails the scenario with a safe setup
message; this client does not implement another login/refresh subsystem.

## 4. Successful execution: exact integration sequence

Canonical DTOs remain in the [Launcher API guide](../integration/launcher.md).
Use them directly; do not invent J15-only endpoints or send wrapper objects to
Runtime. Backend responses are wrapped once under `data`; Runtime responses are
bare. Retain each original mutation body and UUID in client RAM for its retry.

| Order | Call / action | Assert |
| --- | --- | --- |
| 1 | Backend GET /products/{productId}/package-download?releaseId={releaseId}, Backend Bearer | data.package identity/hash, fileName, decimal packageSizeBytes, expiring downloadUrl |
| 2 | Download bytes, verify byte count and SHA-256, then activate in isolated products/{productId}/{fileName} | Exact Backend artifact. Never substitute a newer Release or decrypt locally |
| 3 | Runtime POST /product-packages/input-schema with packageRef and launcherVersion | Public schema and installed identity/hash agree with download and intended Release |
| 4 | Runtime POST /devices/refresh, then inspect readiness | Whole selected set is ready. No device-count ceiling or silent selection reduction |
| 5 | Runtime POST /product-sessions with fixed prepare UUID, purpose START and package selection | 201, fresh execution/session/public key, previousLeaseFamilyId null |
| 6 | Backend POST /execution-authorizations with separate fixed UUID and all prepared START binding fields | 201, matching execution/session/package, signed lease plus keyEnvelope |
| 7 | Runtime POST /product-runs with third fixed UUID, prepared session, inner authorization and typed devices | 201 frozen admission snapshot and cursor, same execution ID, no wait for completion |
| 8 | Open Runtime GET /product-events from the 201 cursor | Initial and subsequent safe events/messages are not lost even if work outruns the response |
| 9 | Runtime GET /product-runs/{id} and /authorization | Coherent safe snapshot, actual progress and current accepted permission |
| 10 | Finish finite run or Cancel cyclic run and stop child | Durable terminal history, joined work, no later dispatch |

Local calls use only the local Bearer. Package reading/preparation/start use
`X-A2MaTeX-Package-Directory` as one URI-component-encoded absolute root.
`packageRef` is `<productId>/<chosen filename>.a2m`; Release ID comes from the
manifest. Allow files beside the package. Use OS paths, including redirected
OneDrive Documents paths on Windows, without concatenating Unix separators.

Replay the original START after admission using the same UUID: 200, no additional
run/dispatch. Handle uncertainty using that saved request, not another prepare.
Backend OAEP replay may produce different envelope ciphertext. Preserve the
original local submission and do not overwrite it with a later Backend response.
State clearly when Backend receipt retention makes an old replay unavailable.

## 5. Renewal and expiry continuation

### Renewal while permission remains valid

1. Retain currentLeaseId and sequence from the latest signed Backend grant.
   Decoding claims for request construction is not Runtime trust verification.
2. At refresh or ATTEMPT_BUDGET notification, send Backend
   POST /execution-authorizations/{leaseFamilyId}/renew with exactly
   `{requestId, executionId, runtimeSessionId, currentLeaseId, sequence}`.
3. Require 201, or 200 for identical current replay, and authorization containing
   lease/serverTime only. Submit it with a separate retained local UUID to
   POST /product-runs/{id}/authorization/renew. Require 200 AuthorizationView.
4. Observe one committed advancing ACTIVE view. Group/device identities, session,
   inputs, outputs and variable scopes remain. No package read or decrypt occurs.
5. Repeat while explicitly user-paused: accepted permission must not Resume it.
   Resume explicitly through Product actions. Same-request local replay must
   create no extra mutation/event or completed-action redispatch.

Backend success alone is not local acceptance. Simulate a lost response by
discarding the response in the client, then retry the exact saved body. An expired
local grant cannot be revived through ordinary renewal or Resume.

### Hard expiry and fresh-session reauthorization

1. Stop renewing the cyclic group. Observe safe PAUSED + EXPIRED after workers
   settle. In-flight work may finish under its original deadline. No new action
   may cross the authorization dispatch fence after expiry.
2. Read the same live owned target. Prepare purpose REAUTHORIZE with runGroupId,
   exact original package and fresh UUID. Require a fresh session/key and the
   existing execution/family. An unsettled boundary may return RUNTIME_BUSY.
3. Backend POST /execution-authorizations with a separate UUID, REAUTHORIZE,
   prepared bindings and previousLeaseFamilyId. Require an advancing same-family
   lease and envelope bound to the new key.
4. Submit the original authorization using another fixed UUID to Runtime
   POST /product-runs/{id}/authorization/reauthorize. Require 200 ProductSnapshot.
5. Verify unchanged group/device IDs and preserved RAM continuation, with new
   session/sequence/deadlines and committed ACTIVE event. Explicit user Pause
   still requires Resume. Completed actions do not repeat.

Backend may have issued a grant that Runtime never accepted. If the Backend
family is still unexpired, fresh reauthorization correctly conflicts even when
local permission expired. Wait for actual Backend expiry or deliver a still-valid
retained grant through the supported path. Do not mint request IDs in a loop,
change clocks, replace the family, or bypass the rule to pass the test.

Replay local reauthorization before starting another mutation, then reject its
changed payload under the same UUID. After a later accepted grant supersedes it,
do not expect an obsolete receipt to reinstall its session or deadlines.

## 6. Four acceptance groups and observable evidence

| Group | Required cases and observations |
| --- | --- |
| A — Real package and execution | Actual download/build provenance, exact schema, one/two-device typed isolation, finite success, controlled loop, Read Text/Check Element/Switch and final messages. Assert journaled dispatches and coherent SQLite results, not only HTTP success. Test eligible older Release when provisioned |
| B — Permission lifecycle and replay | Live renewal, scheduled/budget signal, dropped-response retry, expiry, fresh reauthorization and explicit user Pause. Same run IDs and monotonic visits, no duplicate completed action, one accepted transition per mutation. Reuse J14 controlled tests for absolute retry/delay preservation |
| C — Denial, tampering and privacy | Wrong/no Backend token, no entitlement, wrong local token, altered ZIP, package/session/key mismatch, signed-lease tampering and wrong trust. Rejected fresh start produces no admitted group/dispatch. Failed updates leave existing accepted state intact except normal expiry. No private material in public views, journal, logs or persisted Runtime data |
| D — Ownership, cleanup and regression gates | Cancel, owner exit, child crash/reopen, bounded SSE reconnect, fixture audit and known begin/dispatch plus concurrent-START races. Cancel/stop prevents further dispatch after settlement. Reopen reports unfinished work INTERRUPTED, never resumes RAM state |

Use isolated fresh intents/groups for destructive negative cases. Reuse existing
strict-transport tests instead of sending every malformed DTO through the cloud.
For real-device mode do not deliberately execute destructive failure actions.
Denied-user and unavailable older-Release cases must be explicitly identified
when unprovisioned, not skipped inside an overall all-passed assertion.

Match failure assertions to the current service boundary:

| Boundary | Expected rejection |
| --- | --- |
| Backend authorization without entitlement | 403 Error.ExecutionAuthorizationDenied with a route-authorized denied user |
| Backend stale base / expired renewal | 409 Error.AuthorizationRequestConflict / Error.ExecutionAuthorizationExpired |
| Runtime tampered lease or incompatible envelope | 422 AUTHORIZATION_INVALID |
| Runtime invalid package bytes | 422 VALIDATION_FAILED on the package/loader path, or earlier client hash rejection before any local admission |
| Runtime changed retained mutation / absent live owner | 409 IDEMPOTENCY_CONFLICT / INVALID_EXECUTION_STATE, according to the saved-receipt and target path |
| Runtime lost pending material / expiry still settling | 409 AUTHORIZATION_SESSION_UNAVAILABLE / RUNTIME_BUSY |

Authentication middleware remains distinct from eligibility denial. Reference
the current strict API tests for its exact error body rather than accepting any
non-2xx as proof. A wrong trust key configured at startup may prevent readiness;
a separately valid but nonmatching trust store must reject the grant at admission.

Read SQLite only through a separate bounded read connection after known commits
or child exit. Inspect safe Product provenance/receipts/events and execution
counts. The Runtime database must not contain plaintext IR, inputs, variables,
keys, compact leases, envelopes or Backend/local tokens. Do not scan a live
database by copying only its main file and ignoring WAL.
Existing D4 attempt outputs can contain screen-read values. J11 protects their
API access rather than removing those outputs from technical history. Inspect
that disclosure boundary separately from the no-input/variable-snapshot rule;
do not classify every internal Read Text output as a contract violation.

Product SSE permits only RUN_GROUP_STATE_CHANGED, DEVICE_EXECUTION_STATE_CHANGED,
PUBLISHER_MESSAGE, AUTHORIZATION_RENEWAL_REQUIRED and AUTHORIZATION_STATE_CHANGED.
Keep cursor strings exact, deduplicate by cursor, replay after processed cursor,
and verify no technical node/attempt/selector/output disclosure. Two equal
messages at different cursors are two genuine outcomes. Snapshot cursors must
not overwrite the processed cursor during renewal/reauthorization.
Reconnect once from the processed cursor and verify ordered deduplication.
Reuse the existing cursor-expiry test for 410 repair instead of generating
10,000 live events merely to exercise the same retention branch.

## 7. Performance, storage and security limits

- Reuse [T23 evidence and targets](../../../workflow_automation_improvements/t23_results.md).
  Do not repeat the complete performance matrix inside each cloud scenario.
  Record host, real lease timing, visits/dispatches, request/transition latency,
  DB+WAL size, event/attempt backlog and available RAM observations separately.
- A short live run cannot establish retention steady state or overnight
  readiness. Carry T04/T05/T11/T23 checks forward, including the shared 10,000-event
  window and artifact capacity. Do not increase limits or disable FULL durability.
- Bound HTTP retries, reports and in-memory message buffers. Reuse a bounded
  dispatch journal for long runs or run a finite observation window. No per-poll
  screenshot files, unlimited event capture or exported secret request archive.
- Output only allowlisted IDs, hashes, versions, timestamps, statuses, counts and
  assertions. Redact access/local tokens, signed URLs, signed grants, envelopes,
  raw response bodies, selectors, inputs and outputs. Do not forward private
  evidence or device captures to an LLM or commit them as fixtures.
- Cleanup closes SSE and cancels outstanding requests, settles/cancels owned work,
  sends managed shutdown, waits within the supported deadline, then releases
  private files. A forced kill is recorded as failure/recovery evidence, not a
  successful graceful shutdown. Do not kill unrelated processes or ADB servers.

## 8. Source mapping and small implementation sequence

Paths below are relative to the named repository. Prefer four reviewable changes
within this phase, reusing existing components rather than expanding production.

| Checkpoint | Existing locations / deliverable |
| --- | --- |
| Prerequisite and regression audit | Runtime internal/platform/productpackage/testdata, reader/verifier/session/API tests. Audit j1-valid.a2m and build its synthetic replacement from established fixtures if still absent. Keep synthetic repair distinct from live artifact provenance |
| Live HTTP harness | Runtime internal/services/productrun/backend_integration_test.go, renewal_agent_linux_test.go, service_test.go, signals_test.go and reauthorization_test.go. Reuse process, HTTP, journal, snapshot and cleanup helpers. Use portable owner-stdio for new cross-host orchestration |
| Workflow and instructions | Runtime examples/j15: token-free client template, source graphs/input examples and README with prerequisites, invocation, observations, safe cleanup and troubleshooting. Do not commit actual downloaded encrypted customer packages or grants |
| Acceptance results | This spec's status plus a small j15_results.md beside it, and existing integration/launcher.md for verified command/reference corrections. Avoid another independent long manual guide |

The existing built-agent test uses a Linux shell ADB fixture. Do not label it
Windows-capable. If no portable controlled executable exists at implementation,
add one small Go test helper under the same package's testdata, compiled only for
acceptance. It should implement just the ADB commands needed by these graphs and
the bounded journal. This is test support, not a new production command runner.

Backend inspection sources: routes/product download service/model/controller,
routes/product-release/services/product-release-build.service.ts,
routes/execution-authorization service/controller/signer and existing tests.
Use these real HTTP services, not imported mocked issuers. Existing Backend
test/fixtures/execution-authorization vectors remain compatibility evidence only.

Before live implementation, reproduce and classify the J14-carried failures:
missing j1-valid.a2m, protected-loop begin/dispatch fence failure, and concurrent
START teardown cancellation. Check the current checkout rather than assuming
they remain. Do not skip a failing assertion or relax authorization safety.
Restore a missing fixture/helper with a minimal change; report a production
defect and propose its focused fix before expanding scope. Full acceptance stays
blocked until required failures are fixed and regression-verified.

## 9. Acceptance report and handoff

Record every required case as Pass, Fail, Pending or Not applicable with reason.
Include source commits plus dirty-diff fingerprint, agent binary hash/version,
Backend environment/build/Release hash, host/OS and ADB mode. Keep credentials,
presigned URLs and private device identifiers out of the shared report.

| Gate | Completion evidence |
| --- | --- |
| Harness delivered | Defaults make no live calls, config validation and cancellation work, focused local acceptance passes |
| Real Backend accepted | Groups A–D pass against actual published packages and current HTTP issuance, renewal and reauthorization. Unprovisioned required cases remain Pending |
| Regression ready | Fixture/helper audit resolved and required package/session/API/owner/loop regressions pass, with focused race verification where relevant |
| Host/device | Linux controlled, native Windows controlled and explicitly authorized Android checks each have separate results. Cross-build labelled only cross-build |
| Sustained workload | Carry applicable T23 overnight/capacity evidence separately. Short HTTP integration does not close it |
| Launcher | Developer implementation and manual end-to-end acceptance remain separate, including account switching, update UI, messages and owner shutdown |

During implementation run the touched suites, build/vet/diff checks and Windows
cross-builds. Agree any new tests before editing. This specification authorizes
no live database migration, user entitlement mutation or real-device command.

J16 consumes the verified commands, known limitations and redacted results to
finalize the existing integration guidance. Launcher review and final native
acceptance follow when its developer delivers the code. No release-ready claim
may convert a Pending external gate into Pass.

**Implementation-readiness review:** the client owns Backend authentication and
transport, Runtime owns trust/decryption/dispatch, Backend owns permission, and
the real artifact remains encrypted on disk. Prerequisites, API order, retries,
expiry rules, observable assertions, cleanup and evidence categories are explicit.
External credentials/test Releases are operator-provided prerequisites, not
unimplemented Runtime features. J15 changes no business contract.

## Delivered entry points

- [Runtime usage and editable examples](../../../../a2matex-runtime/examples/j15/README.md).
- [Implementation and acceptance results](j15_results.md).
- Harness code stays under internal/services/productrun, with the controlled
  executable under testdata/j15-adb. Default tests skip live Backend calls.
- The synthetic J1 ZIP was restored byte-for-byte from the existing public vector.
  It is not used as evidence of a real Backend-built Release.
