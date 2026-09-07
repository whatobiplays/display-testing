# Pattern Catalog

**Document ID:** REF-PATTERN-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** DESIGN-001, REF-MEAS-001  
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
6. TestUFO-compatible Ghosting pattern with synchronization track.
7. Moving-photo/MPRT pattern.
8. 240p Test Suite inspection references.
9. Game scenes: Ori and the Will of the Wisps; Persona 5 Royal; Sonic X Shadow Generations; Sonic Advance 2; Super Metroid unpowered Wrecked Ship.

## 3. Normalization Rules

Patterns resolve in physical active pixels with explicit color codes, speed, background, refresh expectation, orientation, and scale. Pursuit speed is 960 pixels/second unless a versioned test definition says otherwise.

## 4. Compatibility and Versioning

Pattern ID plus version and content hash define compatibility. Copyrighted game content is referenced by setup instructions, not stored.

## 5. Validation Rules

Renderer golden tests validate geometry and commands. Physical testing validates visible output. Game scenes are qualitative and cannot replace instrumented patterns.

## 6. Change Process

Add or change through governed review with saved comparison impact.

## 7. References

- [SPEC-CLIENT-002](../specifications/clients/spec-client-002-exact-sdr-renderer.md)
