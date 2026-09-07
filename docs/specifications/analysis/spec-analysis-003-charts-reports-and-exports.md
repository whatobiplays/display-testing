# Charts, Reports, and Exports Specification

**Document ID:** SPEC-ANALYSIS-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-ANALYSIS-001, SPEC-ANALYSIS-002, REF-OUTPUT-001, PHASE-004  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Generate deterministic human- and machine-readable outputs from accepted results.

## 2. Responsibilities

- Generate HTML, PDF, CSV, JSON, SVG, PNG, and 4K video assets
- Use Quicksand and WhatObiPlays visual tokens
- Show evidence, method version, uncertainty, exclusions, and retakes
- Preserve machine-readable schemas

## 3. Non-Responsibilities

- Uploading or publishing
- Editing raw evidence
- Inventing editorial observations

## 4. Platform Applicability

Host-side; outputs are platform-neutral with asset variants.

## 5. Public Interfaces

- `ReportGenerator::generate(SessionId, ReportProfile) -> ReportBundle`
- `ExportSchemaVersion` and content manifest
- `VideoAssetProfile { width=3840, height=2160, safe_margins, font_family=Quicksand }`

## 6. Data and State Model

- Bundle contains manifest plus content-addressed files
- Every displayed metric includes stable metric ID and evidence link

## 7. Workflows and State Transitions

- Resolve accepted result set, verify publishability, render outputs, validate schemas/layout, attach provenance

## 8. Persistence

Outputs are derived artifacts and may be regenerated without replacing earlier hashes.

## 9. Concurrency and Cancellation

Jobs may run concurrently per format but bundle finalization is atomic.

## 10. Failure and Recovery

- Missing font, evidence, or unsupported metric blocks affected bundle
- PDF/render mismatch fails visual verification

## 11. Events and Observability

- Report generation and format validation results

## 12. Security and Privacy

Public profile redacts private serials, paths, secrets, and operator-local metadata.

## 13. Performance Requirements

- Standard report bundle under 30 seconds excluding video encode

## 14. Testing Requirements

- JSON schema tests
- CSV round-trip
- SVG/PNG snapshot tests
- PDF render-and-compare
- 4K safe-margin and font tests

## 15. Out of Scope

- CMS integration
- Automatic video editing

## 16. References

- [REF-OUTPUT-001](../../reference/ref-output-001-publishing-formats.md)
