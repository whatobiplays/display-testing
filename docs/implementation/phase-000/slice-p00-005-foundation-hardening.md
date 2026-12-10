# SLICE-P00-005 — Foundation Hardening

**Document ID:** SLICE-P00-005  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** PHASE-000, SLICE-P00-001 through SLICE-P00-004, SPEC-X-001, SPEC-X-002  
**Supersedes:** None  
**Superseded By:** None

## 1. Outcome

Foundation contracts withstand migration, restart, compatibility, malformed input, and cross-platform build checks with honest evidence status.

## 2. Parent Delivery

PHASE-000

## 3. Required Specifications and References

- SPEC-X-001
- SPEC-X-002
- CONV-TEST-001

## 4. In Scope

- Fault-injection matrix
- Migration and compatibility matrix
- Diagnostic redaction
- Generated-binding drift
- Windows and Android build evidence
- Completion report

## 5. Platform Applicability

Windows and Android ARM64 builds are mandatory; physical device evidence remains Not Run.

## 6. Out of Scope

- Physical display qualification
- Product features from PHASE-001 or later

## 7. Vertical Behavior

The full verification profile runs from a clean checkout and produces explicit PASS/FAIL/NOT RUN/BLOCKED evidence by category.

## 8. Interfaces Consumed

- All Foundation crates, apps, docs, and CI

## 9. Interfaces Produced

- Foundation verification manifest
- Repeatable CI profile

## 10. Persistence and Migration Impact

Verification results are build artifacts, not runtime session evidence.

## 11. Failure, Cancellation, and Recovery

- Any missing mandatory automated evidence blocks completion
- Unavailable physical equipment remains Not Run and cannot be converted to pass

## 12. Acceptance Criteria

- [ ] All automated Foundation criteria pass
- [ ] Diagnostics redact secrets/paths
- [ ] Migration/restart matrices pass
- [ ] Windows and Android builds are retained as CI artifacts
- [ ] Physical qualification is explicitly Not Run

## 13. Verification

- `just check`
- `just test-foundation`
- `just build-operator`
- `just build-android`

## 14. Task Decomposition

1. Add hardening fixtures and matrices
2. Add redaction/build evidence
3. Run and record Foundation verification

## 15. Completion Evidence

- CI run
- Verification manifest
- Build artifacts
