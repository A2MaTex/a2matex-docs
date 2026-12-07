# F5 — Type text into the focused Android field

## Overview

Input Text types a string into the field already focused on the selected
Android device. Printable ASCII uses the existing quoted `input text` command.
Vietnamese and other Unicode text use the explicitly selected ADB Keyboard
helper through a package-targeted UTF-8/Base64 broadcast. A workflow focuses
the field with Tap before calling this node. The node, bindings and API body
remain unchanged; no new catalog definition or Backend/Studio code is required.

```mermaid
flowchart LR
    I[F9 invocation with text, serial, and deadline] --> V[F5 validates the input]
    V -->|Unsupported| X[Return classified failure]
    V -->|Empty string| O[Return empty output]
    V -->|ASCII| Q[Quote one Android shell argument]
    V -->|Unicode| K[Read selected keyboard on this device]
    K -->|ADB Keyboard active| B[Encode UTF-8 as Base64]
    K -->|Not active| X
    B --> D[F1 dispatches once within the attempt deadline]
    Q --> D
    D -->|Process completed| O
    D -->|Failure or cancellation| X
    O -. Phase G .-> G[Checkpoint and follow the workflow edge]
    X -. Phase G .-> G
```

**Status** — Handler, text validation and quoting, Windows command-length
guard, and shipped F9 registration are implemented. Linux automated checks
and Windows cross-compilation pass. Native Windows and the remaining
live-device acceptance checks are pending. Phase G owns binding resolution,
workflow order, and attempt records. Unicode delivery was added to the matching
0.3.0 build on 2026-12-06. Older 0.3.0 binaries can still reject it; version alone
is not proof that the copied Studio resource contains this change.

## 1. Invocation contract

| Item | Contract |
|---|---|
| Type and handler key | Both are `android.input_text`. |
| Capability | `android.device.control`. Minimum Runtime version `0.1.0`. |
| Configuration | Empty object. An empty or absent internal map represents that object. |
| Resolved inputs | Exactly one `text` field containing a JSON string. The catalog accepts 0–10,000 characters. G2/G4/G17 supply the value from the admitted binding. |
| Device and deadline | Use the execution-owned `registry.Invocation.ADBSerial` and the original attempt context. The catalog default is 30,000 ms. |
| Success | Return `{}` on success. For empty text, return `{}` after validation with zero device calls. |
| Failure | Return a classified error and no success output. Phase G applies the admitted `STOP` or `ERROR_BRANCH` policy. |

Resolve the input before the F5 call. Validate the attempt context, serial,
and deadline first, then reject extra config keys, missing or extra input
keys, null, and non-string values. Apply the catalog length and F5
representation checks at the handler boundary before dispatch. An empty
string still requires a valid invocation. See the [Runtime IR node matrix](../contracts/runtime_ir_v1.md#9-current-node-matrix).

## 2. Text supported by this adapter

| Input | Decision |
|---|---|
| Printable ASCII, `U+0020` through `U+007E` | Preserve every character, including leading, trailing, and repeated spaces. |
| Quotes, ampersands, dollar signs, backticks, percent signs, and backslashes | Accept literally, subject to the existing `%s` restriction. |
| A literal `%s` anywhere in the string | Reject before dispatch. Android's `input text` treats this sequence as a space after the shell has decoded the argument. |
| Vietnamese, other well-formed UTF-8 text, combining marks and emoji | Preserve exactly through ADB Keyboard. Do not transliterate or normalize Unicode. |
| Invalid UTF-8, control characters or line/paragraph separators | Reject before device I/O. Tabs, newline, carriage return, DEL and NUL remain unsupported. |
| More than 10,000 UTF-8 bytes or a command line that exceeds a known host limit | Reject with an actionable input error. Keep the text intact. |

These checks specify which values the F5 ADB adapter can represent. The
catalog still accepts strings within its existing schema, which also serves
authoring and compilation. Android's `input text` turns the argument into
key events using its virtual keyboard character map. Non-ASCII text therefore
uses the helper's `InputConnection.commitText` path. The adapter retains its
10,000-byte bound; the catalog's character limit does not remove that transport
bound. The existing literal `%s` restriction applies to both paths in this update.
[Android input implementation](https://android.googlesource.com/platform/frameworks/base/+/a41d75968d7d5b0468cb01276d108b73823d7cb3/services/core/java/com/android/server/input/InputShellCommand.java)

## 3. Encode one argument and dispatch

1. Build an internal `InputTextCommand{Text string}` from the validated
   value. Check the command bounds and representability again in the adapter.
   A typed command containing empty text also completes without device I/O.
2. Wrap the string in single quotes for the Android shell. For each embedded
   apostrophe, close the quoted section, escape the apostrophe, and reopen the
   quoted section. The encoding is `"'" + strings.ReplaceAll(text, "'", "'\\''") + "'"`
   in Go notation. Keep spaces as spaces. Other printable characters remain
   inside the single-quoted argument.
3. Run the command below through F1 with the exact execution serial. Pass
   the quoted text as the final element in the host argument array. ADB
   sends those quote characters to Android's shell. The Runtime starts ADB
   directly through E1 on Linux and Windows.

```text
adb -s <serial> shell -T input text <one quoted Android shell argument>
```

| Authored text | Final host argument supplied to ADB |
|---|---|
| `Hello world` | `'Hello world'` |
| `O'Reilly & $5` | `'O'\''Reilly & $5'` |
| Two leading spaces followed by `Hello` | `'  Hello'` |

The adapter supplies all other tokens. The selected field belongs to the
current Android window. F5 leaves focus changes and screen observation to
the workflow. It sends at most one text command and keeps the same attempt
deadline through ADB resolution and dispatch. E2 can run its existing
version probe if the executable has yet to be resolved.
See [ADB shell argument handling](https://developer.android.com/tools/adb#shellcommands)
and [F1 dispatch sequence](f1_command_dispatcher.md#3-dispatch-sequence).

### Unicode transport

For non-ASCII text, validate before device I/O, then run:

```text
adb -s <serial> shell -T settings --user current get secure default_input_method
adb -s <serial> shell -T am broadcast --user current -p com.android.adbkeyboard -a ADB_INPUT_B64 --es msg <base64-of-exact-utf8>
```

Accept only `com.android.adbkeyboard/.AdbIME` or its fully expanded component
name. Recheck on every Unicode invocation; do not cache keyboard selection or
automatically change it. An absent/inactive helper returns the actionable
`COMMAND_INPUT_UNSUPPORTED` setup error before the text broadcast.

Encode using Go's standard Base64 encoder on Linux and Windows; no host shell,
`echo`, external Base64 executable or clipboard is involved. Base64 is encoding,
not encryption. Keep text and encoded payload out of logs. The broadcast targets
only the helper package and current Android user. It is sent at most once, using
the same attempt deadline as the keyboard probe. Cancellation or a probe failure
prevents text dispatch; there is no fallback, clearing, IME switching or retry.

Require the normal `Broadcast completed: result=0` confirmation as well as process
success. This confirms the broadcast command, not visible text insertion: the
helper does not acknowledge a successful `commitText`, and a focused editable
field is still required. Observe the field separately when exact contents matter.
See the [helper source and setup](https://github.com/senzhk/ADBKeyBoard).

### Windows launch length

After E2 resolves the executable, check the complete Windows command line
using the same argument escaping as Go's process launch. Count its UTF-16
code units, including the executable, argument separators, escaping, and
terminating NUL. A command line exceeding the `CreateProcessW` limit of
32,767 code units produces `COMMAND_INPUT_UNSUPPORTED` before the text
process starts. Reuse a platform-specific size check at the ADB process
boundary. The same authored text can take different space after quoting or Base64 encoding.
Keep one text-mutating command and reject text that cannot fit.
[Windows process API](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessw)

## 4. Results and safe diagnostics

| Condition | Result |
|---|---|
| Invalid invocation fields, unsupported text, or encoded command too large | `COMMAND_INPUT_UNSUPPORTED`, non-retryable. Explain the applicable restriction in plain language. |
| Unicode helper is not selected | `COMMAND_INPUT_UNSUPPORTED`, non-retryable, with installation/selection guidance. Admission accepts valid Unicode without contacting the device; this failure occurs at execution. |
| Unicode broadcast confirmation is absent | `COMMAND_FAILED`; no redispatch. |
| Missing deadline or invalid execution-owned serial | `INTERNAL_ERROR`, non-retryable. |
| ADB is unavailable or the process cannot start | Preserve the F1 error code and retryability. |
| Nonzero exit or ambiguous process outcome | Preserve F1's `COMMAND_FAILED`. A field can contain partial input if Android started sending key events. |
| Deadline or cancellation | Preserve the context outcome. The already-started command can have affected the field. |
| ASCII ADB exits zero, or Unicode broadcast is confirmed | Return `{}`. Observe the field separately when exact visible text matters. |

Attach operation and reason context without including the text, its encoded
argument, raw stdout or stderr, or the device serial. The smoke runner or
workflow boundary logs the result once. F5 performs no retry, replacement,
or automatic clearing of the focused field. ADB receives the text in its
process arguments. Secure credential entry is outside the F5 contract.
See [F1 failure mapping](f1_command_dispatcher.md#4-results-and-failure-mapping).

## 5. Implementation order and acceptance

| Location | Change |
|---|---|
| `internal/platform/adb/command.go` and `internal/platform/adb/input_text.go` | Typed command, exact ASCII quoting, Unicode keyboard probe/Base64 dispatch and shared bounds. Reuse the existing dispatcher and E1 process runner. |
| `internal/handlers/inputtext/input_text.go` | Implement the F9 invocation adapter using one `Dispatch` dependency. Return the empty-string result directly after validation. |
| Handler and adapter tests | Verify the exact type/key pair, one argument vector, and failure propagation. Use a controlled executable to check the remote shell argument round trip with only test strings. |
| `test_demo/f-smoke` | Register the local handler and add the fixture below. Verify the field contents on live Android. |
| `cmd/agent/handlers.go` and composition wiring | Register the shipped pair after native and live acceptance. Reuse the Phase E resolver and regenerate Wire if provider inputs change. |

| Check | Expected evidence |
|---|---|
| Exact supported text | Test spaces, apostrophes, double quotes, backslashes, shell metacharacters, standalone percent signs, and a leading hyphen. The Android shell receives exactly one text argument. |
| Input and limits | Test empty text with zero device I/O, the 10,000-byte boundary, and one over the limit. Accept Vietnamese and combining text without mutation; reject `%s`, invalid UTF-8, controls, wrong types, and extra fields with zero text commands. |
| Process and host boundaries | Check short and over-limit encoded Windows command lines, including a long string of quotes. Verify native Linux and Windows argument passing, exact serial, cancellation, deadline, and one dispatch per valid attempt. |
| Emulator and physical Android | Focus a plain editable field and observe the exact result for spaces and punctuation. Verify exact Vietnamese after helper setup, an actionable error without it, and rejection leaves the field unchanged for `%s`. This live-device acceptance remains manual. |

See [F9 registration](f9_handler_registry.md#3-wire-the-registry-into-runtime-info)
for how the verified `android.input_text` pair appears in Runtime Info.
F5 runs through the node handler. Phase G owns workflow admission and
execution records.

## 6. Local smoke fixture

Use the installed platform-tools executable and the exact serial from
`adb devices -l`. Focus a disposable text field in Waydroid, then run
`go run . input_text.json` from `test_demo/f-smoke` once the handler is
registered locally.

```json
{
  "adbPath": "/absolute/path/to/platform-tools/adb",
  "adbSerial": "YOUR_DEVICE_SERIAL",
  "steps": [
    { "type": "flow.start" },
    { "type": "flow.delay", "inputs": { "durationMs": 1000 } },
    { "type": "android.input_text", "inputs": { "text": "A2MaTeX 'demo' & $5" } },
    { "type": "flow.end" }
  ]
}
```

Verify that the field displays `A2MaTeX 'demo' & $5` exactly after the four
steps complete. For the rejection check, replace the test text with `a%sb`
and verify that Input Text fails before End and leaves the field unchanged.


## 7. Vietnamese setup and manual verification

Install a compatible APK from the [ADB Keyboard project](https://github.com/senzhk/ADBKeyBoard)
on each Android device that needs Unicode. Follow its release/source instructions
for the device's Android version, including current Android receiver requirements.
Runtime does not download/install an APK or switch your personal keyboard. This
helper is an Android prerequisite; no Go module or host package is added.

### Linux

Use the same ADB executable as Runtime. Replace the serial and downloaded APK path:

```bash
ADB="$HOME/Documents/platform-tools/adb"
SERIAL="YOUR_DEVICE_SERIAL"
"$ADB" -s "$SERIAL" install -r "$HOME/Downloads/ADBKeyboard.apk"
"$ADB" -s "$SERIAL" shell settings --user current get secure default_input_method
"$ADB" -s "$SERIAL" shell ime enable --user current com.android.adbkeyboard/.AdbIME
"$ADB" -s "$SERIAL" shell ime set --user current com.android.adbkeyboard/.AdbIME
"$ADB" -s "$SERIAL" shell settings --user current get secure default_input_method
```

Record the keyboard component shown **before** `ime set`. The final command must
show `com.android.adbkeyboard/.AdbIME` or its expanded component name.

### Windows PowerShell

```powershell
$adb = "C:\path\to\platform-tools\adb.exe"
$serial = "YOUR_DEVICE_SERIAL"
& $adb -s $serial install -r "$HOME\Downloads\ADBKeyboard.apk"
& $adb -s $serial shell settings --user current get secure default_input_method
& $adb -s $serial shell ime enable --user current com.android.adbkeyboard/.AdbIME
& $adb -s $serial shell ime set --user current com.android.adbkeyboard/.AdbIME
& $adb -s $serial shell settings --user current get secure default_input_method
```

### Run and observe

1. Restart the Runtime with a build containing this change. For Studio-managed
   execution, use the updated resource binary and fully close/reopen Studio.
2. Open a disposable editable field and focus it with Tap. In the existing smoke
   JSON above, change `text` to `Sơn Tùng MTP`. A resolved workflow input or previous
   Read Text output works identically; no node configuration mode is needed.
3. For `/runs`, retain the existing IR binding and send
   `"inputs": {"channel": "Sơn Tùng MTP"}`. Use a fresh request UUID; replaying an
   existing request returns the old run instead of dispatching it again. Expect
   normal admission, not `NODE_EXECUTION_INPUT_UNSUPPORTED` for the accents.
4. Observe the exact accented text, including any leading/trailing spaces. The
   Input Text attempt returns `{}` on confirmed dispatch. It does not submit the
   form; keep the existing Key Event or submit-button Tap afterward.
5. Switch back to another keyboard and repeat with a fresh request UUID. Valid
   Unicode still passes admission, but the attempt fails with
   `COMMAND_INPUT_UNSUPPORTED` and the ADB Keyboard setup message. It must not
   send a partial text command or automatically change keyboards.
6. ASCII input continues working without the helper. Controls and literal `%s`
   remain rejected. A missing focused field may receive no text even if broadcast
   dispatch succeeds; this is why the visible-field check is part of acceptance.

Restore the component recorded earlier when finished:

```bash
"$ADB" -s "$SERIAL" shell ime set --user current YOUR_PREVIOUS_IME_COMPONENT
```

In PowerShell use `& $adb -s $serial shell ime set --user current YOUR_PREVIOUS_IME_COMPONENT`.
No real-device setup or text dispatch was performed during automated verification.
The existing handler, adapter, admission and Read Text binding tests were updated;
no new test files or test functions were added.
