# Display Testing Architecture Overview

**Document ID:** ARCH-001  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

This document defines the system-wide architecture and invariants of Display Testing. Detailed behavior belongs in subsystem specifications.

## 2. Product Boundary

Display Testing is a private-lab orchestration, evidence, and publishing system for handheld LCD/OLED testing. A Windows 11 host coordinates measurement, device state, exact presentation, capture guidance, analysis, and reporting. Android 11+ is the first device client; Windows and Linux clients follow. HDR is a separately qualified extension.

## 3. Components

| Component | Authority |
|---|---|
| Windows Operator App | Human workflow, gates, previews, retakes, completion |
| Rust Lab Core | Session state, protocol, persistence, validation, analysis contracts |
| SQLite Session Store | Durable structured state and recovery checkpoints |
| Artifact Store | Immutable evidence and reproducible derived outputs |
| Measurement Adapter | ColourSpace DPS boundary and future engine substitution |
| Device Gateway | Authentication, capabilities, control, render leases, telemetry |
| Display Client | Exact native SDR patch/local inspection presentation with native receipts; explicit, separately observed external-browser handoff for TestUFO pursuit |
| Capture Service | Equipment plan, ingestion, pursuit validation, deterministic processing |
| Analysis Service | Metrics, thresholds, compatibility, charts, reports, claim evidence |

## 4. Technology Boundaries

1. Rust owns authoritative state and domain decisions.
2. Flutter owns the Windows operator interface and Android setup/status interface.
3. Instrumented SDR patches and local inspection output are native: Android SurfaceView/EGL/OpenGL ES; Windows and Linux Rust/SDL3 with qualified native paths. **Exception:** v1 pursuit Ghosting uses the live official TestUFO page in an independently qualified browser on the handheld, not native rendering.
4. SQLite stores relationships and checkpoints; the filesystem stores content-addressed evidence and derived artifacts.
5. Device protocol messages are versioned JSON over an authenticated transport abstraction.
6. ColourSpace DPS remains the version-1 measurement engine behind an adapter.
7. ADB is the preferred Android control and host-device transport boundary.

## 5. System Invariants

1. Exactly one authority controls a measurement surface: either an authenticated native render lease or an operator-authorized, separately evidenced external TestUFO browser interval. They never overlap; the browser does not possess a native render lease or native presentation receipts.
2. Accepted source evidence and technically valid originals needed for accepted analysis are immutable; rejected camera attempts retain compact auditable dispositions even when unusable managed bytes are pruned.
3. Derived artifacts are reproducible from accepted evidence and versioned transformations.
4. A restart preserves the interrupted state, block/attempt identity and outstanding evidence, retake or reconfiguration obligations. Reconfirmation never silently resumes physical output or measurement and never skips an unresolved attempt by resetting indiscriminately to `Ready`.
5. Requested device state is not accepted as observed state without verification.
6. Retakes operate at the smallest independently valid block.
7. Every published fact resolves to evidence, protocol, equipment, software, and calculation provenance.
8. Comparison requires an explicit compatibility decision.
9. Physical qualification cannot be inferred from a build.
10. Project-delivery terminology is excluded from runtime APIs, schemas, messages, and artifact paths.
11. Only one lab session/job owns measurement resources at a time. The configured database/artifact store is **exclusively owned across processes**, with both identity locks obtained before recovery or migrations; a second GUI or CLI opener cannot reinterpret live work as crash residue. Explicitly deferred restoration on another device never implies successful cleanup or permits unsafe shared-resource ownership.
12. Physical pursuit-camera methods cannot support quantitative comparisons until rig-specific speed, alignment, exposure, and synchronization thresholds pass independent physical qualification.

## 6. Trust Boundaries

The host and paired devices operate in a trusted private lab. Pairing establishes a per-device secret. **Lab-controlled** connections are authenticated, session scoped, lease bounded, and fail safe. The browser used for official TestUFO pursuit is an explicit untrusted third-party HTTPS output dependency, not a project-controlled endpoint, and requires operator consent/independent observations. There is no project cloud service, account, analytics, or automatic upload.

## 7. External Dependencies

1. Calibrite Display Pro HL and its selected spectral correction.
2. ColourSpace DPS.
3. Owner-supplied Light Illusion customer Integration Protocol before real network-adapter implementation.
4. Fujifilm X-T5 and XF 80 mm macro.
5. NEEWER ER1-80 slider operated through supported controls.
6. Qualified Android, Windows, and Linux handhelds.
7. Live `https://testufo.com/ghosting` official webpage and a separately qualified browser for v1 pursuit. Website reachability and version/timing cannot be assumed.

## 8. References

- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
- [ARCH-002](documentation-architecture.md)
- [ADR Index](../adr/README.md)
