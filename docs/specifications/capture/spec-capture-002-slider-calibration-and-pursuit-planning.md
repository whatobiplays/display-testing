# Slider Calibration and Pursuit Planning Specification

**Document ID:** SPEC-CAPTURE-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-CAPTURE-001, REF-PATTERN-001, PHASE-003  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Translate panel geometry and motion pattern settings into calibrated slider speed, travel, timing, and exposure plans.

## 2. Responsibilities

- Calculate physical tracking speed
- Apply slider calibration mapping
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
- `PursuitInputs { active_width_mm, horizontal_pixels, pattern_px_per_s, refresh_hz }`

## 6. Data and State Model

- `slider_mm_per_s = pattern_px_per_s × active_width_mm / horizontal_pixels`
- `exposure_s = 4 / refresh_hz`
- Plan includes acceleration margin, valid travel interval, repetitions, and nearest supported camera exposure

## 7. Workflows and State Transitions

- Validate input, calculate ideal speed/exposure, map through calibration, verify travel, present operator plan

## 8. Persistence

Inputs, profile hash, calculations, rounding, and output plan are derived artifacts.

## 9. Concurrency and Cancellation

Pure deterministic calculation.

## 10. Failure and Recovery

- Invalid geometry, unreachable calibrated speed, insufficient travel, or stale calibration blocks capture
- Rounding beyond tolerance requires qualitative labeling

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
- Boundary/travel tests

## 15. Out of Scope

- Slider automation
- Response-time calculation

## 16. References

- [REF-PATTERN-001](../../reference/ref-pattern-001-pattern-catalog.md)
- [ADR-006](../../adr/adr-006-guided-equipment-operation.md)
