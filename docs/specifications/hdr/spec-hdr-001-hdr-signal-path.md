# HDR Signal Path Specification

**Document ID:** SPEC-HDR-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-CLIENT-005, SPEC-CORE-004, ADR-007, PHASE-006  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Prove and record a Windows end-to-end 10-bit PQ presentation and measurement path before numerical HDR results are enabled.

## 2. Responsibilities

- Create verified 10-bit PQ swapchain
- Record Windows HDR, calibration profile, bit depth, format, display mode, and metadata
- Render HDR patches with ownership/receipt evidence
- Gate publication on signal proof

## 3. Non-Responsibilities

- Android/Linux HDR
- Assuming 10-bit from API request alone
- SDR classification

## 4. Platform Applicability

Windows HDR-capable handhelds first.

## 5. Public Interfaces

- `HdrPathVerifier::verify(HdrPathIntent) -> HdrPathEvidence`
- `HdrPresentationReceipt` extends canonical receipt with format, transfer, primaries, metadata, and proof links

## 6. Data and State Model

- Path status: unverified/verified/failed/changed
- Any state change invalidates verification

## 7. Workflows and State Transitions

- Capture state, enable HDR, select mode/profile, create swapchain, present proof patterns, collect independent evidence, accept path, then allow measurement

## 8. Persistence

Proof evidence and state snapshot are required session artifacts.

## 9. Concurrency and Cancellation

One HDR surface and lease per display.

## 10. Failure and Recovery

- Unverified format, OS state, or metadata blocks numerical measurement
- Mode/profile change revokes proof

## 11. Events and Observability

- HDR path verification and revocation

## 12. Security and Privacy

Calibration profile paths are private metadata and redacted publicly.

## 13. Performance Requirements

- Sustain target refresh without format fallback

## 14. Testing Requirements

- Format negotiation and fallback tests
- State-change revocation
- Physical signal-path qualification

## 15. Out of Scope

- Dolby Vision
- Android/Linux HDR

## 16. References

- [ADR-007](../../adr/adr-007-separate-sdr-and-hdr-qualification.md)
