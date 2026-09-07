# Session Orchestration and State Machine Specification

**Document ID:** SPEC-CORE-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-CORE-001, SPEC-CORE-003, SPEC-X-001, PHASE-000  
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
- `SessionCommand = BeginPreflight | MarkReady | OpenOperatorGate | StartBlock | ValidateBlock | RequestReconfiguration | Pause | Reconfirm | Complete | Abort | Fail | CreateRetake`
- `BlockKey { session_id, block_id, attempt }`

## 6. Data and State Model

- States: `Draft, Preflight, Ready, AwaitingOperator, RunningBlock, ValidatingBlock, AwaitingReconfiguration, Paused, NeedsRetake, Complete, Aborted, Failed`.
- Terminal states: `Complete, Aborted, Failed`.
- A retake creates a new attempt linked to the rejected attempt and never overwrites it.
- Commands carry a unique command ID and expected revision.

## 7. Workflows and State Transitions

- Create from an immutable protocol snapshot.
- Advance only through the specification-owned transition table.
- On restart, convert active external-action states to `Paused` with `physical_reconfirmation_required = true`.
- Complete only after required blocks, restoration, and publishability evidence pass.

## 8. Persistence

Every accepted command appends a domain event and updates the session projection in one SQLite transaction. Command IDs and outcomes persist for idempotent retry.

## 9. Concurrency and Cancellation

Optimistic revision checks reject stale operator commands. A per-session mutex protects in-process ordering; the database revision protects restart and duplicate delivery.

## 10. Failure and Recovery

- Illegal transition returns `InvalidTransition { from, command }` without mutation.
- Expected-revision mismatch returns the current revision.
- Lost external ownership pauses the block and creates a recovery requirement.
- Conflicting duplicate command IDs are quarantined as integrity failures.

## 11. Events and Observability

- `SessionCreated`, `StateChanged`, `OperatorGateOpened`, `BlockAttemptStarted`, `BlockAttemptRejected`, `RetakeCreated`, `PhysicalReconfirmationRequired`, `SessionCompleted`.
- Events preserve actor, reason, previous state, new state, and revision.

## 12. Security and Privacy

Only the local operator authority issues session commands. Device messages are evidence inputs and cannot directly advance state.

## 13. Performance Requirements

- Transition validation and persistence completes within 100 ms excluding filesystem durability variance.
- Snapshot queries do not block unrelated sessions.

## 14. Testing Requirements

- Table-driven test covers every legal and illegal state/command pair.
- Idempotency test repeats every command.
- Crash-point tests cover event append and projection update.
- Retake test proves prior evidence remains immutable.
- Restart test proves physical work never silently resumes.

## 15. Out of Scope

- Test-definition content.
- Automatic operator-gate approval.
- Cross-device comparison.

## 16. References

- [PHASE-001](../../phases/phase-001-sdr-lab-core.md)
- [SPEC-CORE-003](spec-core-003-persistence-artifacts-and-provenance.md)
