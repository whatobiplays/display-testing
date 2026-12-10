# Display Testing Documentation

This directory is the canonical engineering knowledge base for the Display Testing automation toolchain.

## 1. Start Here

1. [Architecture Overview](architecture/architecture-overview.md) — system boundaries, components, and invariants.
2. [Documentation Architecture](architecture/documentation-architecture.md) — authority, identifiers, statuses, and change rules.
3. [Approved Umbrella Design](superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md) — accepted product and delivery design.
4. [Delivery Documents](phases/README.md) — capability sequencing and physical qualification boundaries.
5. [Specifications](specifications/README.md) — subsystem behavior and interfaces.
6. [Implementation](implementation/README.md) — independently testable increments.
7. [References](reference/README.md) — canonical measurement, pattern, equipment, output, threshold, and HDR definitions.
8. [Domain Glossary](../GLOSSARY.md) — canonical evaluation, evidence, and control terms.
9. [Implementation Plans](superpowers/plans/) — executable, test-first repository plans.

## 2. Documentation Layers

| Layer | Purpose | Typical reader |
|---|---|---|
| Architecture | System boundaries and invariants | Everyone |
| Reference | Canonical definitions and registries | Everyone |
| Delivery document | User-visible capability, sequence, and exit evidence | Daniel, planning agents |
| Specification | Subsystem behavior and interfaces | Implementers, reviewers |
| Implementation slice | One independently testable increment | Codex, reviewers |
| Task | One bounded repository change | Codex |
| ADR | Durable decision and rationale | Future maintainers |
| Convention | Repeatable engineering rule | All contributors |

## 3. Source-of-Truth Rule

Chat history is not the durable specification. Material decisions must be recorded in governed repository documents before implementation depends on them.

Lower-level documents may refine higher-level documents but may not contradict them. `Ready for Implementation` means the contract is mature; it does not authorize unrelated future work. Executable scope is the intersection of the active delivery document, approved plan or implementation slice, explicit task authority, and governing architecture/specifications.

Physical qualification is tracked separately from compilation and automated tests. A deliverable requiring real hardware cannot become `Complete` solely because CI is green.
