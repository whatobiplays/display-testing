# Runtime and Component Boundaries Specification

**Document ID:** SPEC-CORE-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** ARCH-001, ADR-001, ADR-010, ADR-013, PHASE-000  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the authoritative runtime composition and prevent workflow, persistence, rendering, and UI responsibilities from drifting across language or process boundaries.

## 2. Responsibilities

- Compose one `LabRuntime` per operator process **and enforce exclusive cross-process ownership of the configured lab/store**; multiple GUI processes and the headless CLI must not recover or mutate the same lab concurrently.
- Own dependency injection for clock, identifier source, store, artifact repository, device gateway, measurement engine, and event sink.
- Expose host application services only to the Windows Flutter operator through a narrow generated bridge; Android setup/status uses independent client-scoped models.
- Guarantee one authoritative command path for every domain mutation. An external TestUFO browser interval is a durable operator-authorized lab state managed on the Windows host, not a second authoritative renderer or client-side state machine.

## 3. Non-Responsibilities

- Rendering exact patches.
- Reading the colorimeter directly.
- Owning widget state or Android lifecycle.
- Selecting editorial conclusions.

## 4. Platform Applicability

Shared Rust composition is authoritative. The Windows operator process hosts the sole lab runtime and its generated application-service bridge. Android, Windows, and Linux device clients communicate through SPEC-CLIENT-001 and never embed a second lab authority or depend on the host-runtime bridge.

## 5. Public Interfaces

- `LabRuntime::open(RuntimeConfig) -> Result<LabRuntime, RuntimeOpenError>`
- `LabRuntime::sessions(&self) -> &dyn SessionService`
- `LabRuntime::devices(&self) -> &dyn DeviceGateway`
- `LabRuntime::measurements(&self) -> &dyn MeasurementEngine`
- `LabRuntime::subscribe(&self) -> EventStream<LabEvent>`
- `RuntimeConfig { database_path, artifact_root, clock, id_source }`

## 6. Data and State Model

- `LabRuntime` is process-scoped and non-global; the **configured lab's storage ownership is cross-process exclusive**. Resolve the configured database and artifact-root identities through canonical parent/root paths (reject unresolved/ambiguous aliases and mismatched persisted root mappings). The storage boundary must acquire nonblocking OS-backed exclusive ownership for both identities in a deterministic order **as part of guarded `Store::open`**, before any migrations or recovery. `LabRuntime` retains that owned store/guard for its entire lifetime; OS ownership is released on orderly exit or crash; a persistent lock-file pathname is not proof of a live owner.
- Application services accept typed commands and return typed outcomes.
- DTO conversion occurs only at FFI, persistence, and wire boundaries.

## 7. Workflows and State Transitions

- Validate/canonicalize configuration paths, then call guarded `Store::open`, which **acquires both exclusive OS-backed lab ownership locks** (database identity and artifact root; deterministic order) **before its own migrations**. Retain the owned `Store`/lock guard for the runtime lifetime; then verify root binding, reconstruct nonterminal sessions, and publish `RuntimeReady`. On lock conflict, return `LabAlreadyOpen` **without** migrations, recovery, session projection writes, or physical commands; release any partially acquired locks on error. Never auto-delete a lock file by checking PID or age.
- Reject mutations until opening and recovery checks finish.
- Shutdown stops new commands, cancels interruptible work, persists checkpoints, releases leases, and flushes events.

## 8. Persistence

The runtime delegates SQLite and artifact behavior to SPEC-CORE-003; no widget, client, or adapter writes storage directly.

## 9. Concurrency and Cancellation

Within the **exclusively owned lab**, one global lab-job coordinator permits at most one active session and serializes measurement, capture, analysis, and report-generation work, including across resumed sessions. A previous `Blocked` device-specific restoration does not reserve global authority indefinitely, but another session requires verified release of render/transport ownership and all shared resources plus an explicit durable deferral of that obligation. Session history may coexist without concurrent execution. Safety monitoring, lease expiration, cancellation, event handling, and responsive UI remain asynchronous and are never queued behind lab work. Cancellation tokens are explicit and never inferred from dropped UI futures.

## 10. Failure and Recovery

- Opening fails on existing cross-process lab ownership (`LabAlreadyOpen`), unsupported/ambiguous store identity, unsupported schema, artifact-root mismatch, or integrity failure. Lock conflicts and partial lock-acquisition failures leave the incumbent's state untouched; an OS/process crash releases lock ownership, but the next opener must still execute all physical reconfirmation gates.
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
- **Cross-process** lock tests use two separate OS processes targeting the same canonical database/artifact root and each shared identity independently, including alias-path variants and a headless `--root` opener. Second open returns `LabAlreadyOpen` and does not migrate/recover or alter active state; opening succeeds after clean owner exit or OS termination, followed by the normal reconciliation process. Tests prove simultaneous first-open races admit exactly one owner and that lock-file presence without a live OS lock is not treated as permanent ownership.
- Windows host-bridge contract test rejects unknown DTO versions; client package dependency test rejects any Android dependency on the host bridge.
- Global serialization test rejects overlapping sessions and mixed job types, including unsafe/disconnected previous device and explicit safe deferred restoration; safety, cancellation, and UI responsiveness remain independently executable during a lab job.
- External live TestUFO browser gate does not instantiate another lab runtime, does not produce native presentation acknowledgements, and cannot overlap an active native render lease.
- Recovery test injects shutdown between every durable checkpoint.

## 15. Out of Scope

- Multi-user service hosting.
- Remote runtime administration.
- Measurement or rendering implementation.

## 16. References

- [ARCH-001](../../architecture/architecture-overview.md)
- [ADR-001](../../adr/adr-001-shared-rust-core-flutter-shells-native-renderers.md)
- [CONV-RUST-001](../../conventions/conv-rust-001-rust-boundaries.md)
