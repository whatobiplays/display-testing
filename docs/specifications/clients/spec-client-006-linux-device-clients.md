# Linux Device Clients Specification

**Document ID:** SPEC-CLIENT-006  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-CLIENT-001, SPEC-CLIENT-002, SPEC-CLIENT-007, SPEC-X-004, PHASE-005  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define Linux x86-64 and ARM64 clients across qualified Wayland, X11, Gamescope, or DRM/KMS environments.

## 2. Responsibilities

- Provide a minimal Rust client without Flutter on ARM64
- Detect session/display backend and capabilities
- Use the best qualified presentation path
- Support SSH bootstrap/control and safe restoration

## 3. Non-Responsibilities

- Pretending all compositors are equivalent
- Requiring root when an unprivileged path suffices
- Linux HDR

## 4. Platform Applicability

Linux x86-64 includes Bazzite-class handhelds. Linux ARM64 covers representative retro handheld firmware. Backend support is capability driven and individually qualified.

## 5. Public Interfaces

- `LinuxDisplayBackend = Wayland | X11 | Gamescope | DrmKms`
- `LinuxDisplayClient::probe_backends() -> Vec<BackendCapability>`
- Implements SPEC-CLIENT-001 and SPEC-CLIENT-002

## 6. Data and State Model

- Backend capability records fullscreen control, mode observation, presentation feedback, overlay risk, and qualification status

## 7. Workflows and State Transitions

- SSH launches client, client selects qualified backend, snapshots state, acquires lease, presents, blanks, releases, restores
- Unqualified fallback may show inspection patterns only and is labeled non-comparable

## 8. Persistence

Local pairing and bounded logs only.

## 9. Concurrency and Cancellation

One backend and surface active per physical display.

## 10. Failure and Recovery

- Backend loss or compositor restart pauses and blanks
- Unqualified presentation feedback blocks instrumented claims

## 11. Events and Observability

- Backend selection, presentation feedback, mode, and restoration evidence

## 12. Security and Privacy

SSH or authenticated private-LAN control only; no default public service.

## 13. Performance Requirements

- Sustain native refresh on representative x86-64 and ARM64 devices

## 14. Testing Requirements

- Backend-selection fixtures
- Wayland/X11/Gamescope conformance where available
- Physical Bazzite and ARM64 qualification

## 15. Out of Scope

- Distribution-wide support guarantees
- Linux HDR
- Desktop environment management

## 16. References

- [PHASE-005](../../phases/phase-005-windows-and-linux-clients.md)
