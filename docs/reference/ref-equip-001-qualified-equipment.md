# Qualified Equipment

**Document ID:** REF-EQUIP-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the canonical qualified equipment used by specifications, tests, and reports.

## 2. Canonical Definitions

1. Meter: Calibrite Display Pro HL; serial and selected correction recorded per session.
2. Camera: Fujifilm X-T5.
3. Primary macro lens: Fujinon XF 80 mm F2.8 R LM OIS WR Macro.
4. Slider: NEEWER ER1-80, 31.5-inch motorized rail.
5. Camera capture: mechanical shutter, manual exposure/focus/white balance, IBIS/OIS disabled for pursuit, RAW+JPEG, approximately f/5.6–f/8.
6. Slider control: supported app/remote operation with calibrated constant-speed region; no BLE reverse engineering.
7. Physical qualification requirements: speed/constant-velocity repeatability, pursuit slope/alignment, synchronization track continuity, and actual-versus-planned exposure must have measured distributions, explicit uncertainty, tolerances, and independent golden-capture evidence. Merely naming the camera and slider does not establish qualification.

## 3. Normalization Rules

Equipment profiles use stable IDs, immutable versions, serial-private/public-redacted fields, calibration method/date/result/tolerance/evidence.

## 4. Compatibility and Versioning

Changing meter, correction policy, camera processing, slider calibration, or lens geometry may make results incompatible and requires explicit comparison evaluation.

## 5. Validation Rules

Meter correction and operating floor must be recorded. Slider and camera calibration must physically establish speed, timing, synchronization, and repeatability tolerances before quantitative comparison claims. Camera settings and EXIF must match the shot plan. A method without calibrated thresholds is qualitative-only.

## 6. Change Process

New equipment requires a profile and qualification evidence before quantitative use.

## 7. References

- [SPEC-CAPTURE-001](../specifications/capture/spec-capture-001-equipment-profiles.md)
