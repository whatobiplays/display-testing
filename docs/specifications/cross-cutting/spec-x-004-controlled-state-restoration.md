# Controlled-State Restoration Specification

**Document ID:** SPEC-X-004  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-CORE-002, SPEC-X-005, PHASE-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Ensure device changes are captured, verified, and restored across completion, cancellation, interruption, and restart.

## 2. Responsibilities

- Define state properties and evidence
- Capture original snapshot before mutation
- Apply intent with per-property reports
- Verify observed values independently
- Restore and verify original state
- Surface incomplete restoration

## 3. Non-Responsibilities

- Using private vendor APIs
- Claiming requested state as observed

## 4. Platform Applicability

Android first; Windows/Linux adapters later.

## 5. Public Interfaces

- `StateController::snapshot()`
- `StateController::apply(StateIntent)`
- `StateController::verify(StateIntent)`
- `StateController::restore(StateSnapshot)`

## 6. Data and State Model

- Property status: controllable/observable-only/unsupported/permission-blocked
- Reports carry requested, observed, source, timestamp, and outcome

## 7. Workflows and State Transitions

- Snapshot, persist, apply, verify, test, restore, verify; restart resumes at verification, never blind apply

## 8. Persistence

Original snapshot and every attempt are canonical audit evidence.

## 9. Concurrency and Cancellation

One state transaction per device; rendering waits for verified state.

## 10. Failure and Recovery

- Partial apply blocks or needs override
- Restore failure remains visible after session abort

## 11. Events and Observability

- Snapshot, apply, verify, restore attempts/results

## 12. Security and Privacy

Use least-privilege platform controls and no root by default.

## 13. Performance Requirements

- State operations use bounded timeouts and no indefinite polling

## 14. Testing Requirements

- Partial apply, unsupported property, crash after mutation, repeated restore, and vendor restriction

## 15. Out of Scope

- Firmware configuration
- Root-only control

## 16. References

- [SPEC-CLIENT-003](../clients/spec-client-003-android-lifecycle-capabilities-and-adb-control.md)
