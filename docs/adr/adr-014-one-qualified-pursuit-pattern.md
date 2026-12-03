# One Qualified Ghosting Pattern with Five Valid Pursuit Captures

> **Historical decision only:** ADR-015 supersedes the local-rendering requirement in favor of the official TestUFO webpage, and ADR-016 replaces the former five-valid-capture quota with **one technically valid image**. Preserve the historical alternatives and rationale below; do not implement the obsolete local pattern or quota.

**Document ID:** ADR-014  
**Status:** Deprecated  
**Owner:** Daniel  
**Last Updated:** 2026-11-23  
**Depends On:** ARCH-001, ADR-006, ADR-012, DESIGN-001  
**Supersedes:** None  
**Superseded By:** ADR-015

## 1. Context

The draft pursuit methodology required both a TestUFO-compatible ghosting pattern and a moving-photo/MPRT pattern, at 60 Hz and a higher native refresh rate. Each pattern/rate/method combination imposes significant camera/slider setup, capture, validation, and retention effort. Counting attempted rather than technically valid passes would permit an unusable capture set to satisfy the numeric quota.

## 2. Options Considered

1. **Two required patterns:** broader visible examples, but doubles required combinations and introduces independent method comparability/qualification for version 1.
2. **One moving-photo/MPRT pattern:** pictorial interpretation, but lacks the selected Ghosting pattern's direct synchronization-track evidence that the current validation method needs.
3. **One locally rendered, versioned TestUFO-compatible Ghosting pattern with synchronization track and at least five technically valid captures per refresh rate/method:** narrower, explicitly qualified, and reproducible; preserves other patterns as nonmandatory future alternatives.

For counting, five attempted passes could be satisfied by invalid images, whereas five technically valid captures guarantee a minimum usable set for a representative.

## 3. Decision

Version 1 requires exactly one primary quantitative pursuit pattern: a **locally rendered, versioned TestUFO-compatible Ghosting pattern with its synchronization track**. Identify it as `pursuit-ghosting-sync`, version `1`; its exact render definition and content hash must be frozen in the versioned protocol fixture before qualification. The moving-photo/MPRT catalog entry is optional and not part of the standard required matrix. The standard motion speed remains 960 px/s; other speeds require separately versioned and qualified methods.

For every required refresh rate and pursuit-method combination, collect **at least five distinct technically valid captures** of the selected pattern. Invalid and unresolved marginal captures do not count; retain their attempt/disposition audit under ADR-012. Validity concerns the acquisition/synchronization method, not whether the panel exhibits ghosting or blur. Choose a representative deterministically from the valid set, not by selecting the sharpest image. A physical retake requires explicit operator authorization and has no arbitrary lifetime attempt cap.

## 4. Rationale

The selected synchronization track supports the calibrated slope, continuity, and exposure checks already required by the pursuit validator. One pattern limits physical setup and archival cost without falsely treating two different visual demonstrations as equivalent measurements. The five-valid-capture minimum avoids quantitative conclusions based on a nominal quota filled by unusable passes.

## 5. Consequences

- Required pursuit groups are keyed by pattern identity/version/hash, actual refresh rate, and qualified method; no second pattern is silently added.
- A group with fewer than five technically valid captures is **quantitatively incomplete**, even if five or more physical passes were attempted. Qualitative evidence can be disclosed when it independently meets its validity and disclosure rules, never as a substitute for the quantitative quota.
- Every valid source image needed for representative selection is retained unchanged; invalid captures can be pruned only after the durable rejection audit and reference checks defined by ADR-012.
- Source rendering, slider-speed repeatability, camera exposure, sync-track thresholds, and independent golden captures still require physical qualification. This ADR is a methodology decision, not a claim that the rig has passed qualification.
- Changing the required pattern or its identity/version, or modifying speed/method constraints, requires an explicit new protocol/method version and comparison-compatibility review.

## 6. References

- [REF-PATTERN-001](../reference/ref-pattern-001-pattern-catalog.md)
- [SPEC-CAPTURE-004](../specifications/capture/spec-capture-004-pursuit-validation.md)
- [ADR-012](adr-012-selective-capture-retention.md)
- [ADR-015 (superseding)](adr-015-official-testufo-webpage-for-v1-ghosting.md)
- [ADR-016 (replaces historical five-image quota)](adr-016-one-technically-valid-pursuit-image.md)
