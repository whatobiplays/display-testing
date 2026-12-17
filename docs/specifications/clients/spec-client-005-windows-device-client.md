# Windows Device Client Specification

**Document ID:** SPEC-CLIENT-005  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-CLIENT-001, SPEC-CLIENT-002, SPEC-CLIENT-007, SPEC-X-004, PHASE-005  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define a Windows client using the shared Rust protocol and render plan with SDL3/native presentation.

## 2. Responsibilities

- Discover physical display modes and orientation
- Create a borderless exact presentation surface on the selected display
- Apply and restore controllable Windows display state
- Support local-agent and remote trusted-lab control

## 3. Non-Responsibilities

- Hosting authoritative session state
- Windows HDR before PHASE-006
- Reusing Flutter as the measurement surface

## 4. Platform Applicability

Windows 11 device clients only; the operator host may run client and host processes on the same machine with distinct authorities.

## 5. Public Interfaces

- `WindowsDisplayClient::list_displays()`
- `WindowsDisplayClient::select_display(DisplaySelector)`
- `WindowsDisplayClient::capture_state/apply/verify/restore`
- Implements SPEC-CLIENT-001 and SPEC-CLIENT-002

## 6. Data and State Model

- Display identity combines stable OS identifiers with observed EDID-like facts where available
- Orientation and scanout facts remain evidence, not assumptions

## 7. Workflows and State Transitions

- Select physical display, snapshot state, enter measurement mode, acquire lease, present, blank, release, restore
- Local mode uses authenticated loopback transport

## 8. Persistence

Pairing and bounded presentation logs only; canonical evidence remains on host.

## 9. Concurrency and Cancellation

One measurement surface per selected physical display.

## 10. Failure and Recovery

- Display hot-plug, mode change, overlay, or compositor failure pauses and blanks
- Restore failure remains visible and blocking

## 11. Events and Observability

- Windows display, mode, surface, state, and restore evidence

## 12. Security and Privacy

Loopback-only by default; LAN control requires explicit enablement.

## 13. Performance Requirements

- Sustain native refresh with no application-attributed dropped frames

## 14. Testing Requirements

- Orientation and multi-display tests
- SDL3/native conformance
- Physical Windows handheld qualification

## 15. Out of Scope

- Legacy Windows
- HDR
- Operator UI

## 16. References

- [PHASE-005](../../phases/phase-005-windows-and-linux-clients.md)
