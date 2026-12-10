# Flutter Presentation

**Document ID:** CONV-FLUTTER-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, ADR-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the repeatable engineering rules for flutter presentation.

## 2. Required Rules

- Treat Rust state as authoritative
- Keep widgets presentation-focused and feature-local
- Expose native rendering through explicit platform boundaries
- Support keyboard, touch, scaling, and accessibility in operator/setup UI
- Generate and verify FFI bindings deterministically

## 3. Prohibited Patterns

- Exact color patches drawn by Flutter
- Duplicated session state machines in Dart
- Direct SQLite access from widgets
- Linux ARM64 dependency on Flutter

## 4. Enforcement

- flutter analyze
- flutter test
- Windows and Android build jobs
- Bridge generation drift check

## 5. Exceptions

None.

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [ARCH-002](../architecture/documentation-architecture.md)
