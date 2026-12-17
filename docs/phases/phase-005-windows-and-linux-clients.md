# PHASE-005 — Windows and Linux Clients

**Document ID:** PHASE-005  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** PHASE-004  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Extend qualified client rendering to Windows, Bazzite-class Linux x86-64, and minimal Linux ARM64.

## 2. User-Visible Outcome

The same host protocol and pattern definitions can control physically qualified Windows and Linux handheld clients with platform-adapted display presentation and restoration.

## 3. Dependencies

PHASE-004 must provide its documented capability. ARCH-001, ARCH-002, and DESIGN-001 remain controlling.

## 4. In Scope

- Cross-platform conformance
- Windows SDL3/native client
- Linux x86-64 client
- Linux ARM64 client without Flutter
- Lifecycle, transport, and restore hardening
- Physical qualification

## 5. Platform Applicability

- **Shared:** Rust domain contracts, evidence rules, compatibility, and validation unless narrowed below.
- **Windows host:** Required as both host and a device-client target.
- **Android:** Existing client remains a conformance anchor.
- **Linux x86-64 and ARM64:** Required device-client targets with platform-adapted presentation.

## 6. Out of Scope

- macOS client
- Linux HDR
- Identical window-system implementation across Linux environments
- Flutter dependency on Linux ARM64

## 7. Required Specifications

- SPEC-CLIENT-005 through SPEC-CLIENT-007
- SPEC-X-004 and SPEC-X-005
- REF-PATTERN-001

## 8. Ordered Implementation Slices

1. **SLICE-P05-001** — Cross-platform conformance
2. **SLICE-P05-002** — Windows client
3. **SLICE-P05-003** — Linux x86-64 client
4. **SLICE-P05-004** — Linux ARM64 client
5. **SLICE-P05-005** — Restoration and recovery
6. **SLICE-P05-006** — Physical qualification

## 9. Failure, Cancellation, and Recovery

Work must fail closed on uncertain ownership, evidence, or physical state. Cancellation retains evidence, releases leases, and restores controlled state where applicable. Restart reconstructs durable state but requires operator confirmation before resuming physical actions.

## 10. Security and Privacy

Private-lab operation only. Secrets are redacted, control is authenticated and session scoped, and no cloud upload, analytics, or public listener is introduced.

## 11. Test Strategy

Use test-first unit, contract, migration, fault-injection, deterministic snapshot, and platform build verification. Physical-device and equipment evidence is a separate gate wherever required.

## 12. Exit Criteria

- [ ] Protocol conformance passes on every client
- [ ] Windows orientation variants are physically qualified
- [ ] A Bazzite handheld completes SDR presentation qualification
- [ ] A representative ARM64 retro handheld completes qualification
- [ ] Restoration and safe blank pass interruption tests on every platform

## 13. Readiness

- [x] Outcome, dependencies, scope, exclusions, platform applicability, interfaces, persistence impact, failure behavior, security, tests, ordered increments, and measurable exit criteria are defined.
- [x] No blocking architecture decision remains.
- [x] Daniel accepted the capability and scope.

## 14. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
- [Specifications](../specifications/README.md)
