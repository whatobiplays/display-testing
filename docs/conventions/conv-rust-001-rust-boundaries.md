# Rust Boundaries

**Document ID:** CONV-RUST-001  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-09-07  
**Depends On:** ARCH-001, ADR-001  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Define the repeatable engineering rules for rust boundaries.

## 2. Required Rules

- Keep authoritative domain behavior in focused Rust crates
- Use explicit newtypes for IDs and versions
- Return typed errors
- Inject clocks, filesystems, transports, and engines at boundaries
- Keep serialization DTOs separate from domain invariants
- Deny unsafe code unless a platform FFI specification requires and isolates it

## 3. Prohibited Patterns

- Business rules in Flutter
- Global mutable runtime authority
- Panics for recoverable input or I/O errors
- Unversioned persisted or wire types

## 4. Enforcement

- cargo fmt --check
- cargo clippy --workspace --all-targets --all-features -- -D warnings
- cargo test --workspace --all-features

## 5. Exceptions

None.

## 6. References

- [ARCH-001](../architecture/architecture-overview.md)
- [ARCH-002](../architecture/documentation-architecture.md)
