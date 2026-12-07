# Android Key Event — Runtime Implementation Spec

## Overview

Implement `android.key_event` as one configurable node. The publisher selects a
key from the Backend's five-value catalog enum. Runtime validates that selection,
builds one typed command and uses the current dispatcher to send the key to the
execution-owned Android device. A successful dispatch returns `{}`; the Android
app decides whether Enter submits, inserts a newline, or has another effect.

**Press Back and Press Home remain implemented, registered and unchanged.** Their
empty configuration is not replaced by the new node's required key selection.
No workflow, IR or installed product conversion is necessary.

```mermaid
sequenceDiagram
    participant S as Studio
    participant V as Runtime validator and compiler
    participant E as Existing execution engine
    participant H as Key Event handler
    participant D as Typed ADB dispatcher
    participant A as Selected Android device
    S->>V: Graph with config.keyCode
    alt Unsupported or missing key
        V-->>S: Field validation diagnostic
    else Valid and executable
        V-->>S: Runtime IR requiring version 0.1.1
        S->>E: Existing start-run request
        E->>E: Commit attempt begin
        E->>H: Config, empty inputs, serial and deadline
        H->>D: One typed KeyEventCommand
        D->>A: One input keyevent action
        A-->>D: Process completion or failure
        D-->>H: Existing classified outcome
        H-->>E: Empty output or contextual error
        E->>E: Commit outcome before continuing
    end
```

**Status — 2026-11-29: Runtime implementation complete; existing regressions and
controlled smoke checks verified.** No new focused tests were added under the
user's selected test scope. Native Windows and live Android app acceptance are
unverified. Backend catalog publication remains a separate operator action;
Studio integration remains with the Studio developer.
This feature does not enable loops, implement retention, or alter Phase J.

The source of truth for the authoring contract and Studio setup is the
[Backend Key Event spec](../../a2matex-backend/studio_project_workflow/android_key_event.md).
Read with [F6 navigation keys](f6_key_events.md),
[F1 dispatch](f1_command_dispatcher.md), [F9 registration](f9_handler_registry.md),
and [A4 typed commands](../contracts/typed_device_command_v1.md).

## 1. Contract and boundaries

| Item                    | Required behavior                                                        |
| ----------------------- | ------------------------------------------------------------------------ |
| Type and runtimeHandler | `android.key_event` for both; no aliases                                 |
| Configuration           | Exactly one required string, `keyCode`                                   |
| Inputs                  | Empty object; this field is not bindable                                 |
| Output                  | Non-nil empty object on success; no data fields for output bindings      |
| Ports/policies          | Existing success/error ports and STOP/ERROR_BRANCH rules                 |
| Default timeout         | 30,000 ms from the installed definition; respect compiled overrides      |
| Capability              | Existing `android.device.control`                                        |
| First supporting build  | 0.1.1, matching Backend's minimum requirement                            |
| Persistence             | Existing attempt/checkpoint/event path only; no migration or new table   |
| Public APIs             | Existing validation, compile, run and runtime-info APIs; no new endpoint |
| Platforms               | Linux and Windows, using the current resolver and process runner         |

The allowed values, in catalog order, are:

| Config value     | Adapter key | App-dependent effect                                         |
| ---------------- | ----------- | ------------------------------------------------------------ |
| `KEYCODE_ENTER`  | Same string | May submit a single-line field or insert a newline           |
| `KEYCODE_SEARCH` | Same string | Hardware Search key; the app may ignore it                   |
| `KEYCODE_TAB`    | Same string | Tab/focus behavior depends on the app                        |
| `KEYCODE_BACK`   | Same string | Equivalent key to Press Back; behavior depends on current UI |
| `KEYCODE_HOME`   | Same string | Equivalent key to Press Home                                 |

Reject omitted/null/non-string/empty values, whitespace, aliases, numeric strings,
numeric keycodes, unlisted keys, additional config fields and any input field.
Do not trim, normalize case, infer Enter, select a key from bindings, or replace
an unsupported key. Config `{}` remains valid only for the existing navigation
nodes, not for Key Event.

The feature does not implement IME Search/Go/Send/Done actions, key combinations,
repeat/hold flags, arbitrary ADB arguments, keyboard installation or automatic
focus/submit-button discovery. No helper APK is needed for these key events.

## 2. Shared enum validation and installed catalog

### 2.1 One Runtime allowlist

Extend [pkg/constants/adb.go](../../../../a2matex-runtime/pkg/constants/adb.go)
with the five string constants, following its existing Android naming style:
AndroidKeyEnter, AndroidKeySearch, AndroidKeyTab, AndroidKeyBack and AndroidKeyHome.
Expose `AndroidKeyCodes() []string`, returning a fresh ordered slice of those
constants. This is a value accessor, not a runtime configuration knob.

The config contract and typed command validation must consume that list rather
than maintaining different accepted sets. A caller must not be able to mutate a
global exported slice and change later validation. Back/Home adapter cases can
use the named constants without changing their existing command types or argv.
No database lookup, regex-derived key name or dynamically built command is needed.

### 2.2 Small extension to the shared field validator

The current FieldSchema supports string bounds/patterns but not enums. Add an
optional `Enum []string` to the existing type and extend its compiler/validator:

- A nil enum means the field retains its existing unrestricted-by-enum behavior.
- A declared enum is supported for string fields only; reject a non-nil empty
  list, empty member or duplicate member at registry construction. This is the
  small supported catalog language, not a new general JSON Schema engine.
- Clone the enum slice when compiling/cloning a FieldSchema, so later mutation
  of a source slice cannot change the installed validator.
- After decoding the actual string, require exact membership as well as any
  existing length/pattern constraints. Do not compare JSON source spelling:
  JSON escapes decode normally before comparing the resulting string.
- Keep scalar-binding, integer/number/boolean, required-field, unknown-property,
  diagnostic ordering and truncation behavior unchanged.

Register the new native config contract in NewDefaultRegistry with required
keyCode and Enum from AndroidKeyCodes. Keep the existing navigation contracts.
Both Editor Graph validation and Runtime IR admission use this same contract.
Avoid a key-event-only compiler or API validation branch.

| Rejected content                 | Existing diagnostic/path                                          |
| -------------------------------- | ----------------------------------------------------------------- |
| Bad graph key                    | NODE_CONFIG_INVALID, `nodes[index].config.keyCode`                |
| Bad IR key                       | NODE_CONFIG_INVALID, `runtimeIr.nodes[index].config.keyCode`      |
| Unknown config property          | NODE_CONFIG_INVALID at that property's config path                |
| Graph binding on Key Event       | NODE_VALUE_BINDING_INVALID at its bindings path                   |
| IR input on Key Event            | NODE_VALUE_BINDING_INVALID at its inputs path                     |
| Read a data field from this node | Existing output-source/binding diagnostic; output schema is empty |

### 2.3 Catalog projection and parity

Append exactly one entry to the existing installed catalog projection. Its
metadata comes from the implemented Backend definition: handler, default timeout,
minimum version, capability, empty input/output schemas and empty binding kinds.
The current projection does not store configSchema; that remains in the native
registry contract above. Do not restructure every installed definition or add a
parallel catalog store merely for this node.

Preserve the other entries and both navigation contracts. The inspected default
catalog grows from 15 to 16 contracts. Append reference evidence to
[COMPILATION_REFERENCE.md](../../../../a2matex-runtime/internal/validation/testdata/COMPILATION_REFERENCE.md):
record the actual Backend commit and, if the feature is uncommitted, the relevant
source/definition hash rather than claiming a commit contains uncommitted changes.

Capture complete Key Event validation/compilation expectations using the current
Backend validator/compiler and the existing test isolation patterns. Include all
five valid keys, rejected config, unexpected bindings and unchanged navigation
nodes. Compare codes, paths, messages, status/warnings/truncated and compiled JSON,
not just success booleans. Existing fixtures must remain valid; update inventory
assertions that assumed exactly 15 nodes.

Do not fetch the live Backend catalog during Runtime validation or dispatch.
This feature keeps the current build-owned contract model and adds no catalog
sync API. Running Backend reference checks must not seed a database or require
Backend production-code edits.

## 3. Handler and typed command

### 3.1 Invocation

Add `Invoke` to the existing KeyEvents handler, using its current Dispatcher
dependency. Keep PressBack and PressHome callable with their current signatures.
Do not add a new handler package, service, repository, polling worker or Wire
provider for this feature.

The new handler follows this order:

1. Preserve a cancelled/expired context outcome. Require the attempt deadline and
   the execution-supplied valid serial using the same boundary as other handlers.
2. Require exactly one config entry named keyCode and zero input entries. Decode
   its RawMessage as a string and validate exact allowlist membership.
3. Construct `adb.KeyEventCommand{KeyCode: value}` and call Dispatch exactly once.
4. On success, return a non-nil `map[string]any{}`. On error, return the existing
   contextual failure, preserving errors.Is/As behavior and classification.

Treat an absent/empty internal Inputs map as empty, as existing handlers do.
An absent Config map cannot supply the required key. Do not mutate invocation
maps or store a selected key on the handler; concurrent calls must be isolated.

The current shared `press` helper rejects any config. If factoring helpers, share
only context/dispatch mechanics after each node's own payload validation. Do not
make PressBack/Home accept keyCode, and do not send Key Event through the old
empty-config guard unchanged.

### 3.2 Command boundary and exact arguments

Add `KeyEventCommand` to internal/platform/adb/command.go with one string field,
KeyCode, its DeviceCommand marker, and Valid() using the shared allowlist.
It contains no serial, executable, timeout, retry, flags or argument list.

Add its adapter case to commandArgs. Revalidate Valid() before resolving ADB or
starting a process: direct internal command callers must not bypass the allowlist.
Use zero minimum gesture duration, as for the existing navigation commands.

```text
Adapter argv:
["shell", "-T", "input", "keyevent", "KEYCODE_ENTER"]

Dispatcher adds its execution-owned target:
["-s", "<exact serial>", "shell", "-T", "input", "keyevent", "KEYCODE_ENTER"]
```

Replace only the final enum value for another allowed key. Use the existing
argument-vector process runner and E2 executable resolver, including adb.exe on
Windows. No host shell, command concatenation, quotes assembled around a user
string, numeric translation, positional fallback or additional flags are needed.

One invocation means at most one **key-event action**. The existing uncached ADB
version probe and transport-failure diagnosis can make other bounded ADB calls;
do not count them as retries or promise exactly one total process in every case.
The handler and dispatcher never send another key or guess a submit tap.

## 4. Execution, errors and contextual logging

| Situation                                       | Required result                                                                                   |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Invalid key/config/inputs at handler or adapter | COMMAND_INPUT_UNSUPPORTED, retryable false; zero action and no ADB resolution for invalid payload |
| Bad serial or no attempt deadline               | Existing INTERNAL_ERROR dispatch-context failure; zero action                                     |
| Context already cancelled/expired               | Preserve context.Canceled/DeadlineExceeded; zero action                                           |
| Resolver unavailable or process could not start | Preserve existing ADB_UNAVAILABLE/COMMAND_START_FAILED classification and retry eligibility       |
| Nonzero exit or transport disconnect            | Preserve F1/E5/H5 mapping, including DEVICE_DISCONNECTED where identified; no local redispatch    |
| Cancellation/deadline during the action         | Preserve context outcome; the key may already have reached the app                                |
| Zero exit with empty stdout/stderr              | Valid success `{}`; no textual acknowledgement is required                                        |
| App ignores Search or Enter inserts a newline   | Still dispatch success when the command succeeded; no fabricated submit-confirmed result          |

Use a stable operation such as validate_key_event and bounded reasons for missing
key, unexpected fields, invalid type or unsupported key. Static messages should
tell the publisher to select a supported key. Do not echo arbitrary rejected
config, raw stdout/stderr, serials or text from a focused field in public errors.
Wrap dispatch errors with the current operation pattern and let the existing
attempt/smoke boundary log once. No new per-key success log or event is needed.

The existing engine resolves inputs, commits begin, invokes under the effective
timeout, commits the result and follows the approved edge. Keep its checkpoints,
retry eligibility, Pause/Resume/Cancel, owner shutdown and crash semantics. Do not
perform an extra SQLite write for this node or change timeout into dispatch-only
timing. UI rendering time after successful command completion is not part of a
new built-in post-delay; use existing workflow actions as needed.

No UI hierarchy, screen dimensions, screenshots, filesystem artifacts, helper APK
or network request is needed on the successful key path. There is a fixed small
allowlist check; no schema compilation, catalog reconstruction, history scan or
new goroutine per key event. Existing output/process limits remain in force.

## 5. Registry, version and API integration

- Add the exact type/handler pair to cmd/agent/handlers.go using KeyEvents.Invoke.
  Keep the two existing navigation registrations. NewRegistry must still reject
  missing/mismatched contracts and duplicate registrations.
- Runtime Info must expose all three pairs from the actual enabled registry,
  without resolving ADB or contacting a device. The API must not maintain a
  separate capability list. The smoke tool keeps its existing local registry and
  registers the same callable; it is not the production capability source.
- Update both internal/buildinfo/info.go's fallback and Makefile's default VERSION
  to 0.1.1. Ordinary `make run`, direct `go run`, `make build` and smoke use must
  not require manual linker flags to satisfy the new contract. Preserve explicit
  release VERSION overrides and existing configuration behavior.
- Local compilation emits the normal maximum derived minimum version. A graph
  using only Start/Key Event/End requires 0.1.1; old Back/Home graphs retain their
  current requirement. Keep IR format 1 and required-capability derivation.
- Preserve existing exact derived-minimum enforcement. Changing a Key Event IR's
  declared minimum to 0.1.0 is RUNTIME_IR_MINIMUM_VERSION_INVALID, not a way to
  bypass the feature floor. Testing correct IR against an older Runtime version
  reports RUNTIME_VERSION_UNSUPPORTED. Handler absence/mismatch uses the existing
  compatibility diagnostics rather than falling back to another node.
- POST /runs uses the normal asynchronous admission and execution path.
  Development history/SSE show ordinary attempt outcomes; no new payload field
  or submit status is added. Protected admission keeps its existing diagnostics,
  monitoring filters and privacy boundary and consumes the same installed
  handler/config contract. This feature does not implement the pending Product
  SSE work.

This is handler capability support, not a new public API. The normal Studio
integration can use it after the supporting build is available. Backend catalog
publication alone does not make Runtime ready.

## 6. Bounded implementation order and source map

| Step | Existing location                                                                                                                                                                               | Change                                                                                                                                  |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | [constants/adb.go](../../../../a2matex-runtime/pkg/constants/adb.go)                                                                                                                            | Five named strings and fresh-list accessor                                                                                              |
| 2    | [nodecontract registry.go](../../../../a2matex-runtime/internal/validation/nodecontract/registry.go), [validator.go](../../../../a2matex-runtime/internal/validation/nodecontract/validator.go) | Small string-enum support, defensive slice copy and required Key Event config contract                                                  |
| 3    | [catalog_v1.json](../../../../a2matex-runtime/internal/validation/nodecontract/catalog_v1.json), compilation reference and existing validation/compiler fixtures                                | Add Backend-derived metadata and parity cases; preserve navigation entries                                                              |
| 4    | [command.go](../../../../a2matex-runtime/internal/platform/adb/command.go), [dispatcher.go](../../../../a2matex-runtime/internal/platform/adb/dispatcher.go)                                    | One typed command and validated argument-vector adapter                                                                                 |
| 5    | [key_events.go](../../../../a2matex-runtime/internal/handlers/keyevent/key_events.go)                                                                                                           | Add configurable Invoke; preserve fixed navigation methods                                                                              |
| 6    | [agent handlers.go](../../../../a2matex-runtime/cmd/agent/handlers.go), [buildinfo](../../../../a2matex-runtime/internal/buildinfo/info.go), [Makefile](../../../../a2matex-runtime/Makefile)   | Register, expose executable support, and set default build version                                                                      |
| 7    | Existing handler/dispatcher/registry/validation/attempt/API test suites                                                                                                                         | Focused checks below; no additional test framework                                                                                      |
| 8    | [f-smoke main.go](../../../../a2matex-runtime/test_demo/f-smoke/main.go) and planned examples/key-event/smoke.json                                                                              | Register the same callable in the existing smoke tool and provide an editable fixture                                                   |
| 9    | [A4](../contracts/typed_device_command_v1.md), [IR node matrix](../contracts/runtime_ir_v1.md), [Studio integration](../integration/studio.md) and this spec                                    | At implementation acceptance, add the new supported command/node and record actual verification; keep current readiness labels accurate |

Reuse constructor injection. The handler needs no new dependency, so Wire provider
changes are not expected; never manually edit wire_gen.go. No Backend or Studio
source changes are included. Keep this additive change separate from T04 and
do not renumber or reopen completed Phase F work.

## 7. Tests and acceptance criteria

Agree on new test scope under Runtime AGENTS.md before adding tests. Reuse
existing helpers and controlled ADB runners; do not require a real emulator for
automated contract tests. Native/live checks are separately recorded.

| ID    | Case                                        | Acceptance                                                                                                                                                       |
| ----- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RK-01 | Runtime allowlist vs Backend                | Exact five values/order; caller mutation cannot change later accepted keys                                                                                       |
| RK-02 | Shared enum validation                      | Exact members pass; nil enum retains old behavior; invalid declaration rejected; compiled copy isolated                                                          |
| RK-03 | Graph config matrix                         | All five keys compile; missing/null/number/array/empty/whitespace/alias/lowercase/unlisted/extra config reject with Backend-equivalent diagnostics               |
| RK-04 | IR config/input matrix                      | Same config rules, correct runtimeIr-relative paths; no bindable input or output-data field                                                                      |
| RK-05 | Metadata and compilation                    | Installed handler/defaults/capability/version match Backend; full compiled JSON matches reference                                                                |
| RK-06 | Forged minimum/old version/handler mismatch | Existing precise compatibility errors; zero command dispatch                                                                                                     |
| RK-07 | All five handler calls                      | Correct typed command, original serial/context, non-nil empty output and one Dispatch call                                                                       |
| RK-08 | Invalid internal invocation                 | Wrong config/inputs, missing deadline, bad serial or pre-cancellation fail before dispatch; no mutation of caller maps                                           |
| RK-09 | Direct adapter rejection                    | Unsupported/empty key cannot reach resolver/process even when constructed internally                                                                             |
| RK-10 | Exact argv                                  | One selected key and exact -s serial; no extra flags, commands or fallback                                                                                       |
| RK-11 | Process/context failures                    | Existing unavailable/start/nonzero/disconnect/timeout/cancellation classification preserved; at most one key-event action                                        |
| RK-12 | Fixed navigation regression                 | Existing empty-map behavior, fixed commands, exact argv and registry pairs remain unchanged; extra config still rejected                                         |
| RK-13 | Registry/runtime-info/build version         | New pair plus Back/Home advertised from real registry; startup/info does not touch ADB; fallback/build report supporting version                                 |
| RK-14 | Existing engine integration                 | Valid key commits ordinary begin/finish, returns {}, follows success or existing error policy; failure/cancel never fabricates successful output or redispatches |
| RK-15 | Concurrent devices                          | Shared handler dispatches each invocation's key/serial independently; race check passes                                                                          |
| RK-16 | Smoke tool and API path                     | Editable smoke fixture dispatches; existing local APIs admit freshly compiled graph and expose ordinary history; replay does not dispatch twice                  |
| RK-17 | Platform checks                             | Linux controlled-process tests/build/vet/race and Windows cross-build pass; native Windows separately labeled                                                    |
| RK-18 | App behavior                                | Enter tested in single/multiline fields; Search handling/ignoring recorded honestly; Tab and both navigation choices observed separately                         |

Use shared complete Backend fixture expectations rather than inventing different
messages or a new binding error code. Full Backend reimplementation inside Go
tests is unnecessary. Keep existing targeting, registry, empty-output, input-text,
retry, owner/shutdown and Product admission regressions passing.

## 8. Manual verification after implementation

### 8.1 Prepare and inspect capabilities

1. Configure the existing ADB path and owner-managed Runtime startup for the host.
   On Linux use platform-tools/adb; on Windows use platform-tools/adb.exe. Discover
   the exact connected serial with that same executable's devices -l command.
2. Start the supporting Runtime and use the existing session-token integration.
   GET /api/v1/runtime-info must report runtimeVersion 0.1.1 by default and include
   android.key_event, android.press_back and android.press_home pairs.
3. Verify Key Event compile/validation with the existing Studio/API flow. A valid
   new graph must produce a minimum of 0.1.1 and inputs {} for the key node.
   Invalid keys must fail before a run/action is created.

### 8.2 Editable smoke scenario

During implementation, add examples/key-event/smoke.json using this shape and
register the new handler in the existing f-smoke runner. The placeholder path
and serial must be replaced before running; Windows JSON paths require escaping
backslashes or using forward slashes.

```json
{
  "adbPath": "/absolute/path/to/platform-tools/adb",
  "adbSerial": "YOUR_DEVICE_SERIAL",
  "steps": [
    { "type": "flow.start" },
    {
      "type": "flow.delay",
      "inputs": { "durationMs": 1000 },
      "timeoutMs": 3000
    },
    {
      "type": "android.key_event",
      "config": { "keyCode": "KEYCODE_ENTER" }
    },
    { "type": "flow.end" }
  ]
}
```

From test_demo/f-smoke run:

```bash
go run . ../../examples/key-event/smoke.json
```

Prepare/focus the desired field and enter sample text first. Change only keyCode
to test another allowed key. Expect Start, Delay, Key Event and End to finish
with empty output for the key. Observe the app separately: OK {} is command
completion, not a screenshot or confirmation that search occurred.

This smoke path checks handler/ADB behavior. It is not evidence of normal run
admission, attempt checkpoints, SQLite history or SSE; verify those through the
API path below. Existing Back/Home fixtures must continue to work.

In this checkout, test_demo is intentionally gitignored. The existing local
f-smoke runner was updated without changing that policy; it is not a shipped
entry point. The examples/key-event/smoke.json file is a reviewable example.
Members without the local smoke tool can use the supported API path below.

### 8.3 Existing API and application acceptance

Create a normal Start -> Key Event -> End graph using the Backend spec's node
fragment, empty input schema and valid success edges. Compile it through the
existing local endpoint. Send the returned complete Runtime IR to POST /api/v1/runs
with one ready serial and empty device inputs. Use a **new requestId UUID for
each new physical test**: replay of an earlier request deliberately does not
dispatch another key.

Observe the accepted run through its existing snapshot, attempt-history and SSE
APIs. It must settle through the ordinary engine with one new key attempt and
{} successful output, or the current classified failure. Validation failures
must not create execution records. Test Pause/Cancel through current controls,
not by adding another key option or endpoint.

| Prepared app state                                    | Key/test                                  | Observe                                                                          |
| ----------------------------------------------------- | ----------------------------------------- | -------------------------------------------------------------------------------- |
| Focused browser search/address field with sample text | Enter                                     | App may start navigation/search; confirm its actual screen behavior              |
| Focused ordinary multiline field in an installed app  | Enter                                     | Newline is an acceptable app result; Runtime must not claim submit confirmation  |
| App supporting the hardware Search key                | Search                                    | Record actual handling; an ignored key is not command failure when ADB succeeded |
| App with multiple focusable fields                    | Tab                                       | Record focus movement if supported                                               |
| Android Settings subpage                              | Back, then existing Press Back separately | Same fixed key behavior, one action per invocation                               |
| Android Settings main screen                          | Home, then existing Press Home separately | Both reach the launcher under the normal app state                               |
| Invalid key or missing key                            | Compile/handler negative case             | Precise diagnostic/classified error and no action                                |

If no suitable multiline or Search-handling app is installed, mark that live
case unverified rather than replacing it with a mocked success claim. No real
form submission or network result is guaranteed by this feature.

## 9. Completion and handoff

Runtime implementation is reviewable when the enum contract, projection, typed
command, handler, registrations, build defaults, smoke example and focused tests
are complete; report edited files and actual checks. Record native Windows/live
device limitations explicitly. Update the supporting contracts/matrix and this
status only after code verification; no database migration/publication is needed
in Runtime.

Studio consumes the Backend's existing required enum config and normal APIs.
Its publisher setup remains specified in the Backend handoff; Runtime adds no
separate UI protocol. Backend publication, Studio UI acceptance and native/device
acceptance remain separately observable. Dedicated IME actions, extra keys,
combinations and automatic submission require future contract changes.

## 10. Implementation verification — 2026-11-29

The default build/fallback version is 0.1.1. The installed catalog has 16 node
contracts and the enabled handler registry adds Key Event while preserving the
existing Press Back/Home pairs. Shared string-enum validation, defensive enum
copying, the typed command, handler guards and dispatcher argv are implemented
in the existing packages. There is no new endpoint, dependency, migration or
per-key persistence path.

The Backend-derived metadata matches the approved definition's canonical SHA-256
`eb783960e2283319b957992a2bc745fe69c738ee0bc7d1e0adf5be55d61e2a66`.
See the Runtime compilation reference for the source checkout and limits of the
parity evidence. Backend source was read without modifying it or publishing data.

### Checks actually performed

| Check                                                                                         | Result                                                                                                               |
| --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Existing full Runtime suite, go test ./...                                                    | Passed, including existing local HTTP/process regressions                                                            |
| Existing race checks for keyevent, adb, nodecontract, validation/service, attempts and runner | Passed                                                                                                               |
| go vet ./...                                                                                  | Passed                                                                                                               |
| make fmt/build                                                                                | Passed; build command embeds version 0.1.1                                                                           |
| GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build ./cmd/agent                                  | Cross-build passed; not a native Windows run                                                                         |
| Existing f-smoke tool with a controlled executable                                            | All five source-derived keys produced the exact selected serial/key argv and {} output; fixed Back/Home still worked |
| Smoke with KEYCODE_POWER or a missing key                                                     | COMMAND_INPUT_UNSUPPORTED; no new action recorded                                                                    |
| Formatting, documentation links/JSON and diff whitespace                                      | Passed                                                                                                               |

The controlled executable accepted only the expected seven-argument device
command and recorded its key. Its seven actions were the five allowed enum
values followed by the existing Back and Home nodes. No connected emulator,
real adb executable, customer run, database migration or catalog seed was used
for that smoke check. The editable example is examples/key-event/smoke.json.

### Test scope and remaining acceptance

The user selected **existing tests only**. Only current registry inventory/config
expectations were adapted; no new test functions, test files or parity test cases
were added. Existing compilation/binding/targeting fixtures remain unchanged.
The planned new enum/IR diagnostic matrix, new-key-specific engine/control and
concurrency cases are therefore not separately automated by this change.
Existing generic execution/control/race regressions passing is not equivalent to
executing every RK case with this new node.

RK-17 native Windows and RK-18 actual app behavior remain unverified. In
particular, no claim is made that Enter submitted a real form or that a given app
handled Search. Studio UI integration and Backend catalog publication remain
separate. The existing T03 working changes were preserved; no additional cleanup
or loop implementation was included.
