# PHASE-003 — Pursuit and Inspection Capture

**Document ID:** PHASE-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** PHASE-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Automate repeatable pursuit and static panel evidence around the Fujifilm X-T5, XF 80 mm macro, and NEEWER ER1-80.

## 2. User-Visible Outcome

The operator receives exact shot plans, captures evidence with explicit physical gates, ingests originals, validates synchronization tracks, performs bounded retakes, and exports deterministically processed comparisons.

## 3. Dependencies

PHASE-002 must provide its documented capability. ARCH-001, ARCH-002, and DESIGN-001 remain controlling.

## 4. In Scope

- Equipment profiles
- Slider calibration
- Pursuit speed/exposure planning
- Guided capture
- Static inspection plans
- Sync-track validation
- Deterministic image processing
- Physical qualification

## 5. Platform Applicability

- **Shared:** Rust domain contracts, evidence rules, compatibility, and validation unless narrowed below.
- **Windows host:** Required as the operator and measurement host.
- **Android:** Consumes the qualified SDR client and evidence contracts.
- **Linux x86-64 and ARM64:** Future client compatibility is preserved; no device implementation is authorized.

## 6. Out of Scope

- BLE reverse engineering
- Undocumented Fujifilm automation
- Response-time or input-latency claims
- Sharpening, denoising, deblurring, or generative cleanup

## 7. Required Specifications

- SPEC-CAPTURE-001 through SPEC-CAPTURE-005
- REF-EQUIP-001
- REF-PATTERN-001

## 8. Ordered Implementation Slices

1. **SLICE-P03-001** — Equipment profiles
2. **SLICE-P03-002** — Slider calibration
3. **SLICE-P03-003** — Pursuit planning
4. **SLICE-P03-004** — Guided capture
5. **SLICE-P03-005** — Static inspection
6. **SLICE-P03-006** — Sync-track validation
7. **SLICE-P03-007** — Deterministic processing
8. **SLICE-P03-008** — Physical qualification

## 9. Failure, Cancellation, and Recovery

Work must fail closed on uncertain ownership, evidence, or physical state. Cancellation retains evidence, releases leases, and restores controlled state where applicable. Restart reconstructs durable state but requires operator confirmation before resuming physical actions.

## 10. Security and Privacy

Private-lab operation only. Secrets are redacted, control is authenticated and session scoped, and no cloud upload, analytics, or public listener is introduced.

## 11. Test Strategy

Use test-first unit, contract, migration, fault-injection, deterministic snapshot, and platform build verification. Physical-device and equipment evidence is a separate gate wherever required.

## 12. Exit Criteria

- [ ] Equipment profiles are versioned and hash-linked
- [ ] Slider repeatability evidence passes the documented tolerance
- [ ] Valid and invalid sync tracks are correctly classified against golden captures
- [ ] RAW originals remain immutable
- [ ] 60 Hz and at least one higher-refresh pursuit workflow physically pass
- [ ] Rejected and marginal captures remain inspectable

## 13. Readiness

- [x] Outcome, dependencies, scope, exclusions, platform applicability, interfaces, persistence impact, failure behavior, security, tests, ordered increments, and measurable exit criteria are defined.
- [x] No blocking architecture decision remains.
- [x] Daniel accepted the capability and scope.

## 14. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
- [Specifications](../specifications/README.md)
