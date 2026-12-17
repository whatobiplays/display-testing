# Official TestUFO Webpage for Version 1 Pursuit Ghosting

**Document ID:** ADR-015  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-12-01  
**Depends On:** ADR-003, ADR-012, ADR-014, DESIGN-001  
**Supersedes:** ADR-014  
**Superseded By:** None

## 1. Context

ADR-014 selected one TestUFO-compatible pursuit pattern and five technically valid captures per refresh-rate/method group, but assumed a locally authored and hashed Android renderer. The owner clarified that **the actual Blur Busters webpage**, `https://testufo.com/ghosting`, is the required v1 test. Producing an in-app clone would add implementation and method-fidelity risk without serving the v1 goal.

Unlike a managed native renderer, a third-party live website and browser have their own release cadence, frame scheduling, content, permissions, and lifecycle. The lab cannot honestly claim to know the website's source hash or directly attest to its presentation timestamps through the native rendering protocol.

## 2. Alternatives Considered

1. **Local TestUFO-compatible clone in v1 (ADR-014):** deterministic and potentially offline, but duplicates a third-party test and creates validation/fidelity work. Rejected for v1.
2. **Frozen copy of the website:** improves repeatability but would not run the actual live official test, raises licensing/maintenance questions, and conflicts with owner intent. Rejected.
3. **Official webpage in a supported browser on the handheld:** meets the owner's required stimulus, but introduces browser/website provenance and VSYNC qualification requirements. Selected.

## 3. Decision

Version 1 uses the **live official `https://testufo.com/ghosting` page** on the handheld being measured. The standard profile uses the site's **Classic UFO graphics at 960 pixels/second**, an enabled Pursuit Camera Sync Track, documented UFO spacing and backdrop, full-screen display at **verified 1:1 physical/native pixel scale**, and verified actual site-reported timing/scaling. Before the slider plan, check the same browser with `https://testufo.com/resolution` for `1:1 Display Native`, green `Scale: 100.000%`, no scaling artifacts and matching fullscreen panel resolution; reconfirm the effective 1:1 scale after navigating to Ghosting. Other or unverified scales are unsupported in standard v1, not merely recorded caveats. The default Android browser is **Google Chrome**, launched as a separate external browser application, preferably through a supported, verified Android URL intent targeting Chrome. Operator-guided fullscreen and website configuration and independent timing/scale verification remain required; a successful intent dispatch alone proves none of them. Other browsers require separate browser/device/refresh-rate physical qualification before quantitative use. Do **not** embed the page in Android WebView for v1: its frame pacing and high-refresh operation have not been independently qualified. The host guides site configuration and records observed evidence; no native reproduction, asset mirroring, frozen page, screen-coordinate automation, or presumed DOM API is authorized. A local implementation is at most an *optional v2 exploration* and is neither committed nor part of v1 acceptance.

Continue ADR-014's **single required pattern**, but **ADR-016 amends its original five-capture quota**: the active v1 minimum is **one technically valid pursuit image** per required refresh rate and qualified pursuit method/configuration, with no fixed number of physical passes. A valid exposure may be from one shot or a burst; assess validity independently for each image. Invalid and unresolved marginal images do not count, and operator-approved retakes remain unbounded. Separate physical rig repeatability qualification is required. When the browser/website cannot provide adequate timing/configuration evidence, do not issue a qualified quantitative pursuit result; suitable captures may still support clearly labeled qualitative observations. When several images are technically `Valid`, **ADR-017** selects the first in corroborated actual acquisition order (lowest stable `CaptureId` on a verified-ordinal tie); this closes the former multi-image representative-selection gate without changing website, browser, and physical method qualification requirements.

## 4. External Presentation and Trust Boundary

During a v1 external-web pursuit interval the device browser, not the lab's native renderer, owns visible output. The host must authorize the handoff, release/expire any managed render lease, verify the prior native output is inactive, and record external browser ownership and foreground/browser configuration before camera acquisition. Do not claim the browser holds an authenticated lab render lease or emits native `Presented` receipts. Android client backgrounding for this *explicitly approved* handoff is not itself evidence of a lost physical capture; ordinary unexpected backgrounding remains fail-closed. Device state and render ownership are reconciled when returning to instrumented native blocks. The session remains single-flight; no overlapping native render operation is allowed. Prefer a verified external Chrome launch through a supported Android URL intent (`com.android.chrome` when present and package identity is verified), followed by operator-assisted fullscreen/site setup. If Chrome is absent, cannot launch, cannot display the required track, or fails refresh/timing/scale qualification, mark the combination unsupported for quantitative v1 pursuit. An alternate browser is not an automatic fallback: it requires its own separately recorded physical qualification. Intent success never implies browser page control or qualification.

The website is an intentional third-party **outbound network dependency**, distinct from a cloud service, public listener, automatic upload, or analytics implemented by Display Testing. The operator must be informed of third-party site access and permitted to cancel. The project does not extract arbitrary page credentials, bypass content controls, or mirror protected assets.

## 5. Provenance, Qualification and Failure Modes

Capture session/device, original URL, observation time, browser package/version, user-selected page settings including graphics/speed/spacing/sync track/background, fullscreen/scaling state, site version or build *if observable*, site-reported FPS/Hz/px/s and sync/warning status, ADB-observed display mode if available, operator confirmations, and photo/screenshot evidence hashes. A URL is **not** a content hash and an unexposed live-site build must be recorded as unknown, never invented. Retained image hashes prove captured evidence, not the website's code identity.

Demand physically verified motion presentation, synchronized browser frame rate matching the intended refresh rate, **verified 1:1 physical-pixel scale** and Classic 960 physical px/s motion, and qualified camera/slider sync-track results. Never compute slider speed from an unconverted web/CSS-pixel count; fail the standard-method plan before moving the rig if effective scale is unverified or not 1:1. If a browser is capped at 60 fps on a 120 Hz panel, stutters, cannot show the required track/settings, a live page changes incompatibly, HTTPS is unavailable, or the operator cannot verify the page, fail the quantitative gate for that group. Never silently substitute a native clone, offline mock, alternate domain, or another method. Preset/site/browser differences enter per-metric compatibility decisions. A full session can still export independently accepted non-pursuit findings as a clearly partial result.

## 6. Rationale

Using the official stimulus eliminates unapproved reproduction work and aligns the measured visual test with the owner's actual review practice. Its changing browser and remote implementation make explicit provenance and physical qualification more important, not less. The trade-off is accepted for v1; later local rendering is a new, optional design decision requiring independent review.

## 7. Consequences

- Replace every v1 `pursuit-ghosting-sync` **local-renderer** mandate with the external `testufo-ghosting-web` method identity and the official URL; version `1` means *our methodology version*, not a pinned remote page version.
- Keep native SurfaceView/EGL for ColourSpace SDR patches and local inspection patterns; do not require an in-app pursuit clone for PHASE-002/003.
- Add an auditable browser-presented capture interval and recovery/lease transition to the Android/client host contracts. Do not claim native patch timing receipts during browser presentation.
- Preserve qualification tests for missing Chrome, failed explicit Chrome URL intent, wrong/default-handler resolution, unsupported browsers, incomplete evidence, **1:1 native-pixel preflight and Ghosting-page scale recheck**, high-refresh cap, load failure, external navigation, out-of-sync animation, app switch, and return to native rendering. No silent WebView, Chrome Custom Tab, native clone, or alternate-browser fallback.
- ADR-014 remains as historical rationale for one pattern and the **former** five-valid-capture rule. ADR-016 expressly replaces that count with a minimum of one valid image while preserving external TestUFO, independent physical qualification and all evidence safeguards. No runtime code, fixture, or physical qualification is completed by this ADR.

## 8. References

- [ADR-014 (superseded)](adr-014-one-qualified-pursuit-pattern.md)
- [ADR-016 (revised image minimum)](adr-016-one-technically-valid-pursuit-image.md)
- [ADR-017 (approved representative selection)](adr-017-first-valid-pursuit-acquisition.md)
- [REF-PATTERN-001](../reference/ref-pattern-001-pattern-catalog.md)
- [SPEC-CLIENT-003](../specifications/clients/spec-client-003-android-lifecycle-capabilities-and-adb-control.md)
- [SPEC-CAPTURE-004](../specifications/capture/spec-capture-004-pursuit-validation.md)
- [Official TestUFO Ghosting](https://testufo.com/ghosting)
- [Blur Busters pursuit-camera guide](https://blurbusters.com/motion-tests/pursuit-camera/)
