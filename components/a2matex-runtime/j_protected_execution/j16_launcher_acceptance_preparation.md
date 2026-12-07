# J16 — Launcher integration acceptance preparation

## Overview

Prepare a repeatable review of the delivered Launcher against the implemented
Runtime. Check that its installation, Run, monitoring, permission and shutdown
flows use the agreed contracts, then make the existing integration guides match
the verified build. J16 does not introduce another API or implement Launcher UI.

Use this file when the Launcher developer supplies a delivery commit and build.
Until then, the specification is ready but the integration is **not accepted**.
J15's client can verify Backend/Runtime independently. Its controlled results do
not prove that the Launcher uses those APIs correctly.

```mermaid
flowchart TD
    D[Developer delivers Launcher commit and native builds] --> R[Read-only code and guide review]
    R --> C[Operator runs prioritized acceptance scenarios]
    C --> L[Launcher main owns Runtime and Backend clients]
    L --> P[Runtime executes and publishes safe Product state]
    P --> U[Launcher displays messages and controls]
    U --> E[Record native host and device evidence]
    E --> G[Correct existing guides and classify remaining gates]
    R -. Missing or incorrect behavior .-> F[Assign focused fixes to the responsible platform]
    G -. Still separate .-> A[Final Launcher acceptance and open sustained tests]
    L -. Owner exit .-> S[Stop owned work and Runtime without hidden daemon]
```

**Status — 2026-12-08:** specification ready for the future delivery review.
No Launcher code review, guide correction, application edit or acceptance run is
performed by creating this spec. Runtime stays **0.3.0**. Pin its artifact hash:
the version string alone does not prove J13/J14 functionality is included.

## 1. Responsibilities and boundaries

| Owner | Deliverable |
| --- | --- |
| Runtime reviewer | Compare delivered client calls with the actual routes/DTOs, reuse J15 support and identify Runtime defects with evidence |
| Launcher developer | Deliver implementation, build identities, configuration instructions and focused test results; resolve assigned Launcher gaps |
| Backend/test operator | Supply eligible/denied accounts, built Releases, public signing trust and isolated test access |
| Acceptance operator | Execute the native scenarios, observe Android behavior and record honest Pass/Fail/Pending results |

Documentation and review support belong to J16. Final real Launcher acceptance
is the following manual gate in the ordered plan. They may share one evidence
record; preparing the checklist does not close that gate.

No new migration, dependency, endpoint, background daemon, execution-restoration
engine or account system is planned. Do not rewrite working client modules just
to match example filenames. If a defect needs code changes, report its location,
observable consequence and smallest fix for approval under that repository's
instructions. Agree any new tests before adding them.

## 2. Delivery prerequisites

Before starting, obtain and record:

- Launcher branch/commit, dirty state if any, native Linux/Windows build hashes,
  packaging instructions and a short list of the features delivered.
- The exact bundled Runtime and ADB versions/hashes, selected YAML, public
  verification-key IDs and packaged resource locations on each host.
- Backend API prefix/build identity and published finite/cyclic test Releases,
  their Product/Release/hash metadata, entitlement and required route permissions.
- A disposable installation and Runtime store, a safe Android test app/screen,
  explicit device serials, and test lease settings suitable for renewal/expiry.
- Known limitations, developer test commands/results and any unimplemented UI.

Use [J15 preparation and examples](../../../../a2matex-runtime/examples/j15/README.md).
Keep credentials, grants, presigned URLs, inputs and device captures in private
operator storage. Do not ask developers to commit them in a handoff or issue.
If a prerequisite is missing, record the affected case Pending and continue the
independent review. Do not replace a live acceptance case with a fixture silently.

## 3. Navigate the prepared specifications

The short [Launcher implementation guide](../integration/runtime_product_execution.md)
remains the entry point. Its section numbers below identify exactly what to check.
Use the expanded [API reference](../integration/launcher.md#current-api-inventory)
only for full DTOs, response shapes, limits and errors.

| Review area | Prepared guide section | Additional reference |
| --- | --- | --- |
| Dependencies and APIs | §1 Prepare the dependencies; §2 API inventory | API reference: API inventory |
| Main/preload/React boundaries | §3 Assign code responsibilities | Main-owned request identity, safe view and account/process fences |
| Process lifecycle | §4 Start and own Runtime on Linux and Windows | [Managed process reference](../integration/managed_runtime.md) and [local authentication](../integration/local_authentication.md) |
| Installation, schema and devices | §5 Open the Product configuration | API reference: Download and activate an installation; Open a package input form; Android device picker |
| Initial Run and replay | §6 Run: prepare → authorize → start | API reference: Prepare a Product session; Backend execution authorization; Start and control a Product run |
| Messages and reconnect | §7 Observe one safe Product stream | [Product stream contract](j13_authorization_state_signals.md) |
| Renewal and expiry recovery | §8 Renew permission in main | [Renewal](j12_renewal_acceptance.md), [reauthorization](j14_reauthorization_resume.md) and API reference: Reauthorize an expired live Product run |
| Controls, logout and exit | §9 Controls, errors and owner shutdown | API reference: Pause, Resume and Cancel; Stop the owned process |
| Acceptance evidence | §10 Implementation order and acceptance | [J15 results](j15_results.md) and [T23 results](../../../workflow_automation_improvements/t23_results.md) |

J16 adds review/evidence requirements, not competing DTO examples. Resolve a
disagreement by checking the current approved contract and actual Runtime route
and handler. A documented example is not proof of delivered client behavior.

## 4. Review the delivery in four small passes

### Pass 1 — Establish the actual build and module map

Inspect the delivered diff and test scripts before running it. Verify Runtime
resource hashes against the developer's build manifest. Start with the known
checkout at `/home/dino/dev/a2matex/a2matex-launcher`, but use the delivery commit,
not conclusions from an earlier checkout.

| Responsibility | Existing locations to inspect first, relative to Launcher |
| --- | --- |
| App startup/exit and packaging | src/main/index.js, forge.config.js, scripts/stage-runtime.mjs |
| Managed child/readiness/local HTTP | src/main/services/runtime/managed-runtime.mjs and runtime-session.mjs |
| Product intent, Backend requests and safe projection | src/main/services/runtime/product-run-service.mjs, product-run-backend.mjs, product-run-http.mjs and product-run-view.mjs |
| Installation/download and disk ownership | src/main/services/packages/package-store.mjs and related existing helpers |
| IPC contract and listener cleanup | src/main/ipc/packages.js, src/preload/preload-runtime.js, src/shared/product-run-contract.mjs |
| Configuration form, monitor and account changes | src/renderer/src/features/tools/product-run-store.js, product-library-store.js, HomePage.jsx and existing auth store |

These are discovery starting points, not required new modules. Locate equivalent
responsibilities if the developer moved or consolidated files. Record only
functional gaps supported by code, calls or observed behavior.

### Pass 2 — Trace one complete operation

Follow Confirm Run from React through preload/main to the actual Runtime and
Backend calls, then back through the safe view. Verify distinct credentials,
three retained request identities, installation/account/process fencing and the
201 admission cursor. Repeat the trace for renewal and reauthorization.

One Backend-issued lease family covers the selected device group. Renewal is
Backend issuance **then** Runtime installation. Reauthorization additionally
prepares a fresh session/key for the same expired live group. Neither is another
POST /product-runs. Runtime itself makes no Backend request.

### Pass 3 — Inspect lifetime and failure handling

Trace renderer reload/unmount, token refresh, logout/account switch, SSE loss,
child termination, owner close and a mutation whose response is lost. Confirm
who owns each timer, pending request, listener and private buffer, and when it is
released. A healthy API error must not trigger process replacement.

### Pass 4 — Execute focused acceptance and reconcile guides

Run the applicable cases below with the operator. Reuse existing tests and J15
evidence to isolate a Backend/Runtime issue from a Launcher issue. Add only the
missing focused checks after scope approval. Correct the existing guides using
verified behavior; do not create another full developer or manual guide.

## 5. Prioritized scenarios and observable acceptance

Run the same required flow on native Linux and Windows. Start with controlled
devices for repeatable API/identity checks, then observe a safe real Android app.
Record these as separate modes. A Windows cross-build is not a native result.

| Case | Trigger | Required result |
| --- | --- | --- |
| OWN-01 | Start installed Launcher from a different working directory, with spaces/non-ASCII paths | Trusted bundled executable/YAML/ADB paths resolve absolutely. Private readiness supplies the actual port/token. No personal developer path or external terminal is required |
| OWN-02 | Kill its Runtime, then invoke several operations together | Every operation checks actual readiness. One shared replacement starts after old-child exit is confirmed. Old responses are fenced; unfinished work becomes INTERRUPTED, with no automatic redispatch |
| OWN-03 | Launch a competing owner; explicitly shut down Runtime from the original owner | Second app reports Runtime already in use without killing the owner. Explicit shutdown suppresses automatic reconnect/relaunch until a new intentional operation |
| PKG-01 | Download/inspect a package, rename its local file, choose another allowed root | Verify length/SHA-256 before activation. Send the encoded root header once and productId/actualFilename.a2m as packageRef. Release identity comes from the inspected manifest, including Windows redirected Documents |
| PKG-02 | Offer a newer cloud Release while an older eligible one is installed; attempt a broken update | Running the installed eligible Release remains optional. Failed download/verification preserves the usable installation. No package replacement races preparation or live use |
| FORM-01 | Enter false, 0, empty string and unset optional fields on two selected devices | Types and omission survive. Per-device objects are independent. Refresh failure marks selection stale. All selected READY unique devices are preserved without a business count ceiling; transport budgets still apply |
| START-01 | Confirm Run twice quickly; lose the Backend or local start response | One frozen intent and original UUID/body per operation. Resolve uncertain start through saved replay, not another run. Validate prepared package/session/key bindings and keep the original local envelope bytes |
| MON-01 | Run a workflow that publishes an immediate message and repeated identical/Vietnamese messages | Subscribe from the frozen 201 cursor. Show safe group/device state and plain text messages. Same text at different cursors remains distinct. No current-node or fabricated percent-complete claim |
| MON-02 | Reload renderer, disconnect stream, reconnect and exercise expired-cursor repair | Main retains one observer/coordinator. UI rebinds by safe view revision. Replay uses the processed string/BigInt cursor, never Number or a newer snapshot cursor. 410 repairs state and reports lost history rather than fabricating messages |
| AUTH-01 | Scheduled and budget renewal signals overlap; lose local renewal acknowledgement | One renewal intent pair. Backend success is distinct from committed local acceptance. Exact local retry does not issue another grant. Advancing permission preserves run/session/devices and never clears explicit user Pause |
| AUTH-02 | Let permission expire, then choose ordinary Resume and Reauthorize | Resume cannot restore permission. Fresh preparation and Backend authorization target the same live group and installed package. Local reauthorization preserves RAM continuation and user Pause. No new run, completed-action replay or observer |
| AUTH-03 | Deny renewal, cap nonadvancing access, or leave a Backend-issued grant undelivered | Show the correct safe state; keep the actual accepted deadline. No fresh-ID retry loop, cloud-latest substitution or local extension. Wait/reconcile before reauthorization if Backend's latest family grant is still unexpired |
| CTRL-01 | Pause/Resume/Cancel during a loop, post-delay and element check | Distinguish pending 202 from settled state. Boundaries obey current Runtime behavior; no instant-Pause promise during an in-flight node. Cancel releases resources and permits a fresh independent run |
| CTRL-02 | Logout/account switch or quit during running, paused or uncertain start | Fence old-account callbacks and settle owned work before clearing credentials. Close offers Stop and exit / Stay open. Confirmed exit stops the owned child; minimize alone keeps it alive |
| CTRL-03 | Force child failure or exceed shutdown deadline, then reopen | Honest interrupted/unknown state, not fabricated committed cancellation. Only the owned child is terminated. Exit confirmation is bounded; no hidden daemon, background restart or resumed old run |
| SAFE-01 | Inspect Product IPC/UI, public snapshots/events and sustained observer behavior | No local token, grant, envelope, private readiness or workflow reaches Product UI/logs. No Development API fallback. One observer/timer pair, bounded displayed messages and cleanup of replaced listeners/children |

Cases above are required unless a concrete environment prerequisite is Pending.
Run each on both hosts where applicable. Windows Documents redirection is a
Windows-specific observation, not a Linux failure. Use controlled two-device
evidence for repeatability and record actual multi-device hardware separately.

Use J15's published finite/cyclic examples as the baseline, with reviewed safe
coordinates/selectors and input focus for real Android. Verify package build and
Release hashes before each run. Do not mutate business entitlements or send
destructive device commands merely to produce a denial case.

## 6. Review invariants and cost

- Main owns the process, observer, scheduler and pending Product requests.
  Product IPC is narrow and sender-checked. Inspect the existing authentication
  handoff too; report conflicts with the agreed main-owned credential boundary
  rather than silently treating an old auth implementation as accepted.
- Local, Backend and storage clients have separate credentials and response
  handling. Local readiness is authenticated before requests/reconnects. Endpoint
  validation, access denial or ADB failure does not restart a healthy Runtime.
- Maintain execution, authorization and connection state separately. A stream
  disconnection does not mean workflow failure; a valid grant does not mean Run
  or Resume succeeded. Ordinary endpoint deadlines do not terminate healthy SSE.
- Keep exact retained mutation bodies and process/account/installation identity.
  Backend OAEP replay can change ciphertext, so never replace an already submitted
  local envelope. A refreshed token for the same account must not orphan its run.
- Process SSE fully before advancing its cursor. Cap UI messages at the agreed
  latest 100 and coalesce refreshes. The Runtime's shared 10,000-event retention
  window is not an unlimited customer message archive.
- Preserve the existing RAM-only input/variable continuation policy. A Runtime
  restart does not resume it. Technical SQLite attempt outputs may contain screen
  reads under D4/J11, but Product APIs cannot disclose that private history.
- Reuse T23 workload evidence and thresholds. Check obvious Launcher listener,
  message-buffer and timer growth; do not repeat the entire Runtime benchmark
  matrix unless the delivery changes the workload or exposes a regression.

## 7. Guide reconciliation deliverables

Update existing files only when the delivery can substantiate their behavior:

| File | Required follow-up |
| --- | --- |
| integration/runtime_product_execution.md | Retain API inventory first, then the implementation flow. Remove the stale no-Launcher-checkout statement. Match module ownership/process examples to the verified implementation without adding internal plan-step labels |
| integration/launcher.md | Keep exact endpoints/DTOs/credentials/statuses/replay rules aligned with the build. Add only missing verified usage or limitations |
| integration/managed_runtime.md / local_authentication.md | Correct a proven process/platform/credential discrepancy in the existing shared reference rather than copying it into another guide |
| Existing acceptance links | Audit stale protected_execution_manual_test.md references. Link to the current J15 usage/results and this acceptance spec where appropriate; do not recreate an obsolete duplicate manual |
| This spec and phase indexes | Record whether preparation, Launcher review and native/manual acceptance are ready, passed or still pending. Preserve J15/T23 gates |

Prefer owner-stdio for the shared startup example. A delivered supported adapter
may use the existing separate owner channels if it proves equivalent ownership,
readiness, cleanup and native behavior. Never mix the two modes or accept a
Windows-only adapter as Linux evidence.

## 8. Evidence, completion and return point

When the developer delivers the feature, first record its commit/build and map
the four review passes. Do not start by reimplementing the Launcher. Maintain one
compact acceptance record with these columns:

| Case | Launcher / Runtime / Backend builds | Host and mode | Result | Observation / issue / owner |
| --- | --- | --- | --- | --- |
| OWN-01 through SAFE-01 | Commit and artifact hashes, selected Release hash | Native Linux/Windows, controlled/Android | Pass / Fail / Pending / Not applicable with reason | Safe observed status, event/dispatch count, redacted evidence location or assigned defect |

Results must contain no credentials, signed URLs, private paths/inputs, raw
workflow or captures. Operator-private evidence stays outside Git. Record API
request IDs/statuses and safe cursor/state transitions where useful. Do not infer
success solely from a screenshot, mocked tests or an HTTP 200.

**J16 preparation is complete** when the verified API inventory/guides agree,
delivery mapping is recorded, review cases are actionable, acceptance support is
usable and every remaining gate has a named status/owner. Merely having this spec
marks it **ready for review**, not complete implementation or Launcher acceptance.

**Final Product acceptance remains open** until required delivered-Launcher cases
pass on native Linux and Windows with real Backend/package exchange, appropriate
Android observations and the separately required workload evidence. Unresolved
ownership, duplicate-execution, privacy or required-flow failures block acceptance.

Carry forward [J15 open gates](j15_results.md#open-acceptance-gates), prior
intermittent authorization-boundary verification and [T23 native/device/sustained
evidence](../../../workflow_automation_improvements/t23_results.md). A required
case with no environment is Pending. Non-applicability needs a specific reason;
it is not a substitute for an unimplemented feature.

**Self-review:** a reviewer can locate the delivered modules, find the relevant
guide section, prepare isolated data, trigger each case, identify the expected
state and record its result without knowing Runtime internals. The checklist
does not add protocols, assume the current Launcher is complete or close gates
before the developer's delivery and actual verification.
