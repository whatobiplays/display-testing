# Guided Equipment Operation

**Document ID:** ADR-006  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

The owned slider and camera do not expose documented stable APIs covering the required pursuit workflow.

## 2. Options Considered

### 2.1 Reverse engineer controls

More automation but high maintenance and silent timing risk.

### 2.2 Manual unstructured operation

Low engineering cost but weak repeatability.

### 2.3 Guided operation

Automates planning and validation while retaining explicit physical gates.

## 3. Decision

Use guided camera and slider operation in version 1; do not reverse engineer BLE or undocumented camera APIs.

## 4. Rationale

Measurement integrity matters more than removing a few physical actions.

## 5. Consequences

### 5.1 Positive

- Supported hardware behavior
- Visible operator gates
- Automated validation still removes repetitive work

### 5.2 Negative

- Operator must position and trigger equipment

### 5.3 Follow-Up

- Profile and calibrate equipment
- Revisit only if documented APIs become available

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [DESIGN-001](../superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md)
