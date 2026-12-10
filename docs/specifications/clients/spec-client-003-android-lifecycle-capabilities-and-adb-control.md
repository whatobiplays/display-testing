# Android Lifecycle, Capabilities, and ADB Control Specification

**Document ID:** SPEC-CLIENT-003  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** SPEC-CLIENT-001, SPEC-CLIENT-002, SPEC-X-004, SPEC-X-005, ADR-015, PHASE-002  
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
- Guide use of the **actual** `https://testufo.com/ghosting` page in **external Google Chrome by default** for pursuit; verify browser package/version, display mode, site configuration/visible timing, operator approvals, and observed return to native rendering. Other browsers require independent qualification.

## 3. Non-Responsibilities

- Supporting Android below 11
- 32-bit ABIs
- Claiming unavailable OEM controls succeeded
- HDR
- Implementing, embedding, copying, proxying or reconstructing the live TestUFO page; assuming an external browser has the native client's authenticated rendering protocol
- Rendering the test in an embedded Android WebView or treating an unqualified Chrome Custom Tab/other browser as an equivalent fallback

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
- Lifecycle states: foreground setup, foreground measurement, preauthorized external-browser pursuit, background safe, destroyed. The external interval is host-authorized and separately observed; the native client may be backgrounded, but it has no live render lease and provides no `Presented` acknowledgements for the webpage

## 7. Workflows and State Transitions

- ADB installs/launches, establishes reverse or forward transport, and records shell evidence
- Flutter pairs and displays connection/status only
- Unexpected backgrounding, picture-in-picture, screen-off, or surface loss blanks the native renderer safely and pauses host workflow. **Exception:** a specific operator-authorized browser handoff requires a verified native blank and release of the managed lease *before* switching; the expected client background transition is recorded as external-page capture, not as native presentation loss. The browser remains untrusted external presentation and must be requalified when foreground/browser focus changes.
- Restore uses the original snapshot and verifies each property; a retry rechecks current observations against the recorded state before mutation and requires operator reconciliation for divergence
- Prefer operator-approved launch of **external Chrome**, verifying package identity/version (`com.android.chrome` where available) and the URL intent's resolved target. Use an explicit supported Android/ADB URL intent when verified; otherwise guide manual Chrome navigation. Do not silently launch the system default handler, another browser, an embedded WebView, or a Chrome Custom Tab. The intent conveys navigation intent, **not** proof of loaded page, fullscreen, pixel scale, steady FPS or frame synchronization. Operator-assisted fullscreen/site setup and separate observation evidence are mandatory. An alternate external browser needs separate physical qualification for the device/refresh-rate/method pairing. Save observed evidence separately. On exit/cancel, request the browser to stop or return through supported controls; if this cannot be verified, block automatic native work and require operator reconciliation.

## 8. Persistence

Android stores pairing secret in platform-protected storage and a bounded unacknowledged log. Host stores ADB transcripts after redaction and state snapshots as evidence.

## 9. Concurrency and Cancellation

Lifecycle callbacks serialize through one controller. ADB commands are single-flight per device to preserve observed ordering.

## 10. Failure and Recovery

- Permission or vendor restriction produces explicit capability/verification failure
- Unexpected display-mode change invalidates active block
- Missing/incompatible Chrome, failed explicit launch, wrong package resolution, an unqualified alternate browser, external navigation, site load/HTTPS failure, disabled sync track, graphics/speed mismatch, frame-rate cap, presentation warning, or unverified page state blocks quantitative pursuit and requires re-observation; the native client cannot assert browser timing from its own renderer logs
- Process death expires the lease; restart requires reconnection and reconfirmation
- Partial restore remains a durable, independently retryable cleanup obligation even after measurement abort/failure and lists unresolved properties; it never becomes `Verified` by override alone
- A disconnected device may have restoration explicitly deferred only after its render/transport ownership is released or expired and all shared equipment is verified safe; deferral leaves cleanup `Blocked` and requires reconfirmation/reconciliation on reconnection

## 11. Events and Observability

- `AndroidLifecycleChanged`, `CapabilitySnapshotProduced`, `StateApplyAttempted`, `StateVerified`, `RestoreVerified`, `ExternalBrowserHandoffObserved`, `ExternalBrowserStopObserved` (the latter record observations only, never a native presentation receipt)
- Evidence identifies whether each value came from API, dumpsys, settings, or operator input

## 12. Security and Privacy

No wireless debugging enablement is automated. The official site is an intentional third-party outbound HTTPS dependency; inform the operator and never imply project-controlled hosting, offline availability, or license to copy the page. ADB serial and local paths are redacted in shareable output. Pairing secrets use Android Keystore-backed storage where available.

## 13. Performance Requirements

- Capability snapshot completes within 3 seconds excluding ADB startup
- Lifecycle safe blank occurs before background transition completes where Android permits

## 14. Testing Requirements

- API 30 behavior tests
- Fake ADB transcript tests
- Portrait/landscape/inset geometry tests
- Lifecycle interruption tests
- Physical OEM restriction, divergent-state reconciliation, failed-terminal cleanup retry, safely deferred disconnected-device restoration, and restore tests
- Explicit browser handoff tests: native lease release before opening URL, correct Chrome package/version and verified intent target, missing/disabled Chrome, no silent default-browser/WebView/Custom-Tab substitution, separate other-browser qualification, client background only in approved external interval, no false native receipts, browser navigation/error, stop/reentry verification, and full preflight again before native instrumented work

## 15. Out of Scope

- Root access
- OEM private APIs
- Android HDR

## 16. References

- [PHASE-002](../../phases/phase-002-android-device-client.md)
- [SPEC-X-004](../cross-cutting/spec-x-004-controlled-state-restoration.md)
