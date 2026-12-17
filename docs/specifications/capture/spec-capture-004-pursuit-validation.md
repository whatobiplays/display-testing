# Pursuit Validation Specification

**Document ID:** SPEC-CAPTURE-004  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-12-01  
**Depends On:** SPEC-CAPTURE-002, SPEC-CAPTURE-003, REF-PATTERN-001, ADR-012, ADR-015, ADR-016, ADR-017, PHASE-003  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Validate pursuit synchronization tracks reproducibly and surface confidence and rejection reasons.

## 2. Responsibilities

- Locate the active screen and synchronization track
- Estimate tracking alignment, slope, continuity, and exposure span
- Classify valid, invalid, or marginal
- Generate review overlays
- Select the **first technically `Valid` original image in verified acquisition order** within a closed pursuit capture group using approved ADR-017; a unique valid image selects itself. For multiple valid images, choose the lowest verified acquisition ordinal and break equal-ordinal ties using the lowest canonical bytewise lexical `CaptureId`. Do not select by sharpness, apparent ghosting, or other panel-performance metric.

## 3. Non-Responsibilities

- Inferring gray-to-gray time
- Hiding failed attempts
- Choosing the sharpest capture

## 4. Platform Applicability

Host-side deterministic image analysis.

## 5. Public Interfaces

- `PursuitValidator::validate(ImageArtifact, PursuitPlan) -> ValidationResult`
- `ValidationResult { class, metrics, reasons, overlay_artifact }`
- `class = Valid | Marginal | Invalid`
- `PursuitRepresentativeSelector::select(ClosedCaptureGroup, ValidatedCaptures) -> Result<RepresentativeSelection, SelectionError>`; persist `RepresentativeSelection { selector_id, selector_version, capture_group_key, selected_capture_id, ordered_candidate_ids_and_hashes, validator_versions_and_outcomes, acquisition_order_evidence, selection_inputs_hash }`. Selector identity is `pursuit-first-valid-acquisition` v1.

## 6. Data and State Model

- Metrics include track continuity, marker count, slope, scale agreement, exposure-refresh agreement, crop confidence, and clipping
- Threshold version is recorded together with rig calibration evidence, physically established uncertainty, and whether the method is physically qualified
- Each pursuit capture group is keyed by the existing `BlockKey { session_id, mode_run_id, block_id, attempt }` and the **external** `testufo-ghosting-web` v1 method, official origin/URL and observed site configuration/version where available, actual display refresh rate, supported browser package/version, and qualified pursuit method. This is **not** a locally hashed pattern; any unobservable live-site revision remains explicitly unknown. Version 1 requires at least **one independently `Valid` original pursuit image** per group, with no fixed number of physical passes (ADR-016). Invalid and unresolved marginal images do not count; track image validity per exposure and attempted-pass count separately within that group. Images or dispositions from a different `BlockKey` do not satisfy the count or enter the candidate set, even with identical stimulus settings. Distinct passes or burst frames within the same group remain independently orderable. This numerical minimum never waives independent physical rig/browser/method and quantitative-analysis qualification.
- Thresholds for slider-speed repeatability, slope/alignment, exposure span, marker/track continuity, and geometry must be derived from physical calibration and independent golden captures; invented numeric cutoffs are prohibited
- When a rig/method/threshold profile has not passed physical qualification, captures may support expressly qualitative observations only and must not become quantitative cross-device comparison evidence
- **Count and selection rules resolved (ADR-016/017):** one independently `Valid` original meets the capture-count gate without a pass quota. The representative is the earliest technically `Valid` candidate by **actual verified exposure order**, with the lowest canonical bytewise lexical `CaptureId` tie-breaking only for equal verified ordinals. Form the candidate set from the closed group of all ingested/integrity-verified images with final technical-validity outcomes and source order provenance. Never use import or validation completion order; missing or contradictory chronology blocks automated selection. Retain the original of **every** technically valid image considered, including nonchosen candidates; no median, sharpest-image metric, panel-performance weighting, or statistical-repeatability inference.

## 7. Workflows and State Transitions

- Before validation, require corroborating evidence of the official TestUFO page and complete Classic/fullscreen/1:1-native-pixel/sync-track/spacing configuration (including native-resolution preflight and Ghosting recheck), stable site-reported frame rate matching the actual target refresh, and absence of animation warnings. Apply SPEC-CAPTURE-002: require separate evidence of the requested speed label (960 px/s) and the observed physical displacement per presented frame × verified cadence. The measured speed must satisfy the qualified standard physical-speed requirement; the label alone cannot satisfy it. Missing or nonconforming motion evidence blocks standard-method quantitative acceptance. A site error, unexpected navigation, frame-rate cap or stutter, or unknown essential configuration blocks quantitative acceptance. Decode fixed pipeline, locate the photographed site's Ghosting synchronization track, evaluate track, produce overlay/result, and record technical-validity outcome per capture. Treat the per-group **image-count** requirement as satisfied after **one** independently `Valid` original source image from the required pattern/rate/qualified-method combination; do not require additional passes or burst frames. Quantitative use still requires independently qualified rig, website/browser timing, pixel scale, analysis definitions and uncertainty. A marginal or invalid outcome prompts operator review or retake rather than automatically initiating another pass; unresolved marginals and invalids never count. Visible ghosting in a technically valid image is evidence about the panel, not grounds for rejecting the image. Once intended acquisitions are closed and all candidates have durable dispositions, freeze the group candidate snapshot; apply ADR-017 selector v1 and hash-link the selected `CaptureId`, candidate order/IDs, validator versions/outcomes and corroborating exposure-order evidence. A marginal operator decision cannot bypass failed technical-validity or unqualified quantitative-method gates.

## 8. Persistence

Retain unchanged original bytes for every technically `Valid` image **considered in** representative selection or accepted analysis, including nonchosen candidates, with source page/URL, browser/version, operator-confirmed configuration, requested setting and observed physical-speed evidence, FPS/Hz/scale evidence, full group key including `BlockKey`, capture/pass IDs, verified acquisition ordinal/order provenance, validator and threshold versions, selected `CaptureId`, selector version, frozen candidate-set hash, metrics and overlays needed for reproducibility. Do **not** invent a TestUFO source-code hash or native renderer presentation acknowledgement. For finally rejected attempts, preserve compact metadata: identity, original hash, validator/threshold versions, measured rejection criteria, reasons, decision, and byte disposition. Only eligible managed temporary image bytes and overlays may be discarded after durable final rejection and reference checks under ADR-012 and SPEC-CORE-003. Never discard operator source originals or imply that discarded bytes remain verifiable.

## 9. Concurrency and Cancellation

Pursuit-validation jobs are queued serially with all other lab work; internal deterministic computation does not permit a second concurrent lab job.

## 10. Failure and Recovery

- Decode or crop uncertainty returns Invalid or Marginal, never silent fallback
- **Zero** technically valid original images yields `QuantitativeIncomplete` from the capture-count gate for the closed `BlockKey` and external-site/rate/method group regardless of attempted pass count; **one** `Valid` image clears that gate only, not independent physical or analytical gates. Eligible qualitative evidence may be disclosed separately but never substitutes for a failed quantitative prerequisite
- Third-party page unavailability, unexpected navigation/settings changes, capped frame rate on a high-refresh panel, or unverifiable website/browser timing fail closed for quantitative capture; accepted instrumented color work is preserved
- Model/version changes create new derived results only when retained source bytes exist; an audited discarded rejection cannot be revalidated without reacquisition
- Missing, ambiguous or contradictory original acquisition-order evidence returns `AcquisitionOrderUnverified` and blocks automated representative selection until evidence reconciliation; an unresolved earlier candidate blocks capture-group closure. Later source discovery or a validator change produces a new explicitly attributed derived result rather than rewriting a frozen accepted selection.

## 11. Events and Observability

- Validation started/completed and operator marginal decision

## 12. Security and Privacy

Image decoders run with bounded dimensions and resources.

## 13. Performance Requirements

- Validate a 40 MP RAW-derived frame within 15 seconds on reference host

## 14. Testing Requirements

- Golden valid, slanted, broken, wrong-speed, clipped, and no-track images
- Group qualification tests: zero valid captures fails the count gate even after multiple attempts; one technically `Valid` photo from one pass meets the minimum; one valid burst frame among invalid/marginal frames meets it; another valid photo from a different pass is not compulsory. A technically valid image showing strong ghosting remains accepted evidence. Method/browser/rig/analysis qualification and refresh/method compatibility still independently gate quantitative results; a failed gate is not overridden by any image count
- Browser qualification regressions: forged native presentation receipt, unobservable site version falsely hashed, wrong page, wrong Classic/Deluxe speed, a Classic 960 label with 7 physical px/frame at verified 144 Hz (1008 physical px/s) rejected absent applicable standard-method qualification, missing motion evidence or sync track, non-1:1 or unverifiable native pixel mapping, zoom changed after preflight, dropped/stalled FPS, page unavailable, and unsafe browser-to-native handoff
- ADR-017 deterministic selector tests: a sole valid image selects itself; preceding invalid/marginal images are skipped; burst and multi-pass exposure ordering stays intact within one group; identical stimulus settings across different mode runs or retakes cannot share count credit or candidates; earliest valid ordinal wins despite reversed import/validation order; equal verified ordinals use canonical `CaptureId`; missing or contradictory chronology blocks selection; pending earlier candidates block closure; late imports or validator revisions produce a new immutable result without changing accepted evidence; repeated runs produce identical selection input hashes and retain all considered technically valid original images.
- Physical-qualification gate tests forbid quantitative use of uncalibrated thresholds; retention tests preserve poor-performing-but-valid panels and all representative-selection candidates and verify compact audit and reference safeguards before discarding eligible managed temporary bytes; protected or external originals remain intact

## 15. Out of Scope

- AI generative assessment
- Temporal instrumentation

## 16. References

- [REF-PATTERN-001](../../reference/ref-pattern-001-pattern-catalog.md)
- [ADR-015](../../adr/adr-015-official-testufo-webpage-for-v1-ghosting.md)
- [ADR-016](../../adr/adr-016-one-technically-valid-pursuit-image.md)
- [ADR-017](../../adr/adr-017-first-valid-pursuit-acquisition.md)
