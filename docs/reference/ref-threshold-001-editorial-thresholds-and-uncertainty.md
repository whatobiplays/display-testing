# Editorial Thresholds and Uncertainty

**Document ID:** REF-THRESHOLD-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** ADR-008, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the canonical editorial thresholds and uncertainty used by specifications, tests, and reports.

## 2. Canonical Definitions

| Metric | Excellent | Good | Weak |
|---|---:|---:|---:|
| Average ΔE2000 | ≤1.5 | >1.5 and ≤3.0 | >3.0 |
| Maximum ΔE2000 | ≤3 | >3 and ≤5 | >5 |
| sRGB coverage | ≥99% | ≥95% and <99% | <95% |
| D65 white-point error | ≤2 ΔE | >2 and ≤4 ΔE | >4 ΔE |
| Maximum luminance deviation | ≤10% | >10% and ≤20% | >20% |
| Maximum uniformity color error | ≤2 ΔE | >2 and ≤4 ΔE | >4 ΔE |
| LCD sequential contrast | ≥1500:1 | ≥1000:1 and <1500:1 | <1000:1 |
| Minimum white luminance | ≤5 nits | >5 and ≤10 nits | >10 nits |

## 3. Normalization Rules

Point classifications use disjoint full-precision intervals as written. When the declared uncertainty interval crosses a threshold, report boundary overlap and withhold a forced categorical grade. Maximum brightness is contextual, not graded universally. Differences below roughly 0.5 ΔE are not editorialized without stronger uncertainty evidence.

## 4. Compatibility and Versioning

Rule-set version is recorded. Results classified under different rules may show both original and recomputed classifications but are not silently replaced.

## 5. Validation Rules

No combined score. No zero-nit/infinite-contrast report below the meter floor. No industry-certification language.

## 6. Change Process

Daniel approves threshold changes; preserve rationale and historical version.

## 7. References

- [ADR-008](../adr/adr-008-independent-result-axes.md)
