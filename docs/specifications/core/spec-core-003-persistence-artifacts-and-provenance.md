# Persistence, Artifacts, and Provenance Specification

**Document ID:** SPEC-CORE-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, ADR-002, SPEC-X-001, PHASE-000  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define transactional SQLite state, append-only evidence, content addressing, migrations, and reproducible provenance.

## 2. Responsibilities

- Own SQLite schema and migrations
- Own artifact-root layout and safe path construction
- Hash source and accepted artifacts with BLAKE3
- Atomically accept evidence across database and filesystem
- Track transformations from accepted inputs to derived outputs

## 3. Non-Responsibilities

- Interpreting color measurements
- Selecting camera captures
- Uploading artifacts
- Editing source evidence

## 4. Platform Applicability

Shared host-side storage. Clients retain temporary logs until host acknowledgement but are not canonical repositories.

## 5. Public Interfaces

- `SessionStore::transaction<T>(fn) -> Result<T, StoreError>`
- `ArtifactRepository::stage(ArtifactSource) -> Result<StagedArtifact, ArtifactError>`
- `ArtifactRepository::accept(StagedArtifact, EvidenceLink) -> Result<ArtifactRecord, ArtifactError>`
- `ArtifactRepository::verify(ArtifactId) -> Result<Verification, ArtifactError>`
- `ArtifactId = blake3:<64 lowercase hex>`

## 6. Data and State Model

- Tables: `schema_migration, protocol, device, session, block, command_receipt, capability_snapshot, artifact, evidence_link, finding, override_record, domain_event`
- Artifact classes: `source, accepted, derived, audit`
- Derived records store generator ID/version, ordered input hashes, parameter hash, and output hash

## 7. Workflows and State Transitions

- Write external bytes to a unique staging file, flush, hash, create destination directories, atomically rename, then commit the database record
- On open, detect staging leftovers and database/file disagreements
- Derived regeneration creates a new artifact record; it never overwrites a prior hash

## 8. Persistence

Canonical layout is `sessions/<session-id>/{session.json,source,accepted,derived,audit}`. SQLite uses foreign keys, WAL mode, busy timeout, and explicit migrations. Paths in the database are relative to the configured artifact root.

## 9. Concurrency and Cancellation

One writer transaction at a time; readers use snapshots. Artifact destination is hash-derived, so identical content is idempotent. Cancellation before rename removes staging; cancellation after rename completes or records recovery.

## 10. Failure and Recovery

- Hash mismatch blocks open or publish for the affected artifact
- Missing accepted bytes marks the session integrity-blocked
- Conflicting metadata for an existing hash is quarantined
- Unsupported schema version fails closed without downgrade

## 11. Events and Observability

- `ArtifactStaged`, `ArtifactAccepted`, `ArtifactVerified`, `ArtifactIntegrityFailed`, `MigrationApplied`
- Audit events exclude secret values and absolute paths from shareable exports

## 12. Security and Privacy

Reject traversal, absolute stored paths, symlink escapes, device names, and secret-bearing filenames. Local artifacts inherit restrictive user permissions where supported.

## 13. Performance Requirements

- Hash streaming uses bounded memory
- Opening 10,000 artifact records remains under 2 seconds on the reference host
- Queries used by the operator UI are indexed and remain under 100 ms for 1,000 sessions

## 14. Testing Requirements

- Migration tests from every supported schema
- Crash tests around stage/rename/commit boundaries
- Path traversal and symlink tests
- Hash conflict and missing-byte tests
- Derived reproducibility test

## 15. Out of Scope

- Cloud backup
- Cross-machine synchronization
- Binary blobs inside SQLite

## 16. References

- [ADR-002](../../adr/adr-002-sqlite-state-and-immutable-artifacts.md)
- [CONV-DATA-001](../../conventions/conv-data-001-evidence-and-derived-data.md)
