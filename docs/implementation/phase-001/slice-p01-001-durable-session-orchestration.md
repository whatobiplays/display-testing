# SLICE-P01-001 — Durable Session Orchestration

**Document ID:** SLICE-P01-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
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
- One durable operator authorization per independently started measurement run, including variable presets, restart, and retakes
- Smallest-block retakes
- Restart recovery preserves interrupted state and exact block/attempt/evidence checkpoint, including existing `NeedsRetake` and pending reconfiguration, with independent durable cleanup obligations and explicit deferral when another device can safely use the lab
- `AcceptBlock -> Ready`, optional `RequestReconfiguration`, and separately verified `MarkReady`

## 5. Platform Applicability

Windows host; client-independent.

## 6. Out of Scope

- Test-definition content
- UI polish

## 7. Vertical Behavior

Operator commands mutate through one durable service under cross-process exclusive lab/store ownership; restart records an immutable interruption checkpoint and converts active external states to paused/reconfirmation. The `Reconfirm` outcome is conditional: unfinished validation returns to `ValidatingBlock` for software decision, unverified reconfiguration stays pending, existing `NeedsRetake` remains so, and interrupted incomplete physical work is durably dispositioned before a new retake is authorized.

## 8. Interfaces Consumed

- Foundation state/store contracts

## 9. Interfaces Produced

- Production `SessionService`

## 10. Persistence and Migration Impact

Adds only migrations required by finalized session behavior.

## 11. Failure, Cancellation, and Recovery

- Stale revision and conflicting command fail without mutation

## 12. Acceptance Criteria

- [ ] All transition/idempotency/restart/retake tests pass, including complete `ValidatingBlock` recovery without extra physical capture, incomplete `RunningBlock` with durable interrupted attempt and fresh `CreateRetake`, `NeedsRetake` not bypassed by pause, and pending reconfiguration not silently verified
- [ ] One active session and globally serialized lab jobs are enforced **across processes** via exclusive canonical database/artifact-root OS locks before migrations/recovery, as well as within the owner process, without delaying safety or cancellation; a second opener returns `LabAlreadyOpen` without mutation
- [ ] Aborted/failed sessions retain retryable restoration status and explicit partial-export eligibility
- [ ] Reconfiguration occurs only for a real next-block change and never implicitly follows every acceptance
- [ ] Device-B admission after blocked device-A restoration requires released/expired ownership, verified safe shared equipment, and explicit durable deferral

## 13. Verification

- `cargo test -p display-testing-core session`

## 14. Task Decomposition

1. Finalize durable command service
2. Add restart and retake integration tests

## 15. Completion Evidence

- Integration test logs
