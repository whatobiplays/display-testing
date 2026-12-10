# ColourSpace Client Adapter Specification

**Document ID:** SPEC-CLIENT-004  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** SPEC-CLIENT-001, SPEC-CLIENT-002, SPEC-CORE-004, ADR-011, PHASE-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Translate documented ColourSpace network commands into the canonical render lease and exact renderer without creating a second rendering implementation.

## 2. Responsibilities

- Listen only through the selected local/tunneled transport
- Translate documented patch-generator fields into canonical RenderRequest; this is independent of measurement-start automation and result ingestion
- Require a MeasurementEngine-owned lease
- Acknowledge presentation with correlation evidence
- Record raw and normalized commands

## 3. Non-Responsibilities

- Inventing undocumented Light Illusion behavior
- Starting ColourSpace measurements
- Bypassing renderer validation
- Supporting HDR in SDR adapter

## 4. Platform Applicability

First implemented on Android. The adapter contract is shared for later Windows/Linux clients.

## 5. Public Interfaces

- `ColourSpaceClientAdapter::start(AdapterConfig, LeaseId) -> Result<AdapterHandle, AdapterError>`
- `ColourSpaceClientAdapter::stop(AdapterHandle) -> Result<AdapterSummary, AdapterError>`
- `AdapterConfig { documented_protocol_version, bind_mode, bounds, stabilization_policy }`

## 6. Data and State Model

- Raw command artifact, normalized command, render sequence, presentation receipt, and adapter response form one correlation record
- Integration version identifies the exact owner-supplied protocol source used

## 7. Workflows and State Transitions

- Host transfers lease to MeasurementEngine, starts adapter, ColourSpace sends documented command, adapter validates/translates/presents/responds, host correlates logs, then transfers lease back
- Any unknown field or behavior fails closed and preserves raw evidence

## 8. Persistence

Raw traffic is retained only when it contains no secrets or is safely redacted. Normalized command and presentation logs are canonical source evidence.

## 9. Concurrency and Cancellation

Commands serialize by ColourSpace order. A second connection is rejected while a lease is active.

## 10. Failure and Recovery

- Missing or unverified customer documentation blocks production network-adapter implementation, not separately qualified import or simulation paths
- Unknown command rejects without display mutation
- Transport loss blanks safely and invalidates the block
- Response-before-presentation is prohibited

## 11. Events and Observability

- `ColourSpaceConnectionAccepted`, `CommandNormalized`, `CommandRejected`, `PresentationCorrelated`, `AdapterStopped`

## 12. Security and Privacy

Bind through ADB tunnel when possible. LAN mode is opt-in and authenticated by the enclosing paired session. Never expose a public listener.

## 13. Performance Requirements

- Adapter overhead adds less than one refresh interval before render queueing
- No unbounded capture of network traffic

## 14. Testing Requirements

- Owner-supplied protocol fixtures
- Unknown/oversized/malformed command tests
- Lease-ownership tests
- End-to-end ColourSpace physical qualification

## 15. Out of Scope

- ColourSpace UI automation
- Direct probe control
- HDR protocol behavior

## 16. References

- [ADR-011](../../adr/adr-011-dynamic-colourspace-operator-gates.md)
- [SPEC-CORE-004](../core/spec-core-004-measurement-engine-adapter.md)
