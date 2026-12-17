# Independent Display Result Axes

**Document ID:** ADR-008  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

Brightness, color, uniformity, motion, reflections, and near-black behavior are materially different properties.

## 2. Options Considered

### 2.1 One score

Easy to rank but hides tradeoffs and arbitrary weights.

### 2.2 Per-axis results

More truthful and still comparable.

### 2.3 Narrative only

Flexible but discards useful quantitative structure.

## 3. Decision

Publish independent result groups and editorial classifications; do not calculate a combined display score.

## 4. Rationale

A single score would imply a weighting model the methodology cannot justify.

## 5. Consequences

### 5.1 Positive

- Tradeoffs remain visible
- No false precision
- OLED and LCD strengths remain interpretable

### 5.2 Negative

- Rankings require more explanation

### 5.3 Follow-Up

- Keep facts, visible consequences, and judgments separate

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
