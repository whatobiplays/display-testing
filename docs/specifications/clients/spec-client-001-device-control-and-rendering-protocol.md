# Device Control and Rendering Protocol Specification

**Document ID:** SPEC-CLIENT-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, ADR-003, SPEC-X-001, SPEC-X-003, PHASE-000  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define authenticated, versioned, transport-neutral host/client messages for capabilities, state evidence, render leases, exact presentation, telemetry, and safe blanking.

## 2. Responsibilities

- Define envelopes, negotiation, commands, acknowledgements, errors, and ordering
- Guarantee exclusive session-bound rendering
- Separate requested state from observed state
- Support ADB-forwarded/reversed and opt-in LAN transports
- Make stale, replayed, and unsupported messages explicit

## 3. Non-Responsibilities

- Choosing platform APIs
- Persisting canonical host state
- Measuring emitted light
- Providing a public network service

## 4. Platform Applicability

Shared across Android, Windows, and Linux clients. Transport and capability realization are platform-adapted.

## 5. Public Interfaces

- `Envelope { protocol, message_id, session_id?, correlation_id?, sent_at_monotonic_ns, body }`
- `Hello { client_id, supported_versions, nonce, capabilities_digest }` / `HelloAccepted { selected_version, challenge }`
- `AcquireRenderLease { block_id, owner, ttl_ms }`, `RenewRenderLease`, `TransferRenderLease`, `ReleaseRenderLease`
- `RenderPatch { lease_id, sequence, patch_id, rgb, bit_depth, geometry, expected_mode, stabilization_ms, expires_at_monotonic_ns }`
- `Presented { lease_id, sequence, patch_id, surface_format, active_mode, presentation_monotonic_ns, vsync_aligned }`
- `SafeBlank { lease_id?, reason }`

## 6. Data and State Model

- Protocol versions are semantic major/minor integers
- Lease owners are `LabCore` or `MeasurementEngine`
- Sequence numbers increase strictly within a lease
- Color values are integer channel codes plus explicit encoding/range; floating display values are forbidden on wire

## 7. Workflows and State Transitions

- Pair out of band, negotiate version, authenticate, exchange capabilities, acquire lease, render and acknowledge, safely blank, release
- A transfer names old and new owners and is accepted only by the current lease holder
- Reconnect requires a new authenticated connection and reconciliation; it does not revive an expired lease

## 8. Persistence

Host persists envelopes needed for evidence and idempotency. Client persists pairing material and a bounded unacknowledged presentation log; it does not persist active leases across process death.

## 9. Concurrency and Cancellation

One render lease per physical display surface. Commands may arrive concurrently at transport level but execute in sequence order. Cancellation is `SafeBlank` plus lease release, not socket close alone.

## 10. Failure and Recovery

- Unsupported major version rejects connection
- Expired or unknown lease rejects render and blanks safely
- Duplicate sequence with identical body is idempotent; conflicting body is a protocol integrity error
- Capability or active-mode mismatch rejects the block

## 11. Events and Observability

- Connection, negotiation, authentication, lease, render, presentation, blank, and rejection events carry correlation IDs
- Logs redact secrets and may be exported as source evidence

## 12. Security and Privacy

Use pairing-derived per-device secrets and authenticated messages. Prefer ADB tunneling. LAN listening is disabled by default, binds only to selected private interfaces, and requires explicit operator enablement.

## 13. Performance Requirements

- Render command acknowledgement within two refresh intervals plus stabilization on a healthy client
- Heartbeat interval and lease TTL are negotiated and bounded
- Protocol parser uses bounded message and collection sizes

## 14. Testing Requirements

- Canonical JSON fixtures for every message
- Version compatibility matrix
- Replay, reordering, expiry, duplicate, tampering, and reconnect tests
- Transport-independent conformance suite

## 15. Out of Scope

- Cloud relay
- Discovery beyond trusted lab transports
- HDR payloads before SPEC-HDR-001

## 16. References

- [ADR-003](../../adr/adr-003-exclusive-render-leases.md)
- [SPEC-X-001](../cross-cutting/spec-x-001-versioning-and-compatibility.md)
- [SPEC-X-003](../cross-cutting/spec-x-003-private-lab-security.md)
