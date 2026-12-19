# Solutions & Scored Rubric: Workspaces, Persistence, Clap CLIs, and Testing

> **After-Attempt Disclosure:** This file contains worked answers and a scored rubric. Only consult it after completing your own attempt in `exercises/workspace-persistence-cli-practice.md` or explicitly requesting solutions.
>
> **Provenance Notice (Generator-Created Adaptation):** All worked solutions, diagnostic walkthroughs, and point rubrics below are **inferred generator-created adaptations** grounded strictly in the source demonstrations.

---

## Worked Solutions

### Solution 1 — Module Files, Workspace Imports, and `pub(crate)` Boundaries

1. **Duplicate module root (`src/tracking.rs` + `src/tracking/mod.rs`)**:
   - Compiler error: **`E0761`** (a module with submodules must place its code in *either* `src/tracking.rs` *or* `src/tracking/mod.rs`, never both).
   - Fix: Delete `src/tracking/mod.rs` and keep `src/tracking.rs` (modern Rust convention so editor tabs show distinct filenames rather than multiple `mod.rs` tabs), declaring `mod checks;` inside `src/tracking.rs`. (Note: missing both files causes `E0583`.)
2. **Hyphenated crate import**:
   - Fix: Cargo translates hyphens in package names (`parcels-core`) to underscores in Rust identifiers:
     ```rust
     use parcels_core::tracking::TrackingCode;
     ```
3. **`pub(crate)` boundary from `parcels-cli`**:
   - Compiler error: **`E0624`** (`method 'can_move_to' is private`; slide diagram labels the same helper `may_go_to`).
   - Fix: Because `parcels-core` and `parcels-cli` are separate crates in the workspace, `pub(crate)` hides internal helpers from `parcels-cli`. Call the public method `parcel.advance_to(...)` instead.
4. **Staging `parcels-server`**:
   - Put `fn main() { todo!() }` in `parcels-server/src/main.rs`. `todo!()` diverges (satisfies any return type) so `cargo build` compiles the workspace while signaling planned work (unlike `unimplemented!()`, which signals a permanently unsupported case).
5. **Manifests & re-export**:
   - Root `Cargo.toml`:
     ```toml
     [workspace]
     resolver = "3"
     members = ["parcels-core", "parcels-cli", "parcels-server"]
     ```
   - `parcels-cli/Cargo.toml`:
     ```toml
     [dependencies]
     parcels-core = { path = "../parcels-core" }
     ```
   - `parcels-core/src/lib.rs`: declare `pub mod` for `parcel`, `parcel_error`, `parcel_status`, `pricing`, and `tracking`, and add `pub use parcel::Parcel;` so callers can import `parcels_core::Parcel`.

---

### Solution 2 — SemVer Caret Ranges, Features, and Crate Vetting

1. **Version ranges**:
   - `serde = "1.0.5"` means `^1.0.5`: allows `>=1.0.5` and `<2.0.0` (e.g., `1.0.230`, `1.4.2`, `1.99.0`), excluding `2.0.0`.
   - `mini_time = "0.3.1"` means `^0.3.1`: below `1.0.0`, minor bumps may break callers, so only `0.3.x` patches (`>=0.3.1, <0.4.0`) are allowed; `0.4.0` and `1.0.0` are excluded.
   - `Cargo.toml` declares the allowed range; `Cargo.lock` pins the exact picked version for reproducible builds until `cargo update` resolves newer compatible versions and rewrites `Cargo.lock`.
2. **Command**:
   ```bash
   cargo add serde --features derive
   ```
3. **Security & vetting**:
   - **Risk**: `build.rs` scripts and procedural macros (such as `serde`'s `derive`) execute arbitrary code on your machine at compile time. `serde_jsn` is a typosquatting trap missing one letter from `serde_json`—always copy crate names from `crates.io` or official docs.
   - **Vetting & auditing**: Inspect `crates.io` (downloads, recent release date, maintainers, repo link) and `docs.rs`. Run `cargo tree -p serde` to inspect transitive crates (`serde_core`, `serde_derive`, `proc-macro2`, `quote`, `syn`, `unicode-ident`). Run `cargo audit` (RustSec advisories) and `cargo deny` (advisories + licenses + banned crates) on every `Cargo.lock` change.

---

### Solution 3 — Validated JSON Deserialization and Atomic Saves

1. **Enforce `TrackingCode` validation on deserialize**:
   ```rust
   #[derive(Serialize, Deserialize)]
   #[serde(try_from = "String", into = "String")]
   pub struct TrackingCode(String);
   ```
   Implement `TryFrom<String> for TrackingCode` calling `s.parse()` and `From<TrackingCode> for String` returning `c.0`.
2. **Enforce `Parcel` `30,000` g invariant on deserialize**:
   ```rust
   #[derive(Serialize, Deserialize)]
   #[serde(try_from = "ParcelRecord")]
   pub struct Parcel { /* ... */ }
   ```
   Implement `TryFrom<ParcelRecord> for Parcel` validating the `30,000` g weight limit so a hand-edited JSON file cannot bypass `register`.
3. **Separate `NotFound` from real disk errors in `load` + `StoreError`**:
   ```rust
   #[derive(Debug)]
   pub enum StoreError {
       Io(io::Error),
       Json(serde_json::Error),
   }

   impl From<io::Error> for StoreError {
       fn from(e: io::Error) -> Self { StoreError::Io(e) }
   }

   impl From<serde_json::Error> for StoreError {
       fn from(e: serde_json::Error) -> Self { StoreError::Json(e) }
   }
   ```
   In `load`, return `Ok(Vec::new())` **only** if `e.kind() == io::ErrorKind::NotFound`; propagate all other `io::Error`s via `?`.
4. **Atomic temp-file save with explicit flush**:
   ```rust
   let tmp = path.with_extension("json.tmp");
   let mut writer = BufWriter::new(File::create(&tmp)?);
   serde_json::to_writer_pretty(&mut writer, parcels)?;
   writer.flush()?;
   fs::rename(&tmp, path)?;
   Ok(())
   ```
   Explicit `writer.flush()?` is required because `BufWriter`'s `Drop` silently discards flush errors, and writing to `.json.tmp` before `fs::rename` prevents `File::create` truncation from destroying `parcels.json` on mid-write failure.

---

### Solution 4 — Declarative `clap` CLI, `stdout`/`stderr`, `ExitCode`, and `scangrep`

1. **`clap` definitions** (`cargo add clap --features derive`):
   ```rust
   #[derive(Parser)]
   struct Cli {
       #[command(subcommand)]
       command: Command,
   }

   #[derive(Subcommand)]
   enum Command {
       /// Register a new parcel
       Add { code: String, weight: String, city: String },
       /// List all saved parcels
       List,
       /// Show one parcel by tracking code
       Show { code: String },
   }
   ```
   `weight` stays `String` so `parcels-core`'s `register` performs weight validation. In `Add`, call `register` then `save`, and print `Registered` only after `save` succeeds.
2. **Stream separation**: Print parcels with `println!("{p}")` (`stdout`) and warnings with `eprintln!("warning: {e}")` (`stderr`) so `parcels list > parcels.txt` keeps warnings on the terminal.
3. **`ExitCode` instead of `std::process::exit`**: Change `fn main() -> std::process::ExitCode` and return `ExitCode::SUCCESS` or `ExitCode::FAILURE` so stack locals like `out: BufWriter<File>` run `Drop` and flush properly instead of leaving `report.txt` at `0` bytes.
4. **`scangrep` exit codes and invocation**:
   - `0` (`ExitCode::SUCCESS`): match(es) found
   - `1` (`ExitCode::FAILURE`): no matches found
   - `2` (`ExitCode::from(2)`): operational error (e.g., missing file)
   - Run via Cargo: `cargo run --bin scangrep -- <pattern> <file>` (`--` forwards arguments to `scangrep`).

---

### Solution 5 — Boundary, UTF-8, `Result`, Panic, and Integration Tests

1. **Unit boundary tests (`parcels-core/src/pricing.rs`)**:
   ```rust
   #[cfg(test)]
   mod tests {
       use super::*;

       #[test]
       fn edge_999_and_1000() {
           assert_eq!(price_for(999), 450);
           assert_eq!(price_for(1_000), 790);
       }

       #[test]
       fn edge_4999_and_5000() {
           assert_eq!(price_for(4_999), 790);
           assert_eq!(price_for(5_000), 1490);
       }

       #[test]
       fn edge_19999_and_20000() {
           // Verifies both sides of the 19_999 / 20_000 boundary
           let _ = price_for(19_999);
           let _ = price_for(20_000);
       }
   }
   ```
   With `0..=1_000 => 450`, `edge_999_and_1000` compiles cleanly with no warning yet fails `assert_eq!(price_for(1_000), 790)` with `left: 450`, `right: 790`.
2. **`Result` test (`parcels-core/src/parcel.rs`)**:
   ```rust
   #[test]
   fn registers_and_prices() -> Result<(), ParcelError> {
       let code = TrackingCode::parse("CXB-48213-NY")?;
       let parcel = Parcel::register(code, 2_400)?;
       assert_eq!(parcel.price(), 790);
       Ok(())
   }
   ```
3. **`#[should_panic]` and UTF-8 bytes**:
   ```rust
   #[test]
   #[should_panic(expected = "too long")]
   fn rejects_a_long_line() {
       label_line(&"X".repeat(41));
   }
   ```
   `str::len()` returns **UTF-8 byte length** (`"Zürich"` has 6 characters but 7 bytes because `'ü'` is 2 UTF-8 bytes), whereas `.chars().count()` returns `6`.
4. **Integration & doc tests**:
   - `parcels-core/tests/prices.rs` compiles as an external crate and can import only `pub` items (`use parcels_core::price_for;`), whereas `#[cfg(test)] mod tests { use super::*; }` inside `src/*.rs` can test private helpers like `digits_ok`.
   - Doc test on `pub fn register`:
     ```rust
     /// # Examples
     ///
     /// ```
     /// # use parcels_core::{Parcel, TrackingCode};
     /// let code = TrackingCode::parse("CXB-48213-NY")?;
     /// let parcel = Parcel::register(code, 2_400)?;
     /// assert_eq!(parcel.price(), 790);
     /// # Ok::<(), parcels_core::ParcelError>(())
     /// ```
     ```

---

### Solution 6 — Clippy Diagnostics and the 4-Command CI Gate

- **`clippy::needless_return`** belongs to the **`style`** category (warning by default): remove `return total;` and leave `total` as the trailing expression. If a specific location genuinely warrants keeping `return`, annotate only that function with `#[allow(clippy::needless_return)]` plus an explanatory comment.
- **`clippy::eq_op`** belongs to the **`correctness`** category (`#[deny(clippy::eq_op)]` error by default): `p.grams == p.grams` is always `true` and must be fixed to compare against the actual threshold.
- **Four-command CI gate**:
  1. `cargo fmt --check`
  2. `cargo clippy -- -D warnings`
  3. `cargo test`
  4. `cargo doc`

---

### Solution — Capstone Synthesis (`parcels-export`)

1. **Workspace wiring**: Add `"parcels-export"` to root `Cargo.toml` `[workspace] members`, and add `parcels-core = { path = "../parcels-core" }` and `clap = { version = "...", features = ["derive"] }` to `parcels-export/Cargo.toml` (importing `parcels_core::...` with underscores).
2. **Visibility**: `parcels-export` uses only `pub` exports from `parcels-core` (e.g., `parcels_core::store::load`, `parcels_core::Parcel`), respecting `pub(crate)` boundaries (`E0624`).
3. **Persistence & I/O safety**: `load` relies on `#[serde(try_from)]` validation on `TrackingCode` and `Parcel` (`ParcelRecord`) and handles `ErrorKind::NotFound` separately from disk/JSON `StoreError`. Writing `summary.txt` uses `BufWriter::new(...)` and calls `writer.flush()?` explicitly before returning `ExitCode`.
4. **CLI conventions**: `#[derive(Parser)]` parses `--input` and `--output`; records go to the output writer / `stdout`, warnings go to `eprintln!`, and `fn main() -> ExitCode` returns `ExitCode::SUCCESS` or `ExitCode::FAILURE` (never `std::process::exit`), ensuring `Drop` destructors run.
5. **Verification**: Run `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`, and `cargo doc` across the workspace (plus `cargo audit` / `cargo deny` if `Cargo.lock` changed).

---

## Scored Rubric (100 Points — Generator-Created Adaptation)

| Criterion | Max Points | Full-Credit Standard |
| :--- | :--- | :--- |
| **1. Modules & Workspace Boundaries** | 20 | Identifies `E0761` and `E0624`; uses `[workspace]` (`resolver = "3"`), `path` dependency, `parcels_core` underscore import, `pub use`, and `todo!()` vs. `unimplemented!()`. |
| **2. SemVer & Supply-Chain Vetting** | 15 | States `^1.0.5` (`<2.0.0`) vs. `^0.3.1` (`<0.4.0`), `Cargo.lock` vs. `cargo update`, `--features derive`, build-time execution risk, typosquatting check, and `cargo tree`/`cargo audit`/`cargo deny`. |
| **3. Validated JSON & Atomic Saves** | 20 | Applies `#[serde(try_from, into)]` for `TrackingCode` and `ParcelRecord` (`30,000` g), `ErrorKind::NotFound` guard, `StoreError`, `writer.flush()?`, and `.json.tmp` + `fs::rename`. |
| **4. Clap CLI, Streams & `ExitCode`** | 15 | Uses `weight: String`, `save` before `Registered`, `println!` vs. `eprintln!`, `fn main() -> ExitCode` (avoiding `process::exit` losing `BufWriter` data), and `0`/`1`/`2` + `--` for `scangrep`. |
| **5. Testing & UTF-8 Awareness** | 15 | Covers `#[cfg(test)] mod tests { use super::*; }`, `assert_eq!(actual, expected)`, boundary pairs, `Result<(), E>`, `#[should_panic(expected = "...")]`, UTF-8 byte `len()`, `tests/`, and `#` doctests. |
| **6. Clippy & 4-Command CI Gate** | 15 | Distinguishes `style` (`needless_return`) vs. `correctness` (`eq_op`), documents scoped `#[allow]` rationale, and specifies all 4 CI gate commands accurately. |
