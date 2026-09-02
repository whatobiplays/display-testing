# Display Testing Automation Toolchain — Umbrella Design

| Field | Value |
|---|---|
| Document ID | DESIGN-001 |
| Status | Draft |
| Owner | WhatObiPlays |
| Last Updated | 2026-09-02 |
| Depends On | Approved handheld display-quality methodology |
| Supersedes | None |
| Superseded By | None |

## 1. Purpose

This document defines the product architecture, delivery boundaries, governing specifications, qualification evidence, and staged implementation of the Display Testing automation toolchain.

The toolchain supports repeatable LCD and OLED testing for PC and retro handhelds. Its first production device client targets Android 11 or later. The Windows measurement host coordinates a Calibrite Display Pro HL, ColourSpace DPS, an Android display client, a Fujifilm X-T5, and a NEEWER ER1-80 motorized slider.

This is the umbrella design. It governs narrower subsystem specifications and implementation plans; it is not itself a substitute for those documents.

## 2. Product outcomes

The system must:

1. Reduce the standard SDR panel test to approximately 60 minutes of hands-on work after a 15-minute warm-up.
2. Preserve the approved default-mode and best-mode test policy.
3. Automate every reliable software step while leaving physical actions and unsupported equipment controls explicit.
4. Produce immutable, traceable raw evidence and reproducible derived results.
5. Keep measurement facts, visible consequences, and editorial judgments distinct.
6. Support comparable testing across Android, Windows, Linux x86-64, and Linux ARM64 without forcing every client to use the same UI framework.
7. Prevent unsupported precision claims, especially for OLED black level, temporal response, and HDR.
8. Recover safely from process, device, network, and operator interruptions.
9. Remain a private-lab tool with no cloud service, account system, analytics, or automatic upload.

## 3. Scope and boundaries

### 3.1 Included in the initial program

- A Windows 11 operator application.
- A shared Rust lab core.
- A durable SQLite session store and immutable file artifacts.
- A versioned device-control and rendering protocol.
- An Android 11+ ARM64 client delivered first.
- ColourSpace DPS integration through supported file and network boundaries.
- Guided instrumented SDR measurement.
- Controlled-state inspection, application, verification, and restoration.
- Static panel-inspection patterns.
- Pursuit-camera planning, capture guidance, ingestion, validation, and deterministic processing.
- Measurement normalization, calculations, charts, reports, comparison storage, and editorial evidence.
- Later Windows, Linux x86-64, and Linux ARM64 device clients.
- A separately qualified Windows HDR extension.

### 3.2 Explicitly excluded from version 1

- Reverse engineering the NEEWER slider's BLE protocol.
- Depending on an undocumented Fujifilm remote-control API.
- Fragile screen-coordinate or image-recognition automation of ColourSpace.
- Treating pursuit photographs as gray-to-gray response-time or input-latency measurements.
- A combined display score.
- A cloud backend, user accounts, analytics, or automatic publishing.
- Numerical HDR publication before an end-to-end 10-bit PQ path is proven.
- Android or Linux HDR claims until those output paths receive independent qualification.
- Calibration profiles presented as the buyer's factory experience.
- Silent continuation after a restart, disconnect, or uncertain physical state.

## 4. Approved laboratory methodology

### 4.1 Controlled state

Each standard test uses:

- Current public firmware and display drivers.
- AC power and battery above 50 percent.
- Native panel resolution.
- Maximum supported refresh rate for color measurement unless the protocol says otherwise.
- VRR disabled for deterministic color and pursuit work.
- Adaptive brightness, night light, and battery-saving display changes disabled.
- Factory ICC and OEM color processing retained.
- A cleaned panel, dark-room measurement, and recorded ambient conditions.
- A 15-minute warm-up before the 60-minute hands-on clock.

The system captures intended state, observed state, application evidence, verification evidence, and restoration evidence. Vendor restrictions are never hidden; a reasoned operator override is recorded when a setting cannot be controlled or verified.

### 4.2 Display-mode policy

The factory-default mode receives a complete measurement run. Every selectable preset receives a fast screening of white point, luminance, and RGB primaries. The most accurate preset receives a complete run when materially different from default. The workflow does not create a custom calibration profile.

### 4.3 Standard SDR matrix

Color and uniformity testing target 200 cd/m², or maximum brightness when 200 cd/m² cannot be reached.

The full color sequence contains 59 patches:

1. Eleven grayscale steps from 0 through 100 percent in 10-percent increments.
2. RGB and CMY saturation sweeps at 25, 50, 75, and 100 percent.
3. Twenty-four ColorChecker-style real-world colors.

Brightness and contrast work includes:

- Full-field white at 0, 25, 50, 75, and 100 percent brightness.
- Full-field white at maximum after 2 and 60 seconds.
- A 10-percent white window after 2 and 60 seconds on OLED and mini-LED.
- Full-field black at the 200-nit operating point.
- Sequential contrast using white and black at the same brightness setting.

Uniformity and inspection include:

- A nine-point luminance and chromaticity grid.
- 5, 10, 50, and 100 percent gray.
- Full-screen red, green, blue, white, and black.
- Smooth grayscale and color gradients.
- A black-and-white checkerboard.
- Subpixel macro capture.
- Horizontal and vertical off-axis captures at 30 and 45 degrees.
- A fixed-light reflection comparison.

### 4.4 Pursuit-camera method

Controlled pursuit captures use TestUFO Ghosting with its synchronization track and a moving-photo/MPRT pattern at 960 pixels per second, at 60 Hz and maximum native refresh where supported.

Slider speed is calculated as:

$$
v_{slider} = \frac{v_{pattern} \times w_{active}}{r_x}
$$

where slider speed is in millimeters per second, pattern speed is in pixels per second, active panel width is in millimeters, and horizontal resolution is in pixels.

The target exposure spans four refreshes:

$$
t_{exposure} = \frac{4}{f_{refresh}}
$$

The operator captures at least five passes per pattern and refresh rate. The validator rejects broken, slanted, or inconsistent synchronization tracks. All attempts remain retained, and publication selects a representative valid result rather than the sharpest frame.

### 4.5 Real-game validation

Instrumented patterns remain the source of quantitative claims. Fixed game scenes demonstrate visible consequences.

PC scenes:

- Ori and the Will of the Wisps for blacks, highlights, saturation, bloom, and shadow detail.
- Persona 5 Royal for flat color, text, UI, scaling, and color clipping.
- Sonic X Shadow Generations for fast motion, persistence, refresh clarity, tearing, and frame delivery.

Retro scenes:

- 240p Test Suite for scaling, checkerboards, gradients, color bars, scrolling, and drop shadows.
- Sonic Advance 2 for fast scrolling, pixel clarity, ghosting, and scaling consistency.
- Super Metroid's unpowered Wrecked Ship for near-black separation, dithering, OLED black crush, and LCD glow or bleed.

Emulator, core, shader, scaling, and aspect-ratio configuration are recorded and held constant. Panel conclusions remain separate from emulation and frame-pacing conclusions.

## 5. System architecture

### 5.1 Components

| Component | Responsibility |
|---|---|
| Windows Operator App | Guides setup, blocks, human gates, evidence review, retakes, and completion |
| Rust Lab Core | Owns workflow state, protocol definitions, validation, calculations, provenance, and service boundaries |
| SQLite Session Store | Stores durable structured state, relationships, and recovery checkpoints |
| Artifact Store | Retains immutable source evidence, accepted evidence, derived outputs, and audit material |
| Measurement Adapter | Isolates ColourSpace DPS integration and permits a future engine replacement |
| Device Gateway | Discovers, authenticates, controls, queries, and monitors display clients |
| Display Client | Presents exact patches and patterns and reports presentation evidence |
| Capture Service | Plans equipment settings, ingests camera evidence, and validates pursuit captures |
| Analysis Service | Normalizes data, computes metrics, creates charts and reports, and enforces comparison compatibility |

The authoritative lab core is Rust. Flutter supplies the Windows operator UI and the Android setup, pairing, and status UI. Exact measurement surfaces remain native:

- Android: SurfaceView plus EGL/OpenGL ES.
- Windows: Rust with SDL3 and qualified native presentation.
- Linux: Rust with SDL3 and qualified Wayland, X11, Gamescope, or DRM/KMS presentation.

Flutter is not a runtime requirement for the Linux ARM64 client.

### 5.2 Control topology

The Windows host is always present during an instrumented test. The operator app invokes the lab core, which persists state and controls the device gateway. ColourSpace reads the meter and can temporarily own the client renderer through the measurement adapter. Capture and analysis consume evidence without mutating accepted raw data.

### 5.3 Rendering ownership invariant

Exactly one authority may control a display client's measurement surface at a time:

- the Lab Core for preflight, inspection, pursuit, and guided states; or
- ColourSpace for an active measurement block.

Ownership is represented by a session-bound render lease. Conflicting, expired, duplicate, out-of-order, and stale commands are rejected and logged. Every ownership transition is auditable. A disconnect or lease expiry produces a safe neutral screen.

## 6. Workflow and recovery

### 6.1 Session states

A session progresses through:

1. Draft
2. Preflight
3. Ready
4. Awaiting Operator
5. Running Block
6. Validating Block
7. Awaiting Reconfiguration
8. Complete

Any active state may enter Paused, Needs Retake, Aborted, or Failed.

A process restart reconstructs durable state but never silently resumes screen output, device control, camera capture, or measurement. The operator must reconfirm physical and device state before resuming.

### 6.2 Standard flow

1. Create a session from an immutable protocol version.
2. Discover and authenticate the Android client.
3. Query display and operating-system capabilities.
4. Snapshot controlled device state.
5. Apply requested state and verify the observed result through ADB and client telemetry.
6. Run range, resolution, refresh, stability, and adaptive-output preflight.
7. Acquire the 200-nit operating point with bounded brightness search.
8. Generate the ColourSpace patch configuration and block manifest.
9. Prompt the operator at one of four manual measurement-start gates.
10. Transfer the render lease to ColourSpace.
11. Record client presentation acknowledgements while ColourSpace records measurements.
12. Import, correlate, and validate both evidence streams.
13. Accept the block or create the smallest valid retake.
14. Continue through default, preset screening, best mode, brightness, uniformity, inspection, and pursuit work.
15. Restore captured device state and verify restoration.
16. Generate derived metrics and publication assets from accepted immutable evidence.
17. Close the session only when required qualification and traceability checks pass.

### 6.3 Failure behavior

- Network loss pauses the active block and blanks safely.
- A command-log or presentation-log mismatch invalidates the block.
- Duplicate imports are idempotent when bytes match; conflicting duplicates are quarantined.
- Device-state verification failure blocks measurement unless a documented override is accepted.
- Sensor movement, excessive drift, mistimed patches, or display-setting changes produce a retake.
- Beginning-to-end white drift above 3 percent or white-point drift above 1 ΔE2000 produces a retake.
- Rejected evidence is retained with its reason.
- A session is publishable only when every claim can resolve to accepted evidence, protocol version, software versions, equipment profile, and transformation history.

## 7. Durable data and artifacts

### 7.1 Runtime entities

| Entity | Purpose |
|---|---|
| Device | Stable hardware identity and descriptive metadata |
| Protocol | Immutable test definition after first use |
| Session | One complete device and mode evaluation |
| Block | Smallest independently runnable and retakable unit |
| CapabilitySnapshot | Observed display, OS, transport, and renderer capabilities |
| Artifact | Content-addressed evidence or generated output with provenance |
| Finding | Computed or observed result linked to evidence |
| Override | Explicit operator decision with reason, scope, and author |

Implementation planning terms do not appear in runtime entities, API types, storage tables, file formats, or artifact paths.

### 7.2 Canonical artifact layout

```text
sessions/<session-id>/
  session.json
  source/
    colourspace/
    client/
    device-control/
    camera/
  accepted/
    measurements/
    captures/
  derived/
    metrics/
    charts/
    reports/
  audit/
```

Source and accepted evidence are append-only and content-addressed. Derived material is reproducible and may be regenerated. The manifest records device and panel identification, OS and firmware, display mode, resolution, refresh, VRR, brightness, measured luminance, meter serial and correction, software versions, patch-list hash, ambient conditions, overrides, exclusions, and retake reasons.

SQLite migrations are forward-only and tested against supported prior schemas. A file-system artifact is not accepted until its content hash and database record agree.

## 8. Device protocol

### 8.1 Transport-neutral contract

The protocol uses versioned JSON messages over an abstract transport. It supports:

- Pairing and authentication.
- Capability exchange.
- Exclusive render-lease acquisition, renewal, transfer, and release.
- Device-state query and evidence reporting.
- Patch and inspection-pattern rendering.
- ColourSpace ownership.
- Telemetry and health.
- Safe blanking.
- Explicit session release.

Each render command carries session ID, block ID, monotonic sequence number, RGB value, bit depth, geometry, refresh expectation, stabilization interval, and expiry. Each acknowledgement carries the applied surface format, active display mode, presentation timestamp, and whether presentation was synchronized to vertical refresh.

### 8.2 Security

- Pairing uses a one-time exchange that establishes a per-device secret.
- Subsequent control traffic is authenticated.
- Render leases expire and are scoped to a session.
- Stale sessions and replayed commands are rejected.
- ADB-reversed or forwarded transport is preferred; explicitly enabled local-network transport is the fallback.
- Secrets are redacted from logs and never written into shareable reports.
- The product has no remote account, telemetry collector, or public control endpoint.

## 9. Android-first client

### 9.1 Platform contract

- Minimum OS: Android 11, API 30.
- Initial ABI: arm64-v8a.
- Application ID: `com.whatobiplays.displaytesting.client`.
- Flutter owns pairing, connection, permissions guidance, and status.
- A native SurfaceView with EGL/OpenGL ES owns all exact measurement rendering.
- The Android client and ADB helper report physical display modes, logical and native geometry, refresh modes, color modes, orientation, density, insets, compositor-visible state, and controllable power or brightness settings.

### 9.2 Exact renderer

The renderer must:

- Present untagged SDR values without applying an application ICC transform.
- Support full-field and configurable window patches.
- Support at least 8-bit full-range RGB.
- Synchronize state changes to vertical refresh.
- Report the actual selected display mode and surface format.
- Render inspection and pursuit patterns from versioned definitions.
- Exclude navigation bars, status bars, cutouts, and overlays from the active test area.
- Remain deterministic across orientation, lifecycle interruptions, and reconnects.
- Enter a neutral safe state on lease loss.

Pixel output is qualified with screenshots only for geometry and command correspondence; screenshots do not prove emitted light or bypassed display processing.

### 9.3 Controlled-state automation

ADB is used for installation, launch, transport setup, state capture, supported setting changes, and independent evidence. State changes are bounded to the active session and restored on clean completion, abort, and recoverable restart.

Vendor restrictions are captured as capabilities. The system never reports a setting as disabled merely because it requested the change; it records observed verification.

### 9.4 200-nit acquisition

The operator starts a ColourSpace luminance reading while the system performs a bounded search over brightness settings. The search stops when white measures from 196 through 204 cd/m² or when the display's maximum is confirmed below target. Every attempted setting, reading, wait interval, and observed device state is retained.

### 9.5 ColourSpace integration dependency

The exact network adapter must be implemented from Light Illusion's customer-only Integration Protocol documentation supplied by the repository owner. Until that specification is available, the codebase may include the adapter interface, simulator, fixtures, generated configuration, watched-folder import, and validation logic, but must not invent undocumented wire behavior.

ColourSpace DPS remains the version-1 measurement engine. Four explicit operator gates start the required measurement blocks. The architecture permits a later engine to remove those gates without changing session, client, evidence, or analysis contracts.

## 10. Capture automation

### 10.1 Equipment profiles

Versioned equipment profiles describe:

- Fujifilm X-T5.
- Fujinon XF 80 mm macro.
- NEEWER ER1-80 31.5-inch motorized slider.
- Rail travel, calibrated speed behavior, camera orientation, working distance, shutter options, and supported capture modes.

### 10.2 Automation boundary

The system automates calculations, shot plans, camera-setting checklists, file naming, ingest, metadata checks, sync-track analysis, retake decisions, crops, scaling, and publication exports.

The operator remains responsible for positioning the handheld and camera, programming and starting the slider, triggering the camera when no supported cable path exists, and repositioning equipment for uniformity, viewing-angle, reflection, and macro captures.

### 10.3 Image integrity

Camera originals remain immutable. Processing uses a recorded fixed demosaic and color pipeline. It must not apply sharpening, denoising, motion deblurring, generative reconstruction, or selective cleanup to the panel area. Compared devices use identical crop, scale, exposure-normalization, and export policies.

Automated pursuit validation must report its confidence and rejection reason and must retain human-review overlays. Marginal captures require operator acceptance or retake rather than silent selection.

## 11. Analysis and publishing

### 11.1 Computed results

The analysis service computes:

- xyY, correlated color temperature, and Δuv.
- White-point, grayscale, and color ΔE2000.
- Gamma tracking against 2.2.
- sRGB and DCI-P3 coverage and volume as separate results.
- Brightness-slider response, minimum and maximum luminance.
- Sequential contrast.
- OLED and mini-LED window behavior and ABL.
- Nine-point luminance and chromaticity uniformity.
- Drift and repeatability.
- Bounded statements for readings below the meter's reliable floor.

An OLED black reading below the meter floor is reported as below measurement threshold, not as zero nits or infinite contrast.

### 11.2 Editorial thresholds

| Measurement | Excellent | Good | Weak |
|---|---:|---:|---:|
| Average ΔE2000 | ≤ 1.5 | 1.5–3.0 | > 3.0 |
| Maximum ΔE2000 | ≤ 3 | 3–5 | > 5 |
| sRGB coverage | ≥ 99% | 95–99% | < 95% |
| White-point error from D65 | ≤ 2 ΔE | 2–4 ΔE | > 4 ΔE |
| Maximum luminance deviation | ≤ 10% | 10–20% | > 20% |
| Maximum uniformity color error | ≤ 2 ΔE | 2–4 ΔE | > 4 ΔE |
| LCD sequential contrast | ≥ 1500:1 | 1000–1500:1 | < 1000:1 |
| Minimum white luminance | ≤ 5 nits | 5–10 nits | > 10 nits |

These are WhatObiPlays editorial classifications, not an industry certification. Maximum brightness is reported contextually with reflections and intended use. The system does not calculate a combined screen score.

### 11.3 Outputs

A completed SDR session can produce:

- Human-readable HTML and PDF reports.
- Machine-readable JSON and CSV.
- SVG and PNG charts.
- Brightness curves.
- Grayscale and gamma charts.
- Gamut plots.
- Color-accuracy summaries.
- Uniformity heatmaps.
- Validated pursuit comparisons.
- Macro and inspection plates.
- Default-versus-best-mode summaries.
- 4K video assets using the supplied Quicksand font family, WhatObiPlays visual tokens, and Final Cut-safe margins.
- A claim-evidence ledger.

Measured facts are generated from evidence. Daniel enters visible consequences and editorial judgments. The report preserves that separation.

### 11.4 Comparison policy

Cross-device comparisons require compatible protocol, meter, correction policy, patch definitions, calculations, and software behavior. Compatibility guards prevent silent mixing.

One representative LCD and one representative OLED serve as anchors. They are remeasured every six months and after a material meter-correction, runner, or analysis change. Historical results remain visible under their original protocol version.

## 12. Delivery structure

The documentation hierarchy follows the Argus-style model:

```text
docs/
  README.md
  product-contract.json
  architecture/
  phases/
  specifications/
    core/
    clients/
    capture/
    analysis/
    cross-cutting/
  implementation/
  tasks/
  adr/
  reference/
  conventions/
  templates/
  superpowers/
    specs/
    plans/
```

The authority order is:

1. Architecture documents.
2. Reference definitions.
3. Delivery documents.
4. Subsystem specifications.
5. Implementation-slice documents.
6. Executable task plans.

ADRs and conventions support every level. Governed documents use Draft, Ready for Implementation, In Progress, Complete, or Deprecated and include Document ID, Status, Owner, Last Updated, Depends On, Supersedes, and Superseded By.

## 13. Deliverables

### 13.1 PHASE-000 — Foundation

Purpose: establish governance, toolchains, protocol foundations, persistence, simulation, and recovery without claiming physical measurement readiness.

Deliverables:

1. Documentation authority, templates, index, and product contract.
2. Rust workspace, Windows Flutter operator shell, Android Flutter client shell, native bridge, and CI.
3. Versioned protocol types, persistence primitives, artifact hashing, and migrations.
4. Simulated client, simulated measurement engine, and workflow skeleton.
5. Restart, migration, compatibility, Windows build, and Android ARM64 build evidence.

Excluded: real ColourSpace integration, display calculations, physical qualification, and production panel claims.

### 13.2 PHASE-001 — SDR Lab Core

Purpose: deliver the durable Windows-host workflow and measurement-engine boundary.

Deliverables:

1. Durable session and block orchestration.
2. Protocol-driven immutable test definitions.
3. ColourSpace DPS configuration, import, correlation, fixtures, and test double.
4. Device gateway and preflight contracts.
5. Validation, drift, retake, override, and publishability rules.
6. Windows operator workflow for the four manual gates.
7. Simulator qualification with injected disconnect, restart, duplication, drift, and mismatch failures.

Physical handheld qualification remains blocked until the Android client is available.

### 13.3 PHASE-002 — Android Device Client

Purpose: make Android 11+ the first physically qualified device platform.

Deliverables:

1. ARM64 application bootstrap, pairing, authenticated transport, and ADB setup.
2. Capability and controlled-state inspection.
3. Exact SDR SurfaceView/EGL renderer.
4. Snapshot, apply, verify, override, and restore workflow.
5. Guided 200-nit acquisition.
6. ColourSpace network ownership integration after the customer protocol is supplied.
7. Inspection and pursuit patterns.
8. Physical qualification on one LCD and one OLED, covering native-landscape and native-portrait panels and interruption scenarios.

### 13.4 PHASE-003 — Pursuit and Inspection Capture

Purpose: automate repeatable evidence capture around the owned camera and slider.

Deliverables:

1. Versioned equipment profiles.
2. Slider-speed calibration and repeatability evidence.
3. Pursuit plan and exposure calculator.
4. Guided camera and slider capture workflow.
5. Static inspection shot plans.
6. Sync-track validation and retake logic.
7. Deterministic ingest and image processing.
8. Physical qualification across 60 Hz and at least one higher refresh rate.

### 13.5 PHASE-004 — Analysis and Publishing

Purpose: convert accepted evidence into defensible metrics and reusable editorial assets.

Deliverables:

1. Measurement normalization and provenance.
2. Color, brightness, contrast, uniformity, ABL, gamut, accuracy, and uncertainty calculations.
3. Approved threshold rules with no combined score.
4. HTML, PDF, CSV, JSON, SVG, PNG, and 4K video outputs.
5. Compatibility-guarded comparison database and anchor policy.
6. Fixed PC and retro scene registry, including Super Metroid's unpowered Wrecked Ship.
7. Claim-evidence ledger and editorial annotation workflow.
8. Golden datasets, cross-checks against ColourSpace, and snapshot tests.

### 13.6 PHASE-005 — Windows and Linux Clients

Purpose: extend the same qualified protocol and render definitions beyond Android.

Deliverables:

1. Cross-platform render conformance suite.
2. Windows SDL3/native display client.
3. Linux x86-64 client for Bazzite-class systems.
4. Minimal Linux ARM64 client without a Flutter dependency.
5. State restoration, lifecycle, and transport recovery on every platform.
6. Physical qualification across Windows orientation variants, Bazzite, and a representative ARM64 retro handheld.

### 13.7 PHASE-006 — HDR Extension

Purpose: add separately qualified HDR testing without weakening the comparable SDR baseline.

Deliverables:

1. Proven Windows 10-bit PQ output path and swapchain.
2. Windows HDR state, calibration-profile, bit-depth, and output-format evidence.
3. HDR ColourSpace integration.
4. PQ EOTF, peak and sustained luminance for 1, 2, 10, 25, 50, and 100-percent windows.
5. DCI-P3 coverage and volume, near-black tracking, black crush, clipping, tone mapping, and ABL.
6. HDR reports and publication assets.
7. Physical qualification and independent signal-path validation.

Numerical HDR publication remains disabled until the entire 10-bit PQ path is proven. Android and Linux HDR are outside this deliverable.

## 14. Governing specification registry

### 14.1 Core

- SPEC-CORE-001 — Runtime and component boundaries.
- SPEC-CORE-002 — Session orchestration and state machine.
- SPEC-CORE-003 — Persistence, artifacts, immutability, and provenance.
- SPEC-CORE-004 — Measurement-engine adapter.

### 14.2 Clients

- SPEC-CLIENT-001 — Device control and rendering protocol.
- SPEC-CLIENT-002 — Exact SDR renderer.
- SPEC-CLIENT-003 — Android lifecycle, capabilities, and ADB control.
- SPEC-CLIENT-004 — ColourSpace client adapter.
- SPEC-CLIENT-005 — Windows device client.
- SPEC-CLIENT-006 — Linux device clients.
- SPEC-CLIENT-007 — Cross-platform renderer conformance.

### 14.3 Capture

- SPEC-CAPTURE-001 — Equipment profiles.
- SPEC-CAPTURE-002 — Slider calibration and pursuit planning.
- SPEC-CAPTURE-003 — Guided camera capture.
- SPEC-CAPTURE-004 — Pursuit validation.
- SPEC-CAPTURE-005 — Deterministic image processing.

### 14.4 Analysis

- SPEC-ANALYSIS-001 — Measurement normalization and calculations.
- SPEC-ANALYSIS-002 — Quality rules and uncertainty.
- SPEC-ANALYSIS-003 — Charts, reports, and machine-readable exports.
- SPEC-ANALYSIS-004 — Comparison database and compatibility.
- SPEC-ANALYSIS-005 — Editorial evidence and game-scene registry.

### 14.5 Cross-cutting and HDR

- SPEC-X-001 — Versioning and compatibility.
- SPEC-X-002 — Errors, logging, and diagnostics.
- SPEC-X-003 — Private-lab security.
- SPEC-X-004 — Controlled-state restoration.
- SPEC-X-005 — Capability registry.
- SPEC-HDR-001 — HDR signal path.
- SPEC-HDR-002 — HDR measurement and analysis.

### 14.6 References

- REF-MEAS-001 — SDR measurement definitions and patch sequence.
- REF-PATTERN-001 — Inspection and pursuit pattern catalog.
- REF-EQUIP-001 — Qualified equipment and calibration records.
- REF-OUTPUT-001 — Publishing formats and visual tokens.
- REF-THRESHOLD-001 — Editorial thresholds and uncertainty policy.
- REF-HDR-001 — HDR patterns, windows, and qualification evidence.

## 15. Qualification and acceptance

Software build success is necessary but does not complete a deliverable that requires physical evidence.

### 15.1 Automated acceptance

Each implementation increment must include applicable:

- Unit tests.
- Protocol compatibility tests.
- Schema migration tests.
- Golden data and calculation tests.
- Renderer conformance tests.
- Fault-injection tests.
- Deterministic output snapshots.
- Reproducible Windows and Android ARM64 builds.

### 15.2 Physical qualification

Physical qualification records device, panel orientation, OS and firmware, meter serial and correction, ColourSpace version, renderer version, protocol hash, equipment profile, environment, operator, raw evidence hashes, and all deviations.

The Android qualification matrix contains one LCD and one OLED and collectively covers native landscape and native portrait. The full SDR flow includes default and best modes, brightness, uniformity, inspection, pursuit, disconnect, restart, and interruption recovery.

Capture qualification covers slider-speed repeatability, sync-track validity, exposure planning, and deterministic processing. Later clients and HDR use their own matrices.

### 15.3 Publishability gate

A result is publishable only when:

1. Required blocks are accepted.
2. Required source evidence is present and hash-verified.
3. Software, protocol, equipment, and correction versions are recorded.
4. Required state verification and restoration evidence is complete.
5. Overrides and retakes are resolved and visible.
6. Every generated claim links to evidence and calculation provenance.
7. Cross-device comparisons pass compatibility checks.
8. The measurement lies above the supported uncertainty floor for the stated claim.

## 16. Key decisions and rejected alternatives

### 16.1 Shared Rust core with selective native renderers

Chosen because durable workflow, protocol, persistence, and analysis benefit from one implementation, while exact display presentation needs platform-native control.

Rejected: Flutter for every renderer. It would simplify UI sharing but adds an uncontrolled abstraction to Linux ARM64 and exact measurement surfaces.

### 16.2 ColourSpace DPS as an adapter-backed engine

Chosen because the owned Calibrite meter is supported, ColourSpace provides measurement workflows, and DPS is economically appropriate.

Rejected: brittle UI automation. It would convert visual layout changes into measurement risk.

Deferred: a fully automated replacement engine. The adapter boundary preserves that option after meter support and validation are proven.

### 16.3 SQLite plus immutable artifacts

Chosen because structured recovery and queries belong in a database, while camera originals, measurement exports, logs, and reports need durable file identity.

Rejected: database-only binary storage and folder-only state. Each makes either evidence handling or transactional recovery worse.

### 16.4 Android first

Chosen because Android handhelds provide a controlled initial device surface, ADB evidence, and meaningful LCD/OLED coverage. Android 11 is the minimum supported OS, reducing compatibility branches while covering relevant devices.

### 16.5 Guided equipment operation

Chosen because neither the NEEWER slider nor Fujifilm camera exposes a sufficiently documented, stable control API for the required workflow.

Rejected: reverse engineering BLE or automating undocumented camera behavior in version 1. Both increase maintenance and could silently corrupt capture timing.

### 16.6 Separate SDR and HDR programs

Chosen because SDR comparability is the baseline and HDR requires proof of signal format, transfer function, operating-system state, and renderer behavior.

Rejected: visually discussing HDR while publishing unverified EOTF or color-volume numbers.

## 17. Principal risks and mitigations

| Risk | Mitigation |
|---|---|
| ColourSpace network details are customer-only | Keep a strict adapter interface; implement wire behavior only from owner-supplied documentation |
| Android OEM settings differ | Capability-driven control, observed verification, explicit override, and restoration evidence |
| Colorimeter spectral mismatch | Record correction, flag generic corrections, avoid claims below meaningful uncertainty, compare with the same meter policy |
| OLED output changes with time and area | Fixed stabilization, timed readings, window matrix, drift checks, and retakes |
| Renderer or compositor alters values | Native surfaces, capability telemetry, conformance patterns, and physical cross-checks |
| Slider speed differs from the app setting | Physical calibration profile and repeatability qualification |
| Camera processing biases comparisons | Immutable RAW, fixed deterministic pipeline, and prohibited enhancement classes |
| Session interruption leaves device modified | Durable state, safe blank, bounded leases, restart confirmation, and verified restore |
| Historical results become incomparable | Immutable protocols, semantic compatibility rules, anchors, and explicit methodology versions |
| Automation hides operator mistakes | Human gates, visible checklists, evidence previews, and reasoned acceptance or retake |

## 18. Documentation and implementation sequence

After this umbrella design is approved in the repository:

1. Create the documentation index, product contract, templates, conventions, architecture references, and ADRs.
2. Write the governing specifications in dependency order, beginning with core state, persistence, protocol, compatibility, diagnostics, and security.
3. Write delivery documents and implementation slices for Foundation and SDR Lab Core.
4. Produce an executable implementation plan with exact file boundaries, tests, verification commands, and review checkpoints.
5. Implement only from approved specifications and plans.
6. Add later deliverables only when their dependencies and physical qualification equipment are available.

The customer-only ColourSpace Integration Protocol is a required external input before the real network adapter is implemented. Its absence does not block foundation, simulation, Android rendering, persistence, capture planning, or analysis work.
