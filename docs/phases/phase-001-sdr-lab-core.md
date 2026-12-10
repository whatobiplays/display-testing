# PHASE-001 — SDR Lab Core

**Document ID:** PHASE-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** PHASE-000  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Deliver the durable Windows-host workflow, protocol-driven SDR definitions, measurement adapter boundary, validation engine, and operator gates.

## 2. User-Visible Outcome

An operator can execute and recover a complete simulated SDR session, import deterministic measurement fixtures, validate blocks, create independently authorized retakes without an artificial lifetime attempt limit, and determine publishability.

## 3. Dependencies

PHASE-000 must provide its documented capability. ARCH-001, ARCH-002, and DESIGN-001 remain controlling.

## 4. In Scope

- Durable session orchestration
- Immutable versioned test definitions
- ColourSpace configuration and import boundary
- Preflight contracts
- Drift, retake, override, and publishability validation
- Windows operator workflow
- Injected-failure qualification

## 5. Platform Applicability

- **Shared:** Rust domain contracts, evidence rules, compatibility, and validation unless narrowed below.
- **Windows host:** Required as the operator and measurement host.
- **Android:** Contract/simulator only; physical integration follows in PHASE-002.
- **Linux x86-64 and ARM64:** Future client compatibility is preserved; no device implementation is authorized.

## 6. Out of Scope

- Real Android presentation
- Undocumented ColourSpace network behavior
- Physical handheld qualification
- Publishing calculations beyond validation summaries

## 7. Required Specifications

- SPEC-CORE-001 through SPEC-CORE-004
- SPEC-CLIENT-001
- SPEC-X-001 through SPEC-X-003
- REF-MEAS-001

## 8. Ordered Implementation Slices

1. **SLICE-P01-001** — Durable session orchestration
2. **SLICE-P01-002** — Protocol-driven test definitions
3. **SLICE-P01-003** — Measurement-engine boundary
4. **SLICE-P01-004** — Device gateway and preflight
5. **SLICE-P01-005** — Validation engine
6. **SLICE-P01-006** — Windows operator workflow
7. **SLICE-P01-007** — Core simulator qualification

## 9. Failure, Cancellation, and Recovery

Work must fail closed on uncertain ownership, evidence, or physical state. Cancellation retains evidence, releases leases, and restores controlled state where applicable. Restart reconstructs durable state but requires operator confirmation before resuming physical actions.

## 10. Security and Privacy

Private-lab operation only. Secrets are redacted, control is authenticated and session scoped, and no cloud upload, analytics, or public listener is introduced.

## 11. Test Strategy

Use test-first unit, contract, migration, fault-injection, deterministic snapshot, and platform build verification. Physical-device and equipment evidence is a separate gate wherever required.

## 12. Exit Criteria

- [ ] All required session transitions and illegal-transition tests pass, including `AcceptBlock -> Ready`, context-sensitive `Paused -> Reconfirm` preserving unfinished validation/retake/reconfiguration, conditional `RequestReconfiguration`, verified `MarkReady`, and independent restoration status
- [ ] Serial global lab-job execution and exclusive cross-process lab/store ownership are enforced without blocking safety/cancellation; a second GUI/CLI process cannot run migrations or recovery while the first owns the lab. Safely deferred restoration allows a different device only with resource-release evidence and explicit operator acknowledgment
- [ ] Each independent ColourSpace measurement-run start requires an explicit, durable operator gate; variable preset counts and retakes/restarts are covered
- [ ] Imports are idempotent by content and conflicts quarantine
- [ ] Smallest-block retake behavior passes injected failures; physical retakes are operator-authorized, not automatically launched, and have no arbitrary lifetime cap
- [ ] Publishability refuses missing or incompatible evidence
- [ ] Physical Android and ColourSpace qualification remains explicitly not run

## 13. Readiness

- [x] Outcome, dependencies, scope, exclusions, platform applicability, interfaces, persistence impact, failure behavior, security, tests, ordered increments, and measurable exit criteria are defined.
- [x] No blocking architecture decision remains.
- [x] Daniel accepted the capability and scope.

## 14. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
- [Specifications](../specifications/README.md)
