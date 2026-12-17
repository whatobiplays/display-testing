# Serial Lab Execution

**Document ID:** ADR-010  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** ARCH-001, ADR-009, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

A single operator uses one meter, one controlled display, and one pursuit-camera rig. The previous contract permitted concurrent sessions and parallel analysis/report jobs even though v1 will not run several analyses simultaneously.

## 2. Options Considered

1. Concurrent sessions with per-device and per-equipment resource arbitration: flexible but adds scheduling, deadlock, and recovery state without an owner use case.
2. Serial physical measurement with background parallel analysis: smaller but still introduces independent job ordering and report interleavings.
3. One globally serialized lab job at a time: simplest deterministic operator model and reproducible recovery.

## 3. Decision

Permit only one active lab session and execute measurement, capture, analysis, and report-generation jobs serially in v1. Preserve durable histories and interrupted sessions without allowing simultaneous work. Asynchronous safety monitoring, lease expiry, cancellation, event ingestion, and UI responsiveness are independent of the job queue and must never wait behind a lab job. A device-specific blocked restoration may be explicitly deferred only with the safe-release and operator acknowledgement requirements of ADR-013; deferral does not allow a second active session.

## 4. Rationale

There is no planned multi-session or concurrent-analysis use case, so a global execution queue removes otherwise unnecessary scheduler complexity. This is an intentional v1 simplification, not a relaxation of safety or recovery obligations.

## 5. Consequences

- Reject or queue conflicting lab work with a typed reason; never allow overlapping mutation or physical ownership.
- Tests prove serial execution across sessions and job types, and independent response to safety/cancellation events.
- Parallel execution can be revisited only with an explicit concurrency architecture and qualification plan.
- An explicitly deferred previous device does not reserve the lab indefinitely once all shared resource ownership is verified released; see ADR-013.

## 6. References

- [SPEC-CORE-001](../specifications/core/spec-core-001-runtime-and-component-boundaries.md)
- [ADR-009](adr-009-one-session-multiple-picture-presets.md)
