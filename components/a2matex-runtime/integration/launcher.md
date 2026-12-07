# Launcher Runtime integration

**Launcher developers: start with [Protected Product execution implementation](runtime_product_execution.md).**
It gives the Electron main/preload/React boundaries, ordered implementation,
exact start/renewal identities, monitoring algorithms, UI states and acceptance.
This file is the expanded API reference; the inventory below remains its index.

<a id="current-api-inventory"></a>

## API inventory

Use this table to check what Launcher can integrate today. Runtime paths below
include `/api/v1`; the ready record's `apiBaseUrl` already includes that prefix.
Backend uses its separately configured API prefix. Never combine their addresses
or credentials.

| Service | Method and path | Availability and Launcher use | Integration instructions |
| --- | --- | --- | --- |
| Backend | `GET /products/{productId}/package-download` | Available: obtain eligible Release identity, exact filename, byte length, SHA-256 and temporary download URL. | [Download](#backend-package-download) |
| Backend | `POST /execution-authorizations` | Available START / REAUTHORIZE authorization: obtain a signed lease and session-bound encrypted key using a real prepared Runtime session. Requires deployment permission assignment; use the prepared session for protected start. | [Authorization](#backend-execution-authorization) |
| Package storage | `GET <downloadUrl>` | Available: download encrypted `.a2m` bytes without Backend/Runtime credentials. | [Install](#download-and-activate-an-installation) |
| Runtime | `GET /api/v1/runtime-info` | Available: authenticated readiness check before every Runtime operation and build compatibility information. | [Owned process](#start-and-check-the-session) |
| Runtime | `GET /api/v1/health` | Available: optional unauthenticated HTTP liveness diagnosis. It is not an authenticated readiness gate. | [Health reference](managed_runtime.md#get-apiv1health) |
| Backend | `POST /execution-authorizations/{leaseFamilyId}/renew` | Available: issue a later grant for the same unexpired family; submit it to Runtime separately. | [Backend renewal](#renew-backend-authorization) |
| Runtime | `POST /api/v1/product-packages/input-schema` | Available: inspect an installed package and return public identity/schema/actual ZIP hash. No execution starts. | [Input form](#open-a-package-input-form) |
| Runtime | `POST /api/v1/product-sessions` | Available when configured production trust is enabled: prepare START or live-expired REAUTHORIZE; 201 new / 200 pending replay. No execution starts. | [Preparation](#prepare-a-product-session) |
| Runtime | `POST /api/v1/product-runs` | Available for initial protected execution: 201 admitted / 200 saved replay. | [Start](#start-and-control-a-product-run) |
| Runtime | `GET /api/v1/product-runs/active` | Available: safe current Product snapshot; 404 when idle or Development active. | [Poll](#poll-a-safe-snapshot) |
| Runtime | `GET /api/v1/product-runs/{runGroupId}` | Available: safe live/retained Product snapshot. | [Poll](#poll-a-safe-snapshot) |
| Runtime | `POST /api/v1/product-runs/{runGroupId}/actions` | Available: Pause/Resume while authorized, Cancel including parked expired runs. | [Controls](#pause-resume-and-cancel) |
| Runtime | `POST /api/v1/product-runs/{runGroupId}/authorization/renew` | Available: verify/install a later same-session grant; 200 safe AuthorizationView, including exact current receipt replay. | [Apply renewal](#apply-a-renewed-grant-to-runtime) |
| Runtime | `POST /api/v1/product-runs/{runGroupId}/authorization/reauthorize` | Available: reload the same definition into the same expired live run; preserve execution state and user Pause. 200 ProductSnapshot. | [Reauthorization](#reauthorize-an-expired-live-product-run) |
| Runtime | `GET /api/v1/product-runs/{runGroupId}/authorization` | Available: coherent current/retained safe authorization; no event cursor. | [Product observation](#observe-product-authorization-and-run-messages) |
| Runtime | `GET /api/v1/product-events` | Available: authenticated Product status, authorization and publisher-message SSE with global replay. | [Product observation](#observe-product-authorization-and-run-messages) |
| Runtime | `GET /api/v1/devices` | Available: read this Runtime session's last successful inventory. | [Device picker](#android-device-picker) |
| Runtime | `POST /api/v1/devices/refresh` | Available: scan ADB and refresh inventory. | [Device picker](#android-device-picker) |
| Runtime | `GET /api/v1/runs/active` | Existing engine read: current non-terminal group, or 404 when idle. Not a protected Product projection. | [Snapshots](#read-progress-and-retained-results) |
| Runtime | `GET /api/v1/runs/{runGroupId}` | Existing engine read: live or retained result. Not a protected Product projection. | [Snapshots](#read-progress-and-retained-results) |
| Runtime | `POST /api/v1/runs/{runGroupId}/actions` | Existing engine controls: Pause, Resume or Cancel an admitted group. Does not admit a Product package. | [Controls](#run-controls) |
| Runtime | `GET /api/v1/device-executions/{deviceExecutionId}/attempts` | Existing engine history: paged committed node attempts/outputs, for developer diagnostics. | [Attempt history](#saved-node-attempt-history) |
| Runtime | `GET /api/v1/artifacts/{artifactId}` | Existing engine artifacts: retrieve screenshot PNG bytes by committed artifact ID. | [Artifacts](#screenshot-artifacts) |
| Runtime | `GET /api/v1/events` | Development SSE: Product rows are suppressed, including retained/recovery events. | [Events](#continuous-execution-events) |

**Initial protected Product execution is available for integration testing.**
Use Product start/snapshot/control, renewal, authorization reads and Product SSE
below. Fresh reauthorization is available for a coherent expired live run; keep customer rollout gated on remaining
lifecycle integration and native acceptance. Plaintext `/runs`, validation,
compilation, attempt history, artifact retrieval and `/events` are Development
surfaces and cannot be used to inspect/control Product executions.

Starting/stopping Runtime uses native process APIs and private pipes, not HTTP.
The [integration order](#integration-order) below is the starting point for a new
Launcher developer; endpoint details appear where that integration uses them.

<a id="production-integration-prerequisites"></a>

## Overview

Launcher owns downloading/installing customer packages and presenting their input
forms. Runtime is a separate native child process that Launcher starts when a
local operation needs it. Runtime owns safe package inspection and Android
inventory. Backend owns customer eligibility and download metadata; storage
serves the encrypted file. Launcher does not decrypt workflows or call ADB itself.

```mermaid
flowchart TD
    A[Launcher requests eligible download metadata] --> B[Download to staging]
    B --> C[Verify length and SHA-256 then activate installation]
    B -->|Download or verification failure| X[Keep previous installation and show error]
    C --> D[Open form through native Runtime client]
    D --> R[Start owned child if needed and probe authenticated readiness]
    R -->|Owner conflict or startup failure| Y[Show failure and leave request unsent]
    R --> E[Inspect installed package and render typed fields]
    E --> P[Confirmed test intent prepares Runtime session]
    P -->|201 new or 200 pending replay| B2[Launcher requests Backend START authorization]
    P -->|Invalid unavailable or busy| X2[Show safe failure and preserve operation identity]
    B2 --> F[Start authorized Product and poll safe snapshot]
    F --> G[Pause resume or cancel under the accepted grant]
    F --> B3[Obtain Backend renewal and submit it to the live Runtime]
    B3 --> G
    F --> O[Observe safe Product events and authorization]
    O --> N[Fresh session and Backend reauthorization for expired live run]
    N --> G
```

Available Runtime behavior has Linux verification and Windows cross-build
evidence. Native Windows process/pipe/file behavior and the actual Launcher UI
still require acceptance on that host. This guide defines Launcher work; it does
not claim the Launcher team has implemented it.

<a id="installation-and-input-form-implementation"></a>

## Integration order

Implement the native/UI responsibilities in this order. Each row links to the
complete instructions and defines an observable result before moving on.

| Order | Build | Check before continuing |
| --- | --- | --- |
| 1 | [Configure clients and local state](#configure-clients-and-local-state) | Backend, storage and Runtime use the correct separate credentials; executable, root and Launcher version have explicit sources. |
| 2 | [Own the Runtime process](#start-and-check-the-session) | Start child, receive private readiness, authenticate Runtime Info, handle a competing owner, then shut down cleanly. |
| 3 | [Download and install a Product](#download-and-install-a-product) | Verify a real download's exact length/hash and activate one installation record without destroying a previous working installation. |
| 4 | [Open and validate the input form](#open-a-package-input-form) | Inspect that installed selection, render typed fields and ignore stale responses. |
| 5 | [Integrate the device picker](#android-device-picker) | Refresh actual ADB inventory, select READY serials and show refresh failures. Use actual readiness; admission rechecks the whole selection. |
| 6 | [Prepare a Product session](#prepare-a-product-session) | Configured trust is enabled; a confirmed integration-test intent gets 201 and identical same-process replay gets 200. Keep pending material bound to the current owned process. |
| 7 | [Obtain Backend authorization](#backend-execution-authorization) | Use the actual Runtime public result, separate Backend credentials and a different authorization request ID. Retain the lease/envelope in native RAM; do not submit it to Development `/runs`. |
| 8 | [Start and control a Product run](#start-and-control-a-product-run) | Real prepared session/authorization starts all selected devices; safe snapshots, replay, controls and expiry are observable. |
| 9 | [Apply renewed authorization](#apply-a-renewed-grant-to-runtime) | Preserve independent Backend/local retry identities; same-group renewal advances the accepted deadline and preserves user Pause. |
| 10 | [Perform Launcher acceptance](#manual-checks-and-acceptance) | Run process, install, form, preparation/replay, error and cleanup cases through the Launcher UI/native bridge on Linux and Windows. |

After start/renewal wiring, integrate [Product observation](#observe-product-authorization-and-run-messages)
using the initial response cursor, then verify reconnect and history gaps. Runtime
APIs are available; this guide does not claim the Launcher UI is already integrated.

## Configure clients and local state

Resolve these values before implementing HTTP calls. Example UUIDs and paths in
this guide are test data, not a deployed customer's installation.

| Value | Source |
| --- | --- |
| Backend base URL | Launcher environment/configuration, including the Backend API prefix. |
| Backend customer access token | Existing signed-in customer authentication state. The account needs active CUSTOMER membership, download permission and usable entitlement. |
| Selected Product ID | The customer's selected Product in the existing cloud/customer view; real download tests require an eligible Product. |
| Runtime executable | Trusted absolute path supplied by desktop packaging; Linux binary or Windows `a2matex-runtime.exe`. Do not search arbitrary user folders/PATH. |
| Runtime API URL and session token | Fresh private readiness record from the exact child Launcher owns. Do not hardcode the port or generate a token in Launcher. |
| Launcher version | Launcher's own numeric build version, such as `0.1.0`, supplied as `launcherVersion` during inspection. |
| Package root | Actual OS Documents folder plus `a2matex/products` by default, or the customer's selected absolute folder. |

| HTTP client | Credential/behavior |
| --- | --- |
| Backend client | Backend customer Bearer; responses wrap the value in `data` and `statusCode`. Never attach the local package-directory header. |
| Storage download client | Returned presigned URL only; do not forward either Bearer or the directory header. Do not log/persist the signed URL. |
| Native Runtime client | Current child-local Bearer; loopback only, bypass proxies and reject redirects. Runtime DTOs have no Backend wrapper and are no-store. |

### Component responsibilities and local state

Reuse Launcher's existing storage, native process client and UI patterns. This
contract does not require another local database, table or Runtime endpoint.

| Owner | Implementation responsibility |
| --- | --- |
| Native download/install service | Backend authentication, separate storage download client, bounded staging writes, SHA-256/length verification, installation activation and cleanup. |
| Existing Launcher installation storage | One active installed Release per Product; persist identity and filename/hash only after successful installation. |
| Existing native Runtime client | Own child/pipes/token, readiness for every Runtime operation, directory-header encoding and schema HTTP request. |
| Form UI | Render the returned reduced schema, collect typed values, display field errors, and discard stale form results. |
| Runtime | Inspect package safety/content/compatibility; return public schema/identity. It does not download or install packages. |

Keep the selected root in Launcher settings. An installed record contains
`productId`, `installedReleaseId`, `version`, actual local `fileName` and the
download-verified `packageHash`. Retain the version returned with download
metadata for display and form identity checks. Persist neither the
presigned URL nor the Runtime session token in this record. The selected root
and record generate the reference; do not scan folders to guess a Release.

Example installation record, stored through Launcher's existing mechanism:

```json
{
  "productId": "11111111-1111-4111-8111-111111111111",
  "installedReleaseId": "22222222-2222-4222-8222-222222222222",
  "version": "1.0.0",
  "fileName": "package.a2m",
  "packageHash": "09ec3f0a6a578539e18362027fa907be68257a5590d6a8b8eb6072481ad71d01"
}
```

Form state is session-local: captured installation identity/root, returned schema
and actual hash, raw edit values, validated typed values, and field errors.
Keep Runtime credentials and filesystem access in the native layer. The UI gets
safe state/schema data; it does not need the token or presigned URL. Do not log
entered workflow inputs or automatically save them as permanent user preferences.

## Start and check the session

<a id="existing-native-process-integration"></a>

Build one native Runtime manager per Launcher process. Browsing installed
Products or downloading a package can leave Runtime stopped. A schema/inventory
operation goes through this manager; the UI does not launch executables or retain
tokens itself.

1. Resolve trusted packaged executable, YAML and ADB paths to absolute paths.
   For Electron on both Linux and Windows, use the implemented owner-stdio mode:
   stdin is the retained owner-command channel, stdout carries the private ready
   line, and stderr carries application logs. Drain captured stderr safely.
2. Spawn directly with an argument array and shell disabled. Keep child stdin
   open for the owner's entire lifetime; do not combine owner-stdio with numeric
   owner-pipe flags.

```text
<absolute-runtime-executable>
  --owner-stdio
  --config <trusted-absolute-yaml-path>
  --adb-executable <trusted-absolute-adb-path>
```

The optional `--listen-address 127.0.0.1:6810` overrides the configured loopback
listener; it is not required. Use the returned URL even when the default is used.
In owner-stdio mode, stdout is private: never send it to ordinary logs or React.
The [Launcher handoff](runtime_product_execution.md#5-start-and-own-runtime-on-linux-and-windows)
contains the Electron spawn sketch. Explicit inherited numeric-pipe mode remains
an alternative for native hosts with a complete platform-specific adapter; see
[descriptor/handle requirements](managed_runtime.md#start-the-child).

3. Await one bounded UTF-8 JSON line within a startup deadline:

```json
{"apiBaseUrl":"http://127.0.0.1:6810/api/v1","sessionToken":"<fresh-local-token>"}
```

Validate its loopback URL and `/api/v1` suffix. Keep both values in native memory,
associated with this child. Managed mode uses this pipe, not a connection file.
The connection file is for [standalone manual testing](local_authentication.md).

4. Send the readiness probe with no body/query and exactly one Bearer header:

```http
GET {apiBaseUrl}/runtime-info
Authorization: Bearer <sessionToken>
```

Expect 200 with `runtimeVersion`, `runtimeIrFormatVersions` and `supportedNodes`.
Check compatibility independently of process readiness. A package inspection
still checks the package's minimum versions/capabilities.

5. **Before every Runtime operation**, verify child/control-channel liveness and
   make this bounded authenticated probe. Only then send the requested API.
   Concurrent callers share one start/replacement attempt, and each waiting
   operation still passes readiness. A single remembered ready flag is insufficient.

| Signal | Native manager action |
| --- | --- |
| Exit code `2` before readiness | Show **Runtime already in use**; leave pending requests unsent and the other app's process alone. |
| Missing executable, malformed ready line, other startup exit or deadline | Report startup failure, close pipes and ensure the child exits. |
| Child exits, command channel breaks or authenticated probe fails | Clear only that child's credentials, stop any surviving old child and confirm exit, then make one shared replacement attempt for pending work. Failure ends that attempt for all waiting callers. |
| Valid API-specific 400/404/422 after readiness | Handle the request/package result; it is not evidence that Runtime needs restarting. |
| Explicit Runtime shutdown/app exit | Suppress automatic launch/reconnect and complete the owner shutdown below. Only an explicit Runtime action clears suppression. |

The full replacement/race rules are in the
[shared process lifecycle](managed_runtime.md#map-the-child-lifecycle-to-app-state).
A public `/health` success alone never releases pending operations. The Runtime
local token changes after restart and must never go into renderer state, URLs,
logs, screenshots or exported Postman environments.

### Stop the owned process

Expose **Shut down Runtime** while Launcher owns the process. Send exactly
`shutdown\n` (a line ending in LF) through the retained command pipe, await child
exit, then clear the session and display Stopped. Launcher may remain open.
Closing Launcher must also shut down its owned Runtime; do not leave a background
child running. Use bounded termination if graceful shutdown fails.

If the child owns an active test/run, offer **Stop and exit / Stay open** before
closing; shutdown fences dispatch and commits cancellation before SQLite closes.
After a crash/forced exit, unfinished work becomes INTERRUPTED on next startup;
Runtime never resumes an old run automatically. Pause/Resume/Cancel controls keep
Runtime alive and are distinct from owner shutdown. Use the
[verified shutdown contract](managed_runtime.md#failure-and-shutdown) for deadlines
and owner-loss behavior, and verify native Windows separately.

## Download and install a Product

Download metadata is frozen for one installation attempt. The following
subsections follow the actual network → filesystem → activation order.

<a id="backend-package-download--step-3"></a>

### Backend package download

**Available in Backend.** Confirm customer permissions and storage configuration
in the target environment before testing this call. Use the Backend client and
customer token configured earlier; no Runtime process is needed for downloading.

First the operator runs the normal permission discovery seed in the target
environment (`npm run seed:permissions`) and grants its unscoped
`GET <API_PREFIX_PATH>/products/:productId/package-download` permission to CUSTOMER
through existing Role management. Preserve other permissions; use that management
flow so role-cache invalidation occurs. The seed alone grants Admin, not Customer.
The caller must be ACTIVE and hold an active CUSTOMER membership plus usable
entitlement. Admin/Publisher role alone does not bypass those requirements.

Set separate Postman variables `backend-base-url` (Backend origin plus configured
API prefix), `backend-token` (customer access token) and `product-id`. These are
not the local Runtime URL/token.

```http
GET {{backend-base-url}}/products/{{product-id}}/package-download
Authorization: Bearer {{backend-token}}
```

Select **Body: none**, with no query for the current Release. To download a known
eligible installed/supported Release explicitly, add `releaseId=<release UUID>`.
Do not pass customer IDs, Static IDs, a local directory header or the Runtime
session token. Unknown query fields, repeated/array IDs and malformed/noncanonical
UUIDs receive existing Backend 422 validation errors.

HTTP 200, with `Cache-Control: no-store`, returns:

```json
{
  "data": {
    "package": {
      "productId": "11111111-1111-4111-8111-111111111111",
      "releaseId": "22222222-2222-4222-8222-222222222222",
      "version": "1.0.0",
      "packageHash": "<64 lowercase SHA-256 hexadecimal characters>"
    },
    "fileName": "auto-farming-1.0.0.a2m",
    "packageSizeBytes": "4356",
    "downloadUrl": "https://storage.example.invalid/test-only-presigned-url",
    "expiresAt": "2026-11-25T00:15:00.000Z"
  },
  "statusCode": 200
}
```

The values above illustrate the shape, not an installed Product or usable URL.
Read inside `data`. Open the returned URL with Postman's **No Auth** and no
Backend/Runtime Authorization header, then save/download the binary response with
the server `fileName` or a chosen local safe name such as `package.a2m`.
Launcher records the actual local name and uses a separate storage HTTP client to avoid
forwarding application credentials. Parse the byte-size string without precision
loss, verify downloaded length and SHA-256, then install atomically under the
selected root's `<productId>/<fileName>` location. The 4 MiB package
bound and portable 255-byte basename are checked by Backend; Launcher still
checks downloaded bytes. It never renders or logs the presigned URL.

Use the metadata's Release ID, not UUID/timestamp sorting or a mutable product
slug, to update the installation record. Request a new URL after expiration;
this GET creates no order, entitlement, lease or Runtime run. A newly issued URL
uses current eligibility, but an earlier URL can remain usable until its storage
expiry. That does not authorize executing its encrypted contents.

| Download integration check | Expected result |
| --- | --- |
| Eligible customer, current published Release | 200 with selected identity/hash, exact filename, size and URL |
| Eligible explicit older Release | 200 only when published/non-disabled and same Product |
| Missing/expired/revoked entitlement or inactive customer | 403 `Error.ExecutionAuthorizationDenied`; no URL |
| No selected Release, disabled/building/foreign Release, missing/unsafe file or missing R2 object | 404 `Error.ProductPackageUnavailable` after entitlement succeeds |
| Missing/invalid token or missing route permission | Existing 401/403 authentication/permission response |
| Invalid UUID, extra query field or repeated Release ID | Existing 422 field-validation response |
| Archived Product with usable entitlement | Download still succeeds for an eligible Release |
| Suspended/deleted Product | Access denied; no URL |
| Storage HEAD/presigner unavailable | 503 `Error.ExecutionAuthorizationUnavailable`; no URL/private error details |
| Saved `.a2m` | Filename and byte length match metadata; SHA-256 equals `packageHash`; exact three ZIP entries |

For the final row, Linux commands are `sha256sum <file>` and `unzip -Z1 <file>`;
Windows checksum is `Get-FileHash <file> -Algorithm SHA256`. Expected ZIP entries
are exactly `manifest.json`, `workflow.enc` and `input-schema.json`. Manifest
Product/Release/version must match metadata, and workflow stays encrypted.
Run these checks with actual customer, entitlement and Release data in the
target environment before enabling downloads for customers.

### Package installation and location contract

Implement this installation layout in Launcher. Schema inspection and configured
START session preparation, protected execution and local renewal are available.

Launcher owns the selected package root. Default to the host's actual Documents
folder plus `a2matex/products`, allowing a user-selected absolute
folder later. Resolve relocated/localized Documents through OS APIs. Do not use
Runtime's SQLite state directory or assume the executable's folder. Use lowercase
`a2matex/products` on both hosts. In particular, redirected Documents may be
`C:\Users\Admin\OneDrive\Documents`; do not append another Documents component.
The header contains the `products` root, not its Product UUID subfolder. Ensure
cloud-backed `.a2m` files are locally readable before calling Runtime; it does
not implement OneDrive download/retry logic.

```text
<selected package root>/
└── <productId>/
    ├── package.a2m
    └── other Launcher-owned files
```

The implemented Backend customer download response includes `fileName`, sourced from
`Static.originalFileName`, alongside package identity/hash, size, URL and expiry.
That is the server download name, not a mandatory local name. Default the local
file to `package.a2m`, or use a chosen safe `.a2m` basename, and store the actual
local `fileName` in the installation record. Never infer Release identity from
that name, mutable Product slugs or the R2 URL. Product identity is checked against
the Product folder; Release ID/version come from the validated package manifest.
Renaming a file does not change its package hash. A rename must update the local
record and invalidate old forms/sessions while the Product is unused. R2 object
naming and Backend response fields are unchanged.

Store the selected root and installation record as defined in
[local state](#component-responsibilities-and-local-state). A record chooses the
installed Release; filenames and UUID ordering do not choose it.

For schema inspection, send the root in the header and exactly `packageRef` and
`launcherVersion` in the JSON body, as shown in the
[schema request](#read-the-installed-packages-input-schema). Separate IDs and a
request hash are not accepted by inspection. [Session preparation](#prepare-a-product-session)
has its own hash-bound contract. Use the [Product start API](#start-and-control-a-product-run); do not use
Development `/runs` to substitute for it. Never send the directory header to Backend/R2 or add
it to Studio's Development requests.

Encode the absolute native root once as RFC 3986 UTF-8 percent encoding (4 KiB
encoded maximum). Encode spaces as `%20`; `+` is not a space escape. For Windows,
`C:\Users\Admin\OneDrive\Documents\a2matex\products` becomes
`C%3A%5CUsers%5CAdmin%5COneDrive%5CDocuments%5Ca2matex%5Cproducts`.
Keep `/` between the two JSON `packageRef` segments on both hosts; do not
percent-encode that JSON field. Runtime decodes the header once and rejects
malformed/repeated headers and unsafe paths. Use the same encoding rules on both
hosts. This is not a generic local-file read API.

### Download and activate an installation

1. Resolve the selected Product and root. Serialize install/update work for that
   Product; a second click shares the operation or shows it is already in progress.
   Do not replace a Product with a preparing session or active/paused execution.
2. Call the [customer download API](#backend-package-download) with the Backend
   customer token. Omit `releaseId` for the selected current Release, or provide
   the explicit supported Release intended for installation. Capture one response
   as the operation's immutable metadata. Match its Product and any explicitly
   requested Release; do not combine a new URL with an old hash or filename.
3. Download through the separate storage client to a uniquely named staging file
   under the selected root, on the same filesystem as the destination. Forward
   neither application Bearer token nor the local directory header. Show byte
   progress without exposing the signed URL. Support cancellation and bounded
   network timeouts. Reject downloads above the declared length or the 4 MiB
   package limit; do not rely only on an HTTP Content-Length header.
4. Count actual saved bytes and calculate SHA-256 in the native layer. Parse
   `packageSizeBytes` as its canonical decimal value without precision loss;
   compare exact length and the lowercase hexadecimal digest with the captured
   metadata. Any mismatch rejects the staged file. Do not unzip/decrypt the
   workflow or use the Runtime inspection hash as a substitute for this check.
5. After verification and a fresh unused-Product check, install at
   `<root>/<productId>/<fileName>`, normally `<productId>/package.a2m`. Validate
   the chosen portable basename. Rename the verified staging file on the same
   filesystem so no partial download appears as active. If the destination
   already contains the expected verified bytes, reuse it. For a different
   idle installed package at that same name, retain an operation-owned backup
   until the installation-record switch succeeds. Serialize this work with
   reads/runs for that Product; restore the old file if activation fails.
6. Update the active installation record only after the final file exists.
   Treat this record as the activation point. Discard any old package-bound form,
   then notify the UI of the installed identity. Remove only the previous
   package/backup owned by this operation after activation, as specified in the
   [replacement flow](#package-update-flow-one-installed-release-per-product).

Download cancellation, disk/permission errors, hash mismatch or a failed record
write leave the previous active record/file usable. Cleanup only files created
by that failed operation. A completed unselected file after interruption is not
an installation: the saved active record still selects the old Release. On the
next relevant operation, check that record's exact file exists; show repair if
it is missing or its hash/identity disagrees with the record. After a crash
between file replacement and record activation, restore the old backup or
show repair before allowing Run. Do not silently activate an orphan or
delete the Product folder or its unrelated Launcher files.

If the presigned URL has expired, obtain fresh metadata and restart the bounded
download. If the returned identity/hash has changed, treat it as a new candidate;
do not merge partial bytes or automatically change a form already on screen.
An available update is optional. Inspecting an installed older compatible Release
must not automatically replace it with the current Release.

### Package update flow: one installed Release per Product

Backend's selected current Release is authoritative; publishing alone does not
change `currentReleaseId`. The download metadata call without `releaseId`
resolves that current eligible Release. Compare the returned Release ID with the
installed record when checking an offered update; do not choose by UUID, filename
or timestamp ordering, or use Publisher/Admin APIs as customer authorization.

Update installation follows the same staged verification/activation procedure
above. Keep the old active record/file until the replacement is installed and the
record switch succeeds, then clear the old form and remove only the old package
or temporary backup. Keep the Product folder and all other Launcher files.
Cleanup failure is retryable housekeeping, not a reason to revert the new record.
Do not replace/move a Product used by a preparing session or active/paused run;
a paused expired run will still need its original package for reauthorization.

An update is optional. No permanent local multi-version cache, version picker or
rollback is required. Changing the selected root affects future lookups and does
not move files or redirect live/prepared work. Backend Release history and Runtime
execution-history retention are independent of package-folder cleanup.


## Open a package input form

The installed record and root from the previous section are the inputs to this
flow. Its output is a typed, locally validated object bound to that package.

### Open a form and reject stale results

1. Snapshot the active installation record and selected root. Build
   `packageRef = productId + "/" + fileName`.
   Opening the form does not require redownloading or querying the newest Release.
2. Through the shared native client, ensure actual authenticated Runtime readiness
   for this operation. Concurrent form requests share process startup/replacement.
   If another app owns Runtime, show **Runtime already in use**; leave the schema
   request unsent. Explicit Runtime shutdown suppresses automatic relaunch until
   the next explicit Runtime action, following the shared lifecycle policy.
3. Call the [schema API](#read-the-installed-packages-input-schema) using the
   captured root, reference and actual Launcher version. Send only `packageRef`
   and `launcherVersion` in the JSON body; retain the full installation identity
   internally rather than adding separate IDs/hash to the request.
4. Associate the response with that captured selection and a local request
   generation. If the user changes Product/root, replaces the package, closes the
   form or starts a newer inspection before it completes, discard the old result
   and its errors. A late response must never replace another Product's form.
5. Check returned Product/Release/version against the captured installation
   metadata. Keep the returned actual hash with the form. A hash different from
   the installation record's download-verified hash means the local file changed:
   show **Package changed — repair installation**, invalidate this form and stop.
   This is a local identity check; do not fetch the newest Backend Release/hash or
   send an expected hash to the inspection API. Never rewrite the verified record
   to accept an unexpected new digest.
6. Render the schema and collect values. Editing values performs local validation;
   it does not call package inspection on every keystroke. Reinspect after a
   relevant installation/root change or an explicit retry/refresh. Runtime restart
   refreshes credentials through the process manager; no form creates a lease.

Changing the selected directory does not move installed files. Invalidate forms
using the old setting and inspect the selection under the new root. If its file
is absent, offer installation/repair there. Do not redirect a prepared/live
execution or remove its original files during a settings change.

### Read the installed package's input schema

**Available now:** `POST {apiBaseUrl}/product-packages/input-schema`.
Use it when opening the customer's input form, before preparing execution or
requesting a lease. It works offline with no Android device connected.

Use the current owned process's ready record, then perform the authenticated
Runtime Info readiness check described in [managed startup](managed_runtime.md#readiness-and-authentication).
For a standalone manual session, obtain `apiBaseUrl` and `sessionToken` from the
[local authentication guide](local_authentication.md). Never create a token/file
by hand or use the Backend customer token for this local request.

Send exactly these headers and body. Header root comes from Launcher settings;
`packageRef` comes from the installation record; `launcherVersion` is the actual
Launcher numeric release version. Do not send the current Runtime version here.

```http
POST http://127.0.0.1:6810/api/v1/product-packages/input-schema
Authorization: Bearer <current-local-runtime-token>
Content-Type: application/json
X-A2MaTeX-Package-Directory: %2Fhome%2Fdino%2FDocuments%2Fa2matex%2Fproducts
```

```json
{
  "packageRef": "11111111-1111-4111-8111-111111111111/package.a2m",
  "launcherVersion": "0.1.0"
}
```

There are no separate Product/Release IDs, request hash, input values or upload
bytes. Unknown/missing/duplicate body keys fail. Send one UTF-8 JSON object, at
most 4 KiB, with no query parameters or Content-Encoding. The filename is the
actual local file, which may differ from Backend download metadata. Product ID
is matched against the reference folder; Release ID/version come from the
validated manifest. The old Product/Release/filename reference is rejected.

HTTP 200 returns exactly the following shape, without Backend `data` wrapping:

```json
{
  "package": {
    "productId": "11111111-1111-4111-8111-111111111111",
    "releaseId": "22222222-2222-4222-8222-222222222222",
    "version": "1.0.0",
    "packageHash": "09ec3f0a6a578539e18362027fa907be68257a5590d6a8b8eb6072481ad71d01"
  },
  "inputSchema": {
    "type": "object",
    "properties": {
      "packageName": {"type": "string", "minLength": 3, "maxLength": 255},
      "tapY": {"type": "integer", "minimum": 0, "maximum": 100000}
    },
    "required": ["packageName", "tapY"],
    "additionalProperties": false
  }
}
```

This example is the public package fixture. A real Product returns its own schema,
version and hash. Use the reduced schema to render fields and validate entered
values. Treat schema text as data, never HTML or code. Keep the form and entered
values associated with the returned package identity/hash; replacing/moving the
installation invalidates that form and requires another inspection.

Runtime checks safe bounded package access, identity, member hashes, schema,
minimum versions and supported capabilities. `packageHash` is SHA-256 of the
current ZIP. **This response does not attest that it is the original Backend
download and does not authorize execution.** Verify the download once during
installation as described in
[download verification](#download-and-activate-an-installation). An older compatible
installed Release can be inspected without checking the newest Backend Release
or forcing an update.
No lease, session, decryption, run, SQLite execution write or ADB command occurs.

| HTTP / code | Launcher behavior |
| --- | --- |
| 400 `INVALID_REQUEST` | Fix headers/body/version/reference; no automatic retry of the same invalid request. |
| 401 `UNAUTHORIZED` | Recheck owned Runtime readiness/credentials through the native process manager; do not reuse a stale token. |
| 404 `RESOURCE_NOT_FOUND` | Selected installation is missing; repair/redownload it before reopening the form. |
| 413 `PAYLOAD_TOO_LARGE` | Fix the JSON request; it exceeds 4 KiB. |
| 422 `VALIDATION_FAILED` | Package is malformed, changed internally or has invalid identity/schema. Repair the installation. |
| 422 `RUNTIME_INCOMPATIBLE` | Show an unsupported requirement and update the relevant Runtime/Launcher; do not retry endlessly. |
| 503 `INTERNAL_ERROR`, retryable true | Recheck readiness and permit a bounded retry; file access/cancellation failed. |
| 500 `INTERNAL_ERROR`, retryable false | Surface failure and collect safe Runtime diagnostics. |

All responses have `Cache-Control: no-store`. Messages are generic and expose no
local paths, manifest, protected workflow or validation report. The full error
shape is in the [shared reference](managed_runtime.md#http-error-envelope).

### Field rendering and typed values

Use the [reduced schema contract](../contracts/runtime_ir_v1.md#3-reduced-field-schema).
It is a flat object with at most 100 properties and `additionalProperties: false`.
Use exact property names as labels/payload keys and mark names in `required`.
A stable field-name order is sufficient; JSON property order is not business
logic. No separate publisher label, description, enum or default metadata exists
in this schema vocabulary.

| Schema type | Form control and validation | Value in validated input object |
| --- | --- | --- |
| `string` | Text input; apply `minLength`/`maxLength` when present. Length uses UTF-16 code units, matching JavaScript string length and Runtime. Preserve the entered text; do not silently trim it. | JSON string. |
| `integer` | Numeric edit field; require a finite integral value within JavaScript's safe range and any inclusive `minimum`/`maximum`. Reject an empty edit, decimals or unsafe integers. | JSON number, not a quoted string. |
| `number` | Numeric edit field; require a finite value and any inclusive bounds. | JSON number. |
| `boolean` | Explicit true/false choice. Preserve an unset state for optional fields, for example an Include control. | JSON boolean; `false` is a supplied valid value. |

A required field must be present. A string `""` is supplied and valid only when
its length constraints allow it. Optional fields may be omitted; omission is
different from `""`, `0` or `false`. Provide a clear unset/omit action instead of
converting every empty control to an invented default. Never emit `null`, unknown
keys, arrays or nested objects. An empty properties/required schema produces an
empty input object `{}` and needs no field controls.

Raw numeric edit text can be held while the user types, but validate it before
constructing the JSON number. Do not use permissive partial parsing that turns
`"12abc"` into `12`, or convert an empty edit into zero. Unsupported schema
features/types produce **Unsupported input form**; do not silently skip fields
or submit a partial object. Runtime remains authoritative at Product admission.

For the schema API's existing example, a valid locally collected object is:

```json
{
  "packageName": "org.lineageos.jelly",
  "tapY": 450
}
```

This object is a form result, not another input-schema request. It stays in
session memory for the protected run integration. Do not send it to the
schema endpoint or substitute a Development `/runs` request. The customer **Run**
action can submit the protected flow only after typed inputs, readiness and
authorization are available. Implement renewal submission through the chapter
below; fresh-session recovery follows [Reauthorization](#reauthorize-an-expired-live-product-run).

### UI states and failure handling

| State | UI behavior |
| --- | --- |
| Not installed / missing file | Show Install or Repair; no usable input form. |
| Downloading / verifying / installing | Show progress and the selected candidate; prevent competing install/update activation. Cancellation keeps the previous installation. |
| Installed | Show the installed version; Open input form can request Runtime readiness/inspection. |
| Starting Runtime / loading schema | Show loading; keep current selection identity so a late result can be discarded. |
| Form ready | Show fields and inline validation. Run uses preparation → Backend authorization → Product start after readiness and valid device selection. |
| Package changed / malformed / incompatible | Invalidate the form; show repair or compatibility action from the existing API error table. |
| Runtime in use / unavailable | Show ownership/startup failure and an explicit retry; retain a valid installation. |

Apply [schema error handling](#read-the-installed-packages-input-schema) and
[managed process replacement](managed_runtime.md#failure-and-shutdown). A failed
readiness probe follows that replacement policy. A package-level 400/404/422
response after successful readiness does not by itself justify killing/relaunching
Runtime. Cancel a download without shutting down a healthy Runtime; app exit
still shuts down an owned Runtime through the private owner channel.

## Android device picker

When the customer opens device selection, pass through native Runtime readiness,
then call `POST {apiBaseUrl}/devices/refresh` with local Bearer, no query and no
body. `GET {apiBaseUrl}/devices` reads only this process session's last successful
inventory; before the first refresh it can correctly return an empty array.

```json
{"devices":[{"adbSerial":"192.168.240.112:5555","status":"READY"}]}
```

Use `adbSerial` as the exact selection key. Enable READY entries, show unavailable
reasons and flag selections lost after a successful refresh. Provide **Refresh
devices**. If refresh fails, show the error even when displaying the previous
cached list. `503 ADB_UNAVAILABLE` after successful readiness is an ADB refresh
failure, not an instruction to restart the Runtime child. A replacement child
starts with an empty inventory. Allow for the documented 20-second refresh budget
and cleanup in the [full device contract](managed_runtime.md#device-inventory-api).

Runtime configuration/desktop packaging supplies the trusted ADB executable path;
the Launcher UI does not execute arbitrary ADB commands. An available emulator
must also be connected to that ADB server to appear in inventory. Package form
inspection itself does not require ADB or an Android device.

### Device selection and execution capacity

Customers select the devices to use; there is no Maximum simultaneous devices
setting, capacity YAML/environment override or per-request concurrency field.
Hardware determines practical capacity. Existing Development admission validates
exact serial/input pairs for syntax, uniqueness and fresh readiness and accepts
or rejects the complete selection. Do not silently deduplicate/filter a selection
with different per-device inputs. Selection does not reserve a device or prove
it will remain READY until Product admission rechecks it.

Customer selection feeds the [protected start request](#start-and-control-a-product-run);
admission rechecks the entire selection before committing any run.
Use the [existing multi-device test walkthrough](../../../../a2matex-runtime/examples/h4/README.md)
only for Development engine acceptance.

## Prepare a Product session

Use `POST {apiBaseUrl}/product-sessions` only after a confirmed Run intent or an
explicit integration-test action. Do not prepare while opening/editing the input
form, on a debounce, or on every readiness probe. This operation prepares
authorization material and performs no Android action; use the Product start
route after Backend authorization.

### Enable preparation in the Runtime build

The deployment/packaging owner supplies Runtime's allowed Backend signing public
keys and enables preparation. Launcher forms must not accept verification keys
from the customer or send them through API requests. Public trust belongs in the
trusted Runtime startup configuration; Backend private signing keys never do.

```yaml
production:
  authorization_enabled: true
  verification_key_files:
    execution-test: keys/execution-test.public.pem
  clock_skew: 30s
```

`verification_key_files` maps exact signing IDs to Ed25519 SPKI PUBLIC KEY PEM
files. Relative paths resolve from the selected configuration file's directory;
files are read once at startup. Legacy inline `verification_keys` remains supported,
but nonempty inline and file maps cannot be combined. See the
[Backend key setup guide](../../../../a2matex-be/docs/execution-authorization-setup.md).


The kid must match Backend issuance exactly,
including case. The production section supports YAML/JSON config files. Supply
`--config <trusted-path>` alongside the existing owner-pipe arguments in Launcher's
native spawn command. For standalone Postman testing the same option works on
Linux and Windows; it does not replace the private managed-process integration.

For Postman-only testing, create `runtime.yaml` using the real approved public
key, build/install a compatible Runtime, and start the binary from its folder:

```bash
./bin/a2matex-runtime --config ./runtime.yaml
```

```powershell
.\a2matex-runtime.exe --config .\runtime.yaml
```

These are standalone manual-test launches; the installed Windows executable path
comes from packaging. Launcher itself keeps the owner pipes and app-close cleanup
described in the native process guide.

Runtime reads Production settings only from the selected YAML/JSON file.
It does not load `.env` files or apply `A2MATEX_RUNTIME_*` environment overrides.
Move prior deployment environment settings into `production` and pass `--config`
when spawning the child. Configuration is loaded once; restart Runtime after
changing the file. Only YAML (`.yaml`, `.yml`) and JSON (`.json`) configuration
files are accepted.

Preparation is disabled by default: a valid request returns 503 INTERNAL_ERROR;
J4 inspection and Development APIs remain usable. Invalid **enabled** trust is a
startup failure before HTTP/private readiness, never a silently disabled feature.
When enabled, the normal `product_sessions` component-ready log precedes HTTP
readiness. There is no signing-key discovery request or Runtime Info change.

### Freeze one preparation intent

The native client probes authenticated readiness before this operation. Keep one
pending intent bound to the exact owned child process, normalized package root,
packageRef, launcherVersion and the packageHash returned with the current J4
schema. Keep collected form/device values locally; neither is sent to preparation.

Create one lowercase UUID v4 requestId and send exactly this JSON:

```json
{
  "requestId": "33333333-3333-4333-8333-333333333333",
  "purpose": "START",
  "package": {
    "packageRef": "11111111-1111-4111-8111-111111111111/package.a2m",
    "packageHash": "<actual 64-character lowercase hash returned by inspection>",
    "launcherVersion": "0.1.0"
  }
}
```

Replace sample IDs/reference/hash with the actual installation and a fresh
request ID. Do not add runGroupId, productId, releaseId, schema, workflow, inputs,
device serials or authorization. The directory is a header, not a body field.
The 4 KiB JSON limit applies independently of the encoded directory's 4 KiB bound.
No query, multipart, binary upload or nonempty Content-Encoding is accepted.

Use the same encoded root as inspection:

| Host | Example X-A2MaTeX-Package-Directory |
| --- | --- |
| Linux | `%2Fhome%2Fdino%2FDocuments%2Fa2matex%2Fproducts` |
| Windows | `C%3A%5CUsers%5CAdmin%5COneDrive%5CDocuments%5Ca2matex%5Cproducts` |

The hash freezes the **installed selection**, not the newest Release on Backend.
It prevents preparing different ZIP bytes under an old input form. An older
eligible installed version can still be authorized. Do not silently replace the
hash, package or form after a mismatch. Installation/update activation must not
race a pending preparation or live use of that Product.

### Postman, Linux and Windows requests

In Postman use `POST {{apiBaseUrl}}/product-sessions`, Bearer
`{{sessionToken}}`, Content-Type `application/json`, and one encoded directory
header. Paste the START JSON as raw JSON with the actual inspected hash.
apiBaseUrl already includes `/api/v1`; do not append that prefix again.

For shell testing, save the same non-secret request body to a readable
`prepare-session.json`. Use the connection/header variables from the
[Linux connection example](#linux-request), then:

```bash
curl --noproxy '*' --request POST "$API_BASE_URL/product-sessions" \
  --header "Authorization: Bearer $SESSION_TOKEN" \
  --header 'Content-Type: application/json' \
  --header "X-A2MaTeX-Package-Directory: $PACKAGE_HEADER" \
  --data-binary @prepare-session.json
```

In PowerShell use the connection/root/header values from the
[Windows connection example](#windows-powershell-request):

```powershell
$PrepareJson = Get-Content -LiteralPath .\prepare-session.json -Raw -ErrorAction Stop
$Prepared = Invoke-RestMethod -Method Post -Uri "$ApiBaseUrl/product-sessions" `
  -Headers $Headers -ContentType 'application/json' `
  -Body ([Text.Encoding]::UTF8.GetBytes($PrepareJson)) -ErrorAction Stop
```

Probe Runtime Info again before each manual operation, as the native client does.
Runtime does not populate shell variables. Never print credentials or enable
shell tracing around requests. A temporary preparation failure is not permission
to send the package or grant to the plaintext `/runs` API.

### Read the preparation result

Expect 201 Created for a new successful preparation. The bare response is:

```json
{
  "requestId": "33333333-3333-4333-8333-333333333333",
  "purpose": "START",
  "executionId": "55555555-5555-4555-8555-555555555555",
  "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
  "runtimePublicKey": "<Runtime-generated RSA-3072 SPKI DER in standard Base64>",
  "runtimeKeyThumbprint": "<SHA-256 of that SPKI DER>",
  "previousLeaseFamilyId": null,
  "package": {
    "productId": "11111111-1111-4111-8111-111111111111",
    "releaseId": "22222222-2222-4222-8222-222222222222",
    "version": "1.0.0",
    "packageHash": "<same actual installed ZIP hash>"
  },
  "expiresAt": "2026-11-27T12:05:00.000Z"
}
```

These are illustrative values; keep the real response in native RAM and match
requestId/purpose/package against the pending intent. Runtime allocates the two
different UUIDs. executionId becomes the group ID after successful admission;
no group exists yet. runtimeSessionId is not the local HTTP Bearer token.
The public key/thumbprint must be forwarded unchanged, never regenerated in
Launcher. There is no Backend `data` wrapper on this Runtime response.

The pending lifetime is 300 seconds from Runtime's preparation reservation;
verification/key generation consume that time. expiresAt is a UTC timestamp for
client display; Runtime's monotonic deadline is authoritative. Replay does not
extend it. Runtime holds the private key and captured encrypted bytes only in
RAM; no session/key/receipt is restored after restart or saved in SQLite.

An identical still-pending retry in the **same process** returns 200 OK with the
same public result, key and expiresAt. Retain the original request body/root for
lost-response retries. Never probe replay with a second HTTP request/cache first;
the endpoint's 201/200 result is authoritative.

### Failures, replay and process replacement

All preparation errors use `{error:{code,message,retryable}}`, with retryable false.
Explicit same-process retry decisions follow this table; do not add a generic
automatic retry/relaunch loop around every business error.

| HTTP / code | Native/UI action |
| --- | --- |
| 400 INVALID_REQUEST / 413 PAYLOAD_TOO_LARGE | Correct the strict JSON/header/identity shape. No input values or extra IDs belong here. |
| 401 UNAUTHORIZED | Reestablish the current owned child's local authentication/readiness. Do not substitute a Backend token. |
| 404 RESOURCE_NOT_FOUND | Show missing/repair installation; no package path is disclosed. |
| 422 VALIDATION_FAILED | Show unusable package; invalidate stale form/selection as appropriate. Incompatibility and malformed/hash-mismatched packages share the fixed Product message. |
| 409 IDEMPOTENCY_CONFLICT | A retained ID was reused with changed root/selection. Stop that intent; do not silently retry it with another hash. |
| 409 RUNTIME_BUSY | Expensive preparation is running or bounded pending/receipt resources are full. Retain the intent; an explicit bounded retry can use the same ID. No device-count limit is implied. |
| 409 AUTHORIZATION_SESSION_UNAVAILABLE | Retained intent expired, failed or was consumed. It cannot create replacement keys under that retained ID; require fresh explicit intent. |
| 409 INVALID_EXECUTION_STATE | REAUTHORIZE requires the same live, coherently paused/expired run. Reconcile state; restarted or terminal runs cannot resume. |
| 500 INTERNAL_ERROR | Key/dependency failure. Preserve operation identity and show failure; do not assume no pending publication occurred. |
| 503 INTERNAL_ERROR | Disabled feature, cancelled request or temporary unavailable work. Check actual readiness/configuration; this response alone does not prove the child died. |

If the response is lost after publication, the pending session remains replayable.
A response-write failure does not delete it. If the child is replaced, invalidate
its prepared-session state even when the new child reuses the port. Old local
credentials fail and the old private key is gone. An old request ID or public
response is not durable proof of a session in the new child. Later protected-start
reconciliation must resolve an uncertain start before a new Run intent; there is
no restart-and-resume behavior here.

Unused pending sessions expire without a delete API. Closing the owner drains
the session component and releases its pending material. Do not start another
Runtime or disable owner shutdown to keep an expired/unavailable session alive.

For manual acceptance, check 201 → identical 200, unchanged deadline, changed-body
409, bad hash 422, missing file 404 and old-token 401 after process replacement.
Observe no Android action or new execution/attempt/event/artifact rows. Capture
the SQLite baseline after startup recovery, so D6 recovery is not mistaken for a
preparation write. Native Windows/UNC and actual Launcher UI acceptance remain
separate from the verified Linux agent and Windows cross-builds.

Continue with [Backend authorization](#backend-execution-authorization) using the
real returned session, then continue with [Product start](#start-and-control-a-product-run).

<a id="backend-execution-authorization"></a>

## Backend execution authorization

This Backend API returns temporary START permission and a Release key encrypted
for one prepared Runtime session. It does **not** start Android execution.
Use [START preparation](#prepare-a-product-session) first, obtain this authorization,
then call [Product start](#start-and-control-a-product-run). Backend and Runtime
renewal are also available; fresh-session recovery is available through [Reauthorization](#reauthorize-an-expired-live-product-run).

### Configure authentication and permission

Use the Backend client/base URL and signed-in customer access token. The account
must have current active Customer membership, usable Product access and the route
permission `POST <configured API prefix>/execution-authorizations`. Have the
Backend deployment owner seed/assign it and invalidate permission caches through
the existing role-management mechanism. Admin permission by itself does not
satisfy the Customer/entitlement checks. Disabled or invalid signing configuration
cannot issue a grant; deploy Runtime verification trust before enabling new keys.

Never attach the Runtime local token, package-directory header or signed storage
URL to this request. Backend uses its configured prefix; `/execution-authorizations`
is relative to that base, not to Runtime's apiBaseUrl.

### Build one request from one Runtime preparation

Use the actual preparation result's execution/session/public-key
bindings and verified installed Product/Release/hash. Do not generate the RSA pair
in Launcher, extract a private key, substitute the newest cloud Release/hash, or
copy bindings from another preparation. The encrypted key is usable only by that
matching live Runtime session.

Create one fresh lowercase UUID v4 requestId for this authorization operation and
keep the exact body for uncertain-response retries. The following values describe
shape; placeholders are not executable keys or live customer data:

```json
{
  "requestId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "purpose": "START",
  "executionId": "55555555-5555-4555-8555-555555555555",
  "productId": "11111111-1111-4111-8111-111111111111",
  "releaseId": "22222222-2222-4222-8222-222222222222",
  "packageHash": "<exact installed ZIP SHA-256, 64 lowercase hex characters>",
  "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
  "runtimePublicKey": "<Runtime RSA-3072 SPKI DER, canonical standard Base64>",
  "runtimeKeyThumbprint": "<SHA-256 of that SPKI DER, 64 lowercase hex characters>",
  "previousLeaseFamilyId": null
}
```

POST `{{backend-base-url}}/execution-authorizations` with `Authorization: Bearer
{{backend-access-token}}` and `Content-Type: application/json`. The JSON body limit
is 32 KiB. There is no device list, packageRef/directory, launcherVersion, userId,
entitlementId or caller-selected deadline/algorithm in this body. Unknown fields
are rejected. `purpose` must be START and previousLeaseFamilyId must be null.

### Consume the response and retry safely

A newly committed request returns HTTP 201 with this global Backend wrapper:

```json
{
  "data": {
    "requestId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "executionId": "55555555-5555-4555-8555-555555555555",
    "authorization": {
      "lease": "<compact signed lease>",
      "keyEnvelope": {
        "releaseId": "22222222-2222-4222-8222-222222222222",
        "algorithm": "RSA-OAEP-SHA256",
        "runtimeSessionId": "66666666-6666-4666-8666-666666666666",
        "runtimeKeyThumbprint": "<same Runtime key thumbprint>",
        "encryptedKey": "<512-character standard Base64 ciphertext>"
      },
      "serverTime": "<UTC ISO timestamp>"
    }
  },
  "statusCode": 201
}
```

Unwrap `data` once and match requestId/executionId to the pending operation.
Keep authorization in native RAM and later forward its exact value to the
implemented Runtime Product start API. Do not decrypt it in
Launcher, store it as installation metadata, log it or send it to the plaintext
Development `/runs` endpoint. The HTTP response is `Cache-Control: no-store`.

An identical committed retry returns HTTP/statusCode 200, the same signed lease
and unchanged grant lifetime. OAEP randomness means encryptedKey may differ while
opening to the same Release key. Do not compare ciphertext strings for identity.
A dropped response does not mean the grant failed: retry the **identical body**,
not a fresh requestId for the same execution. A retained requestId with changed
fields conflicts. A fresh START requestId cannot replace an existing execution
family, including an expired one. There is no automatic reauthorization fallback.

| Result | Launcher behavior |
| --- | --- |
| 401 / missing or invalid Backend token | Use the existing sign-in/token-refresh flow; preserve the authorization operation identity for any retry. |
| 403 / permission or Error.ExecutionAuthorizationDenied | Show access failure; require the relevant account/permission/access correction. Do not call Runtime start. |
| 404 / Error.ProductPackageUnavailable | Exact Release/package metadata is unavailable, disabled or mismatched; do not silently switch Release or hash. |
| 409 / Error.AuthorizationRequestConflict | Stop the changed/conflicting operation; do not allocate another START to bypass an existing family. |
| 409 / Error.ExecutionAuthorizationExpired | Grant/remaining access is too short, replay expired or renewal cannot advance deadlines. See Backend renewal handling below; local renewal requires an unexpired owner; fresh recovery uses [Reauthorization](#reauthorize-an-expired-live-product-run). |
| 422 / strict validation or Error.InvalidRuntimePublicKey | Correct integration/preparation data; do not retry unchanged invalid input automatically. |
| 503 / Error.ExecutionAuthorizationUnavailable | Reservation busy, disabled issuer or technical failure; bounded retry with the identical request, and show failure if it persists. |
| 400 / malformed JSON; 413 / oversized JSON | Correct request construction/size. No authorization payload is returned. |

Use existing Backend error parsing; these are Backend HTTP errors, not Runtime
A6 envelopes. Do not depend on internal family/receipt fields in a public response.

### Verify before connecting customer Run

Start with the [unified protected Product manual test](protected_execution_manual_test.md)
for signing/trust setup, real Customer/Release selection, Postman requests,
DataGrip observations, failure cases and acceptance on Linux and Windows.

For real preparation-to-authorization testing, use the Runtime response above
and an entitled customer account. The Backend's
[manual API acceptance](../../a2matex-backend/commerce_entitlement_execution/execution_authorization.md#manual-api-acceptance-after-implementation)
also provides isolated tests. Its existing CLI prepare produces a
readable synthetic request: paste only the inner data into Postman, not the CLI
wrapper's userId. That tool discards its RSA private key, so its envelope cannot
be used to run a Product. Automated Backend tests prove private-key opening;
Runtime integration uses a genuine [Runtime preparation](#prepare-a-product-session).

Check 201 followed by identical 200 replay, no-store, changed-body 409, missing
auth/permission and denied access. Read one family/committed receipt in DataGrip
using executionId/requestId. Never modify production access to create failures.
Record safe statuses/IDs only. Continue with the protected-start instructions
below and record actual Backend/device/native acceptance separately.

## Start and control a Product run

The initial protected run flow is available for integration testing. Follow
[Runtime preparation](#prepare-a-product-session) and [Backend authorization](#backend-execution-authorization),
then send the request below in Postman before wiring UI. Obtain the local token
using the [authentication guide](local_authentication.md).
Runtime renewal submission is available. A later verified grant can release an
authorization-budget hold; it preserves user Pause. Product SSE and authorization
reads are available below. Fresh recovery uses [Reauthorization](#reauthorize-an-expired-live-product-run); ordinary
Resume cannot revive an expired grant. Keep production
rollout gated on the remaining lifecycle integration and native acceptance.

### Submit one start intent

After authenticated Runtime readiness, take the **inner** authorization object
from Backend `data.authorization`. Keep it with the exact preparation's session,
execution identity, installed root and per-device typed form values. Generate a
third fixed UUID v4 for the start request; never generate a new one on Send/retry.

```http
POST {apiBaseUrl}/product-runs
Authorization: Bearer <current Runtime local sessionToken>
Content-Type: application/json
X-A2MaTeX-Package-Directory: <same encoded products root used during preparation>
```

```json
{
  "requestId": "77777777-7777-4777-8777-777777777777",
  "runtimeSessionId": "<prepared runtimeSessionId>",
  "authorization": {
    "lease": "<Backend data.authorization.lease>",
    "keyEnvelope": {
      "releaseId": "<Backend envelope releaseId>",
      "algorithm": "RSA-OAEP-SHA256",
      "runtimeSessionId": "<Backend envelope runtimeSessionId>",
      "runtimeKeyThumbprint": "<Backend envelope runtimeKeyThumbprint>",
      "encryptedKey": "<Backend envelope encryptedKey>"
    },
    "serverTime": "<Backend data.authorization.serverTime>"
  },
  "devices": [
    { "adbSerial": "192.168.240.112:5555", "inputs": {} }
  ]
}
```

Replace the placeholders and example serial with actual values. Inputs are the
form's typed JSON object, separately supplied for **every** selected device.
Use `{}` only when the package schema permits it. Do not include packageRef,
executionId, productId, customer token, workflow IR, concurrency or plaintext key.
No query parameters are accepted. The request body is bounded to 4 MiB; internal
IR-plus-input budgets also apply. There is no arbitrary selected-device ceiling.

**201** means the whole selection was durably admitted and transferred to the
owned engine. It returns immediately with ProductSnapshot; it does not wait for
Android work to finish. Its `runGroup.id` equals the prepared executionId.
The 201 is the captured admission view: RUNNING group, QUEUED devices, ACTIVE
authorization and the admission commit's cursor. Workers may already have made
progress by the time it arrives. Open Product SSE from this cursor directly;
fetching a newer snapshot first can skip early messages. A replayed 200 instead
returns current history and makes no startup-message archive promise.

**200** on start is saved replay: the original admitted group/result is returned,
without decryption, preflight or redispatch. Retry only the retained start ID.
After strict transport validation, other changed well-formed body values do not
create a replacement execution. The normalized directory must still match its
stored fingerprint; changed root is 409. Replay works after session expiry,
package removal and process replacement, using the **new process's local token**.
A recovered unfinished old run is INTERRUPTED, never automatically resumed.

A known rejected fresh admission destroys this pipeline's pending material;
correct it using an explicit fresh prepare → authorize → start intent. A 500 or
lost response may follow commit: first retry the original saved start ID. Do not
mint new intent IDs because the outcome is uncertain. A second active run yields
409 RUNTIME_BUSY. One unavailable device rejects the whole selection.

### Poll a safe snapshot

Probe actual readiness before each request, then use:

- `GET {apiBaseUrl}/product-runs/active`: current RUNNING/PAUSED Product group;
  404 when no Product is active, including when a Development group owns the slot.
- `GET {apiBaseUrl}/product-runs/{runGroupId}`: live or retained Product result;
  404 for an unknown or Development group.

Both return 200 ProductSnapshot with exactly these fields:

| Field | Meaning |
| --- | --- |
| cursor | Current committed execution watermark, a decimal string. |
| runGroup | ID, original start requestId, status, timestamps and summary counts. |
| deviceExecutions | ID, selected adbSerial, status and timestamps, plus null/fixed safe terminalError. No nextNodeId or node output. |
| product | productId, releaseId, version and encrypted packageHash. |
| authorization | executionId, state, runtimeSessionId, leaseFamilyId, sequence, refreshAfter and expiresAt. No lease/envelope/key. |

The authorization state is ACTIVE, RENEWAL_REQUIRED, settled EXPIRED or ENDED.
RENEWAL_REQUIRED permits attempts whose full timeout still fits. A budget hold
pauses the group. At hard expiry work is fenced, safe state is paused and the
graph is released; ordinary Resume cannot bypass it. During expiry settlement a
snapshot can return safe 503 rather than prematurely reporting EXPIRED. Terminal
execution status is authoritative for completion; authorization ENDED alone is
not a success result. A forced uncertain mid-command expiry can stop Runtime;
readiness/process replacement and recovery rules then apply.

Snapshot authorization and its cursor come from the same committed view; a live
coherence check can temporarily return 503. The 201 admission view is historical,
so use its cursor for startup replay. Use the authorization GET for lightweight
reconciliation and Product SSE for safe continuous observation. Development
`/events` deliberately emits no Product rows.

### Pause, Resume and Cancel

```http
POST {apiBaseUrl}/product-runs/{runGroupId}/actions
Authorization: Bearer <current Runtime local sessionToken>
Content-Type: application/json
```

```json
{ "action": "PAUSE" }
```

Replace action with RESUME or CANCEL as needed. Body has exactly that one field.
Directory is optional on reads/actions; if supplied its encoding must be valid,
but no installed path/file is opened to monitor or cancel.

| Response | UI behavior |
| --- | --- |
| 202 + ProductSnapshot | Action accepted, still settling. Poll until the actual target status; do not treat 202 as completed pause/cleanup. |
| 200 + ProductSnapshot | Already achieved, or action has reached its supported idempotent target. |
| 409 `{error,snapshot}` | Conflicting pending action/state; render the safe snapshot. AUTHORIZATION_EXPIRED requires fresh reauthorization, not another ordinary Resume. |
| 404 | Unknown/cross-kind group. Reconcile selected run identity. |
| 500 / connection loss | Acceptance may already have happened. Reconcile the same group/action; do not automatically start a replacement run. |

Pause lets accepted work reach safe checkpoints and keeps authorization aging.
Resume preserves committed progress and variables while the grant still permits
work; it cannot clear budget/expiry holds. Cancel also works on a parked expired
live group, releases retained RAM, commits cancellation and keeps Runtime alive.
Owner UI shutdown still uses private process control and exits Runtime.

All errors are A6 with fixed safe messages and retryable=false for this flow.
Handle invalid public transport (400/413), local token (401), root/request
conflict or busy/unavailable session (409), invalid authorization/package/input
(422), persistence uncertainty (500), and disabled/unavailable Product execution
(503). Never parse private cryptographic findings from the error message.

Do not use Development reads/actions/history/artifact routes as a fallback:
Product identities return 404 there; a Development POST replay collision returns
409. Customer step/output/artifact inspection is not part of this API. Existing
Development monitoring and controls retain their behavior for Development runs.

## Renew Backend authorization

Backend supports `POST /execution-authorizations/{leaseFamilyId}/renew` under its
configured prefix. Use Customer Bearer, no local-directory header, and exactly
`{requestId, executionId, runtimeSessionId, currentLeaseId, sequence}`. Get the
family/current lease ID/sequence from the latest signed Backend grant you retain;
sequence is the current JSON integer, not the requested next version. This route
has its own permission. Keep the request ID and body fixed for lost-response retry.

A new grant returns 201, identical current replay returns 200. The wrapped data
contains requestId, executionId and `authorization: {lease, serverTime}` with no
key envelope. Preserve execution/package/session/key binding. On success retain
the new lease ID/sequence/deadlines. Do not replace replay's old base values;
use the latest base only for a new intentional renewal with a new request ID.
Early budget-driven renewal is allowed if both deadlines can advance. Current
access and exact Release eligibility are checked again. A stale base is 409
AuthorizationRequestConflict. Expired or nonadvancing deadlines are 409
ExecutionAuthorizationExpired; the latter can occur before local expiry at an
access cap. Retry 503 only within a bounded policy using the identical intent.

### Apply a renewed grant to Runtime

Obtain Backend renewal first, then probe the owned Runtime's authenticated
`runtime-info` before this separate local operation. Keep the same live process,
runGroupId and runtimeSessionId. No new package read, preparation, key envelope,
input collection or start request is needed. Runtime makes no Backend call.

```http
POST {apiBaseUrl}/product-runs/{runGroupId}/authorization/renew
Authorization: Bearer {localSessionToken}
Content-Type: application/json
```

```json
{
  "requestId": "<fresh fixed local submission UUID v4>",
  "runtimeSessionId": "<original prepared session UUID>",
  "authorization": {
    "lease": "<Backend data.authorization.lease>",
    "serverTime": "<Backend data.authorization.serverTime>"
  }
}
```

Send exactly these fields, no query, wrapper, envelope or Backend Bearer token.
The actual body limit is 32 KiB. The package-directory header is optional and
only normalized if supplied; a moved/removed installation does not block renewal.
Do not add package identity/hash, launcherVersion or devices to this request.

A new accepted grant and an exact saved current retry both return **200 OK**,
`Cache-Control: no-store`, and the bare object below:

```json
{
  "executionId": "<same runGroupId>",
  "state": "ACTIVE",
  "runtimeSessionId": "<same prepared session UUID>",
  "leaseFamilyId": "<same Backend family UUID>",
  "sequence": 2,
  "refreshAfter": "<signed UTC timestamp with milliseconds>",
  "expiresAt": "<signed UTC timestamp with milliseconds>"
}
```

This confirms authorization, not workflow completion or a Resume command. Use
Product snapshots to observe execution status. A user-paused group remains
PAUSED; only an authorization-budget hold may clear after original workers join,
fresh next-node budgets fit and required checkpoint writes are acknowledged.
A short extension can still leave the workflow held. Existing in-flight actions
retain their original timeout and are never replayed because of renewal.

Keep Backend renewal intent and Runtime submission intent separately in native
RAM. Freeze the local UUID, route, session and exact compact lease for retries.
Diagnostic serverTime may change without changing retry identity. Do not mint a
new local UUID on timeout, 503, connection loss or uncertain commit. Probe
readiness again, retry the saved submission and reconcile Product snapshots.
Keep the latest Backend-issued grant separate from the latest Runtime-accepted
view until local submission succeeds. Backend issuance alone grants no extra
execution time to the local owner.

An exact current receipt can return EXPIRED or ENDED after expiry, stop or
process replacement. It is history and never restores permission. A fresh local
UUID carrying the exact current grant records one no-op binding without resetting
timers. A superseded saved receipt conflicts. A later higher sequence may skip
intermediate grants if all signed bindings and advancing deadlines remain valid.

| Local result | Launcher behavior |
| --- | --- |
| 400 INVALID_REQUEST / 413 PAYLOAD_TOO_LARGE | Fix transport/body; unknown/duplicate fields, invalid IDs/timestamp and envelope are rejected. |
| 401 UNAUTHORIZED | Reconcile the actual owned Runtime and its current local credential. Never use Customer Bearer here. |
| 404 RESOURCE_NOT_FOUND | Unknown/Development target; reconcile selected Product run. |
| 409 IDEMPOTENCY_CONFLICT | UUID reused for changed route/session/token, or receipt superseded. Do not silently mutate or resend that intent with different data. |
| 409 RUNTIME_BUSY | Another renewal is still owned. Retain intent and retry after bounded reconciliation. |
| 409 AUTHORIZATION_EXPIRED | Old live grant reached hard expiry; renewal/ordinary Resume cannot revive it. Fresh-session recovery is a separate future integration. |
| 409 INVALID_EXECUTION_STATE | Fresh mutation targets ended work; display retained result. |
| 422 AUTHORIZATION_INVALID | Signed grant invalid, stale or bound to another identity/session/trust domain. Keep old deadline; show failure. |
| 503 INTERNAL_ERROR | Required subsystem/commit-to-live projection is temporarily unavailable. Bounded same-intent retry and readiness/snapshot reconciliation. |
| 500 PERSISTENCE_FAILED | Confirmed authority is uncertain; preserve intent, reconcile process/history and show failure. Do not assume an extended lifetime or start another run automatically. |

A real advancing renewal commits safe provenance, receipt and ACTIVE event
atomically, so its global watermark advances. Exact replay or same-grant no-op
adds no authorization event and resets no deadline. Do not infer acceptance from
cursor alone: reconcile the safe sequence/deadlines and the retained operation
identity. Authorization reads and Product SSE are available below; Launcher still
owns the Backend renewal scheduler and local submission.
Use [the existing renewal manual checks](protected_execution_manual_test.md#appendix-f-renew-authorization-and-apply-it-to-runtime)
for Postman requests, database evidence and acceptance on Linux and Windows.

## Reauthorize an expired live Product run

Use this only when the full Product snapshot reports PAUSED and authorization
EXPIRED in the **same still-owned Runtime process**. A budget hold before expiry
uses renewal instead. Ordinary Resume cannot restore expired permission.
Keep the original installed package available; a newer Release is not a substitute.
All local requests below use the current local Bearer, JSON, authenticated readiness
and `X-A2MaTeX-Package-Directory: encodeURIComponent(absoluteProductsRoot)`.

1. Generate a fixed preparation UUID and POST `/api/v1/product-sessions`:

```json
{
  "requestId": "<fresh preparation UUID>",
  "purpose": "REAUTHORIZE",
  "runGroupId": "<existing runGroup.id>",
  "package": {
    "packageRef": "<productId>/<installed filename>.a2m",
    "packageHash": "<original installed ZIP SHA-256>",
    "launcherVersion": "0.1.0"
  }
}
```

201 new / 200 identical pending replay returns the same PreparedSession shape as
START, but executionId is the existing group and previousLeaseFamilyId is non-null.
The fresh session expires after 300 seconds. 409 RUNTIME_BUSY means expiry/control
settlement is not ready; reconcile the snapshot before retrying. No new run starts.

2. With a **separate fixed Backend UUID**, POST `/execution-authorizations` using
the Backend access token. Send purpose REAUTHORIZE, the prepared executionId,
Product/Release/hash, fresh session/public key/thumbprint, previousLeaseFamilyId
only; do not include launcherVersion or local paths. The field names match the START authorization body
plus previousLeaseFamilyId. Forward values from the preparation, not old grants.
Backend returns 201 / 200 in its existing data wrapper. Keep the exact inner
`data.authorization` in native RAM, including the original keyEnvelope ciphertext.

3. With another fixed local UUID, POST
`/api/v1/product-runs/{runGroupId}/authorization/reauthorize`:

```json
{
  "requestId": "<fresh local submission UUID>",
  "runtimeSessionId": "<fresh prepared runtimeSessionId>",
  "authorization": {
    "lease": "<Backend data.authorization.lease>",
    "keyEnvelope": {
      "releaseId": "<prepared package.releaseId>",
      "algorithm": "RSA-OAEP-SHA256",
      "runtimeSessionId": "<fresh prepared runtimeSessionId>",
      "runtimeKeyThumbprint": "<fresh prepared runtimeKeyThumbprint>",
      "encryptedKey": "<original Backend data.authorization.keyEnvelope.encryptedKey>"
    },
    "serverTime": "<Backend data.authorization.serverTime>"
  }
}
```

The directory must match this preparation; it can differ from original admission
if it contains the exact same package. Never send devices, inputs or plaintext.
Success is **200 bare ProductSnapshot**, not AuthorizationView or a new admission.
The group/device IDs remain unchanged; session/sequence/deadlines advance. Runtime
keeps variables, outputs, retry/visit position and absolute delay deadlines in RAM.
It releases the expiry hold only when budgets permit, and preserves explicit user
Pause. One committed ACTIVE event precedes continuation; status events confirm Resume.

4. Continue the existing Product SSE observer from its **last processed cursor**.
Do not replace that cursor with the response snapshot cursor: continuation may
already have emitted messages. Update the native accepted-grant metadata and
resume the existing renewal scheduler; do not create a second observer/scheduler.

Lost response: retry the **exact original local submission** or reconcile safe
reads. Saved replay works after the preparation key is consumed or the file is
removed, and adds no event or dispatch. Backend may re-wrap a replayed key with
new OAEP ciphertext; that changed envelope conflicts under the same local UUID.
Do not regenerate payloads or UUIDs to conceal a conflict. Saved but superseded
receipts return 409 IDEMPOTENCY_CONFLICT.

Observe failures: 400 malformed/header mismatch, 401 local auth, 404 non-Product
or missing group, 409 state/session/busy/idempotency conflict, 413 body over 32 KiB,
422 invalid authorization/package, 503 settling/unavailable and 500 persistence
uncertainty. Reconcile 503/timeout before retrying: commit may have succeeded.
Cancel and owner exit still win; neither this API nor a saved receipt restores a
run after Runtime restart. History remains readable, unfinished runs are interrupted.

Backend may already have issued a grant that Runtime never accepted. If that
Backend grant is still unexpired, fresh reauthorization conflicts until it expires;
a higher sequence need not equal the locally accepted sequence plus one. Keep the
run parked and explain the wait, or let the user explicitly Cancel/start anew.
A consumed preparation whose load/commit failed needs fresh explicit preparation;
it cannot bypass Backend's unexpired-grant rule. Never loop on fresh request IDs.

For acceptance: let a short test grant expire during a loop or post-node delay;
reauthorize and confirm the same IDs, advancing session/sequence, one ACTIVE event
and no repeated completed action. Repeat while user-paused, replay after consumption,
change the root/ciphertext under the same UUID, and Cancel during acceptance.
Use an isolated test account/package and verify actual Linux/Windows hosts separately.

## Observe Product authorization and run messages

Use **one Product stream** for statuses, authorization signals and configured run
messages. Studio's `/events` is a separate Development surface and hides Product
rows. Check actual readiness before opening/reconnecting, use the current local
Bearer token in a native HTTP client, and close streams with the owner process.
No customer access token or token query parameter is accepted here.

### Read authorization

```http
GET {{apiBaseUrl}}/product-runs/{{runGroupId}}/authorization
Authorization: Bearer {{localSessionToken}}
```

No query, body or Last-Event-ID is accepted. The package-directory header is
optional and only normalized; it does not reopen a package. A successful 200 is
no-store and contains exactly:

```json
{
  "executionId": "11111111-1111-4111-8111-111111111111",
  "state": "RENEWAL_REQUIRED",
  "runtimeSessionId": "22222222-2222-4222-8222-222222222222",
  "leaseFamilyId": "33333333-3333-4333-8333-333333333333",
  "sequence": 1,
  "refreshAfter": "2026-12-06T12:00:00.000Z",
  "expiresAt": "2026-12-06T12:10:00.000Z"
}
```

404 means missing/Development identity. During publication, expiry settlement or
commit-to-live installation, 503 means the view is temporarily incoherent. Retry
the read with a bound after readiness reconciliation; do not create another run.
The bare object has **no cursor**. Use a full Product snapshot for replay repair.

### Open the stream in Postman or a native client

```http
GET {{apiBaseUrl}}/product-events
Authorization: Bearer {{localSessionToken}}
Accept: text/event-stream
Last-Event-ID: {{processedCursor}}
```

Use the exact Runtime `/api/v1` base from readiness. The response stays open with
200 text/event-stream; it does not wait for the workflow to finish. In Postman,
add the three headers above and Send. No body or query, including bare `?`.
Omit Last-Event-ID only for an intentionally live subscription; never send `0`.
For a newly admitted run use its **201 admission cursor**. For retained/current
state, render a full Product snapshot and subscribe after its cursor.

| Event | Safe payload and action |
| --- | --- |
| RUN_GROUP_STATE_CHANGED | `{status}`; refresh aggregate state when needed. |
| DEVICE_EXECUTION_STATE_CHANGED | `{status}` with optional fixed safe terminal `error`; map deviceExecutionId through the safe snapshot's devices. No node pointer. |
| PUBLISHER_MESSAGE | `{outcome,message}`, outcome SUCCESS or FAILURE; render as plain text with device identity. Equal text at different cursors represents separate outcomes. |
| AUTHORIZATION_RENEWAL_REQUIRED | `{authorization,reason}`; reason SCHEDULED or ATTEMPT_BUDGET. Deduplicate the current grant and schedule one Backend renewal intent. |
| AUTHORIZATION_STATE_CHANGED | The bare seven-field authorization object. ACTIVE is committed acceptance, EXPIRED means safe expiry settlement, ENDED means terminal authorization, not necessarily successful workflow completion. |

Frames carry `id: <cursor>`, `event: <type>` and one UTF-8 JSON `data:` line,
terminated by a blank line. Envelope fields are cursor/type/occurredAt/runGroupId/
payload, plus deviceExecutionId for device/message events. Process complete
frames only; store the cursor only after applying the frame. Use decimal strings
or BigInt, never JavaScript Number. Heartbeats are `: heartbeat` comments without
IDs/data, normally after 15 seconds of inactivity. A slow reader is disconnected.

A publisher message confirms only its configured final node outcome. It is
committed before a post-node delay completes and does not prove UI navigation or
business success. Query polls/retry attempts do not produce separate messages;
Check Element false is a normal successful query result. Read Text outputs,
selector IDs, variables, node/attempt IDs and raw errors stay private. Missing
configured text never hides failure or authorization status.

### Reconnect, renewal and UI state

1. Keep a processed cursor and a bounded message list (for example, the latest
   100 displayed entries). Deduplicate by cursor and route by runGroupId. A stream
   covers this process's Product runs; filter the selected run in native/UI state.
2. On transport loss, reconcile readiness/credentials and reconnect with bounded
   retry from that cursor. Reconnect never starts or resumes a workflow.
3. On 410 EVENT_CURSOR_EXPIRED, read a fresh full Product snapshot, show that older
   messages are unavailable, then reopen after its cursor. All persisted event
   types share a global 10,000-row window; visible ID gaps are normal. A snapshot
   repairs state, not pruned text. Do not promise an overnight message archive.
4. When active read returns 404, open live without Last-Event-ID, then reread
   active state once connected. During overlap buffer only a bounded batch;
   install the snapshot and apply frames above its cursor. Overflow restarts repair.
5. On REQUIRED, retain currentLeaseId/latest signed metadata from the Backend
   response: SSE intentionally does not contain the lease ID or signed grant.
   Call Backend using the customer credential, then submit its renewed lease to
   Runtime using the local credential and a separate fixed submission UUID.
   Replay must not schedule duplicate renewal requests. Events supplement native
   deadline scheduling; they are not guaranteed while disconnected.
6. ACTIVE never clears user Pause. EXPIRED cannot be revived by ordinary Resume
   or another renewal; show Reauthorize and Cancel once expiry settlement is coherent. ENDED stops renewal; use group/device status for the actual result.
7. After Runtime replacement obtain fresh readiness, credentials and snapshots.
   Old unfinished runs are interrupted; RAM variables/authority are not restored.

Before streaming: 400 invalid request/future cursor, 401 invalid local token,
410 expired cursor, 500 persistence/integrity failure, 503 unavailable subsystem.
After headers, a failure closes the stream; no JSON error is appended to its body.
A transient 503 following an accepted renewal/control does not prove the mutation
failed: reconcile the view and retry only the same intent where required.

## Existing run diagnostics

These APIs exist for admitted Development/test runs and retained engine data.
They are optional for this package/form handoff. They are not customer-safe
protected Product monitoring APIs. Keep workflow/node detail out of customer
Product screens and do not query Runtime SQLite directly.

### Development API and Production boundary

Studio owns plaintext validation, compilation and Test Run admission. Its
[Development start reference](managed_runtime.md#workflow-start-api) documents
`POST /runs`, 201 new admission, 200 saved replay and exact serial/input pairs.
Launcher must wait for protected package admission rather than extracting a
workflow or submitting an encrypted package through that route.

### Read progress and retained results

After native readiness, call active/by-ID with local Bearer and no body/query.
`GET /runs/active` returning 404 means idle. Preserve a known RunGroup ID to
read its terminal result later using the current owned session; a run in a
different Runtime state directory will not be present in this store.

Display authoritative group status/summary and per-device status/errors. The
GET returns the current snapshot immediately; it does not wait for completion
and is not SSE. `cursor` is an event position, not a node index. Never recreate a
start from `nextNodeId` or a retained snapshot.

Poll with at most one outstanding read per view and stop for a closed view or
confirmed terminal result. Keep the last displayed data separate from read
failure. Cancelling a GET does not cancel the workflow. Full response/error and
[Linux/Windows examples](managed_runtime.md#run-snapshot-apis) are shared, including
an [Android-free saved-result demo](managed_runtime.md#optional-saved-result-fixture-without-android).

### Run controls

`POST {apiBaseUrl}/runs/{runGroupId}/actions` takes exactly
`{"action":"PAUSE"}`, `{"action":"RESUME"}` or `{"action":"CANCEL"}`.
Use current local Bearer and JSON Content-Type after actual readiness. HTTP 202
means accepted/pending; 200 means achieved; 409 can include the authoritative
snapshot. Reconcile by snapshot and follow the
[control/retry guide](run_actions.md) for duplicate or lost responses.
Cancel keeps Runtime alive; it is not process shutdown.

<a id="saved-node-attempt-history--i1"></a>

### Saved node-attempt history

Take `deviceExecutionId` from the selected snapshot, then use the
[paged attempt API](managed_runtime.md#node-attempt-history-api). It returns
committed node attempts and outputs and needs no connected Android device.
Same-sequence status updates require overlapping refresh; its pagination is not
an event-stream cursor. Correlate by IDs and never guess device execution IDs.

### Screenshot artifacts

Take committed screenshot artifact IDs from attempt outputs, then call
`GET {apiBaseUrl}/artifacts/{artifactId}` through the authenticated native client.
The response is PNG bytes, not a local file path or Backend JSON wrapper.
Use the [artifact reference](managed_runtime.md#screenshot-artifact-download-api)
for retrieval/errors. Do not inspect artifact storage folders or send local
paths as artifact IDs.

<a id="continuous-execution-events--i4"></a>

### Continuous execution events

After actual readiness, open one native-owned `GET {apiBaseUrl}/events` with
current Bearer, `Accept: text/event-stream`, and optional positive decimal
`Last-Event-ID`. Send no query/body. Forward only safe decoded event data to UI.
This is the continuous stream; snapshot GETs remain ordinary requests.

Apply committed events by selected group/device correlation IDs, then save the
processed cursor as a string. Heartbeat comments are not execution progress.
Reconnect after the processed cursor; a pre-stream 410 requires snapshot repair
and reconnect after the repaired cursor. A broken stream alone is not proof of
workflow failure or Runtime death: check actual owned readiness before replacement.
Explicit owner shutdown suppresses reconnect/relaunch. Follow the
[SSE framing and recovery reference](managed_runtime.md#execution-event-stream).

The [combined engine walkthrough](../../../../a2matex-runtime/examples/h15/README.md)
can supply admitted test runs for diagnostics. It does not authorize customer
packages or close native Windows/Launcher UI acceptance.

## Manual checks and acceptance

There are two distinct checks. A fixture proves the local schema/form integration
without Backend or Android. A real eligible download proves Backend, storage,
installation and the Launcher UI/native bridge together. Record which check was
performed; an API success alone does not establish full Launcher integration.

### Prepare an isolated form test

Use the Runtime checkout's public test fixture. On Linux, from the Runtime
repository root:

```bash
PACKAGE_ROOT="$(xdg-user-dir DOCUMENTS)/a2matex/products"
PACKAGE_DIR="$PACKAGE_ROOT/11111111-1111-4111-8111-111111111111"
mkdir -p "$PACKAGE_DIR"
cp internal/platform/productpackage/testdata/j1-valid.a2m "$PACKAGE_DIR/package.a2m"
make build
./bin/a2matex-runtime
```

Leave the Runtime terminal running and open another terminal/Postman for requests.

For Windows, copy the same fixture as `package.a2m` into the Product UUID folder below the configured
native package root and launch the built `a2matex-runtime.exe`. Wait for ready and
read the standalone connection record using the
[Linux/Windows authentication instructions](local_authentication.md#2-find-the-connection-file).
Use a build whose reported version satisfies the manifest; the fixture requires
Runtime and Launcher versions at least `0.1.0`. A `0.0.0-dev` Runtime fails strict
compatibility. Shut down an app-owned Runtime before starting a standalone one.

For actual Launcher acceptance, use its managed child/private handoff instead
of this standalone launch. The fixture's encryption material is public test data;
it proves schema inspection, not real Backend download or execution authorization.

### Postman check on Linux or Windows

1. Install a valid package at `<root>/<productId>/<fileName>`, normally
   `<productId>/package.a2m`. Use a Runtime build whose `/runtime-info` version
   satisfies the manifest; `0.0.0-dev` cannot pass strict package compatibility.
2. Create local Postman variables `apiBaseUrl` and `sessionToken` from the two
   current connection-record fields. Create POST
   `{{apiBaseUrl}}/product-packages/input-schema`; the base already includes
   `/api/v1`. Select Bearer Token and set its Token field to `{{sessionToken}}`.
   First send authenticated GET `{{apiBaseUrl}}/runtime-info` with no body/query
   and confirm 200, then send the schema POST using that same session.
3. Copy the directory header and JSON body from the
   [schema request](#read-the-installed-packages-input-schema), substituting
   the installed reference and Launcher version. Postman must send JSON, not
   multipart, binary, query parameters or a ZIP upload.
4. Send: expect 200 and schema/identity/hash. Repeat: same data, no run created.
5. Remove Bearer: expect 401. Add `packageHash` to the body: expect 400. Select a
   missing filename: expect 404. Use a Launcher version below the package minimum:
   expect 422 incompatible. Test damaged ZIP contents only on a disposable copy:
   expect 422 validation failure.

The prepared public fixture returns the exact schema/hash shown in the
[schema success example](#read-the-installed-packages-input-schema).

### Linux request

Use `CONNECTION_FILE` from the
[Linux connection-file lookup](local_authentication.md#2-find-the-connection-file).
Load the values into this shell before sending the request; Runtime does not
export shell variables. Keep shell tracing off when handling credentials.

```bash
connection_values=$(python3 - "$CONNECTION_FILE" <<'PYTHON'
import json, sys
with open(sys.argv[1], encoding="utf-8") as file:
    connection = json.load(file)
print(connection["apiBaseUrl"])
print(connection["sessionToken"])
PYTHON
)
mapfile -t runtime_connection <<< "$connection_values"
API_BASE_URL="${runtime_connection[0]}"
SESSION_TOKEN="${runtime_connection[1]}"
PACKAGE_ROOT="$(xdg-user-dir DOCUMENTS)/a2matex/products"
PACKAGE_HEADER=$(python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$PACKAGE_ROOT")
curl --noproxy '*' --fail --silent --show-error --max-time 5 \
  --header "Authorization: Bearer $SESSION_TOKEN" \
  "$API_BASE_URL/runtime-info" >/dev/null &&
curl --noproxy '*' --request POST "$API_BASE_URL/product-packages/input-schema" \
  --header "Authorization: Bearer $SESSION_TOKEN" \
  --header 'Content-Type: application/json' \
  --header "X-A2MaTeX-Package-Directory: $PACKAGE_HEADER" \
  --data '{"packageRef":"11111111-1111-4111-8111-111111111111/package.a2m","launcherVersion":"0.1.0"}'
```

### Windows PowerShell request

Use `$ConnectionFile` from the
[Windows connection-file lookup](local_authentication.md#2-find-the-connection-file),
then read the current values explicitly. Resolve Documents through Windows:

```powershell
$Connection = Get-Content -LiteralPath $ConnectionFile -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
$ApiBaseUrl = $Connection.apiBaseUrl
$SessionToken = $Connection.sessionToken
$PackageRoot = Join-Path ([Environment]::GetFolderPath('MyDocuments')) 'a2matex\products'
$Headers = @{
  Authorization = "Bearer $SessionToken"
  'X-A2MaTeX-Package-Directory' = [Uri]::EscapeDataString($PackageRoot)
}
$Body = @{
  packageRef = '11111111-1111-4111-8111-111111111111/package.a2m'
  launcherVersion = '0.1.0'
} | ConvertTo-Json -Compress
Invoke-RestMethod -Method Get -Uri "$ApiBaseUrl/runtime-info" `
  -Headers @{ Authorization = "Bearer $SessionToken" } -ErrorAction Stop | Out-Null
Invoke-RestMethod -Method Post -Uri "$ApiBaseUrl/product-packages/input-schema" `
  -Headers $Headers -ContentType 'application/json' -Body $Body
```

These are equivalent requests. A Windows cross-build does not prove native
Windows/UNC or Launcher integration acceptance; run the Postman cases on that host.

### Launcher acceptance checklist

Run these cases through the actual Launcher UI/native bridge on Linux and Windows.
Use the public package fixture for isolated form tests and a real entitled
Backend download for download/install acceptance. A manual Runtime request alone
cannot close the Launcher acceptance cases. The public package covers string
and integer inputs. Use form-component fixtures for number/boolean/optional and
unsupported-schema cases; a valid Runtime response cannot contain an unsupported
schema. Use real Backend-issued packages for full download acceptance.

| Case | Expected observable result |
| --- | --- |
| Fresh install with valid entitlement | Backend metadata → storage download → exact saved length/hash → one active installation record with the chosen local filename; other Launcher files preserved. |
| Denied download or expired URL | Show denial, or obtain fresh metadata for URL expiry; no half-installed selection or forwarded application credentials. |
| Download cancel, wrong length/hash, disk failure | Candidate rejected/cleaned; previous active installation still selected and readable. |
| Replacement/activation failure | Old record/file stays active; an orphan candidate never becomes selected by folder scanning. |
| Optional update | Existing installed compatible Release remains usable for schema inspection until the user chooses replacement. |
| Open form with Runtime stopped | One managed child starts; authenticated readiness precedes inspection; returned schema renders correctly. |
| Concurrent opens / competing owner | Share one startup attempt; a conflicting owner yields Runtime already in use without stealing its process. |
| Four field types and optional values | Correct typed object; missing required, out-of-range and unsafe numbers fail inline; `0`/`false` survive and omitted fields stay absent. |
| Empty or unsupported schema | Empty object renders without controls; unsupported vocabulary is rejected visibly. |
| Switch Product/root during a delayed response | Previous success/error is ignored; no stale form or previous values appear for the new selection. |
| File changed since installation | Different returned digest invalidates the form without overwriting the stored download-verified hash or checking the newest Release. |
| Replace installed package | Old form/values are cleared; new form uses the newly activated identity. |
| Runtime restart / owner shutdown | Refresh credentials after restart; explicit shutdown does not cause background relaunch. |
| Public inspection only | No lease/session/run/ADB work; customer Run stays disabled. |

Record host, installed identities, safe HTTP status/error codes and observed UI
results. Exclude tokens, signed URLs and input values from screenshots/log exports.
Deliver the Launcher changes separately; this guide specifies the work and does
not claim it has been implemented or accepted.


## Run-message availability

Use [Product observation](#observe-product-authorization-and-run-messages) for
configured static outcome messages alongside status/authorization. Runtime support
is implemented; Launcher UI consumption/reconnect acceptance remains the Launcher
member's work. Never substitute Development `/events` or expose raw node details.

## Integration acceptance client

A Runtime-side client can exercise download, preparation, authorization, execution,
renewal, expiry/reauthorization, monitoring and owner cleanup without the Launcher
UI. Follow the [setup and usage guide](../../../../a2matex-runtime/examples/j15/README.md)
with dedicated test credentials and published test Releases. It is opt-in and
uses an isolated Runtime store. Controlled ADB never connects to a physical device.

The client does not replace Launcher acceptance for installation UI, account
changes, reconnect, native process management or actual Android observations.
See the [recorded evidence and remaining gates](../j_protected_execution/j15_results.md).
