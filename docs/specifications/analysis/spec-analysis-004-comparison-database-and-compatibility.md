# Comparison Database and Compatibility Specification

**Document ID:** SPEC-ANALYSIS-004  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-ANALYSIS-001, SPEC-X-001, REF-THRESHOLD-001, PHASE-004  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Store comparable result projections and prevent invalid cross-device or cross-methodology comparisons.

## 2. Responsibilities

- Index session result projections
- Evaluate protocol/meter/correction/patch/calculation compatibility
- Maintain LCD and OLED anchor identities and remeasurement due dates
- Preserve historical methodology

## 3. Non-Responsibilities

- Mutating source sessions
- Ranking incompatible devices
- Automatically choosing anchors

## 4. Platform Applicability

Host-side shared comparison store.

## 5. Public Interfaces

- `ComparisonCatalog::index(PublishableSession)`
- `ComparisonCatalog::compare(SessionId, SessionId, MetricSet) -> ComparisonResult`
- `CompatibilityKey { protocol, meter_policy, correction, patch_set, analysis_profile }`

## 6. Data and State Model

- Compatibility outcome: `Compatible, CompatibleWithCaveats, Incompatible`
- Anchor remeasurement due every six months or after material method change

## 7. Workflows and State Transitions

- Index publishable projection, compare keys, expose eligible metrics and caveats, block invalid metrics

## 8. Persistence

Separate derived catalog rebuildable from canonical sessions.

## 9. Concurrency and Cancellation

Indexing is idempotent by session result hash.

## 10. Failure and Recovery

- Stale or missing source projection removes comparison eligibility
- Method mismatch is explicit

## 11. Events and Observability

- Session indexed, comparison allowed/blocked, anchor due

## 12. Security and Privacy

Catalog excludes private evidence paths from public exports.

## 13. Performance Requirements

- Common two-device comparison under 100 ms for 1,000 sessions

## 14. Testing Requirements

- Compatibility matrix
- Anchor due-date tests with injected clock
- Catalog rebuild equivalence

## 15. Out of Scope

- Online database
- Community benchmarks

## 16. References

- [SPEC-X-001](../cross-cutting/spec-x-001-versioning-and-compatibility.md)
