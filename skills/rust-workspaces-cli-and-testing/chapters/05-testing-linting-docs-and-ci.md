# Automated Testing, rustfmt, Clippy, Documentation, and CI Gates

## User Job

Write unit, integration, and doc tests that guard parsing, price-band edges, and state transitions, keep code formatted, linted, and documented with `rustfmt`, `clippy`, and `cargo doc`, and enforce all four checks as a CI merge gate.

## Learning Objectives

After completing this chapter, you will be able to:
- Write `#[test]` unit tests inside `#[cfg(test)] mod tests { use super::*; }` using `assert!`, `assert_eq!(actual, expected)`, `Result<(), E>`, `#[should_panic(expected = "...")]`, and `matches!`.
- Explain why `str::len()` measures UTF-8 bytes rather than characters (`"Zürich"` = 6 chars / 7 bytes) when asserting string limits.
- Separate unit tests (accessing private helpers) from `tests/` integration tests (public library APIs only) and `///` `# Examples` doctests.
- Catch off-by-one boundary regressions (`edge_999_and_1000`) by reading `cargo test` failure output.
- Enforce consistent style, lint hygiene, and HTML docs with `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`, and `cargo doc`.

---

## 1. Automated Testing in Cargo

Testing a CLI tool by hand (`cargo run -p parcels-cli -- add CXB-48213-NY 2400`) verifies behavior only once. Automated tests re-verify domain rules every time code changes—across new price bands, renamed fields, new subcommands, label fixes, new cities, or parser refactors.

In Cargo's built-in testing framework, a test is a zero-argument function annotated with `#[test]`: it **passes** if it completes without panicking and **fails** if it panics. `cargo test` discovers and executes all tests in the package.

### Unit Tests (`#[cfg(test)] mod tests`)

Unit tests normally live at the bottom of the source file inside a conditional module:

```rust
#[cfg(test)]
mod tests {
    use super::*;
    // ...
}
```

- **`#[cfg(test)]`** excludes test code from normal/release builds.
- **`use super::*;`** imports both public items (like `pub struct TrackingCode`) and private items in the parent module (such as `fn digits_ok(part: &str) -> bool` in `parcels-core/src/tracking.rs`).

### Assertions, Boundary Tests, and `Result<(), E>` Tests

- **`assert!(cond)`**: Panics if `cond` is `false`. Used for `TrackingCode::parse` positive (`parses_a_good_code`) and negative (`rejects_four_digits`) cases.
- **`assert_eq!(actual, expected)`**: Compares two values, panics if they differ, and prints `left` and `right` on failure. By Rust convention, put the **actual result on the left** and the **expected value on the right** so failure output (`left: 790`, `right: 450`) is consistent across tests.
- **Boundary edge tests**: Because off-by-one bugs hide at boundaries, `parcels-core/src/pricing.rs` tests both sides of every price-band edge:
  - `edge_999_and_1000`: `assert_eq!(price_for(999), 450)` and `assert_eq!(price_for(1_000), 790)`
  - `edge_4999_and_5000`: `assert_eq!(price_for(4_999), 790)` and `assert_eq!(price_for(5_000), 1490)`
  - `edge_19999_and_20000`: tests the upper band edge
- **Tests returning `Result<(), E>`**: A `#[test]` function can return `Result<(), ParcelError>`, enabling `?` inside multi-step tests and failing with the returned error if any step produces `Err`:

```rust
#[test]
fn registers_and_prices() -> Result<(), ParcelError> {
    let code = TrackingCode::parse("CXB-48213-NY")?;
    let parcel = Parcel::register(code, 2_400)?;
    assert_eq!(parcel.price(), 790);
    Ok(())
}
```

### `#[should_panic]`, UTF-8 Byte Length, and `matches!`

- **`#[should_panic(expected = "...")]`**: Tests code that is intended to panic, passing only if execution panics with a message containing the expected substring. In `parcels-core/src/label.rs`, `label_line` enforces `assert!(text.len() <= 40, "label line too long");` to catch internal caller bugs, and `#[test] #[should_panic(expected = "too long")] fn rejects_a_long_line()` passes `&"X".repeat(41)` to verify both the panic and its reason.
- **Qualification (`str::len()` bytes vs. chars)**: `str::len()` measures **UTF-8 byte length**, not Unicode character count. For example, `"Zürich"` has **6 characters** but **7 bytes** (because `'ü'` takes 2 bytes in UTF-8), which matters directly for byte-capped assertions like `label_line`'s 40-byte limit.
- **`matches!`**: Tests whether an expression matches an expected error pattern—for example, in `parcel::tests::cannot_skip_to_delivered`, verifying that `advance_to` from `Received` straight to `Delivered` returns an invalid-transition error.

### Catching Silent Compilation Regressions

If `price_for` boundaries are shifted to `0..=1_000 => 450` and `1_001..=4_999 => 790`, the code compiles cleanly with zero compiler warnings because the ranges still meet with no gap. `cargo test` immediately catches the regression in `edge_999_and_1000`, printing per-test `... ok` / `... FAILED` lines, `failures:` stdout with file and line (`parcels-core/src/pricing.rs:23:9`, `left: 450`, `right: 790`), and the summary (`8 passed; 1 failed`).

---

## 2. Unit Tests vs. Integration Tests vs. Doc Tests

| Test Kind | Location | Visibility Scope | How It Runs |
| :--- | :--- | :--- | :--- |
| **Unit tests** | `#[cfg(test)] mod tests` inside `src/*.rs` | Sees private + `pub` items via `use super::*;` | `cargo test` |
| **Integration tests** | `tests/*.rs` next to `src/` (e.g., `parcels-core/tests/prices.rs`) | Compiled as separate crates; sees **only `pub` library items** | `cargo test` |
| **Doc tests** | Fenced code blocks inside `///` doc comments | Compiled and executed as external examples | `cargo test` |

Integration tests are a key reason core logic belongs in `parcels-core` rather than a binary crate: binary functions cannot be imported by `tests/` integration tests (though integration tests can spawn a binary as a subprocess and inspect `stdout`).

In `parcels-core/src/parcel.rs`, a doc test on `pub fn register` uses `# ` to hide setup lines in rendered HTML while still compiling and running them under `cargo test`:

```rust
/// # use parcels_core::{Parcel, TrackingCode};
/// let code = TrackingCode::parse("CXB-48213-NY")?;
/// let parcel = Parcel::register(code, 2_400)?;
/// assert_eq!(parcel.price(), 790);
```

If documentation drifts out of date, `cargo test` fails the build.

---

## 3. Formatting, Clippy Lints, and Documentation (`cargo doc`)

### `rustfmt` (`cargo fmt`)

`cargo fmt` reformats every `.rs` file in a package to one standard style (indentation, line breaks, spacing) so code reviews focus on logic rather than whitespace. Running `cargo fmt --check` fails without modifying files if any file differs from standard formatting.

### `cargo clippy`

`cargo clippy` runs **750+ lints** for code that compiles cleanly but is likely wrong, slow, or hard to read, emitting `rustc`-style diagnostics (`--> src/weight.rs:8:5`, `help:`, and `note:` naming the lint):

- **Example (`clippy::needless_return`)**: Ending `total_weight` with `return total;` compiles cleanly, but Clippy flags `warning: unneeded 'return' statement`, `help: remove 'return'`, because the last expression in a Rust function is already its return value.
- **Categories and defaults**: Clippy groups lints into categories (`correctness`, `suspicious`, `style`, `complexity`, `perf`). Correctness lints like `clippy::eq_op` (`pub fn is_heavy(p: &Parcel) -> bool { p.grams == p.grams }`) are **denied as errors by default** (`#[deny(clippy::eq_op)] on by default`), whereas style lints like `needless_return` default to warnings.
- **Scoped overrides**: When a lint does not fit a specific function, place `#[allow(clippy::...)]` directly above that item accompanied by a comment explaining why, rather than silencing the lint crate-wide.

### Documentation (`///` and `cargo doc --open`)

Triple-slash `///` comments document the item immediately below them. Running `cargo doc --open` builds HTML documentation pages and opens them in a browser using standard Rust headings (`# Errors`, `# Examples`)—the same format `docs.rs` builds for crates published on `crates.io`.

Reading stdlib documentation (`doc.rust-lang.org/std/fs/fn.read_to_string.html`) reveals two practical habits:
1. **Reading generic signatures**: `fn read_to_string<P: AsRef<Path>>(path: P) -> io::Result<String>` expresses flexibility—it accepts `&str`, `String`, or `PathBuf`, followed by `Errors` (nonexistent path or invalid UTF-8) and copyable `Examples`.
2. **Reading Trait Implementations**: Checking a type's **Trait Implementations** section answers whether values can be compared, used as `HashMap` keys, or converted via traits like `From`/`Into` (for example, `PathBuf` implements `From<String>`, enabling `.into()`).

---

## 4. The Four-Command CI Merge Gate

A CI server gates merges to `main` on four commands; if any fails, the pull request waits until fixed:

![CI merge gate pipeline running cargo fmt --check, cargo clippy -- -D warnings, cargo test, and cargo doc](../assets/m9-ci-four-command-gate.png)

1. **`cargo fmt --check`** — verifies standard layout without rewriting files.
2. **`cargo clippy -- -D warnings`** — escalates Clippy warnings to errors so style/complexity/suspicious lints cannot slip through.
3. **`cargo test`** — runs all unit, integration, and doc tests.
4. **`cargo doc`** — verifies documentation builds cleanly.

---

## Common Misconceptions

- **Misconception**: If `price_for` range arms cover every `u32` with no gap, `cargo check` / `cargo build` will catch off-by-one band shifts.
  - **Correction**: The compiler only checks exhaustiveness; boundary tests like `edge_999_and_1000` are required to catch `0..=1_000` vs. `0..=999`.
- **Misconception**: `tests/` integration tests can test private helper functions like `digits_ok` in `tracking.rs`.
  - **Correction**: Files under `tests/` compile as separate external crates and can only import `pub` items from a library crate (`parcels-core`).

---

## Retrieval & Transfer Checks (Generator-Created Adaptation)

> **Note (Inference):** The prompts below are generator-created retrieval and transfer checks derived from the source demonstrations; they are not verbatim course quiz items.

1. **Retrieval**: Where do unit tests, integration tests, and doc tests live, and which of the three can access private `fn digits_ok` inside `src/tracking.rs`?
2. **Retrieval**: Why does `label_line("Zürich")` count `7` instead of `6` when checking `text.len() <= 40`?
3. **Transfer**: A colleague commits a PR where `cargo test` passes locally, `cargo clippy` prints one `clippy::needless_return` warning, and `cargo fmt` was not run. Which of the four CI gate commands fail, and why?
