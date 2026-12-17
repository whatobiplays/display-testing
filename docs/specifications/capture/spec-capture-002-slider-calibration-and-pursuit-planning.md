# Slider Calibration and Pursuit Planning Specification

**Document ID:** SPEC-CAPTURE-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** SPEC-CAPTURE-001, REF-PATTERN-001, PHASE-003  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Translate panel geometry and motion pattern settings into calibrated slider speed, travel, timing, and exposure plans.

## 2. Responsibilities

- Calculate physical tracking speed
- Apply slider calibration mapping and propagate physically established speed repeatability/uncertainty into method qualification
- Check constant-velocity travel window
- Calculate four-refresh exposure
- Produce operator settings and uncertainty

## 3. Non-Responsibilities

- Sending BLE commands
- Estimating pixel response time
- Accepting a capture

## 4. Platform Applicability

Host-side; initial device is NEEWER ER1-80.

## 5. Public Interfaces

- `PursuitPlanner::plan(PursuitInputs, RigProfile) -> Result<PursuitPlan, PlanningError>`
- `PursuitInputs { active_width_mm, physical_horizontal_pixels, requested_web_px_per_s, observed_physical_px_per_frame, observed_web_px_per_s, observed_presentation_hz, observed_refresh_hz, verified_native_pixel_scale, source_method }` for the live official TestUFO test. **Standard v1 accepts `verified_native_pixel_scale == 1:1` only**; `requested_web_px_per_s` records the numeric page setting, not a measurement. Corroborate the physical displacement per presented frame and the stable presentation cadence (`observed_presentation_hz`) matching the actual refresh, then derive `observed_web_px_per_s` as their product. The observed speed is physical display pixels per second only after native resolution/scale is established. Never treat a page label or an unverified browser/CSS-pixel speed as physical motion.

## 6. Data and State Model

- At **verified 1:1 physical-pixel rendering only**, `slider_mm_per_s = observed_web_px_per_s × active_width_mm / physical_horizontal_pixels`, where `observed_web_px_per_s` means **physically verified display pixels per second**. For example 151 mm, 1920 physical horizontal pixels, 960 physical px/s yields 75.5 mm/s. Other or unknown pixel scales are unsupported for standard v1 and must be rejected **before** slider planning. Do not silently apply an assumed 1× scale to CSS pixels.
- `exposure_s = 4 / refresh_hz`
- Plan includes acceleration margin, valid travel interval, repetitions, and nearest supported camera exposure
- Pursuit tolerance and uncertainty profile is based on repeated physical calibration of the owned slider/camera rig and carries a versioned qualification status; no guessed numeric thresholds may be treated as physically qualified

## 7. Workflows and State Transitions

- On the handheld in the same browser, verify native panel timing/physical resolution and `https://testufo.com/resolution`: TestUFO's `Pixel Scale` set to `1:1 Display Native`, observed `Scale: 100.000%`, absence of scaling artifacts, and fullscreen resolution equal to the physical panel. On Android undo pinch-zoom. **Reverify effective scale, fullscreen, the requested Classic 960 px/s label and stable FPS/VSYNC on the Ghosting page itself after navigation**; the separate resolution test alone does not qualify the later stimulus. Record the label, observed physical displacement per frame, verified presentation cadence and resulting physical speed separately with their evidence. Reject missing/changed 1:1 evidence or missing, inconsistent or nonconforming physical motion evidence before calculating slider speed/exposure, mapping through calibration, travel, and presenting the operator plan. A documented, physically qualified standard-method tolerance applies only where its scope explicitly covers the observed stimulus speed; slider calibration alone does not qualify a different stimulus. Without such applicable tolerance, a demonstrated mismatch to the required 960 physical px/s blocks standard-method capture. Use only the qualified observed speed in the slider calculation.

## 8. Persistence

Inputs, profile hash, calculations, rounding, and output plan are derived artifacts.

## 9. Concurrency and Cancellation

Pure deterministic calculation.

## 10. Failure and Recovery

- Invalid geometry, non-1:1 or unverified native pixel scale, browser scaling/timing mismatch, page speed not physically verified, unreachable calibrated standard speed, insufficient travel, or stale calibration blocks standard-method capture **before** an incorrect slider plan is issued; return `UnsupportedPixelScale`/`UnverifiedPixelScale` (or corresponding typed reason), not an erroneous rig-speed limitation.
- An alternative pursuit speed requires an explicit versioned method and independent calibration/qualification; never silently retune pattern speed to fit the slider
- Rounding beyond a physically calibrated and qualified tolerance, or use of an unqualified threshold profile, requires qualitative-only labeling; do not publish quantitative cross-device claims

## 11. Events and Observability

- Plan generated or rejected with reason

## 12. Security and Privacy

No external control connection.

## 13. Performance Requirements

- Plan generation under 10 ms

## 14. Testing Requirements

- Dimensional-analysis tests
- Known 151 mm/1920 px/960 px/s case equals 75.5 mm/s
- Refresh exposure table tests
- Boundary/travel tests, including 151 mm/1920 physical px at 1:1 -> 75.5 mm/s; 2× pixel scale at site speed 960 -> `UnsupportedPixelScale` rather than an erroneous 75.5 mm/s plan (actual physical motion would be 151 mm/s); unverified scale, zoom/rotation changes after preflight, unreachable true-960 geometry, 60-fps-capped high-refresh browser, versioned alternative planning, and method incompatibility
- Nominal-versus-delivered regression: a Classic 960 label with 7 physical px/frame at a verified 144 Hz delivers 1008 physical px/s. Without applicable standard-method qualification, reject it as nonconforming instead of generating a 960-based plan; missing displacement or cadence evidence also blocks planning.
- Calibration/qualification tests prove repeatable physical measurements establish speed/alignment/exposure tolerances and that an unqualified rig cannot produce quantitative comparison eligibility

## 15. Out of Scope

- Slider automation
- Response-time calculation

## 16. References

- [REF-PATTERN-001](../../reference/ref-pattern-001-pattern-catalog.md)
- [ADR-006](../../adr/adr-006-guided-equipment-operation.md)
- [Official TestUFO resolution check](https://testufo.com/resolution)
- [Official TestUFO scaling settings](https://testufo.com/settings)
