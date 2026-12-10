# SLICE-P01-003 — Measurement-Engine Boundary

**Document ID:** SLICE-P01-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** PHASE-001, SPEC-CORE-004, ADR-011  
**Supersedes:** None  
**Superseded By:** None

## 1. Outcome

The host prepares ColourSpace-compatible block packages, requires explicit starts, imports watched files, and correlates deterministic fixtures without UI automation.

## 2. Parent Delivery

PHASE-001

## 3. Required Specifications and References

- SPEC-CORE-004
- ADR-011

## 4. In Scope

- Adapter trait
- DPS package generation
- Watched inbox
- Fixture parser/test double
- One explicit operator authorization for each independently initiated measurement run, with variable count and separate pattern-control, measurement-start, and file-import capabilities

## 5. Platform Applicability

Windows host.

## 6. Out of Scope

- Undocumented network behavior
- Direct meter driver

## 7. Vertical Behavior

A prepared block moves through operator authorization, fake execution, import, correlation, and acceptance.

## 8. Interfaces Consumed

- Session blocks and definitions

## 9. Interfaces Produced

- Measurement adapter and ColourSpace fixture implementation

## 10. Persistence and Migration Impact

All packages/imports/correlation reports become artifacts.

## 11. Failure, Cancellation, and Recovery

- Malformed/missing/duplicate/conflicting imports quarantine

## 12. Acceptance Criteria

- [ ] Supported fixtures import idempotently
- [ ] Unknown formats fail closed
- [ ] No UI automation dependency
- [ ] No fixed four-gate assumption: each independent measurement start including authorized retakes/restarts requires exactly one durable operator authorization; pattern control, start and import capabilities remain separate

## 13. Verification

- `cargo test -p display-testing-core measurement_engine`

## 14. Task Decomposition

1. Implement adapter/test double
2. Implement package/import/correlation

## 15. Completion Evidence

- Fixture corpus and correlation logs
