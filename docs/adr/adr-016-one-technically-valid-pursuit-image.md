# One Technically Valid Pursuit Image per Required Condition

**Document ID:** ADR-016  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-12-01  
**Depends On:** ADR-012, ADR-015, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

ADR-014 originally required five technically valid pursuit captures per rate/method group, and ADR-015 initially carried that count into the official live TestUFO browser method. Before implementation or physical qualification, the owner reconsidered whether five images are necessary to identify visible ghosting. Five files from one slider movement primarily provide within-pass observations; multiple separate movements provide additional rig-repeatability information. Neither count by itself proves the browser, method, or rig is qualified, and a fixed five-image quota adds capture and archival effort even when one image has a verified synchronization track.

This decision **amends only the image-count and sampling requirement of ADR-015**. Its official TestUFO page, external Chrome, native 1:1 pixel mapping, timing, handoff, and independently calibrated physical-qualification requirements remain authoritative. ADR-014 remains historical, including its rejected five-image rationale.

## 2. Alternatives Considered

1. **Five technically valid images from five distinct physical passes:** provides more direct within-device between-pass repeatability evidence but incurs repeated movement and does not by itself establish the rig's calibrated correctness.
2. **Five technically valid images, allowing burst frames from one pass:** avoids forced repeated movements but still makes image count an arbitrary publication gate; images from one pass share correlated motion conditions.
3. **At least one technically valid exposure per required rate/qualified-method condition, with no fixed pass count:** sufficient source evidence to inspect visible artifacts under that condition when independent rig/browser/method qualification passes. Selected.

## 3. Decision

For each required actual refresh-rate and qualified `testufo-ghosting-web` method/configuration group, **one independently validated, technically `Valid` original pursuit image is the minimum**. There is no minimum number of physical pursuit passes beyond obtaining that valid image. A qualifying exposure may come from one photo or a burst within one pass; validate each candidate independently. Rejected `Invalid` and unresolved `Marginal` images never qualify. More images or passes are acquired only when technical validation fails, interpretation is ambiguous, or a separately defined measurement/qualification procedure requires them. New physical acquisition attempts remain separately operator-authorized; no automatic retakes or lifetime attempt limit.

**Separately qualify rig repeatability** using physical calibration across repeated movements, including speed, synchronization, tracking geometry, exposure, and uncertainty. One passing image never substitutes for rig/browser/method qualification or operating-condition compatibility gates. A single technically valid exposure can substantiate a visible ghosting/overshoot observation for the **tested condition**, but cannot by itself establish temporal variability, repeatability across passes, absence of ghosting in all conditions, or unsupported statistical confidence/response-time claims. Quantitative image-derived findings remain subject to separately qualified analysis definitions and uncertainties.

If **exactly one** eligible technically valid source image is available, it is the uniquely identified source image; no ranking is needed. If **several** valid images exist, **ADR-017 (approved 2026-12-01)** requires the first technically `Valid` image in verified acquisition order, with stable `CaptureId` tie-breaking and an immutable candidate-set/evidence record. Do not choose the sharpest, last-indexed, or most flattering image. ADR-017 resolves the formerly open multi-image representative-selection decision; acceptance of the design is not physical-qualification evidence.

## 4. Rationale

The synchronization track checks individual pursuit exposures. Repeating camera motion is most useful to characterize the rig's repeatability, a separate physical-qualification responsibility. The capture-count minimum should express evidence sufficiency for the scoped observation, not stand in for rig qualification. Removing an arbitrary quota reduces operator work without weakening per-image validity, site timing, pixel scale, provenance, safety, or retention requirements.

## 5. Consequences and Invariants

- Update DESIGN-001, REF-PATTERN-001, PHASE-003, and SPEC-CAPTURE-003/004 to use **one technically valid image** as the count threshold per rate/method group; no compulsory number of passes. This v1 specification decision precedes published results and does not itself claim physical qualification.
- `QuantitativeIncomplete` due to **capture count** applies when no `Valid` image exists. One valid image removes only that blocker; independent browser, rig, analysis and compatibility gates can still withhold quantitative claims.
- Preserve each image's original hash and evidence, calibration/validator version, frame-rate/sync/scale provenance, attempts and `Valid | Marginal | Invalid` dispositions. Retain accepted source bytes unchanged. Rejected managed candidates may be pruned only after durable rejection audit and reference checks under ADR-012; never delete operator source files.
- Preserve the live official TestUFO webpage and `testufo-ghosting-web` v1 identity while updating its **unpublished** versioned protocol acceptance criteria. Any later change after publication requires explicit versioning and comparison-compatibility review.
- Rig qualification includes between-movement repeatability checks; do not invent tolerances or treat a valid device photo as proof of physical qualification.
- The formerly open multi-image representative-selection decision is resolved by ADR-017: first technically valid image in recorded acquisition order, canonical `CaptureId` tie-breaker, and reproducible source retention. No median or image-quality scoring is authorized.

## 6. References

- [ADR-012](adr-012-selective-capture-retention.md)
- [ADR-014 (historical)](adr-014-one-qualified-pursuit-pattern.md)
- [ADR-015 (official TestUFO source)](adr-015-official-testufo-webpage-for-v1-ghosting.md)
- [ADR-017 (approved representative selection)](adr-017-first-valid-pursuit-acquisition.md)
- [REF-PATTERN-001](../reference/ref-pattern-001-pattern-catalog.md)
- [SPEC-CAPTURE-004](../specifications/capture/spec-capture-004-pursuit-validation.md)
