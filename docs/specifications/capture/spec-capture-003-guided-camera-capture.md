# Guided Camera Capture Specification

**Document ID:** SPEC-CAPTURE-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-12-01  
**Depends On:** SPEC-CAPTURE-001, SPEC-CAPTURE-002, ADR-012, ADR-016, ADR-017, PHASE-003  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Guide physical setup, settings, repetitions, naming, and ingest for pursuit and static inspection captures.

## 2. Responsibilities

- Generate guided TestUFO browser/setup and shot checklists using **the actual** `https://testufo.com/ghosting` page, method `testufo-ghosting-web` v1, with **at least one** technically valid pursuit image per required refresh-rate/qualified-method group and no prescribed pass count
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
- `CaptureAttempt { capture_id, pass_id, plan_hash, acquisition_ordinal, operator_confirmations }`. `pass_id` identifies the physical slider movement; `acquisition_ordinal` is the actual per-image exposure sequence within its capture group, corroborated by operator shot record and original camera sequence evidence. Burst frames each have their own capture identity and order.

## 6. Data and State Model

- Shot states: `Planned, SetupConfirmed, Armed, Captured, Ingested, Validating, Accepted, Rejected`
- A rejected attempt has a durable `CaptureDisposition` independently identifying whether managed candidate bytes are retained or discarded. Attempt records persist after bytes are discarded.
- Track attempted images, physically initiated passes, and technically valid individual image counts separately for the SPEC-CAPTURE-004 group, keyed by the existing `BlockKey` (session, mode run, block and attempt) plus official webpage origin/method, browser/site configuration evidence, actual refresh rate, and qualified method. At least **one `Valid` original image** is required to satisfy v1's capture-count minimum; unresolved `Marginal` or `Invalid` images never qualify, even if many were attempted. The image-count gate does not replace separately required physical rig/browser/analysis qualification.
- **Sampling and representative selection settled (ADR-016/017):** one `Valid` original image meets the count requirement, from any physical pass or burst within the same block attempt and stimulus group. A retake with a new attempt identity or a different mode run cannot borrow count credit or candidates. Rig repeatability is qualified separately. When several valid images exist, choose the **first technically valid image in verified actual acquisition order** (lowest acquisition ordinal), with the lowest canonical `CaptureId` breaking a genuine tie in ordinal. Selection never depends on apparent ghosting, sharpness, file import order, or validator completion order.
- The operator records the stable physical pass and exposure order, corroborates it against source-camera sequence evidence, and durably closes the candidate group before representative selection. A missing or contradictory chronology blocks automatic selection pending operator evidence reconciliation; do not fabricate an order. Preserve the original hashes and final technical-validity outcomes for all candidates.

## 7. Workflows and State Transitions

- **Order is mandatory:** (1) operator authorizes the external TestUFO interval; (2) host blanks/verifies and releases the native render lease **before** any Chrome navigation/background switch; (3) operator or verified intent opens official HTTPS Ghosting in **external Google Chrome by default**; (4) operator verifies Chrome identity/version, native 1:1 physical pixel scale (including TestUFO resolution preflight and Ghosting-page reconfirmation), the requested Classic 960 label and corroborating physical-displacement/cadence evidence that meets SPEC-CAPTURE-002’s method gate, sync track, spacing/background, fullscreen, stable FPS matching refresh, and recorded browser/page diagnostics; (5) only with qualified page evidence, confirm camera settings/geometry and authorize the new physical acquisition. Alternate browsers must be separately physically qualified; embedded WebView is not a fallback. Record URL, browser/site version when observable, timestamp, independent photo/diagnostic hashes and native lease-release receipt. Then arm and ingest with EXIF/filename/time correlation, reconstruct the original exposure sequence (including individual burst frames) independently of file-arrival time, validate and durably disposition all group candidates, apply the ADR-017 v1 representative selector, accept or request a retake. A new physical capture attempt starts only after a new explicit operator authorization; rejection never silently re-arms the camera. Accepted camera originals and every valid candidate supporting representative selection are promoted unchanged to retained evidence; an invalid candidate may be pruned from managed staging only after durable final rejection and reference checks.

## 8. Persistence

Accepted camera originals enter canonical source evidence unchanged. Preserve **all technically valid candidates considered**, even nonchosen ones. Freeze a derived selection record with the full SPEC-CAPTURE-004 group key, including `BlockKey`, original capture IDs/hashes, acquisition-order evidence, validator/threshold versions and outcomes, the `pursuit-first-valid-acquisition` v1 selector identity, and the selected `CaptureId`. Later discovery or revalidation produces a new derived result without altering an already accepted selection. Rejected candidate files are temporary until final disposition; preserve compact attempt, EXIF/validation summary, hash, outcome, and deletion audit, not large rejected original bytes by default. Never modify or delete files on the camera card or in the operator-selected external source directory. EXIF extraction and matching reports for retained captures are derived/audit artifacts.

## 9. Concurrency and Cancellation

One armed capture per rig. Filesystem watcher events are deduplicated by content hash.

## 10. Failure and Recovery

- Missing/ambiguous files remain unmatched
- EXIF mismatch blocks automatic acceptance
- Missing, inconsistent, or unverified actual exposure order blocks automated representative selection until operator evidence reconciliation. File scan/import order or validator completion order cannot substitute for shutter sequence. A pending earlier exposure blocks premature group closure.
- Missing/unqualified Chrome, unintended default-browser resolution, embedded WebView, an unqualified alternate browser, browser site load failure, wrong origin, inconsistent site configuration, or stale/unknown essential timing or FPS synchronization prevents quantitative acquisition; operator can stop or collect properly labeled qualitative observations
- Interrupted ingest is idempotent
- Interrupted rejection/discard reconciles attempt metadata and managed candidate bytes without deleting any accepted, pending-review, shared, or golden source

## 11. Events and Observability

- Shot armed, capture observed, file matched, validation requested, retake requested

## 12. Security and Privacy

Ingest roots are explicit and bounded; filenames and EXIF are untrusted input.

## 13. Performance Requirements

- Ingest starts within 2 seconds of file stability
- Thumbnail generation does not modify originals

## 14. Testing Requirements

- Filename collision, duplicate copy, partial file, EXIF mismatch, and restart tests
- Failed candidate keeps compact rejection metadata, while valid representative-selection inputs and operator source folders remain unchanged; shared hash or pending-review candidates never lose bytes on discard
- No automatic capture retries after failure, and no arbitrary lifetime attempt cap; each retake uses a new operator-authorized attempt ID
- Evidence tests verify **external handoff authorization, verified native blank and lease release, then Chrome launch, then separate TestUFO 1:1/FPS/VSYNC qualification, then capture authorization** in that exact order; early navigation or backgrounding is rejected, a browser timing/scale failure blocks quantitative acceptance, and the client does not invent native renderer receipts during browser capture
- Test zero valid files after multiple invalid/marginal attempts -> `QuantitativeIncomplete` by count; one independently `Valid` exposure from one pass or one valid frame in a burst -> count complete, regardless of pass count. A technically valid image showing visible ghosting stays valid. Rig qualification is independent; no fixed pass quota or automatic retakes.
- ADR-017 contract tests: the first verified `Valid` image wins after preceding invalid/marginal images; burst exposure order and multiple physical passes remain distinguishable; reversed import/validation completion order cannot alter the chosen image; equal verified acquisition ordinals use canonical `CaptureId`; missing/contradictory order and pending candidates block selection; late-discovered originals create new result revisions; all considered technically valid candidate originals remain immutable.

## 15. Out of Scope

- Camera firmware control
- Cloud photo import

## 16. References

- [SPEC-CAPTURE-001](spec-capture-001-equipment-profiles.md)
- [ADR-017](../../adr/adr-017-first-valid-pursuit-acquisition.md)
