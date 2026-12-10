# SLICE-P00-004 — Simulator and Workflow Skeleton

**Document ID:** SLICE-P00-004  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** PHASE-000, SPEC-CORE-001, SPEC-CORE-002, SPEC-CORE-004  
**Supersedes:** None  
**Superseded By:** None

## 1. Outcome

A deterministic simulator exercises session creation, state transitions, a fake device, a fake measurement engine, pause, restart, reconfirmation, resume, and completion.

## 2. Parent Delivery

PHASE-000

## 3. Required Specifications and References

- SPEC-CORE-001
- SPEC-CORE-002
- SPEC-CORE-004
- SPEC-X-002

## 4. In Scope

- Session state machine
- Deterministic clock and IDs
- Fake client and measurement engine
- CLI scenario runner
- Durable event/projection integration

## 5. Platform Applicability

Host-side shared Rust; no physical platform dependency.

## 6. Out of Scope

- Real ColourSpace or Android traffic
- Metric calculations
- Operator production UI

## 7. Vertical Behavior

The CLI opens a temporary lab, runs a named deterministic scenario, intentionally interrupts at a checkpoint, reopens the database, requires reconfirmation, resumes, and prints a stable JSON summary.

## 8. Interfaces Consumed

- Protocol/store crates and injected boundary traits

## 9. Interfaces Produced

- `display-testing-core`
- `display-testing-simulator`
- `display-testing-lab-cli`

## 10. Persistence and Migration Impact

Uses the real store and artifact repository with temporary roots in tests.

## 11. Failure, Cancellation, and Recovery

- Illegal transition, duplicate/conflicting command, lost lease, fake engine failure, and injected crash are testable

## 12. Acceptance Criteria

- [ ] Every legal/illegal transition is table-tested
- [ ] Scenario output is deterministic
- [ ] Restart never silently resumes physical work
- [ ] Duplicate commands are idempotent
- [ ] Injected failures create explicit paused/retake/failed outcomes

## 13. Verification

- `cargo test -p display-testing-core`
- `cargo test -p display-testing-simulator`
- `cargo run -p display-testing-lab-cli -- simulate foundation-recovery`

## 14. Task Decomposition

1. Implement state machine
2. Implement boundary traits and fakes
3. Implement scenario CLI

## 15. Completion Evidence

- Golden scenario JSON
- Transition coverage table
