# Launcher — Protected Product execution

## Overview

Implement Run for an installed Product: collect inputs, select Android devices,
start the protected workflow, show status/messages, renew permission and stop it.
Electron main owns Runtime and credentials; React owns the user interface.
Closing Launcher stops its Runtime. Minimizing keeps the app and Runtime alive.

```mermaid
flowchart TD
    UI[React form and monitor] --> MAIN[Electron main owns Runtime child]
    MAIN --> PREP[Runtime prepares session]
    PREP --> AUTH[Main requests Backend authorization]
    AUTH --> RUN[Runtime verifies and starts Product]
    RUN --> MON[Main observes status and messages]
    MON --> UI
    MON --> RENEW[Main obtains Backend renewal and submits it to Runtime]
    RENEW --> RUN
    MAIN -->|Cancel or app exit| STOP[Cancel execution or shut down owned Runtime]
    MON -->|Expired live run| REAUTH[Fresh session and Backend reauthorization]
    REAUTH --> RUN
```

**Deliver against the verified Runtime 0.3.0 build containing Product observation.**
The version label alone is insufficient; obtain its artifact/build identity.
START, renewal, Product observation and live-expired reauthorization are available.
Background daemon mode and continuation after restart remain deferred.

This is the Launcher implementation path. Use the linked
[API reference](launcher.md#current-api-inventory)
for full DTOs/errors, [local authentication](local_authentication.md) for Postman
credentials and [start request examples](launcher.md#start-and-control-a-product-run)
for protected execution setup. No Launcher source checkout was available:
map the responsibilities below to existing modules rather than inventing new ones.

## 1. Prepare the dependencies

| Obtain from | Required input |
| --- | --- |
| Packaging owner | Linux executable / Windows .exe, trusted YAML, Backend public verification keys, bundled adb/adb.exe and build identity |
| Existing authentication | Backend base including API prefix, active eligible user and access-token refresh |
| Existing installer | Download verified by length/SHA-256; active Product/Release/version/hash, actual filename and selected absolute root |
| Test operator | Eligible installed package and READY device; native Linux and Windows acceptance environments |

Default root is OS Documents/a2matex/products, including redirected OneDrive
Documents on Windows. Resolve it through the OS/Electron Documents location.
The file is root/productId/actualFileName.a2m; the filename can be renamed.
Release ID comes from inspection/installation, not another directory segment.
Reuse the existing installer/settings; do not add an authorization database.

## 2. API inventory

Runtime base comes from its private ready record and already ends in /api/v1.
Backend uses a separate configured base. Append the suffixes below once.

| Service | Method and suffix | Purpose |
| --- | --- | --- |
| Backend | GET /products/{productId}/package-download | Existing installer: verified download metadata |
| Storage | GET returned downloadUrl | Encrypted package bytes |
| Runtime | GET /runtime-info | Authenticated readiness before every operation |
| Runtime | POST /product-packages/input-schema | Installed identity/hash and public form schema |
| Runtime | POST /devices/refresh; GET /devices | Refresh inventory; read cached inventory |
| Runtime | POST /product-sessions | Prepare session/public key; no execution yet |
| Backend | POST /execution-authorizations | Obtain START or REAUTHORIZE signed lease and key envelope |
| Runtime | POST /product-runs | Admit execution; 201 new / 200 saved replay |
| Runtime | GET /product-runs/active; GET /product-runs/{id} | Current/retained safe snapshot |
| Runtime | GET /product-runs/{id}/authorization | Safe authorization only, without cursor |
| Runtime | GET /product-events | One status/message/authorization SSE stream |
| Runtime | POST /product-runs/{id}/actions | PAUSE, RESUME or CANCEL |
| Backend | POST /execution-authorizations/{leaseFamilyId}/renew | Issue later lease |
| Runtime | POST /product-runs/{id}/authorization/renew | Apply that lease locally |
| Runtime | POST /product-runs/{id}/authorization/reauthorize | Accept a fresh grant/key for the same expired live run |

Use three separate native clients:

- Backend: Backend Bearer; unwrap success {data,statusCode} once.
- Runtime: child-local Bearer; success objects are bare, without Backend wrapper.
- Storage: presigned URL only; never forward either Bearer or package-root header.

Product UI never falls back to Development /runs, /events, workflow compilation,
attempt-history or artifact APIs. Process startup/shutdown is native, not HTTP.

## 3. Assign code responsibilities

| Layer | Implement here |
| --- | --- |
| React | Input form, device selection, status/message monitor and user controls |
| Preload | Narrow typed commands/subscriptions; trusted sender checks and listener cleanup |
| Main Runtime manager | Child, private channels/token/base, readiness, replacement and shutdown |
| Main Product coordinator | Frozen start intent, native HTTP, safe state reducer, one SSE observer and renewal scheduler |
| Existing auth/installer | Backend token refresh and verified installation metadata |

Do not create one service per endpoint. Reuse existing clients, stores and IPC.
React must not receive tokens, leases, key envelopes, arbitrary URLs or file access.

Expose commands equivalent to openConfiguration(productId), refreshDevices(),
start(productId, installationRevision, devices), action(groupId, action),
getView(), subscribe(listener) and shutdownRuntime(). Each device plan is
{adbSerial, inputs}; main resolves trusted installation paths and generates IDs.

The safe UI view contains a local increasing revision, process/connection state,
start/renewal stage, pending action, Product snapshot, bounded messages and safe
errors. Register the renderer listener before getView(); apply only newer
revisions. Unmount removes the listener, not main's observer or renewal timer.

Keep credentials, exact pending requests and grant metadata in main RAM only.
Fence async replies by child generation, intent and signed-in account; stale
responses cannot start work or replace the current view.

<a id="5-start-and-own-runtime-on-linux-and-windows"></a>

## 4. Start and own Runtime on Linux and Windows

Resolve trusted executable/YAML/ADB paths relative to the app installation,
then make them absolute. Do not use process.cwd(), personal paths or shell strings.

```ts
const child = spawn(runtimeExecutableAbsolutePath, [
  '--owner-stdio',
  '--config', runtimeConfigAbsolutePath,
  '--adb-executable', bundledAdbAbsolutePath,
], {shell: false, windowsHide: true, stdio: ['pipe', 'pipe', 'pipe']});
// Keep stdin open for owner commands; stdout is private readiness; drain stderr.
```

Runtime emits one LF-terminated stdout JSON line:
{apiBaseUrl:"http://127.0.0.1:6810/api/v1", sessionToken:"..."}.
Validate a ready record of at most 4 KiB with a loopback URL and token; use its actual port, not 6810 as a
constant. Never log this frame or pass it to React. Managed mode does not read
runtime-connection.json. Do not mix owner-stdio with numeric owner-pipe flags.

Before every Runtime request and SSE open/reconnect, confirm child/channel
liveness and directly GET /runtime-info with the local Bearer. No body/query.
Share one launch/replacement promise; a remembered ready flag is insufficient.

| Signal | Manager behavior |
| --- | --- |
| Probe/channel/process failed | Invalidate old generation, stop surviving owned child, confirm exit, then attempt one shared replacement |
| Exit 2 before ready | Show Runtime already in use; do not kill the other owner |
| Valid incompatible Runtime Info | Show compatibility error; do not restart repeatedly |
| Ordinary endpoint validation/conflict/ADB error | Handle that operation; do not replace a healthy Runtime |
| Explicit shutdown/quit | Suppress reconnect/relaunch until an explicit new operation after shutdown |

Bypass proxies/reject redirects for local HTTP. Initial native policy: startup
30s, readiness 3s, reads 10s, prepare/start/Backend/refresh 30s. Keep policy values
in shared constants; allow at most three transient retries at 0.5/1/2s within
session/lease deadlines. A mutation timeout means unknown outcome, not failure.
Do not apply the ordinary 10s read deadline to an established SSE connection;
it stays open and uses heartbeat/disconnect handling from the API reference.
Full [process lifecycle reference](launcher.md#start-and-check-the-session).

## 5. Open the Product configuration

After the readiness gate in section 4:

1. Resolve the active installation and capture a local installationRevision.
2. Inspect using the header/body below. Check returned Product/Release/hash against
   that installation, not the newest cloud Release.
3. Refresh devices. Allow unique READY serials, with no device count ceiling.
4. Collect independent typed inputs per selected device. Same inputs for all
   copies values; it must not share a mutable object.

```ts
// Main only. Encode the selected root once; packageRef uses "/" on both hosts.
const headers = {
  'X-A2MaTeX-Package-Directory': encodeURIComponent(productsRootAbsolutePath),
};
const body = {
  packageRef: productId + '/' + installedFileName,
  launcherVersion: launcherBuildVersion,
};
// POST /product-packages/input-schema; local Bearer + JSON + headers.
// Result: {package:{productId,releaseId,version,packageHash}, inputSchema}.
```

The reduced schema is a flat object: string, boolean, number or integer fields.
Preserve required/optional presence, string length constraints and numeric bounds.
Omit unset optional fields; false/0/empty string are supplied values, not omission.
Never silently trim text, invent defaults or submit null/unknown keys. There is
no enum/default/description or nested-object/array vocabulary. Reject unsupported
forms clearly. See [form controls and typed values](launcher.md#field-rendering-and-typed-values).

Changing installation/root/hash invalidates the form. Merely opening/editing it
does not allocate a session or request authorization. A refresh failure marks
inventory stale; GET /devices is cached and does not perform a fresh scan.

## 6. Run: prepare → authorize → start

Freeze installation, devices and inputs on Confirm Run; disable duplicate clicks.
Generate three distinct lowercase UUID v4 IDs: P for preparation, A for Backend
authorization and S for local start. Retry an operation with its same ID/body.
Runtime creates executionId and runtimeSessionId; executionId becomes runGroupId,
with separate deviceExecutionIds. One lease family covers the whole group.

```ts
// 1. Runtime POST /product-sessions; local Bearer + frozen root header.
const preparation = {
  requestId: P, purpose: 'START',
  package: {packageRef, packageHash: installedHash, launcherVersion},
};
// 201 new / 200 identical pending replay. Bare result includes:
// executionId, runtimeSessionId, runtimePublicKey, runtimeKeyThumbprint,
// package identity, requestId, purpose, previousLeaseFamilyId:null, expiresAt.

// 2. Backend POST /execution-authorizations; Backend Bearer, no root header.
const authorize = {
  requestId: A, purpose: 'START',
  executionId: prepared.executionId,
  productId: prepared.package.productId, releaseId: prepared.package.releaseId,
  packageHash: prepared.package.packageHash,
  runtimeSessionId: prepared.runtimeSessionId,
  runtimePublicKey: prepared.runtimePublicKey,
  runtimeKeyThumbprint: prepared.runtimeKeyThumbprint,
  previousLeaseFamilyId: null,
};
// Unwrap response.data once; authorization = {lease,keyEnvelope,serverTime}.

// 3. Runtime POST /product-runs; local Bearer + same frozen root header.
const start = {
  requestId: S, runtimeSessionId: prepared.runtimeSessionId,
  authorization: backendResponse.data.authorization, devices,
};
// devices: [{adbSerial:"actual-serial", inputs:{...typedValues}}]
```

Match every response to its frozen intent. Preparation expires after 300s and
does not survive Runtime replacement. Forward authorization unchanged; Launcher
does not decrypt it. Detailed [preparation](launcher.md#prepare-a-product-session),
[Backend authorization](launcher.md#backend-execution-authorization)
and [start DTOs](launcher.md#submit-one-start-intent).

201 returns a frozen admission snapshot, not workflow completion: group RUNNING,
devices QUEUED, authorization ACTIVE and cursor. Install it and replay SSE after
that cursor. Do not fetch a newer snapshot first: early messages could be skipped.
200 returns current saved replay with no redispatch.

For a lost response, retry the exact operation. For uncertain start, also read
the prepared executionId and match group/request/Product identity; 404 alone does
not prove the original request failed. Never generate another start automatically.
A known fresh rejection can consume the session; fixing input requires an explicit
new intent. A replacement child cannot continue old authority or unfinished work.
Cancel during uncertain start reconciles that original group, then cancels it.

## 7. Observe one safe Product stream

Snapshots contain cursor, product, authorization, runGroup summary and
deviceExecutions. Map device IDs to serials. Display execution, authorization and
connection as separate concepts; do not invent current-node or percent-complete.
See [snapshot fields](launcher.md#poll-a-safe-snapshot).

Open one native GET /product-events with local Bearer and Accept:text/event-stream.
For replay, add Last-Event-ID with the last fully processed positive decimal
cursor; no body/query. Never use browser EventSource with a token query parameter.

| Event | Payload and handling |
| --- | --- |
| RUN_GROUP_STATE_CHANGED | {status}; update group, coalesce snapshot refresh for exact summary/times |
| DEVICE_EXECUTION_STATE_CHANGED | {status,error?}; update correlated device |
| PUBLISHER_MESSAGE | {outcome,message}; append plain text, timestamp and device identity |
| AUTHORIZATION_STATE_CHANGED | Seven-field AuthorizationView; update permission, never automatically Resume |
| AUTHORIZATION_RENEWAL_REQUIRED | {authorization,reason}; signal one renewal, reason SCHEDULED or ATTEMPT_BUDGET |

Envelope fields: cursor/type/occurredAt/runGroupId/payload, plus deviceExecutionId
for device/message events. AuthorizationView contains executionId/state/
runtimeSessionId/leaseFamilyId/sequence/refreshAfter/expiresAt; no leaseId/token.
[Exact SSE frames and authorization view](launcher.md#observe-product-authorization-and-run-messages).

Implement incremental UTF-8 decoding and complete blank-line frames; validate
id=data.cursor and event=data.type. Heartbeat comments do not advance the cursor.
Use decimal strings/BigInt, not Number; visible cursor gaps are normal.

Keep processedCursor separate from snapshotStateCursor. Serialize reduction:
a newer snapshot updates state but does not advance the processed message cursor.
During replay, skip state updates already covered by that snapshot, while still
applying unseen messages at/below its cursor. Advance processedCursor only after
validation/application; deduplicate by cursor, not equal message text.

For an already-open observer, buffer own startup frames until the admission
snapshot is installed, or reconnect from its cursor. On disconnect, probe and
reconnect from processedCursor. On 410, fetch a full snapshot, mark older messages
unavailable and rebase to its cursor; authorization-only GET cannot repair history.
When idle active-read is 404, open live then reread active to close the race.
With no earlier cursor this provides current state, not historical messages.

Bound displayed messages to 100, pending frames to 128, event JSON to 16 KiB and
parser storage to 64 KiB. Overflow/malformed frames close and reconcile without
silently skipping unapplied frames. Batch IPC updates; do not refetch per message.
Keep only active/displayed run state in RAM; read older results on demand.
The global journal keeps about 10,000 events, not seven days or an overnight log.

Render message text safely, never HTML. FAILURE text may follow a handled branch;
SUCCESS may precede the post-node delay. Neither overrides actual execution status.
Node IDs/outputs/selectors/private errors do not belong in the customer monitor.

## 8. Renew permission in main

Use one scheduler/pending renewal pair per group. Trigger at refreshAfter or an
earlier renewal-required event. Pause keeps renewal active; terminal/EXPIRED stops it.

Backend returns a compact signed lease, not separate renewal IDs. In main, bound
it to 8 KiB and decode its middle Base64URL JSON segment using Node Buffer.
Extract leaseId, leaseFamilyId, sequence and deadlines; validate types and bindings
to user/execution/Product/Release/hash/session/key. This reads metadata only:
Runtime verifies the signature and decides authority. Never expose claims to React.
Claims use Unix seconds; public views/serverTime use UTC strings. Schedule using
Backend serverTime plus conservative monotonic elapsed time, not wall-clock jumps;
cap long timer delays. Do not extend permission locally.

```ts
// Backend POST /execution-authorizations/{leaseFamilyId}/renew.
const renewal = {
  requestId: backendRenewId, executionId, runtimeSessionId,
  currentLeaseId: currentClaims.leaseId, sequence: currentClaims.sequence,
};
// Freeze this OLD base for retries. Unwrap {authorization:{lease,serverTime}}.
// 201 new / 200 replay; no new keyEnvelope.

// Runtime POST /product-runs/{runGroupId}/authorization/renew.
const submission = {
  requestId: localRenewId, runtimeSessionId,
  authorization: backendRenewResponse.data.authorization,
};
// Separate fixed UUID; local Bearer, JSON; no package/header/envelope required.
// 200 bare AuthorizationView.
```

Keep Backend-issued grant separate from Runtime-accepted view. Lost local
acknowledgement retries the same submission/reconciles authorization GET; it
must not issue another Backend grant. ACTIVE SSE confirms committed acceptance
but live installation may briefly yield GET 503. Do not Resume a user-paused run.
Denied/nonadvancing renewal keeps the old deadline; avoid fresh-ID retry loops.
After hard expiry, offer Reauthorize for the same live group. Serialize with renewal:
prepare purpose REAUTHORIZE using runGroupId and the original package, obtain a
fresh Backend grant for its new session/key, then POST the exact authorization to
/product-runs/{runGroupId}/authorization/reauthorize with a separate fixed local UUID
and the encoded package-directory header. 200 returns a full ProductSnapshot.
Keep the processed SSE cursor, RAM-only pending submission and explicit user Pause;
update accepted-grant metadata without creating a new observer or run.
Retry the original envelope bytes: Backend replay may re-wrap the key differently.
Backend's newest undelivered grant may need to expire before fresh reauthorization.
See [exact reauthorization requests, errors and acceptance](launcher.md#reauthorize-an-expired-live-product-run).
See [renewal contract and errors](launcher.md#renew-backend-authorization).

## 9. Controls, errors and owner shutdown

| Situation | Required UI/native behavior |
| --- | --- |
| Running / paused | POST Product actions with exactly {action:"PAUSE" / "RESUME" / "CANCEL"}; 202 is pending, 200 already at target; confirm via snapshot/events |
| Authorization EXPIRED | Show expired permission independently of paused execution; allow Reauthorize after coherent settlement and Cancel; ordinary Resume stays blocked |
| Connection lost | Retain stale last state, bounded reconnect and explicit Retry; do not invent execution failure or start another run |
| Mutation 503 / timeout | Preserve intent; reconcile before retry because it may have committed |
| Backend 401 | Existing same-account refresh/sign-in; account change invalidates old intents |
| Validation/access/idempotency conflict | Show safe error; do not swap Release/hash/UUID or fall back to plaintext |
| One device fails | Show its safe terminal error; leave other devices running |
| Renderer closes/reloads | Detach/rebind UI only; main keeps ownership/renewal until actual app exit |

On active/paused/uncertain-run close, offer Stop and exit / Stay open.
Confirmed exit or Shut down Runtime sets relaunch suppression first, fences late
responses and stops observers/timers, then writes exactly "shutdown\n" to stdin.
Await exit for configured shutdown_timeout + 2s (default 12s), then force-terminate
only the owned child and allow 5s for exit confirmation. Never claim committed
cancellation merely because forced kill returned. Unconfirmed exit stays an error
with relaunch suppressed. Clear sensitive RAM/streams after settlement.
Logout must stop owned work and fence the old account before clearing credentials.
Crash/restart marks unfinished work INTERRUPTED; it never resumes old actions.
See [control errors](launcher.md#pause-resume-and-cancel)
and [shutdown reference](launcher.md#stop-the-owned-process).

## 10. Implementation order and acceptance

Deliver small reviewable changes in this order; reuse existing test fixtures.

| Order | Build and verify |
| --- | --- |
| 1 | Map current modules; implement main process/client and narrow preload. Actual child starts/stops on both hosts, tokens stay out of React. |
| 2 | Bind inspected schema/READY devices to installation revision. Preserve types and reject stale selections. |
| 3 | Implement frozen three-request start. Duplicate clicks/lost responses never dispatch a second group. |
| 4 | Implement snapshot store and one observer. Immediate startup messages, Vietnamese, replay/deduplication and history gaps display correctly; buffers stay bounded. |
| 5 | Implement two-hop renewal. Timer/SSE triggers join, lost local response does not issue another grant, user Pause remains paused. |
| 6 | Wire controls/logout/quit. Cancel/expiry/forced loss settle honestly, old runs never restart and explicit shutdown never relaunches itself. |

For handoff, run a real two-device Product, an immediate-message workflow and a
loop with Pause/Resume/Cancel. Repeat with lost start/renew responses, renderer
reload, stream disconnect/history expiry and owner exit. Verify native Linux and
Windows paths with spaces/redirected Documents; cross-build alone is insufficient.
Agree focused test additions under the Launcher repo's instructions.

Record build identities, host, package, statuses/cursors and device observations,
without credentials/grants/private inputs. Use the [manual acceptance scenarios](protected_execution_manual_test.md#appendix-g-observe-product-authorization-and-messages).
The known protected-loop authorization-boundary issue and outstanding native/live/
soak checks remain separate release gates; see [Runtime evidence](../j_protected_execution/j13_authorization_state_signals.md#15-implementation-evidence--2026-12-06).

Frontend onboarding review: the developer can find prerequisites, process/API
ownership, IDs/credentials, first-run sequence, monitoring/renewal, error behavior
and acceptance here. Exhaustive DTOs/errors remain in the linked reference.
This document specifies Launcher work; it does not claim it is implemented.
