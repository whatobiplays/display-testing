# Capability Registry Specification

**Document ID:** SPEC-X-005  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-X-001, PHASE-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Represent observed platform capabilities, evidence sources, qualification, and compatibility without hard-coded device assumptions.

## 2. Responsibilities

- Stable capability IDs
- Value/source/confidence/time model
- Platform and backend qualification status
- Requirement evaluation

## 3. Non-Responsibilities

- Assuming support from model name
- Converting an unavailable capability into success

## 4. Platform Applicability

All clients and host adapters.

## 5. Public Interfaces

- `CapabilitySnapshot::evaluate(CapabilityRequirement) -> CapabilityDecision`
- `CapabilityFact { id, value, source, confidence, observed_at, qualifier }`

## 6. Data and State Model

- Decision: satisfied/unsatisfied/unknown/blocked
- Qualifier: software-conformant, physically-qualified, qualitative-only, unqualified

## 7. Workflows and State Transitions

- Probe, normalize facts, hash snapshot, evaluate protocol/test requirements, record changes

## 8. Persistence

Snapshots immutable per observation and linked to session/block.

## 9. Concurrency and Cancellation

One coherent snapshot generation per client; consumers use immutable copies.

## 10. Failure and Recovery

- Conflicting sources produce unknown with evidence
- Stale snapshot requires refresh

## 11. Events and Observability

- Capability observed/changed/requirement blocked

## 12. Security and Privacy

Redact identifiers not needed for capability interpretation.

## 13. Performance Requirements

- Evaluation constant or linear in bounded requirement count

## 14. Testing Requirements

- Conflicting-source, stale, qualification, and requirement matrix tests

## 15. Out of Scope

- Hardware inventory service

## 16. References

- [SPEC-X-001](spec-x-001-versioning-and-compatibility.md)
