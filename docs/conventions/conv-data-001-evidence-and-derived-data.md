# Evidence and Derived Data

**Document ID:** CONV-DATA-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ADR-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the repeatable engineering rules for evidence and derived data.

## 2. Required Rules

- Content-address source and accepted evidence
- Make accepted evidence append-only
- Record every transformation version and input hash
- Regenerate derived outputs from accepted inputs
- Quarantine byte conflicts
- Redact secrets from shareable artifacts

## 3. Prohibited Patterns

- Editing raw measurements or camera originals
- Overwriting rejected evidence
- Manual chart values
- Embedding credentials in manifests or reports

## 4. Enforcement

- Artifact acceptance tests
- Hash verification on open and publish
- Reproduction tests for derived outputs

## 5. Exceptions

None.

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [ARCH-002](../architecture/documentation-architecture.md)
