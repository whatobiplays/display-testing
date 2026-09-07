# SLICE-P01-002 — Protocol-Driven Test Definitions

**Document ID:** SLICE-P01-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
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
- [ ] Mutation after use is rejected

## 13. Verification

- `cargo test -p display-testing-core test_definition`

## 14. Task Decomposition

1. Define schema and validator
2. Encode SDR definition and fixtures

## 15. Completion Evidence

- Canonical definition hash
