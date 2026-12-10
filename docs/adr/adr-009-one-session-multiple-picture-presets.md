# One Session Encompasses Multiple Picture Presets

**Document ID:** ADR-009  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-11-05  
**Depends On:** ARCH-001, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

The methodology evaluates factory default, screens selectable picture presets, and fully tests a materially different best preset. Treating a session as one device-and-preset run would fragment common preflight, state restoration, identity, and publication evidence.

## 2. Options Considered

1. **Session per preset:** simple per-mode records, but fragmented evaluation, duplicated baseline work, and difficult cross-mode closure.
2. **One flat session without mode-run identity:** shared setup, but ambiguous attribution of measurements and retakes to particular presets.
3. **One evaluation session with mode runs:** shared device baseline, independently attributable preset evidence, and block-level retakes.

## 3. Decision

A `Session` evaluates one physical device under a fixed test protocol and documented system baseline. It contains `ModeRun` groupings for factory default, preset screening, and the qualifying best preset. Each mode run contains independently executable `Block` units; retakes add `Attempt` records without overwriting history. Physical timing modes (resolution and refresh) are recorded separately from picture presets and may be block-specific.

## 4. Rationale

An evaluation is the unit reviewers publish and restore. Mode runs preserve which picture preset produced each observation, without splitting shared lifecycle and provenance into separate sessions. Rejected alternatives either duplicate shared work or obscure mode attribution.

## 5. Consequences

- Completion and publishability evaluate the entire session across its required mode runs.
- Preset-screening results remain distinguishable from complete-mode results.
- Failure or retake of one block does not erase accepted evidence from other modes.
- The runtime model, test-definition schema, and Foundation plan must reflect this hierarchy before implementation relies on it.

## 6. References

- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
- [SPEC-CORE-002](../specifications/core/spec-core-002-session-orchestration-and-state-machine.md)
