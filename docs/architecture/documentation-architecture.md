# Display Testing Documentation Architecture

**Document ID:** ARCH-002  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

This document defines how engineering knowledge is organized, identified, reviewed, referenced, and converted into implementation work. The repository—not chat history—is the durable source of truth.

## 2. Authority Order

`Architecture → Reference → Delivery document → Subsystem specification → Implementation slice → Task or executable plan`

ADRs and conventions support every level. A lower-level document may refine but not contradict a higher-level document.

## 3. Document Types and IDs

| Type | Question answered | Identifier |
|---|---|---|
| Architecture | What is the system and what governs it? | `ARCH-NNN` |
| Reference | What vocabulary, registry, or formula is canonical? | `REF-<AREA>-NNN` |
| Delivery document | What user-visible capability and evidence are delivered? | `PHASE-NNN` |
| Subsystem specification | How must one subsystem behave? | `SPEC-<AREA>-NNN` |
| Implementation slice | What independently testable increment advances delivery? | `SLICE-P<delivery>-NNN` |
| Task | What exact bounded repository change is authorized? | `TASK-P<delivery>-NNN` |
| ADR | Why was a durable choice made? | `ADR-NNN` |
| Convention | What repeatable rule applies? | `CONV-<AREA>-NNN` |

Delivery identifiers retain `PHASE` for consistency with the documentation model; delivery terminology must not appear in runtime APIs, types, database tables, messages, file formats, or artifact paths.

## 4. Status Lifecycle

Allowed statuses are `Draft`, `Ready for Implementation`, `In Progress`, `Complete`, and `Deprecated`.

- `Draft`: unresolved or not yet accepted; no implementation authority.
- `Ready for Implementation`: scope accepted, blocking decisions resolved, dependencies sequenced.
- `In Progress`: repository implementation has begun.
- `Complete`: automated and required physical exit evidence pass.
- `Deprecated`: no longer authoritative and replacement is identified where applicable.

## 5. Required Metadata

Every governed document declares Document ID, Status, Owner, Last Updated, Depends On, Supersedes, and Superseded By. Use `None` instead of omitting a field.

## 6. Dependency Direction

Dependencies point only to prerequisites and remain acyclic. Delivery documents list refining specifications under required specifications, not in `Depends On`. Architecture does not depend on implementation documents. Ready future specifications constrain compatibility but do not expand current implementation authority.

## 7. Change Rules

1. Material system changes update ARCH-001 and add or supersede an ADR when rationale matters.
2. Specification defects are corrected before or with dependent implementation.
3. Stable IDs are never reused.
4. Superseded documents remain in history.
5. Duplicated definitions move to the highest appropriate reference or specification.
6. Human, automated, emulator, and physical-device evidence are reported separately.
7. A document may be `Complete` only when its own measurable criteria pass; green CI cannot substitute for required hardware evidence.

## 8. Quality Gate

Before `Ready for Implementation` or `Complete`:

1. Search for unresolved authoring markers, template prompts, and inconsistent terminology.
2. Verify links, IDs, and acyclic dependencies.
3. Confirm scope fits the document type.
4. Confirm public interfaces, persistence, failure behavior, security, tests, and platform applicability are explicit.
5. Confirm exit criteria are measurable.
6. Confirm Daniel accepted the scope.

## 9. Active-Scope Rule

Implementation authority is the intersection of the active delivery document, active implementation slice or approved plan, explicit task authorization, and governing architecture/specifications/references/conventions. Ready documents for later work are compatibility constraints, not permission to add speculative code.
