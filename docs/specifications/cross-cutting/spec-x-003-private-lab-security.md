# Private-Lab Security Specification

**Document ID:** SPEC-X-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, ADR-003, PHASE-000  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define pairing, authentication, transport exposure, secret handling, lease safety, and no-cloud boundaries.

## 2. Responsibilities

- One-time pairing and per-device secrets
- Authenticated messages and replay resistance
- Opt-in network exposure
- Secret storage/redaction
- Lease expiry and safe blank

## 3. Non-Responsibilities

- Internet identity
- Multi-tenant authorization
- Cloud key recovery

## 4. Platform Applicability

Windows host and every device client.

## 5. Public Interfaces

- `PairingService::begin(ClientCandidate) -> PairingChallenge`
- `PairingService::confirm(PairingResponse) -> PairedDevice`
- `Authenticator::sign/verify(Envelope)`

## 6. Data and State Model

- Per-device secret, session nonce, message ID/replay window, connection identity, lease identity

## 7. Workflows and State Transitions

- Pair through trusted physical/ADB interaction, persist protected secret, authenticate connection, rotate on explicit re-pair, revoke locally

## 8. Persistence

Use OS-protected secret storage where available; database stores opaque secret references, never raw secrets.

## 9. Concurrency and Cancellation

Replay cache and lease checks are atomic per paired device.

## 10. Failure and Recovery

- Authentication failure causes no display mutation
- Replay or stale session rejects and logs
- Secret loss requires re-pair

## 11. Events and Observability

- Pair, revoke, auth failure, replay rejection, exposure-mode change

## 12. Security and Privacy

ADB tunnel preferred. LAN disabled by default. No cloud, analytics, public discovery, or automatic upload.

## 13. Performance Requirements

- Authentication overhead remains negligible relative to refresh timing

## 14. Testing Requirements

- Tamper/replay/stale nonce tests
- Secret redaction tests
- LAN default-off test
- Lease expiry safe-blank test

## 15. Out of Scope

- Enterprise PKI
- Remote access

## 16. References

- [ADR-003](../../adr/adr-003-exclusive-render-leases.md)
