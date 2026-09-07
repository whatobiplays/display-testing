# Guided Camera Capture Specification

**Document ID:** SPEC-CAPTURE-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-CAPTURE-001, SPEC-CAPTURE-002, PHASE-003  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Guide physical setup, settings, repetitions, naming, and ingest for pursuit and static inspection captures.

## 2. Responsibilities

- Generate ordered shot checklist
- Require explicit setup confirmations
- Create collision-free capture IDs and expected filenames
- Ingest camera originals and metadata
- Associate attempts with session/block/shot plan

## 3. Non-Responsibilities

- Undocumented camera remote control
- Automatically positioning hardware
- Selecting marginal evidence without review

## 4. Platform Applicability

Windows operator workflow; physical operation uses Fujifilm X-T5 and qualified lenses.

## 5. Public Interfaces

- `CaptureGuide::create(ShotPlan) -> GuidedCapture`
- `CaptureIngest::scan(SourceDirectory, ExpectedCaptureSet) -> IngestReport`
- `CaptureAttempt { capture_id, plan_hash, ordinal, operator_confirmations }`

## 6. Data and State Model

- Shot states: `Planned, SetupConfirmed, Armed, Captured, Ingested, Validating, Accepted, Rejected`

## 7. Workflows and State Transitions

- Show settings/geometry, confirm physical setup, arm expected capture, record operator trigger, ingest and match EXIF/filename/time, validate, accept or retake

## 8. Persistence

Original files enter source artifacts unchanged. EXIF extraction and matching reports are derived/audit artifacts.

## 9. Concurrency and Cancellation

One armed capture per rig. Filesystem watcher events are deduplicated by content hash.

## 10. Failure and Recovery

- Missing/ambiguous files remain unmatched
- EXIF mismatch blocks automatic acceptance
- Interrupted ingest is idempotent

## 11. Events and Observability

- Shot armed, capture observed, file matched, validation requested, retake requested

## 12. Security and Privacy

Ingest roots are explicit and bounded; filenames and EXIF are untrusted input.

## 13. Performance Requirements

- Ingest starts within 2 seconds of file stability
- Thumbnail generation does not modify originals

## 14. Testing Requirements

- Filename collision, duplicate copy, partial file, EXIF mismatch, and restart tests

## 15. Out of Scope

- Camera firmware control
- Cloud photo import

## 16. References

- [SPEC-CAPTURE-001](spec-capture-001-equipment-profiles.md)
