# Specification: Bump Nushell Dependencies to v0.118.0

## 1. Overview
- **Track ID:** `bump_nushell_01180_20261225`
- **Target Nushell Version:** `0.118.0` (Released: `2026-12-19`)
- **Previous Nushell Version:** `0.117.0`
- **Version Delta:** `minor` (`0.117.0 -> 0.118.0`, **Mandatory** track per `nushell-update-evaluator` Step 2.5)
- **Rust MSRV:** `1.98.1+` `(source-checked: nushell/nushell Cargo.toml at tag 0.118.0; host rustc is 1.101.0)`
- **Objective:** Bump `nu_plugin_plot` and its Nushell SDK dependencies to `0.118.0`, confirm compatibility with v0.118.0 plugin crate changes, verify tests and live Nushell `0.118.0` plugin registration, update `conductor/tech-stack.md`, and land commits safely across `private` and public `main` branches.

---

## 2. Scope & Dependencies (`Cargo.toml`)
- **Package Version:** `0.117.0` -> `0.118.0`
- **Dependencies:**
  - `nu-plugin = "0.118.0"`
  - `nu-protocol = { version = "0.118.0", features = ["plugin"] }`
- **Dev-Dependencies:**
  - `nu-plugin-test-support = "0.118.0"`
  - `nu-plugin-engine = { version = "0.118.0", features = ["local-socket"] }`

---

## 3. Compatibility & Breaking Fix Requirements (Source-Checked Audit)
- `src/lib.rs`, `src/main.rs`, and `tests/functional.rs` rely on `SimplePluginCommand`, `EvaluatedCall`, `LabeledError`, `Value`, `PluginTest`, `IntoPipelineData`, and `Span`.
- **Source-checked at tag `0.118.0`:**
  - `SimplePluginCommand::run` signature is unchanged (`crates/nu-plugin/src/plugin/command.rs`).
  - `nu_plugin_plot` does **not** use `nu_protocol::engine::Call`, `eval_base`, `*_const`, `Value::date`, `Value::as_date`, or deprecated `ShellError` variants touched by PRs `#19707` and `#19626` `(source-checked)`.
  - Lighter plugin build expected (~59 fewer crates via `#19665`) `(release notes only)`.
- **Required Phase 1–2 checks:** Rebuild cleanly (`cargo clean && cargo build --release`) and resolve any compiler warnings or transitive dependency changes introduced during `Cargo.lock` resolution.

---

## 4. Branch Policy
- Track planning files (`conductor/`) live exclusively on branch `private` (`origin/private`).
- Public `main` (`origin/main`) receives only code, `Cargo.toml`, `Cargo.lock`, and public documentation changes — **never** `conductor/` artifacts.

---

## 5. BDD / Gherkin Acceptance Criteria

```gherkin
Scenario: Clean release build at Nushell v0.118.0
  Given Cargo.toml pins package version and all four nu-* crates to "0.118.0"
  And host rustc is >= 1.98.1
  When `cargo clean && cargo build --release` runs
  Then compilation succeeds with exit code 0 and Cargo.lock resolves 0.118.0 crates

Scenario: Functional test suite passes under 0.118.0 test support
  Given the updated build
  When `cargo test` runs
  Then all tests in tests/functional.rs pass without error

Scenario: Plugin registers and executes in Nushell 0.118.0
  Given Nushell 0.118.0 is installed on PATH
  When `plugin add ./target/release/nu_plugin_plot` and `plugin use plot` run
  Then `plot`, `hist`, and `xyplot` execute cleanly on valid and edge-case inputs
  And `plugin list | where name == "nu_plugin_plot"` reports the registered plugin

Scenario: Branch-safe commit and push
  Given all code, test, and documentation checks pass
  When changes are committed
  Then `conductor/` track updates stay on `private` and push to `origin/private`
  And `main` receives only code/Cargo/README updates and pushes to `origin/main`
```

---

## 6. Out of Scope
- Updating vendored crates (`src/color_plot/textplots`, `src/color_plot/drawille`).
- Adding new plot subcommands or changing plot formatting behavior.
- Modifying untracked local backup files (e.g. `conductor/archive/update_nushell_20260705/plan (2).md`).
