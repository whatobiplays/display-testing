# SLICE-P01-005 — Validation Engine

**Document ID:** SLICE-P01-005  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** PHASE-001, SPEC-CORE-002, SPEC-CORE-004, REF-MEAS-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Outcome

Accepted and rejected blocks follow explicit completeness, drift, state, presentation, duplicate, and publishability rules.

## 2. Parent Delivery

PHASE-001

## 3. Required Specifications and References

- SPEC-CORE-002
- SPEC-CORE-004
- REF-MEAS-001

## 4. In Scope

- Block validator
- Drift and duplicate rules
- Override records
- Retake planner producing operator-visible requests, not automatic physical attempt execution
- Publishability gate

## 5. Platform Applicability

Shared host behavior.

## 6. Out of Scope

- Final color calculations
- Physical judgment

## 7. Vertical Behavior

Validator correlates all streams, emits findings, and accepts, rejects, or requests smallest retake.

## 8. Interfaces Consumed

- Measurements, presentation logs, state evidence, protocol definition

## 9. Interfaces Produced

- `ValidationReport`, `RetakeRequest`, `PublishabilityDecision`

## 10. Persistence and Migration Impact

Findings/overrides/decisions linked to evidence.

## 11. Failure, Cancellation, and Recovery

- Missing or conflicting evidence never defaults to pass

## 12. Acceptance Criteria

- [ ] Every methodology retake condition has a test
- [ ] New physical measurement/capture attempts require distinct explicit operator authorization; no automatic retake or arbitrary attempt cap; idempotent command retry does not create a second physical attempt
- [ ] Accepted valid captures and results survive retake; rejection records persist without requiring permanent storage of unusable camera RAW files
- [ ] Independent technical-qualification checks prevent an operator override from converting unqualified pursuit methods into quantitative evidence
- [ ] Publishability resolves every required evidence link

## 13. Verification

- `cargo test -p display-testing-core validation`

## 14. Task Decomposition

1. Implement rule engine
2. Implement retake/publishability decisions

## 15. Completion Evidence

- Rule matrix
