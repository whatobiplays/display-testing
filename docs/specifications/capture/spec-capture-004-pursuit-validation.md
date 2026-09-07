# Pursuit Validation Specification

**Document ID:** SPEC-CAPTURE-004  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-CAPTURE-002, SPEC-CAPTURE-003, REF-PATTERN-001, PHASE-003  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Validate pursuit synchronization tracks reproducibly and surface confidence and rejection reasons.

## 2. Responsibilities

- Locate the active screen and synchronization track
- Estimate tracking alignment, slope, continuity, and exposure span
- Classify valid, invalid, or marginal
- Generate review overlays
- Select a median representative only among valid attempts

## 3. Non-Responsibilities

- Inferring gray-to-gray time
- Hiding failed attempts
- Choosing the sharpest capture

## 4. Platform Applicability

Host-side deterministic image analysis.

## 5. Public Interfaces

- `PursuitValidator::validate(ImageArtifact, PursuitPlan) -> ValidationResult`
- `ValidationResult { class, metrics, reasons, overlay_artifact }`
- `class = Valid | Marginal | Invalid`

## 6. Data and State Model

- Metrics include track continuity, marker count, slope, scale agreement, exposure-refresh agreement, crop confidence, and clipping
- Threshold version is recorded

## 7. Workflows and State Transitions

- Decode fixed pipeline, locate expected geometry, evaluate track, produce overlay/result, request operator decision for marginal or retake for invalid

## 8. Persistence

Input hash, validator version, threshold version, metrics, class, reasons, and overlay hash are retained.

## 9. Concurrency and Cancellation

Pure jobs may run concurrently with bounded worker count.

## 10. Failure and Recovery

- Decode or crop uncertainty returns Invalid or Marginal, never silent fallback
- Model/version changes create new derived results

## 11. Events and Observability

- Validation started/completed and operator marginal decision

## 12. Security and Privacy

Image decoders run with bounded dimensions and resources.

## 13. Performance Requirements

- Validate a 40 MP RAW-derived frame within 15 seconds on reference host

## 14. Testing Requirements

- Golden valid, slanted, broken, wrong-speed, clipped, and no-track images
- Determinism across repeated runs

## 15. Out of Scope

- AI generative assessment
- Temporal instrumentation

## 16. References

- [REF-PATTERN-001](../../reference/ref-pattern-001-pattern-catalog.md)
