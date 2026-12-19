# Practice Exercises & Capstone: Workspaces, Persistence, Clap CLIs, and Testing

> **Capability & Provenance Notice (Generator-Created Adaptation):** The source course demonstrates compiler errors (`E0583`, `E0761`, `E0603`, `E0624`), runtime behaviors, Cargo tests, and Clippy diagnostics, but does not include standalone interactive exercise sheets or graded rubrics (`practice` capability ceiling: `medium`). Accordingly, every exercise, progressive hint, success criterion, retry loop, and capstone prompt below is an **inferred generator-created adaptation** grounded strictly in the source demonstrations. Solutions and the scored rubric are kept separately in `solutions/workspace-persistence-cli-solutions.md` (`disclosure: after-attempt`)—attempt the tasks before opening them.

## User Job

Diagnose and fix module/workspace visibility errors, validate SemVer and supply-chain choices, close JSON deserialization and file-save hazards, fix `ExitCode`/stream bugs, write boundary and UTF-8 tests, and resolve CI gate failures.

---

## Retry Loop

Follow this loop on each exercise before consulting the next hint or requesting the solution file:
1. **Read & Predict**: Read the prompt and predict the exact compiler error code, runtime bug, or command outcome before running tools.
2. **Implement / Diagnose**: Write or repair the code/manifest snippet.
3. **Verify Locally**: Run the relevant check (`cargo build`, `cargo run -p ...`, `cargo test`, `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo doc`).
4. **Compare Against Success Criteria**: If a check fails, inspect only **one** hint tier at a time (Hint 1 → Hint 2 → Hint 3) and retry.
5. **Review After Attempt**: Open `solutions/workspace-persistence-cli-solutions.md` only after completing an attempt or explicitly requesting the answer key.

---

## Focused Exercises

### Exercise 1 — Module Files, Workspace Imports, and `pub(crate)` Boundaries (Inferred Adaptation)

You are splitting a growing `parcel-label` binary into the `cxb-parcels` Cargo workspace (`parcels-core`, `parcels-cli`, `parcels-server`). During refactoring, you hit four issues:
1. `src/tracking.rs` and `src/tracking/mod.rs` both exist alongside `src/tracking/checks.rs`.
2. In `parcels-cli/src/main.rs`, `use parcels-core::tracking::TrackingCode;` fails to parse.
3. `parcels-cli` calls `parcel.can_move_to(&ParcelStatus::Sorted)`, which fails compilation.
4. `parcels-server/src/main.rs` is not built yet, but you want `cargo build` at the workspace root to compile cleanly.

**Tasks:**
- Identify the exact Rust compiler error codes for (1) and (3) and fix all four issues.
- Show the root `Cargo.toml` `[workspace]` settings (`resolver`, `members`) and `parcels-cli/Cargo.toml` dependency entry.
- Explain how `parcels-core/src/lib.rs` should expose `Parcel` as `parcels_core::Parcel`.

**Success Criteria:**
- Root `Cargo.toml` uses `[workspace]`, `resolver = "3"`, and lists all three members.
- No duplicate module root files exist; `parcels-cli` imports `parcels_core::...` with underscores and calls the public `advance_to` method instead of the `pub(crate)` helper.
- `parcels-server/src/main.rs` uses `todo!()` (and you explain why `todo!()` fits better than `unimplemented!()`).

<details>
<summary>Progressive Hints (Exercise 1)</summary>

- **Hint 1:** Check the two module root error rules (`E0583` vs. `E0761`) and how Cargo translates package hyphens into Rust crate identifiers.
- **Hint 2:** `pub(crate)` stops at the crate boundary (`E0624` when `parcels-cli` calls a `pub(crate)` method on `parcels-core`), and `pub use` shortens paths in `lib.rs`.
- **Hint 3:** `todo!()` diverges so any return type checks, signaling planned work, whereas `unimplemented!()` signals permanently unsupported behavior.

</details>

---

### Exercise 2 — SemVer Caret Ranges, Features, and Crate Vetting (Inferred Adaptation)

Your team plans to add JSON serialization and an unverified date helper crate. In `Cargo.toml`, you see:
- `serde = "1.0.5"`
- `mini_time = "0.3.1"`
- Someone proposes adding `serde_jsn` from memory and enabling `serde`'s `derive` feature.

**Tasks:**
1. State the exact version range Cargo permits for `serde = "1.0.5"` vs. `mini_time = "0.3.1"`, and explain what `Cargo.lock` vs. `cargo update` does.
2. Write the `cargo add` command to install `serde` with the `derive` feature.
3. Explain the compile-time security risk of adding an arbitrary crate and list the vetting and auditing tools/steps (`crates.io`, `docs.rs`, `cargo tree`, `cargo audit`, `cargo deny`).

**Success Criteria:**
- Correctly distinguishes `1.x` caret (`<2.0.0`) from `0.x` caret (`<0.4.0`).
- Identifies `serde_jsn` as a typosquatting hazard and explains build-time execution (`build.rs` and proc macros).
- Names `cargo tree -p serde` and automated `cargo audit` / `cargo deny` on every `Cargo.lock` change.

<details>
<summary>Progressive Hints (Exercise 2)</summary>

- **Hint 1:** Below `1.0.0`, SemVer in Cargo treats minor bumps as potentially breaking.
- **Hint 2:** Procedural macros (`derive`) and `build.rs` run arbitrary code on your machine during compilation, not only at runtime.
- **Hint 3:** Check `crates.io` + `docs.rs` before adding, `cargo tree` to inspect transitive crates, and RustSec-backed `cargo audit` / `cargo deny` whenever `Cargo.lock` changes.

</details>

---

### Exercise 3 — Validated JSON Deserialization and Atomic Saves (Inferred Adaptation)

Consider a `store.rs` draft that:
- Derives `Serialize, Deserialize` directly on `pub struct TrackingCode(String);` and `pub struct Parcel { ... }` with no `try_from` attribute.
- Implements `load` by returning `Ok(Vec::new())` on **any** `io::Error`.
- Implements `save` using `BufWriter::new(File::create(path)?)` and `serde_json::to_writer_pretty(&mut writer, parcels)?;` with no `flush()` and no temp file.

**Tasks:**
Identify and fix all four reliability/validation bugs in this design, including defining `StoreError` with `From` implementations.

**Success Criteria:**
- `TrackingCode` uses `#[serde(try_from = "String", into = "String")]` backed by `TryFrom<String>` (`.parse()`) and `From<TrackingCode> for String`.
- `Parcel` uses `#[serde(try_from = "ParcelRecord")]` to enforce the `30,000` g weight limit.
- `load` returns `Ok(Vec::new())` **only** when `e.kind() == io::ErrorKind::NotFound` and propagates other I/O errors.
- `save` writes to `path.with_extension("json.tmp")`, calls `writer.flush()?` explicitly before `Drop`, and finishes with `fs::rename(&tmp, path)?`.

<details>
<summary>Progressive Hints (Exercise 3)</summary>

- **Hint 1:** Think about what happens if a user hand-edits `parcels.json` to put `"hello"` as a tracking code or `50_000` as grams, or if permission is denied when reading `parcels.json`.
- **Hint 2:** `Drop::drop` returns `()`, so `BufWriter` silently drops flush errors; `File::create(path)` truncates the existing file before writing begins.
- **Hint 3:** Combine `Io(io::Error)` and `Json(serde_json::Error)` in `StoreError` with `impl From<...>` so `?` converts both cleanly.

</details>

---

### Exercise 4 — Declarative `clap` CLI, `stdout`/`stderr`, `ExitCode`, and `scangrep` (Inferred Adaptation)

A developer implements `parcels` and `scangrep` with these bugs:
1. `Command::Add` defines `grams: u32` instead of `weight: String`, bypassing `register`'s text validation.
2. `parcels list` prints warnings with `println!("warning: {e}")`.
3. When an error occurs after writing to `out: BufWriter<File>`, `main` calls `std::process::exit(1)`, leaving `report.txt` empty (`0` bytes).
4. Running `cargo run --bin scangrep pattern scan.log` fails because Cargo tries to parse `pattern` itself.

**Tasks:**
Fix all four issues, write the `#[derive(Parser)]` / `#[derive(Subcommand)]` definitions for `parcels` (`Add`, `List`, `Show`), and specify `scangrep`'s grep-style exit codes (`0`, `1`, `2`).

**Success Criteria:**
- `Command::Add` uses `{ code: String, weight: String, city: String }` and prints `Registered` only after `save` succeeds.
- Warnings use `eprintln!` (`stderr`) while primary records use `println!` (`stdout`).
- `main` returns `std::process::ExitCode` (`ExitCode::SUCCESS`, `ExitCode::FAILURE`, `ExitCode::from(2)`) so `Drop` flushes `BufWriter`.
- Secondary binary invocation uses `cargo run --bin scangrep -- <pattern> <file>`.

<details>
<summary>Progressive Hints (Exercise 4)</summary>

- **Hint 1:** Remember how `parcels list > parcels.txt` behaves when warnings go to `stdout` vs. `stderr`.
- **Hint 2:** `std::process::exit` halts immediately without unwinding/dropping locals; returning `ExitCode` from `main` runs `Drop` normally.
- **Hint 3:** Everything after `--` in `cargo run --bin scangrep -- ...` is forwarded to `scangrep`.

</details>

---

### Exercise 5 — Boundary, UTF-8, `Result`, Panic, and Integration Tests (Inferred Adaptation)

Write a test suite covering:
1. Unit tests in `parcels-core/src/pricing.rs` proving that shifting `0..=999` to `0..=1_000` (with `1_001..=4_999`) fails even though it compiles cleanly.
2. A `Result<(), ParcelError>` unit test in `parcels-core/src/parcel.rs` that registers `"CXB-48213-NY"` at `2_400` g and asserts `790`.
3. A `#[should_panic(expected = "too long")]` test for `label_line` (`text.len() <= 40`), plus explaining why `"Zürich"` reports `len() == 7` instead of `6`.
4. An integration test in `parcels-core/tests/prices.rs` and a `///` doc test on `pub fn register`.

**Success Criteria:**
- `assert_eq!(actual, expected)` follows actual-on-left, expected-on-right convention.
- Checks both sides of `999`/`1_000`, `4_999`/`5_000`, and `19_999`/`20_000`.
- Correctly identifies `tests/prices.rs` as an external crate that sees only `pub` items, vs. `#[cfg(test)] mod tests { use super::*; }` seeing private items.
- Explains UTF-8 byte length vs. `.chars().count()` on `"Zürich"`.

<details>
<summary>Progressive Hints (Exercise 5)</summary>

- **Hint 1:** Use `#[cfg(test)] mod tests { use super::*; }` inside source files, and put public-API-only integration tests under `tests/`.
- **Hint 2:** In doc tests, prefix setup `use` lines with `# ` so they compile and run without cluttering rendered HTML.
- **Hint 3:** `'ü'` encodes as 2 UTF-8 bytes, making `"Zürich".len() == 7`.

</details>

---

### Exercise 6 — Clippy Diagnostics and the 4-Command CI Gate (Inferred Adaptation)

Clippy reports two diagnostics on `weight.rs`:
1. `pub fn total_weight(...) -> u32 { ... return total; }` → `clippy::needless_return`
2. `pub fn is_heavy(p: &Parcel) -> bool { p.grams == p.grams }` → `clippy::eq_op`

**Tasks:**
- Explain why one diagnostic defaults to a warning and the other defaults to an error, fix both functions (or show when `#[allow(clippy::...)]` with a comment is appropriate), and list the exact four CI commands required before merging to `main`.

**Success Criteria:**
- Distinguishes `style` (`needless_return`, warning by default) from `correctness` (`eq_op`, `#[deny(...)]` error by default).
- Lists `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`, and `cargo doc`.

<details>
<summary>Progressive Hints (Exercise 6)</summary>

- **Hint 1:** In Rust, the trailing expression without a semicolon is already the function's return value; comparing `p.grams == p.grams` is a correctness bug.
- **Hint 2:** CI escalates Clippy warnings to errors using `-- -D warnings` and checks formatting without editing files using `--check`.

</details>

---

## Capstone Synthesis: End-to-End `cxb-parcels` Audit & Extension (Inferred Adaptation)

> **Note (Inference):** This capstone is a generator-created synthesis task combining Modules 7 and 9 concepts into one end-to-end engineering check.

Suppose you are adding a fourth binary package `parcels-export` to `cxb-parcels` that:
1. Lives as a workspace member in `cxb-parcels/Cargo.toml` and depends on `parcels-core` via a path dependency.
2. Uses `clap` (`--features derive`) with `parcels-export dump --input parcels.json --output summary.txt`.
3. Loads `parcels.json` via `parcels_core::store::load`, writes formatted lines to `summary.txt` through a `BufWriter<File>`, writes skipped-record warnings to `stderr`, flushes explicitly, and returns `ExitCode` (`0` on success, `1` on validation/I/O failure).
4. Passes `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` (including unit, `tests/` integration, and `///` doc tests in `parcels-core`), and `cargo doc`.

**Deliverable:** Outline the exact workspace manifest changes, `Cargo.toml` dependency declarations, Rust module/visibility choices (`pub` vs. `pub(crate)`), error/flush/exit-code safeguards, and the 4-command verification sequence. Then check your design against `solutions/workspace-persistence-cli-solutions.md`.
