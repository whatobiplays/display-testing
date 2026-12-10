# Governed Documents

**Document ID:** CONV-DOC-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the repeatable engineering rules for governed documents.

## 2. Required Rules

- Use required metadata and stable IDs
- Keep dependencies acyclic
- Use numbered sections
- Record rationale, rejected alternatives, failures, and invariants with decisions
- Separate automated and physical evidence
- Update controlling docs before dependent implementation

## 3. Prohibited Patterns

- Ready or Complete documents with unresolved authoring markers or template prompts
- Chat-only material decisions
- Lower-level scope expansion
- Representing not-run physical evidence as passing

## 4. Enforcement

- Documentation linter checks metadata, IDs, links, statuses, and placeholders
- Review verifies authority and scope

## 5. Exceptions

None.

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [ARCH-002](../architecture/documentation-architecture.md)
