# Shared Rust Core, Flutter Shells, and Native Renderers

**Document ID:** ADR-001  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

Workflow and evidence rules must stay consistent across platforms, while exact display presentation needs direct platform control.

## 2. Options Considered

### 2.1 Flutter everywhere

Maximizes UI reuse but places a high-level renderer in the measurement path.

### 2.2 Fully native applications

Maximizes platform control but duplicates workflow and state logic.

### 2.3 Shared Rust core with selective shells

Centralizes authority while keeping measurement surfaces native.

## 3. Decision

Use a shared Rust lab core, Flutter for the Windows operator and Android setup/status UI, and platform-native measurement surfaces.

## 4. Rationale

It preserves one domain authority without pretending every platform has the same graphics path.

## 5. Consequences

### 5.1 Positive

- One protocol and state model
- Native control where precision matters
- Linux ARM64 avoids Flutter

### 5.2 Negative

- FFI and lifecycle boundaries require explicit testing
- More than one language/toolchain

### 5.3 Follow-Up

- Qualify every renderer independently
- Keep Flutter outside exact measurement output

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
