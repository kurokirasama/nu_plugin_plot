# Implementation Plan: Bump Nushell Dependencies to v0.118.0

> Read [`howto.md`](./howto.md) before starting implementation. Execute after Nushell `0.118.0` is installed on `PATH`.

---

## Phase 1: Cargo.toml Version Updates & Clean Build
- [ ] Task: Verify baseline and Rust MSRV (`rustc --version` >= `1.98.1`, baseline `cargo test`)
- [ ] Task: Update `Cargo.toml` package `version`, `nu-plugin`, `nu-protocol`, `nu-plugin-test-support`, and `nu-plugin-engine` to `0.118.0`
- [ ] Task: Run `cargo clean && cargo build --release` and confirm `Cargo.lock` resolves `0.118.0`
- [ ] Task: Conductor - User Manual Verification 'Phase 1: Cargo.toml Version Updates & Clean Build' (Protocol in workflow.md)

---

## Phase 2: Breaking Fix Implementation & Warning Audit
- [ ] Task: Audit compiler output (`cargo build 2>&1 | grep -i warning`) and fix any breaking API or deprecation warnings in `src/lib.rs` / `src/main.rs`
- [ ] Task: Verify clean release rebuild (`cargo build --release`)
- [ ] Task: Conductor - User Manual Verification 'Phase 2: Breaking Fix Implementation & Warning Audit' (Protocol in workflow.md)

---

## Phase 3: Test Suite Updates & Verification
- [ ] Task: Review `tests/functional.rs` for any `PluginTest` or `nu_protocol` adjustments (e.g. exact-zone date assertions if relevant)
- [ ] Task: Run `cargo test` and verify 100% pass rate
- [ ] Task: Conductor - User Manual Verification 'Phase 3: Test Suite Updates & Verification' (Protocol in workflow.md)

---

## Phase 4: Integration Testing with Nushell Binary
- [ ] Task: Register `./target/release/nu_plugin_plot` in Nushell `0.118.0` (`plugin add` + `plugin use plot`)
- [ ] Task: Verify `plot`, `hist`, and `xyplot` on normal inputs (`seq 0 0.1 10 | math sin | plot`, etc.) and edge cases (`[]`, `[5]`, negatives)
- [ ] Task: Verify `plugin list | where name == "nu_plugin_plot"` confirms healthy protocol registration
- [ ] Task: Conductor - User Manual Verification 'Phase 4: Integration Testing with Nushell Binary' (Protocol in workflow.md)

---

## Phase 5: Documentation, Branch-Safe Push & Cleanup
- [ ] Task: Update `conductor/tech-stack.md` to Rust `1.98.1+` and Nushell/crates `0.118.0` (and `README.md` if version-pinned)
- [ ] Task: Commit all track/code/lockfile/doc changes on `private`, rebase & push `origin private`
- [ ] Task: Sync code-only updates (`Cargo.toml`, `Cargo.lock`, `src/`, `tests/`, `README.md` — never `conductor/`) to `main`, rebase & push `origin main`, then return to `private`
- [ ] Task: Run final `cargo clean` to reclaim disk space
- [ ] Task: Conductor - User Manual Verification 'Phase 5: Documentation, Branch-Safe Push & Cleanup' (Protocol in workflow.md)
