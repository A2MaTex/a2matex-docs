# Manual test: run a protected Product from Postman

## Overview

This guide takes you from an installed `.a2m` Product package to visible actions
on an Android device. You will use **two separate servers**: Backend grants
permission and supplies an encrypted key; Runtime opens the package in RAM and
runs it on the selected device. Postman plays the role of Launcher for this test.
You do not need to edit Runtime code or manually decrypt anything.

```mermaid
sequenceDiagram
    participant T as Tester using Postman
    participant B as Backend
    participant R as Runtime on your computer
    participant A as Android device
    T->>B: Download an entitled Product package
    B-->>T: Package metadata and temporary download URL
    T->>R: Inspect installed package and prepare a session
    R-->>T: Session IDs and public encryption key
    T->>B: Authorize that exact session and package
    B-->>T: Signed lease and encrypted key envelope
    T->>R: Start with authorization and selected device inputs
    alt Accepted
        R->>A: Execute workflow actions
        T->>R: Poll progress or send Pause Resume Cancel
        R-->>T: Safe Product snapshot
    else Rejected
        R-->>T: Error with no partial execution
    end
    Note over T,R: Renewal and reauthorization are deferred
```

**Start with sections 1–7 to prove one successful run.** Then test replay and
controls in section 8, failures in section 9, and record results in section 10.
The appendices are for environment operators and deeper diagnosis; you do not
need to run their scripts to complete the normal path when setup is supplied.

| Go to | Use it for |
| --- | --- |
| [1. Before you start](#1-before-you-start) | Obtain the correct account, package and environment details. |
| [2. Start Runtime](#2-start-runtime-and-get-its-local-token) | Configure trust and ADB; obtain the current local token. |
| [3. Set up Postman](#3-create-the-postman-environment-and-requests) | Keep Backend and Runtime requests and tokens separate. |
| [4. Install and inspect](#4-sign-in-download-and-inspect-the-package) | Choose an eligible Release and read its required inputs. |
| [5. Prepare Android](#5-connect-android-and-prepare-your-input-values) | Confirm readiness and define what you expect to see. |
| [6. Run](#6-prepare-authorize-and-start-the-product) | Send the three time-sensitive requests consecutively. |
| [7. Observe](#7-observe-the-device-progress-and-saved-results) | Check Android, API progress and SQLite. |
| [8. Replay and controls](#8-test-replay-pause-resume-and-cancel) | Confirm no repeated dispatch and safe Pause/Resume/Cancel. |
| [9. Failures](#9-test-the-common-failure-cases) | Check rejection and learn how to recover. |
| [10. Acceptance](#10-record-acceptance-and-clean-up) | Record evidence and stop the test safely. |
| [Renew authorization](#appendix-f-renew-authorization-and-apply-it-to-runtime) | Obtain Backend renewal, apply it locally, then observe deadlines, replay and Pause behavior. |
| [Appendices](#appendix-a-operator-setup-and-isolated-signing-tools) | Operator setup, SQL, signature verification and advanced cases. |

**Manual acceptance is pending until you run it.** Existing controlled Linux
agent tests do not prove your real Backend, downloaded package, Android device
or native Windows behavior. Product monitoring here uses polling. Backend renewal
and Runtime renewal submission are available in Appendix F; reauthorization
and Product SSE remain unavailable.
The [Launcher integration guide](launcher.md#current-api-inventory) defines the
client integration contract.

## 1. Before you start

### Understand the names you will copy

| Name | What it means in this test |
| --- | --- |
| Product / Release | The item you can use and the exact published version you downloaded. |
| Package root / packageRef | The computer's products directory and a relative `<productId>/<filename>.a2m` path beneath it. |
| Local token | Runtime's password for its local HTTP API; changes when Runtime restarts. |
| Customer token | Backend login token proving which user is requesting access. |
| Prepared session | A temporary RAM record in the current Runtime, including a private RSA key. Its public key and IDs go to Backend. |
| Lease / key envelope | Backend's signed permission and the Release key encrypted for this Runtime session. Copy them; do not modify or decrypt them yourself. |
| Execution ID / run group ID | One run across the selected devices. The prepared executionId becomes runGroup.id after admission. |
| Request ID | A UUID retained for retrying one operation. Preparation, authorization and start use three different IDs. |

### Obtain these items from the team

| Required item | How to know it is ready |
| --- | --- |
| Backend address | Running test Backend URL including its actual API prefix; DB/Redis and authorization signing are configured. |
| Test Customer | Login credentials, active Customer membership, access to the test Product, and permissions for download/entitlements/authorization. |
| Real built Release | Published `.a2m` package, matching wrapped content key, compatible Launcher/Runtime versions and a workflow with visible device effects. |
| Public trust | Backend's active signing key ID and complete Ed25519 PUBLIC KEY PEM, or a prepared Runtime configuration containing them. |
| Runtime build | Build supporting Product sessions, protected runs and controls, running on the same computer as Postman and ADB. |
| Android / ADB | A running device or emulator and the absolute path to the host's adb executable. Android must be ready for the workflow's expected actions. |
| Tools | Postman desktop, Node.js for UUIDs/path encoding; DataGrip for saved-state acceptance. Go is needed only when building Runtime. |

If the Customer, permissions or Release are missing, ask the environment owner to
complete [Appendix B](#appendix-b-operator-account-permission-and-release-checks).
If signing/trust is missing, use [Appendix A](#appendix-a-operator-setup-and-isolated-signing-tools).
Those are setup tasks; guessing IDs or running fixture JSON does not create a
real entitled Product. Preserve the existing Backend MASTER_KEY: it opens the
already-published Release keys.

Create a local test directory outside Git for runtime.json, saved requests,
responses and acceptance.md. Linux example: `$HOME/.local/state/a2matex/manual-auth-test`.
Windows example: `%LOCALAPPDATA%\a2matex\manual-auth-test`. Keep saved tokens,
authorization responses and any signing secrets private. The files below are
readable test evidence, not files Runtime automatically creates for you.

## 2. Start Runtime and get its local token

### 2.1 Configure the exact Backend trust and ADB executable

Create runtime.json in your test directory. Replace the placeholders with the
actual Backend signing ID/public PEM and your ADB path. JSON uses `\n` inside
the public-key string; do not paste a PRIVATE KEY into this file.

```json
{
  "production": {
    "authorization_enabled": true,
    "verification_keys": {
      "<exact-active-kid>": "<complete PUBLIC KEY PEM with JSON-escaped newlines>"
    },
    "clock_skew": "30s"
  },
  "adb": {
    "executable_path": "/home/dino/Documents/platform-tools/adb"
  }
}
```

That ADB path is a Linux example. On Windows replace its value with your native
absolute path, such as `C:/Users/Admin/Documents/platform-tools/adb.exe`; forward
slashes avoid JSON backslash escaping. Do not copy another user's directory.
If the team supplied runtime.json, check/add its adb.executable_path before use.
Runtime's RSA key is generated later; it is different from this Ed25519 trust.

### 2.2 Start the process and leave its terminal open

If Studio/Launcher already owns Runtime, stop it through that app before launching
a standalone test instance. From the Runtime repository on Linux:

```bash
make build
./bin/a2matex-runtime --config "$HOME/.local/state/a2matex/manual-auth-test/runtime.json"
```

For a supplied Windows build, open PowerShell in its installation directory:

```powershell
$TestDirectory = Join-Path $env:LOCALAPPDATA 'a2matex\manual-auth-test'
.\a2matex-runtime.exe --config (Join-Path $TestDirectory 'runtime.json')
```

Adjust the config path if you chose another directory. Use a numeric Runtime
version compatible with the Release; make build embeds the Makefile VERSION.
Wait for `product_sessions` component readiness, the HTTP listen address and
`runtime_ready`. Invalid enabled trust must fail before readiness. Fix startup
errors here before trying API requests. The config contains the ADB path because
starting a built binary does not inherit Makefile run-target settings.

### 2.3 Open the connection file and copy two values

In another terminal on Linux, locate and open Runtime's connection file:

```bash
if [[ ${XDG_RUNTIME_DIR:-} = /* && -d ${XDG_RUNTIME_DIR:-} ]]; then
  CONNECTION_FILE="$XDG_RUNTIME_DIR/a2matex/runtime-connection.json"
elif [[ ${XDG_CONFIG_HOME:-} = /* ]]; then
  CONNECTION_FILE="$XDG_CONFIG_HOME/a2matex/runtime/runtime-connection.json"
else
  CONNECTION_FILE="$HOME/.config/a2matex/runtime/runtime-connection.json"
fi
nano "$CONNECTION_FILE"
```

On Windows, use a second PowerShell window:

```powershell
$ConnectionFile = Join-Path $env:LOCALAPPDATA 'A2MaTeX\Runtime\runtime-connection.json'
notepad $ConnectionFile
```

Copy apiBaseUrl to RUNTIME_BASE_URL and sessionToken to LOCAL_TOKEN in Postman.
apiBaseUrl already ends in `/api/v1`. Runtime creates this file for a direct
launch; you do not create its token yourself. Managed Launcher launches hand
credentials privately to their owner instead; see [local authentication](local_authentication.md).
If you restart Runtime, reread the file and prepare a new session: old private
sessions are gone, even if you saved their public responses.

## 3. Create the Postman environment and requests

### 3.1 Create one local environment

Create and select an environment named **Protected Product local test**. Add
these variables. Fill known values now; fill response-derived values when the
walkthrough tells you to. Keep credentials in local values and out of exports.

| Variable | Set from |
| --- | --- |
| BACKEND_BASE_URL | Team's Backend base plus prefix, e.g. `http://127.0.0.1:3000/api/v1`; use its actual port. |
| RUNTIME_BASE_URL | Current connection file's apiBaseUrl, e.g. `http://127.0.0.1:6810/api/v1`. |
| LOCAL_TOKEN | Current connection file's sessionToken. |
| BACKEND_CUSTOMER_TOKEN | Login response data.accessToken in section 4. |
| PRODUCT_ID / RELEASE_ID | Your entitled test Product and exact downloaded Release. |
| PACKAGE_HASH | That Release's download metadata, checked against local bytes/inspection. |
| PACKAGE_REF | `<PRODUCT_ID>/package.a2m`, or its actual renamed basename. No Release folder. |
| PACKAGE_DIRECTORY_ENCODED | Encoded absolute products root, generated below. |
| LAUNCHER_VERSION | Actual compatible Launcher version, e.g. `0.1.0`. |
| DEVICE_SERIAL | READY entry's exact adbSerial in section 5. |
| PREPARE_REQUEST_ID / AUTH_REQUEST_ID / START_REQUEST_ID | Three distinct fixed UUID v4 values generated below. |
| EXECUTION_ID / RUNTIME_SESSION_ID / RUNTIME_PUBLIC_KEY / RUNTIME_KEY_THUMBPRINT | Preparation response in section 6.1. |
| RUN_GROUP_ID | Start response runGroup.id in section 6.3. |
| USER_ID / BACKEND_ADMIN_TOKEN | Only for optional operator/DB checks; User.id and authorized Admin token. |

Generate three IDs by running this command three times and assigning one output
to each of the three request-ID variables:

```bash
node -e "console.log(require('node:crypto').randomUUID())"
```

Keep each value fixed when retrying that operation. Do not put `{{$guid}}` in
request bodies: each Send would otherwise become a new intent.

Generate the directory header value by replacing the example root with yours:

```bash
node -e "console.log(encodeURIComponent(process.argv[1]))" "/home/dino/Documents/a2matex/products"
```

Windows PowerShell example:

```powershell
node -e "console.log(encodeURIComponent(process.argv[1]))" 'C:\Users\Admin\OneDrive\Documents\a2matex\products'
```

Copy the printed text into PACKAGE_DIRECTORY_ENCODED. It identifies the **products
root**, not its Product subdirectory or package file. Encode once; spaces must
be `%20`, not `+`. Use the actual Windows Documents location, including OneDrive
when redirected. PACKAGE_REF supplies the Product folder and filename separately.

### 3.2 Save the requests before starting the timed exchange

Create two folders in a Postman collection: **Backend** and **Runtime**. Set
folder Authorization to Bearer Token `{{BACKEND_CUSTOMER_TOKEN}}` and
`{{LOCAL_TOKEN}}` respectively. Requests inherit from their folder except login
and the signed download URL, which use **No Auth**. The Token field contains the
variable only; Postman adds `Bearer` itself. Avoid duplicate Authorization headers.

| Save as | Server / method / path | Body | Package-directory header |
| --- | --- | --- | --- |
| B1 Login | Backend POST `/auth/login` | Section 4.1 JSON | No |
| B2 My access | Backend GET `/entitlements/me` | None | No |
| B3 Download metadata | Backend GET `/products/{{PRODUCT_ID}}/package-download?releaseId={{RELEASE_ID}}` | None | No |
| B4 Authorize | Backend POST `/execution-authorizations` | Section 6.2 JSON | No |
| B5 Renew Backend grant | Backend POST `/execution-authorizations/{{LEASE_FAMILY_ID}}/renew` | Appendix F JSON | No |
| R1 Ready | Runtime GET `/runtime-info` | None | No |
| R2 Inspect | Runtime POST `/product-packages/input-schema` | Section 4.3 JSON | Yes |
| R3 Refresh devices | Runtime POST `/devices/refresh` | **None** | No |
| R4 Prepare | Runtime POST `/product-sessions` | Section 6.1 JSON | Yes |
| R5 Start | Runtime POST `/product-runs` | Section 6.3 JSON | Yes |
| R6 Progress | Runtime GET `/product-runs/{{RUN_GROUP_ID}}` | None | No |
| R7 Active | Runtime GET `/product-runs/active` | None | No |
| R8 Action | Runtime POST `/product-runs/{{RUN_GROUP_ID}}/actions` | Section 8 JSON | No |

Each path is appended to that server's base URL. For JSON requests select
**Body → raw → JSON** and use Content-Type application/json. For requests marked
None select **Body → none**, with no stray `{}`. Send no query parameters except
the download metadata releaseId shown above. Add
`X-A2MaTeX-Package-Directory: {{PACKAGE_DIRECTORY_ENCODED}}` only where marked Yes.
There are no required Postman scripts: copy fields manually as described below.

Send **R1 Ready** now. Expect 200 and a compatible numeric runtimeVersion. If you
see 401, reread the current local token; if the connection fails, check Runtime's
terminal and base URL. Do not move on until this works.

## 4. Sign in, download and inspect the package

### 4.1 Sign in and select the exact Product and Release

In Postman send to the actual configured Backend prefix:

```http
POST {{BACKEND_BASE_URL}}/auth/login
Content-Type: application/json
```

```json
{
  "account": "<real test account email or username>",
  "password": "<real test account password>"
}
```

Copy `data.accessToken` into BACKEND_CUSTOMER_TOKEN manually. Do not use the
Runtime local token. Obtain an Admin token separately only if fixture setup needs
access/permission changes. An Admin-only account does not satisfy active Customer
membership just because it has route permission.

Send **B2 My access**, `GET {{BACKEND_BASE_URL}}/entitlements/me`, using
BACKEND_CUSTOMER_TOKEN. Choose the test Product with effective ACTIVE access.
Set PRODUCT_ID and the team's eligible published RELEASE_ID. The older installed
Release may be valid; you do not have to substitute the newest releaseId.
If no entitled built Release is available, stop and use Appendix B with the
operator rather than guessing IDs. Backend authorization needs the exact
Release's matching content key as well as a downloadable file.

### 4.2 Download and install

Send **B3 Download metadata** with Customer Bearer:

```http
GET {{BACKEND_BASE_URL}}/products/{{PRODUCT_ID}}/package-download?releaseId={{RELEASE_ID}}
```

Expect 200. Backend wraps the metadata in data/statusCode. Confirm
`data.package.productId`, releaseId and packageHash match your selected row.
Set PRODUCT_ID, RELEASE_ID and PACKAGE_HASH from data.package.
Keep fileName, packageSizeBytes, downloadUrl and expiresAt together.

Open the returned downloadUrl as a separate Postman request with **No Auth**,
no local-directory header and no inherited collection Authorization. Send and
download the bytes before that URL expires. Do not save JSON error text as a2m.

Install as:

| Host | Default local target |
| --- | --- |
| Linux | `/home/dino/Documents/a2matex/products/<PRODUCT_ID>/package.a2m` |
| Windows | `<actual Windows Documents>\a2matex\products\<PRODUCT_ID>\package.a2m` |

Use the actual redirected Documents location, including OneDrive when applicable.
Keep Backend's original fileName in your test notes; a local rename to package.a2m
does not change the bytes/hash. Other Launcher files may exist beside it.

Check exact downloaded byte length and lowercase SHA-256:

```bash
wc -c /absolute/path/to/package.a2m
sha256sum /absolute/path/to/package.a2m
```

```powershell
(Get-Item -LiteralPath 'C:\actual\path\package.a2m').Length
(Get-FileHash -LiteralPath 'C:\actual\path\package.a2m' -Algorithm SHA256).Hash.ToLowerInvariant()
```

Expected: length equals packageSizeBytes; hash equals that Release's packageHash.
Do not unzip/repack the download to fix a mismatch. Redownload or resolve the
selected Release/storage data. The encrypted package remains encrypted on disk.

### 4.3 Inspect the installed package

Send **R2 Inspect**:

```http
POST {{RUNTIME_BASE_URL}}/product-packages/input-schema
Authorization: Bearer {{LOCAL_TOKEN}}
Content-Type: application/json
X-A2MaTeX-Package-Directory: {{PACKAGE_DIRECTORY_ENCODED}}
```

```json
{
  "packageRef": "{{PACKAGE_REF}}",
  "launcherVersion": "{{LAUNCHER_VERSION}}"
}
```

Expect 200 with bare `{package,inputSchema}` and no-store. Match returned Product,
Release, version and hash to the actual download. Copy the returned hash to
PACKAGE_HASH; if it differs from the selected Backend Release, stop and reconcile
the installation instead of continuing with mixed identities.

**Stop here if** download hash, inspection identity or schema does not match.
The subsequent preparation must use this same root, reference, Release and hash.

## 5. Connect Android and prepare your input values

### 5.1 Confirm that ADB and Runtime see the same device

With the device/emulator running, use the same ADB executable configured in
runtime.json. Linux example:

```bash
"$HOME/Documents/platform-tools/adb" devices -l
```

Windows PowerShell example:

```powershell
& 'C:\Users\Admin\Documents\platform-tools\adb.exe' devices -l
```

For an already-running Waydroid with network ADB enabled, connect its current IP
first if it is absent: `adb connect <current-Waydroid-IP>:5555` using that same
executable. Replace the placeholder; a bare `5555` is a port, not a device serial.

Send **R3 Refresh devices**, `POST {{RUNTIME_BASE_URL}}/devices/refresh`, with
local Bearer and **no body/query**. Expect 200 with a devices array containing
your selected device's adbSerial and status READY. Copy that exact adbSerial
into DEVICE_SERIAL, including IP and port for network ADB. `GET /devices` alone
only returns the last inventory and does not refresh it.

If ADB lists a device but Runtime does not, first check Runtime's configured
adb.executable_path, refresh again and inspect its safe error log. If ADB itself
has no device, fix the emulator/ADB connection before continuing. One Waydroid
instance does not provide two independent Android devices.

### 5.2 Write down the expected actions and typed inputs

Ask the test Product's publisher what this Release should do and which screen to
start on. Record the expected sequence in acceptance.md **before** running it.
An observable example is an app opening, a 5-second Delay, a tap at a known item
and a screenshot. That example must actually be implemented by the chosen
Release; it is not injected by the API. For Pause/Resume/Cancel choose a Release
with a long enough Delay, such as 15–30 seconds, to operate the controls.

Read R2 Inspect's inputSchema. Prepare typed inputs for each device. For example,
**only if this actual schema defines packageName as a string and stepDelayMs as
a number**, the device entry could use:

```json
{
  "adbSerial": "{{DEVICE_SERIAL}}",
  "inputs": {
    "packageName": "org.lineageos.jelly",
    "stepDelayMs": 1000
  }
}
```

Replace example names/values with your Product's schema and the device's actual
installed package. Use `{}` only when that schema allows empty input. Coordinates,
app names and URLs are controlled by the published workflow and its declared
inputs; do not add arbitrary fields and expect nodes to use them.

Before proceeding: keep Android visible, confirm no other Runtime group is active,
and save the request templates R4/B4/R5 with the chosen device inputs. Optional
DataGrip users should take the [SQLite baseline](#c1-runtime-sqlite-before-start)
now, before preparation. The normal API/device path can be exercised without SQL;
full saved-state acceptance includes the later database checks.

## 6. Prepare, authorize and start the Product

**Send R4 → B4 → R5 consecutively in the same running Runtime.** Preparation
lasts 300 seconds; the Backend lease has its own deadline. A restart destroys the
private prepared session. Do not pause here to configure tools, write scripts or
inspect DB tables. If an unused session expires, begin a fresh explicit test
intent with three new request IDs. For a lost response to an admitted start,
retain its START_REQUEST_ID and follow section 8's replay rule instead.

### 6.1 R4 Prepare: create the Runtime session

Save the exact request as prepare-session.json, then paste it into Postman:

```http
POST {{RUNTIME_BASE_URL}}/product-sessions
Authorization: Bearer {{LOCAL_TOKEN}}
Content-Type: application/json
X-A2MaTeX-Package-Directory: {{PACKAGE_DIRECTORY_ENCODED}}
```

```json
{
  "requestId": "{{PREPARE_REQUEST_ID}}",
  "purpose": "START",
  "package": {
    "packageRef": "{{PACKAGE_REF}}",
    "packageHash": "{{PACKAGE_HASH}}",
    "launcherVersion": "{{LAUNCHER_VERSION}}"
  }
}
```

Use Body → raw → JSON, no query parameters. Expect **201 Created** with nine
public fields: requestId, purpose, executionId, runtimeSessionId, runtimePublicKey,
runtimeKeyThumbprint, previousLeaseFamilyId, package and expiresAt.

Save the actual response as prepared-session.json. Manually copy:

| Postman value | Exact response source |
| --- | --- |
| EXECUTION_ID | executionId |
| RUNTIME_SESSION_ID | runtimeSessionId |
| RUNTIME_PUBLIC_KEY | runtimePublicKey, the complete Base64 string |
| RUNTIME_KEY_THUMBPRINT | runtimeKeyThumbprint |

Check requestId/purpose, the exact package identity/hash, two different UUID v4
IDs, explicit previousLeaseFamilyId null and a near-future UTC expiresAt. Runtime
Base64 key output must not be confused with PEM trust in runtime.json.

**Observe:** no Android action, no Runtime SQLite count/row change and no Backend
authorization family yet for EXECUTION_ID. The private RSA key/capture is pending
only in the current Runtime process. Do not restart it before Backend authorization in 6.2.

**Optional quick preparation replay:**

Probe authenticated readiness again and resend the **same** preparation body/root.
Expect **200 OK** with identical public JSON, key, IDs and expiresAt. This does not
extend the 300-second pending lifetime, measured from the original reservation.
Complete the following Backend exchange promptly; use fresh explicit preparation
if your session expires while you are examining data.

### 6.2 B4 Authorize: ask Backend for permission and an encrypted key

Use a **different** AUTH_REQUEST_ID. Save the following resolved body to
authorize-start.json; replace variable values through manual copy from the actual
preparation. No Postman environment script is required.

```http
POST {{BACKEND_BASE_URL}}/execution-authorizations
Authorization: Bearer {{BACKEND_CUSTOMER_TOKEN}}
Content-Type: application/json
```

```json
{
  "requestId": "{{AUTH_REQUEST_ID}}",
  "purpose": "START",
  "executionId": "{{EXECUTION_ID}}",
  "productId": "{{PRODUCT_ID}}",
  "releaseId": "{{RELEASE_ID}}",
  "packageHash": "{{PACKAGE_HASH}}",
  "runtimeSessionId": "{{RUNTIME_SESSION_ID}}",
  "runtimePublicKey": "{{RUNTIME_PUBLIC_KEY}}",
  "runtimeKeyThumbprint": "{{RUNTIME_KEY_THUMBPRINT}}",
  "previousLeaseFamilyId": null
}
```

No directory header, packageRef, launcherVersion, userId, inputs or device list
is sent to Backend. It takes userId from authentication. Expect **201** and:

```json
{
  "data": {
    "requestId": "<AUTH_REQUEST_ID>",
    "executionId": "<EXECUTION_ID>",
    "authorization": {
      "lease": "<compact signed lease>",
      "keyEnvelope": {
        "releaseId": "<RELEASE_ID>",
        "algorithm": "RSA-OAEP-SHA256",
        "runtimeSessionId": "<RUNTIME_SESSION_ID>",
        "runtimeKeyThumbprint": "<RUNTIME_KEY_THUMBPRINT>",
        "encryptedKey": "<512-character standard Base64 ciphertext>"
      },
      "serverTime": "<Backend UTC time>"
    }
  },
  "statusCode": 201
}
```

Check HTTP status **and** statusCode, no-store, matching request/execution IDs and
the envelope's Release/session/thumbprint. Save the **whole actual response** as
authorization.json. An eligible older installed Release is acceptable; do not
replace it with currentReleaseId or a newer hash during this request.

If this returns 503 while download/inspection work, inspect the Backend's safe
operation/reason log: disabled signing, unavailable reservation/DB, missing key
material or an incompatible MASTER_KEY are different setup failures. Do not keep
changing request IDs to bypass an unexplained failure. A failure after reservation
may leave a RESERVED receipt until its 60-second ownership deadline; it must not
leave a newly committed family. Inspect the scoped receipt before retrying the
same request; do not delete rows to clear it.

Continue immediately to R5 Start in 6.3. Save detailed Backend diagnostics for
Appendices C–D. Copy data.authorization as one complete object, including its
keyEnvelope and serverTime; Backend data/statusCode wrappers are not part of
the Runtime start body.

### 6.3 R5 Start: execute on the selected device

Probe `GET {{RUNTIME_BASE_URL}}/runtime-info` using LOCAL_TOKEN first. Then send:

```http
POST {{RUNTIME_BASE_URL}}/product-runs
Authorization: Bearer {{LOCAL_TOKEN}}
Content-Type: application/json
X-A2MaTeX-Package-Directory: {{PACKAGE_DIRECTORY_ENCODED}}
```

```json
{
  "requestId": "{{START_REQUEST_ID}}",
  "runtimeSessionId": "{{RUNTIME_SESSION_ID}}",
  "authorization": {
    "lease": "<copy authorization.json data.authorization.lease>",
    "keyEnvelope": {
      "releaseId": "<copy envelope releaseId>",
      "algorithm": "RSA-OAEP-SHA256",
      "runtimeSessionId": "<copy envelope runtimeSessionId>",
      "runtimeKeyThumbprint": "<copy envelope runtimeKeyThumbprint>",
      "encryptedKey": "<copy envelope encryptedKey>"
    },
    "serverTime": "<copy data.authorization.serverTime>"
  },
  "devices": [
    { "adbSerial": "{{DEVICE_SERIAL}}", "inputs": {} }
  ]
}
```

Save the resolved body as start-product.json. Replace the empty inputs object
with the typed values prepared in section 5.2. Copy the whole inner Backend
authorization object if easier; do not copy its surrounding data/statusCode.
For multiple devices add one `{adbSerial,inputs}` per selected device, with no
duplicate serial. Save the resolved request locally for exact retry.

Expected: **201 Created promptly**, Cache-Control no-store and ProductSnapshot.
Copy runGroup.id to RUN_GROUP_ID; it must equal prepared-session.executionId.
All selected device identities appear in selection order. A very short workflow
may already be terminal; 201 does not mean the request stays open until completion.
Watch the selected Android device for the actual action and any workflow delays.

**What each successful request proves:** preparation creates RAM material but
no run; authorization creates Backend records but no Android action; protected
start admits the run and hands it to the execution engine. A 201 from Backend
alone does not mean the device has executed anything.

## 7. Observe the device, progress and saved results

### 7.1 Watch Android and poll the Product API

Send **R6 Progress**:

```http
GET {{RUNTIME_BASE_URL}}/product-runs/{{RUN_GROUP_ID}}
Authorization: Bearer {{LOCAL_TOKEN}}
```

Send it repeatedly while the workflow runs; a one-second interval is convenient
for this manual test. It returns immediately without waiting for completion.
This endpoint is normal JSON, not SSE. You can also send **R7 Active** with no
body/query to find the current active Product group.

| Observe | Expected |
| --- | --- |
| Android UI | Matches the action sequence recorded in section 5.2 on the selected device. |
| runGroup.id | Equals the prepared EXECUTION_ID and stays the same across polls/replay. |
| runGroup.status | Progresses toward SUCCEEDED, or FAILED with a safe device error; short runs may finish before the first poll. |
| runGroup.summary | Total equals selected devices; status counts reflect their execution. |
| deviceExecutions | Contains the exact selected adbSerial values and each device's status/timestamps. |
| cursor | A committed-event cursor, not a percentage or a count of nodes; it can change as work progresses. |
| authorization.state | Live authorization state while active; ENDED when execution is terminal. ENDED alone does not imply success. |
| Public response | No nextNodeId, workflow/node configuration, output values, lease or key. |
| R7 Active after completion | 404; retained R6 Progress by ID still returns 200. |

Do not accept a changed status alone as proof of device behavior. Watch Android
and compare it with the known workflow. If the first R5 response is 200 rather
than 201, you may have replayed an old run; inspect its ID/timestamps and the
START_REQUEST_ID before expecting new actions.

### 7.2 Open Runtime SQLite in DataGrip

Use the same OS account/configuration as the running Runtime. The default file is:

| Host | SQLite file |
| --- | --- |
| Linux | `${XDG_STATE_HOME:-$HOME/.local/state}/a2matex/runtime/execution.sqlite3` |
| Windows | `%LOCALAPPDATA%\A2MaTeX\Runtime\execution.sqlite3` |

In DataGrip add a **SQLite** data source, choose that existing file and connect.
Do not create a second empty database or open a smoke-test store. Leave Runtime's
WAL/SHM files beside it. Use read-only SELECTs; refresh query results while running.
An overridden state directory changes the path; see the
[storage specification](../d_persistence/d1_sqlite_schema.md).

Replace the placeholder with RUN_GROUP_ID copied from Postman:

```sql
SELECT id, request_id, execution_kind, status, created_at, finished_at
FROM run_groups WHERE id = '<RUN_GROUP_ID>';

SELECT * FROM product_run_provenance WHERE run_group_id = '<RUN_GROUP_ID>';

SELECT id, adb_serial, status, next_node_id
FROM device_executions WHERE run_group_id = '<RUN_GROUP_ID>'
ORDER BY admission_ordinal;
```

Expect exactly one PRODUCT group, one matching provenance row and one execution
per selected device. request_id is START_REQUEST_ID; provenance contains the
matching Product/Release/session/family and package hash. Device rows should reach
the same terminal result as R6 Progress. Preparation/Backend issuance alone did
not create these rows; R5 Start did. See [Appendix C](#appendix-c-read-only-database-evidence)
for attempt/artifact SQL and Backend authorization-family/replay observations.
Screenshots create artifact rows only if this published workflow captures them.

Internal SQLite can contain node IDs/checkpoints and results; these are not
exposed through the safe Product HTTP response. No full IR, key, compact lease,
envelope, full variable/input map or graph-free continuation is persisted here.

## 8. Test replay, Pause, Resume and Cancel

### 8.1 Replay the admitted start

Resend **the saved R5 Start body** using the same START_REQUEST_ID and original
encoded package root. Expect **200**, the same runGroup.id and retained/current
snapshot. Watch Android: replay must not cause a second dispatch. No duplicate
group/provenance should appear. A running group can naturally advance between
reads, so identical status/cursor values are not required.

If the first start response was lost or snapshot retrieval failed, retry this
same saved start intent. Do not generate a new start ID to resolve an uncertain
outcome. A deliberate second execution is different: wait until Runtime is idle,
create three fresh request IDs, and repeat R4 → B4 → R5.

Preparation replay is different from start replay: its 200 replay is valid only
while that session is still pending; after consumption it is not a way to launch
another run. Backend B4 replay before grant expiry returns 200 with the same
lease/family/deadlines; serverTime and randomized envelope bytes may differ.

### 8.2 Pause and Resume a deliberately slow run

Start a fresh intent using a Release with enough Delay to send controls. During
RUNNING, send **R8 Action**:

```http
POST {{RUNTIME_BASE_URL}}/product-runs/{{RUN_GROUP_ID}}/actions
Authorization: Bearer {{LOCAL_TOKEN}}
Content-Type: application/json
```

```json
{ "action": "PAUSE" }
```

Expect **202** while the request settles, or **200** if the target is already
achieved. Poll R6 until group/device statuses confirm PAUSED. An accepted action
may finish first; once PAUSED is confirmed, the next node must not begin. Record
the checkpoint/action count from DataGrip if available.

Change the body to `{"action":"RESUME"}`. Expect 202/200 and poll for work to
continue. The grant must still be usable. Verify that completed Android actions
are not repeated and outputs/variables remain available. Pausing does not stop
the lease clock. A hold caused by authorization budget/expiry cannot be cleared
by an ordinary Resume in this initial-grant scope.

### 8.3 Cancel a fresh active or paused run

Before a slow run finishes, send R8 with:

```json
{ "action": "CANCEL" }
```

Expect 202 while stopping or 200 when cancellation is already achieved. Poll until
the group reaches CANCELLED, assuming it did not finish before your action.
No later workflow action should execute. The retained result remains readable;
R7 Active becomes 404 and R1 Ready must still work. Repeat Cancel on the cancelled
group: expect 200 without another dispatch. To check resource cleanup, start a
new explicitly prepared/authorized run and confirm it is admitted normally.

If the workflow reaches a terminal state before Pause/Cancel, repeat with a
fresh intent and a longer workflow. Do not label a terminal-state conflict as a
failed Pause/Cancel implementation. A 202 response alone is not proof that the
requested state has been reached.

## 9. Test the common failure cases

Run each negative case separately, starting from a successful baseline. Restore
the request after each edit. Use dedicated test access/data. Failures in the
fresh start pipeline may retire the session; do not assume it remains reusable.
After fixing a failed authorization/input/device case, prepare and authorize a
fresh explicit intent. Saved admission replay still uses the original start ID.

| Test | What to change | Expected and how to recover |
| --- | --- | --- |
| Runtime authentication | Remove local Bearer or use Customer Bearer on R1. | 401; restore current LOCAL_TOKEN. No new session/run. |
| Strict request | Add unknown productId/runtimeIr to R5, add query parameters, or send `{}` on R3. | 400; fix request shape/body. |
| Missing local package | R2/R4 with a safe nonexistent basename. | 404; check actual root/Product folder/filename. |
| Preparation hash | Fresh R4 with packageHash set to 64 zeros. | Generic 422; restore exact inspected hash and use a new preparation intent. |
| Customer access | B4 with a dedicated Customer lacking Product access. | Backend denial; no new committed family/run. Operator fixes test access through its normal API. |
| Session/signature binding | Separate fresh intent; alter one authorization binding in R5. | Generic 422 AUTHORIZATION_INVALID or 409 unavailable session; no Android action/partial run. |
| Required input missing | Separate fresh intent; omit a required typed input from R5. | Generic 422 VALIDATION_FAILED; fix inputs and prepare fresh. |
| Device unavailable | Separate fresh intent; include a nonexistent serial with the ready serial. | Whole selection rejected; ready device must not execute. Refresh and prepare fresh. |
| Runtime busy | Start a second fresh intent while a Product is running/paused. | 409 RUNTIME_BUSY; no second admitted group. Finish/cancel the active group first. |
| Saved request root changes | Replay admitted R5 ID with another valid normalized root. | 409 IDEMPOTENCY_CONFLICT; existing run unchanged. |

For privacy, expiry, concurrency, pending-session lifetime, owner-loss/crash and
shutdown acceptance, use [Appendix E](#appendix-e-advanced-failure-and-lifecycle-cases).
Those checks remain part of the full manual acceptance coverage; keep their
Pass/Fail/Not run status distinct from the first successful-run result.

## 10. Record acceptance and clean up

Record results in acceptance.md without tokens, private keys, compact leases or
envelopes. Suggested table:

| Check | Evidence to record | Result |
| --- | --- | --- |
| Environment/data | Host/build, Backend base/prefix, safe User/Product/Release IDs and package hash; applied migration checked. | Pending |
| Installed package | Download length/hash match; inspection identity/schema match. | Pending |
| Preparation | 201 then identical 200; stable IDs/key/deadline; local token belongs to the owned/current process. | Pending |
| Authorization | 201/201 then 200/200; matching public bindings, no-store and valid public signature. | Pending |
| Backend renewal | Appendix F: 201 advancing grant, 200 exact replay, one family and RENEW receipt; also verify local 200 acceptance, later Runtime dates and preserved user Pause. | Pending |
| PostgreSQL | One family, sequence 1, one COMMITTED receipt, correct links, null reservation ownership and stable replay deadlines. | Pending |
| Runtime SQLite | Unchanged by preparation/issuance; after start, one PRODUCT group/provenance and selected device/attempt/artifact rows match sections 6–7. | Pending |
| Protected execution | 201 start, expected Android actions, final safe snapshot and matching saved state; no workflow/key/lease disclosure. | Pending |
| Start replay | 200 same group for saved start ID, with no additional dispatch caused by replay. | Pending |
| Controls | Pause reaches a safe boundary, Resume preserves progress, Cancel releases work and Runtime stays usable. | Pending |
| Privacy and stopping | Development reads/history/artifacts/SSE hide Product details; expiry and owner stop/crash follow Appendix E. | Pending |
| Mandatory failures | Wrong auth, strict body, hash mismatch, changed retained requests and duplicate START conflict. | Pending |
| Lifetime | Pending expiry, owner shutdown/replacement and old-token rejection. | Pending |
| Conditional cases | Permission/access mutation, concurrency, short-grant expiry and older Release; mark unavailable fixtures as Not run with reason. | Pending |
| Hosts | Linux result and separate native Windows result; cross-build is not a Windows manual pass. | Pending |

The end-to-end manual check passes when download/inspection → real preparation →
Backend authorization → protected start produces the expected Android actions
and saved state, replay does not redispatch, controls preserve progress, and
mandatory rejection/privacy checks pass. Record preparation/authorization and
protected execution results separately within this single acceptance record;
a pass for the former alone does not close the execution gate. Mark conditional
cases honestly; do not describe an unexecuted edge case or Windows host as passed.
Run the permission/access cases before enabling the integrated Launcher path.

Finish by closing the owned Runtime normally and stopping the optional local
Backend helper with its terminal. Restore only the dedicated test permissions/
access/package filenames you deliberately changed, through their normal APIs.
Do not delete authorization families, reset the database, remove Runtime SQLite
or change MASTER_KEY to clean up a test. Remove optional test signing secrets and
saved live authorization payloads when the isolated environment no longer needs
them. Normal history and receipt-retention policies remain in effect.

**Completion covers preparation, Backend authorization and protected execution**
only for the hosts and cases actually tested. Record Backend renewal separately
using Appendix F, including local installation and actual execution observations.
Fresh reauthorization, Product SSE and full Launcher UI integration require their
later acceptance checks.

## Appendix A. Operator setup and isolated signing tools

Use this appendix only if the environment is not already configured. A tester
with an existing Backend and supplied public trust can skip directly to section
2. Do not rotate a shared deployment's signing identity as part of a manual test.

### A.1 Check Backend migration and key roles

From the Backend repository:

```bash
npx prisma migrate status --config prisma7.config.ts
```

The reviewed `20261126155128_add_execution_authorization` migration must already
be applied. If pending, have the operator handle deployment separately. Do not
reset the database or change MASTER_KEY for this test. Runtime applies its own
embedded migrations when opening its execution store during startup.


There are three separate keys in this flow:

| Key | Owner and use |
| --- | --- |
| Ed25519 signing pair | Backend keeps the private key; Runtime is configured with its public key and exact kid. Signs/verifies leases. |
| Runtime RSA pair | Runtime generates a fresh pair during preparation. Only its public key is returned. Backend encrypts the Release content key for it. |
| Release content key | Already belongs to the published Release and is wrapped using the environment's MASTER_KEY. No key is generated for it during this test. |

### A.2 Use the existing issuer public key

Obtain the Backend's exact active signing kid and Ed25519 SPKI PUBLIC KEY PEM.
Create runtime.json as shown in section 2.1, including the host's ADB path. Keep
the private signing key in Backend; Runtime receives only public verification
trust. This signing key is different from Runtime's session RSA public key.

Backend must have `EXECUTION_AUTHORIZATION_ENABLED=true`, an active
EXECUTION_LEASE_SIGNING_KEY_ID present in EXECUTION_LEASE_SIGNING_KEYS, and its
existing valid application configuration. Normal defaults are 1,800-second leases
and a 600-second renewal lead. This guide does not need renewal to be implemented.

### A.3 Optional isolated issuer: create a signing pair

Use this only when creating a disposable/local test issuer. It changes signing
identity for the Backend process you start; it is not a rotation procedure for
an existing shared deployment. Otherwise use A.2.

Save this readable script as `prepare-test-trust.mjs` in your test directory:

```javascript
import assert from 'node:assert/strict';
import { mkdirSync, existsSync, writeFileSync } from 'node:fs';
import { resolve, join } from 'node:path';
import { generateKeyPairSync, createPrivateKey, createPublicKey, randomUUID } from 'node:crypto';

const directory = resolve(process.argv[2]);
const fresh = process.argv[3] === 'new';
mkdirSync(directory, { recursive: true, mode: 0o700 });
const runtimeFile = join(directory, 'runtime.json');
const backendFile = join(directory, 'backend-signing-env.json');
assert(!existsSync(runtimeFile), 'Choose a directory without an existing runtime.json');
let kid, privateKey;
if (fresh) {
  assert(!existsSync(backendFile), 'Do not overwrite existing signing settings');
  kid = 'manual-' + randomUUID();
  ({ privateKey } = generateKeyPairSync('ed25519'));
  const settings = {
    EXECUTION_AUTHORIZATION_ENABLED: 'true',
    EXECUTION_LEASE_SIGNING_KEY_ID: kid,
    EXECUTION_LEASE_SIGNING_KEYS: JSON.stringify({
      [kid]: privateKey.export({ format: 'pem', type: 'pkcs8' }),
    }),
    EXECUTION_LEASE_DURATION_SECONDS: '1800',
    EXECUTION_LEASE_RENEWAL_LEAD_SECONDS: '600',
  };
  writeFileSync(backendFile, JSON.stringify(settings, null, 2) + '\n', { flag: 'wx', mode: 0o600 });
} else {
  kid = process.env.EXECUTION_LEASE_SIGNING_KEY_ID;
  const keys = JSON.parse(process.env.EXECUTION_LEASE_SIGNING_KEYS || '{}');
  assert(kid && keys[kid], 'Supply the actual issuer signing environment');
  privateKey = createPrivateKey(keys[kid]);
}
assert.equal(privateKey.asymmetricKeyType, 'ed25519');
const publicKey = createPublicKey(privateKey).export({ format: 'pem', type: 'spki' });
writeFileSync(runtimeFile, JSON.stringify({ production: {
  authorization_enabled: true, verification_keys: { [kid]: publicKey }, clock_skew: '30s',
} }, null, 2) + '\n', { flag: 'wx', mode: 0o600 });
console.log('Public Runtime configuration:', runtimeFile);
console.log('Signing kid:', kid);
console.log(fresh ? 'Private Backend overrides created locally; do not print them.' : 'Existing signing identity preserved.');
```

Run it with your real absolute paths. Linux example:

```bash
node /home/dino/.local/state/a2matex/manual-auth-test/prepare-test-trust.mjs /home/dino/.local/state/a2matex/manual-auth-test new
```

Windows example:

```powershell
node C:\Users\Admin\AppData\Local\a2matex\manual-auth-test\prepare-test-trust.mjs C:\Users\Admin\AppData\Local\a2matex\manual-auth-test new
```

Expected: runtime.json with public trust, and backend-signing-env.json with the
matching private settings. The script prints paths/kid only, never the private key.

The script also supports `existing` instead of `new` when the real issuer signing
environment is supplied. From the Backend directory, if those settings live in
its local `.env`, Node's `--env-file=.env` can load them for that invocation.
This derives only runtime.json; do not run it against an unrelated environment
and assume the resulting public key matches the server you are testing.

After generation, add the actual adb.executable_path to runtime.json as in
section 2.1 before launching Runtime; the helper generates public trust only.

### A.4 Start the isolated Backend

Skip this subsection when the deployment owner already configured the running
Backend. For the optional new-key path, save `start-test-backend.mjs` locally:

```javascript
import { readFileSync } from 'node:fs';
import { spawn } from 'node:child_process';

const settings = JSON.parse(readFileSync(process.argv[2], 'utf8'));
const allowed = new Set([
  'EXECUTION_AUTHORIZATION_ENABLED', 'EXECUTION_LEASE_SIGNING_KEY_ID',
  'EXECUTION_LEASE_SIGNING_KEYS', 'EXECUTION_LEASE_DURATION_SECONDS',
  'EXECUTION_LEASE_RENEWAL_LEAD_SECONDS',
]);
if (Object.keys(settings).some(key => !allowed.has(key))) throw new Error('Unexpected override key');
const child = spawn(process.execPath, ['--import', 'tsx', 'src/main.ts'], {
  stdio: 'inherit', env: { ...process.env, ...settings },
});
child.on('error', () => { console.error('Backend launch failed'); process.exitCode = 1; });
child.on('exit', code => { process.exitCode = code ?? 1; });
```

From **the Backend repository directory**, stop its prior local API process and
run the helper with absolute paths to itself and backend-signing-env.json:

```text
node <test-directory>/start-test-backend.mjs <test-directory>/backend-signing-env.json
```

Replace the path placeholders; on Windows use native paths and quote paths with
spaces. Normal Backend `.env`/environment still provides DB, Redis, MASTER_KEY and
other application settings. Only the five signing settings above are overridden;
no `.env` is edited. Wait for the Backend startup message and note its actual
host, port and API prefix. A startup signing/configuration failure must be fixed
before continuing.

## Appendix B. Operator account, permission and Release checks

### B.1 Account identity

Use the Customer login from section 4.1. An Admin-only account does not satisfy
Customer membership. For operator/DB evidence, obtain the actual User.id:

In DataGrip's **Backend PostgreSQL** connection, select the test User ID:

```sql
SELECT id, username, email, status, "deletedAt"
FROM "User"
WHERE email = '<real test account email>';
```

Use User.id as USER_ID. Profile.id returned by a profile endpoint is a different
identity and must not substitute for it. No live IDs are embedded in this guide;
all angle-bracket placeholders must be replaced with your selected data.

### B.2 Route permissions

The Customer token's active role must have at least the permissions used below:

| Method | Permission path, with the actual Backend prefix |
| --- | --- |
| GET | `/api/v1/entitlements/me` |
| GET | `/api/v1/products/:productId/package-download` |
| POST | `/api/v1/execution-authorizations` |

`/api/v1` is an example, not a hardcoded Backend requirement. In DataGrip:

```sql
SELECT r.id AS "roleId", r.name AS "roleName", r.status AS "roleStatus",
       p.id AS "permissionId", p.method, p.path
FROM "UserRole" ur
JOIN "Role" r ON r.id = ur."roleId"
JOIN "RolePermission" rp ON rp."roleId" = r.id AND rp."deletedAt" IS NULL
JOIN "Permission" p ON p.id = rp."permissionId" AND p."deletedAt" IS NULL
WHERE ur."userId" = '<USER_ID>'::uuid
  AND ur."deletedAt" IS NULL
  AND r."deletedAt" IS NULL
ORDER BY r.name, p.path, p.method;
```

Also confirm undeleted ACTIVE CUSTOMER membership; current membership is checked
independently of permission. A multi-role user may have one role selected in its
access token, so DB membership alone does not prove the token's route access.

If the route row is missing, have the authorized operator run the existing
permission seed in the chosen test environment. That seed is a **database write**,
not a required command to rerun on every test. Then use existing Admin role
management: GET `/roles/{customerRoleId}/permissions`, merge the required IDs with
the current list, and PUT the **complete** `{permissionIds:[...]}` list to that
same endpoint. Do not send only the new ID and accidentally remove other grants.
Use the normal API so permission caches are invalidated, then sign in again.

### B.3 Entitlement and built Release

Send `GET {{BACKEND_BASE_URL}}/entitlements/me` with Customer Bearer. Choose a
Product whose effective access is ACTIVE. If there is no suitable access, an
authorized Admin can use a dedicated on-sale test Product and:

```http
POST {{BACKEND_BASE_URL}}/admin/entitlements/grant
Authorization: Bearer {{BACKEND_ADMIN_TOKEN}}
Content-Type: application/json
```

```json
{
  "customerId": "{{USER_ID}}",
  "productId": "{{PRODUCT_ID}}",
  "expiresAt": "<future UTC timestamp comfortably beyond this test>",
  "reason": "Preparation and authorization manual acceptance"
}
```

Use a bounded future expiry such as tomorrow; do not accidentally grant permanent
access with null. This changes real access in the selected test database. Reuse
existing access when possible and do not edit Entitlement rows directly.

This read-only query finds candidate Releases and shows key **sizes**, not keys:

```sql
SELECT e.id AS "entitlementId", e."startsAt", e."expiresAt",
       p.id AS "productId", p.name, p.status AS "productStatus",
       r.id AS "releaseId", r.version, r."packageHash", r."packageStaticId",
       octet_length(r."wrappedKey") AS "wrappedKeyBytes",
       octet_length(r."contentKeyNonce") AS "contentKeyNonceBytes", r.algorithm
FROM "Entitlement" e
JOIN "User" u ON u.id = e."customerId"
JOIN "Product" p ON p.id = e."productId"
JOIN "ProductRelease" r ON r."productId" = p.id
WHERE u.id = '<USER_ID>'::uuid
  AND u.status = 'ACTIVE' AND u."deletedAt" IS NULL
  AND e.status = 'ACTIVE' AND e."revokedAt" IS NULL
  AND e."startsAt" <= clock_timestamp()
  AND (e."expiresAt" IS NULL OR e."expiresAt" > clock_timestamp())
  AND p."deletedAt" IS NULL AND p.status <> 'SUSPENDED'
  AND r.status = 'PUBLISHED' AND r."disabledAt" IS NULL
  AND r."publishedAt" IS NOT NULL
  AND r."packageHash" IS NOT NULL AND r."packageStaticId" IS NOT NULL
ORDER BY p.id, r."publishedAt" DESC;
```

Select one row with wrappedKeyBytes **48**, contentKeyNonceBytes **12** and
algorithm **AES-256-GCM**. Copy productId, releaseId and packageHash. A query row
does not prove the storage object exists or that MASTER_KEY can open the wrapped
key; download and authorization below exercise those dependencies. An eligible
older Release is valid even if Product.currentReleaseId points elsewhere.

If no complete published Release exists, finish the existing publish/build flow
for the test Product first. Do not fabricate ProductRelease/package/key rows or
use repository golden fixture IDs as live database identities.

Return to section 4 once the Customer and exact Product/Release are ready.

## Appendix C. Read-only database evidence

### C.1 Runtime SQLite before start

Open the actual Runtime store using section 7.2's paths. Capture these counts
before preparation, after Runtime startup recovery. Leave the WAL/SHM files in
place and use read-only queries.

```sql
SELECT 'run_groups' AS name, COUNT(*) AS rows FROM run_groups
UNION ALL SELECT 'device_executions', COUNT(*) FROM device_executions
UNION ALL SELECT 'node_attempts', COUNT(*) FROM node_attempts
UNION ALL SELECT 'execution_events', COUNT(*) FROM execution_events
UNION ALL SELECT 'artifacts', COUNT(*) FROM artifacts;
```

Save counts and selected retained rows. Keep Runtime idle for this baseline.
Preparation and Backend issuance should leave it unchanged; protected start
creates new rows. Recovery may change old unfinished rows at startup, which is
why the baseline is taken after readiness.

### C.2 Runtime attempts and artifacts after start

After the group/provenance/device queries in section 7.2, inspect attempts and
artifacts using the same RUN_GROUP_ID:

```sql
SELECT n.id, n.sequence, n.node_id, n.attempt_number, n.status
FROM node_attempts n JOIN device_executions d ON d.id = n.device_execution_id
WHERE d.run_group_id = '<RUN_GROUP_ID>' ORDER BY d.admission_ordinal, n.sequence;

SELECT a.id, a.media_type, a.byte_length, a.width, a.height
FROM artifacts a JOIN node_attempts n ON n.id = a.attempt_id
JOIN device_executions d ON d.id = n.device_execution_id
WHERE d.run_group_id = '<RUN_GROUP_ID>';
```

Expect one PRODUCT group and one matching provenance row: Product/Release/version,
package and IR hashes, root fingerprint, session/family/sequence and grant times.
The group ID is the prepared executionId. Existing attempt records progress only
for the selected devices; screenshot records appear only if that workflow captures
one. The internal database can contain checkpoint node IDs/results; the customer
HTTP projection must not expose them. No IR, key, lease, full input/variable map
or continuation columns were introduced.

### C.3 Backend issuance and replay

In DataGrip's Backend datasource, run these **SELECT-only** queries:

```sql
SELECT id AS "leaseFamilyId", "executionId", "userId", "productId", "entitlementId",
       "productReleaseId", "packageHash", "runtimeSessionId", "runtimeKeyThumbprint",
       "currentLeaseId", sequence, "signingKeyId", "issuedAt", "refreshAfter", "expiresAt"
FROM "ExecutionLease"
WHERE "executionId" = '<EXECUTION_ID>'::uuid;

SELECT id, "userId", "requestId", operation, state,
       ("ownerToken" IS NULL) AS "ownerReleased", "reservedUntil",
       "leaseFamilyId", "leaseId", "retainUntil"
FROM "ExecutionAuthorizationRequest"
WHERE "userId" = '<USER_ID>'::uuid AND "requestId" = '<AUTH_REQUEST_ID>'::uuid;
```

After the first success expect:

| Observation | Expected |
| --- | --- |
| Family rows for executionId | Exactly one; sequence 1; IDs/hash/session/thumbprint match preparation/claims. |
| Request receipt | Exactly one for userId/requestId; operation START; state COMMITTED. |
| Receipt ownership | ownerReleased true and reservedUntil null. |
| Cross-links | receipt.leaseFamilyId = family.id; receipt.leaseId = family.currentLeaseId = signed claims.leaseId. |
| Times | issuedAt < refreshAfter < expiresAt; receipt.retainUntil = family.expiresAt + 300 seconds. |
| SQLite | Preparation and Backend issuance alone do not change the baseline. After protected start, expect the Product records described in section 7; no compact lease/key/envelope is stored. |

Resend the identical Backend request before grant expiry. Expect **HTTP 200 /
statusCode 200**, the same compact lease, same family/grant IDs, sequence and
deadlines, and no new family/receipt. serverTime may change. encryptedKey may
change because RSA-OAEP uses fresh randomness; compare bindings, not ciphertext.

A lease family remains retained business data after expiry. Request receipts are
temporary and may be removed by the configured cleanup job after retainUntil.
Do not expect an expired family to disappear or manually delete it to reuse an
old executionId. Each intentional new run gets a fresh preparation/execution ID.

## Appendix D. Optional public-signature diagnostics

After submitting the protected start, inspect the saved public responses. This
helper checks that the saved grant is still unexpired at verification time; a
late expiry assertion does not invalidate an earlier successful start. If testing
a fresh unused grant, prepare the helper before requesting authorization and run
it promptly. Never edit signed claims to rerun it.

Decoding a JWT-shaped string alone does not verify its signature. Save this
optional readable `verify-public-grant.mjs` in the test directory:

```javascript
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { createHash, verify } from 'node:crypto';

const read = file => JSON.parse(readFileSync(file, 'utf8'));
const config = read(process.argv[2]);
const prepared = read(process.argv[3]);
const response = read(process.argv[4]);
const expectedUserId = process.argv[5];
const result = response.data;
assert(result && [200, 201].includes(response.statusCode));
assert.equal(result.executionId, prepared.executionId);
const authorization = result.authorization;
const parts = authorization.lease.split('.');
assert.equal(parts.length, 3);
const header = JSON.parse(Buffer.from(parts[0], 'base64url').toString('utf8'));
const claims = JSON.parse(Buffer.from(parts[1], 'base64url').toString('utf8'));
assert.equal(header.alg, 'EdDSA');
assert.equal(header.typ, 'a2matex-execution-lease+jws');
const publicKey = config.production.verification_keys[header.kid];
assert(publicKey, 'Lease kid is not configured in this Runtime trust file');
assert(verify(null, Buffer.from(parts[0] + '.' + parts[1]), publicKey,
  Buffer.from(parts[2], 'base64url')), 'Lease signature did not verify');
const hash = createHash('sha256').update(Buffer.from(prepared.runtimePublicKey, 'base64')).digest('hex');
assert.equal(hash, prepared.runtimeKeyThumbprint);
for (const [field, expected] of Object.entries({
  executionId: prepared.executionId, runtimeSessionId: prepared.runtimeSessionId,
  runtimeKeyThumbprint: prepared.runtimeKeyThumbprint, userId: expectedUserId,
  productId: prepared.package.productId, releaseId: prepared.package.releaseId,
  packageHash: prepared.package.packageHash,
})) assert.equal(claims[field], expected, 'Claim mismatch: ' + field);
assert.equal(claims.sequence, 1);
assert.equal(claims.issuedAt, claims.notBefore);
assert(claims.notBefore < claims.refreshAfter && claims.refreshAfter < claims.expiresAt);
assert(Math.floor(Date.now() / 1000) < claims.expiresAt, 'Lease has already expired');
const envelope = authorization.keyEnvelope;
assert.equal(envelope.algorithm, 'RSA-OAEP-SHA256');
assert.equal(envelope.releaseId, prepared.package.releaseId);
assert.equal(envelope.runtimeSessionId, prepared.runtimeSessionId);
assert.equal(envelope.runtimeKeyThumbprint, prepared.runtimeKeyThumbprint);
assert.equal(Buffer.from(envelope.encryptedKey, 'base64').length, 384);
console.log('PASS: public signature, trust kid, initial sequence and preparation/customer/package/envelope bindings');
console.log(JSON.stringify({ executionId: claims.executionId, leaseFamilyId: claims.leaseFamilyId,
  leaseId: claims.leaseId, sequence: claims.sequence,
  refreshAt: new Date(claims.refreshAfter * 1000).toISOString(),
  expiresAt: new Date(claims.expiresAt * 1000).toISOString() }, null, 2));
```

Run with the four real file/identity arguments; quote paths with spaces:

```text
node <test-directory>/verify-public-grant.mjs <test-directory>/runtime.json <test-directory>/prepared-session.json <test-directory>/authorization.json <USER_ID>
```

Expected: PASS and safe execution/family/grant IDs plus deadlines. This is an
offline observation helper, not a substitute for Runtime's full J6 validator.
Check host clock synchronization if fresh grants appear expired/future-dated;
do not widen expiry grace or edit signed claims to make them pass.

The helper cannot open the envelope: Runtime's RSA private key remains in RAM.
Successful issuance proves Backend could open its wrapped content key and encrypt
an envelope; J7 unit/integration checks prove its crypto format. Live Runtime
lease acceptance/decryption is observed through the protected start in section 6.3.
There is no key-export, session-lookup or decrypt HTTP endpoint to call here.

## Appendix E. Advanced failure and lifecycle cases

Run these after the normal flow. Each table states its own replay/fresh-intent
requirements. Use a separate test process/configuration for disruptive cases;
record unavailable fixtures/hosts as Not run with a reason.

### E.1 Runtime preparation and owner lifetime

Duplicate your baseline Postman requests before editing them. Except where a row
explicitly tests replay, use a fresh PREPARE_REQUEST_ID for each negative case.
Keep one known-good prepared session for the happy path and restore each edited
field/header before the next case.

| Case | Exact action | Expected behavior and evidence |
| --- | --- | --- |
| Missing/wrong local token | Remove Bearer or use Backend token. | 401 UNAUTHORIZED; no preparation/key/SQLite change. |
| Bad strict body | Add inputs or productId; send runGroupId:null with START; duplicate a root/package key. | 400 INVALID_REQUEST; no successful session. |
| Bad root/reference | Remove/duplicate the directory header; use relative directory or `<product>/<release>/package.a2m`. | 400; no escaping filesystem access or path detail in response. |
| Missing package | Use a fresh ID and a safe nonexistent basename. | 404 RESOURCE_NOT_FOUND; no Backend family. |
| Hash mismatch | Fresh ID, same file, hash set to 64 zeros. | 422 VALIDATION_FAILED; generic Product message; no successful pending session. |
| Changed retained intent | Same successful prepare ID, change valid launcherVersion or normalized root. | 409 IDEMPOTENCY_CONFLICT; original pending reply still replays unchanged. |
| Busy resources | In an isolated child, prepare four distinct valid sessions without starting runs; request a fifth. | 409 RUNTIME_BUSY; no device limit is involved. An existing pending replay still returns 200. Restart that test child or wait for expiry before the next scenario. |
| In-progress retry | Send identical preparation concurrently in two tabs. | First successful creation is 201; competing call may be 409 RUNTIME_BUSY or 200 if the first already published. Never two new identities for the retained intent. |
| Pending expiry | Prepare a separate session, wait beyond 300 seconds, replay its ID/body in the same child. | 409 AUTHORIZATION_SESSION_UNAVAILABLE; no lifetime extension or replacement key. |
| Failed-intent replay | Repeat the same ID that failed package verification. | Retained failed intent is unavailable, not a new prepare attempt. Use fresh explicit intent after fixing selection. |
| Replay after pathname disappears | For an unused test package/session, temporarily rename package.a2m, then repeat the pending prepare. | 200 original result without reopening the file. Restore the filename afterward. New preparation for the missing path is 404. |
| REAUTHORIZE now | Fresh ID, purpose REAUTHORIZE and a valid runGroupId. | 409 INVALID_EXECUTION_STATE with the absent live source. SQLite PAUSED does not enable it. |
| Disabled preparation | Separate Runtime launched with authorization_enabled false. | Valid preparation request is 503 INTERNAL_ERROR; inspection and Runtime Info remain usable. |
| Invalid enabled trust | Separate config with enabled true but invalid/missing key material. | Startup fails before readiness; it does not become an unsigned/disabled success. |
| Owner exit/restart | Stop standalone Runtime with Ctrl+C, or close the managed owner through its UI/owner channel; then start a fresh child. | Old local token is 401; old private session is gone. New explicit intent creates different IDs/key. No restart-and-resume is claimed. |

Test consumed material through the protected start in section 6.3; no separate
session consume/delete endpoint exists. Do not confuse the 300-second pending
session TTL with the Backend grant lifetime: Backend can issue based on public
bindings even after the private Runtime session disappeared. The protected-start
API enforces actual live-session ownership; a saved admission replays by start ID.

### E.2 Backend eligibility, concurrency and trust

For each row note whether it reuses a committed request or starts a fresh case.
For fresh negative cases use new request/execution IDs from a separate real
Runtime preparation when possible. Inspect **scoped** rows, not global table
counts that other testers may change.

| Case | Request/data setup | Expected result / persisted effect |
| --- | --- | --- |
| Missing/invalid customer token | Baseline body, remove/wrong Backend Bearer. | 401; no authorization payload or family for the fresh execution. |
| Missing route permission | Dedicated Customer context without this permission; valid body. | 403 before issuer work; no family. Restore via normal role-management API, not direct SQL/cache edits. |
| Customer/access denial | Dedicated inactive/non-Customer account, or Customer without usable access to the selected Product. | 403 Error.ExecutionAuthorizationDenied; no newly committed family. |
| Bad schema | Add packageRef/userId, omit previousLeaseFamilyId, or use non-v4 UUID. | 422 validation; no successful grant. |
| Bad public key/thumbprint | Fresh case, keep a valid-looking 64-hex thumbprint that differs from the actual public key, or pass invalid RSA/SPKI. | 422 Error.InvalidRuntimePublicKey; no family. |
| Wrong exact package | Fresh case, valid Product/Release but wrong 64-hex packageHash. | 404 Error.ProductPackageUnavailable; no family. A foreign/disabled/nonpublished Release is also unavailable. |
| Changed committed request | Reuse successful AUTH_REQUEST_ID/userId; change runtimeSessionId to another valid UUID or another valid body field. | 409 Error.AuthorizationRequestConflict; original family/receipt and sequence unchanged. |
| New START for same execution | New AUTH_REQUEST_ID but original already-issued EXECUTION_ID. | 409 conflict, not a second family. A reusable/expired family is not recreated under START. |
| Identical concurrent request | Two identical sends for one fresh intent. | At most one family/committed receipt. Competing response may be 503 unavailable while reserved, or 200 replay after commit. Retry identical body after the winner finishes. |
| Revocation before replay | On a dedicated test Product/access only, Admin revokes that Customer's entitlement after a successful issue, then repeat the original body. | 403 denial; existing family remains retained and unchanged, but no fresh authorization response is returned. Restore test access through the normal grant API. |
| Issuer unavailable | Separate Backend process/config with issuer disabled or broken dependency. | Disabled issuer returns 503 Error.ExecutionAuthorizationUnavailable. Invalid enabled signing settings fail startup. No Runtime/Development fallback is used. |
| Expired grant replay | Separate case with a deliberately short test-issuer duration, then wait past grant expiresAt and retry the committed request. | 409 Error.ExecutionAuthorizationExpired; no renewed lifetime or second family. Do not shorten shared deployment settings just for this case. |
| Eligible older Release | Select an older published/non-disabled Release for the same entitled Product and download its exact ZIP. | 201 for fresh preparation/authorization; a different newest Release is not a forced-update rule. |

Runtime's strict decoder rejects duplicate JSON keys. The Backend route uses its
existing Express JSON/Zod stack: do not invent a duplicate-key rejection promise
for Backend merely because Runtime has one. Its tested contract is strict decoded
field shape, types, crypto and business/replay policy.

#### Trust boundaries to interpret correctly

| Situation | Current boundary |
| --- | --- |
| Fresh Backend request contains a well-formed invented runtimeSessionId with a valid public key/thumbprint. | Backend has no Runtime session lookup. It can issue a grant bound to those values; this is not proof that Runtime owns that session. Do not expect a guaranteed Backend rejection. |
| Backend returns an envelope for a session whose Runtime process exited. | Backend has no owner-liveness channel. The envelope is unusable once the matching Runtime private key is gone. A fresh Runtime start rejects that unavailable session. |
| Runtime trust does not match Backend's signing kid/key. | Startup validates configured trust, not a particular Backend grant. The optional public verifier detects a mismatch; actual Runtime rejection is tested through protected start. |
| Actual envelope decryption, IR loading and node execution. | Verify through sections 6–8 and the device UI. Backend issuance alone is insufficient. Do not use Development `/runs`, export the private key or bypass verification. |

### E.3 Protected execution, privacy and safe expiry

Use dedicated test intents/data. For a fresh admission that reaches the session
pipeline and fails, its material is retired: prepare/authorize a fresh explicit
intent before correcting the request. Transport-invalid requests and saved replay
do not consume a session. Never modify shared production access or signing keys
to manufacture a test failure.

| Case | Exact setup | Expected |
| --- | --- | --- |
| Wrong local auth | Omit LOCAL_TOKEN or use Backend Bearer. | 401, no run. |
| Public body/header invalid | Add productId/runtimeIr; duplicate a JSON key; omit directory; send query. | 400; oversize body 413; no run/material transfer. |
| Mismatched fresh root | Valid preparation, other normalized root. | 400, no rebinding/opening; matching original preparation remains available. |
| Invalid signature/session/envelope | Separate fresh intent; change one signed/envelope binding. | Generic 422 AUTHORIZATION_INVALID or 409 session unavailable, no partial run/action. |
| Invalid input | Separate fresh intent; omit a required typed input. | Generic 422 VALIDATION_FAILED, no workflow diagnostics or partial run. |
| One unavailable selection | Separate fresh intent; include a nonexistent/offline serial alongside a ready device. | Whole request rejected with fixed public device error; ready device does not execute. |
| Existing active group | Fresh otherwise valid intent while one group is active/paused. | 409 RUNTIME_BUSY; no second group. |
| Changed saved root | Resend admitted start ID with different normalized root. | 409 IDEMPOTENCY_CONFLICT; original group unchanged. |
| Captured file removed | Temporarily rename the dedicated package after preparation; start it or replay an admitted start, restoring filename afterward. | Uses captured/saved data, not another disk read. A new preparation for absent file fails. |
| Development privacy | GET /runs/{Product ID}, /runs/active while Product active, attempt history and artifact download for Product-owned IDs; POST its Development actions. | 404. POST /runs with the saved Product requestId and a well-formed Development body is 409. |
| Development SSE | Open /events with valid Accept/auth and an earlier retained cursor while Product runs. | No Product frames/node IDs; other Development rows keep original IDs, so gaps are valid. |
| Budget/expiry | Isolated short test issuer, enough initial entry budget, later node requiring more remaining time. | PAUSED/RENEWAL_REQUIRED, then settled EXPIRED; ordinary Resume rejected. Cancel still works. Do not edit signed timestamps. |
| Forced uncertain mid-action expiry | Only in controlled test infrastructure. | No invented success/resume or redispatch; bounded fatal stop can occur. Reopen marks unfinished work INTERRUPTED. |
| Intentional owner stop | Close through normal owning UI/owner shutdown; reopen Runtime. | Child exits, unfinished work CANCELLED, authorization ENDED; saved start replay does not run again. |
| Owner loss/crash | Controlled owner EOF or forced child exit, then reopen. | Unfinished work INTERRUPTED before readiness; no automatic resume; saved start returns retained ENDED result. |

For a real expiry test, initial entry timeout plus two-second safety margin must
fit the grant. Too little initial budget is a 422 admission rejection, not a run
that should start and pause later. Short issuer settings belong only to an
isolated test environment. While expiry is settling, snapshot 503 is allowed;
EXPIRED is returned only after safe pause and graph release. Polling is available;
renewal, Product SSE and fresh-session resume are separate future integrations.

Record safe IDs, builds, host, statuses, expected versus observed Android actions,
scoped SQLite counts and each edge case as Pass/Fail/Not run with reason. The
happy path passes only when real device behavior and saved state agree, replay
does not redispatch, controls preserve confirmed progress, and privacy checks
pass. Record multi-device and native Windows separately; Linux controlled-process
tests or a Windows cross-build do not close either manual gate.


<a id="appendix-f-test-backend-renewal-before-runtime-submission-is-available"></a>

## Appendix F. Renew authorization and apply it to Runtime

### F.1 What this test proves

Backend can renew a lease for the same eligible execution/session/package.
Runtime accepts it through the separate local renewal endpoint. Follow F.2–F.4
to verify Backend issuance, then F.5–F.7 to install it in a live Product and
observe Android and SQLite. Backend issuance alone does not extend Runtime
permission. A renewal cannot revive an already expired owner.

Finish the normal initial-grant path first, or use its real preparation/Backend
authorization without starting Android work. Keep the latest Backend response in
authorization.json. Use a dedicated test Product and the existing Customer token.
Save the original authorization before replacing it with later responses.

Ask the operator to seed/assign the separate nested POST permission using the
existing permission workflow. Its path is
`<Backend prefix>/execution-authorizations/:leaseFamilyId/renew`. Having START
permission alone does not grant renewal. No migration or new signing key is needed.

### F.2 Prepare the request from the current signed grant

Copy **leaseFamilyId, leaseId and sequence from the latest saved Backend lease
claims**, not executionId as the family ID. Appendix D's verifier prints these
for the initial grant. To inspect a saved response locally, this command decodes
public claims; it does not verify the signature:

```text
node -e "const fs=require('node:fs');const x=JSON.parse(fs.readFileSync(process.argv[1],'utf8'));console.log(JSON.stringify(JSON.parse(Buffer.from(x.data.authorization.lease.split('.')[1],'base64url')),null,2))" <test-directory>/authorization.json
```

The actual renewal request contains no compact lease, key, package path or
public-key blob. Add these Postman variables:

| Variable | Value |
| --- | --- |
| LEASE_FAMILY_ID | Current signed claims.leaseFamilyId; stable across renewal. |
| CURRENT_LEASE_ID | Current signed claims.leaseId; changes on each successful new grant. |
| CURRENT_SEQUENCE | Current signed claims.sequence as a JSON integer. |
| RENEW_REQUEST_ID | Fresh fixed UUID v4, distinct from every earlier operation ID. |

Reuse EXECUTION_ID and RUNTIME_SESSION_ID from the same execution. Do not prepare
a new Runtime session for ordinary renewal. Wait beyond the original issuedAt
second so deadlines can advance; normal scheduled renewal starts at refreshAfter.
An early attempt-budget renewal is also valid if both deadlines advance. At a
finite entitlement cap, no extension may be possible until access changes.

Save **B5 Renew Backend grant** in the Backend folder with Customer Bearer:

```http
POST {{BACKEND_BASE_URL}}/execution-authorizations/{{LEASE_FAMILY_ID}}/renew
Authorization: Bearer {{BACKEND_CUSTOMER_TOKEN}}
Content-Type: application/json
```

```json
{
  "requestId": "{{RENEW_REQUEST_ID}}",
  "executionId": "{{EXECUTION_ID}}",
  "runtimeSessionId": "{{RUNTIME_SESSION_ID}}",
  "currentLeaseId": "{{CURRENT_LEASE_ID}}",
  "sequence": {{CURRENT_SEQUENCE}}
}
```

CURRENT_SEQUENCE must resolve to a number, with no quotes. Send no query or
package-directory header. Save the fully resolved request for replay. Save the
response separately as renewal.json and keep the previous response as
previous-authorization.json for comparison.

### F.3 Expected response and public verification

Expect **201 Created**, no-store and exactly this shape:

```json
{
  "data": {
    "requestId": "<RENEW_REQUEST_ID>",
    "executionId": "<EXECUTION_ID>",
    "authorization": {
      "lease": "<renewed compact signed JWS>",
      "serverTime": "<Backend UTC timestamp>"
    }
  },
  "statusCode": 201
}
```

There is no keyEnvelope. The same family and session remain bound to the same
User/Entitlement/Product/Release/hash/thumbprint. The new leaseId differs,
sequence increases by one and refreshAfter/expiresAt both increase. An eligible
older installed Release remains eligible; renewal does not install an update.

Appendix D's helper intentionally checks an initial sequence of 1 and envelope.
For renewal comparison, save this separate readable helper as verify-renewal.mjs
in the **same private test directory**. It verifies public signatures and the
transition; Runtime's full verifier remains authoritative for local acceptance.

```javascript
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { verify } from 'node:crypto';
const read = file => JSON.parse(readFileSync(file, 'utf8'));
const trust = read(process.argv[2]).production.verification_keys;
const before = read(process.argv[3]);
const after = read(process.argv[4]);
function claims(response) {
  assert([200, 201].includes(response.statusCode));
  const [h, p, signature] = response.data.authorization.lease.split('.');
  const header = JSON.parse(Buffer.from(h, 'base64url').toString('utf8'));
  assert.equal(header.alg, 'EdDSA');
  assert.equal(header.typ, 'a2matex-execution-lease+jws');
  assert(trust[header.kid], 'Signing kid is missing from public trust');
  assert(verify(null, Buffer.from(h + '.' + p), trust[header.kid],
    Buffer.from(signature, 'base64url')), 'Signature verification failed');
  return JSON.parse(Buffer.from(p, 'base64url').toString('utf8'));
}
const old = claims(before);
const next = claims(after);
assert.deepEqual(Object.keys(after.data.authorization).sort(), ['lease', 'serverTime']);
for (const field of ['executionId', 'leaseFamilyId', 'userId', 'entitlementId',
  'productId', 'releaseId', 'packageHash', 'runtimeSessionId', 'runtimeKeyThumbprint'])
  assert.equal(next[field], old[field], 'Binding changed: ' + field);
assert.equal(next.sequence, old.sequence + 1);
assert.notEqual(next.leaseId, old.leaseId);
assert(next.issuedAt >= old.issuedAt);
assert.equal(next.notBefore, next.issuedAt);
assert(next.notBefore < next.refreshAfter && next.refreshAfter < next.expiresAt);
assert(next.refreshAfter > old.refreshAfter && next.expiresAt > old.expiresAt);
assert(Math.floor(Date.now() / 1000) < next.expiresAt, 'Renewed lease expired before this check');
console.log('PASS: signatures, stable bindings, one sequence advance and increasing deadlines');
console.log(JSON.stringify({ leaseFamilyId: next.leaseFamilyId, leaseId: next.leaseId,
  sequence: next.sequence, refreshAfter: next.refreshAfter, expiresAt: next.expiresAt }, null, 2));
```

```text
node <test-directory>/verify-renewal.mjs <test-directory>/runtime.json <test-directory>/previous-authorization.json <test-directory>/renewal.json
```

Use the previous grant as the first response and the new grant as the second,
including when comparing a replayed renewal to its original base. The helper
checks the public transition, not current business eligibility or local liveness.

### F.4 Observe PostgreSQL, replay and conflicts

Use the existing Backend DataGrip connection and safe IDs:

```sql
SELECT id, "executionId", "userId", "productId", "entitlementId", "productReleaseId",
       "runtimeSessionId", "runtimeKeyThumbprint", "currentLeaseId", sequence,
       "signingKeyId", "issuedAt", "refreshAfter", "expiresAt"
FROM "ExecutionLease"
WHERE id = '<LEASE_FAMILY_ID>'::uuid AND "userId" = '<USER_ID>'::uuid;

SELECT "requestId", operation, state, "leaseFamilyId", "leaseId",
       ("ownerToken" IS NULL) AS "ownerReleased", "reservedUntil", "retainUntil"
FROM "ExecutionAuthorizationRequest"
WHERE "userId" = '<USER_ID>'::uuid AND "requestId" = '<RENEW_REQUEST_ID>'::uuid;
```

| Case | Expected response and persisted effect |
| --- | --- |
| First successful renewal | 201; same single family, new currentLeaseId, sequence +1 and advancing deadlines; one COMMITTED RENEW receipt, cleared owner/reservation; retainUntil = new expiresAt + 300 seconds. |
| Resend identical B5 before expiry | 200; exact same signed lease, IDs/sequence/deadlines; serverTime may differ. No extra family/receipt or deadline extension. Keep the old base values in this replay body. |
| New request ID with stale base | 409 Error.AuthorizationRequestConflict; no family change. |
| Same request ID but changed body or family URL | 409 conflict; no second decision. |
| Concurrent identical B5 | One new decision; a contender may be 503 while reserved, or 200 after commit. Retry the same intent once the winner finishes. |
| Different IDs renewing the same base | At most one new grant; the losing base conflicts. |
| Same-second / access-cap nonadvancing grant | 409 Error.ExecutionAuthorizationExpired even if the old grant is still usable; no extension. Do not busy-loop or assume this alone proves local expiry. |
| Expired current grant | 409 Error.ExecutionAuthorizationExpired; renewal cannot revive it. |
| Missing renewal permission / denied current access | 403; no new current grant. Use dedicated test access and normal operator APIs. |
| Exact Release disabled | 404 Error.ProductPackageUnavailable; no new current grant. |
| Replay old START or earlier renewal after a later advance | 409 superseded receipt; old signed authorization is not reconstructed. |

For a second genuine renewal, copy the **latest** leaseId/sequence, generate a
new RENEW_REQUEST_ID and wait for deadlines to be able to advance. For a lost
response, first retry the same saved B5 route/body; do not blindly issue another
renewal. Keep normal bounded retry for 503 and show failure if it persists.

Record Backend renewal as a separate acceptance row in acceptance.md: 201,
200 exact replay, advancing public claims, one family/receipt and the conflict/
denial cases you actually performed. Continue F.5–F.7 to record Runtime acceptance
separately. Backend issuance alone must not be recorded as successful extension
of Android execution lifetime.


### F.5 Apply the saved renewed authorization locally

Use a sufficiently long Product from the main walkthrough. Keep at least one
unfinished node, and record RUN_GROUP_ID, its current authorization.sequence,
refreshAfter, expiresAt and visible expected actions before renewing. Do not
wait until the old expiresAt. A workflow that already finished cannot accept a
fresh renewal. Keep the original RUNTIME_SESSION_ID and the latest Backend
renewal response from F.3; do not prepare another session.

Add a new fixed Postman UUID variable RENEW_SUBMISSION_REQUEST_ID. It identifies
this local submission, independently of Backend's RENEW_REQUEST_ID. Probe
`GET {{RUNTIME_BASE_URL}}/runtime-info` with LOCAL_TOKEN first. Save **R9 Apply
renewal** in the Runtime folder and inherit its local Bearer:

```http
POST {{RUNTIME_BASE_URL}}/product-runs/{{RUN_GROUP_ID}}/authorization/renew
Authorization: Bearer {{LOCAL_TOKEN}}
Content-Type: application/json
```

```json
{
  "requestId": "{{RENEW_SUBMISSION_REQUEST_ID}}",
  "runtimeSessionId": "{{RUNTIME_SESSION_ID}}",
  "authorization": {
    "lease": "<paste renewal.json data.authorization.lease>",
    "serverTime": "<paste renewal.json data.authorization.serverTime>"
  }
}
```

Paste actual strings before sending. Do not paste the outer data/statusCode,
keyEnvelope, package, devices or Backend token. No query is accepted; the optional
package-directory header is not required. Limit the whole body to 32 KiB. This
same Postman request works on Linux and Windows; only the original connection
credential acquisition and SQLite file location differ by host.

Expect 200 and the **bare AuthorizationView**, with no wrapper or cursor:

```json
{
  "executionId": "<RUN_GROUP_ID>",
  "state": "ACTIVE",
  "runtimeSessionId": "<RUNTIME_SESSION_ID>",
  "leaseFamilyId": "<LEASE_FAMILY_ID>",
  "sequence": 2,
  "refreshAfter": "<later signed UTC timestamp>",
  "expiresAt": "<later signed UTC timestamp>"
}
```

Sequence is the accepted Backend value, not always 2. Compare the exact signed
dates to F.3. The initial run/group/device identities remain unchanged. Continue
R6 Product polling across the **old** expiry: actions still occur once under
the renewed budget, and completion is shown by runGroup.status. Do not infer
success from authorization.state alone or an unchanged event cursor. A very
short workflow may finish during submission and correctly return ENDED.

Save the resolved R9 body before editing anything. Repeat Send: expect 200 with
the current view, no timer reset, redispatch or extra receipt. A changed diagnostic
serverTime alone is allowed. Keep the same local ID for connection loss/503 retry;
Backend renewal and local submission must not be repeated as new start requests.

### F.6 Inspect safe Runtime persistence

Open the **same main SQLite** from section 7 in DataGrip. Use read-only SQL with
your saved RUN_GROUP_ID and RENEW_SUBMISSION_REQUEST_ID:

```sql
SELECT run_group_id, runtime_session_id, lease_family_id, lease_sequence,
       refresh_after, expires_at, runtime_ir_hash, package_root_hash
FROM product_run_provenance WHERE run_group_id = '<RUN_GROUP_ID>';

SELECT request_id, operation, run_group_id, runtime_session_id, lease_family_id,
       lease_id, lease_sequence, request_fingerprint, created_at
FROM product_authorization_mutations
WHERE request_id = '<RENEW_SUBMISSION_REQUEST_ID>';

SELECT count(*) AS receipt_count FROM product_authorization_mutations
WHERE request_id = '<RENEW_SUBMISSION_REQUEST_ID>';

SELECT id, device_execution_id, sequence, node_id, status, started_at, finished_at
FROM node_attempts
WHERE device_execution_id IN
  (SELECT id FROM device_executions WHERE run_group_id = '<RUN_GROUP_ID>')
ORDER BY device_execution_id, sequence;
```

Expect the same provenance row with later sequence/UTC Unix-millisecond dates,
unchanged IR/root hashes, one RENEW receipt and a 64-hex fingerprint. Replay
leaves receipt_count = 1. No lease, envelope, key, input, output variable or
decrypted workflow is stored in this new table. Authorization changes alone do
not create an execution event; event publication is a later integration.
The embedded Goose migration runs during ordinary Runtime startup. No separate
SQLite or migration binary is needed; the automated checks migrate disposable
stores and do not modify a user's database.

### F.7 Local edge cases and acceptance

Use fresh explicit test intents for destructive cases; keep exact saved IDs for
retry cases. Record Android actions and SQLite, not only HTTP status.

| Case | Expected result and observation |
| --- | --- |
| Normal live renewal before old expiry | 200; same group/devices/session/family, later sequence/dates; unfinished actions continue beyond the old deadline exactly once. |
| Identical current R9 replay, including changed serverTime | 200; no extra receipt, reset deadline, resumed action or repeated dispatch. |
| Same local UUID with changed token/session or another existing Product route | 409 IDEMPOTENCY_CONFLICT; no second decision. |
| New UUID carrying the exact current signed grant | 200 no-op; one new request binding, no authorization deadline reset or hold release. |
| Earlier receipt after accepting a later renewal | 409 IDEMPOTENCY_CONFLICT. A fresh UUID carrying a lower/changed same sequence is 422 AUTHORIZATION_INVALID. |
| Invalid signature or grant for another package/session/key | 422 AUTHORIZATION_INVALID; old accepted budget remains authoritative. |
| User Pause then renewal | 200 authorization update while run remains PAUSED. Let old expiry pass; it remains renewed but paused until explicit Resume, which dispatches only unfinished work. |
| Budget hold before renewal | A sufficient later grant resumes from the confirmed boundary, after original workers join. An extension still too short leaves the hold and consumes no new node attempt. |
| Backend denies or local submission never succeeds | No local extension; old budget/hard expiry fences execution. A successful Backend issuance alone is not evidence of local acceptance. |
| Fresh renewal at/after old hard expiry | 409 AUTHORIZATION_EXPIRED; no graph reopen or ordinary Resume bypass. Cancel is still supported. |
| Missing/wrong local Bearer | 401; no service work. Missing/Development target is 404. |
| Unknown/duplicate fields, envelope, null fields, query, malformed directory header | 400; actual body above 32 KiB is 413. Omit the directory header entirely or use a valid moved/missing directory; no package read occurs for renewal. |
| Renewal overlapping commit/installation | Snapshot or saved retry can temporarily return 503 rather than mixed sequence/deadlines. Retry the fixed intent after readiness; do not assume extension from a receipt alone. |
| Cancel/owner exit during renewal | No resurrection, no duplicate worker/command, no post-close SQL. Retained result remains available after reconnect. |
| Forced exit after accepted renewal, then restart | Unfinished group becomes INTERRUPTED with authorization ENDED. Current saved receipt replay may return ENDED using the new token; fresh renewal cannot restore the old run or its RAM state. |

Acceptance requires successful real-device normal renewal, user-pause preservation,
replay/conflict checks and scoped persistence evidence. Record host, Runtime build,
Product/Release, device serials, old/new deadlines and actual observations.
Linux synthetic agent/race tests and Windows cross-builds are engineering evidence;
real Backend/Android and native Windows checks must be marked Not run until executed.
