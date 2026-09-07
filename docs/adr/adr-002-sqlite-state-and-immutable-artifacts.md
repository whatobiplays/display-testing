# SQLite State and Immutable Artifacts

**Document ID:** ADR-002  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

Sessions require transactional recovery and queries, while measurements, camera originals, logs, and reports require stable file identity.

## 2. Options Considered

### 2.1 Database only

Transactional but poor for large external evidence.

### 2.2 Folders only

Simple evidence access but weak state consistency and recovery.

### 2.3 SQLite plus artifacts

Uses each storage form for its strength.

## 3. Decision

Store structured state in SQLite and content-addressed evidence in the filesystem.

## 4. Rationale

Transactional metadata and immutable files provide auditability without forcing binaries into relational storage.

## 5. Consequences

### 5.1 Positive

- Durable recovery
- Efficient evidence handling
- Reproducible derived output

### 5.2 Negative

- Cross-store acceptance requires hash agreement
- Backup must include both stores

### 5.3 Follow-Up

- Implement atomic acceptance protocol
- Test migration and orphan recovery

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
