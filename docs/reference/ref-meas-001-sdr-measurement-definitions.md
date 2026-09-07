# SDR Measurement Definitions

**Document ID:** REF-MEAS-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the canonical sdr measurement definitions used by specifications, tests, and reports.

## 2. Canonical Definitions

1. Operating luminance: 200 cd/m², accepted from 196 through 204 cd/m²; use verified maximum if unreachable.
2. Full sequence: 59 patches—11 grayscale steps, 24 RGB/CMY saturation patches, and 24 ColorChecker-style colors.
3. Brightness: full-field white at 0/25/50/75/100 percent; maximum at 2 and 60 seconds.
4. OLED/mini-LED: 10-percent white window at 2 and 60 seconds.
5. Contrast: full-field white and black at the same operating setting.
6. Uniformity: nine points at 200 cd/m² or verified maximum.
7. Drift: beginning/midpoint/end white references.

## 3. Normalization Rules

RGB codes are 8-bit full range unless a later version says otherwise. Geometry, range, encoding, reference white, observer, adaptation, units, correction, and stabilization are explicit. Coverage and volume remain distinct.

## 4. Compatibility and Versioning

Any change to patch identities, order semantics, stabilization, operating luminance tolerance, or formula interpretation creates a new version. Results compare only through SPEC-X-001.

## 5. Validation Rules

Retake when white luminance drifts over 3 percent, white point drifts over 1 ΔE2000, required patches are missing/duplicated/conflicting, device state changes, presentation evidence mismatches, or the probe moves. Below-floor black is censored, never zero.

## 6. Change Process

Change by governed review; preserve prior versions and hashes.

## 7. References

- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
