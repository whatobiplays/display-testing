# Pattern Catalog

**Document ID:** REF-PATTERN-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-12-01  
**Depends On:** DESIGN-001, REF-MEAS-001, ADR-015, ADR-016  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the canonical pattern catalog used by specifications, tests, and reports.

## 2. Canonical Definitions

1. Full-field and configurable-window RGB patches.
2. Gray fields: 5, 10, 50, and 100 percent.
3. Full red, green, blue, white, and black.
4. Smooth grayscale and color gradients.
5. Black/white checkerboard.
6. **Primary v1 pursuit stimulus:** the **actual** HTTPS webpage `https://testufo.com/ghosting` by Blur Busters, opened on the handheld in **external Google Chrome by default**, with any other browser separately physically qualified; Pursuit Camera Sync Track enabled. The lab method ID `testufo-ghosting-web` v1 denotes the protocol's web-stimulus requirements, **not** a locally rendered image, verified remote source hash, or immutable TestUFO build. The standard site configuration is Classic UFO graphics at **960 physical display pixels/s**, full-screen presentation at **verified 1:1 native pixel scale**, recorded spacing/background, and observed frame-rate/refresh synchronization.
7. Moving-photo/MPRT pattern: catalogued optional alternative, **not** scheduled or required for the v1 quantitative pursuit matrix. Locally reimplementing the UFO test is not planned for v1 and is an uncommitted, optional v2 possibility requiring a new decision.
8. 240p Test Suite inspection references.
9. Game scenes: Ori and the Will of the Wisps; Persona 5 Royal; Sonic X Shadow Generations; Sonic Advance 2; Super Metroid unpowered Wrecked Ship.

## 3. Normalization Rules

Locally rendered SDR/inspection patterns resolve in physical active pixels with explicit color codes and geometry. **Pursuit is the exception:** v1 schedules the live `https://testufo.com/ghosting` page through method `testufo-ghosting-web` v1, not a native rendering command. Browser configuration requires verified external Chrome identity/version by default (other browsers separately physically qualified), **verified 1:1 native physical-pixel mapping** (as checked with TestUFO's resolution/settings page and reconfirmed on Ghosting), Classic 960 physical px/s graphics, sync track on, spacing/background, operator-guided fullscreen state, and an observed browser frame rate synchronized with the intended display refresh. Android WebView/Custom Tab is not an implicitly qualified substitute. The normative matrix requires **at least one technically valid original pursuit image** at each required refresh-rate/qualified-method pairing, with **no fixed physical-pass count** (ADR-016). A qualifying image may come from a single shot or a burst, but each must pass its own synchronization validation. Invalid/unresolved marginal captures never count; **zero valid images** means quantitatively incomplete by image count, while one valid image removes only the count blocker. Rig repeatability, browser timing and the quantitative analysis/uncertainty profile require independent qualification; suitable qualitative observations may be separately disclosed. When several valid photos exist, the approved **ADR-017** representative is the first in verified actual acquisition order, using canonical `CaptureId` only to break an equal-ordinal tie; never choose by panel appearance, file import or validation order. Any other speed or stimulus requires a separately reviewed and qualified method; never silently retune the page or change to Deluxe 1920 px/s.

## 4. Compatibility and Versioning

Immutable locally owned pattern IDs/versions/content hashes remain authoritative for native rendering. The **live external webpage cannot be represented by a claimed immutable source hash**. For its separate method, record exact origin/URL, method version, observation date, any independently observable page version, full configuration, browser and OS version, visible FPS/Hz/sync/scaling diagnostics, observed display mode, and hashed camera/screenshot evidence. Compatibility must account for browser/page differences or unknown versions and may withhold comparison when required equivalence is unproven. Copyrighted game content is referenced by setup instructions, not stored. No TestUFO copying, asset packaging, or local reproduction is authorized for v1.

## 5. Validation Rules

Native-renderer golden tests validate only patterns we own. Official TestUFO browser use requires separate operator-visible configuration and physical VSYNC/pursuit-track qualification; a screenshot alone does not prove stable presentation. Test cases cover wrong URL/origin, Deluxe 1920 px/s instead of Classic 960, disabled sync track, nonnative/unknown pixel scale, zoom changes after resolution preflight, stalled/60-fps-capped high-refresh browser, transient browser interruption, site outage, and **one-valid-image** count gating. Zero valid images cannot qualify by count even after many invalid/marginal attempts; one `Valid` image meets count regardless of physical pass count, but does not override unqualified browser/rig/analysis evidence. Game scenes are qualitative and cannot replace the pursuit test.

## 6. Change Process

Add or change through governed review with saved comparison impact.

## 7. References

- [SPEC-CLIENT-002](../specifications/clients/spec-client-002-exact-sdr-renderer.md)
- [ADR-015](../adr/adr-015-official-testufo-webpage-for-v1-ghosting.md)
- [ADR-016](../adr/adr-016-one-technically-valid-pursuit-image.md)
- [ADR-017](../adr/adr-017-first-valid-pursuit-acquisition.md)
- [Official Ghosting webpage](https://testufo.com/ghosting)
