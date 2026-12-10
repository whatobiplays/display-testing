# SLICE-P00-003 — Protocol and Persistence Foundation

**Document ID:** SLICE-P00-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** PHASE-000, SPEC-CLIENT-001, SPEC-CORE-003, SPEC-X-001, SPEC-X-003  
**Supersedes:** None  
**Superseded By:** None

## 1. Outcome

Canonical IDs, versions, protocol envelopes, lease primitives, SQLite schema, artifact hashing, and migrations are usable without real devices.

## 2. Parent Delivery

PHASE-000

## 3. Required Specifications and References

- SPEC-CLIENT-001
- SPEC-CORE-003
- SPEC-X-001
- SPEC-X-003
- CONV-DATA-001

## 4. In Scope

- Typed IDs and versions
- Versioned JSON fixtures
- Pairing/authentication abstractions without production secret-store adapters
- Initial SQLite schema and migrations
- Artifact stage/accept/verify primitives

## 5. Platform Applicability

Shared Rust host code; protocol types compile for client targets.

## 6. Out of Scope

- Real transport
- Production Android Keystore
- Measurement calculations

## 7. Vertical Behavior

Tests create protocol messages, reject incompatible/replayed input, create a database, stage and accept artifacts by BLAKE3 hash, reopen, migrate, and detect corruption.

## 8. Interfaces Consumed

- Versioning, protocol, persistence, and security specs

## 9. Interfaces Produced

- `display-testing-protocol` crate
- `display-testing-store` crate
- Initial schema version

## 10. Persistence and Migration Impact

Creates only runtime entity names from DESIGN-001; no delivery terminology enters schema or artifact paths.

## 11. Failure, Cancellation, and Recovery

- Unsupported version, replay, traversal, hash mismatch, and migration error fail closed

## 12. Acceptance Criteria

- [ ] Canonical JSON fixtures round-trip
- [ ] Lease ordering/replay tests pass
- [ ] SQLite foreign keys and migrations pass
- [ ] Artifact acceptance and crash recovery pass
- [ ] Schema and paths contain no delivery-plan terms

## 13. Verification

- `cargo test -p display-testing-protocol`
- `cargo test -p display-testing-store`

## 14. Task Decomposition

1. Implement protocol value types and fixtures
2. Implement schema/migrations
3. Implement artifact repository and recovery

## 15. Completion Evidence

- Test logs
- Schema snapshot
- Canonical fixture hashes
