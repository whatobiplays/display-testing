# HDR Measurement and Analysis Specification

**Document ID:** SPEC-HDR-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** SPEC-HDR-001, REF-HDR-001, SPEC-ANALYSIS-001, PHASE-006  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define HDR measurement blocks, PQ analysis, tone-mapping evidence, and publishing gates.

## 2. Responsibilities

- Measure 1, 2, 10, 25, 50, and 100-percent windows at 2 and 60 seconds
- Calculate PQ EOTF tracking, peak/sustained luminance, near-black, clipping, tone mapping, DCI-P3 coverage/volume, and ABL
- Record game HDR settings and calibration profile
- Generate HDR-specific outputs

## 3. Non-Responsibilities

- Publishing before path proof
- Mixing HDR into SDR thresholds
- Android/Linux HDR

## 4. Platform Applicability

Windows qualified HDR sessions only.

## 5. Public Interfaces

- `HdrAnalyzer::analyze(HdrMeasurementSet, HdrAnalysisProfile)`
- `HdrPublishabilityGate::evaluate(HdrSessionEvidence)`

## 6. Data and State Model

- Every metric links to verified path evidence and window/timing definition
- Game records include OS HDR, Auto HDR, calibration profile, in-game peak, bit depth, and format

## 7. Workflows and State Transitions

- Verify path, run window blocks, validate timing/drift, analyze PQ/near-black/clipping/gamut/ABL, attach game scenes, gate output

## 8. Persistence

HDR source and derived artifacts remain separate from SDR blocks.

## 9. Concurrency and Cancellation

One timed luminance block per display.

## 10. Failure and Recovery

- Lost path proof invalidates downstream block
- Timing deviation creates smallest-block retake

## 11. Events and Observability

- HDR block, path, analysis, and publication-gate events

## 12. Security and Privacy

Same private-lab/redaction policy as SDR.

## 13. Performance Requirements

- No fixed elapsed-time or hands-on duration limit; measurement stabilization and timed luminance observations remain required

## 14. Testing Requirements

- PQ formula vectors
- Window/timing fixtures
- Path-proof gate
- Physical HDR qualification

## 15. Out of Scope

- HDR calibration
- Dynamic-metadata formats

## 16. References

- [REF-HDR-001](../../reference/ref-hdr-001-hdr-measurement-definitions.md)
