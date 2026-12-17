# Charts, Reports, and Exports Specification

**Document ID:** SPEC-ANALYSIS-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-12-01  
**Depends On:** SPEC-ANALYSIS-001, SPEC-ANALYSIS-002, REF-OUTPUT-001, PHASE-004  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Generate deterministic human- and machine-readable outputs from accepted results.

## 2. Responsibilities

- Generate HTML, PDF, CSV, JSON, SVG, PNG, and 4K video assets
- Use Quicksand and WhatObiPlays visual tokens
- Show evidence, method version, uncertainty, exclusions, and retakes; distinguish partial exports from fully qualified SDR evaluations
- Preserve machine-readable schemas

## 3. Non-Responsibilities

- Uploading or publishing
- Editing raw evidence
- Inventing editorial observations

## 4. Platform Applicability

Host-side; outputs are platform-neutral with asset variants.

## 5. Public Interfaces

- `ReportGenerator::generate(SessionId, ReportProfile, ReportResultSelections) -> ReportBundle` where the profile requests `PartialAcceptedResults` or `FullyQualifiedEvaluation` and identifies the requested metrics and mode-run scopes
- `ReportResultSelections = Map<(ModeRunId, MetricId), AcceptedMetricResultId>` uses the immutable result ID defined in SPEC-ANALYSIS-004. Selections apply to one requested mode run and metric in the report session, not to all uses of that metric.
- `ExportSchemaVersion` and content manifest
- `VideoAssetProfile { width=3840, height=2160, safe_margins, font_family=Quicksand }`

## 6. Data and State Model

- Bundle contains manifest plus content-addressed files
- Every displayed metric includes stable metric ID, immutable `AcceptedMetricResultId`, evidence link, **session/mode-run ID and recorded mode-run role** (factory default, selected best, other complete preset, or explicitly labeled screening-only). The report must not conflate screening accuracy with full-mode accuracy or imply one session has only one version of a metric.
- Report manifest records the frozen result IDs for every rendered mode-run/metric entry, whether selected explicitly or resolved from a sole eligible result, along with per-axis qualification, missing required blocks, restoration state, and comparison exclusions; partial outputs never claim complete SDR qualification
- Official TestUFO pursuit findings include source HTTPS URL, browser/version, observed page build or `unknown`, requested Classic 960 px/s label, qualified observed physical-speed evidence, sync-track and scaling configuration, FPS/refresh evidence, independent rig qualification, capture hashes and any site/browser compatibility caveats; do not claim a hash of remotely served TestUFO code. Disclose the **selected original `CaptureId`**, `pursuit-first-valid-acquisition` v1 selector, acquired-order/candidate-set provenance and per-image technical-validity counts (without implying multiple physical passes). One selected image is not a statistical variability or ghosting-absence claim.

## 7. Workflows and State Transitions

- Resolve **explicit mode-run scope/role** for default and selected-best summaries, then filter each requested metric to eligible accepted results in that exact session, mode run, metric and claim scope. A sole eligible result can resolve without an explicit ID; two or more require the exact ID in `ReportResultSelections`. A supplied ID must match all those constraints. No implicit latest, first, or fallback selection. Verify claim-level evidence and selected export qualification, render outputs from the resolved IDs, validate schemas/layout, and attach provenance. Full SDR qualification requires all required blocks and verified restoration; partial exports require valid evidence only for the claims they actually contain.

## 8. Persistence

Outputs are derived artifacts and may be regenerated without replacing earlier hashes. Regeneration of an earlier result set uses its stored manifest and frozen result IDs, not another catalog lookup for current preferred results. Selecting newer accepted analyses explicitly produces a new derived bundle.

## 9. Concurrency and Cancellation

Report jobs run serially under the global lab queue, including across output formats; bundle finalization is atomic. Safety and cancellation events do not wait for export completion.

## 10. Failure and Recovery

- Missing font, evidence, or unsupported metric blocks affected bundle; missing unrelated blocks are explicitly listed in a partial report rather than fabricated or silently treated as complete
- An ambiguous metric without an explicit ID or a supplied ID outside the requested session, mode run, metric, eligibility, acceptance or claim scope blocks the affected claim without substitution.
- PDF/render mismatch fails visual verification

## 11. Events and Observability

- Report generation and format validation results

## 12. Security and Privacy

Public profile redacts private serials, paths, secrets, and operator-local metadata.

## 13. Performance Requirements

- Standard report bundle under 30 seconds excluding video encode

## 14. Testing Requirements

- JSON schema tests, including a single technically valid pursuit image and an ADR-017 multiple-valid-image selector with stable selected original ID, full candidate-set hash, source-order evidence, versioning, and explicit limited-scope interpretation
- Immutable input regression: after another derivation is accepted for the same mode run and metric, a fresh request without an explicit ID is ambiguous. An earlier manifest still resolves the same accepted result despite new derivations or reversed index order; invalid, unaccepted or wrong-scope IDs fail without fallback.
- CSV round-trip
- SVG/PNG snapshot tests
- PDF render-and-compare
- 4K safe-margin and font tests

## 15. Out of Scope

- CMS integration
- Automatic video editing

## 16. References

- [REF-OUTPUT-001](../../reference/ref-output-001-publishing-formats.md)
- [SPEC-ANALYSIS-004](spec-analysis-004-comparison-database-and-compatibility.md)
