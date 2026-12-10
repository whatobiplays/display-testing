# Editorial Evidence and Game Scene Registry Specification

**Document ID:** SPEC-ANALYSIS-005  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-ANALYSIS-003, REF-PATTERN-001, PHASE-004  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Connect quantitative facts, repeatable game scenes, visible consequences, and editorial judgments without conflating them.

## 2. Responsibilities

- Maintain canonical PC and retro scene definitions
- Record game/emulator/configuration/save/camera facts
- Generate measured facts from metrics
- Allow Daniel to author visible consequences and judgments
- Link every claim to evidence

## 3. Non-Responsibilities

- Automating subjective conclusions
- Treating gameplay as measurement evidence
- Redistributing copyrighted game assets

## 4. Platform Applicability

Host-side editorial workflow; scene execution is platform-adapted.

## 5. Public Interfaces

- `SceneRegistry::resolve(SceneId, Version)`
- `EditorialLedger::add_observation(VisibleObservation)`
- `EditorialLedger::add_judgment(EditorialJudgment)`
- `Claim { kind, text, evidence_links, author, status }`

## 6. Data and State Model

- Claim kinds: `MeasuredFact, VisibleConsequence, EditorialJudgment`
- Canonical scenes include Ori, Persona 5 Royal, Sonic X Shadow Generations, 240p Test Suite, Sonic Advance 2, and Super Metroid unpowered Wrecked Ship

## 7. Workflows and State Transitions

- Select versioned scene, capture configuration/evidence, attach automated facts, author observations/judgments, validate claim links

## 8. Persistence

Scene definitions version-controlled; claims and links durable; game content is never copied into repository fixtures.

## 9. Concurrency and Cancellation

Edits use optimistic revisions.

## 10. Failure and Recovery

- Missing scene configuration marks capture non-comparable
- Measured fact text cannot be manually edited apart from approved formatting

## 11. Events and Observability

- Scene selected, evidence attached, claim authored, claim invalidated

## 12. Security and Privacy

No game account credentials or save data enter public exports.

## 13. Performance Requirements

- Ledger validation under 1 second per session

## 14. Testing Requirements

- Claim-kind authority tests
- Scene completeness tests
- Super Metroid registry test
- Broken evidence-link tests

## 15. Out of Scope

- Game launcher
- Automated save-state distribution
- Copyrighted asset storage

## 16. References

- [REF-PATTERN-001](../../reference/ref-pattern-001-pattern-catalog.md)
