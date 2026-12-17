# PHASE-003 — Pursuit and Inspection Capture

**Document ID:** PHASE-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-12-01  
**Depends On:** PHASE-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Automate repeatable pursuit and static panel evidence around the Fujifilm X-T5, XF 80 mm macro, and NEEWER ER1-80.

## 2. User-Visible Outcome

The operator receives exact shot plans, captures evidence with explicit physical gates, ingests originals, validates synchronization tracks, requests operator-authorized retakes without an arbitrary lifetime attempt cap, and exports deterministically processed comparisons.

## 3. Dependencies

PHASE-002 must provide its documented capability. ARCH-001, ARCH-002, and DESIGN-001 remain controlling.

## 4. In Scope

- Equipment profiles
- Slider calibration
- Pursuit speed/exposure planning
- Guided capture
- Static inspection plans
- Sync-track validation
- The official live `https://testufo.com/ghosting` webpage on the handheld in **external Google Chrome by default** (method `testufo-ghosting-web` v1), with **at least one technically valid original pursuit image** per required refresh-rate/qualified-method combination and **no fixed physical-pass count** (ADR-016); separately qualified alternate browsers only. No embedded WebView, local UFO clone or moving-photo/MPRT requirement in v1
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
- Native reimplementation or frozen redistribution of the TestUFO webpage in v1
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
- [ ] The actual official HTTPS page, requested Classic 960 px/s label and qualifying **observed physical displacement per frame × verified cadence** per SPEC-CAPTURE-002, verified external Chrome package/version by default (or separately qualified alternate browser), sync-track visibility, **verified native 1:1 pixel scale** using the site's Resolution Test and rechecking Ghosting after navigation, operator-confirmed fullscreen, observed FPS-vs-refresh synchronization and timing warnings are recorded; unsupported, embedded, or desynchronized browsers cannot yield quantitative results
- [ ] Capture thresholds for speed, slope, track continuity, geometry and exposure derive from physically qualified rig calibration and independent golden captures; unqualified methods cannot support quantitative cross-device claims
- [ ] Valid and invalid sync tracks are correctly classified against golden captures
- [ ] RAW originals supporting accepted analysis remain immutable; eligible managed temporary bytes may be disposed of only after durable final rejection audit and reference checks
- [ ] The single official TestUFO Ghosting webpage, browser timing/scaling and sync track physically qualify at 60 Hz and at least one higher native refresh rate; **at least one independently technically `Valid` original image** per required rate/method group within its own block attempt meets only the capture-count gate, regardless of pass count. Separately verified rig repeatability across physical movements, browser/VSYNC and quantitative-analysis qualification remain necessary to complete integrated SDR pursuit-camera qualification
- [ ] Rejected attempts remain inspectable through durable metadata, metrics, and reasons; their verified `RetainedBytes` or `DiscardedBytes` disposition matches actual availability. Only eligible managed temporary bytes may be discarded after durable final rejection and checks for accepted, pending-review, shared or golden references. Never delete operator source originals; preserve unchanged technically valid originals considered in representative selection or used in accepted analysis
- [ ] A capture rejection never auto-starts another pass; a new physical attempt requires an explicit operator action and has no arbitrary lifetime cap
- [ ] Android's browser handoff is explicitly operator authorized, the native surface is blanked and its lease released **before Chrome navigation**, the site is then qualified, and recovery safely returns to native rendering without inventing external browser `Presented` receipts
- [ ] Zero valid captures cannot qualify a quantitative pursuit group regardless of attempted image/pass count; **one valid capture** clears the image-count gate but cannot override a browser, rig, method, or analysis failure. An incomplete group may produce independently supportable qualitative disclosures only
- [x] Owner approved ADR-016: one technically valid image per rate/method group, whether a single exposure or burst frame, **no fixed number of passes**. Rig-repeatability qualification remains an independent requirement
- [x] Owner approved ADR-017: for a finalized capture group scoped to its session, mode run, block and attempt, select the **first technically `Valid` image in verified exposure acquisition order**, breaking an equal verified ordinal with canonical `CaptureId`; preserve all valid candidate originals and an immutable selector/candidate record. If chronology is missing or contradictory, fail closed until corroborated and reconciled. No median or image-quality ranking

## 13. Readiness

- [x] Outcome, dependencies, scope, exclusions, platform applicability, interfaces, persistence impact, failure behavior, security, tests, ordered increments, and measurable exit criteria are defined.
- [x] The official TestUFO browser/rig architecture, one-valid-image sampling-unit rule (ADR-016), and deterministic first-valid-acquisition representative selector (ADR-017) are accepted. No blocking capture-methodology design decision remains.
- [x] Owner approved all pending v1 capture-sampling and representative-selection decisions. PHASE-003 is **Ready for Implementation**, not implemented or physically qualified; all unchecked physical exit criteria remain required.

## 14. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
- [ADR-016](../adr/adr-016-one-technically-valid-pursuit-image.md)
- [ADR-017](../adr/adr-017-first-valid-pursuit-acquisition.md)
- [Specifications](../specifications/README.md)
