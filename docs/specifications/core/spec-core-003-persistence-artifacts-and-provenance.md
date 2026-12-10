# Persistence, Artifacts, and Provenance Specification

**Document ID:** SPEC-CORE-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-12-01  
**Depends On:** ARCH-001, ADR-002, ADR-012, SPEC-X-001, PHASE-000  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define transactional SQLite state, append-only evidence, content addressing, migrations, and reproducible provenance.

## 2. Responsibilities

- Own SQLite schema and migrations
- Own artifact-root layout and safe path construction
- Hash immutable artifact blob bytes with BLAKE3 and keep their identity distinct from session-scoped evidence records
- Expose evidence acceptance only after durable artifact bytes and committed SQLite evidence records agree; reconcile cross-store crash windows
- Track transformations from accepted inputs to derived outputs
- Retain required accepted original evidence while supporting audited deletion of technically rejected, unreferenced camera candidates; never erase attempt history

## 3. Non-Responsibilities

- Interpreting color measurements
- Selecting camera captures
- Uploading artifacts
- Editing source evidence

## 4. Platform Applicability

Shared host-side storage. Clients retain temporary logs until host acknowledgement but are not canonical repositories.

## 5. Public Interfaces

- `SessionStore::transaction<T>(fn) -> Result<T, StoreError>`
- `Store::open(StoreConfig) -> Result<OwnedStore, StoreOpenError>` **must acquire and retain canonical database-identity and artifact-root OS locks before SQLite opens or migrates**. Every production migration/recovery-capable store opener must use this guard; never expose an unguarded public `open` path. The guard is owned by the store and retained by its host runtime.
- `ArtifactRepository::stage(ArtifactSource) -> Result<StagedArtifact, ArtifactError>`
- `ArtifactRepository::accept(StagedArtifact, EvidenceLink) -> Result<ArtifactRecord, ArtifactError>`
- `ArtifactRepository::verify(ArtifactId) -> Result<Verification, ArtifactError>`
- `ArtifactId = blake3:<64 lowercase hex>` identifies blob bytes only; each session-scoped `EvidenceLink` has a separate identity and provenance

## 6. Data and State Model

- Tables: `schema_migration, protocol, device, session, mode_run, block, command_receipt, capability_snapshot, artifact, evidence_link, finding, override_record, domain_event`
- Evidence roles: `source, accepted, derived, audit`. Roles and acceptance outcomes belong to contextual evidence records, not to the identity of a byte blob; `artifact` stores content hash, size, and storage locator, while `evidence_link` binds the bytes to a session/mode/block/attempt, role, validation, and acceptance context.
- Derived records store generator ID/version, ordered input hashes, parameter hash, and output hash
- Pursuit representative selection (ADR-017) is a derived/audit evidence record: preserve its stable selector ID/version, capture-group identity, frozen ordered candidate IDs/content hashes, original exposure-order corroboration, individual technical-validity results and validator versions, selected `CaptureId`, and selection-input hash. Keep immutable accepted source blobs for **all** technically valid candidates considered, including nonchosen originals. No new Foundation storage table is implied.
- External pursuit presentation is a durable host-owned session/block audit: link hash-identified photos/screenshots/observations to official TestUFO origin/URL, method revision, operator authorization, active browser package/version, known/unknown site version, configuration, on-screen FPS/Hz/scale/warnings, native render lease release, and browser-stop/reconciliation evidence. These facts fit audit-domain events and contextual evidence links; no new Foundation persistence table or fabricated remote-page source-code hash is required.
- Each rejected capture attempt retains identity, observed validation measurements, validator/threshold versions, original hash if available, rejection code/reason, review decision, and durable `DiscardedBytes` or `RetainedBytes` disposition; a rejected record does not assert its original bytes are still available
- `InterruptionContext` is persistently associated with a paused session and preserves the original pre-pause state, exact mode-run/block/attempt, evidence completeness/checkpoint and outstanding validation, reconfiguration, retake, or external-action reconciliation. Recovery never destroys the old attempt or silently marks it accepted; an incomplete interrupted physical attempt receives a separate durable `Interrupted` disposition before a replacement can be authorized.

## 7. Workflows and State Transitions

- Write external bytes to a unique staging file, flush, hash, create destination directories, atomically rename, then commit the database record
- On open, **acquire both exclusive canonical database/artifact-root OS guards first**, apply/verify migrations while holding them, and **then** reconcile staging leftovers and database/file disagreements. A contending second process may not open, migrate, or recover the live store
- Derived regeneration creates a new artifact record; it never overwrites a prior hash
- Accepted source originals and every valid candidate needed to reproduce an accepted representative or finding remain immutable. Rejected candidate bytes may be removed only after a durable final rejection/disposition and after confirming no accepted, pending-review, shared-session, or golden-fixture references; record verified deletion without rewriting the rejected attempt history

## 8. Persistence

Canonical evidence identity separates global `blobs/<prefix>/<content-hash>` byte storage from session-scoped manifests/evidence links under `sessions/<session-id>/{session.json,source,accepted,derived,audit}`. Session directories contain provenance and links, not independently authoritative duplicates of shared content. Temporary unaccepted captures remain in managed staging until validated or dispositioned; only accepted-source dependencies require permanent blob retention. SQLite uses foreign keys, WAL mode, busy timeout, and explicit migrations. Paths in the database are relative to the configured artifact root.

## 9. Concurrency and Cancellation

One writer transaction at a time under the exclusively owned store. A second process cannot enter `Store::open` for either the same canonical database or same artifact root while the first owner lives. Resolve aliases safely, acquire both guards in a deterministic order, reject `LabAlreadyOpen` without database mutation, and release any partially acquired locks. The OS releases ownership on process crash; never auto-break a live lock using PID/mtime, or treat a leftover pathname as a live lock. Readers use snapshots. Artifact destination is hash-derived, so identical content is idempotent. Cancellation before rename removes staging; cancellation after rename completes or records recovery.

## 10. Failure and Recovery

- Hash mismatch blocks open or publish for the affected artifact
- Missing accepted bytes marks the session integrity-blocked; a deliberately discarded rejected source is tracked as `DiscardedBytes` instead of a missing-accepted-artifact fault
- Conflicting intrinsic blob metadata for an existing hash is quarantined; differing session-scoped evidence context does not imply a blob conflict
- Unsupported schema version fails closed without downgrade

## 11. Events and Observability

- `ArtifactStaged`, `ArtifactAccepted`, `ArtifactVerified`, `ArtifactIntegrityFailed`, `MigrationApplied`, `ExternalPresentationEvidenceRecorded`, `ExternalPresentationStopVerified`
- Audit events exclude secret values and absolute paths from shareable exports

## 12. Security and Privacy

Reject traversal, absolute stored paths, symlink escapes, device names, and secret-bearing filenames. Local artifacts inherit restrictive user permissions where supported.

## 13. Performance Requirements

- Hash streaming uses bounded memory
- Opening 10,000 artifact records remains under 2 seconds on the reference host
- Queries used by the operator UI are indexed and remain under 100 ms for 1,000 sessions

## 14. Testing Requirements

- Migration tests from every supported schema
- Two-real-process tests for same canonical database and artifact root (and each resource shared separately), path alias resolution, concurrent first-open race, `LabAlreadyOpen` before any migration/recovery, release on clean exit/crash, and lock-file pathname remaining without live OS ownership
- Crash tests around stage/rename/commit boundaries and persisted interruption context: complete source evidence can be revalidated after restart; an incomplete attempt retains interrupted/disposition audit and predecessor link; an outstanding retake/reconfiguration cannot vanish
- Path traversal and symlink tests
- Hash conflict and missing-byte tests
- Derived reproducibility test, including ADR-017 candidate order/selection determinism under changed file arrival order, immutable frozen result, source retention of nonchosen valid captures and separately versioned late-source/revalidation results
- Crash, deduplication, referential-integrity, source-directory-protection, and accepted-evidence protection tests for rejected-capture byte disposal; rejection audit remains queryable after deletion

## 15. Out of Scope

- Cloud backup
- Cross-machine synchronization
- Binary blobs inside SQLite

## 16. References

- [ADR-002](../../adr/adr-002-sqlite-state-and-immutable-artifacts.md)
- [CONV-DATA-001](../../conventions/conv-data-001-evidence-and-derived-data.md)
