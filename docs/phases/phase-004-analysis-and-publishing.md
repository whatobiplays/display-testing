# PHASE-004 — Analysis and Publishing

**Document ID:** PHASE-004  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** PHASE-003  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Convert accepted evidence into defensible measurements, compatible comparisons, reports, charts, video assets, and claim provenance.

## 2. User-Visible Outcome

An operator can regenerate all quantitative results and publishing assets from accepted evidence while entering visible consequences and editorial judgments separately.

## 3. Dependencies

PHASE-003 must provide its documented capability. ARCH-001, ARCH-002, and DESIGN-001 remain controlling.

## 4. In Scope

- Measurement normalization
- Color, brightness, contrast, uniformity, gamut, ABL, and uncertainty calculations
- Editorial classifications without a combined score
- HTML/PDF/CSV/JSON/SVG/PNG/4K output
- Compatibility-guarded comparisons and anchors
- Game-scene registry
- Claim-evidence ledger
- Golden-data qualification

## 5. Platform Applicability

- **Shared:** Rust domain contracts, evidence rules, compatibility, and validation unless narrowed below.
- **Windows host:** Required as the operator and measurement host.
- **Android:** Consumes the qualified SDR client and evidence contracts.
- **Linux x86-64 and ARM64:** Future client compatibility is preserved; no device implementation is authorized.

## 6. Out of Scope

- Automated editorial judgment
- Calibration profile generation
- Publication of differences below supported uncertainty
- Unverified cross-methodology ranking

## 7. Required Specifications

- SPEC-ANALYSIS-001 through SPEC-ANALYSIS-005
- REF-OUTPUT-001
- REF-THRESHOLD-001
- REF-MEAS-001

## 8. Ordered Implementation Slices

1. **SLICE-P04-001** — Measurement normalization
2. **SLICE-P04-002** — Calculations
3. **SLICE-P04-003** — Quality rules and uncertainty
4. **SLICE-P04-004** — Charts and reports
5. **SLICE-P04-005** — 4K video assets
6. **SLICE-P04-006** — Comparison database
7. **SLICE-P04-007** — Game and editorial evidence
8. **SLICE-P04-008** — Golden-data qualification

## 9. Failure, Cancellation, and Recovery

Work must fail closed on uncertain ownership, evidence, or physical state. Cancellation retains evidence, releases leases, and restores controlled state where applicable. Restart reconstructs durable state but requires operator confirmation before resuming physical actions.

## 10. Security and Privacy

Private-lab operation only. Secrets are redacted, control is authenticated and session scoped, and no cloud upload, analytics, or public listener is introduced.

## 11. Test Strategy

Use test-first unit, contract, migration, fault-injection, deterministic snapshot, and platform build verification. Physical-device and equipment evidence is a separate gate wherever required.

## 12. Exit Criteria

- [ ] Golden calculations match independent expected values within declared tolerances
- [ ] All outputs regenerate deterministically
- [ ] Coverage and volume remain separate
- [ ] OLED floor handling never emits zero-nit or infinite-contrast claims
- [ ] Per-metric compatibility allows independently compatible axes while withholding invalid pairings
- [ ] Partial reports retain only supported accepted claims, clearly identify missing blocks and unresolved restoration, and never claim full SDR qualification
- [ ] Super Metroid unpowered Wrecked Ship is in the canonical retro scene registry

## 13. Readiness

- [x] Outcome, dependencies, scope, exclusions, platform applicability, interfaces, persistence impact, failure behavior, security, tests, ordered increments, and measurable exit criteria are defined.
- [x] No blocking architecture decision remains.
- [x] Daniel accepted the capability and scope.

## 14. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
- [Specifications](../specifications/README.md)
