# Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a governed, reproducible, test-first repository foundation with authoritative Rust contracts, durable SQLite/artifact primitives, a deterministic recovery simulator, a Windows Flutter operator shell, and an Android 11+ ARM64 client shell.

**Architecture:** One Rust workspace owns protocol, domain, persistence, simulation, and the generated Flutter bridge. Flutter provides presentation-only Windows and Android shells; no exact measurement surface is introduced in Foundation. The simulator uses the real state/store contracts with fake device and measurement boundaries so restart and failure behavior is proven before physical integration.

**Tech Stack:** Rust 1.98.1, edition 2024, SQLite via rusqlite, serde JSON, BLAKE3, Flutter 3.47.2, Dart SDK supplied by Flutter, flutter_rust_bridge 2.13.0, Android minSdk 30/API 30 and arm64-v8a, GitHub Actions, Just.

**Spec:** `docs/superpowers/specs/2026-09-02-display-testing-automation-toolchain-design.md`

## Global Constraints

1. Android minimum is Android 11/API 30.
2. Android version 1 packages only `arm64-v8a`.
3. Android application ID is `com.whatobiplays.displaytesting.client`.
4. Windows 11 is the operator-host target.
5. Rust is the authoritative domain/runtime layer; Flutter owns presentation only.
6. Exact measurement rendering is excluded from Foundation and must not be drawn by Flutter.
7. Runtime APIs, types, database tables, wire messages, file formats, and artifact paths must not contain delivery-planning terminology.
8. Accepted and analysis-required retained source evidence is immutable; rejected camera candidates may have their unusable bytes removed only under ADR-012 while their rejection audit stays durable. Derived data is reproducible.
9. Restart reconstructs state but never silently resumes physical output or external work.
10. No project-operated cloud service, accounts, analytics, automatic upload, public listener, undocumented ColourSpace behavior, slider BLE reverse engineering, or undocumented camera automation. V1 pursuit later uses the third-party *live* official `https://testufo.com/ghosting` page as an explicit outbound HTTPS dependency; no clone or offline fallback is promised.
11. Physical display qualification is `NOT RUN` in Foundation and cannot be represented as passing. The external browser handoff and physical pursuit qualification belong to later phases, not this Foundation implementation.
12. Follow CONV-RUST-001, CONV-FLUTTER-001, CONV-TEST-001, CONV-DATA-001, and CONV-DOC-001.
13. Preserve the GPL-3.0 license and commit Cargo and Flutter lockfiles.
14. Use the generator-selected Android Gradle Plugin compatible with Flutter 3.47.2; do not independently upgrade AGP during bootstrap.

---

## 1. Planned Repository Structure

```text
.
├── .flutter-version
├── .github/workflows/ci.yml
├── .gitignore
├── Cargo.toml
├── Cargo.lock
├── README.md
├── justfile
├── rust-toolchain.toml
├── rustfmt.toml
├── apps/
│   ├── operator_app/
│   └── android_client/
├── crates/
│   ├── bridge/
│   ├── core/
│   ├── lab-cli/
│   ├── protocol/
│   ├── simulator/
│   └── store/
├── packages/
│   ├── lab_bridge/
│   └── client_models/
├── tools/
│   └── doclint/
└── docs/
```

### 1.1 File Ownership

| Path | Responsibility |
|---|---|
| `crates/protocol` | IDs, versions, wire envelopes, render-lease messages, canonical JSON |
| `crates/core` | Runtime composition, session state machine, commands, domain events |
| `crates/store` | SQLite migrations, repositories, artifact stage/accept/verify/recovery |
| `crates/simulator` | Deterministic clock/IDs, fake client, fake measurement engine, scenarios |
| `crates/lab-cli` | Headless scenario and diagnostic entrypoint |
| `crates/bridge` | Narrow flutter_rust_bridge API over application services |
| `packages/lab_bridge` | Windows-host-only generated bindings and operator-facing DTO wrappers |
| `packages/client_models` | Android-scoped status, pairing, and future device-control models without host-runtime FFI |
| `apps/operator_app` | Windows operator shell |
| `apps/android_client` | Android setup/pairing/status shell |
| `tools/doclint` | Governed-document validation |
| `.github/workflows/ci.yml` | Linux/Windows Rust, Flutter, Android ARM64, and drift gates |

## 2. Dependency Direction

```text
protocol ← core ← simulator ← lab-cli
    ↑       ↑
    └──── store
             ↑
           bridge ← lab_bridge ← operator_app

client_models ← android_client
```

`protocol` has no dependency on store, core, Flutter, or platform APIs. `store` depends on protocol IDs/versions but not core services. `core` depends on protocol and repository traits; its tests may use the store crate as a dev dependency. The generated `bridge`/`lab_bridge` boundary is Windows-host-only. `android_client` consumes `client_models` without importing `lab_bridge` or initializing `LabRuntime`.

---

### Task 1: Bootstrap the Workspace and Governed-Documentation Validator

**Files:**

- Create: `.gitignore`
- Create: `.flutter-version`
- Create: `Cargo.toml`
- Create: `rust-toolchain.toml`
- Create: `rustfmt.toml`
- Create: `justfile`
- Create: `README.md`
- Create: `tools/doclint/Cargo.toml`
- Create: `tools/doclint/src/lib.rs`
- Create: `tools/doclint/src/main.rs`
- Create: `tools/doclint/tests/governance.rs`
- Modify: `docs/implementation/phase-000/slice-p00-001-documentation-authority.md`

**Interfaces:**

- Consumes: governed Markdown under `docs` and `docs/product-contract.json`.
- Produces: `display_testing_doclint::validate_tree(root: &Path) -> Result<ValidationReport, Vec<Violation>>` and the command `cargo run -p display-testing-doclint -- docs`.

- [ ] **Step 1: Create the pinned root workspace and a failing doclint test**

Create `rust-toolchain.toml`:

```toml
[toolchain]
channel = "1.98.1"
profile = "minimal"
components = ["clippy", "rustfmt"]
```

Create `.flutter-version` containing exactly:

```text
3.47.2
```

Create the initial root `Cargo.toml`:

```toml
[workspace]
resolver = "3"
members = ["tools/doclint"]

[workspace.package]
edition = "2024"
license = "GPL-3.0"
rust-version = "1.98.1"

[workspace.dependencies]
anyhow = "1.0"
blake3 = "1.8"
clap = { version = "4.5", features = ["derive"] }
regex = "1.11"
rusqlite = { version = "0.37", features = ["bundled"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
tempfile = "3.20"
thiserror = "2.0"
uuid = { version = "1.18", features = ["serde", "v4"] }
walkdir = "2.5"

[workspace.lints.rust]
unsafe_code = "deny"

[workspace.lints.clippy]
all = "deny"
pedantic = "warn"
```

Create `tools/doclint/tests/governance.rs` with temporary Markdown fixtures that assert:

```rust
use std::fs;
use tempfile::tempdir;

#[test]
fn rejects_duplicate_document_ids_and_unresolved_ready_prompts() {
    let root = tempdir().unwrap();
    fs::create_dir(root.path().join("specifications")).unwrap();
    fs::write(
        root.path().join("specifications/a.md"),
        "# A\n\n**Document ID:** SPEC-X-001  \n**Status:** Ready for Implementation  \n**Owner:** Daniel  \n**Last Updated:** 2026-09-07  \n**Depends On:** None  \n**Supersedes:** None  \n**Superseded By:** None\n",
    ).unwrap();
    fs::write(
        root.path().join("specifications/b.md"),
        "# [Subsystem Name]\n\n**Document ID:** SPEC-X-001  \n**Status:** Ready for Implementation  \n**Owner:** Daniel  \n**Last Updated:** 2026-09-07  \n**Depends On:** None  \n**Supersedes:** None  \n**Superseded By:** None\n",
    ).unwrap();

    let violations = display_testing_doclint::validate_tree(root.path()).unwrap_err();
    assert!(violations.iter().any(|v| v.code == "DUPLICATE_DOCUMENT_ID"));
    assert!(violations.iter().any(|v| v.code == "UNRESOLVED_PROMPT"));
}
```

- [ ] **Step 2: Run the test and verify it fails**

Run:

```bash
cargo test -p display-testing-doclint --test governance
```

Expected: compilation fails because `validate_tree` and `Violation` do not exist.

Add failing regression cases for governed-document dependency references: a missing dependency ID, duplicate ID, self dependency, a two-document cycle (`REF-OUTPUT-001`/`SPEC-ANALYSIS-003`), a longer cycle, and a valid acyclic graph. Fixture files must live under the governed documentation subdirectories; root-level temporary Markdown files are not governed. Cover non-index `tasks/` records: an incomplete task fails with `MISSING_METADATA` for missing required metadata, and a task reusing a duplicate governed ID fails with `DUPLICATE_DOCUMENT_ID`. A valid task counts as governed; `tasks/README.md` remains an index and does not require metadata. Placeholder fixtures must use a pattern actually recognized by the prompt detector.

- [ ] **Step 3: Implement the validator**

Implement:

```rust
use regex::Regex;
use std::{
    collections::{BTreeMap, BTreeSet},
    fs,
    path::{Path, PathBuf},
};
use walkdir::WalkDir;

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Violation {
    pub path: PathBuf,
    pub code: &'static str,
    pub message: String,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ValidationReport {
    pub governed_documents: usize,
    pub unique_ids: usize,
    pub checked_links: usize,
}

const REQUIRED: [&str; 7] = [
    "Document ID", "Status", "Owner", "Last Updated",
    "Depends On", "Supersedes", "Superseded By",
];
const ALLOWED_STATUS: [&str; 5] = [
    "Draft", "Ready for Implementation", "In Progress", "Complete", "Deprecated",
];

pub fn validate_tree(root: &Path)
    -> Result<ValidationReport, Vec<Violation>>
{
    let metadata_re = Regex::new(
        r"(?m)^\*\*(Document ID|Status|Owner|Last Updated|Depends On|Supersedes|Superseded By):\*\*\s*(.+?)\s*$",
    ).expect("static metadata regex");
    let link_re = Regex::new(r"\[[^\]\r\n]+\]\(([^)]+)\)")
        .expect("static link regex");
    let prompt_re = Regex::new(
        r"\[(?:Delivery Name|Subsystem Name|Implementation Slice Name|Task Name|Decision Title|Convention Name|Reference Name|NNN|YYYY-MM-DD|Document IDs)[^\]]*\]",
    ).expect("static prompt regex");
    let unfinished = [
        ["TO", "DO"].concat(),
        ["TB", "D"].concat(),
        ["FIX", "ME"].concat(),
    ];

    let mut violations = Vec::new();
    let mut ids: BTreeMap<String, PathBuf> = BTreeMap::new();
    let mut governed_documents = 0;
    let mut checked_links = 0;

    let mut markdown: Vec<PathBuf> = WalkDir::new(root)
        .follow_links(false)
        .into_iter()
        .filter_map(Result::ok)
        .filter(|entry| entry.file_type().is_file())
        .map(|entry| entry.into_path())
        .filter(|path| path.extension().is_some_and(|ext| ext == "md"))
        .collect();
    markdown.sort();

    for path in markdown {
        let relative = path.strip_prefix(root).unwrap_or(&path);
        let relative_text = relative.to_string_lossy().replace('\\', "/");
        let text = match fs::read_to_string(&path) {
            Ok(text) => text,
            Err(error) => {
                violations.push(Violation {
                    path: relative.to_path_buf(),
                    code: "READ_FAILED",
                    message: error.to_string(),
                });
                continue;
            }
        };

        let is_template = relative_text.starts_with("templates/");
        let is_index = relative.file_name().is_some_and(|name| name == "README.md");
        let governed = !is_template
            && !is_index
            && (relative_text.starts_with("architecture/")
                || relative_text.starts_with("phases/")
                || relative_text.starts_with("specifications/")
                || relative_text.starts_with("implementation/")
                || relative_text.starts_with("tasks/")
                || relative_text.starts_with("adr/")
                || relative_text.starts_with("reference/")
                || relative_text.starts_with("conventions/")
                || relative_text.starts_with("superpowers/specs/"));

        if governed {
            governed_documents += 1;
            let values: BTreeMap<String, String> = metadata_re
                .captures_iter(&text)
                .map(|capture| (capture[1].to_owned(), capture[2].trim().to_owned()))
                .collect();

            for field in REQUIRED {
                if !values.contains_key(field) {
                    violations.push(Violation {
                        path: relative.to_path_buf(),
                        code: "MISSING_METADATA",
                        message: format!("missing {field}"),
                    });
                }
            }

            if let Some(status) = values.get("Status") {
                if !ALLOWED_STATUS.contains(&status.as_str()) {
                    violations.push(Violation {
                        path: relative.to_path_buf(),
                        code: "INVALID_STATUS",
                        message: status.clone(),
                    });
                }
                if matches!(status.as_str(), "Ready for Implementation" | "Complete") {
                    for marker in &unfinished {
                        if text.contains(marker) {
                            violations.push(Violation {
                                path: relative.to_path_buf(),
                                code: "UNRESOLVED_MARKER",
                                message: marker.clone(),
                            });
                        }
                    }
                    if prompt_re.is_match(&text) {
                        violations.push(Violation {
                            path: relative.to_path_buf(),
                            code: "UNRESOLVED_PROMPT",
                            message: "ready document contains an authoring prompt".into(),
                        });
                    }
                }
            }

            if let Some(id) = values.get("Document ID") {
                if let Some(first) = ids.insert(id.clone(), relative.to_path_buf()) {
                    violations.push(Violation {
                        path: relative.to_path_buf(),
                        code: "DUPLICATE_DOCUMENT_ID",
                        message: format!("{id} first declared by {}", first.display()),
                    });
                }
            }
        }

        for capture in link_re.captures_iter(&text) {
            let target = capture[1].split('#').next().unwrap_or_default();
            if target.is_empty()
                || target.starts_with("http://")
                || target.starts_with("https://")
                || target.starts_with("mailto:")
            {
                continue;
            }
            checked_links += 1;
            let resolved = path.parent().unwrap_or(root).join(target);
            if !resolved.exists() {
                violations.push(Violation {
                    path: relative.to_path_buf(),
                    code: "BROKEN_LINK",
                    message: target.to_owned(),
                });
            }
        }
    }

    let contract_path = root.join("product-contract.json");
    match fs::read_to_string(&contract_path)
        .ok()
        .and_then(|text| serde_json::from_str::<serde_json::Value>(&text).ok())
    {
        Some(contract) => {
            let mut seen = BTreeSet::new();
            if let Some(paths) = contract["canonical_docs"].as_array() {
                for value in paths {
                    let Some(candidate) = value.as_str() else {
                        violations.push(Violation {
                            path: PathBuf::from("product-contract.json"),
                            code: "INVALID_CANONICAL_PATH",
                            message: "canonical path must be a string".into(),
                        });
                        continue;
                    };
                    if !seen.insert(candidate.to_owned()) {
                        violations.push(Violation {
                            path: PathBuf::from("product-contract.json"),
                            code: "DUPLICATE_CANONICAL_PATH",
                            message: candidate.to_owned(),
                        });
                    }
                    let repository_root = root.parent().unwrap_or(root);
                    if !repository_root.join(candidate).is_file() {
                        violations.push(Violation {
                            path: PathBuf::from("product-contract.json"),
                            code: "MISSING_CANONICAL_DOCUMENT",
                            message: candidate.to_owned(),
                        });
                    }
                }
            } else {
                violations.push(Violation {
                    path: PathBuf::from("product-contract.json"),
                    code: "MISSING_CANONICAL_DOCUMENTS",
                    message: "canonical_docs must be an array".into(),
                });
            }
        }
        None => violations.push(Violation {
            path: PathBuf::from("product-contract.json"),
            code: "INVALID_PRODUCT_CONTRACT",
            message: "file is missing or invalid JSON".into(),
        }),
    }

    // Before reporting: collect each governed document's Depends On metadata,
    // expand supported inclusive ID ranges, resolve each named document ID,
    // reject missing, ambiguous, or self-referential targets, and run a
    // cycle check over the directed dependency graph. Emit deterministic
    // MISSING_DEPENDENCY and DEPENDENCY_CYCLE violations with document paths.
    // Apply the governing architecture's authority-order constraints.
    // This implementation step is required; the snippet is not a complete validator.

    violations.sort_by(|left, right| {
        (&left.path, left.code, &left.message)
            .cmp(&(&right.path, right.code, &right.message))
    });
    if violations.is_empty() {
        Ok(ValidationReport {
            governed_documents,
            unique_ids: ids.len(),
            checked_links,
        })
    } else {
        Err(violations)
    }
}
```

Create `src/main.rs` to accept exactly one documentation-root argument, print a one-line success summary, print one violation per line to stderr, and exit 1 on validation failure.

- [ ] **Step 4: Run focused and repository-wide validation**

Run:

```bash
cargo test -p display-testing-doclint
cargo run -p display-testing-doclint -- docs
```

Expected: tests pass and the real documentation tree reports zero violations. Correct actual documentation defects rather than weakening a rule.

- [ ] **Step 5: Add root developer commands**

Create `justfile` with:

```make
set shell := ["bash", "-cu"]

fmt:
    cargo fmt --all --check

lint:
    cargo clippy --workspace --all-targets --all-features -- -D warnings

test-rust:
    cargo test --workspace --all-features

check-docs:
    cargo run -p display-testing-doclint -- docs

check: fmt lint test-rust check-docs
```

Create a root `README.md` that links to `docs/README.md`, identifies PHASE-000 as active, lists pinned toolchains, and documents `just check`. Create `.gitignore` entries for Rust target output, Flutter/Dart generated working state, IDE files, local environment files, OS metadata, and local `.chatgpt` operation receipts without ignoring governed documents.

- [ ] **Step 6: Mark documentation authority complete only after evidence passes**

Update SLICE-P00-001 to `Complete` and add a `Completion Evidence` subsection containing the exact commands, result status, and commit SHA after commit. Do not mark PHASE-000 complete.

- [ ] **Step 7: Commit**

```bash
git add .gitignore .flutter-version Cargo.toml Cargo.lock rust-toolchain.toml rustfmt.toml justfile README.md tools/doclint docs/implementation/phase-000/slice-p00-001-documentation-authority.md
git commit -m "build: establish governed repository foundation"
```

---

### Task 2: Implement Versioned Protocol and Render-Lease Primitives

**Files:**

- Modify: `Cargo.toml`
- Create: `crates/protocol/Cargo.toml`
- Create: `crates/protocol/src/lib.rs`
- Create: `crates/protocol/src/id.rs`
- Create: `crates/protocol/src/version.rs`
- Create: `crates/protocol/src/envelope.rs`
- Create: `crates/protocol/src/message.rs`
- Create: `crates/protocol/src/lease.rs`
- Create: `crates/protocol/src/auth.rs`
- Create: `crates/protocol/tests/canonical_json.rs`
- Create: `crates/protocol/tests/clock_domain_roundtrip.rs`
- Create: `crates/protocol/tests/lease_ordering.rs`
- Create: `crates/protocol/tests/fixtures/render_patch_v1.json`

**Interfaces:**

- Consumes: SPEC-CLIENT-001, SPEC-X-001, SPEC-X-003.
- Produces: `ProtocolVersion`, typed IDs, `Envelope<T>`, `ClientCommand`, `ClientEvent`, `RenderLease`, `RenderSequencer`, and `MessageAuthenticator`.

- [ ] **Step 1: Add the crate and failing canonical JSON test**

Add `crates/protocol` to workspace members. Create the crate with `serde`, `serde_json`, `thiserror`, `uuid`, and `blake3` from workspace dependencies.

Write a test that deserializes `render_patch_v1.json`, serializes it through `to_canonical_json`, and compares exact bytes. The fixture must include:

```json
{
  "protocol":{"major":1,"minor":0},
  "message_id":"00000000-0000-0000-0000-000000000001",
  "session_id":"00000000-0000-0000-0000-000000000002",
  "correlation_id":"00000000-0000-0000-0000-000000000003",
  "sender_clock_domain":"host",
  "sent_at_monotonic_ns":1000000,
  "body":{
    "type":"render_patch",
    "lease_id":"00000000-0000-0000-0000-000000000004",
    "sequence":7,
    "patch_id":"gray-050",
    "rgb":{"r":128,"g":128,"b":128,"bit_depth":8,"range":"full","encoding":"srgb"},
    "geometry":{"x_num":1,"x_den":4,"y_num":1,"y_den":4,"width_num":1,"width_den":2,"height_num":1,"height_den":2},
    "expected_mode":{"width_px":1920,"height_px":1080,"refresh_num":60,"refresh_den":1},
    "stabilization_ms":500,
    "valid_for_ms":3000
  }
}
```

- [ ] **Step 2: Verify the protocol test fails**

Run:

```bash
cargo test -p display-testing-protocol --test canonical_json
```

Expected: failure because the crate/types are not implemented.

- [ ] **Step 3: Implement IDs, versions, envelopes, and messages**

Use transparent UUID newtypes for `MessageId`, `SessionId`, `CorrelationId`, `BlockId`, `LeaseId`, and `ClientId`. Implement:

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub struct ProtocolVersion {
    pub major: u16,
    pub minor: u16,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum ClockDomain {
    Host,
    Device,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct Envelope<T> {
    pub protocol: ProtocolVersion,
    pub message_id: MessageId,
    pub session_id: Option<SessionId>,
    pub correlation_id: Option<CorrelationId>,
    pub sender_clock_domain: ClockDomain,
    pub sent_at_monotonic_ns: u64,
    pub body: T,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum ClientCommand {
    AcquireRenderLease(AcquireRenderLease),
    RenewRenderLease(RenewRenderLease),
    TransferRenderLease(TransferRenderLease),
    RenderPatch(RenderPatch),
    SafeBlank(SafeBlank),
    ReleaseRenderLease(ReleaseRenderLease),
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum ClientEvent {
    LeaseAccepted(LeaseAccepted),
    Presented(Presented),
    CommandRejected(CommandRejected),
    SafeBlankPresented(SafeBlankPresented),
}
```

Represent refresh as an integer rational and color as integer codes with explicit bit depth/range/encoding. Reject zero denominators, channel codes outside the declared bit depth, zero lease TTL, and command validity shorter than stabilization. Enforce TTL and validity on the receiver's local monotonic clock; host and device monotonic timestamps are not directly comparable. Preserve `sender_clock_domain` in canonical JSON roundtrips (fixture value `host`), reject unknown/missing domains, and do not correlate sender timestamps with receiver clocks without separately recorded offset and uncertainty.

Canonical JSON must recursively sort object keys, preserve array order, emit no insignificant whitespace, and reject non-integer numeric fields in wire structures.

- [ ] **Step 4: Implement lease ordering from failing tests**

Write tests for:

1. first sequence accepted;
2. identical duplicate sequence/body is idempotent;
3. duplicate sequence with different body is rejected;
4. lower sequence is replay;
5. receiver-local TTL expiry rejects and requests safe blank regardless of the sender clock epoch;
6. wrong session or owner rejects;
7. ownership transfer increments lease epoch and resets sequence only under the new epoch.

Implement:

```rust
pub enum SequenceDecision {
    Accept,
    Idempotent,
    Reject(ProtocolError),
}

pub struct RenderSequencer {
    lease: Option<RenderLease>,
    last: Option<AcceptedCommandDigest>,
}

impl RenderSequencer {
    pub fn acquire(&mut self, lease: RenderLease, now_ns: u64) -> Result<(), ProtocolError>;
    pub fn evaluate(&mut self, command: &Envelope<ClientCommand>, now_ns: u64)
        -> SequenceDecision;
    pub fn transfer(&mut self, transfer: &TransferRenderLease, now_ns: u64)
        -> Result<(), ProtocolError>;
    pub fn release(&mut self, lease_id: LeaseId) -> Result<(), ProtocolError>;
}
```

- [ ] **Step 5: Add authentication boundary without a production secret store**

Define:

```rust
pub trait MessageAuthenticator: Send + Sync {
    fn sign(&self, canonical_envelope: &[u8]) -> Result<Vec<u8>, AuthError>;
    fn verify(&self, canonical_envelope: &[u8], signature: &[u8])
        -> Result<(), AuthError>;
}
```

Provide only a deterministic test authenticator in this task. Production key storage and transport security remain future platform work. Ensure debug output redacts signature bytes.

- [ ] **Step 6: Run protocol verification**

```bash
cargo fmt --all --check
cargo clippy -p display-testing-protocol --all-targets -- -D warnings
cargo test -p display-testing-protocol
```

Expected: all protocol, canonicalization, validation, and lease tests pass.

- [ ] **Step 7: Commit**

```bash
git add Cargo.toml Cargo.lock crates/protocol
git commit -m "feat: define versioned display client protocol"
```

---

### Task 3: Implement SQLite State and Immutable Artifact Primitives

**Files:**

- Modify: `Cargo.toml`
- Create: `crates/store/Cargo.toml`
- Create: `crates/store/src/lib.rs`
- Create: `crates/store/src/database.rs`
- Create: `crates/store/src/migration.rs`
- Create: `crates/store/src/artifact.rs`
- Create: `crates/store/src/path.rs`
- Create: `crates/store/src/lab_ownership.rs`
- Create: `crates/store/migrations/0001_initial.sql`
- Create: `crates/store/tests/migrations.rs`
- Create: `crates/store/tests/exclusive_open.rs`
- Create: `crates/store/tests/artifact_acceptance.rs`
- Create: `crates/store/tests/artifact_recovery.rs`

**Interfaces:**

- Consumes: typed IDs and versions from `display-testing-protocol`.
- Produces: guarded `Store::open(StoreConfig) -> OwnedStore` (retaining OS-backed `LabOwnershipGuard`), `Store::transaction`, `ArtifactRepository::stage/accept/verify/recover`, schema version 1.

- [ ] **Step 1: Write failing migration and schema tests**

Create a test that opens a temporary database, asserts `PRAGMA foreign_keys = 1` and `journal_mode = wal`, runs migrations twice, and asserts exactly these runtime tables:

```text
schema_migration
protocol
device
session
mode_run
block
command_receipt
capability_snapshot
artifact
evidence_link
finding
override_record
domain_event
```

Assert no table name contains `phase` or `slice`.

- [ ] **Step 2: Run the migration test and verify it fails**

```bash
cargo test -p display-testing-store --test migrations
```

Expected: failure because the store crate/schema do not exist.

- [ ] **Step 3: Implement Store opening and migration 0001**

`Store::open` must first safely create/canonicalize the configured database parent and artifact-root identities, acquire nonblocking OS-backed exclusive locks on **both** (deterministic lock order, no stale-PID breaking), and retain the lock handles in the returned owned `Store`. If either lock is live, return typed `LabAlreadyOpen` without opening/migrating the database or replaying recovery; release a partially acquired guard. Only after ownership succeeds, open SQLite, enable foreign keys/WAL/5-second busy timeout, apply each embedded migration in one transaction, and reject a database newer than the binary. All production callers, including temporary Store tests and the later GUI/CLI, must use this guarded entrypoint; there is no unguarded migration-capable public opener.

The initial schema must include primary keys, foreign keys, immutable protocol content hash/version, session revision/state, mode-run identity and picture-preset attribution, block attempt/rejected-parent relation, idempotent command receipt, artifact blob hash/size/storage locator, session-scoped evidence-link identities, roles, acceptance outcomes, and context, findings, override reason/actor, and append-only domain events. Add indexes for session state, block/session, artifact hash, and event/session sequence.

- [ ] **Step 4: Write failing cross-process ownership and artifact acceptance/crash-recovery tests**

Use two **actual processes** for `Store::open` with same database, same artifact root, alias paths, first-open races, CLI-compatible roots, clean exit and simulated OS termination. Assert the second opener fails as `LabAlreadyOpen` before migrations or recovery, including same DB with different artifact root and same artifact root with different DB; an orphan lock pathname alone does not permanently block the next opener. Include these tests before artifact tests.

Cover:

1. staging streams bytes and computes BLAKE3;
2. accepting identical bytes twice is idempotent;
3. a relative hash-derived destination is used;
4. traversal, absolute paths, symlink escape, and Windows device names reject;
5. cancellation before rename removes staging;
6. injected failure after rename but before database commit is repaired on reopen;
7. missing accepted bytes and hash mismatch produce integrity failures;
8. derived artifacts record generator/version, ordered input hashes, and parameter hash;
9. identical source bytes in distinct sessions reference one content identity without merging their separate evidence-link metadata;
10. rejected camera candidate disposition is auditable without retaining original bytes, and no shared, accepted, pending-review, or golden-source bytes are ever pruned by a rejection (future capture-path integration, schema must not preclude it).

- [ ] **Step 5: Implement the artifact repository**

Implement:

```rust
pub enum EvidenceRole {
    Source,
    Accepted,
    Derived,
    Audit,
} // Contextual role on EvidenceLink, not intrinsic to a content-addressed byte blob.

pub struct StagedArtifact {
    pub staging_path: PathBuf,
    pub hash: ArtifactHash,
    pub size_bytes: u64,
}

pub trait ArtifactRepository {
    fn stage<R: std::io::Read>(
        &self,
        reader: R,
    ) -> Result<StagedArtifact, ArtifactError>;

    fn accept(
        &self,
        staged: StagedArtifact,
        link: EvidenceLink,
    ) -> Result<ArtifactRecord, ArtifactError>;

    fn verify(&self, id: ArtifactId) -> Result<ArtifactVerification, ArtifactError>;
    fn recover(&self) -> Result<RecoveryReport, ArtifactError>;
}
```

Use a staging directory under the configured artifact root, flush and sync staged bytes, atomically rename to a global blob hash-derived relative destination, then commit metadata and contextual `EvidenceLink` role. Never encode an evidence role into the blob's content identity. Recovery must reconcile only known staging/receipt states and never delete an unknown user file; later rejected-capture disposal must be guarded by a durable disposition and no-live-reference check, and never touch operator source directories.

- [ ] **Step 6: Run store verification**

```bash
cargo fmt --all --check
cargo clippy -p display-testing-store --all-targets -- -D warnings
cargo test -p display-testing-store
```

- [ ] **Step 7: Commit**

```bash
git add Cargo.toml Cargo.lock crates/store
git commit -m "feat: add durable state and artifact storage"
```

---

### Task 4: Implement the Session State Machine and Runtime Composition

**Files:**

- Modify: `Cargo.toml`
- Create: `crates/core/Cargo.toml`
- Create: `crates/core/src/lib.rs`
- Create: `crates/core/src/runtime.rs`
- Create: `crates/core/src/session/mod.rs`
- Create: `crates/core/src/session/state.rs`
- Create: `crates/core/src/session/command.rs`
- Create: `crates/core/src/session/event.rs`
- Create: `crates/core/src/session/service.rs`
- Create: `crates/core/src/ports.rs`
- Create: `crates/core/src/error.rs`
- Create: `crates/core/tests/state_matrix.rs`
- Create: `crates/core/tests/command_idempotency.rs`
- Create: `crates/core/tests/restart_reconfirmation.rs`
- Create: `crates/core/tests/global_job_serialization.rs`
- Create: `crates/core/tests/cross_process_lab_ownership.rs`
- Create: `crates/core/tests/restoration_after_terminal.rs`

**Interfaces:**

- Consumes: protocol IDs and `Store` repositories.
- Produces: `LabRuntime`, `SessionService`, `SessionCommand`, `SessionSnapshot`, `DeviceGateway` port, `MeasurementEngine` port, and `LabEvent`.

- [ ] **Step 1: Write the failing legal-transition matrix**

Build a table covering every state and command. The minimum legal forward path is:

```text
Draft --BeginPreflight--> Preflight
Preflight --MarkReady--> Ready
Ready --OpenOperatorGate--> AwaitingOperator
AwaitingOperator --StartBlock--> RunningBlock
RunningBlock --ValidateBlock--> ValidatingBlock
ValidatingBlock --AcceptBlock--> Ready
ValidatingBlock --RejectBlock--> NeedsRetake
NeedsRetake --CreateRetake--> Ready  # distinct operator authorization; not an automatic physical retake
Ready --RequestReconfiguration--> AwaitingReconfiguration   # only when next block needs changed device state
AwaitingReconfiguration --MarkReady--> Ready                 # verified observed state
Ready --Complete--> Complete
```

`Pause` is legal from nonterminal active states and must preserve an `InterruptionContext` containing the previous state, exact mode-run/block/attempt IDs, evidence checkpoint/completeness and outstanding work **before** showing `Paused`. `Abort` and `Fail` are legal from nonterminal states. `Reconfirm` is legal only from `Paused` with durable requirements and **must NOT unconditionally return `Ready`**. Reconfirm after physical/ownership reconciliation resolves by saved context: preflight -> its unfinished `Draft`/`Preflight` state; prior `Ready`/`AwaitingOperator` -> `Ready` only with no outstanding work and the old start gate revoked; unfinished reconfiguration -> `AwaitingReconfiguration` for explicit verification; intact complete evidence from `ValidatingBlock` (or fully checkpointed `RunningBlock`) -> `ValidatingBlock` for software-only decision; existing `NeedsRetake` -> `NeedsRetake`; incomplete/interrupted physical `RunningBlock` -> `NeedsRetake` only **after** a durable `Interrupted` disposition of the original attempt. The recovery path is the sole exception to normal `ValidatingBlock --RejectBlock -> NeedsRetake`; it never implicitly creates a new attempt. `CreateRetake` separately requires operator authorization and a distinct linked attempt. `AcceptBlock` never forces reconfiguration; `RequestReconfiguration` requires a next-block state difference. `Complete` requires required-mode-run acceptance and verified restoration. Retake requests never auto-trigger a physical measurement or capture; each `CreateRetake` requires a fresh operator decision and attempt ID with no lifetime limit. An idempotent retry of an existing command does not create a new physical attempt. Measurement-terminal outcomes reject new test execution, but outstanding safe-release and restoration obligations remain durable and retryable. Do not treat `Aborted` or `Failed` as proof that the device has been restored; partial exports remain possible for separately accepted findings.

- [ ] **Step 2: Verify the transition test fails**

```bash
cargo test -p display-testing-core --test state_matrix
```

- [ ] **Step 3: Implement domain state and pure transition function**

Implement:

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum SessionState {
    Draft,
    Preflight,
    Ready,
    AwaitingOperator,
    RunningBlock,
    ValidatingBlock,
    AwaitingReconfiguration,
    Paused,
    NeedsRetake,
    Complete,
    Aborted,
    Failed,
}

pub fn decide(
    snapshot: &SessionSnapshot,
    command: &SessionCommand,
) -> Result<Vec<DomainEvent>, SessionError>;
```

`decide` performs no I/O. It validates expected revision, the specification-owned transition table (`AcceptBlock -> Ready`, `RejectBlock -> NeedsRetake`, conditional `RequestReconfiguration`, independently verified `MarkReady`, and state/evidence-dependent `Paused -> Reconfirm` routing), exact mode-run/block/attempt attribution, interruption checkpoint, actor authority, and completion preconditions. Persist an interruption disposition and original attempt relation before allowing recovery to `NeedsRetake`; preserve an intact `ValidatingBlock` without restarting equipment. Model restoration as a separate durable `RestorationStatus` (`NotRequired`, `Pending`, `Restoring`, `Blocked`, `Verified`), not as an implied property of terminal measurement state. `apply` folds events into a snapshot. Exhaustive tests must prove no implicit default transition.

- [ ] **Step 4: Write failing durable idempotency tests**

Use a real temporary `Store`. Submit the same command ID/body twice and expect the identical stored outcome and unchanged revision. Submit the same command ID with different bytes and expect `CommandConflict` plus an integrity event. Inject failure before and after transaction commit.

- [ ] **Step 5: Implement SessionService**

Implement:

```rust
pub trait SessionService: Send + Sync {
    fn create(&self, command: CreateSession)
        -> Result<SessionSnapshot, SessionError>;
    fn execute(&self, command: SessionCommand)
        -> Result<SessionSnapshot, SessionError>;
    fn snapshot(&self, id: SessionId)
        -> Result<SessionSnapshot, SessionError>;
}

pub struct DurableSessionService<S: SessionRepository> {
    repository: S,
    clock: Arc<dyn Clock>,
    ids: Arc<dyn IdSource>,
}
```

Within one transaction: check command receipt, load snapshot, decide events, append events, update projection/revision, persist serialized command digest and outcome. Return only after commit. Enforce a single active lab session and serial lab jobs **within the process-owned lab store**, after exclusive cross-process OS locks for the canonical database identity and artifact root have been obtained by `LabRuntime::open`. Do not put safety, lease expiry, cancellation, or UI responsiveness behind the lab-job lock. Persist cleanup obligations and allow restoration retries to advance independently of an immutable measurement outcome. If a device remains restoration-`Blocked`, a later session may acquire lab ownership only after all previous render/transport ownership is released or expired, shared meter and capture rig are safe, and the operator durably records device-specific deferral; the old obligation stays blocked and retryable.

- [ ] **Step 6: Implement restart reconfirmation**

**Only after cross-process exclusive lab ownership succeeds**, on `LabRuntime::open` query nonterminal sessions and outstanding cleanup records, including those for `Aborted` or `Failed`. A state implying external physical action (`AwaitingOperator`, `RunningBlock`, `ValidatingBlock`, `AwaitingReconfiguration`, `NeedsRetake` if paused) becomes or remains `Paused` with a durable `InterruptionContext` and `PhysicalReconfirmationRequired` event; retain exact attempt, evidence checkpoint, pending reconfiguration and/or retake requirements. Recheck current physical/browser state and device ownership before recovery; divergence requires operator reconciliation. Reconfirm to the **appropriate saved work state**, never blindly to `Ready`. Do not preserve or reconstruct an active render lease. Incomplete `RunningBlock` gets an auditable interrupted attempt disposition before any new `CreateRetake`; complete retained evidence may go to offline validation of the same attempt.

- [ ] **Step 7: Implement runtime ports and composition**

Define object-safe `DeviceGateway` and `MeasurementEngine` traits with deterministic fake implementations supplied later. `LabRuntime::open(RuntimeConfig)` first canonicalizes the configured lab paths, then calls **the guarded `Store::open` from Task 3**; that Store acquires both OS locks and runs migrations while owning them. Hold the owned Store/guard inside `LabRuntime` for its entire lifetime; only after Store ownership and migrations succeed may runtime recovery, service construction, and `RuntimeReady` occur. Translate Store's lock-conflict into typed `RuntimeOpenError::LabAlreadyOpen`, without modifying an incumbent session. Never acquire the same OS lock twice through independent guards, bypass Store ownership in the CLI, or use stale-PID/mtime lock breaking. Process exit/crash releases OS locks even if the lock-file pathname remains.

- [ ] **Step 8: Verify single-flight execution and independent cleanup**

Add failure-injection tests proving `ValidatingBlock` evidence survives restart and can be accepted/rejected in its original attempt, `NeedsRetake -> Pause -> Reconfirm` cannot bypass `CreateRetake`, incomplete `RunningBlock` is durably marked interrupted then needs separately approved `CreateRetake`, and incomplete reconfiguration cannot be skipped. Also prove a rejected attempt cannot auto-start another physical run; an explicit new operator authorization produces exactly one retake; idempotent command retransmission cannot create a new attempt; and no arbitrary attempt-count cap exists. Also prove with **two actual processes** that a second opener of the same lab database or artifact root fails with `LabAlreadyOpen` before migrations/recovery/command admission, including path aliases and the CLI's persistent root, and that the lab may reopen after the owner exits/crashes with reconfirmation required. Prove two different sessions cannot execute lab work concurrently; a report job cannot overlap a capture or analysis job; safety and cancellation still run during a blocked lab job; aborted/failed sessions retain independent cleanup retry state without reopening measurement work. Include disconnected device A with blocked restoration, rejected attempt to start device B before verified shared-resource release, authorized durable deferral followed by B admission, and renewed A reconciliation after B completes.

- [ ] **Step 9: Run core verification**

```bash
cargo fmt --all --check
cargo clippy -p display-testing-core --all-targets -- -D warnings
cargo test -p display-testing-core
```

- [ ] **Step 10: Commit**

```bash
git add Cargo.toml Cargo.lock crates/core
git commit -m "feat: add durable session runtime"
```

---

### Task 5: Add the Deterministic Simulator and Recovery CLI

**Files:**

- Modify: `Cargo.toml`
- Create: `crates/simulator/Cargo.toml`
- Create: `crates/simulator/src/lib.rs`
- Create: `crates/simulator/src/clock.rs`
- Create: `crates/simulator/src/id_source.rs`
- Create: `crates/simulator/src/device.rs`
- Create: `crates/simulator/src/measurement.rs`
- Create: `crates/simulator/src/scenario.rs`
- Create: `crates/simulator/tests/foundation_recovery.rs`
- Create: `crates/lab-cli/Cargo.toml`
- Create: `crates/lab-cli/src/main.rs`
- Create: `crates/simulator/tests/golden/foundation-recovery.json`

**Interfaces:**

- Consumes: `LabRuntime`, `DeviceGateway`, `MeasurementEngine`, and real temporary storage.
- Produces: `ScenarioRunner::run` and `display-testing-lab-cli simulate foundation-recovery`.

- [ ] **Step 1: Write a failing recovery-scenario test**

The scenario must:

1. create a session with deterministic IDs;
2. enter preflight;
3. attach a fake capability snapshot;
4. mark ready;
5. open an operator gate;
6. start a fake block;
7. simulate process termination before validation;
8. reopen the same database/artifact root;
9. assert `Paused` and physical reconfirmation required;
10. reconfirm the old `RunningBlock` context and durably disposition its **incomplete** attempt as interrupted, leaving `NeedsRetake` (never silently reusing it);
11. explicitly authorize `CreateRetake`, start **the new linked attempt** and accept it after validation;
12. restore simulated state;
13. complete;
14. compare a stable JSON summary to the golden file.

- [ ] **Step 2: Verify the scenario test fails**

```bash
cargo test -p display-testing-simulator --test foundation_recovery
```

- [ ] **Step 3: Implement deterministic boundaries**

Implement a monotonic `DeterministicClock` advanced only by scenario steps and a `DeterministicIdSource` backed by a fixed queue. The fake device must model connection, capability snapshot, lease acquire/expire/reject, presentation receipts, safe blank, and separately retryable state restoration. Recovery scenarios must also include a complete previously checkpointed `ValidatingBlock` that resumes **software-only validation on the same attempt**, a paused `NeedsRetake` that remains `NeedsRetake`, a paused pending reconfiguration, and second-process lab-ownership rejection without corrupting the owner state. The fake measurement engine must model prepared, awaiting operator, running, imported, failed, and cancelled outcomes.

- [ ] **Step 4: Implement ScenarioRunner**

`ScenarioRunner::run(ScenarioDefinition)` uses the same runtime commands as production. Faults are explicit enum steps:

```rust
pub enum Fault {
    DisconnectClient,
    ExpireLease,
    CrashRuntime,
    FailMeasurementEngine,
    DuplicateCommand,
    ConflictCommand,
    CorruptArtifact,
}
```

No scenario uses wall-clock sleeps or random identifiers.

- [ ] **Step 5: Implement the CLI**

Use Clap:

```text
display-testing-lab-cli simulate SCENARIO [--root PATH] [--json]
```

Without `--root`, use a temporary directory and print it only in private diagnostics. With explicit `--root`, open through the **same exclusive cross-process ownership guard** as the GUI; do not migrate/recover an actively owned lab. With `--json`, stdout contains only the stable summary; logs go to stderr. Exit nonzero when actual and expected terminal outcomes differ.

- [ ] **Step 6: Verify deterministic recovery**

```bash
cargo test -p display-testing-simulator
cargo run -p display-testing-lab-cli -- simulate foundation-recovery --json
cargo run -p display-testing-lab-cli -- simulate foundation-recovery --json
```

Expected: tests pass and both CLI outputs are byte-identical.

- [ ] **Step 7: Commit**

```bash
git add Cargo.toml Cargo.lock crates/simulator crates/lab-cli
git commit -m "feat: add deterministic lab recovery simulator"
```

---

### Task 6: Add the Generated Rust/Flutter Bridge and Windows Operator Shell

**Files:**

- Modify: `Cargo.toml`
- Create: `crates/bridge/Cargo.toml`
- Create: `crates/bridge/src/lib.rs`
- Create: `crates/bridge/src/api.rs`
- Create: `crates/bridge/src/dto.rs`
- Create: `flutter_rust_bridge.yaml`
- Create: `packages/lab_bridge/pubspec.yaml`
- Create: generated files under `packages/lab_bridge/lib/src/generated/`
- Create: `packages/lab_bridge/lib/lab_bridge.dart`
- Create: `packages/lab_bridge/test/runtime_projection_test.dart`
- Create: Flutter-generated `apps/operator_app` for Windows
- Modify: `apps/operator_app/pubspec.yaml`
- Modify: `apps/operator_app/lib/main.dart`
- Create: `apps/operator_app/lib/app.dart`
- Create: `apps/operator_app/lib/features/runtime/runtime_screen.dart`
- Create: `apps/operator_app/test/runtime_screen_test.dart`

**Interfaces:**

- Consumes: `LabRuntime` application services.
- Produces: Windows-host-only generated Dart `LabBridgeApi` with `openLab`, `runtimeStatus`, `runFoundationScenario`, and event snapshots.

- [ ] **Step 1: Generate the Windows Flutter shell with the pinned SDK**

Verify:

```bash
flutter --version
```

Expected: Flutter 3.47.2.

Generate:

```bash
flutter create --platforms=windows --org com.whatobiplays --project-name display_testing_operator apps/operator_app
flutter create --template=package packages/lab_bridge
```

Remove generated counter-demo behavior and tests immediately; do not keep unused sample code.

- [ ] **Step 2: Write failing Rust bridge and Dart projection tests**

Rust test calls `open_lab` with a temporary root and asserts a versioned `RuntimeStatusDto::Ready`. Add a second-process open conflict case: the bridge surfaces `LabAlreadyOpen` without treating the incumbent's session as abandoned or performing recovery. Dart package test converts that DTO into a presentation projection and rejects an unknown DTO schema version. Operator widget test injects a fake bridge and expects Ready, Paused/Reconfirmation Required, and Failure states.

- [ ] **Step 3: Verify the tests fail**

```bash
cargo test -p display-testing-bridge
cd packages/lab_bridge && flutter test
cd ../../apps/operator_app && flutter test
```

- [ ] **Step 4: Implement the narrow bridge**

Pin both Rust and Dart `flutter_rust_bridge` dependencies to 2.13.0. Define only application-level methods:

```rust
#[flutter_rust_bridge::frb]
pub fn open_lab(config: RuntimeConfigDto) -> Result<RuntimeStatusDto, BridgeErrorDto>;

#[flutter_rust_bridge::frb]
pub fn runtime_status() -> Result<RuntimeStatusDto, BridgeErrorDto>;

#[flutter_rust_bridge::frb]
pub fn run_foundation_scenario(
    request: FoundationScenarioRequestDto,
) -> Result<FoundationScenarioResultDto, BridgeErrorDto>;
```

Do not expose `rusqlite::Connection`, repository traits, protocol internals, absolute private paths, or secret bytes. Store one process-scoped runtime behind an explicit initialized handle; tests must reset it through a test-only composition function rather than mutable global production state.

- [ ] **Step 5: Generate and drift-check bindings**

Install/run the exact code generator version:

```bash
cargo install flutter_rust_bridge_codegen --version 2.13.0 --locked
flutter_rust_bridge_codegen generate --config-file flutter_rust_bridge.yaml
```

Commit generated Dart/Rust output. Add `just bridge-generate` and `just bridge-check`; the check regenerates into a temporary worktree directory and compares bytes without modifying tracked output.

- [ ] **Step 6: Implement the Windows operator shell**

The screen shows:

1. application/toolchain version;
2. lab-root selection placeholder labeled unavailable until a later task supplies a picker;
3. runtime open state;
4. a button to run the deterministic Foundation recovery scenario;
5. the resulting terminal state and evidence hash;
6. a visible `Physical device qualification: NOT RUN` row.

The widget must not implement session transition rules or access SQLite. It calls the bridge and renders returned projections.

- [ ] **Step 7: Verify bridge and Windows shell**

```bash
cargo test -p display-testing-bridge
cd packages/lab_bridge && flutter analyze && flutter test
cd ../../apps/operator_app && flutter analyze && flutter test
flutter build windows --debug
```

Run the Windows build on Windows; report `NOT RUN` elsewhere rather than substituting another platform.

- [ ] **Step 8: Commit**

```bash
git add Cargo.toml Cargo.lock crates/bridge flutter_rust_bridge.yaml packages/lab_bridge apps/operator_app justfile
git commit -m "feat: add Windows operator foundation shell"
```

---

### Task 7: Add the Android 11+ ARM64 Client Shell

**Files:**

- Create: Flutter-generated `apps/android_client` for Android
- Modify: `apps/android_client/pubspec.yaml`
- Modify: `apps/android_client/android/app/build.gradle.kts`
- Modify: `apps/android_client/android/app/src/main/AndroidManifest.xml`
- Modify: `apps/android_client/lib/main.dart`
- Create: `apps/android_client/lib/app.dart`
- Create: `apps/android_client/lib/features/status/client_status_screen.dart`
- Create: `apps/android_client/test/client_status_screen_test.dart`
- Create: `apps/android_client/integration_test/shell_smoke_test.dart`
- Create: `packages/client_models/pubspec.yaml`
- Create: `packages/client_models/lib/client_models.dart`
- Create: `packages/client_models/test/client_status_model_test.dart`
- Modify: `justfile`

**Interfaces:**

- Consumes: client-scoped presentation and status DTOs from `packages/client_models`; has no `packages/lab_bridge` or `LabRuntime` dependency.
- Produces: Android package `com.whatobiplays.displaytesting.client` and a setup/status shell; no exact renderer.

- [ ] **Step 1: Generate the Android app and configure the fixed platform contract**

```bash
flutter create --platforms=android --org com.whatobiplays --project-name display_testing_client apps/android_client
flutter create --template=package packages/client_models
```

Set namespace/application ID to `com.whatobiplays.displaytesting.client`, `minSdk = 30`, and NDK ABI filters to only `arm64-v8a`. Add `packages/client_models` as a path dependency of `apps/android_client`, and reject direct or transitive `lab_bridge` imports or host-runtime FFI. Preserve the Android Gradle Plugin and Gradle versions generated by Flutter 3.47.2.

- [ ] **Step 2: Write a failing widget and manifest contract test**

The widget test expects:

1. client identity;
2. connection status Disconnected;
3. pairing unavailable until host transport exists;
4. Android API support statement 30+;
5. renderer status `Not implemented in Foundation`;
6. physical qualification `NOT RUN`.

Add repository tests that parse Gradle/manifest configuration and fail unless minSdk is 30, package ID matches exactly, the only ABI is arm64-v8a, and the Android app/client models do not depend on the host-only `lab_bridge`.

- [ ] **Step 3: Verify tests fail**

```bash
cd apps/android_client
flutter analyze
flutter test
```

Expected: widget/contract tests fail before shell implementation and configuration correction.

- [ ] **Step 4: Implement presentation-only shell**

Use a status model supplied by `packages/client_models`, separate from the Windows host-runtime bridge. Do not request network, storage, overlay, wake-lock, or privileged permissions in Foundation. Do not create SurfaceView/EGL rendering yet. The UI may show future capabilities as unavailable but must not include fake controls that appear operational.

- [ ] **Step 5: Build and inspect the ARM64 APK**

```bash
cd packages/client_models
flutter analyze
flutter test
cd ../../apps/android_client
flutter analyze
flutter test
flutter build apk --debug --target-platform android-arm64
```

Inspect the APK with Android build tools and assert there are no 32-bit native libraries. Assert the merged manifest minSdk is 30 and the application ID is exact.

- [ ] **Step 6: Add root command**

Add:

```make
build-android:
    cd apps/android_client && flutter build apk --debug --target-platform android-arm64
```

- [ ] **Step 7: Commit**

```bash
git add apps/android_client packages/client_models justfile
git commit -m "feat: add Android client foundation shell"
```

---

### Task 8: Add CI, Hardening Matrix, and Foundation Completion Evidence

**Files:**

- Create: `.github/workflows/ci.yml`
- Create: `docs/reference/foundation-verification-manifest.schema.json`
- Create: `verification/foundation/expected.json`
- Create: `crates/simulator/tests/foundation_fault_matrix.rs`
- Create: `crates/store/tests/schema_compatibility.rs`
- Create: `crates/protocol/tests/version_compatibility.rs`
- Create: `crates/core/tests/diagnostic_redaction.rs`
- Modify: `justfile`
- Modify: `docs/implementation/phase-000/slice-p00-002-repository-and-toolchain-bootstrap.md`
- Modify: `docs/implementation/phase-000/slice-p00-003-protocol-and-persistence-foundation.md`
- Modify: `docs/implementation/phase-000/slice-p00-004-simulator-and-workflow-skeleton.md`
- Modify: `docs/implementation/phase-000/slice-p00-005-foundation-hardening.md`
- Modify: `docs/phases/phase-000-foundation.md`

**Interfaces:**

- Consumes: all Foundation commands and evidence.
- Produces: CI gates and a schema-valid Foundation verification manifest with separate automated and physical statuses.

- [ ] **Step 1: Write failing hardening tests**

Add deterministic cases for:

1. protocol major mismatch;
2. supported minor negotiation;
3. replay and conflicting duplicate;
4. migration 0001 reapplication;
5. database newer than binary;
6. artifact crash at every stage/rename/commit checkpoint;
7. runtime crash in every external-action state;
8. client disconnect and lease expiry;
9. fake measurement failure;
10. diagnostic redaction of secrets, absolute paths, device serials, and network addresses;
11. generated-bridge drift;
12. schema/table/path scan for prohibited delivery terminology;
13. Android package dependency scan proving no import or runtime link to the Windows host bridge.

- [ ] **Step 2: Verify focused hardening tests fail**

```bash
cargo test -p display-testing-protocol --test version_compatibility
cargo test -p display-testing-store --test schema_compatibility
cargo test -p display-testing-simulator --test foundation_fault_matrix
cargo test -p display-testing-core --test diagnostic_redaction
```

- [ ] **Step 3: Implement only the missing hardening behavior**

Use the existing typed error, version, recovery, and diagnostic boundaries. Do not add PHASE-001 measurement behavior to make a Foundation test pass.

- [ ] **Step 4: Define the verification manifest**

The JSON schema requires:

```json
{
  "schema_version": 1,
  "head_sha": "0000000000000000000000000000000000000000",
  "toolchains": {
    "rust": "1.98.1",
    "flutter": "3.47.2",
    "flutter_rust_bridge": "2.13.0"
  },
  "automated": [
    {"gate":"docs","status":"PASS","command":"cargo run -p display-testing-doclint -- docs","evidence":"verification/foundation/docs.txt"},
    {"gate":"rust","status":"PASS","command":"cargo test --workspace --all-features","evidence":"verification/foundation/rust-tests.txt"},
    {"gate":"windows_operator_build","status":"PASS","command":"flutter build windows --debug","evidence":"verification/foundation/operator-windows.zip"},
    {"gate":"android_arm64_build","status":"PASS","command":"flutter build apk --debug --target-platform android-arm64","evidence":"verification/foundation/android-arm64.zip"}
  ],
  "physical": [
    {"gate":"display_client_qualification","status":"NOT RUN","reason":"Scheduled for Android Device Client delivery"},
    {"gate":"colourspace_qualification","status":"NOT RUN","reason":"Scheduled after real adapter and Android renderer"}
  ]
}
```

The shown object is the deterministic fixture. The generated CI manifest substitutes the run's real HEAD SHA and uploaded artifact paths. Allowed status values are `PASS`, `FAIL`, `NOT RUN`, and `BLOCKED`.

- [ ] **Step 5: Add CI jobs**

Use four jobs:

1. `rust-linux`: Rust pin, format, Clippy, workspace tests, docs validator, bridge drift.
2. `rust-windows`: Rust pin and workspace tests.
3. `operator-windows`: Flutter 3.47.2, analyze/test operator and shared Dart package, Windows Debug build, upload artifact.
4. `android-arm64`: Flutter 3.47.2, analyze/test Android and `client_models` (not the Windows `lab_bridge`), ARM64 Debug APK, manifest/ABI/dependency assertions, upload artifact.

Pin actions by full commit SHA during implementation, grant `contents: read` only, and set explicit timeouts. Do not add signing secrets.

- [ ] **Step 6: Run the complete local verification available on the current host**

```bash
just check
just test-foundation
just bridge-check
```

On Windows additionally run:

```powershell
just build-operator
```

For Android:

```bash
just build-android
```

- [ ] **Step 7: Inspect CI and record evidence truthfully**

Require all four jobs to pass. Download/inspect Windows and Android artifacts. Record physical gates as `NOT RUN`. A missing hosted runner or artifact is `BLOCKED`, not `PASS`.

- [ ] **Step 8: Update governed completion states**

Mark Foundation implementation slices Complete only when their own acceptance criteria and evidence pass. Mark PHASE-000 Complete only after all five slices pass and the verification manifest is committed. Append exact commands, CI run URL, artifact names/hashes, statuses, and commit SHAs.

- [ ] **Step 9: Final verification**

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo run -p display-testing-doclint -- docs
just bridge-check
```

Expected: all pass. Windows and Android build evidence must come from their appropriate jobs.

- [ ] **Step 10: Commit**

```bash
git add .github/workflows/ci.yml docs verification crates justfile
git commit -m "test: qualify display testing foundation"
```

## 3. Plan Completion Conditions

1. Every task ends in a compiling, tested commit.
2. `just check` passes from a clean checkout.
3. Hosted Windows operator and Android ARM64 builds pass and artifacts are retained.
4. The deterministic recovery scenario is byte-stable.
5. The schema, protocol, and artifact paths contain no delivery-planning terminology.
6. Documentation validation passes.
7. All Foundation implementation slices contain truthful completion evidence.
8. PHASE-000 physical display and ColourSpace qualification remain `NOT RUN`.
9. No PHASE-001 or later feature is introduced.
