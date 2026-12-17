# SLICE-P01-004 — Device Gateway and Preflight

**Document ID:** SLICE-P01-004  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** PHASE-001, SPEC-CLIENT-001, SPEC-X-005, REF-MEAS-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Outcome

A simulated gateway authenticates clients, evaluates capabilities, owns leases, and runs deterministic preflight gates.

## 2. Parent Delivery

PHASE-001

## 3. Required Specifications and References

- SPEC-CLIENT-001
- SPEC-X-005
- REF-MEAS-001

## 4. In Scope

- Gateway trait and fake transport
- Capability evaluation
- Lease service
- Range/resolution/refresh/stability preflight

## 5. Platform Applicability

Host-side; physical Android follows.

## 6. Out of Scope

- ADB
- Native rendering

## 7. Vertical Behavior

Session selects a simulated client, validates snapshot, acquires lease, renders preflight vectors, and records receipts.

## 8. Interfaces Consumed

- Protocol and session service

## 9. Interfaces Produced

- `DeviceGateway` and preflight result

## 10. Persistence and Migration Impact

Capability/preflight evidence stored canonically.

## 11. Failure, Cancellation, and Recovery

- Auth, capability, lease, or receipt mismatch blocks Ready

## 12. Acceptance Criteria

- [ ] Replay/expiry/mismatch tests pass
- [ ] Preflight produces explicit blocking reasons

## 13. Verification

- `cargo test -p display-testing-core device_gateway`

## 14. Task Decomposition

1. Implement gateway/lease service
2. Implement preflight evaluator

## 15. Completion Evidence

- Protocol and preflight fixtures
