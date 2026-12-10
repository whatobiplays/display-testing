# Verification and Physical Evidence

**Document ID:** CONV-TEST-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, ARCH-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the repeatable engineering rules for verification and physical evidence.

## 2. Required Rules

- Write the failing test before implementation
- Use deterministic clocks and fixture data
- Fault-inject interruption, duplication, reordering, and corruption
- Report PASS, FAIL, NOT RUN, and BLOCKED explicitly
- Keep physical-device evidence separate from platform-neutral verification
- Retain hashes and environment metadata for accepted qualification

## 3. Prohibited Patterns

- Tests that depend on wall-clock sleeps
- Golden files without generator/version provenance
- Claiming hardware support from compilation alone
- Silently skipping unavailable physical checks

## 4. Enforcement

- CI runs unit, integration, contract, migration, lint, and build checks
- Qualification manifests are validated before Complete

## 5. Exceptions

None.

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [ARCH-002](../architecture/documentation-architecture.md)
