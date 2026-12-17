# First Technically Valid Pursuit Image in Acquisition Order

**Document ID:** ADR-017  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-12-01  
**Depends On:** ADR-012, ADR-015, ADR-016, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

ADR-016 lowered the v1 TestUFO pursuit minimum to one technically valid image per required refresh-rate/method group. A burst or later authorized physical pass may nonetheless produce several technically `Valid` originals. Publication then needs a repeatable representative that does not favor displays that happen to look sharper, blurrier or less ghosted in one exposure. The former five-capture median proposal was never fully defined or approved.

## 2. Alternatives Considered

1. **Sharpest or most visually favorable image:** biases display comparisons and conflates camera-tracking quality with panel quality. Rejected.
2. **Median blur or ghosting metric:** introduces a substantive, unqualified selection metric and more-than-one-image requirement for a task satisfied by one valid exposure. Rejected for v1.
3. **Image selected by import/validation completion order:** deterministic only by accident; filesystem timing and validation scheduling can reorder source images. Rejected.
4. **First technically valid image in recorded acquisition order:** simple, reproducible, neutral to observed panel performance once independent technical validity is established, and compatible with both single shots and bursts. **Selected.**

## 3. Decision

The v1 representative selector is `pursuit-first-valid-acquisition`, version `1`, scoped to **one fully identified pursuit capture group** (actual refresh rate, qualified TestUFO method/browser/configuration and the same block attempt, identified by the existing `BlockKey { session_id, mode_run_id, block_id, attempt }`). Apply the following contract:

1. **Eligible candidate set:** all ingested, integrity-verified original images in the group's closed selection snapshot whose independently assessed technical class is `Valid` under the recorded validator/threshold and qualifying physical-method evidence. Invalid, unresolved marginal, unrelated groups, unknown source ordering, and images pending ingestion/validation are not silently considered eligible.
2. **Acquisition order:** capture a durable order key corresponding to the actual exposure sequence, independent of import time, file listing, validation finish, perceived motion clarity or apparent panel quality. Host shot/pass records plus corroborated camera frame/filename/metadata sequence establish the key; a burst contains individually ordered exposures within its parent physical pass. Preserve the supporting provenance. If acquisition order is missing, contradictory, or cannot be reconciled to the original images, **block automatic selection** and require operator evidence reconciliation, not an invented ordering.
3. **Selection:** choose the eligible image with the **lowest recorded acquisition ordinal**. If more than one image shares the same verified ordinal, choose the one with the lowest stable `CaptureId` in canonical bytewise lexical order. This tie-break resolves equal-order evidence; it must not be used to conceal missing or contradictory acquisition order.
4. **Closure and immutability:** selection runs after all intended acquisitions for that group are closed and every candidate in the selection snapshot has a final disposition. Freeze the full group key, candidate-set identities/hashes/order and individual validity results in a derived selection record. Identical stimulus settings in another mode run or retake do not share candidates or count credit; passes and burst frames within the same block attempt may share the group. If later evidence is discovered or validator/method qualification changes, create a **new** explicitly attributed selection/result revision; never silently replace the original accepted selection or retroactively change a published result.
5. **Retention:** retain unchanged source originals for the chosen image **and all technically valid candidates considered** in the selection snapshot, including nonchosen candidates, plus order evidence, validator/result provenance, selector ID/version and the selected `CaptureId`. Retain compact rejection/disposition audits for rejected candidates under ADR-012. Never delete a user's camera card/source-folder originals.
6. **Claims:** one selected image supports a scoped visual ghosting/overshoot observation after separate method qualification. Selection does not estimate cross-pass variability, panel transition time, or statistical confidence; no median, averaging or panel-performance weighting is performed.

If exactly one image is `Valid`, this same selector uniquely selects it with no special scoring. If no image is `Valid`, the image-count gate remains incomplete under ADR-016. Multiple physical passes are not required merely to select a representative. A failed or ambiguous acquisition-order check is distinct from a technically invalid image and cannot be overridden into a quantitative claim.

## 4. Rationale

Choosing the earliest technically valid image removes discretionary image quality ranking and makes a one-image workflow the common case. Separating physical validity from publication choice prevents a technically excellent image of a poorly performing panel from being rejected. Durable chronological provenance and a frozen candidate set prevent late imports and software scheduling from changing the selection.

## 5. Consequences

- SPEC-CAPTURE-003 documents stable exposure/pass identities and order evidence through import; SPEC-CAPTURE-004 applies the versioned selector only after group closure. DESIGN-001 and PHASE-003 adopt the same rule.
- Selection results and inputs are hash-linked, immutable and reproducible under ADR-012 and SPEC-CORE-003. Invalid/rejected candidate byte cleanup remains subject to the prior audit and reference safeguards.
- Verify tests for a single valid image, an invalid earlier image followed by a valid image, valid burst frames, multiple physical passes, equal verified ordinals using `CaptureId`, identical stimulus settings across different session/mode runs and block attempts without cross-group count credit or selection, different ingestion and validation orders, interrupted ingest, missing/contradictory order, and late-arriving images.
- This decision resolves the last open v1 capture-methodology design gate. **Ready for Implementation is not physical qualification or implementation completion.**

## 6. References

- [ADR-012](adr-012-selective-capture-retention.md)
- [ADR-015](adr-015-official-testufo-webpage-for-v1-ghosting.md)
- [ADR-016](adr-016-one-technically-valid-pursuit-image.md)
- [SPEC-CAPTURE-003](../specifications/capture/spec-capture-003-guided-camera-capture.md)
- [SPEC-CAPTURE-004](../specifications/capture/spec-capture-004-pursuit-validation.md)
