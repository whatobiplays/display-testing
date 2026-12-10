# Exact SDR Renderer Specification

**Document ID:** SPEC-CLIENT-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** SPEC-CLIENT-001, SPEC-X-005, REF-PATTERN-001, PHASE-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define deterministic SDR patch and **local inspection-pattern** presentation independent of UI frameworks. The v1 Ghosting pursuit test is an external webpage and does not pass through this renderer.

## 2. Responsibilities

- Create an opaque fullscreen measurement surface
- Present full-field and windowed 8-bit full-range RGB
- Synchronize changes to vertical refresh
- Report surface format, physical mode, geometry, timestamp, and synchronization result
- Exclude system UI and overlays from active geometry
- Render versioned **locally owned inspection patterns**; the live TestUFO pursuit stimulus in v1 is rendered by the foreground browser, outside this native renderer

## 3. Non-Responsibilities

- Proving emitted luminance or gamut
- Applying ICC calibration
- HDR output
- Drawing operator UI

## 4. Platform Applicability

Android uses SurfaceView/EGL/OpenGL ES first. Windows and Linux use SDL3/native presentation later. Every platform must pass the same semantic conformance suite and separate physical qualification.

## 5. Public Interfaces

- `Renderer::acquire(RenderLease) -> Result<RendererState, RenderError>`
- `Renderer::present(RenderRequest) -> Result<PresentationReceipt, RenderError>`
- `Renderer::blank(NeutralCode) -> Result<PresentationReceipt, RenderError>`
- `Renderer::release(LeaseId) -> Result<(), RenderError>`
- `RenderRequest = Patch(PatchFrame) | Pattern(PatternFrame)` (`PatternFrame` is only for locally implemented inspection patterns; it is not a TestUFO clone)

## 6. Data and State Model

- Active geometry is physical pixels after orientation and inset exclusion
- Patch geometry uses normalized rational coordinates plus resolved integer rectangle
- Neutral safe blank is a protocol-defined mid-gray code
- Renderer state records display ID, mode ID, refresh rational, color mode, pixel format, and orientation

## 7. Workflows and State Transitions

- Validate lease and request, resolve geometry, queue frame, present on vsync, capture platform timestamp, then acknowledge
- Mode or surface recreation invalidates the active block until reconfirmed
- Blank on expiry, disconnect, unexpected backgrounding, overlay detection, or renderer error. A **preauthorized external-page handoff** first blanks/releases the native lease and records external browser ownership through the host coordinator; browser output is not governed by `Renderer::present` or a native `Presented` receipt

## 8. Persistence

No accepted evidence is canonical on the renderer. Keep a bounded local presentation log until host acknowledgement.

## 9. Concurrency and Cancellation

All graphics calls execute on the platform render thread. Only the current lease sequence may mutate output.

## 10. Failure and Recovery

- Unsupported bit depth, range, geometry, or mode rejects before presentation
- Vsync uncertainty sets `vsync_aligned = false` and invalidates comparable measurement
- Surface loss blanks on recreation and requires a new lease

## 11. Events and Observability

- `SurfaceCreated`, `ModeObserved`, `FrameQueued`, `FramePresented`, `SurfaceLost`, `SafeBlankPresented`
- Receipts include monotonic timestamps and frame sequence

## 12. Security and Privacy

Measurement surface accepts commands only through an authenticated active lease. Debug overlays are disabled in qualified builds.

## 13. Performance Requirements

- No heap allocation on steady-state native render loop after pattern preparation; no native-render-loop guarantee is asserted for a third-party browser
- Patch presentation jitter remains within one refresh interval
- Patterns sustain native refresh without dropped-frame evidence

## 14. Testing Requirements

- GPU-independent render-plan golden tests
- Geometry tests for portrait/landscape and cutouts
- Lifecycle and mode-change tests
- Platform screenshot checks for geometry only
- Physical color/presentation qualification
- External Ghosting presentation never masquerades as local `PatternFrame` or native-vsync receipt; tests prove the native lease is released before browser use

## 15. Out of Scope

- Measurement calculations
- Screenshot-based claims about emitted light
- Temporal response-time measurement
- Local reproduction, packaging or redistribution of TestUFO in v1

## 16. References

- [REF-PATTERN-001](../../reference/ref-pattern-001-pattern-catalog.md)
- [SPEC-CLIENT-001](spec-client-001-device-control-and-rendering-protocol.md)
- [ADR-015](../../adr/adr-015-official-testufo-webpage-for-v1-ghosting.md)
