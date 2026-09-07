# SLICE-P01-007 — Core Simulator Qualification

**Document ID:** SLICE-P01-007  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** PHASE-001, SLICE-P01-001 through SLICE-P01-006, CONV-TEST-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Outcome

A full simulated SDR session and injected-failure matrix prove host behavior before Android or physical ColourSpace work.

## 2. Parent Delivery

PHASE-001

## 3. Required Specifications and References

- All PHASE-001 specs and prior slices
- CONV-TEST-001

## 4. In Scope

- End-to-end simulator
- Disconnect/restart/duplicate/drift/mismatch failures
- Verification manifest

## 5. Platform Applicability

Windows host plus platform-neutral core.

## 6. Out of Scope

- Physical handheld qualification
- Real ColourSpace network

## 7. Vertical Behavior

Named scenarios run reproducibly and report accepted blocks, retakes, overrides, restoration state, publishability, and evidence hashes.

## 8. Interfaces Consumed

- All SDR Lab Core behavior

## 9. Interfaces Produced

- Qualification scenarios and manifest

## 10. Persistence and Migration Impact

Uses disposable roots while retaining golden summaries.

## 11. Failure, Cancellation, and Recovery

- Expected injected failure that does not block/retake fails qualification

## 12. Acceptance Criteria

- [ ] Happy path and all injected failures match golden outcomes
- [ ] Physical evidence remains Not Run

## 13. Verification

- `just test-sdr-core`

## 14. Task Decomposition

1. Build scenario matrix
2. Run and record qualification

## 15. Completion Evidence

- Golden manifests and CI logs
