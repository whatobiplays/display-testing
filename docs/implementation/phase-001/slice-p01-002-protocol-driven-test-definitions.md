# SLICE-P01-002 — Protocol-Driven Test Definitions

**Document ID:** SLICE-P01-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** PHASE-001, REF-MEAS-001, REF-PATTERN-001, SPEC-X-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Outcome

Immutable versioned definitions describe the complete SDR block matrix without hard-coded workflow branches.

## 2. Parent Delivery

PHASE-001

## 3. Required Specifications and References

- REF-MEAS-001
- REF-PATTERN-001
- SPEC-X-001

## 4. In Scope

- Definition schema
- 59-patch set
- Preset-screening subset: matched-luminance D65 white/RGB primaries, arithmetic mean ΔE2000, uncertainty-aware tie favoring factory default; among nondefault tied winners clearly better than default, choose by session-recorded enumeration order without claiming one winner is more accurate
- Warm-up validity triggers (screen-off, power cycle, material refresh/HDR path change) and defined shorter stabilization for ordinary preset/brightness changes
- Brightness/contrast/uniformity/preflight blocks
- Content hashing and validation

## 5. Platform Applicability

Shared definitions.

## 6. Out of Scope

- HDR
- Renderer implementation

## 7. Vertical Behavior

Core loads a validated definition, snapshots it into a session, and derives required blocks/gates.

## 8. Interfaces Consumed

- Canonical measurement references

## 9. Interfaces Produced

- `TestProtocolDefinition` and loader

## 10. Persistence and Migration Impact

Used definitions are immutable protocol records.

## 11. Failure, Cancellation, and Recovery

- Unknown schema, duplicate IDs, invalid geometry, or bad dependency graph rejects

## 12. Acceptance Criteria

- [ ] Canonical SDR definition validates and hashes stably
- [ ] Preset screening deterministically chooses a clearly better preset; ties with default prefer default, ties between better-than-default nondefault presets prefer recorded device order with explicit equal-accuracy disclosure, and unmatched luminance never generates an unsupported ranking
- [ ] Warm-up validity restarts after material power/timing changes but not ordinary preset/brightness changes
- [ ] Mutation after use is rejected

## 13. Verification

- `cargo test -p display-testing-core test_definition`

## 14. Task Decomposition

1. Define schema and validator
2. Encode SDR definition and fixtures

## 15. Completion Evidence

- Canonical definition hash
