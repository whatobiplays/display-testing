# SLICE-P00-002 — Repository and Toolchain Bootstrap

**Document ID:** SLICE-P00-002  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** PHASE-000, SPEC-CORE-001, ADR-001, CONV-RUST-001, CONV-FLUTTER-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Outcome

Pinned Rust and Flutter toolchains build focused Rust crates, a Windows operator shell, and an Android 11+ ARM64 client shell through repeatable commands and CI.

## 2. Parent Delivery

PHASE-000

## 3. Required Specifications and References

- SPEC-CORE-001
- CONV-RUST-001
- CONV-FLUTTER-001
- CONV-TEST-001

## 4. In Scope

- Rust 1.98.1 workspace
- Flutter 3.47.2 apps
- flutter_rust_bridge 2.13.0 generated boundary
- Android minSdk 30 and arm64-v8a only
- Root just commands and CI

## 5. Platform Applicability

Windows operator build is required on Windows; Android ARM64 build is required on Linux CI; Rust tests run on Windows and Linux.

## 6. Out of Scope

- Exact renderer
- ColourSpace
- Physical device installation

## 7. Vertical Behavior

A fresh checkout uses pinned tools, restores dependencies, checks generated bindings, formats/lints/tests Rust and Dart, builds Windows Debug, and builds Android ARM64 Debug.

## 8. Interfaces Consumed

- ARCH-001 technology boundaries

## 9. Interfaces Produced

- Workspace manifests
- Operator and client shell entrypoints
- Generated Rust/Dart bridge
- CI verification profile

## 10. Persistence and Migration Impact

Lockfiles are committed; generated bindings are committed and drift-checked.

## 11. Failure, Cancellation, and Recovery

- Tool version mismatch is visible
- Generated bridge drift fails CI
- Unsupported Android ABI is not packaged

## 12. Acceptance Criteria

- [ ] All root verification commands are documented and pass
- [ ] Windows operator Debug build succeeds
- [ ] Android ARM64 Debug APK succeeds with minSdk 30
- [ ] No exact measurement output is routed through Flutter

## 13. Verification

- `just check`
- `just build-operator` on Windows
- `just build-android`

## 14. Task Decomposition

1. Create pinned workspace and root commands
2. Create shared bridge and Flutter shells
3. Add CI

## 15. Completion Evidence

- Tool version output
- CI artifacts and logs
