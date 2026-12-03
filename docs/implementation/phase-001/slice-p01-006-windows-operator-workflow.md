# SLICE-P01-006 — Windows Operator Workflow

**Document ID:** SLICE-P01-006  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** PHASE-001, SPEC-CORE-001, SPEC-CORE-002, CONV-FLUTTER-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Outcome

The Windows Flutter app guides a full simulated SDR session, dynamically determined per-engine-run operator gates, evidence status, retakes, independent cleanup status, and restart confirmation.

## 2. Parent Delivery

PHASE-001

## 3. Required Specifications and References

- SPEC-CORE-001
- SPEC-CORE-002
- CONV-FLUTTER-001

## 4. In Scope

- Session setup
- State timeline
- Operator gates
- Evidence/validation details
- Retake and recovery UI

## 5. Platform Applicability

Windows 11 operator only.

## 6. Out of Scope

- Exact patch rendering
- Final publishing

## 7. Vertical Behavior

Flutter projects Rust snapshots and submits typed commands; it owns no parallel state machine.

## 8. Interfaces Consumed

- Generated bridge application service DTOs

## 9. Interfaces Produced

- Operator workflow screens and accessibility/keyboard behavior

## 10. Persistence and Migration Impact

No direct database access.

## 11. Failure, Cancellation, and Recovery

- Bridge/runtime errors show typed recovery actions

## 12. Acceptance Criteria

- [ ] Widget tests cover every state and failure
- [ ] Restart confirmation is mandatory
- [ ] No business transition logic in Dart

## 13. Verification

- `flutter test` in `apps/operator_app`
- `flutter build windows --debug`

## 14. Task Decomposition

1. Implement feature projections and screens
2. Add widget/integration tests

## 15. Completion Evidence

- Test logs and screenshots
