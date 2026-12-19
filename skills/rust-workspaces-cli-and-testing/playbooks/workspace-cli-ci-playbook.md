# Operational Playbook: Cargo Workspaces, Validated JSON Persistence, Clap CLIs, and CI Gates

## User Job

Execute the end-to-end Rust engineering workflow demonstrated across `cxb-parcels`: structure a multi-crate Cargo workspace, vet registry dependencies, add `TryFrom`-validated JSON persistence with atomic saves, build declarative `clap` CLIs and secondary `src/bin/` tools, and gate merges on the four-command CI pipeline.

> **Path Ordering Note:** Phases 1–5 below follow the selected thematic path (`Workspace -> Dependencies -> JSON Persistence -> Clap CLI -> Tests & CI`). Builders following the application-first path can start with Phases 3–4 (JSON Persistence and Clap CLI) after adding `serde`/`clap`, then extract `parcels-core` (Phase 1) and finalize Tests, CI, and SemVer/audit checks (Phases 5 and 2).

## Procedure

1. **Extract the shared workspace library (`parcels-core`)**: Rename `src/main.rs` to `src/lib.rs`, mark shared module declarations `pub mod`, and wire binary crates (`parcels-cli`, `parcels-server`) via workspace path dependencies (see Phase 1).
2. **Vet and audit `crates.io` dependencies**: Check `crates.io` and `docs.rs` for downloads, recent maintenance, maintainers, source links, and documentation before adding crates, then inspect `cargo tree` and run `cargo audit` / `cargo deny check` (see Phase 2).
3. **Implement `TryFrom`-validated JSON persistence and atomic saves**: Gate deserialization on domain invariants and write `save` to a temporary file (`path.with_extension("json.tmp")`), flush `BufWriter`, and replace the target via `fs::rename(&tmp, path)?` (see Phase 3).
4. **Build declarative `clap` CLIs**: Use `clap` (`--features derive`) with `#[derive(Parser)] struct Cli` and `#[derive(Subcommand)] enum Command` and `///` doc comments as `--help` text (see Phase 4).
5. **Separate streams and return `ExitCode` from `main`**: Write primary data to `stdout` (`println!`), warnings/errors to `stderr` (`eprintln!`), and return `std::process::ExitCode` instead of `std::process::exit` so `Drop` destructors flush buffered writers (see Phase 4).
6. **Enforce the four-command CI merge gate**: Gate merges to `main` on `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`, and `cargo doc` (see Phase 5).

---

## Phase 1: Split Modules and Extract a Workspace Library (`cxb-parcels`)

1. **Split inline modules out of `src/main.rs`**:
   - Replace inline `mod <name> { ... }` blocks with `mod <name>;` declarations (`tracking`, `parcel`, `parcel_status`, `parcel_error`, `pricing`).
   - Put each module's body in `src/<name>.rs`. For modules with submodules (e.g., `src/tracking/checks.rs`), use `src/tracking.rs` (not `src/tracking/mod.rs` alongside it) and access parent private constants like `CODE_LENGTH` via `use super::CODE_LENGTH;`.
2. **Create the `[workspace]` root `Cargo.toml`**:
   ```toml
   [workspace]
   resolver = "3"
   members = ["parcels-core", "parcels-cli", "parcels-server"]
   ```
3. **Configure `parcels-core` as the shared library**:
   - Rename `src/main.rs` to `src/lib.rs`.
   - Expose modules with `pub mod` and shorten common imports with `pub use parcel::Parcel;`.
   - Keep crate-internal helpers (such as `may_go_to` / `can_move_to`) marked `pub(crate)` so external workspace crates must call public validated methods (`advance_to`).
4. **Wire binary crates (`parcels-cli`, `parcels-server`)**:
   - In `parcels-cli/Cargo.toml`, add `parcels-core = { path = "../parcels-core" }`.
   - In Rust source files, import with underscores: `use parcels_core::tracking::TrackingCode;`.
   - Stub unfinished workspace binaries with `fn main() { todo!() }` so the workspace compiles.

![cxb-parcels workspace directory layout and parcels-core modules](../assets/workspace-cxb-parcels-layout.png)

### Expected State (Phase 1)
- Root `Cargo.toml` defines `[workspace]` with one shared `Cargo.lock` and `target/` directory.
- `parcels-core` compiles as a library (`src/lib.rs`), and `parcels-cli` + `parcels-server` compile as binaries (`src/main.rs`).

### Validation (Phase 1)
```bash
cargo build
cargo run -p parcels-cli
```

### Recovery (Phase 1)
- **`E0583` (`file not found for module`)**: Create the missing `src/<name>.rs` file or remove the stray `mod <name>;` line.
- **`E0761` (both `name.rs` and `name/mod.rs` exist)**: Remove `src/<name>/mod.rs` and keep `src/<name>.rs`.
- **`E0603` / `E0624` (private item or method)**: Add `pub` for items belonging to the public API; if `E0624` blocks a `pub(crate)` helper across crates, switch the binary caller to the intended public method (e.g., `advance_to`).
- **Syntax error on `use parcels-core::...`**: Replace hyphens with underscores (`use parcels_core::...`).

---

## Phase 2: Add and Vet `crates.io` Dependencies

1. **Copy the exact crate name** from `crates.io` / `docs.rs` (never type from memory to avoid typosquatting like `serde_jsn`).
2. **Inspect the crate before trusting it with build-time execution (`build.rs` / proc macros)**:
   - Check `crates.io` downloads, recent release date, maintainers, and repository link.
   - Check `docs.rs` documentation.
3. **Add dependencies with required features only**:
   ```bash
   cargo add serde --features derive
   cargo add serde_json
   cargo add clap --features derive
   ```
4. **Inspect transitive dependencies and audit `Cargo.lock`**:
   ```bash
   cargo tree -p serde
   cargo audit
   cargo deny check
   ```

### Expected State (Phase 2)
- `Cargo.toml` declares SemVer caret ranges (`^1.x` allows `<2.0.0`; `^0.3.x` allows `<0.4.0`).
- `Cargo.lock` pins exact resolved versions across all workspace members.

### Validation (Phase 2)
- `cargo tree -p serde` lists expected transitive crates (`serde_core`, `serde_derive`, `proc-macro2`, `quote`, `syn`, `unicode-ident`).
- `cargo audit` and `cargo deny` pass with zero unresolved advisories or policy violations on every `Cargo.lock` update.

### Recovery (Phase 2)
- **Vulnerable version pinned in `Cargo.lock`**: Run `cargo update` (or update the `Cargo.toml` range if a major bump is required) and re-run `cargo audit`.
- **Excessive transitive tree for a trivial task**: Replace the dependency with standard library code.

---

## Phase 3: Implement Validated JSON Persistence and Atomic Saves (`store.rs`)

1. **Construct paths portably**: Build `PathBuf` from `&Path` via `Path::new("data").join("parcels.json")`.
2. **Gate deserialization on domain invariants**:
   - On `TrackingCode(String)`: add `#[serde(try_from = "String", into = "String")]` with `TryFrom<String>` calling `.parse()` and `From<TrackingCode> for String`.
   - On `Parcel`: add `#[serde(try_from = "ParcelRecord")]` so `TryFrom<ParcelRecord>` enforces the `30,000` g weight limit.
3. **Define `StoreError`**: Combine `Io(io::Error)` and `Json(serde_json::Error)` with `From` implementations so `?` propagates both.
4. **Implement `load`**: Handle `e.kind() == io::ErrorKind::NotFound` by returning `Ok(Vec::new())`; propagate all other disk or JSON errors.
5. **Implement atomic `save`**:
   ```rust
   let tmp = path.with_extension("json.tmp");
   let mut writer = BufWriter::new(File::create(&tmp)?);
   serde_json::to_writer_pretty(&mut writer, parcels)?;
   writer.flush()?;
   fs::rename(&tmp, path)?;
   Ok(())
   ```
6. **Stream append-only logs (`scan.rs`)**: Wrap `File::open(path)?` in `BufReader::new(file)` and iterate `reader.lines()`.

### Expected State (Phase 3)
- Missing `parcels.json` on first run initializes cleanly as an empty list.
- Hand-edited invalid tracking codes or weights > `30,000` g fail at load time with `StoreError::Json` (reporting line and column).
- Interrupted writes leave `parcels.json` untouched with the last valid state.

### Validation (Phase 3)
- Load with no `parcels.json` → returns empty `Vec`.
- Edit `parcels.json` to drop a digit from a tracking code → fails with `StoreError::Json` line/column error.
- Run `add` and confirm `parcels.json` persists across restarts.

### Recovery (Phase 3)
- **Corrupted/invalid JSON on load**: Inspect the `StoreError::Json` line/column reported in the error message and repair or restore the JSON file before relaunching.
- **Silent write loss**: Verify `writer.flush()?` is called explicitly before `fs::rename` (never rely on `BufWriter::drop`).

---

## Phase 4: Build Declarative `clap` CLIs and `src/bin/` Utilities

1. **Define `Cli` and `Command` declaratively**:
   - Use `#[derive(Parser)]` on `Cli` and `#[derive(Subcommand)]` on `Command` (`Add { code: String, weight: String, city: String }`, `List`, `Show { code: String }`) with `///` doc comments for `--help`.
   - Call `register` then `save`, printing `Registered` only after `save` succeeds.
2. **Separate streams and return `ExitCode`**:
   - Primary data → `println!` (`stdout`); warnings/errors → `eprintln!` (`stderr`).
   - Return `std::process::ExitCode` from `main` instead of calling `std::process::exit`, ensuring `Drop` runs on `BufWriter` and other locals.
3. **Add secondary binaries under `src/bin/` (`scangrep.rs`)**:
   - Stream `scan.log` via `BufReader::lines().enumerate()`, warn to `stderr` with line numbers on malformed lines without aborting, and return `0` (match found), `1` (no match), or `2` (`ExitCode::from(2)` on operational error).

### Expected State (Phase 4)
- `parcels --help` lists subcommands from `///` comments; missing arguments trigger automatic `clap` diagnostics and nonzero exits.
- `parcels list > parcels.txt` writes clean data to `parcels.txt` while warnings stay on the terminal.

### Validation (Phase 4)
```bash
cargo run -p parcels-cli -- --help
cargo run -p parcels-cli -- add CXB-48213-NY 2400 Seattle
cargo run -p parcels-cli -- list
cargo run --bin scangrep -- CXB-5107 scan.log
```

### Recovery (Phase 4)
- **Empty `0`-byte output file on exit**: Replace `std::process::exit(...)` with returning `ExitCode` from `main` and add `writer.flush()?`.
- **Cargo rejects binary arguments**: Insert `--` after `--bin scangrep` (`cargo run --bin scangrep -- <pattern> <file>`).

---

## Phase 5: Enforce Tests and the Four-Command CI Gate

1. **Write layered tests in `parcels-core`**:
   - Unit tests (`#[cfg(test)] mod tests { use super::*; }`): test private helpers (`digits_ok`), price-band boundaries (`999`/`1_000`, `4_999`/`5_000`, `19_999`/`20_000`), `Result<(), ParcelError>` flows, `#[should_panic(expected = "...")]` (respecting UTF-8 byte `.len()`), and `matches!` error assertions.
   - Integration tests (`parcels-core/tests/*.rs`): test `pub` APIs (`use parcels_core::price_for;`).
   - Doc tests (`///` `# Examples` with `# ` hidden setup lines) and `# Errors` sections.
2. **Run the four-command CI merge gate**:
   ```bash
   cargo fmt --check
   cargo clippy -- -D warnings
   cargo test
   cargo doc
   ```

![CI server four-command gate: cargo fmt --check, cargo clippy -- -D warnings, cargo test, and cargo doc](../assets/m9-ci-four-command-gate.png)

### Expected State (Phase 5)
- All formatting, Clippy lints (with warnings treated as errors), unit/integration/doc tests, and HTML docs pass cleanly before merging to `main`.

### Validation (Phase 5)
- All four commands exit with status `0`.
- Inspect generated HTML docs locally with `cargo doc --open` when verifying public API docs.

### Recovery (Phase 5)
- **`cargo fmt --check` fails**: Run `cargo fmt` locally and re-check.
- **`cargo clippy -- -D warnings` fails**: Fix correctness (`clippy::eq_op`) and style (`clippy::needless_return`) findings, or apply a function-scoped `#[allow(clippy::...)]` with an explanatory comment only when justified.
- **`cargo test` fails at a boundary (`left: 450, right: 790`)**: Inspect the reported `file:line` and fix off-by-one inclusive range arms.
- **`cargo doc` fails**: Fix broken doc links or failing `# Examples` doctests.
