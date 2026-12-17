# Dynamic ColourSpace Operator Gates and Capability Boundaries

**Document ID:** ADR-011  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** ARCH-001, DESIGN-001  
**Supersedes:** ADR-004  
**Superseded By:** None

## 1. Context

The original v1 design (now-deprecated ADR-004) fixed four measurement-start operator gates. Actual starts depend on available picture presets, chosen complete runs, interrupted attempts, and retakes. ColourSpace DPS pattern-generator integration, unattended engine operation, and export ingestion are separate capabilities, not one generic network automation feature.

## 2. Options Considered

1. Fixed four gates: easy to count but incorrect for varying protocols and retakes.
2. One gate per patch: excessively intrusive and unrelated to a single engine start.
3. One explicit operator authorization per independently initiated ColourSpace measurement run: tracks actual engine actions and works with the versioned test definition.

## 3. Decision

Require one durable operator-start authorization for each independently started ColourSpace measurement run, including a retake or restart that starts a new run. When an operator approves a rejected run's retake, the explicit start authorization for the new ColourSpace run can serve as that retake authorization; two separate manual gates for the same physical start are not required. Derive required starts from protocol work, not a fixed count. Qualify pattern control, measurement initiation, and file/result ingestion separately; never infer unattended measurement support from pattern-generator connectivity.

## 4. Rationale

Human authorization is needed at the actual unsupported/externally controlled execution boundary. The fixed count is an artifact of one expected workflow, while the reusable unit is an engine run.

## 5. Consequences

- Preserve simulator, fixture, package generation, file import, and result-correlation work without private network documentation.
- Real network behavior remains blocked until the owner's customer protocol is supplied and verified.
- Unsupported unattended-start capability always presents an operator gate; no UI scripting or guessed wire commands.
- Tests cover variable preset counts, retakes, and restart without duplicate or skipped authorizations.

## 6. References

- [ADR-004 (superseded)](adr-004-colourspace-adapter-and-manual-gates.md)
- [SPEC-CORE-004](../specifications/core/spec-core-004-measurement-engine-adapter.md)
- [SPEC-CLIENT-004](../specifications/clients/spec-client-004-colourspace-client-adapter.md)
