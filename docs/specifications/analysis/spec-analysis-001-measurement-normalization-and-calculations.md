# Measurement Normalization and Calculations Specification

**Document ID:** SPEC-ANALYSIS-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** SPEC-CORE-003, SPEC-CORE-004, REF-MEAS-001, PHASE-004  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Normalize accepted measurements and calculate color, light, contrast, gamut, ABL, uniformity, and drift results reproducibly.

## 2. Responsibilities

- Normalize engine rows into canonical tristimulus records
- Calculate xyY, CCT, Δuv, separate gamma-2.2 tracking, sRGB/D65 accuracy with the sRGB transfer function and CIE 1931 2° observer using ΔE2000, gamut coverage/volume, luminance, contrast, ABL, uniformity, and drift
- Carry units, reference white, adaptation, formula version, and uncertainty
- Handle meter floor explicitly

## 3. Non-Responsibilities

- Creating a combined score
- Inferring missing patches
- Treating below-floor black as zero
- Editorial judgment

## 4. Platform Applicability

Shared host-side analysis for every qualified platform.

## 5. Public Interfaces

- `Normalizer::normalize(ImportedMeasurementSet, NormalizationProfile) -> CanonicalMeasurementSet`
- `Analyzer::analyze(CanonicalMeasurementSet, AnalysisProfile) -> AnalysisResultSet`
- `Metric { metric_id, value?, unit, classification?, uncertainty, evidence_links, formula_version }`

## 6. Data and State Model

- All colors identify encoding, primaries, reference white, transfer target, CIE 1931 2° observer, ColorChecker Classic 24 source/version when applicable, and explicitly qualified chromatic adaptation method
- Coverage and volume are separate metric IDs
- sRGB-target color accuracy and gamma-2.2 tracking have distinct metric IDs, references, and evidence provenance
- Out-of-tolerance operating luminance is preserved as measured and blocks any comparison requiring a 200 cd/m² matched condition
- Below-floor readings carry a censored bound rather than a numeric zero

## 7. Workflows and State Transitions

- Validate completeness/compatibility, normalize, compute primitives, compute aggregate metrics, apply uncertainty, emit provenance-linked results

## 8. Persistence

Canonical sets and metrics are derived artifacts/records with ordered source hashes.

## 9. Concurrency and Cancellation

One analysis job at a time, serialized with other lab work. Computation must not depend on incidental scheduling for output order or floating-point result serialization.

## 10. Failure and Recovery

- Invalid domain, missing reference, unit mismatch, or incompatible correction blocks affected metrics
- Censored black produces bounded contrast wording

## 11. Events and Observability

- Normalization and analysis start/complete/fail with profile hashes

## 12. Security and Privacy

No secrets; reports may redact private device serials.

## 13. Performance Requirements

- Full SDR analysis under 2 seconds per mode on reference host

## 14. Testing Requirements

- Published formula vectors
- Independent ColourSpace cross-check
- Boundary and censored-value tests
- Determinism and serialization tests

## 15. Out of Scope

- HDR formulas
- Panel response time
- Calibration LUT generation

## 16. References

- [REF-MEAS-001](../../reference/ref-meas-001-sdr-measurement-definitions.md)
- [REF-THRESHOLD-001](../../reference/ref-threshold-001-editorial-thresholds-and-uncertainty.md)
