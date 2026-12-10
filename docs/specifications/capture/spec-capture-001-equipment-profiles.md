# Equipment Profiles Specification

**Document ID:** SPEC-CAPTURE-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, REF-EQUIP-001, PHASE-003  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define versioned, validated camera, lens, slider, fixture, and light profiles used by capture plans.

## 2. Responsibilities

- Model equipment identity and capabilities
- Record calibration values and uncertainty
- Bind capture artifacts to profile hashes
- Reject plans outside qualified capability

## 3. Non-Responsibilities

- Controlling unsupported hardware
- Hiding operator substitutions
- Editing camera originals

## 4. Platform Applicability

Host-side shared model; owned equipment is the initial qualified set.

## 5. Public Interfaces

- `EquipmentRegistry::resolve(EquipmentProfileId, Version)`
- `CaptureRigProfile { camera, lens, slider, fixture, lights, calibration }`

## 6. Data and State Model

- Stable equipment IDs, immutable profile versions, calibration date, method, result, tolerance, and evidence hashes

## 7. Workflows and State Transitions

- Select profile, verify calibration freshness, resolve plan constraints, record operator confirmation

## 8. Persistence

Profiles are version-controlled reference data; qualification evidence is content-addressed.

## 9. Concurrency and Cancellation

Read-only during a session; edits create a new version.

## 10. Failure and Recovery

- Unknown or expired calibration blocks quantitative pursuit plan
- Substitution requires a new profile or explicit qualitative-only mode

## 11. Events and Observability

- Profile selected, calibration warning, substitution rejected

## 12. Security and Privacy

Serial numbers may be retained privately but redacted from public reports.

## 13. Performance Requirements

- Profile resolution is effectively immediate

## 14. Testing Requirements

- Schema, bounds, hash, version, and expiry tests

## 15. Out of Scope

- Inventory management
- Hardware firmware updates

## 16. References

- [REF-EQUIP-001](../../reference/ref-equip-001-qualified-equipment.md)
