# Exclusive Render Leases

**Document ID:** ADR-003  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** ARCH-001, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

The lab core and ColourSpace may both need to control one measurement surface, but concurrent or stale commands invalidate evidence.

## 2. Options Considered

### 2.1 Last writer wins

Simple but unsafe and unauditable.

### 2.2 Separate renderer endpoints

Avoids contention but risks divergent output paths.

### 2.3 Session-bound exclusive lease

One renderer with explicit ownership transfer.

## 3. Decision

Require one authenticated, expiring, session-bound render lease for every **lab-managed native** renderer surface. The v1 official TestUFO webpage is an explicitly operator-authorized external-browser presentation interval governed separately by ADR-015. Its independent browser does not hold a lab-renderer lease and cannot issue native `Presented` receipts. The managed native lease must be released before browser presentation, and no native and external display owner may overlap.

## 4. Rationale

A lease makes ownership, expiry, rejection, and safe blanking explicit and testable.

## 5. Consequences

### 5.1 Positive

- No ambiguous control
- Stale command rejection
- Auditable ownership

### 5.2 Negative

- Renewal and transfer logic add protocol states

### 5.3 Follow-Up

- Define monotonic sequence semantics
- Fault-inject disconnect and expiry
- Verify external official TestUFO browser handoff, independent observation/stop, and no overlapping native lease per ADR-015

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
- [ADR-015](adr-015-official-testufo-webpage-for-v1-ghosting.md)
