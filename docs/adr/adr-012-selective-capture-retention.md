# Selective Capture Retention with Durable Rejection Audit

**Document ID:** ADR-012  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** ARCH-001, ADR-002, ADR-009, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

A pursuit run can produce multiple high-resolution RAW camera files, and technical validation may reject many attempts. Keeping every unsuccessful image indefinitely imposes significant archival costs without supporting the final analysis. Conversely, discarding valid images used to choose a representative would undermine reproducibility, and a panel exhibiting bad ghosting must not be confused with an invalid capture.

## 2. Options Considered

1. Preserve every capture indefinitely: strongest ability to re-examine rejects, but unbounded storage cost.
2. Preserve only the published representative: smallest archive, but cannot reproduce which valid capture was selected.
3. Preserve originals supporting accepted analysis plus compact immutable audit of rejected attempts: bounded retained image volume while preserving the decision trail.

## 3. Decision

Preserve unchanged original measurements and technically valid captures used to compute or select accepted findings, including all valid candidates used for representative selection. Retain rejected attempt identity, content hash (if computed), validator/profile versions, rejection metrics and reasons, operator decision, time, and explicit disposition as small durable audit records. After a rejection is finalized, allow deletion of the invalid capture bytes from the managed temporary/staging store; do not retain large rejected originals or overlays by default. A technically valid image showing poor panel performance remains eligible for analysis and retention.

## 4. Rationale

The accepted evidence must remain reproducible without turning unsuccessful camera trials into a high-cost permanent archive. Recording failed attempts prevents selective reporting or hidden retakes without requiring their large source files. Deletion is irreversible, so any audit must plainly record that the rejected bytes are unavailable for revalidation.

## 5. Consequences

- Byte retention is based on whether a capture contributed to accepted analysis, not whether the panel looked good or the published representative was flattering.
- A rejection disposition is durable before managed bytes are pruned. The original camera card or user-selected source directory is never automatically deleted.
- Shared content blobs, accepted evidence, source files under active review, and qualification golden fixtures are never pruned because one attempt rejected them.
- Crash recovery reconciles pending dispositions and deletion; retention is not reported complete until it is verified.
- A deleted rejection is auditable by its metadata but cannot be rerun through image validation; reports expose rejected counts and reasons.

## 6. References

- [ADR-002](adr-002-sqlite-state-and-immutable-artifacts.md)
- [SPEC-CORE-003](../specifications/core/spec-core-003-persistence-artifacts-and-provenance.md)
- [SPEC-CAPTURE-004](../specifications/capture/spec-capture-004-pursuit-validation.md)
