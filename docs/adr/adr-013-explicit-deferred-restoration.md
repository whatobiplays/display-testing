# Explicitly Deferred Restoration Is Not Successful Cleanup

**Document ID:** ADR-013  
**Status:** Complete  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** ARCH-001, ADR-010, DESIGN-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Context

A handheld can disconnect after state changes, leaving a durable `RestorationBlocked` obligation. Refusing all subsequent device testing until that handheld returns would unnecessarily stall a single-operator lab, while silently bypassing restoration would misrepresent safety and recovery.

## 2. Options Considered

1. Block every new session until all previous restoration succeeds: conservative but a single unavailable device blocks the entire lab.
2. Automatically proceed after abort: operationally convenient but hides unresolved device state and may leave shared physical ownership unsafe.
3. Permit a different device only after independently verified shared-equipment safety and explicit operator deferral of the old device's restoration.

## 3. Decision

Keep only one active lab session at a time. A new session may begin while another device has unresolved restoration only after its render lease and transport ownership are safely released or expired, shared instruments and capture rig are verified safe, and the operator explicitly records a device-specific deferral with reason. The earlier device remains `Blocked` for restoration with a durable retry obligation; deferral does not mark cleanup complete or permit blind state mutation on reconnection.

## 4. Rationale

Separating device-specific cleanup debt from global resource safety allows productive serial testing without weakening evidence, restoration truthfulness, or exclusive ownership.

## 5. Consequences

- A deferred device cannot silently resume measurement and requires a fresh state observation and reconciliation before cleanup retry.
- The operator sees unresolved obligations when launching subsequent work and in exports of the affected sessions.
- Without verified release of all shared resources, creating another active session remains blocked regardless of deferral.
- Tests cover disconnected handheld A, attempted session B, shared resource not released, explicit deferral, and later recovery of A.

## 6. References

- [ADR-010](adr-010-serial-lab-execution.md)
- [SPEC-X-004](../specifications/cross-cutting/spec-x-004-controlled-state-restoration.md)
