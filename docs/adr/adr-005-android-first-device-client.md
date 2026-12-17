# Android-First Device Client

**Document ID:** ADR-005  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

A first physical platform is needed to validate the protocol, exact renderer, ADB controls, LCD/OLED behavior, and portrait/landscape orientation.

## 2. Options Considered

### 2.1 Windows first

Aligns with host but delays mobile lifecycle and ADB proof.

### 2.2 Linux first

Useful for retro devices but has more window-system variation.

### 2.3 Android 11+ ARM64 first

Provides bounded platform support and strong control evidence.

## 3. Decision

Deliver Android 11/API 30+ on arm64-v8a as the first device client.

## 4. Rationale

It covers relevant handhelds while constraining OS and ABI complexity.

## 5. Consequences

### 5.1 Positive

- ADB-assisted control
- Meaningful LCD/OLED qualification
- Early orientation coverage

### 5.2 Negative

- OEM behavior varies
- Exact rendering requires native Android work

### 5.3 Follow-Up

- Use capability-based verification
- Qualify one LCD and one OLED

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
