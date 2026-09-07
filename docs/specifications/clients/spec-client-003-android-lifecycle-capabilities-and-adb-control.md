# Android Lifecycle, Capabilities, and ADB Control Specification

**Document ID:** SPEC-CLIENT-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-CLIENT-001, SPEC-CLIENT-002, SPEC-X-004, SPEC-X-005, PHASE-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define Android 11+ ARM64 packaging, pairing, lifecycle, display capability evidence, ADB control, and restoration.

## 2. Responsibilities

- Package `com.whatobiplays.displaytesting.client` for arm64-v8a with minSdk 30
- Expose pairing and status through Flutter
- Inspect display, compositor, orientation, insets, brightness, power, and color-mode facts
- Use ADB for install, launch, tunneling, supported state changes, and independent evidence
- Snapshot and restore controlled state

## 3. Non-Responsibilities

- Supporting Android below 11
- 32-bit ABIs
- Claiming unavailable OEM controls succeeded
- HDR

## 4. Platform Applicability

Android-specific. Host orchestration and protocol remain shared.

## 5. Public Interfaces

- `AndroidCapabilitiesProvider::snapshot() -> AndroidCapabilitySnapshot`
- `AndroidDeviceController::capture_state() -> DeviceStateSnapshot`
- `AndroidDeviceController::apply(DeviceStateIntent) -> ApplyReport`
- `AndroidDeviceController::verify(DeviceStateIntent) -> VerificationReport`
- `AndroidDeviceController::restore(DeviceStateSnapshot) -> RestoreReport`

## 6. Data and State Model

- Capability facts carry source, observed value, confidence, and timestamp
- State properties distinguish `Controllable, ObservableOnly, Unsupported, PermissionBlocked`
- Lifecycle states: foreground setup, foreground measurement, background safe, destroyed

## 7. Workflows and State Transitions

- ADB installs/launches, establishes reverse or forward transport, and records shell evidence
- Flutter pairs and displays connection/status only
- Entering background, picture-in-picture, screen-off, or surface loss blanks safely and pauses host workflow
- Restore uses the original snapshot and verifies each property

## 8. Persistence

Android stores pairing secret in platform-protected storage and a bounded unacknowledged log. Host stores ADB transcripts after redaction and state snapshots as evidence.

## 9. Concurrency and Cancellation

Lifecycle callbacks serialize through one controller. ADB commands are single-flight per device to preserve observed ordering.

## 10. Failure and Recovery

- Permission or vendor restriction produces explicit capability/verification failure
- Unexpected display-mode change invalidates active block
- Process death expires the lease; restart requires reconnection and reconfirmation
- Partial restore remains blocking and lists unresolved properties

## 11. Events and Observability

- `AndroidLifecycleChanged`, `CapabilitySnapshotProduced`, `StateApplyAttempted`, `StateVerified`, `RestoreVerified`
- Evidence identifies whether each value came from API, dumpsys, settings, or operator input

## 12. Security and Privacy

No wireless debugging enablement is automated. ADB serial and local paths are redacted in shareable output. Pairing secrets use Android Keystore-backed storage where available.

## 13. Performance Requirements

- Capability snapshot completes within 3 seconds excluding ADB startup
- Lifecycle safe blank occurs before background transition completes where Android permits

## 14. Testing Requirements

- API 30 behavior tests
- Fake ADB transcript tests
- Portrait/landscape/inset geometry tests
- Lifecycle interruption tests
- Physical OEM restriction and restore tests

## 15. Out of Scope

- Root access
- OEM private APIs
- Android HDR

## 16. References

- [PHASE-002](../../phases/phase-002-android-device-client.md)
- [SPEC-X-004](../cross-cutting/spec-x-004-controlled-state-restoration.md)
