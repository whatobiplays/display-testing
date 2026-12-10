# Deterministic Image Processing Specification

**Document ID:** SPEC-CAPTURE-005  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** SPEC-CAPTURE-003, SPEC-CAPTURE-004, CONV-DATA-001, PHASE-003  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define a reproducible, non-enhancing pipeline from camera originals to comparison and publication images.

## 2. Responsibilities

- Decode RAW with pinned settings
- Apply recorded white balance/exposure normalization policy
- Crop and scale consistently
- Export comparison-safe formats
- Record every transformation

## 3. Non-Responsibilities

- Sharpening, denoising, deblurring, generative reconstruction, selective cleanup, or aesthetic grading of the panel area

## 4. Platform Applicability

Host-side processing for pursuit, uniformity, angles, reflection, macro, and game-scene captures.

## 5. Public Interfaces

- `ImagePipeline::render(SourceArtifact, ProcessingRecipe) -> DerivedArtifact`
- `ProcessingRecipe { decoder, demosaic, white_balance, exposure, crop, scale, output }`

## 6. Data and State Model

- Recipes are immutable and hashable
- Comparison sets share one geometry and normalization policy

## 7. Workflows and State Transitions

- Verify source hash, decode, transform in fixed order, emit output, verify output hash, attach provenance

## 8. Persistence

Originals immutable; recipes and outputs are derived artifacts.

## 9. Concurrency and Cancellation

Only one image-processing job is active at a time, serialized with other lab work. Computation must use bounded memory and produce deterministic results.

## 10. Failure and Recovery

- Unsupported RAW or missing metadata blocks quantitative processing
- Output mismatch against expected hash is integrity failure

## 11. Events and Observability

- Processing queued/completed/failed

## 12. Security and Privacy

Bound decoded dimensions and sanitize metadata in public exports.

## 13. Performance Requirements

- Use streaming/tiled processing where supported; avoid retaining multiple 40 MP full buffers without need

## 14. Testing Requirements

- Golden pixel hashes for pinned fixtures
- Forbidden-operation configuration tests
- Comparison-set consistency tests

## 15. Out of Scope

- General photo editor
- Video color grading

## 16. References

- [CONV-DATA-001](../../conventions/conv-data-001-evidence-and-derived-data.md)
