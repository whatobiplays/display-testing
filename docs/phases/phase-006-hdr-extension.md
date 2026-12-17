# PHASE-006 — HDR Extension

**Document ID:** PHASE-006  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** PHASE-005  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Add a separately proven Windows HDR workflow without weakening the comparable SDR baseline.

## 2. User-Visible Outcome

A Windows HDR-capable handheld can complete a verified 10-bit PQ measurement and publishing workflow with recorded operating-system, profile, game, and output state.

## 3. Dependencies

PHASE-005 must provide its documented capability. ARCH-001, ARCH-002, and DESIGN-001 remain controlling.

## 4. In Scope

- 10-bit PQ swapchain proof
- Windows HDR state and profile evidence
- HDR ColourSpace adapter
- PQ EOTF and window measurements
- Near-black, clipping, tone-mapping, gamut-volume, and ABL analysis
- HDR reports and assets
- Physical signal-path qualification

## 5. Platform Applicability

- **Shared:** Rust domain contracts, evidence rules, compatibility, and validation unless narrowed below.
- **Windows host:** Required as the first HDR-qualified host and device path.
- **Android:** HDR excluded until independently qualified.
- **Linux x86-64 and ARM64:** HDR excluded until independently qualified.

## 6. Out of Scope

- Android HDR
- Linux HDR
- Numerical HDR publication before end-to-end proof
- Mixing HDR results into SDR classifications

## 7. Required Specifications

- SPEC-HDR-001
- SPEC-HDR-002
- REF-HDR-001

## 8. Ordered Implementation Slices

1. **SLICE-P06-001** — Signal-path proof
2. **SLICE-P06-002** — Windows HDR state
3. **SLICE-P06-003** — HDR measurement adapter
4. **SLICE-P06-004** — HDR calculations
5. **SLICE-P06-005** — HDR report and assets
6. **SLICE-P06-006** — Game validation
7. **SLICE-P06-007** — Physical qualification

## 9. Failure, Cancellation, and Recovery

Work must fail closed on uncertain ownership, evidence, or physical state. Cancellation retains evidence, releases leases, and restores controlled state where applicable. Restart reconstructs durable state but requires operator confirmation before resuming physical actions.

## 10. Security and Privacy

Private-lab operation only. Secrets are redacted, control is authenticated and session scoped, and no cloud upload, analytics, or public listener is introduced.

## 11. Test Strategy

Use test-first unit, contract, migration, fault-injection, deterministic snapshot, and platform build verification. Physical-device and equipment evidence is a separate gate wherever required.

## 12. Exit Criteria

- [ ] The swapchain and measurement path prove 10-bit PQ end to end
- [ ] All required Windows and game HDR state is recorded
- [ ] Windowed peak and sustained measurements pass fixture and physical tests
- [ ] EOTF, near-black, clipping, tone mapping, gamut volume, and ABL outputs are traceable
- [ ] Numerical publication remains gated until signal-path evidence is accepted

## 13. Readiness

- [x] Outcome, dependencies, scope, exclusions, platform applicability, interfaces, persistence impact, failure behavior, security, tests, ordered increments, and measurable exit criteria are defined.
- [x] No blocking architecture decision remains.
- [x] Daniel accepted the capability and scope.

## 14. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
- [Specifications](../specifications/README.md)
