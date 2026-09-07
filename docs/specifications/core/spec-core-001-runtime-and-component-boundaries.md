# Runtime and Component Boundaries Specification

**Document ID:** SPEC-CORE-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, ADR-001, PHASE-000  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the authoritative runtime composition and prevent workflow, persistence, rendering, and UI responsibilities from drifting across language or process boundaries.

## 2. Responsibilities

- Compose one `LabRuntime` per operator process.
- Own dependency injection for clock, identifier source, store, artifact repository, device gateway, measurement engine, and event sink.
- Expose application services to Flutter through a narrow generated bridge.
- Guarantee one authoritative command path for every domain mutation.

## 3. Non-Responsibilities

- Rendering exact patches.
- Reading the colorimeter directly.
- Owning widget state or Android lifecycle.
- Selecting editorial conclusions.

## 4. Platform Applicability

Shared Rust composition is authoritative. Windows hosts the runtime. Android, Windows, and Linux device clients communicate through SPEC-CLIENT-001 and never embed a second lab authority.

## 5. Public Interfaces

- `LabRuntime::open(RuntimeConfig) -> Result<LabRuntime, RuntimeOpenError>`
- `LabRuntime::sessions(&self) -> &dyn SessionService`
- `LabRuntime::devices(&self) -> &dyn DeviceGateway`
- `LabRuntime::measurements(&self) -> &dyn MeasurementEngine`
- `LabRuntime::subscribe(&self) -> EventStream<LabEvent>`
- `RuntimeConfig { database_path, artifact_root, clock, id_source }`

## 6. Data and State Model

- `LabRuntime` is process-scoped and non-global.
- Application services accept typed commands and return typed outcomes.
- DTO conversion occurs only at FFI, persistence, and wire boundaries.

## 7. Workflows and State Transitions

- Open configuration, run migrations, verify artifact root, reconstruct nonterminal sessions, then publish `RuntimeReady`.
- Reject mutations until opening and recovery checks finish.
- Shutdown stops new commands, cancels interruptible work, persists checkpoints, releases leases, and flushes events.

## 8. Persistence

The runtime delegates SQLite and artifact behavior to SPEC-CORE-003; no widget, client, or adapter writes storage directly.

## 9. Concurrency and Cancellation

A single command coordinator serializes mutations per session. Independent sessions may progress concurrently. Cancellation tokens are explicit and never inferred from dropped UI futures.

## 10. Failure and Recovery

- Opening fails on unsupported schema, artifact-root mismatch, or integrity failure.
- A subsystem panic is treated as process failure; durable state is recovered on next open.
- Bridge disconnection does not cancel an accepted domain command unless the command carries cancellation.

## 11. Events and Observability

- `RuntimeOpening`, `RuntimeReady`, `RuntimeOpenFailed`, `RuntimeStopping`, `RuntimeStopped`.
- Every event carries timestamp, correlation ID, and optional session/block IDs.

## 12. Security and Privacy

Runtime configuration contains local paths only. Secrets are supplied through a redacting secret provider and never cross the Flutter bridge as plain diagnostic data.

## 13. Performance Requirements

- Open and migration verification completes within 2 seconds for an empty store on the reference Windows host.
- UI-facing command acknowledgement returns within 100 ms when no external I/O is required.

## 14. Testing Requirements

- Composition test proves one instance of each authority.
- Bridge contract test rejects unknown DTO versions.
- Concurrent-session test proves per-session serialization without global blocking.
- Recovery test injects shutdown between every durable checkpoint.

## 15. Out of Scope

- Multi-user service hosting.
- Remote runtime administration.
- Measurement or rendering implementation.

## 16. References

- [ARCH-001](../../architecture/architecture-overview.md)
- [ADR-001](../../adr/adr-001-shared-rust-core-flutter-shells-native-renderers.md)
- [CONV-RUST-001](../../conventions/conv-rust-001-rust-boundaries.md)
