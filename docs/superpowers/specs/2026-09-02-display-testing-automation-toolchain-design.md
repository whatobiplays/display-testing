# Display Testing Automation Toolchain — Umbrella Design

**Document ID:** DESIGN-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-12-01  
**Depends On:** Approved handheld display-quality methodology  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

This document defines the product architecture, delivery boundaries, governing specifications, qualification evidence, and staged implementation of the Display Testing automation toolchain.

The toolchain supports repeatable LCD and OLED testing for PC and retro handhelds. Its first production device client targets Android 11 or later. The Windows measurement host coordinates a Calibrite Display Pro HL, ColourSpace DPS, an Android display client, a Fujifilm X-T5, and a NEEWER ER1-80 motorized slider.

This is the umbrella design. It governs narrower subsystem specifications and implementation plans; it is not itself a substitute for those documents.

## 2. Product outcomes

The system must:

1. Automate repeatable SDR panel testing without a fixed total-session or hands-on time limit; preserve the full approved methodology and required physical gates.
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
- Guided use of the official TestUFO Ghosting webpage on the handheld for pursuit-camera planning, capture, ingestion, validation, and deterministic processing.
- Measurement normalization, calculations, charts, reports, comparison storage, and editorial evidence.
- Later Windows, Linux x86-64, and Linux ARM64 device clients.
- A separately qualified Windows HDR extension.

### 3.2 Explicitly excluded from version 1

- Reverse engineering the NEEWER slider's BLE protocol.
- Depending on an undocumented Fujifilm remote-control API.
- Fragile screen-coordinate or image-recognition automation of ColourSpace.
- Developing or shipping a local TestUFO clone, frozen website copy, or replacement UFO renderer in v1; a local renderer in v2 is only a possibility, not a committed deliverable.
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
- A 15-minute continuously-on display warm-up before measurement, repeated after screen-off, power cycling, or a material refresh/HDR timing-path change. Preset or brightness changes require their defined stabilization, not another full warm-up. This is not a fixed-duration session clock.

The system captures intended state, observed state, application evidence, verification evidence, and restoration evidence. Vendor restrictions are never hidden; a reasoned operator override is recorded when a setting cannot be controlled or verified.

### 4.2 Display-mode policy

The factory-default picture preset receives a complete measurement run. Every selectable preset receives a short screening at matched verified luminance: D65 white and full red, green, and blue primaries measured against sRGB/D65, with arithmetic mean ΔE2000 and uncertainty retained. Select an additional nondefault preset for a full run only when its advantage over factory default exceeds supported measurement uncertainty. If multiple nondefault presets tie for best while outperforming factory default, pick the first in the session-recorded device preset enumeration order, retain the tie set and uncertainty, and never claim that the selected preset is more accurate than its tied peers. A tie including factory default favors factory default. Presets whose luminance cannot be matched are not claimed more accurate by this rule. Screening alone cannot support a complete-mode accuracy claim. The workflow does not create a custom calibration profile.

### 4.3 Standard SDR matrix

Color and uniformity testing target 200 cd/m² (in tolerance: 196–204 cd/m²). If no stable setting is in tolerance, including coarse control steps or an insufficient maximum, use the nearest verified stable setting, report its actual luminance and out-of-tolerance status, and restrict comparisons requiring a matched 200 cd/m² condition.

The full color sequence contains 59 patches:

1. Eleven grayscale steps from 0 through 100 percent in 10-percent increments.
2. RGB and CMY saturation sweeps at 25, 50, 75, and 100 percent.
3. Twenty-four colors from an explicitly versioned ColorChecker Classic 24 reference dataset.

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

Version 1 uses the **actual live HTTPS webpage** `https://testufo.com/ghosting` in a supported browser running on the handheld, **not** an internally rendered UFO. The only required pursuit stimulus is its Ghosting test with Pursuit Camera Sync Track enabled and **Classic UFO graphics at 960 physically mapped display pixels/second, verified at 1:1 native display pixels**; the moving-photo/MPRT pattern is not required. The lab method ID is `testufo-ghosting-web` v1; it versions **our test protocol**, not the evolving remote website. Record website URL, observation time and visible version if available, browser version, rendered fullscreen/scaling state, background, UFO spacing, graphics selection, sync-track state, site-reported FPS/refresh/speed and any warnings, and device/camera evidence. A live third-party page has no guaranteed source content hash; do not invent one. The standard matrix targets 60 Hz and maximum native refresh where supported. Before any slider plan, verify the **same browser's** native-resolution test (`https://testufo.com/resolution`), `Pixel Scale: 1:1 Display Native`, `Scale: 100.000%`, no scaling artifacts, and fullscreen resolution matching the panel. Reconfirm that 1:1 scale still holds on Ghosting; non-1:1 or unverified scale is not supported in the standard v1 method. Browser timing/VSYNC, display mode, and camera/slider validation must physically qualify each rate. A local clone is an optional, uncommitted v2 exploration. See ADR-015.

Slider speed is calculated as:

$$
v_{slider} = \frac{v_{pattern} \times w_{active}}{r_x}
$$

where slider speed is in millimeters per second, pattern speed is **verified physical panel pixels per second at 1:1 web pixel mapping** (never unconverted CSS pixels), active panel width is in millimeters, and horizontal resolution is in **physical display pixels**. Non-1:1 scaling requires a separately versioned future method rather than silently using this equation.

The target exposure spans four refreshes:

$$
t_{exposure} = \frac{4}{f_{refresh}}
$$

For each required refresh rate and qualified `testufo-ghosting-web` v1 method/configuration group, the operator must obtain **at least one independently evaluated, technically `Valid` pursuit image**. There is no fixed number of physical passes; a single exposure or a valid frame from a burst in one pass can satisfy the image-count requirement. Invalid or unresolved marginal exposures never count. If no image is technically valid, that group's pursuit evidence is quantitatively incomplete; independently supportable, labeled qualitative observations may still be reported. Additional images or physical passes are required only when technical validation fails, interpretation remains ambiguous, or another defined measurement/qualification procedure justifies them; every new physical acquisition attempt requires operator authorization. The validator rejects broken, slanted, or inconsistent synchronization tracks against physically calibrated, versioned thresholds. **Rig repeatability is separately physically qualified across repeated movements** and is not inferred from the number of device images. A rig without qualified thresholds may produce only labeled qualitative observations, never quantitative cross-device claims. Technical validity is independent of displayed panel quality: one valid image can document visible ghosting/overshoot at that condition, but cannot prove ghosting's absence across all conditions or estimate repeatability/statistical variability. Select the **first technically `Valid` original in verified exposure acquisition order** within a finalized group, regardless of pass count; with several valid images choose the lowest recorded acquisition ordinal and use the lowest canonical `CaptureId` only to resolve genuinely equal ordinals (ADR-017). A sole valid original selects itself. Freeze the entire eligible candidate set, image identities/hashes, validator outcomes and corroborated camera exposure sequence. Do not substitute import/validation order, apparent blur, sharpness, or a median. If acquisition order is missing or contradictory, automatic selection is blocked until operator evidence reconciliation. Later source or validator changes produce a new derived result, not a replacement for accepted evidence. Retain original source images needed for accepted findings or an approved selection and retain compact audit of rejected attempts while discarding invalid managed bytes only after durable disposition and reference checks under ADR-012. ADR-016 records the count and rationale.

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

The Windows host is always present during an instrumented test. The operator app invokes the lab core, which persists state and controls the device gateway. ColourSpace reads the meter and can temporarily own the client native renderer through the measurement adapter. During the v1 pursuit block, the operator authorizes handoff to the **actual official TestUFO webpage in a foreground handheld browser**, with native output lease relinquished and the browser observed separately. Capture and analysis consume evidence without mutating accepted raw data.

### 5.3 Rendering ownership invariant

Exactly one display authority is permitted at a time:

- Lab Core under an authenticated native render lease for native preflight/inspection;
- ColourSpace under a transferred authenticated native render lease during an instrumented SDR measurement block; or
- **External browser presentation** of official `https://testufo.com/ghosting` during an explicitly operator-authorized pursuit interval, with **no native lease active**.

Only native rendering is represented by authenticated session-bound render leases. The independent browser has no lab protocol lease or native `Presented` receipt; its URL, configuration, frame-rate/refresh evidence and stop/return are observed and durably attributed separately. Native ownership must be released and verified before the browser comes foreground; external output must stop and device state be reverified before native measurement resumes. Conflicting, expired, duplicate, out-of-order, and stale native commands are rejected and logged. A native lease expiry causes a native safe blank, **not** a guarantee that an external webpage has been closed. Browser stop failure requires manual reconciliation.

Only one lab session is active at a time across **all processes opening the configured canonical lab/store**; nonblocking OS ownership guards on the database and artifact root must succeed before migration or crash recovery. Within the owner, measurement, capture, analysis, and output jobs execute serially. Safety, lease expiry, cancellation, event reception, and UI responsiveness are never blocked by the work queue.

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

A nonterminal active state may pause, abort, or fail with durable recovery and cleanup. **During normal execution**, `NeedsRetake` follows `RejectBlock` from `ValidatingBlock`, after rejection evidence and attempt audit are committed. **Interruption recovery is the explicit exception:** `Paused -> Reconfirm -> NeedsRetake` either restores an already-pending retake requirement or follows an interrupted `RunningBlock` with incomplete physical evidence **only after** its existing attempt receives a durable `Interrupted` disposition and auditable reason. In both cases preserve the exact block/attempt and predecessor identity; the next physical attempt still requires a separately authorized `CreateRetake` that creates a new linked attempt. `Reconfirm` never unconditionally returns to `Ready`: complete retained evidence may resume software-only `ValidatingBlock` work on the same attempt, unfinished reconfiguration stays pending, and `Ready` is legal only when no prior obligation would be bypassed. Accepted blocks return to `Ready`; `AwaitingReconfiguration` occurs only when a subsequent block actually needs a verified preset, timing, or controlled-state change, followed by an explicit readiness confirmation. SPEC-CORE-002 §7 defines the authoritative transition and recovery guards.

A process restart reconstructs durable state but never silently resumes screen output, device control, camera capture, or measurement. The operator must reconfirm physical and device state before resuming.

A previous device's `Blocked` restoration may be explicitly deferred so another device can be tested only after the previous render lease/transport ownership is released or expired and all shared instruments and capture equipment are verified safe. The previous device remains unrestored and retryable; a later reconnect requires state reconciliation and never silently resumes physical work.

### 6.2 Standard flow

1. Create a session from an immutable protocol version.
2. Discover and authenticate the Android client.
3. Query display and operating-system capabilities.
4. Snapshot controlled device state.
5. Apply requested state and verify the observed result through ADB and client telemetry.
6. Run range, resolution, refresh, stability, and adaptive-output preflight.
7. Acquire the 200-nit operating point with bounded brightness search.
8. Generate the ColourSpace patch configuration and block manifest.
9. Require one explicit operator authorization for every independently started ColourSpace measurement run, including retakes and restarts.
10. Transfer the render lease to ColourSpace.
11. Record client presentation acknowledgements while ColourSpace records measurements.
12. Import, correlate, and validate both evidence streams.
13. Accept the block or request the smallest valid retake; every new physical measurement/capture attempt requires a fresh explicit operator authorization. Retake requests do not auto-start physical work.
14. Continue through default, preset screening, best mode, brightness, and local inspection work; for pursuit explicitly release native output authority, guide the live official TestUFO browser setup, verify URL/Classic 960 speed/sync track/fullscreen/FPS-vs-refresh, and collect operator-authorized physical captures. Reverify device state and native ownership after leaving the browser.
15. Restore captured device state and verify restoration.
16. Generate derived metrics and publication assets from accepted immutable evidence.
17. Close the session only when required qualification and traceability checks pass.

### 6.3 Failure behavior

- Network loss pauses an active managed-renderer block and safely blanks that native surface; external TestUFO site load/network loss instead invalidates the browser pursuit interval and demands observed browser stop/manual reconciliation, not a fictional native blank receipt.
- A managed renderer's command-log or presentation-log mismatch invalidates its block. A browser pursuit block has **no** managed presentation receipts: its separate page/browser configuration, FPS/refresh, operator, and camera sync-track evidence must validate independently.
- Duplicate imports are idempotent when bytes match; conflicting duplicates are quarantined.
- Device-state verification failures allow documented procedural overrides only where the resulting evidence remains technically valid; critical presentation, clock, meter, or measurement-validity gates cannot be waived into quantitative acceptance.
- Sensor movement, excessive drift, mistimed patches, or display-setting changes produce a retake request, never an automatic new measurement or capture.
- Beginning-to-end white drift above 3 percent or white-point drift above 1 ΔE2000 produces a retake.
- New physical attempts require explicit operator approval and fresh attempt IDs. Idempotent network command retransmission does not count as a physical retake. No fixed attempt-count ceiling is imposed; the operator may stop and publish an explicitly partial accepted result set.
- Rejected attempts retain immutable identifiers, validator measurements, reasons, hashes where available, and byte-disposition audit; invalid managed camera originals may be discarded only after final rejection and reference checks. Accepted originals and valid images used in representative selection remain immutable.
- An accepted finding can appear in an explicitly partial export when its claim resolves to valid evidence, protocol version, software versions, equipment profile, and transformation history. Incomplete session work and unresolved restoration remain visible; they do not become a fully qualified SDR evaluation.

## 7. Durable data and artifacts

### 7.1 Runtime entities

| Entity | Purpose |
|---|---|
| Device | Stable hardware identity and descriptive metadata |
| Protocol | Immutable test definition after first use |
| Session | One device evaluation under a fixed test protocol and documented system baseline |
| ModeRun | One picture-preset screening or full run, attributable within the session |
| Block | Smallest independently runnable and retakable unit |
| Attempt | One durable execution and disposition record; rejected camera bytes may be discarded while audit and retake links remain |
| CapabilitySnapshot | Observed display, OS, transport, and renderer capabilities |
| Artifact | Content-addressed evidence or generated output with provenance |
| Finding | Computed or observed result linked to evidence |
| Override | Explicit operator decision with reason, scope, and author |

Implementation planning terms do not appear in runtime entities, API types, storage tables, file formats, or artifact paths.

### 7.2 Canonical artifact layout

Content-addressed binary bytes live in one global blob store; session folders contain links/manifests and session-specific provenance, not duplicate authoritative byte copies. Rejected-camera staging is temporary and may be deleted only after a durable disposition; managed deletion never touches camera-card or operator source files.

```text
blobs/<hash-prefix>/<content-hash>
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

Retained source and accepted evidence bytes are immutable and content-addressed. Rejected camera attempts keep append-only compact audit records even if their invalid staged bytes are removed under ADR-012. Derived material is reproducible from retained accepted inputs and may be regenerated. The manifest records device and panel identification, OS and firmware, display mode, resolution, refresh, VRR, brightness, measured luminance, meter serial and correction, software versions, patch-list hash, ambient conditions, overrides, exclusions, and retake reasons.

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

Each **native render** command carries session ID, block ID, monotonic sequence number, RGB value, bit depth, geometry, refresh expectation, stabilization interval, and expiry. Each native acknowledgement carries the applied surface format, active display mode, presentation timestamp, and whether presentation was synchronized to vertical refresh. The external TestUFO webpage does not speak this protocol; a host-held operator gate and browser/ADB/camera evidence record its separate presentation interval.

### 8.2 Security

- Pairing uses a one-time exchange that establishes a per-device secret.
- Subsequent control traffic is authenticated.
- Render leases expire and are scoped to a session.
- Stale sessions and replayed commands are rejected.
- ADB-reversed or forwarded transport is preferred; explicitly enabled local-network transport is the fallback.
- Secrets are redacted from logs and never written into shareable reports.
- The product has no remote account, telemetry collector, or public control endpoint. The official TestUFO webpage is a **deliberate third-party outbound HTTPS dependency** for v1 pursuit, disclosed before operator navigation; its own behavior is outside our control.

## 9. Android-first client

### 9.1 Platform contract

- Minimum OS: Android 11, API 30.
- Initial ABI: arm64-v8a.
- Application ID: `com.whatobiplays.displaytesting.client`.
- Flutter owns pairing, connection, permissions guidance, and status.
- A native SurfaceView with EGL/OpenGL ES owns exact **instrumented SDR patch** and local inspection-pattern rendering. A separate, explicitly authorized external-browser presentation interval displays the official TestUFO page for v1 Ghosting pursuit.
- The Android client and ADB helper report physical display modes, logical and native geometry, refresh modes, color modes, orientation, density, insets, compositor-visible state, and controllable power or brightness settings.

### 9.2 Exact renderer

The renderer must:

- Present untagged SDR values without applying an application ICC transform.
- Support full-field and configurable window patches.
- Support at least 8-bit full-range RGB.
- Synchronize state changes to vertical refresh.
- Report the actual selected display mode and surface format.
- Render locally owned inspection patterns from versioned definitions. Pursuit Ghosting v1 is instead displayed by the external TestUFO webpage through an operator-authorized browser interval; no native patch/pattern receipt is invented for its output.
- Exclude navigation bars, status bars, cutouts, and overlays from the active test area.
- Remain deterministic across orientation, lifecycle interruptions, and reconnects.
- Enter a neutral safe state on lease loss.

Pixel output is qualified with screenshots only for geometry and command correspondence; screenshots do not prove emitted light or bypassed display processing.

### 9.3 Controlled-state automation

ADB is used for installation, launch, transport setup, state capture, supported setting changes, and independent evidence. State changes are bounded to the active session and restored on clean completion, abort, and recoverable restart.

Vendor restrictions are captured as capabilities. The system never reports a setting as disabled merely because it requested the change; it records observed verification.

### 9.4 200-nit acquisition

The operator starts a ColourSpace luminance reading while the system performs a bounded search over brightness settings. Stop when a stable setting reaches 196–204 cd/m², or when all bounded feasible settings are exhausted; choose the closest verified stable setting if none falls in range. Record each attempted setting, reading, wait interval, and observed device state as compact audit evidence, not necessarily a retained binary artifact. Always preserve the actual operating luminance and out-of-tolerance label when applicable.

### 9.5 ColourSpace integration dependency

The exact network adapter must be implemented from Light Illusion's customer-only Integration Protocol documentation supplied by the repository owner. Until that specification is available, the codebase may include the adapter interface, simulator, fixtures, generated configuration, watched-folder import, and validation logic, but must not invent undocumented wire behavior.

ColourSpace DPS remains the version-1 measurement engine. Require a durable operator-start authorization per independent measurement run; protocol variation and retakes determine the count. Pattern-generator control, engine measurement initiation, and result ingestion are separately qualified capabilities. Simulated operation, package preparation, and supported file import remain available without the owner-supplied private integration protocol; unverified real network behavior is blocked.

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

Camera originals that support accepted analysis remain unchanged and immutable; temporary invalid camera candidates are eligible for audited removal only under ADR-012, without modifying operator source folders. Processing uses a recorded fixed demosaic and color pipeline. It must not apply sharpening, denoising, motion deblurring, generative reconstruction, or selective cleanup to the panel area. Compared devices use identical crop, scale, exposure-normalization, and export policies.

Automated pursuit validation must report confidence, the physically calibrated method/threshold versions, and rejection reasons. Preserve review overlays supporting accepted results; invalid candidate overlays may be disposed with invalid image bytes after retaining a compact rejection audit. Marginal captures require operator acceptance or retake rather than silent selection, and an operator decision cannot turn an unqualified capture method into a quantitative one.

## 11. Analysis and publishing

### 11.1 Computed results

The analysis service computes:

- xyY, correlated color temperature, and Δuv.
- White-point, grayscale, and color ΔE2000.
- Primary sRGB/D65 accuracy against the sRGB transfer function using CIE 1931 2° and ΔE2000, with explicit ColorChecker Classic 24 references.
- Gamma tracking against 2.2 as a separate metric, never the reference for primary sRGB accuracy.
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
| Average ΔE2000 | ≤ 1.5 | >1.5 to ≤3.0 | > 3.0 |
| Maximum ΔE2000 | ≤ 3 | >3 to ≤5 | > 5 |
| sRGB coverage | ≥ 99% | ≥95% to <99% | < 95% |
| White-point error from D65 | ≤ 2 ΔE | >2 to ≤4 ΔE | > 4 ΔE |
| Maximum luminance deviation | ≤ 10% | >10% to ≤20% | > 20% |
| Maximum uniformity color error | ≤ 2 ΔE | >2 to ≤4 ΔE | > 4 ΔE |
| LCD sequential contrast | ≥ 1500:1 | ≥1000:1 to <1500:1 | < 1000:1 |
| Minimum white luminance | ≤ 5 nits | >5 to ≤10 nits | > 10 nits |

These are WhatObiPlays editorial classifications, not an industry certification. Maximum brightness is reported contextually with reflections and intended use. The system does not calculate a combined screen score.

### 11.3 Outputs

A fully qualified SDR session can produce the complete output set below. Incomplete sessions may export accepted results as explicitly partial bundles, omitting unsupported axes and identifying missing blocks, caveats, and restoration state:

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
6. Windows operator workflow for variable per-measurement-run manual gates.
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
7. Local inspection patterns and an authorized, separately qualified handoff to the official TestUFO Ghosting webpage (not a locally rendered pursuit pattern).
8. Android device and instrumented SDR qualification on one LCD and one OLED, covering native-landscape and native-portrait panels and interruption scenarios. Physical pursuit-camera qualification is part of PHASE-003.

### 13.4 PHASE-003 — Pursuit and Inspection Capture

Purpose: automate repeatable evidence capture around the owned camera and slider.

Deliverables:

1. Versioned equipment profiles.
2. Slider-speed calibration and repeatability evidence.
3. Pursuit plan and exposure calculator.
4. Guided camera and slider capture workflow.
5. Static inspection shot plans.
6. Sync-track validation and operator-authorized retake logic, requiring at least **one technically valid** official Ghosting-pattern image per refresh-rate/qualified-method group with no fixed number of passes; rig repeatability is physically qualified separately (ADR-016).
7. Deterministic ingest and image processing.
8. Physical pursuit-camera qualification using the actual official TestUFO Ghosting website in a verified handheld browser at 60 Hz and at least one higher refresh rate, completing integrated SDR capture qualification only after browser/VSYNC and rig evidence pass.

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

Physical qualification records device, panel orientation, OS and firmware, meter serial and correction, ColourSpace version, native renderer version where applicable, protocol hash, equipment profile, environment, operator, raw evidence hashes, and all deviations. External pursuit additionally records TestUFO URL, observable site version if available (otherwise unknown), browser/version, selected settings, page-displayed FPS/refresh/speed/warnings, scaling/fullscreen, device mode observations, and independent photo/rig synchronization; no remote source-code hash or native receipt is invented.

The Android qualification matrix contains one LCD and one OLED and collectively covers native landscape and native portrait. PHASE-002 qualifies instrumented SDR work, default and best picture presets, brightness, uniformity, inspection-pattern rendering, disconnect, restart, and interruption recovery. PHASE-003 adds **live official TestUFO browser** and physical pursuit-camera qualification to complete the integrated SDR capture flow.

Capture qualification covers slider-speed repeatability, sync-track validity, exposure planning, and deterministic processing. Later clients and HDR use their own matrices.

### 15.3 Publishability gate

A **fully qualified SDR evaluation** is publishable only when:

1. Required blocks are accepted.
2. Required source evidence is present and hash-verified.
3. Software, protocol, equipment, and correction versions are recorded.
4. Required state verification and restoration evidence is complete.
5. Overrides and retakes are resolved and visible.
6. Every generated claim links to evidence and calculation provenance.
7. Cross-device comparisons pass compatibility checks.
8. The measurement lies above the supported uncertainty floor for the stated claim.

An **explicitly partial report** may be exported without satisfying every full-evaluation requirement, but each included metric must independently pass technical validity, retained-evidence integrity, and method/uncertainty checks. Partial exports identify absent blocks, affected axes, unresolved cleanup, and restrictions; they cannot claim full SDR qualification. Metric-level comparisons are permitted only on individually compatible axes.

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
