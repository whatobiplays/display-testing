# Session Orchestration and State Machine Specification

**Document ID:** SPEC-CORE-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** SPEC-CORE-001, SPEC-CORE-003, SPEC-X-001, ADR-013, ADR-015, PHASE-000  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define legal session and block transitions, command idempotency, operator gates, restart behavior, and smallest-valid-block retakes.

## 2. Responsibilities

- Own session and block state.
- Validate commands against state, protocol version, and actor.
- Persist transitions atomically before acknowledging them.
- Generate explicit reconfirmation work after restart.
- Determine completion eligibility without calculating display metrics.

## 3. Non-Responsibilities

- Rendering, meter I/O, camera ingestion, metric calculation, or editorial classification.

## 4. Platform Applicability

Shared on the Windows host. Device clients observe assigned block and lease state but cannot mutate session state directly.

## 5. Public Interfaces

- `SessionService::create(CreateSession) -> Result<SessionSnapshot, SessionError>`
- `SessionService::execute(SessionCommand) -> Result<SessionSnapshot, SessionError>`
- `SessionService::snapshot(SessionId) -> Result<SessionSnapshot, SessionError>`
- `SessionCommand = BeginPreflight | MarkReady | OpenOperatorGate | StartBlock | ValidateBlock | AcceptBlock | RejectBlock | RequestReconfiguration | Pause | Reconfirm | Complete | Abort | Fail | CreateRetake`
- `BlockKey { session_id, mode_run_id, block_id, attempt }`

## 6. Data and State Model

- States: `Draft, Preflight, Ready, AwaitingOperator, RunningBlock, ValidatingBlock, AwaitingReconfiguration, Paused, NeedsRetake, Complete, Aborted, Failed`.
- Measurement-terminal outcomes: `Complete, Aborted, Failed`. Separate restoration status is `NotRequired, Pending, Restoring, Blocked, Verified`. Durable cleanup obligations remain actionable after an aborted or failed measurement; terminality does not imply verified restoration.
- A session contains multiple picture-preset `ModeRun` groupings. Blocks are attributed to the applicable mode run; a retake creates a new attempt linked to the rejected attempt and never overwrites it.
- Commands carry a unique command ID and expected revision.
- `InterruptionContext` persists the original state, session/mode-run/block/attempt identity, evidence checkpoint/completeness, unfinished reconfiguration or operator gate, physical-action status, external-browser/lease-stop status, and outstanding prerequisites. `Pause` and crash recovery preserve this context **before** replacing the displayed state with `Paused`; repeated pauses never overwrite the original interrupted work. The context and attempt dispositions are part of durable domain events/projections, not merely UI state.
- v1 pursuit may authorize an `ExternalPresentationInterval` for the official TestUFO webpage during a block. It records native lease release, visible URL/browser and timing evidence, start/stop observation, operator authority, and independent capture qualification. The browser is **not** another `RenderLease` owner and cannot emit native renderer receipts.

## 7. Workflows and State Transitions

- Create from an immutable protocol snapshot.
- Advance only through the following specification-owned forward transitions; a transition not listed or authorized by the explicit interruption rules below is invalid:

| From | Command | To | Required evidence/condition |
|---|---|---|---|
| `Draft` | `BeginPreflight` | `Preflight` | Immutable protocol and device session identity captured |
| `Preflight` | `MarkReady` | `Ready` | Preflight and required observed device state verified |
| `Ready` | `OpenOperatorGate` | `AwaitingOperator` | Next independently started block/run requires operator authorization |
| `AwaitingOperator` | `StartBlock` | `RunningBlock` | Durable authorization and required presentation/state guards satisfied |
| `RunningBlock` | `ValidateBlock` | `ValidatingBlock` | Evidence set ready for technical validation |
| `ValidatingBlock` | `AcceptBlock` | `Ready` | Current attempt technically valid; accepted evidence committed |
| `ValidatingBlock` | `RejectBlock` | `NeedsRetake` | Rejection reasons and attempt audit committed |
| `NeedsRetake` | `CreateRetake` | `Ready` | Distinct explicit operator authorization for a new physical attempt; fresh attempt identity linked to rejected predecessor |
| `Ready` | `RequestReconfiguration` | `AwaitingReconfiguration` | Next block requires an actual preset, timing, or controlled-state change |
| `AwaitingReconfiguration` | `MarkReady` | `Ready` | Requested change applied and independently verified; no implicit readiness |
| `Paused` | `Reconfirm` | `Draft` or `Preflight` | Resume the saved preflight stage only after physical/device reconciliation; an unfinished preflight is not silently marked complete |
| `Paused` | `Reconfirm` | `Ready` | Saved state was `Ready` or `AwaitingOperator`; verify device/ownership, revoke the old operator-start authorization, and confirm no unresolved attempt or prerequisite remains |
| `Paused` | `Reconfirm` | `AwaitingReconfiguration` | Saved reconfiguration was incomplete; resume verification of the requested change, without assuming it succeeded or initiating new physical work |
| `Paused` | `Reconfirm` | `ValidatingBlock` | Saved state was `ValidatingBlock`, or `RunningBlock` with **durably checkpointed complete** existing evidence; verify identity/immutable inputs and permit software-only validation, **not** a physical restart or automatic acceptance |
| `Paused` | `Reconfirm` | `NeedsRetake` | Saved state was `NeedsRetake`, or a `RunningBlock` interruption lacked complete accepted-for-validation evidence and its existing attempt has first been durably dispositioned `Interrupted` with an auditable reason. Preserve predecessor identity; a separate operator-authorized `CreateRetake` is still required |
| `Ready` | `Complete` | `Complete` | Every required block accepted and restoration `Verified` or validly `NotRequired` |

- Any nonterminal active state may receive `Pause`, `Abort`, or `Fail` under its explicit authority and persistence rules. In normal execution only `RejectBlock` from `ValidatingBlock` enters `NeedsRetake`; the explicitly audited `Paused -> Reconfirm -> NeedsRetake` recovery path is the sole exception, and it requires preserved attempt identity and durable interruption disposition. Terminal measurement outcomes reject further measurement commands, but never suppress independent restoration work.
- `AcceptBlock` does **not** automatically reconfigure the device. `RequestReconfiguration` is issued only for a demonstrated next-block change, and `MarkReady` requires verified observed state. Unchanged next-block conditions proceed directly from `Ready`.
- A rejected block may request a retake but cannot initiate another physical run without a separate operator decision. `CreateRetake` creates a new attempt and records the authorizing operator; there is no lifetime attempt-count limit. Replaying a command with the same ID and payload is an idempotent delivery retry, not a new physical attempt.
- External pursuit work uses `AwaitingOperator -> RunningBlock` after an authorized, verified browser handoff. The host persists external page provenance and observations rather than any native `Presented` event. Returning to `Ready` for a subsequent native block requires recorded browser stop, absence of external output ownership, fresh observed device state, and renewed native renderer preflight. An expected client background transition during the explicitly approved browser interval is not an unexpected renderer loss; all other unplanned app/browser switches pause the block.
- On restart, retain the original state, attempt and evidence checkpoint in `InterruptionContext`, then convert nonterminal states that may own external work to `Paused` with `physical_reconfirmation_required = true`. A stale lease or authorized browser interval is **not** reconstructed. Reconfirmation must reconcile all controlled state and close/verify any external webpage before returning to native work; it is not a generic reset to `Ready`. An incomplete physical `RunningBlock` must be durably marked interrupted **before** the recovery transition to `NeedsRetake`. Complete source evidence may be revalidated under the same attempt, never overwritten.
- `Complete` denotes a fully qualified measurement outcome only after all required blocks and restoration are verified. `Aborted` or `Failed` may still export explicitly partial accepted result sets; neither implies successful cleanup. An override cannot turn invalid presentation, probe, synchronization, or measurement evidence into an accepted quantitative result.

## 8. Persistence

Every accepted command appends a domain event and updates the session projection in one SQLite transaction. Command IDs and outcomes persist for idempotent retry.

## 9. Concurrency and Cancellation

Optimistic revision checks reject stale operator commands. One global coordinator serializes active lab work across session commands and analysis/capture jobs; per-session revisions protect restart and duplicate delivery. Cleanup and safety signals remain independently serviceable.

## 10. Failure and Recovery

- Illegal transition returns `InvalidTransition { from, command }` without mutation.
- Expected-revision mismatch returns the current revision.
- Lost external ownership pauses the block and creates a recovery requirement. A failed or unverifiable official browser stop must leave a durable operator-reconciliation requirement; it may not be treated as a completed native safe blank.
- An abort or failure with unresolved restoration retains durable, retryable `Pending/Restoring/Blocked` cleanup work and must not be represented as verified clean. Cleanup retries do not mutate the immutable measurement outcome.
- If a disconnected device remains restoration-`Blocked`, release/expire its renderer lease, independently verify shared instruments and rig are safe, then allow a new session only after an explicit durable operator deferral (actor, time, device, reason). The previous cleanup remains `Blocked`, not `Verified`; a previous paused session cannot reclaim active ownership while another session runs.
- Conflicting duplicate command IDs are quarantined as integrity failures.

## 11. Events and Observability

- `SessionCreated`, `StateChanged`, `OperatorGateOpened`, `BlockAttemptStarted`, `BlockAttemptAccepted`, `BlockAttemptRejected`, `BlockAttemptInterrupted`, `InterruptionContextRecorded`, `RecoveryDispositionRecorded`, `RetakeCreated`, `ReconfigurationRequested`, `ReconfigurationVerified`, `PhysicalReconfirmationRequired`, `SessionCompleted`, `RestorationStatusChanged`, `RestorationDeferred`, `CleanupRetryRequested`, `ExternalPresentationAuthorized`, `ExternalPresentationObserved`, `ExternalPresentationStopped`, `ExternalPresentationReconfirmationRequired`.
- Events preserve actor, reason, previous state, new state, and revision.

## 12. Security and Privacy

Only the local operator authority issues session commands. Device messages are evidence inputs and cannot directly advance state.

## 13. Performance Requirements

- Transition validation and persistence completes within 100 ms excluding filesystem durability variance.
- Snapshot queries do not block unrelated sessions.

## 14. Testing Requirements

- Table-driven test covers every legal and illegal state/command pair, including `AcceptBlock` returning to `Ready`, conditional `RequestReconfiguration`, and independent `MarkReady` verification.
- Idempotency test repeats every command.
- Crash-point tests cover event append and projection update.
- Retake test proves prior evidence remains immutable.
- Restart test proves physical work never silently resumes. Cover `ValidatingBlock -> Paused -> Reconfirm -> ValidatingBlock` with complete immutable evidence and subsequent acceptance/rejection; `RunningBlock` with complete checkpointed evidence returning to software validation only; `RunningBlock` with incomplete evidence requiring recorded `Interrupted` disposition and a new authorized retake; `NeedsRetake -> Paused -> Reconfirm -> NeedsRetake` without bypass; incomplete `AwaitingReconfiguration` returning to reconfiguration; and stale `AwaitingOperator` gates being invalidated. No route to `Ready` may bypass unresolved attempt/evidence/configuration work.
- Aborted/failed measurement retains independently retryable cleanup, and partial accepted results remain explicitly distinguishable from full qualification.
- Cross-device tests prove an unacknowledged or unsafe blocked restoration prevents starting another session; a safely released and explicitly deferred obligation does not enable overlapping active sessions.
- Rejection never self-starts another measurement or capture; a new physical attempt requires a distinct authorization while exact idempotent command retries do not duplicate an attempt. Operator-directed attempts have no arbitrary hard cap.
- External pursuit tests verify native lease release, a correctly authorized browser interval, actual webpage/VSYNC evidence, unexpected browser navigation/loss/restart, manual-stop requirements, and no synthetic native `Presented` receipt.

## 15. Out of Scope

- Test-definition content.
- Automatic operator-gate approval.
- Cross-device comparison.

## 16. References

- [PHASE-001](../../phases/phase-001-sdr-lab-core.md)
- [SPEC-CORE-003](spec-core-003-persistence-artifacts-and-provenance.md)
