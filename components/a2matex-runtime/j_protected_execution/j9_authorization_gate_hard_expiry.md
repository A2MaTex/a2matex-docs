# J9 — Authorization gate and hard expiry

## Overview

J9 decides whether an authorized Product execution may begin its next attempt,
when it needs renewal, and what must happen when its lease expires. It uses J6's
verified monotonic deadlines. A lease nearing its refresh time can still permit
work; a lease without enough remaining attempt budget must park before dispatch.
At hard expiry the gate closes immediately, then the execution owner joins work,
confirms a safe pause and releases the protected definition.

J9 delivers an **internal gate and expiry coordinator**. It does not expose APIs,
start Product runs, renew leases or retrofit the Development execution path.
J11 installs its execution-owner/attempt adapters before protected start becomes
available. This boundary keeps the phase small without claiming the existing H
pause implementation already supports protected unloading and live reattachment.

```mermaid
flowchart TD
    V[J6 verified grant and monotonic deadlines] --> G[J9 group authorization gate]
    G --> C[Check actual next-node timeout before BeginAttempt]
    C -->|Enough budget| A[Owner may proceed after final dispatch check]
    C -->|Insufficient budget| H[Fence new group attempts and request budget pause]
    T[Refresh deadline] --> R[Renewal required; work may continue if budget fits]
    T2[Hard expiry] --> F[Immediately fence begins retries and dispatch]
    H --> O[Execution-owner quiescence and confirmed pause]
    F --> O
    O -->|Safe expiry pause confirmed| D[Join graph borrowers and release protected definition]
    D --> E[Settled EXPIRED; retain live execution state]
    O -->|Uncertain result or failed settlement| X[Existing fatal-stop path; no resumable claim]
    E -.-> U[J14 fresh-session reload and live resume: deferred]
    R -.-> N[J12 renewal and J13 public state/events: deferred]
```

**Status: internal J9 controller implemented and verified — 2026-11-27.**
J6–J8 are internally verified. Production admission, concrete G/H owner wiring,
durable Product provenance/events and native/live acceptance remain later work.
No Postman endpoint or new SQLite schema is introduced here.

Read with [J1 attempt/expiry rules](j1_production_contracts.md#7-renewal-expiry-reauthorization-and-ram-ownership),
[J6 verified deadlines](j6_lease_verification.md#6-effective-time-and-monotonic-deadlines),
[J8 ownership](j8_protected_workflow_loading.md#8-loaded-ownership-input-transfer-and-cleanup),
[execution state](../contracts/execution_state_v1.md), and the
[ordered implementation plan](../../../phase_j_implementation.md).

## 1. Delivery boundary and current implementation gaps

| Component | Existing behavior | J9 / integration responsibility |
| --- | --- | --- |
| executionlease.Verified | Immutable claims and anchored RefreshAt/ExpiresAt | J9 consumes these deadlines; no second signature parser or clock correction. |
| productworkflow.Loaded | Owns checked definition; TakeInputs transfers live input ownership | The execution owner joins borrowers before Close. J9 requests that release only after safe expiry settlement. |
| runner.Request.BeforeAttempt | Called around each loop, including after a retry wait; Boundary contains no timeout | J11 adapter must look up the actual next node and supply its timeout. The current callback alone cannot enforce the full gate. |
| attempts.Coordinator.Run | Resolves inputs, checkpoints BeginAttempt, invokes and checkpoints completion | J11 installs a final authorization check after preparation/before BeginAttempt and another before invocation. No handler starts from an old gate decision. |
| H Pause/Resume | Pauses at confirmed boundaries while retaining running goroutines/runner references | Reuse checkpoint semantics; protected unloading needs an owner adapter that can detach continuations and join graph borrowers. |
| executionlifecycle.groupExecution.close | Closes the variable store and retires the whole group | It is terminal cleanup, not authorization expiry. Expiry preserves the live store and execution identity. |
| CheckpointService.PauseGroup | Existing exact-boundary pause transaction and commit-unknown reconciliation | Reuse through the injected pause writer in J9 tests; Product metadata/event composition is later J11/J13 work. |

J9 code belongs in `internal/services/productauthorization`, using shared
constants/errors and a small trusted owner port. It must not import HTTP, ADB,
Backend clients, package readers or repositories to reconstruct a running group.
There is one controller per Product group, not one lease/timer per device.

**Implemented by J9:** budget/time decisions, group hold/expiry fences, one
owner-bound monitor, ordered quiesce/pause/release coordination, internal snapshots
and focused policy/checkpoint/cleanup tests.

**Installed by J11:** real protected-owner adapter, every actual begin/dispatch
hook, same-process continuation ownership, provenance-aware checkpoint writer,
controls/privacy and public admission. Development keeps its current behavior.
J9 completion is not proof that live Product execution is already protected.

No new migration, configuration knob, dependency, device ceiling, global cache,
automatic Backend renewal or generic workflow scheduler is required.

## 2. Internal API and trusted dependencies

The following contract fixes responsibilities; types may be split between
`gate.go`, `expiry.go` and `owner.go` for review.

```go
type Decision struct {
    Kind       constants.ProductAttemptDecision `json:"-"` // ALLOW, HOLD, EXPIRED, ENDED
    Generation uint64                           `json:"-"`
    Revision   uint64                           `json:"-"`
}

type Snapshot struct {
    Phase         constants.ProductAuthorizationPhase `json:"-"`
    Generation    uint64                              `json:"-"`
    Revision      uint64                              `json:"-"`
    BudgetBlocked bool                                `json:"-"`
    RenewalReason constants.ProductRenewalReason       `json:"-"`
    ExecutionID      string    `json:"-"`
    RuntimeSessionID string    `json:"-"`
    LeaseFamilyID    string    `json:"-"`
    Sequence         int64     `json:"-"`
    RefreshAt        time.Time `json:"-"`
    ExpiresAt        time.Time `json:"-"`
}

type Quiescence struct {
    ExecutionID    string               `json:"-"`
    Generation     uint64               `json:"-"`
    Members        []execution.Boundary `json:"-"`
    PauseConfirmed bool                `json:"-"`
    Terminal       bool                `json:"-"`
}

type Owner interface {
    Quiesce(context.Context, string, uint64, constants.ProductQuiesceMode) (Quiescence, error)
    ReleaseDefinition(context.Context, string, uint64) error
    Fail(error)
}

type PauseWriter interface {
    Pause(context.Context, execution.GroupControlRequest) (execution.GroupControlResult, error)
}

type Clock interface {
    Now() time.Time
    NewTimer(time.Duration) Timer
}
type Timer interface {
    C() <-chan time.Time
    Stop() bool
}

type Options struct { Clock Clock } // nil means standard monotonic-capable time
func New(grant *executionlease.Verified, owner Owner, writer PauseWriter, options Options) (*Controller, error)
func (c *Controller) CheckInitial(context.Context, int64) error
func (c *Controller) BeforeAttempt(context.Context, int64) (Decision, error)
func (c *Controller) BeforeDispatch(context.Context, int64, Decision) (Decision, error)
func (c *Controller) Snapshot() Snapshot
func (c *Controller) Changed() <-chan struct{}
func (c *Controller) Run(ownerContext context.Context) error
func (c *Controller) End()
```

Timeout parameters are the actual validated node timeout in milliseconds. They
are not supplied independently by Launcher. Reject values outside existing
`validation.NodeTimeoutMaxMS` rules and nil/zero/unusable grants/dependencies.
Do not accept a map of caller claims instead of a successfully verified grant.
Reject typed-nil dependencies; reuse the project's small constructor guards.

CheckInitial is a pure pre-admission check. New starts no goroutine. The trusted
owner calls Run once after confirmed admission and joins it on retirement.
Run belongs to the process/group owner, never the POST request context. End is
idempotent, closes the authorization fence, wakes Run and does not cancel a group
or write a terminal checkpoint itself. It also cancels the controller's current
coordination wait, if any, without cancelling the owning execution context.
Join Run before disposing its owner adapter; an End-induced cancellation is an
expected exit, not an infrastructure failure. End before Run leaves no monitor
to start. A terminal owner still releases its own protected resources.

Generation identifies the installed grant, initially one; Revision changes when
internal permission/phase changes. Neither is a client-selected lease sequence.
Current grant replacement is not implemented here. J12/J14 later validate and
atomically install replacements under this same owner, advancing generation and
rejecting stale timer/owner acknowledgements.

Snapshot, Decision and Quiescence have no automatic public JSON form. Snapshot
contains only immutable grant IDs/sequence/times and internal control flags.
Keep the original compact lease, Backend response, private keys, Loaded and
execution values out of the controller.

## 3. Exact budget and time rules

For the actual next node, compare durations without flooring remaining time:

```text
required = node.timeoutMs * time.Millisecond + 2 * time.Second
remaining = verified.ExpiresAt() - clock.Now()
ALLOW requires required <= remaining and no hold/expiry/end fence
```

For a 5,000 ms node timeout, 7,000 ms remaining fits exactly; 6,999 ms does not.
Use the node's declared timeout, not its Delay duration, expected ADB latency or
an estimated dispatch time. Time spent paused does not restore either budget.

Add the 2,000 ms protocol margin in `pkg/constants/product_authorization.go`.
Reuse the existing timeout maximum and CheckpointTimeout. Never shorten a node's
timeout, extend a deadline, add expiry skew, count a denied attempt, dispatch a
probe command or create a retry/error branch to get around insufficient budget.

| Situation | Decision / effect |
| --- | --- |
| Initial entry fits, including exact equality | CheckInitial succeeds; later final checks are still required. |
| Initial entry does not fit, or lease expired before admission | Existing ErrExecutionLeaseInvalid; future AUTHORIZATION_INVALID. No admission or renewal-required event is created. |
| Active lease before refresh, next attempt fits | ALLOW. |
| RefreshAt reached, next attempt fits | RENEWAL_REQUIRED with first reason SCHEDULED; still ALLOW. Refresh is not expiry. |
| Active lease, next attempt does not fit | First reason ATTEMPT_BUDGET if not already renewal-required; set sticky group BudgetBlocked and return HOLD. |
| Already budget-held | HOLD for all group members, even if another device's shorter node could fit. This deliberately uses one coarse group pause for MVP. |
| Exactly at/after ExpiresAt | Fence and return EXPIRED, irrespective of user pause, retry wait or timer delivery. |
| Ended/terminal owner | ENDED; no future begin/dispatch permission. |

The first renewal reason per grant is stable. A later budget shortage after a
scheduled refresh sets BudgetBlocked but does not create a second renewal-required
transition. Repeated reads/checks do not extend times or repeatedly advance phase.
Budget hold cannot clear itself while the same grant loses time; a later accepted
renewal can clear only the authorization hold, not a user's Pause intent.

Use J6's anchored monotonic RefreshAt/ExpiresAt directly. Never recompute them
from request arrival, Backend serverTime or new samples of wall time. Production
Clock.Now returns time.Now with its monotonic component. A broken injected clock
that moves backward or returns invalid instants fails closed; it cannot lengthen
authorization. Fake clocks/timers are internal test dependencies, not config/API.

## 4. Attempt and dispatch race contract

An ALLOW Decision is a short-lived observation, not a transferable permit or
reservation of future lease time. The real owner adapter installed by J11 must:

1. Check the next node after actual node lookup and after any retry/backoff or
   user Resume. A loop-top Boundary without its node timeout is insufficient.
2. Recheck after binding/preparation immediately before BeginAttempt. HOLD must
   return to the owner park path without a RUNNING row, attempt-number increment
   or handler call. Runtime-generated UUID allocation is not durable admission.
3. Bound attempt/checkpoint work by the live owner/authorization stop context and
   recheck generation/revision, budget and fences after confirmed BeginAttempt
   and immediately before invocation. A stale Decision cannot dispatch.
4. If a begin checkpoint was committed/uncertain while the lease became unusable,
   invoke nothing. Settle only through the existing exact-attempt rules; if a
   resumable boundary cannot be proved, take fatal stop. Do not erase the row,
   manufacture CANCELLED under user-cancel authority or repeat the command.

Checks are synchronized with fence changes under the controller mutex. Never
hold that mutex across SQLite, handler invocation, owner callbacks or waiting.
The permission check is the linearization point; a physical OS dispatch cannot
be made atomic with a clock tick. Independent stop checks and bounded contexts
close that race without pretending a preflight result authorizes later work.

BeforeDispatch must reevaluate live state/time, not just compare the earlier
Revision. Recheck the full budget; persistence stalls may consume the margin.
A prior non-ALLOW/zero decision is not dispatch authority. A benign revision
change such as scheduled refresh can yield a fresh ALLOW after all current
checks; a hold/end/expiry fence cannot. A different grant generation requires
fresh authority rather than blind reuse; J12 must define accepted-renewal
reacquisition under the same live execution binding.
A rejection after BeginAttempt is no longer the clean pre-attempt HOLD case.
It must be reported to the exact-attempt settlement/fatal path, not parked as
though no attempt ever existed. Never reduce the declared handler timeout.

J9 tests drive these decisions with controlled consumers and call counters.
Actual G9/runner begin/invoke enforcement is the mandatory J11 composition gate;
do not describe unmodified Development Coordinator.Run as authorization-aware.

## 5. Monitor, refresh and budget parking

Run owns one reusable deadline wait at a time and a one-slot coalescing wake
channel. There is no ticker/polling loop, per-device timer, detached callback or
network call. Sleep until the next refresh/expiry deadline, internal wake, End
or owner cancellation. Always re-read current generation, phase and time after
a wake; an early/stale timer notification cannot force a transition.

At RefreshAt, enter RENEWAL_REQUIRED once and wake internal observers. Continue
to allow budget-fitting attempts. At a budget HOLD, fence all new group begins,
then call Owner.Quiesce with BUDGET mode. That mode lets already accepted attempts
finish normally and parks unfinished members at their confirmed next boundaries;
it does not abort a healthy Android action merely because another member needs
renewal. Its wait is bounded by hard expiry and owner cancellation.

With a complete stable report, reuse PauseWriter.Pause for this exact group and
all unfinished boundaries. A confirmed budget pause retains the loaded definition
and live execution state. Do not drop the graph while ordinary renewal may let
the same session continue without decryption. If hard expiry arrives during
budget quiescence, stop that wait, switch to EXPIRY mode and use section 6.
An expected hard-deadline wake is not an infrastructure failure by itself.

While synchronous BUDGET Quiesce is waiting, transfer the single hard-deadline
timer to at most one **owned deadline waiter**. It fences expiry and cancels that
coordination context when the injected clock timer fires. Stop/cancel and join
this waiter before returning or switching mode; it owns no graph/key and never
calls SQLite. This lets fake-clock tests advance the real policy deadline without
waiting for a wall-clock context deadline, and keeps expiry observable during a
blocked cooperative callback. No callback may be abandoned in a detached worker.

Track budget-pause-in-progress/confirmed and expiry-in-progress/settled privately
per grant generation. A coalesced wake must not run the same pause/release twice.
Recheck time and fences after each acknowledgement: if expiry arrived during a
budget pause transaction, continue through EXPIRY quiescence/cleanup rather than
treat the old budget acknowledgement as settled expiry. End/owner cancellation
wins over pending publication or a late callback result.

Changed is only a nonblocking **invalidation hint** for the internal owner/tests;
it is not an SSE stream, durable event queue or promise of one notification per
transition. Multiple wakes can coalesce. J13 owns durable authorization state/
events and their commit-before-publication adapter, including capture of the
first renewal reason. No public event producer is installed in J9.

## 6. Hard expiry algorithm

Every gate check can detect expiry even if the monitor is delayed. The first
expiry detector publishes the fence/revision immediately and wakes Run. Run
performs the single expiry operation for that grant generation:

| Order | Required action |
| --- | --- |
| 1 | Enter internal EXPIRING. Deny all new begins, retries, dispatch and ordinary Resume. Do not publish a settled/public EXPIRED view yet. |
| 2 | Ask Owner.Quiesce in EXPIRY mode to cancel cancellable in-flight work, interrupt retry waits and join their original calls and pending controls. This is authorization expiry, not user cancellation of the whole execution. |
| 3 | Receive only exact confirmed unfinished boundaries and RAM continuations. Terminal completion may win; preserve it rather than overwrite it with PAUSED. An active/uncertain attempt is not a successful report. |
| 4 | Commit/confirm the exact group pause through PauseWriter. Reuse current atomic member/group pause checkpoints and commit-unknown reconciliation; no new A5 status is added. |
| 5 | Join/release all graph borrowers and owner runner/routing references, then call ReleaseDefinition. It closes the J8 Loaded and releases other protected material owned by this epoch. |
| 6 | Enter settled EXPIRED and notify the internal owner. Keep live inputs/variables/confirmed progress and safe hash/package/family metadata for J14. Nothing is automatically resumed. |

Use one bounded settlement context after the hard fence, based on the owner
context with cancellation detached **only for necessary settlement**, capped by
existing CheckpointTimeout and any earlier owner shutdown deadline. Always call
its cancel function. It must not extend the expired permission or allow commands.
Owner stop/cancel/fatal intent takes precedence over pretending expiry succeeded.

Validate reports against the exact execution ID/generation; reject duplicates,
missing unfinished members, stale boundaries or unsupported status/evidence.
The owner port guarantees its member set is complete and no attempt/control
borrower remains. The existing checkpoint service validates evidence against
SQLite. Do not loop over devices issuing individual pause transactions.

Accept GroupControlCommitted only for the expected group. AlreadyTarget is
acceptable only when the same live owner already has a confirmed pause and has
fenced/joined racing Resume/control operations. A UI paused flag or an unrelated
old acknowledgement is insufficient. Stale/unknown/failed acknowledgements must
not trigger ReleaseDefinition or a settled EXPIRED result.

If terminal completion wins, keep its result, release protected resources under
the terminal owner's joined cleanup and end authorization. Do not create an
expiry pause for a completed run. If group Cancel/Stop has won, delegate to that
existing settlement/cleanup authority and end the controller without reviving it.

## 7. Owner port: safe continuations and conservative interruption

Owner is a trusted internal port, implemented by the protected execution owner
in J11. It is not a new HTTP interface or a claim about current H methods.

**BUDGET Quiesce:** fence future attempts and return only after unfinished members
reach safe boundaries; retain runner/definition ownership for ordinary renewal.

**EXPIRY Quiesce:** stop/join original work, detach confirmed live continuations,
and ensure every graph borrower can be released after the pause commit. It must
never call existing groupExecution.close, which destroys the variable store.
ReleaseDefinition is idempotent for that exact execution/generation and may run
only after the report/checkpoint gates above. Fail synchronously publishes the
existing infrastructure-stop fence without waiting on the controller itself.

The detached same-process continuation contains only execution state needed to
resume the already-confirmed position:

- selected device/execution identity and next node ID;
- latest confirmed attempt ID/sequence, expected device state and next attempt
  number/previous-attempt link;
- workflow input values, committed output snapshots, visited node IDs and the
  existing Flow/RunGroup store references;
- an already selected pending retry and its monotonic due instant, if present.

It contains no ir.Node, complete Document, handler/config/binding map, routing
index, closed-over runner pointer, lease/envelope or key. Pending backoff resumes
with max(0, savedDue-now), not a fresh full delay or repeated failed command.
Inputs/outputs are sensitive live values allowed by J1; they remain RAM-only
and are cleaned at terminal/owner end. No restart-and-resume is introduced.

This requires deliberate owner adaptation: Runner.Run currently keeps inputs,
outputs, visited nodes and retry position in local variables while referencing
the runner. Simply blocking it in BeforeAttempt, then closing Loaded, is unsafe.
J11 must expose/detach that bounded continuation and recognize a parked return
as nonterminal, rather than let current group retirement close the live store.
J14 later reattaches it only to the same freshly authorized/loaded package/hash.

MVP interruption policy is conservative. If an active Delay/ADB action was
cancelled and existing exact-attempt settlement cannot prove a completed durable
outcome/next boundary, Quiesce returns an error. J9 does **not** create a new
attempt status, fabricate success, reroute/retry, restart a Delay or redispatch
an uncertain Android command to manufacture resumability. J1's fatal-stop
fallback applies. A completed/confirmed attempt may contribute its real next
boundary even when completion races the fence.

No J9 claim guarantees every forced mid-action expiry can resume. Normal entry
budget plus the margin prevents deliberately beginning such an overlong action;
the hard-expiry path remains necessary for scheduling/persistence stalls and
unexpected cancellation. Expiry during an unsettled action must fail closed.

## 8. Failure, cleanup and control races

| Race/failure | Required outcome |
| --- | --- |
| Expiry versus BeforeAttempt/BeforeDispatch | Fence is authoritative; no old Decision bypass. A committed/uncertain begin is settled or fatal, never replayed. |
| Expiry during retry wait or user pause | Same deadline applies. Preserve only safe continuation state; ordinary Resume cannot bypass EXPIRING/EXPIRED. |
| User pause plus budget hold | Keep independent reasons in the owner. Future renewal clears authorization hold only; it does not resume user-paused work. |
| Budget pause still draining when deadline arrives | Switch to expiry cancellation/join; do not mark its timed-out budget wait as a successful pause. |
| Renewed grant/stale timer or report — later J12 | Compare the captured definition generation and accepted lease sequence under the owner lock; stale expiry work cannot affect a renewed grant. J12 keeps the definition generation stable on ordinary renewal. No replacement method is enabled by J9 itself. |
| Cancel/owner exit versus pause/cleanup | Accepted stop authority wins; join pending callbacks, do not create a resumable group, stop the monitor. |
| Pause persistence error/unknown state | Fail the lifecycle and forbid dispatch/resume. Keep cleanup ordered; no optimistic EXPIRED acknowledgement. |
| Quiesce/join timeout or ignored cancellation | Fatal-stop authority; never clear definition bytes while another goroutine still uses them or claim resume is safe. |
| Definition release failure | Fatal-stop authority; do not publish settled EXPIRED. |
| Controller End/Run called twice | End is idempotent; duplicate Run is a classified configuration error. No duplicate monitor/expiry callback. |

The controller holds its mutex only for state/deadline decisions. Invoke owner/
pause callbacks outside it and revalidate generation/fences after each callback.
Run owns and joins its synchronous callbacks; do not abandon them in a background
goroutine when a timeout fires. Callbacks must honor their bounds. If borrowed
work cannot be joined, the enclosing Runtime fatal-stop/process-exit path owns
eventual resource release; do not race clear with it to claim immediate erasure.

End fences permission and stops the monitor, while the real execution owner
retains terminal/cancel cleanup authority. On Runtime restart D6 marks unfinished
work interrupted; J9 never recreates live authorization, variables or continuations
from SQLite. Closing the owning UI still stops Runtime under B3/H lifecycle rules.

## 9. State, persistence and later public projection

Internal phases are ACTIVE, RENEWAL_REQUIRED, EXPIRING, EXPIRED and ENDED. EXPIRING
is a private fence/settlement phase, not a new A5 execution status or public
AuthorizationView value. The group uses existing RUNNING/PAUSED/terminal states.
No node/attempt status is added for a pre-attempt HOLD.

J9's snapshot/hints are internal observations, not committed Product responses.
J9 tests can inject a small PauseWriter wrapping the actual CheckpointService
and disposable SQLite to prove A5 pause/unknown-commit guards. That proves the
existing execution checkpoint, **not durable authorization provenance/events**.

J11 adds Product provenance and installs the real writer/owner adapters. J13
adds the persisted authorization state and two approved Product-only event types,
using the same transaction/commit-before-publication rules. They must capture
the first renewal transition and expiry/end state; Changed must not be treated
as an event log. No public state may claim completed expiry cleanup before the
execution pause is confirmed and graph ownership is released. A safe last
committed view or an error is preferable to fabricated settlement.
The A5 pause may commit before protected-definition cleanup finishes; that alone
does not authorize publication of a settled EXPIRED view or event.

There is no migration, new database, per-node authorization query or duplicate
checkpoint repository in J9. The gate uses RAM metadata and clocks on the hot
path. Group pause/settlement performs bounded existing transactions only when
the relevant control state changes.

## 10. Constants, errors and operational context

Add typed phase/decision/reason/quiesce enums in
`pkg/constants/product_authorization.go`, with invalid zero values. Fixed reasons
are SCHEDULED and ATTEMPT_BUDGET; quiesce modes are BUDGET and EXPIRY. Put the
2,000 ms margin there and reuse existing timeout/checkpoint bounds. Internal
wake capacity is one; do not add customer concurrency or device-count settings.

Reuse ErrExecutionLeaseInvalid for initial expired/insufficient-budget admission.
Add one ErrProductAuthorizationConfiguration in
`pkg/x-error/product_authorization.go` for invalid dependencies, grant/timeout,
clock, report, duplicate monitor or impossible acknowledgements. Preserve context
cancellation/deadline identities where expected. HOLD/EXPIRED/ENDED decisions
are business outcomes, not node failures or raw context cancellation sent through
an unaware Development worker. Persistence/owner failures retain existing fatal
classifications wrapped with safe context.

Use fixed operations such as check_product_attempt_budget,
monitor_product_authorization, quiesce_product_execution,
checkpoint_product_expiry and release_product_definition. Reasons are fixed
strings such as budget_insufficient, grant_expired, report_stale, pause_unconfirmed
or borrowers_unjoined. No tokens, raw Backend errors, node/config/input values,
private package paths, device dumps, key material or formatted internal objects.

Expected refresh/hold/expiry transitions need no ERROR success log. Actual failed
operations use the existing single-boundary ERROR pattern with safe reason and
duration. Return structured context; avoid duplicate helper logs and do not
publish a success event from a timer callback before durable confirmation.

## 11. Implementation map and bounded review scope

| Location | J9 code responsibility |
| --- | --- |
| `internal/services/productauthorization/gate.go` | Verified metadata, clock/time/budget rules, synchronized decisions/revisions and internal snapshots/hints. |
| `internal/services/productauthorization/expiry.go` | Single owner-bound monitor, budget/expiry coordination, bounded callback sequence and terminal/fatal handling. |
| `internal/services/productauthorization/owner.go` | Small trusted owner/pause/clock interfaces and strict report/ack checks; no real scheduler adapter. |
| `pkg/constants/product_authorization.go` | Protocol margin and typed internal state/decision/reason/mode values. |
| `pkg/x-error/product_authorization.go` | One configuration sentinel; reuse safe OperationError. |
| Package-local tests | Fake clocks, controlled owner consumers, real J6 grants and actual checkpoint/SQLite tests. |
| J9 spec and three indexes | Record code/host/adapter limits only after actual verification. |

No runner/lifecycle, API/router, Wire, configuration, repository/migration,
Backend/Studio/Launcher source changes are required for **this internal delivery**.
Keep the later concrete adaptation checklist visible in section 13 and the J11
plan entry; do not quietly claim a mock owner proves real protected execution.

Implement/review as small parts of this one phase: pure time/budget rules;
monitor/ownership protocol; actual checkpoint acknowledgement tests; races and
host checks. No phase renumbering, public mode flag or new engine is introduced.

## 12. Acceptance criteria and proposed verification

Agree focused test additions before coding under Runtime AGENTS.md. Use fresh
synthetic J6-signed grants with controlled internal time, rather than accepting
expired fixtures against today's clock or adding a production verifier clock
setter. Reuse existing SQLite/checkpoint/Loaded fixtures and fake-timer patterns.
Do not install fixture trust or call live Backend/ADB for these internal tests.

| ID | Case | Observable acceptance |
| --- | --- | --- |
| J9-01 | Grant/dependency guards | Nil/zero grants, invalid/typed-nil dependencies, unsupported timeout and invalid/backward test clock fail closed with safe context. |
| J9-02 | Entry budget | Exact timeout+2,000 ms fits; one nanosecond short/expired rejects before admission and without changing renewal state. |
| J9-03 | Refresh versus expiry | Refresh enters renewal-required once but permits fitting work; exact expiry always fences, even without timer delivery. No skew or renewed arrival-time lifetime. |
| J9-04 | Group budget hold | First insufficient attempt sets a sticky group hold; repeated calls and other devices cannot start. No simulated begin/dispatch/retry count advances. |
| J9-05 | Dispatch fence | Recheck time, budget, generation and fences after begin acknowledgement. A scheduled-refresh revision may produce fresh ALLOW; HOLD/end/expiry, zero/non-ALLOW decisions and stale generations cannot dispatch. Post-begin rejection is not a clean no-attempt park. |
| J9-06 | Monitor ownership | One Run, bounded timer/wake resources, no polling/per-device timer; early/stale wakes recheck current state. End/owner cancel stops and joins the monitor. |
| J9-07 | Renewal reason | Scheduled-first versus budget-first selects the first reason once; later budget block does not duplicate the transition or extend deadlines. |
| J9-08 | Budget drain | Controlled owner finishes accepted work, reports complete boundaries, and the actual checkpoint writer confirms group pause. No definition release before hard expiry. |
| J9-09 | Budget-to-expiry | Hard deadline during budget drain switches to EXPIRY, fences first and cancels/joins through the owner port; no false budget-pause acknowledgement. |
| J9-10 | Safe hard expiry | Actual CheckpointService/SQLite pause guards pass before real J8 Loaded.Close; joined-owner test references are cleared and transferred input/variable state is retained. Internal EXPIRED is settled only afterward. |
| J9-11 | Unsafe interruption | Active/unconfirmed attempt, incomplete report or unjoined borrower causes fatal authority; no resumable success, fabricated cancellation, command retry or unsafe byte clearing. |
| J9-12 | Persistence guards | Exact-group mismatch, stale boundaries and uncertain commit are tested through existing writer reconciliation. Failure cannot unload a newer/unconfirmed epoch or publish settlement. |
| J9-13 | Stop/terminal races | Successful terminal completion, user Cancel/Stop and owner loss win appropriately; no later timer re-parks/revives them or destroys a store still in use. |
| J9-14 | Paused/retry contract | Controlled-owner fixtures prove deadline continues during pause and pending retry due/position is preserved. No claim of real Runner continuation extraction before J11. |
| J9-15 | Isolation/concurrency | Concurrent checks/timer/End/owner responses pass race checks; stale execution/generation acknowledgements reject. Independent groups share no mutable state. |
| J9-16 | Privacy and no side effects | Internal containers expose no automatic JSON content; errors contain fixed safe context. No Backend calls, public events, API, migration or per-attempt SQLite reads. |
| J9-17 | Scope and hosts | Focused tests/race/vet/build and relevant J6–J8/checkpoint regressions pass; Windows agent/test cross-build is reported separately from native/live Product acceptance. Existing missing process harnesses remain explicit. |

Proposed checks after code exists include focused `go test -count=1` and `go test
-race -count=1` for productauthorization, existing checkpoint tests and J6–J8
regressions; focused go vet; formatting/build/diff checks; and Windows amd64
agent/test cross-builds. Use deterministic channels/fake clocks, not sleeps or
real expired wall-clock fixtures, for ordering/boundary assertions.

Record separately: pure gate tests, controlled owner tests, actual SQLite A5
checkpoint evidence, and future real protected-owner execution. Native Windows,
live Backend/Launcher acceptance and the missing G22/H14/H15 process-harness gate
are not completed by this specification or mock-driven tests. There is no new
manual Postman call for J9.

## 13. Concrete J11 handoff and later extensions

Before exposing Product start, J11 must implement and test all of the following:

1. One controller and linked owner lifetime per admitted execution; check entry
   budget before commit, then recheck before any queued work can dispatch.
2. Actual next-node timeout/begin/dispatch/retry/Resume hooks. Current Boundary
   has no timeout, and current Coordinator has no Product authorization input.
3. Protected owner quiescence that distinguishes budget/user/expiry holds, captures
   exact safe boundaries and joins original attempts/controls without user-cancel
   authority being forged for expiry.
4. Bounded detached Runner continuation and parked-not-terminal lifecycle handling.
   Current Runner local state and automatic group retirement do not supply this.
5. Retention of live inputs/outputs/Flow/RunGroup variables and trusted package/IR
   hash, with release of every old runner/routing/config/Loaded reference only
   after borrowers join. Terminal/cancel cleanup still releases all live state.
6. Provenance-aware checkpoint integration and Product privacy. J13 later adds
   durable authorization transitions/events; internal wake notifications are not
   the publication path.
7. Actual integration cases for boundary hold, retry, user pause, hard expiry,
   safe unload, uncertainty/fatal stop and no unauthorized dispatch. No public
   start before that adapter passes; J9's fake-owner tests are not a substitute.

[J12](j12_renewal_acceptance.md) specifies atomic verified renewal installation,
clears only authorization holds and reschedules the monitor against the new lease
sequence. Definition/dispatch generation stays unchanged for ordinary renewal;
authorization callbacks also fence by lease sequence. J13 adds safe durable
views/signals and extends the metadata transaction with authorization events. J14 reloads the same package under fresh session/key authorization,
checks its IR hash and reattaches the preserved live continuation. It does not
restart a run or reset variables. J15/J16 and manual rows prove the complete
Backend/customer/Launcher/native-host flow.

## 14. Readiness review

| Question | Decision |
| --- | --- |
| Can J9 be implemented now? | Yes, as the internal controller with explicit trusted owner/pause ports and controlled-owner plus actual checkpoint tests. No missing Backend module blocks it. |
| Does existing H Pause alone satisfy expiry cleanup? | No. It retains graph-bearing workers; J11 must implement the documented protected adaptation before public execution. |
| Does this phase require a new database/event design? | No. Reuse current pause checkpoints. Provenance and Product authorization events remain J11/J13. |
| What is reduced for MVP? | One group-wide budget hold, one monitor, no renewal client, new attempt status, mid-action replay logic or separate scheduler. Unprovable interruption uses existing fatal stop. |
| What does J9 completion mean? | Verified policy, expiry sequencing and internal owner/checkpoint contract. It does not mean the unmodified runner or a live Product API already enforces authorization. |

The handoff keeps the phase's responsibility reviewable while making its remaining
engine integration concrete. It changes no J1 wire shape, permission policy,
commercial limit or approved no-restart-resume behavior.

## Implementation evidence — 2026-11-27

Delivered `internal/services/productauthorization/{gate,expiry,owner}.go`, typed
shared constants and one configuration sentinel. No production runner, lifecycle,
router, database schema, Backend, Launcher or Studio source was changed.

The controller copies only J6-verified identity/deadline metadata. It checks exact
nanosecond budgets, keeps the first renewal reason, applies a sticky group budget
hold, and checks current authority again before dispatch. Decisions are privately
bound to their originating controller; a copied public struct or another group's
decision cannot authorize work. Refresh may yield fresh ALLOW, while expiry and
End always fence it.

Run owns the monitor and joins its coordination helpers. End cancels coordination
without acquiring terminal cleanup authority. A budget drain transfers hard-deadline
watching to one owned waiter. An ignored cancellation triggers the existing fatal
owner port within the cleanup bound; the original callback must still join before
Run returns, and borrowed definition bytes are never cleared optimistically.
Expiry callbacks run outside the state mutex, with exact report/ack checks and a
bounded settlement context. Settled EXPIRED follows confirmed pause and successful
definition release. No public authorization event or view is published here.

| Evidence | Verified result |
| --- | --- |
| `gate_test.go` | Fresh synthetic Ed25519 grants through actual J6 verification; nil/typed-nil guards, exact entry-budget equality and one-nanosecond shortage, nonmutating admission, first renewal reason, sticky holds, dispatch rechecks, private JSON and broken-clock rejection. |
| `expiry_test.go` | Manual clocks and standard timers; early wakes, refresh/expiry, duplicate Run/End, one-time budget pause, blocked quiesce/write switching to expiry, unsafe reports/acks, terminal/user-pause handling, End/owner-loss joins, cleanup deadlines and concurrent checks. Ignored cancellation is fatal without abandoning the original borrower. |
| `expiry_integration_test.go` | Disposable real SQLite and CheckpointService with two selected members: atomic pause before actual J8 Loaded.Close, recoverable commit acknowledgement, rolled-back unknown commit, active attempts, incomplete/stale evidence and unchanged completed history. A value published through actual checkpoint/variables.Apply remains readable from the sibling after expiry. |
| Internal/API regressions | `go test -count=1 ./internal/... ./pkg/...` passed. |
| Race checks | J9 and existing J5–J8, execution-lifecycle and repository race suites passed. |
| Static/build checks | Formatting, focused go vet, Linux `make build`, diff checks and Windows amd64 agent/J9-test cross-builds passed. Cross-compilation does not prove native Windows behavior. |

The SQLite integration test injects a controlled owner and calls the real J8
cleanup method on an owned definition. Existing J8 loading/transfer regressions
also pass. This is **not** proof of a real Runner detaching its continuation or
of a live Product run satisfying expiry; section 13 remains a mandatory J11 gate.
Controlled retry/user-pause state is retained; actual engine resume is deferred.

The agent process suite remains subject to the existing missing
`g22_acceptance.py`, `h14_acceptance.py` and `h15_acceptance.py` harness files.
Their restoration and complete process acceptance remain a later integration
gate. Native Windows and live Backend/Launcher/Product acceptance are pending.
There is no new Postman operation for J9.
