# Publishing Formats

**Document ID:** REF-OUTPUT-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the canonical publishing formats used by specifications, tests, and reports.

## 2. Canonical Definitions

1. Report: HTML and PDF.
2. Machine data: versioned JSON and CSV.
3. Charts: SVG primary and PNG rendered derivative.
4. Video: 3840×2160 assets with Final Cut-safe margins.
5. Typography: supplied Quicksand Light, Regular, Medium, SemiBold, and Bold.
6. Required visual outputs: conditions table, default/best summary, brightness curve, grayscale/gamma, gamut, accuracy, uniformity heatmap, pursuit images with official TestUFO URL/browser/configuration/VSYNC provenance and qualification status, subpixel macro, game frames, limitations/retakes.
7. Claim-evidence ledger accompanies every report bundle, whether partial or fully qualified.
8. Partial bundles identify omitted required blocks, per-axis validity and compatibility, restoration status, and why the evaluation is not fully qualified.

## 3. Normalization Rules

Numeric precision follows uncertainty policy. Public profiles redact secrets, absolute paths, private serials, and network identifiers. Chart scales and colors remain consistent across compared devices.

## 4. Compatibility and Versioning

Every format has a schema or rendering-profile version. Prior outputs remain reproducible from their original versions.

## 5. Validation Rules

Validate JSON schema, CSV round-trip, SVG structure, PNG dimensions, PDF render, fonts, safe margins, evidence links, and redaction.

## 6. Change Process

Visual-token changes create a new output profile; semantic schema changes follow SPEC-X-001.

## 7. References

- [SPEC-ANALYSIS-003](../specifications/analysis/spec-analysis-003-charts-reports-and-exports.md)
