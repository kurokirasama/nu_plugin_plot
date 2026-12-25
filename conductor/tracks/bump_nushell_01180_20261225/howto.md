> **Starting point, not a contract.** Adapt, improve, or replace this guide as you learn during implementation; update it whenever you diverge.

# How-To: Implement `nu_plugin_plot` Nushell v0.118.0 Migration Track

Track ID: `bump_nushell_01180_20261225`

## Prerequisites
- Rust `1.98.1+` installed (host verified at `rustc 1.101.0`)
- Nushell `0.118.0` installed and available on `PATH`
- `nu_plugin_plot` baseline builds and tests pass at `0.117.0`
- GitHub remote configured (`origin`) with `private` (track branch) and `main` (public branch)

### Baseline Check Before Changes
```bash
cd /home/kira/Yandex.Disk/Development/linux/nushell/nu_plugin_plot
rustc --version
nu -n -c 'nu --version'
cargo test
cargo build --release
```

## Phase 1: Cargo.toml Version Updates & Clean Build

### 1.1 Update `Cargo.toml`
```toml
[package]
version = "0.118.0"

[dependencies]
nu-plugin = "0.118.0"
nu-protocol = { version = "0.118.0", features = ["plugin"] }
owo-colors = "3.5.0"
fnv = "1.0.7"
term_size = "0.3.2"

[dev-dependencies]
nu-plugin-test-support = "0.118.0"
nu-plugin-engine = { version = "0.118.0", features = ["local-socket"] }
```

### 1.2 Clean Build & `Cargo.lock` Update
```bash
cd /home/kira/Yandex.Disk/Development/linux/nushell/nu_plugin_plot
cargo clean
cargo build --release
git status --short Cargo.toml Cargo.lock
```

### 1.3 Check Warnings
```bash
cargo build 2>&1 | grep -i warning
```

## Phase 2: Breaking Fix Implementation & Warning Audit

Source-checked audit at tag `0.118.0` found **zero** expected breaking API hits in `nu_plugin_plot`:
- `src/lib.rs` uses `SimplePluginCommand`, `EvaluatedCall`, `LabeledError`, `Signature`, `SyntaxShape`, `Type`, `Value`, `Category`.
- `src/main.rs` uses `serve_plugin` and `MsgPackSerializer`.
- `tests/functional.rs` uses `PluginTest`, `IntoPipelineData`, `Span`, `Value`.
- None of the removed/changed APIs from PR `#19707` (`engine::Call`, `eval_base`, `*_const`) or PR `#19626` (`Value::date`/`as_date`) are referenced.
- If any unexpected compiler error or warning appears, apply the minimal fix in `src/` and re-run `cargo build --release`.

## Phase 3: Test Suite Updates & Verification
```bash
cargo test
```

## Phase 4: Integration Testing with Nushell `0.118.0`

### 4.1 Register Plugin
```nu
plugin add ./target/release/nu_plugin_plot
plugin use plot
```

### 4.2 Verify Commands & Edge Cases
```nu
seq 0 0.1 10 | math sin | plot
seq 1 100 | math random | hist
let x = seq 0 0.1 10; let y = $x | math sin; [$x $y] | xyplot

# Edge cases
[] | plot
[5] | plot
[-5 -3 -1 1 3 5] | plot
```

### 4.3 Verify Protocol Registration
```bash
nu -c 'plugin list | where name == "nu_plugin_plot"'
```

## Phase 5: Documentation, Branch-Safe Push & Cleanup

### 5.1 Update `conductor/tech-stack.md`
Update:
- Rust minimum version: `1.98.1+`
- `nu-plugin (v0.118.0)`
- `nu-protocol (v0.118.0)`
- `nu-plugin-engine (v0.118.0, local-socket feature)`
- `nu-plugin-test-support (v0.118.0)`

### 5.2 Commit & Push on `private` (Track + Code)
```bash
cd /home/kira/Yandex.Disk/Development/linux/nushell/nu_plugin_plot
git checkout private
git add Cargo.toml Cargo.lock src/ tests/ conductor/tech-stack.md conductor/tracks.md conductor/tracks/bump_nushell_01180_20261225
git commit -m "feat: Bump Nushell dependencies to 0.118.0"
git pull --rebase origin private
git push origin private
```

### 5.3 Sync Code-Only Changes to Public `main` (NO `conductor/`)
```bash
git checkout main
git pull --rebase origin main
git checkout private -- Cargo.toml Cargo.lock src/ tests/
git commit -m "feat(deps): Bump Nushell dependencies to 0.118.0"
git push origin main
git checkout private
```

### 5.4 Final Cleanup
```bash
cargo clean
```

## Common Pitfalls
- **Never commit `conductor/` to `main`** — keep track artifacts on `private`.
- **Always run `cargo clean` before rebuilding** so stale artifacts from `0.117.0` do not interfere.
- **Commit `Cargo.lock` alongside `Cargo.toml`** for reproducible plugin builds.
- **Leave untracked cloud-conflict copies alone** unless explicitly asked to clean them.
