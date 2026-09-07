# Errors, Logging, and Diagnostics Specification

**Document ID:** SPEC-X-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** SPEC-CORE-001, PHASE-000  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define typed errors, structured diagnostics, correlation, redaction, and operator-actionable failure reporting.

## 2. Responsibilities

- Stable error codes and typed causes
- Structured logs with session/block/correlation context
- Actionable operator messages
- Diagnostic export with redaction
- Preserve root cause chains

## 3. Non-Responsibilities

- Swallowing errors
- Including secrets for convenience
- Using logs as canonical measurement evidence unless accepted explicitly

## 4. Platform Applicability

All components; presentation is platform-adapted.

## 5. Public Interfaces

- `LabError { code, severity, retryability, operator_action, source_chain, context }`
- `DiagnosticExporter::export(scope, RedactionProfile)`

## 6. Data and State Model

- Severity: info/warning/blocking/fatal
- Retryability: none/same-attempt/new-attempt/reconnect/restart

## 7. Workflows and State Transitions

- Create typed error at boundary, enrich without replacing cause, persist relevant event, present action, export redacted bundle

## 8. Persistence

Blocking/fatal errors and audit-significant warnings are durable. Debug logs have bounded retention.

## 9. Concurrency and Cancellation

Correlation IDs preserve causal ordering across asynchronous components.

## 10. Failure and Recovery

- Diagnostic export failure never alters canonical evidence
- Unknown error maps to stable internal code with source retained privately

## 11. Events and Observability

- All error transitions and operator acknowledgements

## 12. Security and Privacy

Default-deny redaction for secrets, absolute paths, serials, network addresses, and license data in shareable exports.

## 13. Performance Requirements

- Logging is nonblocking with bounded buffer and backpressure policy

## 14. Testing Requirements

- Code uniqueness
- Redaction fixtures
- Cause-chain and correlation tests
- Buffer overflow behavior

## 15. Out of Scope

- Remote telemetry
- Crash upload

## 16. References

- [CONV-TEST-001](../../conventions/conv-test-001-verification-and-physical-evidence.md)
