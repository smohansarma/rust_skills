# Quick Reference & Decision Rules: Workspaces, File I/O, Clap CLIs, Testing, and Tooling

## User Job

Look up exact Rust module/visibility rules, workspace Cargo commands, SemVer caret behavior, `std::fs`/`serde` validation patterns, `clap`/`ExitCode` conventions, test placements, Clippy/doc conventions, and CI gate commands without re-reading full chapters.

---

## 1. Modules, Visibility, and Workspaces

### Module & Visibility Quick Reference

| Construct / Rule | Behavior | Compiler Error on Misuse |
| :--- | :--- | :--- |
| `mod name;` in crate root | Loads `src/name.rs` or `src/name/mod.rs` (prefer `name.rs`). | `E0583` if missing; `E0761` if **both** `name.rs` and `name/mod.rs` exist. |
| Unreferenced `.rs` file in `src/` | Silently ignored; never compiled. | None (silent). |
| Default item visibility | Private to its module and descendant modules. | `E0603` when called from outside without `pub`. |
| `pub struct` | Struct is public; **fields stay private** unless marked `pub`. | `E0616` / private field access if omitted. |
| `pub enum` | Enum and **all variants** are automatically public. | — |
| `pub(crate)` | Public across all modules in the **same crate**; hidden from external crates. | `E0624` when called from another workspace package (e.g., `parcels-cli` calling `may_go_to` / `can_move_to` in `parcels-core`). |
| `crate::` vs. `super::` | `crate::` starts at crate root; `super::` moves one level up to parent (sees parent private items like `CODE_LENGTH`). | — |
| `use` vs. `pub use` | `use` imports locally; `pub use` re-exports at a shorter public path (e.g., `pub use parcel::Parcel;` in `lib.rs`). | — |
| Package hyphen rule | `Cargo.toml` uses hyphens (`parcels-core`); Rust code uses underscores (`parcels_core`). | Syntax error if hyphen is used in `use`. |
| `todo!()` vs. `unimplemented!()` | Both diverge (fit any return type) and panic with `not yet implemented`. | Use `todo!()` for planned work; `unimplemented!()` for permanently unsupported cases. |

### Workspace Structure (`cxb-parcels`)

- **Binary crate**: `src/main.rs` root, has `fn main()`, compiles to executable.
- **Library crate**: `src/lib.rs` root, no `main()`, exposes reusable modules (`pub mod ...;`).
- **Package limits**: A directory with `Cargo.toml`; at most **1 library crate** + **any number of binary crates**.
- **Workspace root `Cargo.toml`**: `[workspace]`, `resolver = "3"`, `members = [...]`; shares **one `Cargo.lock`** and **one `target/`**.
- **Path dependency**: `parcels-core = { path = "../parcels-core" }`.
- **Workspace commands**:
  - `cargo build` — builds all workspace members.
  - `cargo run -p <package>` — required when multiple binary packages exist (e.g., `cargo run -p parcels-cli`).

---

## 2. `crates.io`, SemVer, Features, and Supply-Chain Decision Rules

### SemVer Caret (`^`) Rules

| `Cargo.toml` Entry | Effective Range | Allowed | Blocked |
| :--- | :--- | :--- | :--- |
| `"1.0.5"` (`^1.0.5`) | `>=1.0.5, <2.0.0` | `1.0.230`, `1.4.2`, `1.99.0` | `2.0.0+` |
| `"0.3.1"` (`^0.3.1`) | `>=0.3.1, <0.4.0` | `0.3.2`, `0.3.9` | `0.4.0`, `1.0.0` |

- `Cargo.toml` = allowed range; `Cargo.lock` = exact pinned pick until `cargo update`.
- Features are opt-in: `cargo add serde --features derive` (unenabled features are not compiled).

### Supply-Chain Vetting Decision Rules

- **Copy names from `crates.io` / `docs.rs`**, never from memory (guards against typosquatting like `serde_jsn`).
- **Remember build-time execution**: `build.rs` and proc macros (`derive`) execute on your machine during compilation.
- **Before adding**: Inspect `crates.io` (downloads, last release, maintainers, repo) and `docs.rs`.
- **Inspect transitive tree**: `cargo tree -p <crate>`; prefer `std` or small custom code over heavy frameworks for small tasks.
- **On every `Cargo.lock` change**: Run `cargo audit` (RustSec advisories) and `cargo deny` (advisories, licenses, banned crates).

---

## 3. `std::fs`, `serde` Validation, and Atomic Persistence

- **Paths**: `&Path` (borrowed view, like `&str`) vs. `PathBuf` (owned path, like `String`). Build with `Path::new("data").join("parcels.json")`.
- **Whole-file vs. streaming**: `fs::read_to_string(path)` / `fs::write(path, text)` vs. `BufReader::new(File::open(path)?).lines()` for line-by-line logs.
- **First-run missing file**: Check `e.kind() == io::ErrorKind::NotFound` to return `Ok(Vec::new())`; propagate all other `io::Error`s.
- **Error unification**: `StoreError { Io(io::Error), Json(serde_json::Error) }` with `From` impls enables `?` across disk and JSON errors (surfacing JSON line/column on bad input).
- **Mandatory deserialization gates**:
  - Newtype (`TrackingCode(String)`): `#[serde(try_from = "String", into = "String")]` + `TryFrom<String>` (`.parse()`) + `From<TrackingCode> for String`.
  - Struct invariants (`Parcel` `30,000` g cap): `#[serde(try_from = "ParcelRecord")]` + `TryFrom<ParcelRecord>`.
- **Mandatory safe-save pattern**:
  1. Stage in `let tmp = path.with_extension("json.tmp");` (avoids `File::create` truncating the live file before write succeeds).
  2. Wrap in `BufWriter::new(File::create(&tmp)?)`.
  3. Serialize with `serde_json::to_writer_pretty(&mut writer, parcels)?`.
  4. Call `writer.flush()?` explicitly (`BufWriter::drop` silently discards flush errors).
  5. Atomically swap with `fs::rename(&tmp, path)?`.

---

## 4. Clap CLIs, Streams, `ExitCode`, and `src/bin/`

- **`clap` derive**: `cargo add clap --features derive`; `#[derive(Parser)]` on `Cli`, `#[derive(Subcommand)]` on `Command`, `///` comments become `--help` text.
- **Keep CLI text unparsed when core validates**: `Command::Add { code: String, weight: String, city: String }` lets `parcels-core::register` validate weight; print `Registered` only after `save` succeeds.
- **Streams**: Results → `println!` (`stdout`); warnings/errors → `eprintln!` (`stderr`) so `parcels list > parcels.txt` stays uncorrupted.
- **Exit codes & `Drop` safety**:
  - `0` = success; nonzero (`1`, `2`, ...) = failure.
  - Return `std::process::ExitCode` from `main`—**never** `std::process::exit` when destructors (such as `BufWriter`) need to flush.
- **Multi-binary packages**: Files in `src/bin/*.rs` (e.g., `cli/src/bin/scangrep.rs`) become independent binaries.
  - Run with forwarded args: `cargo run --bin scangrep -- <pattern> <file>`.
  - `scangrep` grep convention: `0` = matches found, `1` = none found, `2` (`ExitCode::from(2)`) = operational error.

---

## 5. Testing, Clippy, Documentation, and CI Gate

### Test Kinds & Macros

| Feature | Usage & Rule |
| :--- | :--- |
| Unit tests | `#[cfg(test)] mod tests { use super::*; }` at bottom of `src/*.rs`; sees private items (`digits_ok`). |
| Integration tests | `tests/*.rs` next to `src/`; separate crates seeing **only `pub` library items** (binaries cannot be imported). |
| Doc tests | Code blocks in `///` `# Examples`; prefix hidden setup lines with `# `; executed by `cargo test`. |
| `assert!(cond)` | Fails if `false`. |
| `assert_eq!(actual, expected)` | Actual on left (`left: ...`), expected on right (`right: ...`). |
| `Result<(), E>` test | Allows `?` inside multi-step `#[test]` functions. |
| `#[should_panic(expected = "...")]` | Passes only if panic message contains substring. |
| `str::len()` vs. `.chars().count()` | `len()` counts **UTF-8 bytes** (`"Zürich".len() == 7`, chars == `6`). |
| `matches!(res, Err(...))` | Asserts expected enum/error pattern. |

### Tooling & CI Gate Commands

| Command | Purpose | Notes |
| :--- | :--- | :--- |
| `cargo fmt` / `cargo fmt --check` | Standardize layout / verify in CI | `--check` exits nonzero without editing files. |
| `cargo clippy` | Run 750+ lints | `correctness` (`clippy::eq_op`) denied by default; `style` (`clippy::needless_return`) warns by default. Override locally via `#[allow(clippy::...)]` + comment. |
| `cargo clippy -- -D warnings` | Escalate warnings to errors | Required in CI merge gate. |
| `cargo test` | Run unit, integration, and doc tests | Catches logic/boundary regressions (`edge_999_and_1000`) that compile cleanly. |
| `cargo doc` / `cargo doc --open` | Build HTML docs (`# Errors`, `# Examples`) | Read stdlib signatures (`<P: AsRef<Path>>`) and **Trait Implementations** (`From`/`Into`). |
