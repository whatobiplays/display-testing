# SLICE-P01-001 — Durable Session Orchestration

**Document ID:** SLICE-P01-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** PHASE-001, SPEC-CORE-002, SPEC-CORE-003  
**Supersedes:** None  
**Superseded By:** None

## 1. Outcome

The production session service persists every transition, idempotent command result, operator gate, retake link, and restart reconfirmation.

## 2. Parent Delivery

PHASE-001

## 3. Required Specifications and References

- SPEC-CORE-002
- SPEC-CORE-003

## 4. In Scope

- Durable commands and projections
- Four operator gates
- Smallest-block retakes
- Restart recovery

## 5. Platform Applicability

Windows host; client-independent.

## 6. Out of Scope

- Test-definition content
- UI polish

## 7. Vertical Behavior

Operator commands mutate through one durable service; restart converts active external states to paused/reconfirmation.

## 8. Interfaces Consumed

- Foundation state/store contracts

## 9. Interfaces Produced

- Production `SessionService`

## 10. Persistence and Migration Impact

Adds only migrations required by finalized session behavior.

## 11. Failure, Cancellation, and Recovery

- Stale revision and conflicting command fail without mutation

## 12. Acceptance Criteria

- [ ] All transition/idempotency/restart/retake tests pass

## 13. Verification

- `cargo test -p display-testing-core session`

## 14. Task Decomposition

1. Finalize durable command service
2. Add restart and retake integration tests

## 15. Completion Evidence

- Integration test logs
