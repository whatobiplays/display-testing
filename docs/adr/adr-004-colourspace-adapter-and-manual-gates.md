# ColourSpace Adapter and Manual Gates

> **Historical decision only.** ADR-011 supersedes the fixed four-gate policy. The active requirement is one durable authorization per independently started measurement run, with the count determined by actual protocol work, retakes and restarts.

**Document ID:** ADR-004  
**Status:** Deprecated  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** ARCH-001, DESIGN-001  
**Supersedes:** None  
**Superseded By:** ADR-011

## 1. Context

ColourSpace DPS supports the meter and measurement workflow but full remote-control capabilities are tier-dependent and network details are customer documentation.

## 2. Options Considered

### 2.1 UI automation

Can click through DPS but is fragile and unsafe.

### 2.2 Invent network behavior

Fast to prototype but undocumented and invalid.

### 2.3 Adapter plus explicit gates

Automates supported boundaries and preserves future substitution.

## 3. Decision

Keep ColourSpace behind a measurement-engine adapter and require four explicit operator measurement-start gates in version 1.

## 4. Rationale

This captures reliable automation without making the measurement path depend on window coordinates or guessed protocol behavior.

## 5. Consequences

### 5.1 Positive

- Stable domain boundary
- Honest human intervention
- Future engine replacement

### 5.2 Negative

- Four manual actions remain
- Customer protocol is an external dependency

### 5.3 Follow-Up

- Implement fixtures and watched-folder import first
- Add real network behavior only from supplied documentation

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
- [ADR-011 (superseding)](adr-011-dynamic-colourspace-operator-gates.md)
