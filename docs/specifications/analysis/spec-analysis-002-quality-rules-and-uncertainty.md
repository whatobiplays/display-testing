# Quality Rules and Uncertainty Specification

**Document ID:** SPEC-ANALYSIS-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** SPEC-ANALYSIS-001, REF-THRESHOLD-001, ADR-008, PHASE-004  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Apply WhatObiPlays classifications without exceeding meter, method, or repeatability limits.

## 2. Responsibilities

- Apply versioned per-metric thresholds
- Propagate declared measurement uncertainty
- Suppress unsupported comparisons per metric/method rather than withholding compatible independent axes
- Label contextual metrics
- Explain classification inputs

## 3. Non-Responsibilities

- Combined scoring
- Industry certification claims
- Automatic subjective judgment

## 4. Platform Applicability

Shared across qualified SDR platforms; HDR uses separate rules.

## 5. Public Interfaces

- `QualityRuleSet::classify(Metric, Context) -> ClassificationOutcome`
- `ComparisonGuard::evaluate(ResultSet, ResultSet) -> CompatibilityOutcome`

## 6. Data and State Model

- Classifications: `Excellent, Good, Weak, Contextual, Unclassified`
- Outcome records rule ID/version, value/bound, uncertainty, and explanation
- Procedural operator overrides are reported with their scope and reason; they cannot upgrade invalid presentation, probe, synchronization, or method evidence into quantitative validity

## 7. Workflows and State Transitions

- Check metric support and uncertainty, apply exact threshold, detect boundary ambiguity, emit outcome or unclassified reason

## 8. Persistence

Rule sets are versioned references; outcomes are derived and reproducible.

## 9. Concurrency and Cancellation

Pure calculation.

## 10. Failure and Recovery

- Missing uncertainty, invalid technical evidence, or incompatible method returns Unclassified for affected metrics; unaffected axes remain usable
- Boundary overlap is reported rather than forced

## 11. Events and Observability

- Rule applied, classification withheld, comparison blocked

## 12. Security and Privacy

None beyond general artifact redaction.

## 13. Performance Requirements

- Negligible relative to analysis

## 14. Testing Requirements

- Threshold boundary tables
- Uncertainty overlap tests
- No-combined-score architecture test

## 15. Out of Scope

- Recommendation ranking
- HDR classification

## 16. References

- [REF-THRESHOLD-001](../../reference/ref-threshold-001-editorial-thresholds-and-uncertainty.md)
- [ADR-008](../../adr/adr-008-independent-result-axes.md)
