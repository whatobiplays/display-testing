# Cross-Platform Renderer Conformance Specification

**Document ID:** SPEC-CLIENT-007  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-CLIENT-001, SPEC-CLIENT-002, SPEC-X-005, PHASE-005  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define common semantic, timing, geometry, lifecycle, and evidence tests for every exact renderer.

## 2. Responsibilities

- Publish canonical render vectors
- Verify integer RGB codes, geometry, sequence, blanking, mode evidence, and lifecycle behavior
- Separate software conformance from physical qualification
- Record per-backend qualification status

## 3. Non-Responsibilities

- Proving colorimeter accuracy
- Forcing identical native APIs
- Approving HDR

## 4. Platform Applicability

Shared test corpus; platform harnesses are adapted for Android, Windows, Linux x86-64, and Linux ARM64.

## 5. Public Interfaces

- `ConformanceVector { protocol_version, capability_precondition, commands, expected_receipts, expected_pixels }`
- `ConformanceResult { client_build, platform, backend, passed, evidence }`

## 6. Data and State Model

- Test classes: protocol, geometry, color-code, ordering, timing, lifecycle, safe-state, capability-reporting
- Qualification status: `NotRun, Passed, Failed, Blocked`

## 7. Workflows and State Transitions

- Run host-driven vectors, collect receipts and platform screenshots, compare geometry/code plans, then attach physical evidence where required

## 8. Persistence

Vectors and expected hashes are versioned references; results are qualification artifacts.

## 9. Concurrency and Cancellation

Harness prevents more than one active vector per physical display.

## 10. Failure and Recovery

- Any semantic mismatch blocks comparable measurement on that backend
- Not-run physical evidence remains NotRun

## 11. Events and Observability

- Vector start/result and evidence attachment

## 12. Security and Privacy

Test credentials are ephemeral and excluded from fixtures.

## 13. Performance Requirements

- Full software suite completes within 10 minutes per target

## 14. Testing Requirements

- The specification is the conformance test contract; its own parser and expected hashes receive unit tests

## 15. Out of Scope

- Panel quality evaluation
- Cross-platform pixel-identical screenshots

## 16. References

- [SPEC-CLIENT-002](spec-client-002-exact-sdr-renderer.md)
- [CONV-TEST-001](../../conventions/conv-test-001-verification-and-physical-evidence.md)
