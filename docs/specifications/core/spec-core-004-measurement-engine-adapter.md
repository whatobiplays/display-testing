# Measurement Engine Adapter Specification

**Document ID:** SPEC-CORE-004  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** SPEC-CORE-001, SPEC-CORE-002, SPEC-CORE-003, ADR-011, PHASE-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Isolate ColourSpace DPS and any future measurement engine from session, evidence, and client contracts.

## 2. Responsibilities

- Prepare engine-specific block packages from canonical test definitions
- Expose explicit operator-start requirements
- Coordinate renderer-ownership transfer
- Import and normalize engine results
- Correlate expected patches, engine rows, and client acknowledgements
- Provide a deterministic test double

## 3. Non-Responsibilities

- Guessing undocumented wire behavior
- Automating DPS UI coordinates
- Calculating final color metrics
- Advancing session state without orchestration approval

## 4. Platform Applicability

Windows host only in version 1. The trait is shared Rust; ColourSpace implementation is Windows-specific.

## 5. Public Interfaces

- `MeasurementEngine::prepare(MeasurementBlock) -> Result<PreparedMeasurement, EngineError>`
- `MeasurementEngine::start(StartAuthorization) -> Result<EngineRun, EngineError>`
- `MeasurementEngine::poll(EngineRunId) -> Result<EngineStatus, EngineError>`
- `MeasurementEngine::import(ImportCandidate) -> Result<ImportedMeasurementSet, EngineError>`
- `PreparedMeasurement { engine_id, block_key, patch_manifest_hash, files, operator_gate }`

## 6. Data and State Model

- Engine status: `Prepared, AwaitingOperator, Running, ImportReady, Imported, Failed, Cancelled`
- Every row carries canonical patch ID, engine row index, XYZ/xyY when available, engine timestamp, and source artifact hash
- Each independently started engine measurement run requires a fresh durable operator authorization, including retakes and restarted runs; the number of gates is computed from scheduled protocol work rather than fixed at four. Rejecting a run never auto-starts another physical engine measurement.

## 7. Workflows and State Transitions

- Qualify pattern-generator control, measurement initiation, and result import as separate capabilities; no capability implies another
- Generate ColourSpace-compatible configuration without starting measurement
- Open operator gate and record authorization
- Transfer render lease only after authorization
- Import from a watched inbox or selected file
- Reject mismatched manifest, duplicate patch, missing patch, or conflicting duplicate content

## 8. Persistence

Prepared packages, source exports, imports, and correlation reports are artifacts under SPEC-CORE-003. Engine run state and idempotency keys are durable.

## 9. Concurrency and Cancellation

Only one active engine run may own a given client lease. Cancellation requests adapter shutdown but the session remains paused until ownership and output state are verified.

## 10. Failure and Recovery

- Unknown format or version quarantines the import
- Missing or unverified customer protocol blocks real network pattern-control integration without blocking test double, file-import, or supported configuration work; unattended measurement start remains unsupported unless separately verified
- Unexpected file mutation after import invalidates the artifact
- Engine exit during a block causes pause and retake

## 11. Events and Observability

- `MeasurementPrepared`, `OperatorStartRequired`, `EngineRunStarted`, `ImportDetected`, `ImportValidated`, `ImportRejected`
- Adapter logs record engine version and integration mode

## 12. Security and Privacy

Never store ColourSpace license material. Watch only the configured inbox. Treat imported files as untrusted bounded input.

## 13. Performance Requirements

- Import a 1,000-row result under 1 second
- Polling is bounded and does not spin
- Test double produces deterministic output from a seed

## 14. Testing Requirements

- Fixture tests for supported exports
- Malformed, oversized, duplicate, reordered, and conflicting row tests
- Test-double end-to-end session with varying preset counts, one start authorization per engine run, and retake/restart authorization tests
- Lease transfer and cancellation tests

## 15. Out of Scope

- Direct meter drivers
- ColourSpace UI automation
- Invented customer-protocol behavior

## 16. References

- [ADR-011](../../adr/adr-011-dynamic-colourspace-operator-gates.md)
- [REF-MEAS-001](../../reference/ref-meas-001-sdr-measurement-definitions.md)
