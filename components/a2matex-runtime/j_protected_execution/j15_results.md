# J15 — Implementation and acceptance evidence

## Overview

The opt-in HTTP acceptance harness, portable controlled ADB executable, editable
workflow/config examples and setup guide are implemented for Runtime **0.3.0**.
Focused Linux acceptance and relevant regressions pass. This delivery did not
call a live Backend, execute commands on Android, or run native Windows.

The harness can perform the Launcher sequence independently of its UI. It still
needs real test accounts, published Backend-built Releases and matching public
signing trust before live acceptance can be recorded.

## Delivered behavior

| Area | Delivered |
| --- | --- |
| Explicit opt-in | TestJ15BackendIntegration skips without -j15-config. Invalid supplied configuration fails instead of using mock Backend data |
| Real HTTP sequence | Download/hash/size, schema, selected-device readiness, START preparation/issuance/admission, Product SSE, snapshots and replay |
| Permission lifecycle | Backend renewal followed by local installation, retained exact mutation retries, explicit Pause, hard expiry, fresh-session reauthorization, Resume and Cancel |
| Negative paths | Local/Backend authentication, entitlement-specific denial, package hash, unknown session, tampered signature/envelope/package and mismatched signing trust |
| Process lifecycle | Private owner-stdio startup, actual readiness before each operation/retry, isolated SQLite, crash/reopen replay and intentional shutdown |
| Evidence | Allowlisted JSON report, package/build fingerprints, public state/counts, bounded command-digest journals and in-memory SSE buffers. No persisted token/grant request archive |

See [usage and preparation](../../../../a2matex-runtime/examples/j15/README.md)
and the [J15 acceptance contract](j15_backend_integration_acceptance.md).

## Executed checks — 2026-12-08

Linux amd64, repository toolchain Go 1.27.4. The checkout includes existing
uncommitted J14 work; it was preserved. No Backend, Studio or Launcher source was
changed. All SQLite writes were to disposable test stores. Builds were retained
under Runtime bin; no binaries were copied to another application.

| Check | Result / evidence |
| --- | --- |
| Four focused harness groups | Passed: configuration/download, retained requests/cancellation, event framing/privacy and owned-agent HTTP/recovery |
| Actual-agent finite graph | Passed with controlled ADB: Tap, Check Element, Read Text, Flow/Global variables, output-bound Input Text, publisher messages, initial SSE replay, saved START and retained result after reopen |
| Editable examples | Both finite/cyclic editor graphs compile through the current Runtime compiler. Tap coordinates are literals, and Global writes serialize scope RUN_GROUP |
| Focused race acceptance | Passed after final harness changes, including actual agent/SSE, bounded message waiting, stopped-store secret checks and readiness on retries |
| Restored package fixture | Reader, verifier and session suites passed with the exact 4,356-byte public J1 ZIP, SHA-256 09ec3f0a6a578539e18362027fa907be68257a5590d6a8b8eb6072481ad71d01 |
| Package/session HTTP regressions | Existing TestPackageSchema and TestProductSession checks passed in internal/api |
| Relevant full suites | productrun, productauthorization, repositories, api/productruns, executionlease and keyenvelope passed. api/productsessions has no package-local test files, with its HTTP tests covered above |
| Prior loop/START failures | The protected-loop renewal/expiry and concurrent-START tests passed three audit repetitions and the relevant regression run. No production fix was made; this does not establish that every intermittent condition is eliminated |
| Formatting/build/vet/diff | make fmt, make build, go vet ./... and diff checks passed |
| Windows cross-builds | Agent, productrun test binary and portable controlled ADB helper cross-build. This is compilation evidence only |
| Live invocation without config | Compiles and skips explicitly, with no Backend connection or real device command |

Local logs on the verification host:

- /tmp/a2matex-j15-audit.log
- /tmp/a2matex-j15-fixture.log and /tmp/a2matex-j15-api.log
- /tmp/a2matex-j15-full-regressions.log
- /tmp/a2matex-j15-race-final.log
- /tmp/a2matex-j15-vet-final.log and /tmp/a2matex-j15-build.log
- /tmp/a2matex-j15-windows-test.log and /tmp/a2matex-j15-windows-adb.log

These logs are local evidence, not a committed customer archive. New live runs
write their own redacted results.json into an operator-selected empty directory.

## Corrections during verification

The initial agent fixture reused unmodified encrypted bytes, so it had no added
messages and the message wait stalled. The fixture now recompiles/re-encrypts the
readable finite graph. Message observation is bounded and fails promptly.

Compiler checks rejected a proposed dynamic Tap coordinate and GLOBAL write
scope. The examples were corrected to the existing literal targeting and
RUN_GROUP contracts. No production targeting/variable behavior was changed.

Presigned storage URLs need their original query string. The harness validates
the URL without dropping that signature, never forwards Backend Bearer to
storage, and restricts download redirects to the original origin.

A privacy assertion initially treated a screen-read node output as forbidden
SQLite material. Existing D4/J11 intentionally keep technical attempt outputs
while denying Product disclosure. The corrected test separately checks tokens,
compact grants and a value used only in a scoped variable. The guide explicitly
warns that private technical history can contain Read Text outputs. No checkpoint
or privacy policy was silently changed to make the test pass.

## Open acceptance gates

| Gate | Status / what is needed |
| --- | --- |
| Real Backend-built finite and cyclic Releases | Pending: publish the supplied source graphs through the normal build flow, record Backend/Release provenance and use returned download metadata |
| Live START/renewal/reauthorization | Pending: run the opt-in client with entitled/denied test users and matching trust. Local fixture signing is not this evidence |
| Optional installed older Release | Pending until a still-eligible older Release is provisioned and selected explicitly |
| Actual Android behavior | Pending: safe test app, explicit serials, real selector/focus/coordinates and human observation. HTTP dispatch success is not UI/business success |
| Native Windows execution | Pending: execute the client with a Windows binary/store/owner channel on Windows, including redirected Documents paths where applicable |
| Sustained capacity / overnight | Pending: carry applicable T23 8–12-hour and real-device evidence forward. No new performance or storage-capacity claim is made here |
| Intermittent regression history | Prior boundary issues remain tracked until required release verification closes them. The present audit passed, with no claim of a source-level repair |
| Launcher integration | Pending developer delivery/review for installation UI, account handling, monitoring/reconnect, renewal, reauthorization and owner controls |

J15 **tooling is implemented**. J15 **live integration acceptance remains open**.
J16 may use the delivered client and guide to prepare its handoff, but neither
Phase J nor the final Launcher acceptance is complete from this delivery.
