# Evidence and Derived Data

**Document ID:** CONV-DATA-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** ADR-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the repeatable engineering rules for evidence and derived data.

## 2. Required Rules

- Content-address retained source and accepted evidence; hash rejected camera candidates before audited disposition when bytes are available
- Make accepted evidence append-only
- Record every transformation version and input hash
- Regenerate derived outputs from accepted inputs
- Quarantine byte conflicts
- Redact secrets from shareable artifacts

## 3. Prohibited Patterns

- Editing raw measurements or camera originals
- Editing or erasing rejected attempt history, provenance, or disposition records; only managed rejected original bytes may be discarded under ADR-012 after final decision and referential checks
- Manual chart values
- Embedding credentials in manifests or reports

## 4. Enforcement

- Artifact acceptance tests
- Retention and safe-disposition tests for shared blobs, accepted source originals, temporary candidates, and interrupted deletion
- Hash verification on open and publish
- Reproduction tests for derived outputs

## 5. Exceptions

None.

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [ARCH-002](../architecture/documentation-architecture.md)
