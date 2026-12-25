# Implementation Plan: Bump Nushell Dependencies to v0.118.0

> Read [`howto.md`](./howto.md) before starting implementation. Execute after Nushell `0.118.0` is installed on `PATH`.

---

## Phase 1: Cargo.toml Version Updates & Clean Build
- [x] Task: Verify baseline and Rust MSRV (`rustc --version` >= `1.98.1`, baseline `cargo test`) (`rustc 1.101.0`, no prior `target/`)
- [x] Task: Update `Cargo.toml` package `version`, `nu-plugin`, `nu-protocol`, `nu-plugin-test-support`, and `nu-plugin-engine` to `0.118.0`
- [x] Task: Run `cargo clean && cargo build --release` and confirm `Cargo.lock` resolves `0.118.0`
- [x] Task: Conductor - User Manual Verification 'Phase 1: Cargo.toml Version Updates & Clean Build' (Protocol in workflow.md)

---

## Phase 2: Breaking Fix Implementation & Warning Audit
- [x] Task: Audit compiler output (`cargo build 2>&1 | grep -i warning`) and fix any breaking API or deprecation warnings in `src/lib.rs` / `src/main.rs` (zero warnings)
- [x] Task: Verify clean release rebuild (`cargo build --release`)
- [x] Task: Conductor - User Manual Verification 'Phase 2: Breaking Fix Implementation & Warning Audit' (Protocol in workflow.md)

---

## Phase 3: Test Suite Updates & Verification
- [x] Task: Review `tests/functional.rs` for any `PluginTest` or `nu_protocol` adjustments (e.g. exact-zone date assertions if relevant) — none needed
- [x] Task: Run `cargo test` and verify 100% pass rate (4/4 functional + 6/6 doc-tests)
- [x] Task: Conductor - User Manual Verification 'Phase 3: Test Suite Updates & Verification' (Protocol in workflow.md)

---

## Phase 4: Integration Testing with Nushell Binary
- [x] Task: Register `~/.cargo/bin/nu_plugin_plot` (installed from `./target/release/nu_plugin_plot`) in Nushell `0.118.0` (`plugin add` + `plugin use plot`)
- [x] Task: Verify `plot`, `hist`, and `xyplot` on normal inputs (`seq 0 0.1 10 | math sin | plot`, etc.) and edge cases (`[]` clean error, `[5]`, negatives)
- [x] Task: Verify `plugin list | where name == "plot"` confirms healthy `0.118.0` protocol registration
- [x] Task: Conductor - User Manual Verification 'Phase 4: Integration Testing with Nushell Binary' (Protocol in workflow.md)

---

## Phase 5: Documentation, Branch-Safe Push & Cleanup
- [x] Task: Update `conductor/tech-stack.md` to Rust `1.98.1+` and Nushell/crates `0.118.0` (and `README.md` if version-pinned — none)
- [x] Task: Commit all track/code/lockfile/doc changes on `private`, rebase & push `origin private`
- [x] Task: Sync code-only updates (`Cargo.toml`, `Cargo.lock`, `src/`, `tests/` — never `conductor/`) to `main`, rebase & push `origin main`, then return to `private`
- [x] Task: Run final `cargo clean` to reclaim disk space
- [x] Task: Conductor - User Manual Verification 'Phase 5: Documentation, Branch-Safe Push & Cleanup' (Protocol in workflow.md)
