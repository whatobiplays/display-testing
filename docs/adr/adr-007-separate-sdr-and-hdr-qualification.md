# Separate SDR and HDR Qualification

**Document ID:** ADR-007  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

HDR adds transfer-function, bit-depth, operating-system, tone-mapping, and window-size dependencies that are absent from the comparable SDR baseline.

## 2. Options Considered

### 2.1 One combined workflow

Convenient but weakens comparability.

### 2.2 Visual-only HDR forever

Safe but leaves useful measurements unavailable.

### 2.3 Separate qualified module

Preserves SDR and adds HDR only after proof.

## 3. Decision

Keep SDR as the standard protocol and add HDR as a separately qualified Windows module.

## 4. Rationale

An independent gate prevents plausible-looking but invalid HDR numbers.

## 5. Consequences

### 5.1 Positive

- Stable SDR baseline
- Explicit HDR signal proof
- Platform-specific qualification

### 5.2 Negative

- Additional workflow and equipment time
- Android/Linux HDR deferred

### 5.3 Follow-Up

- Block numerical output until 10-bit PQ is proven
- Record every HDR state input

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
