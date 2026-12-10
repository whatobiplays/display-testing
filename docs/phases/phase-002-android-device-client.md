# PHASE-002 — Android Device Client

**Document ID:** PHASE-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** PHASE-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Make Android 11+ ARM64 the first physically qualified display-client platform.

## 2. User-Visible Outcome

The operator can pair an Android handheld, verify capabilities and controlled state, render exact SDR patches and patterns, acquire a verified 200-nit operating point or report the closest stable out-of-tolerance setting, complete ColourSpace blocks, restore state, and retain qualification evidence.

## 3. Dependencies

PHASE-001 must provide its documented capability. ARCH-001, ARCH-002, and DESIGN-001 remain controlling.

## 4. In Scope

- ADB bootstrap and authenticated pairing
- Display capability inspection
- SurfaceView/EGL/OpenGL ES SDR renderer
- Controlled-state snapshot/apply/verify/restore
- Bounded 200-nit search
- ColourSpace render ownership
- Locally rendered inspection patterns, plus a separate operator-guided **official TestUFO Ghosting webpage** (`https://testufo.com/ghosting`) handoff through **external Google Chrome by default**; launch via a verified Android URL intent where supported and guide fullscreen/site setup. Alternative browsers require separate qualification. No local clone or embedded WebView is authorized for v1
- LCD/OLED physical qualification

## 5. Platform Applicability

- **Shared:** Rust domain contracts, evidence rules, compatibility, and validation unless narrowed below.
- **Windows host:** Required as the operator and measurement host.
- **Android:** Primary device-client target, Android 11/API 30+, ARM64.
- **Linux x86-64 and ARM64:** Future client compatibility is preserved; no device implementation is authorized.

## 6. Out of Scope

- 32-bit ABIs
- Android below API 30
- Android HDR
- Claims that screenshots prove emitted light
- Implementing or redistributing TestUFO assets, website code or a local pursuit renderer for v1

## 7. Required Specifications

- SPEC-CLIENT-001 through SPEC-CLIENT-004
- SPEC-X-004 and SPEC-X-005
- REF-MEAS-001
- REF-PATTERN-001

## 8. Ordered Implementation Slices

1. **SLICE-P02-001** — Android bootstrap and pairing
2. **SLICE-P02-002** — Display capability inspection
3. **SLICE-P02-003** — Exact SDR renderer
4. **SLICE-P02-004** — Controlled-state automation
5. **SLICE-P02-005** — 200-nit acquisition
6. **SLICE-P02-006** — ColourSpace network integration
7. **SLICE-P02-007** — Local inspection patterns and official TestUFO browser handoff
8. **SLICE-P02-008** — Physical qualification and hardening

## 9. Failure, Cancellation, and Recovery

Work must fail closed on uncertain ownership, evidence, or physical state. Cancellation retains evidence, releases leases, and restores controlled state where applicable. Restart reconstructs durable state but requires operator confirmation before resuming physical actions.

## 10. Security and Privacy

Private-lab operation only. Secrets are redacted, control is authenticated and session scoped, and no cloud upload, analytics, or public listener is introduced.

## 11. Test Strategy

Use test-first unit, contract, migration, fault-injection, deterministic snapshot, and platform build verification. Physical-device and equipment evidence is a separate gate wherever required.

## 12. Exit Criteria

- [ ] ARM64 APK installs and runs on Android 11+
- [ ] Native SDR/inspection renderer conformance passes for geometry, sequence, mode, and vertical synchronization; official TestUFO pursuit presentation is separately browser- and physically qualified, not a local renderer golden test
- [ ] One LCD and one OLED complete instrumented SDR measurements, preset evaluation, brightness, uniformity, and local inspection rendering; Android supports an explicit safe external-browser handoff to the official Ghosting page, while physical pursuit-camera validation remains PHASE-003
- [ ] Qualification collectively covers native-landscape and native-portrait panels
- [ ] Browser handoff requires explicit operator authorization and native render lease release. Prefer external Chrome with verified package/version and intent resolution; otherwise guide manual Chrome navigation. Observe actual official URL, browser/version, fullscreen/pixel scale, Classic UFO 960 px/s, enabled sync track and frame-rate/refresh correspondence. Missing/failing Chrome, silently selected default handlers, embedded WebViews, and unqualified alternate browsers cannot claim quantitative pursuit qualification
- [ ] Warm-up restarts after screen-off, power cycle, or material refresh/HDR path change; ordinary preset and brightness adjustments require their defined stabilization only
- [ ] Disconnect, restart, lifecycle interruption, deferred restoration, and independent verification evidence pass
- [ ] Customer protocol source and implemented adapter provenance are recorded

## 13. Readiness

- [x] Outcome, dependencies, scope, exclusions, platform applicability, interfaces, persistence impact, failure behavior, security, tests, ordered increments, and measurable exit criteria are defined.
- [x] No blocking architecture decision remains.
- [x] Daniel accepted the capability and scope.

## 14. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
- [Specifications](../specifications/README.md)
