# Controlled-State Restoration Specification

**Document ID:** SPEC-X-004  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** SPEC-CORE-002, SPEC-X-005, ADR-013, PHASE-002  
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
- Session-associated cleanup status is `NotRequired, Pending, Restoring, Blocked, Verified`; it is independent of measurement outcome and remains durable after abort or failure
- Deferral is an explicit operator acknowledgment on a `Blocked` restoration obligation (actor, timestamp, device, reason, and shared-resource safety evidence), **not** a `Verified` cleanup state

## 7. Workflows and State Transitions

- Snapshot, persist, apply, verify, test, restore, verify; restart resumes at verification, never blind apply
- Before cleanup retry, reobserve each controlled property; if it differs from the expected test state or original snapshot, block automatic mutation and request explicit operator reconciliation rather than blind overwrite
- A different device can start only after the old render lease and transport ownership are released/expired, the meter and camera/slider rig are demonstrably safe, and the operator explicitly defers the old device's `Blocked` restoration. The old device must not silently reacquire measurement authority or be marked restored

## 8. Persistence

Original snapshot, property-level attempted changes, restoration status transitions, deferral decisions and safety evidence, retry reasons, and observed verification are durable canonical audit records. The immutable measurement outcome is not reopened to retry cleanup.

## 9. Concurrency and Cancellation

One state transaction per device; rendering waits for verified state.

## 10. Failure and Recovery

- Partial apply blocks or needs override
- Restore failure remains visible and retryable after session abort or failure; it cannot be waived into `Verified` without observed checks
- A deferral does not satisfy restoration; failure to verify shared resource release blocks the new session regardless of operator acknowledgment

## 11. Events and Observability

- Snapshot, apply, verify, restore attempts/results

## 12. Security and Privacy

Use least-privilege platform controls and no root by default.

## 13. Performance Requirements

- State operations use bounded timeouts and no indefinite polling

## 14. Testing Requirements

- Partial apply, unsupported property, crash after mutation, repeated restore, vendor restriction, divergent external state before retry, terminal measurement with blocked cleanup, and device-A-disconnected/device-B-admission tests with and without verified release and deferral

## 15. Out of Scope

- Firmware configuration
- Root-only control

## 16. References

- [SPEC-CLIENT-003](../clients/spec-client-003-android-lifecycle-capabilities-and-adb-control.md)
