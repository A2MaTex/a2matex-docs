# Phase J — Protected package execution and Launcher integration

## Overview

**Resumption — 2026-12-06:** the [J13 implementation spec](../j_protected_execution/j13_authorization_state_signals.md)
is implemented against T22/T23 and the [ordered plan](../../../phase_j_implementation.md).
Authorization GET, safe Product SSE, frozen admission replay and bounded
publication are controlled-verified; see its evidence and known boundary issue. Launcher step 26 includes T24; J14 live-only
reauthorization and outstanding T23 host/sustained acceptance remain separate.

**J14 implementation — 2026-12-07:** [live reauthorization and resume](../j_protected_execution/j14_reauthorization_resume.md)
is implemented with focused controlled/race acceptance. Backend reauthorization
is implemented; real/native acceptance and inherited release gates remain open.
The existing receipt schema needs no migration.

**J15 tooling — 2026-12-08:** [real Backend integration acceptance](../j_protected_execution/j15_backend_integration_acceptance.md)
now has an opt-in HTTP harness, portable controlled ADB and four focused local
acceptance groups. See [J15 results](../j_protected_execution/j15_results.md).
Launcher implementation remains separate; real Backend/native acceptance is open.

**J16 specification — 2026-12-08:** [Launcher acceptance preparation](../j_protected_execution/j16_launcher_acceptance_preparation.md)
is ready for the developer's delivery. It maps guide sections and source
responsibilities to prioritized native review cases. Launcher review, guide
reconciliation and final acceptance are deferred until that delivery is available.

Phase J adds a protected Product API family beside Studio's Development APIs.
Launcher first reads an installed package's public input schema, then prepares
an authorization session only after the customer confirms Run. Backend issues
a signed lease and a session-encrypted key envelope. Runtime verifies them,
decrypts in RAM, and reuses the existing G/H engine.

```mermaid
flowchart TD
    C[J1 Production contracts and fixtures] --> P[J2-J3 package access and verification]
    P --> S[J4 public input-schema API]
    S --> F[Launcher renders the package-bound form]
    F --> A[J5 sessions and J10 preparation API]
    A --> B[Separate Backend authorization task]
    B --> V[J6-J9 lease, envelope, RAM load and attempt gate]
    V --> R[J11 protected start and safe Product projections]
    V -->|Invalid| X[Safe failure, no node dispatch and cleanup]
    R --> N[J12 renewal and J13 public state and events]
    N -->|Hard expiry| E[Pause and release protected workflow and keys]
    E --> U[J14 fresh-session reauthorization and live resume]
    U --> R
    N --> T[J15 Backend integration and J16 Launcher acceptance preparation]
    T --> M[Separate manual Linux and Windows acceptance]
```

**Status:** J1's [contract specification](../j_protected_execution/j1_production_contracts.md)
and test-only protocol fixtures are delivered. The [J2 reader](../j_protected_execution/j2_constrained_package_reading.md#implementation-evidence--2026-11-25) is implemented with focused Linux verification and a Windows cross-build; native Windows and actual Backend-download acceptance remain pending. The [J3 verifier](../j_protected_execution/j3_manifest_package_verification.md#implementation-evidence--2026-11-26) is implemented with focused Linux/race verification and a Windows cross-build; native Windows and actual Backend-download acceptance remain pending. J4 schema inspection is implemented with focused package/API/race checks, actual managed-agent Linux verification and a Windows cross-build. Native Windows and real Backend-download acceptance remain pending. The [J5 internal session service](../j_protected_execution/j5_authorization_sessions.md#implementation-evidence--2026-11-26) is implemented and freshly reverified with Linux/package/API/race checks and a Windows cross-build. [J6 lease verification](../j_protected_execution/j6_lease_verification.md) is implemented with 22 Backend v2 cases, focused Linux/race verification and
Windows test cross-builds; native Windows remains pending. [J7 key-envelope opening](../j_protected_execution/j7_key_envelope_opening.md#implementation-evidence--2026-11-27) is implemented with all 11 Backend v3 cases, actual J6/J5 handoffs, focused Linux/race checks and Windows cross-builds. Native Windows/live integration and the existing missing process-harness gate remain pending. [J8 protected workflow loading](../j_protected_execution/j8_protected_workflow_loading.md#implementation-evidence--2026-11-27) is implemented with Node known answers, real G1 inputs and J5–J8 handoffs, internal/API/race checks and Windows cross-builds. Native/live acceptance and the existing missing process-harness gate remain pending. [J9 authorization gate and hard expiry](../j_protected_execution/j9_authorization_gate_hard_expiry.md) is internally implemented and verified; actual protected-owner wiring remains J11. [J10 session-preparation API](../j_protected_execution/j10_session_preparation_api.md) is implemented with focused/actual-agent Linux verification and Windows cross-builds. Native/live acceptance remains pending. J11 is [implemented](../j_protected_execution/j11_protected_start_api.md); [J12](../j_protected_execution/j12_renewal_acceptance.md) is implemented; [J13](../j_protected_execution/j13_authorization_state_signals.md) is implemented; J14 is implemented with focused acceptance; J15 acceptance tooling is implemented with live/native gates open; J16 has a prepared review spec; delivery review and native acceptance remain pending. Real Backend/customer/device and native Windows acceptance remain pending.
Package-schema inspection and pending-session preparation are available for
Production integration. Initial protected run/snapshot/control APIs are also
implemented; renewal acceptance is also implemented. Product SSE is implemented in J13; fresh reauthorization is implemented in J14. Backend START issuance, the protected
public authorization/envelope API and signed v2/v3 fixtures are implemented.
Backend renewal and its public renewal fixtures are also implemented; Runtime
installation is implemented in J12 with Linux agent/race verification and Windows cross-builds.
Customer permission deployment and live customer/Release acceptance remain pending.
The current Runtime POST /runs remains Development-only.

## One execution order and platform ownership

Follow [phase_j_implementation.md](../../../phase_j_implementation.md) **row by
row**, including its intervening Backend, Launcher and manual tasks. The J
numbers below belong only to Runtime; they are not cross-platform work packages.
This J1–J16 index replaces the prior index. J4 is public schema reading;
all new specifications and handoffs use the numbers below.

| Step                                                      | Runtime responsibility                      | Ordered-plan step | Observable checkout                                                                                                                                                                                     |
| --------------------------------------------------------- | ------------------------------------------- | ----------------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [J1](../j_protected_execution/j1_production_contracts.md) | Production contracts                        |                 1 | Contract and protocol fixtures delivered; runtime implementation remains in later phases.                                                                                                               |
| [J2](../j_protected_execution/j2_constrained_package_reading.md) | Constrained package reading                 |                 5 | Reader implemented; focused Linux tests/race checks and Windows cross-build pass. Native Windows and actual Backend-download acceptance pending; returns bounded, unverified ZIP/member bytes.                                                                                                        |
| [J3](../j_protected_execution/j3_manifest_package_verification.md)                                                        | Manifest and package verification           |                 6 | Verifier implemented; focused Linux tests/race/vet/build and Windows cross-build pass. Verifies identity/hash, manifest/schema and compatibility; native Windows/real Backend download remain pending. No endpoint, decryption or execution.                                                                                                                                 |
| [J4](../j_protected_execution/j4_package_input_schema_api.md) | Package input-schema API | 7 | Implemented: authenticated two-field inspection, public schema/actual hash, generic errors and no execution side effects. Linux/API/race/actual-agent checks and Windows cross-build pass; native Windows/real Backend package acceptance pending. |
| [J5](../j_protected_execution/j5_authorization_sessions.md) | Authorization sessions | 10 | Internal service restored and freshly verified: owner/package-bound RAM sessions, temporary RSA keys, bounded replay/expiry and one-time material transfer. Linux/package/API/race/vet/build and Windows cross-build pass. HTTP/engine composition, native Windows and Backend authorization remain deferred. |
| [J6](../j_protected_execution/j6_lease_verification.md) | Lease verification | 14 | Internal verifier implemented: strict Ed25519/claims, package/session bindings, anchored deadlines and pure update/replay predicates. All 22 Backend v2 vectors, focused Linux/race tests and Windows test cross-builds pass. Native Windows/live HTTP composition remain pending; no endpoint or session consumption. |
| [J7](../j_protected_execution/j7_key_envelope_opening.md) | Key-envelope opening | 16 | Implemented internal opening: exact five-field/session/key binding, RSA-OAEP-SHA256 and callback-scoped key cleanup. All 11 Backend v3 cases, actual J6/J5 seams, Linux/race/vet/build and Windows cross-builds pass. Native Windows/live integration and the existing missing G22/H14/H15 harness gate remain pending; no endpoint or workflow loading. |
| [J8](../j_protected_execution/j8_protected_workflow_loading.md) | Protected workflow loading | 17 | Implemented internal RAM loading: bounded GCM, real G1/input validation, metadata/schema consistency, exact-byte hash and explicit cleanup/input transfer. Node known answers, J5–J8 composition, internal/API/race checks, Linux build/vet and Windows cross-builds pass. Native/live acceptance and the existing missing process-harness gate remain pending; no endpoint or execution. |
| [J9](../j_protected_execution/j9_authorization_gate_hard_expiry.md) | Authorization gate and hard expiry | 18 | Implemented internal controller: exact attempt budgets, monotonic refresh/expiry fences, joined owner coordination, confirmed pause before definition release and bounded fatal fallback. Focused/SQLite/RAM/race checks, internal/API regressions, Linux build/vet and Windows cross-builds pass. Real owner/dispatch/continuation wiring remains J11; native/live acceptance and existing process-harness failures remain pending. No public API or migration. |
| [J10](../j_protected_execution/j10_session_preparation_api.md) | Session-preparation API | 19 | Implemented: authenticated POST /product-sessions over J5, strict DTOs, 201/200 replay metadata, J1/J6 trust configuration and owner-managed startup/cleanup. Internal/API/race/vet, actual-agent Linux preparation with retained SQLite history, Linux build and Windows cross-builds pass. Native Windows/live Backend/Launcher acceptance and existing missing process harnesses remain pending. REAUTHORIZE is delivered in J14; protected start is J11. |
| [J11](../j_protected_execution/j11_protected_start_api.md) | Protected start API | 21 | Implemented: fixed-identity protected admission, J5–J9 composition, real begin/invoke gates and graph-free expiry parking, atomic SQLite provenance, safe Product reads/controls and Development disclosure fences. Focused/race/internal regressions and actual-agent Linux checks pass; native Windows and real Backend/device acceptance pending. J12–J14 verification is recorded in their own rows. |
| [J12](../j_protected_execution/j12_renewal_acceptance.md) | Renewal acceptance | 24 | Implemented: strict local renewal API, same-owner verification/install, atomic safe receipts/provenance, lease-sequence callback fences and budget-only hold release with user Pause preserved. Linux full/focused/race/managed-agent checks, build/vet and Windows build/test cross-compilation pass. No decryption or authorization event changes; J13/J14 and real/native acceptance remain separate. |
| [J13](../j_protected_execution/j13_authorization_state_signals.md) | Authorization state and signals | 25 | Implemented: authorization GET, safe Product SSE, atomic durable publication and frozen admission replay. Focused/race and controlled two-device built-agent checks pass; guides updated for Launcher step 26/T24. Runtime 0.3.0. Pre-existing protected-loop begin/dispatch boundary race reproduced on unchanged HEAD remains open; native/live/load/soak acceptance is separate. |
| [J14](../j_protected_execution/j14_reauthorization_resume.md) | Reauthorization and resume | 29 | Implemented: live expired-target preparation, same-owner grant/definition reload, atomic session/receipt/ACTIVE event and receipt-first replay. Focused protocol/API/SQLite/continuation/control/race checks pass; no migration or restart resume. Linux build/vet and Windows cross-build verified; inherited regression gates and real/native acceptance remain open. |
| [J15](../j_protected_execution/j15_backend_integration_acceptance.md) | Real Backend integration acceptance | 32 | Tooling implemented: opt-in Backend HTTP harness, portable controlled ADB, editable graphs and focused Linux acceptance. Live Backend/customer/device, native Windows and sustained gates remain open; see J15 results. No Launcher UI dependency. |
| [J16](../j_protected_execution/j16_launcher_acceptance_preparation.md) | Launcher integration acceptance preparation | 33 | Spec ready. Return after Launcher delivery for source/guide review, prioritized Linux/Windows scenarios and evidence recording. No Launcher or final native acceptance is claimed; J15/T23 gates remain open. |

## Integration and security gates

- J1 fixes exact [Product routes, types and policy](../j_protected_execution/j1_production_contracts.md#4-runtime-production-endpoint-inventory)
  and matching Backend contracts. Separate Backend tasks implement immutable
  package consistency, entitled download, lease persistence, issuance, envelopes
  and renewal **before** their dependent Runtime/manual steps.
- J2/J3 reuse the [three-entry package format](../../a2matex-backend/product_submission_release/product_release.md#6-zip-package-contract).
  J4 exposes only its public schema and identity, without decryption or a lease.
- J5/J7/J8 implement secret cleanup with material creation/opening/loading.
  J9 enforces attempt budgets and hard expiry. J11 must not enable start before
  J6–J9 and the Product privacy fences are implemented and verified.
- J11 persists minimal provenance, not protected IR, keys, tokens or input maps.
  Product snapshots/controls and J13 Product events have separate projections;
  Development history/artifact/event APIs cannot bypass Product disclosure.
  Reuse repositories/streaming/engine code, not a second database or broker.
- Ordinary renewal reuses the active decrypted IR. J14 requires a fresh key,
  advancing same-family authorization, the same package and confirmed live
  checkpoint. It preserves live RAM execution state and never resumes old runs
  after Runtime restart or blindly redispatches uncertain Android work.
- Local session authentication, customer Backend authentication and signed
  Product execution permission are distinct. There is no global mode flag,
  commercial device ceiling or automatic hardware-based selection reduction.
- Backend schema migrations are prepared/reviewed by the implementation task
  and applied only by the user at the ordered manual database step.

## Completion and guides

Update the [Launcher handoff](../integration/launcher.md) and shared API reference
with each implemented endpoint, its exact requests/statuses/retry behavior and
stated host evidence. J1 examples are contracts, not a runnable-build guide.
J15 tests a real Backend exchange; J16 prepares final Launcher acceptance.
The final manual row verifies the actual Launcher on Linux and Windows.
Neither fixtures, cross-compilation nor documentation alone closes that gate.

The shared business/security sources remain
[Production authorization](../../../specifications/production_execution_authorization_v1.md)
and [key security](../../../specifications/cryptographic_key_security.md).
