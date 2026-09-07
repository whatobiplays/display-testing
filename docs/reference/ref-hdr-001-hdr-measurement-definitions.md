# HDR Measurement Definitions

**Document ID:** REF-HDR-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ADR-007, SPEC-HDR-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the canonical hdr measurement definitions used by specifications, tests, and reports.

## 2. Canonical Definitions

1. Transfer: PQ with verified 10-bit path.
2. Windows state: HDR, Auto HDR, calibration profile, display preset, bit depth, format, and mode.
3. Windows HDR Calibration profile and in-game peak setting recorded.
4. Luminance windows: 1, 2, 10, 25, 50, and 100 percent.
5. Timing: peak at 2 seconds and sustained at 60 seconds.
6. Metrics: PQ EOTF, peak/sustained luminance, DCI-P3 coverage/volume, near-black, clipping, roll-off, tone mapping, and ABL.
7. Gameplay: one fixed Cyberpunk 2077 scene and one separately registered dark/highlight scene.

## 3. Normalization Rules

Signal-path proof precedes measurement. Window geometry, background, metadata, stabilization, timing, and path-evidence hash are explicit.

## 4. Compatibility and Versioning

HDR results compare only when signal-path, pattern, meter/correction, and analysis profiles are compatible. SDR thresholds do not apply.

## 5. Validation Rules

Numerical publication is blocked unless the end-to-end 10-bit PQ path is accepted and unchanged for the block.

## 6. Change Process

Changes require renewed signal-path and physical qualification.

## 7. References

- [SPEC-HDR-001](../specifications/hdr/spec-hdr-001-hdr-signal-path.md)
