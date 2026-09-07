# SLICE-P00-001 — Documentation Authority

**Document ID:** SLICE-P00-001  
**Status:** In Progress  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** PHASE-000, ARCH-002, CONV-DOC-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Outcome

The repository has an Argus-style governed documentation hierarchy, product contract, validated metadata, links, IDs, and placeholder rules.

## 2. Parent Delivery

PHASE-000

## 3. Required Specifications and References

- ARCH-001 and ARCH-002
- CONV-DOC-001
- DESIGN-001

## 4. In Scope

- Documentation index and directory hierarchy
- Product contract
- Architecture, delivery, specification, reference, ADR, convention, implementation, task, and plan documents
- Automated documentation validator

## 5. Platform Applicability

Shared repository behavior; no platform runtime.

## 6. Out of Scope

- Product code
- Physical qualification

## 7. Vertical Behavior

Contributors navigate from architecture to active delivery and plan. CI rejects invalid governed metadata, duplicate IDs, broken relative links, and unresolved prompts outside templates.

## 8. Interfaces Consumed

- Governed Markdown and product-contract JSON

## 9. Interfaces Produced

- `doclint` command and CI result
- Canonical document index

## 10. Persistence and Migration Impact

Version-controlled files only.

## 11. Failure, Cancellation, and Recovery

- Validation failure exits nonzero and identifies exact file/rule
- Templates may contain prompts; Ready/Complete governed documents may not

## 12. Acceptance Criteria

- [ ] Every registered governed file has valid metadata and unique ID
- [ ] All relative links resolve
- [ ] No Ready/Complete document has unresolved placeholders
- [ ] Product contract parses and canonical paths exist

## 13. Verification

- `cargo test -p display-testing-doclint`
- `cargo run -p display-testing-doclint -- docs`

## 14. Task Decomposition

1. Bootstrap workspace and implement documentation validator
2. Run validator and correct documentation defects

## 15. Completion Evidence

- Validator test output
- Clean validator run over repository docs
