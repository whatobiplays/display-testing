# Versioning and Compatibility Specification

**Document ID:** SPEC-X-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, PHASE-000  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define version identity and compatibility for protocols, persistence, test definitions, equipment profiles, transformations, and outputs.

## 2. Responsibilities

- Define semantic compatibility rules
- Reject unsupported major versions
- Preserve immutable used definitions
- Produce compatibility keys
- Specify migration support windows

## 3. Non-Responsibilities

- Choosing product release cadence
- Silently converting evidence

## 4. Platform Applicability

All host, client, storage, capture, analysis, and publishing components.

## 5. Public Interfaces

- `Version { major, minor, patch }`
- `Compatibility::evaluate(ComponentVersion, ComponentVersion)`
- `DefinitionId { stable_id, version, content_hash }`

## 6. Data and State Model

- Major breaks interpretation; minor adds backward-compatible capability; patch fixes behavior without changing meaning
- Used definitions are immutable and content hashed

## 7. Workflows and State Transitions

- Negotiate highest mutually supported protocol minor under equal major
- Record exact versions at evidence creation
- Re-analysis preserves original inputs and creates new outputs

## 8. Persistence

Every durable and wire format includes schema/protocol version. Migrations are forward-only.

## 9. Concurrency and Cancellation

Version registry is immutable during a session.

## 10. Failure and Recovery

- Unknown major blocks
- Hash/version disagreement is integrity failure

## 11. Events and Observability

- Compatibility accepted/rejected and migration applied

## 12. Security and Privacy

Downgrade negotiation cannot bypass required security capability.

## 13. Performance Requirements

- Compatibility checks are constant time

## 14. Testing Requirements

- Version matrix
- Downgrade rejection
- Immutable definition test

## 15. Out of Scope

- Automatic remote updates

## 16. References

- [ARCH-002](../../architecture/documentation-architecture.md)
