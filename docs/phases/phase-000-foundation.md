# PHASE-000 — Foundation

**Document ID:** PHASE-000  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** None  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Establish the governed repository, pinned toolchains, authoritative Rust boundaries, durable protocol/persistence primitives, simulator, and recovery baseline.

## 2. User-Visible Outcome

A contributor can clone the repository, validate documentation, build the Rust workspace, build the Windows operator shell and Android ARM64 client shell, and run a simulated recoverable session.

## 3. Dependencies

No completed delivery dependency. ARCH-001, ARCH-002, and DESIGN-001 govern the work.

## 4. In Scope

- Governed documentation and product contract
- Rust workspace and focused crates
- Flutter Windows operator and Android client shells
- Versioned protocol and storage primitives
- Simulator and workflow skeleton
- Cross-platform CI and recovery evidence

## 5. Platform Applicability

- **Shared:** Rust domain contracts, evidence rules, compatibility, and validation unless narrowed below.
- **Windows host:** Required as the operator and measurement host.
- **Android:** Buildable shell only.
- **Linux x86-64 and ARM64:** Future client compatibility is preserved; no device implementation is authorized.

## 6. Out of Scope

- Real ColourSpace traffic
- Physical display measurement or qualification
- Production calculations and reports
- Exact Android measurement rendering

## 7. Required Specifications

- SPEC-CORE-001 through SPEC-CORE-004
- SPEC-CLIENT-001
- SPEC-X-001 through SPEC-X-003

## 8. Ordered Implementation Slices

1. **SLICE-P00-001** — Documentation authority
2. **SLICE-P00-002** — Repository and toolchain bootstrap
3. **SLICE-P00-003** — Protocol and persistence foundation
4. **SLICE-P00-004** — Simulator and workflow skeleton
5. **SLICE-P00-005** — Foundation hardening

## 9. Failure, Cancellation, and Recovery

Work must fail closed on uncertain ownership, evidence, or physical state. Cancellation retains evidence, releases leases, and restores controlled state where applicable. Restart reconstructs durable state but requires operator confirmation before resuming physical actions.

## 10. Security and Privacy

Private-lab operation only. Secrets are redacted, control is authenticated and session scoped, and no cloud upload, analytics, or public listener is introduced.

## 11. Test Strategy

Use test-first unit, contract, migration, fault-injection, deterministic snapshot, and platform build verification. Physical-device and equipment evidence is a separate gate wherever required.

## 12. Exit Criteria

- [ ] Governed docs pass the documentation validator
- [ ] Rust formatting, lint, unit, contract, and migration tests pass
- [ ] Windows operator Debug build passes on Windows
- [ ] Android ARM64 Debug APK builds with minSdk 30
- [ ] Simulator demonstrates create, pause, restart, reconfirm, resume, and complete
- [ ] No physical qualification is represented as passing

## 13. Readiness

- [x] Outcome, dependencies, scope, exclusions, platform applicability, interfaces, persistence impact, failure behavior, security, tests, ordered increments, and measurable exit criteria are defined.
- [x] No blocking architecture decision remains.
- [x] Daniel accepted the capability and scope.

## 14. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
- [Specifications](../specifications/README.md)
