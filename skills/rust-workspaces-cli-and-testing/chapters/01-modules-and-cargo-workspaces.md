# File-Backed Modules, Visibility, and Cargo Workspaces

## User Job

Split a growing single-file Rust binary into file-backed modules with explicit privacy boundaries, then extract shared domain rules into a reusable library crate inside a multi-package Cargo workspace.

## Learning Objectives

After completing this chapter, you will be able to:
- Split inline `mod` blocks in `src/main.rs` into dedicated `.rs` files without triggering `E0583` or `E0761`.
- Control item visibility using default privacy, `pub`, `pub(crate)`, `pub struct` field rules, and `pub enum` variant rules.
- Navigate the module tree with `crate::`, `super::`, `use`, and `pub use` re-exports.
- Structure a Cargo `[workspace]` (`resolver = "3"`) with a shared library crate (`parcels-core`) and multiple binary crates (`parcels-cli`, `parcels-server`).
- Use `todo!()` vs. `unimplemented!()` intentionally while building and running individual workspace packages with `cargo build` and `cargo run -p <package>`.

---

## 1. Why Single-File Programs Break Down and How File-Backed Modules Work

A Rust **module** is a named section of code with its own privacy boundary used to organize programs as a single file grows. When `src/main.rs` holds tracking codes, parcels, pricing rules, and the interactive desk loop across hundreds of lines, locating specific rules becomes tedious and every part of the file can access every other part's internals.

Writing `mod name;` with a semicolon inside `src/main.rs` tells the Rust compiler to load that module's body from `src/name.rs` (or `src/name/mod.rs`). In the CXB Parcels codebase, inline `mod tracking { ... }` blocks move into dedicated files (`tracking.rs`, `parcel.rs`, `parcel_status.rs`, `parcel_error.rs`, `pricing.rs`), leaving `src/main.rs` with five `mod` declarations and the desk loop:

```rust
mod tracking;
mod parcel;
mod parcel_status;
mod parcel_error;
mod pricing;
```

### The Crate Root Rule and Silent Ignored Files

A **crate** is a compilation unit whose compilation starts at its **crate root** (`src/main.rs` for a binary crate). Any `.rs` file sitting in `src/` that is not declared via `mod` from the crate root (directly or through a child module) is ignored silently—it is never compiled and produces no compiler warning.

### Missing Module Files (`E0583`) and Duplicate Module Roots (`E0761`)

- **`E0583` (`file not found for module`)**: Declaring `mod pricing;` without a matching file causes `cargo build` to fail with `error[E0583]: file not found for module 'pricing'` and a help note naming both `"src/pricing.rs"` and `"src/pricing/mod.rs"`.
- **Nested submodules and `E0761`**: When a module has submodules (for example, `tracking` containing `mod checks;` at `src/tracking/checks.rs`), `tracking`'s own code lives in **either** `src/tracking.rs` **or** `src/tracking/mod.rs`—**never both**. Having both files for the same module triggers compiler error `E0761`. Modern Rust code prefers `src/tracking.rs` over `src/tracking/mod.rs` so editor tabs display distinct filenames (`tracking.rs`, `parcel.rs`, `pricing.rs`) instead of multiple `mod.rs` tabs.

---

## 2. Privacy Boundaries, `pub(crate)`, and Module Paths

### Default Privacy and `E0603`

Items inside a module are **private by default**: they are visible only inside their own module and its child modules. Calling a private item from outside without `pub` triggers compiler error `E0603`. For example, if `src/main.rs` calls `pricing::price_for(grams)` while `src/pricing.rs` defines `fn price_for(grams: u32) -> u32` without `pub`, the compiler rejects it with `E0603` (`function 'price_for' is private`).

### `pub struct` vs. `pub enum`

Marking a type `pub` affects structs and enums differently:
- **`pub struct`**: Makes the struct type public, while its individual fields remain **private by default** unless each field is marked `pub`. This protects invariants (such as validated fields on `Parcel` or `TrackingCode`) from external mutation.
- **`pub enum`**: Automatically makes **all of its variants public** once the enum itself is marked `pub`.

### Crate-Internal Visibility with `pub(crate)`

`pub(crate)` makes an item public to every module within the same crate while keeping it hidden from external crates. Inside a single-crate binary, `pub(crate)` behaves like `pub`; however, once external crates depend on your library, `pub(crate)` lets you refactor internal helpers without breaking external callers.

In the CXB Parcels example, `Parcel` defines an internal transition-check helper (labeled `may_go_to` on the slide diagram `"Inside, yes. Outside, no."` and spoken as `can_move_to` in narration—both refer to the same `pub(crate)` helper on `Parcel`):

- Inside the crate (`main.rs`, `tracking`, `pricing`, `parcel_status`, `parcel_error`), modules can call it directly.
- From `another crate`, calling it is blocked by the crate boundary.

### Navigating Paths: `crate::`, `super::`, `use`, and `pub use`

- **Absolute paths (`crate::`)**: Start at the crate root from anywhere in the crate, e.g., `crate::tracking::TrackingCode`.
- **Relative parent paths (`super::`)**: Move one level up to the enclosing parent module. Inside `src/tracking/checks.rs`, `use super::CODE_LENGTH;` accesses the private `const CODE_LENGTH: usize = 12;` in parent `tracking` because child modules can see their ancestors' private items:

```rust
// src/tracking/checks.rs
use super::CODE_LENGTH;

pub fn length_ok(text: &str) -> bool {
    text.len() == CODE_LENGTH
}
```

- **`use` and `pub use`**: `use` imports an item into scope by its short name, while `pub use` re-exports a nested item at a shorter public path—which matters most when external crates depend on your crate's public API.

---

## 3. From Single-Binary Modules to Cargo Workspaces

### Why Modules Alone Cannot Share Rules Across Programs

Modules organize one binary program cleanly, but they stay locked inside that single program. They cannot share domain rules like `TrackingCode` and `pricing` with a separate scanner server binary. Copying `tracking.rs` (`code: 5 or 6 digits`) and `pricing.rs` into a second program causes **silent rule drift**: bug fixes land in one copy and are forgotten in the other, so the two programs disagree on which tracking codes are valid.

The architectural fix is to **extract shared rules into a library crate** instead of copying source files across binaries.

### Binary Crates, Library Crates, and Cargo Packages

Cargo distinguishes two crate kinds by their root source file:

| Crate Kind | Root File | `main()`? | Output |
| :--- | :--- | :--- | :--- |
| **Binary crate** | `src/main.rs` | Yes (`fn main()`) | Runnable executable |
| **Library crate** | `src/lib.rs` | No | Reusable code for other crates |

A **Cargo package** is a directory with a `Cargo.toml` manifest describing how to build its crates. A single package may hold **at most one library crate** and **any number of binary crates**.

### Workspace Definition (`cxb-parcels`) and Layout

A **Cargo workspace** groups multiple packages built together via a top-level `[workspace]` `Cargo.toml`. When `parcel-label` grows to three packages, the project folder is renamed `cxb-parcels` (preserving its Git history) and its root `Cargo.toml` replaces `[package]` with `[workspace]`:

```toml
[workspace]
resolver = "3"
members = ["parcels-core", "parcels-cli", "parcels-server"]
```

![cxb-parcels workspace layout and parcels-core five-module structure](../assets/workspace-cxb-parcels-layout.png)

Inside `cxb-parcels`:
1. **`parcels-core` (library package)**: Renames `main.rs` to `src/lib.rs` alongside `parcel.rs`, `parcel_error.rs`, `parcel_status.rs`, `pricing.rs`, and `tracking.rs`. Declares `pub mod` for all five modules (`pub mod parcel;`, `pub mod tracking;`, etc.) to expose them externally, and adds `pub use parcel::Parcel;` in `src/lib.rs` so downstream crates can import `parcels_core::Parcel` instead of `parcels_core::parcel::Parcel`.
2. **`parcels-cli` (binary package)**: Holds the desk CLI (`Command Line Interface`, operated by typing commands in a terminal such as `parcels` running `> add CXB-48213-NY 1250`) in `src/main.rs` and configures its `Cargo.toml` so clerks invoke `parcels`.
3. **`parcels-server` (binary package)**: Holds the server binary entry point in `src/main.rs`.

### Path Dependencies, Hyphen-to-Underscore Naming, and `E0624`

In `parcels-cli/Cargo.toml`, a **path dependency** links the sibling library directly from disk rather than a registry:

```toml
[dependencies]
parcels-core = { path = "../parcels-core" }
```

Two cross-crate rules apply immediately:
1. **Hyphens become underscores in Rust code**: Cargo converts hyphens in package names (`parcels-core`) to underscores in Rust identifiers (`parcels_core`), because Rust identifiers cannot contain hyphens. You must write `use parcels_core::tracking::TrackingCode;`; writing `use parcels-core::...` is a syntax error.
2. **`pub(crate)` blocks other workspace packages (`E0624`)**: Because `parcels-core` and `parcels-cli` are separate crates, `pub(crate) fn can_move_to(&self, to: &ParcelStatus) -> bool` (or `may_go_to`) in `parcels-core/src/parcel.rs` is invisible to `parcels-cli`. Calling `parcel.can_move_to(&ParcelStatus::Sorted)` from `parcels-cli` fails with `E0624` (`method 'can_move_to' is private`), directing callers to use the public `advance_to` method that enforces transition checks.

### Staging Work with `todo!()` vs. `unimplemented!()`

While `parcels-core` and `parcels-cli` are built first, `parcels-server/src/main.rs` can hold `fn main() { todo!() }`. Because `todo!()` diverges (never returns), it type-checks in any expected-value position so the whole workspace compiles, though `cargo run -p parcels-server` will panic at runtime with `not yet implemented`.

Both `todo!()` and `unimplemented!()` panic with `not yet implemented`, but they communicate different intent:
- **`todo!()`**: Implementation is planned and forthcoming.
- **`unimplemented!()`**: A case is not supported, with no promise that it ever will be.

### Shared `Cargo.lock`, Shared `target/`, and `-p` Execution

A Cargo workspace shares a **single top-level `Cargo.lock`** and a **single `target/` directory** at `cxb-parcels`. All three member packages resolve to the exact same locked dependency versions and compile shared dependencies once.

- Run `cargo build` at the workspace root to build all workspace members.
- Because the workspace contains multiple binary packages (`parcels-cli` and `parcels-server`), plain `cargo run` is ambiguous—pass `-p` to select the package, e.g., `cargo run -p parcels-cli`.

---

## Common Misconceptions

- **Misconception**: Putting a `.rs` file in `src/` automatically compiles it.
  - **Correction**: Files not reached via a `mod` chain from the crate root (`src/main.rs` or `src/lib.rs`) are silently ignored.
- **Misconception**: `pub struct Parcel` makes `Parcel`'s fields public, just like `pub enum ParcelStatus` makes variants public.
  - **Correction**: `pub enum` exposes all variants, whereas `pub struct` leaves every field private unless explicitly marked `pub`.
- **Misconception**: All packages in the same Cargo workspace share `pub(crate)` items.
  - **Correction**: Each package's library or binary is its own crate; `pub(crate)` in `parcels-core` is private to `parcels-cli` (`E0624`).

---

## Retrieval & Transfer Checks (Generator-Created Adaptation)

> **Note (Inference):** The prompts below are generator-created retrieval and transfer checks derived from the source demonstrations; they are not verbatim course quiz items.

1. **Retrieval**: You create `src/tracking.rs` AND `src/tracking/mod.rs` while moving `checks.rs` into `src/tracking/`. What compiler error occurs, and how do you fix it cleanly?
2. **Retrieval**: Why does `use parcels-core::Parcel;` fail to compile when `Cargo.toml` depends on `parcels-core = { path = "../parcels-core" }`?
3. **Transfer**: Suppose `cxb-parcels` adds a fourth binary package `parcels-audit` that needs to inspect `TrackingCode` but must not bypass `Parcel::advance_to` state-transition rules. Where should `TrackingCode` live, how should `parcels-audit` depend on it, and which visibility modifier keeps internal transition helpers inaccessible to `parcels-audit`?
