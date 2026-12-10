# Device Control and Rendering Protocol Specification

**Document ID:** SPEC-CLIENT-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** ARCH-001, ADR-003, ADR-015, SPEC-X-001, SPEC-X-003, PHASE-000  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define authenticated, versioned, transport-neutral host/client messages for capabilities, state evidence, render leases, exact presentation, telemetry, and safe blanking.

## 2. Responsibilities

- Define envelopes, negotiation, commands, acknowledgements, errors, and ordering
- Guarantee exclusive session-bound **native** rendering and prevent overlap with an explicitly operator-authorized external-browser display interval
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

- `Envelope { protocol, message_id, session_id?, correlation_id?, sender_clock_domain, sent_at_monotonic_ns, body }`, where `sender_clock_domain` is a **required** enum `ClockDomain = Host | Device`, serialized as `"host" | "device"`; it must survive deserialize/serialize round trips and cannot be inferred from the timestamp value
- `Hello { client_id, supported_versions, nonce, capabilities_digest }` / `HelloAccepted { selected_version, challenge }`
- `AcquireRenderLease { block_id, owner, ttl_ms }`, `RenewRenderLease`, `TransferRenderLease`, `ReleaseRenderLease`
- `RenderPatch { lease_id, sequence, patch_id, rgb, bit_depth, geometry, expected_mode, stabilization_ms, valid_for_ms }`
- `Presented { lease_id, sequence, patch_id, surface_format, active_mode, timestamp_clock_domain, presentation_monotonic_ns, vsync_aligned }`
- `SafeBlank { lease_id?, reason }`
- An `ExternalPresentationAuthorization` is **host-owned session evidence**, not an authenticated browser render lease or device `Presented` message. It records device/block, external webpage URL/origin, approval, native lease release, browser identity, observation interval, verification evidence, and stop/reconciliation outcome.

## 6. Data and State Model

- Protocol versions are semantic major/minor integers
- Native lease owners are `LabCore` or `MeasurementEngine` only. **The external TestUFO browser does not acquire a native lease**; its authorized capture interval has a distinct host record and must never overlap a valid native render lease.
- Sequence numbers increase strictly within a lease epoch
- Lease TTL and command validity durations are relative and enforced against the receiving device's local monotonic clock; sender timestamps are never treated as receiver-local deadlines
- Cross-device timing correlations require separately measured clock offset and uncertainty evidence. The message envelope's required sender clock domain identifies only the timestamp's origin; it never makes two monotonic epochs mutually comparable.
- Color values are integer channel codes plus explicit encoding/range; floating display values are forbidden on wire

## 7. Workflows and State Transitions

- For managed SDR and inspection work: pair out of band, negotiate version, authenticate, exchange capabilities, acquire lease, render and acknowledge, safely blank, release.
- For official TestUFO pursuit: explicitly authorize external presentation, blank/release the native lease and verify no native output ownership, open the official URL in the device browser through operator guidance or a verified platform URL intent, record independent browser/site/VSYNC and device-mode evidence, capture with the calibrated rig, verify browser stop/return, and only then reauthorize native ownership. The browser produces **no native render receipts**.
- A transfer names old and new owners and is accepted only by the current lease holder
- Reconnect requires a new authenticated connection and reconciliation; it does not revive an expired lease

## 8. Persistence

Host persists envelopes needed for evidence and idempotency. Client persists pairing material and a bounded unacknowledged presentation log; it does not persist active leases across process death.

## 9. Concurrency and Cancellation

At most one active display owner per physical display: either an authenticated **native** render lease or a separately authorized external webpage interval, never both. Native commands may arrive concurrently at transport level but execute in sequence order. Native cancellation uses `SafeBlank` plus lease release; cancellation during browser presentation requires supported external stop/navigation and observation, or a durable manual-stop gate if the host cannot verify that the external page stopped. Socket close alone proves neither.

## 10. Failure and Recovery

- Unsupported major version rejects connection
- Expired or unknown lease rejects render and blanks safely
- Duplicate sequence with identical body is idempotent; conflicting body is a protocol integrity error
- Capability or active-mode mismatch rejects the block
- Browser website unavailability, unexpected navigation, missing sync/timing evidence, or unverified stop blocks quantitative pursuit or return to native work; the host never invents browser `Presented`/`SafeBlankPresented` evidence

## 11. Events and Observability

- Connection, negotiation, authentication, lease, render, presentation, blank, and rejection events carry correlation IDs
- Logs redact secrets and may be exported as source evidence

## 12. Security and Privacy

Use pairing-derived per-device secrets and authenticated messages. Prefer ADB tunneling. LAN listening is disabled by default, binds only to selected private interfaces, and requires explicit operator enablement.

## 13. Performance Requirements

- Render command acknowledgement within two refresh intervals plus stabilization on a healthy client
- Heartbeat interval, lease TTL, and command validity duration are negotiated/bounded; `valid_for_ms` must account for stabilization and presentation before acceptance
- Protocol parser uses bounded message and collection sizes

## 14. Testing Requirements

- Canonical JSON fixtures for every message, including `"sender_clock_domain":"host"` and corresponding Rust `ClockDomain` enum field; missing/unknown domains reject and roundtrips retain the field
- Version compatibility matrix
- Replay, reordering, expiry, duplicate, tampering, and reconnect tests
- External-browser tests prove native lease release precedes TestUFO handoff, managed render commands are denied during external presentation, browser cannot send native receipts, stop/reconciliation is required before reacquiring native work, and missing browser evidence fails quantitative gate
- Transport-independent conformance suite

## 15. Out of Scope

- Cloud relay
- Discovery beyond trusted lab transports
- HDR payloads before SPEC-HDR-001

## 16. References

- [ADR-003](../../adr/adr-003-exclusive-render-leases.md)
- [SPEC-X-001](../cross-cutting/spec-x-001-versioning-and-compatibility.md)
- [SPEC-X-003](../cross-cutting/spec-x-003-private-lab-security.md)
- [ADR-015](../../adr/adr-015-official-testufo-webpage-for-v1-ghosting.md)
