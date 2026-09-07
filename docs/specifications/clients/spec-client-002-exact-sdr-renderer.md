# Exact SDR Renderer Specification

**Document ID:** SPEC-CLIENT-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-CLIENT-001, SPEC-X-005, REF-PATTERN-001, PHASE-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define deterministic SDR patch and pattern presentation independent of UI frameworks.

## 2. Responsibilities

- Create an opaque fullscreen measurement surface
- Present full-field and windowed 8-bit full-range RGB
- Synchronize changes to vertical refresh
- Report surface format, physical mode, geometry, timestamp, and synchronization result
- Exclude system UI and overlays from active geometry
- Render versioned inspection and pursuit patterns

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
- `RenderRequest = Patch(PatchFrame) | Pattern(PatternFrame)`

## 6. Data and State Model

- Active geometry is physical pixels after orientation and inset exclusion
- Patch geometry uses normalized rational coordinates plus resolved integer rectangle
- Neutral safe blank is a protocol-defined mid-gray code
- Renderer state records display ID, mode ID, refresh rational, color mode, pixel format, and orientation

## 7. Workflows and State Transitions

- Validate lease and request, resolve geometry, queue frame, present on vsync, capture platform timestamp, then acknowledge
- Mode or surface recreation invalidates the active block until reconfirmed
- Blank on expiry, disconnect, backgrounding, overlay detection, or renderer error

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

- No heap allocation on steady-state render loop after pattern preparation
- Patch presentation jitter remains within one refresh interval
- Patterns sustain native refresh without dropped-frame evidence

## 14. Testing Requirements

- GPU-independent render-plan golden tests
- Geometry tests for portrait/landscape and cutouts
- Lifecycle and mode-change tests
- Platform screenshot checks for geometry only
- Physical color/presentation qualification

## 15. Out of Scope

- Measurement calculations
- Screenshot-based claims about emitted light
- Temporal response-time measurement

## 16. References

- [REF-PATTERN-001](../../reference/ref-pattern-001-pattern-catalog.md)
- [SPEC-CLIENT-001](spec-client-001-device-control-and-rendering-protocol.md)
