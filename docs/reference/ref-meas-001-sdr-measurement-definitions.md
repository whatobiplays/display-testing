# SDR Measurement Definitions

**Document ID:** REF-MEAS-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the canonical sdr measurement definitions used by specifications, tests, and reports.

## 2. Canonical Definitions

1. Operating luminance: target 200 cd/m² with an in-tolerance interval of 196–204 cd/m². If no verified stable setting falls within the interval—including coarse brightness controls or a maximum below 196 cd/m²—select the nearest stable measured setting, report its actual luminance, and mark the operating point `OutOfTolerance`. Never label it as measured at 200 cd/m². Comparisons requiring a matched operating point are restricted; preserve the measured setting and reason.
2. Full sequence: 59 patches—11 grayscale steps, 24 RGB/CMY saturation patches, and ColorChecker Classic 24 reference colors. The normative protocol fixture must enumerate every patch ID, integer channel code, ordering, stabilization condition, ColorChecker dataset version/source, reference value, and formula profile; prose counts alone do not qualify an executable definition.
3. Brightness: full-field white at 0/25/50/75/100 percent; maximum at 2 and 60 seconds.
4. OLED/mini-LED: 10-percent white window at 2 and 60 seconds.
5. Contrast: full-field white and black at the same operating setting.
6. Uniformity: nine points at the same verified operating luminance chosen under rule 1 (200 cd/m² in tolerance when possible, otherwise the recorded nearest stable out-of-tolerance setting); never label an out-of-tolerance run as measured at 200 cd/m².
7. Drift: beginning/midpoint/end white references.
8. Warm-up: require 15 minutes of powered, continuously active display stabilization before measurement; repeat the full warm-up after actual panel screen-off/power-down (not a black test pattern), power cycling, or a material refresh/HDR signal-path change. Switching picture presets or brightness alone requires the applicable measured settling interval, not a new full warm-up. No overall session or operator-active duration limit applies. Per-patch stabilization and 2-second/60-second readings remain mandatory.
9. Preset screening: at a matched verified operating luminance, sample D65 white plus full red, green, and blue primaries for each selectable preset and calculate the arithmetic mean ΔE2000 against the same sRGB/D65 reference. Record actual luminance, all four errors, correction, validity, and uncertainty. A lower mean qualifies as more accurate only when the difference exceeds supported uncertainty. A tie involving factory default favors factory default. If two or more nondefault presets are tied for best and each is demonstrably better than factory default, select the first in the device's session-recorded preset enumeration order for the additional complete run, retain the ordered candidate set and uncertainty evidence, and do not claim the selected preset is more accurate than the tied alternatives. Screening does not establish full-mode color accuracy.

## 3. Normalization Rules

RGB codes are 8-bit full range unless a later version says otherwise. Primary SDR accuracy targets sRGB primaries, D65 white, the sRGB transfer function, CIE 1931 2° observer, and ΔE2000. Gamma 2.2 tracking is reported separately and must never substitute as the sRGB accuracy reference. The ColorChecker Classic 24 dataset, source illuminant, reference coordinates, any chromatic adaptation to the D65 comparison space, geometry, range, units, meter correction, and stabilization are explicitly versioned. Coverage and volume remain distinct.

## 4. Compatibility and Versioning

Any change to patch identities, order semantics, stabilization, operating luminance tolerance, ColorChecker dataset, target reference, or formula interpretation creates a new version. Results compare only through SPEC-X-001. PHASE-001 acceptance requires reviewed machine-readable definitions with golden independent test vectors.

## 5. Validation Rules

Retake when white luminance drifts over 3 percent, white point drifts over 1 ΔE2000, required patches are missing/duplicated/conflicting, device state changes, presentation evidence mismatches, or the probe moves. Below-floor black is censored, never zero.

A technical rejection creates an operator-visible retake request; it never automatically starts another physical measurement or capture. Each new physical attempt requires a distinct operator authorization and attempt identity. Idempotent transport-command retransmission for the same attempt is not a retake. There is no arbitrary session-lifetime attempt cap; the operator may stop and export qualifying partial results.

## 6. Change Process

Change by governed review; preserve prior versions and hashes.

## 7. References

- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
