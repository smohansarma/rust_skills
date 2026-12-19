# crates.io Dependencies, SemVer, Features, and Supply-Chain Vetting

## User Job

Add external dependencies from `crates.io` safely using `cargo add`, interpret SemVer caret requirements and `Cargo.lock` pinning, enable opt-in features such as `serde`'s `derive`, and vet direct and transitive crates against security and supply-chain risks.

## Learning Objectives

After completing this chapter, you will be able to:
- Add registry dependencies with `cargo add` and opt into optional crate features (`--features derive`).
- Interpret `MAJOR.MINOR.PATCH` Semantic Versioning and Cargo's default caret (`^`) behavior for both `>=1.0.0` and `0.x` crates.
- Distinguish `Cargo.toml` allowed version ranges from `Cargo.lock` exact pinned versions and `cargo update`.
- Explain why adding a crate grants build-time code execution via `build.rs` and procedural macros, and avoid typosquatting.
- Vet crates using `crates.io`, `docs.rs`, `cargo tree`, `cargo audit`, and `cargo deny`.

---

## 1. `crates.io`, `serde`, and `cargo add`

**`crates.io`** is Rust's public crate registry where developers publish and download reusable packages. Rather than hand-writing a parser and writer for a full file format when saving depot parcels to disk, developers pull standard registry crates such as **`serde`**, which serializes and deserializes Rust values to and from text formats like JSON.

Running `cargo add <crate>` inside a package directory (such as `parcels-core`) looks up the newest version on `crates.io` and appends it under `[dependencies]` in `Cargo.toml`—for example, `cargo add serde` or `cargo add thiserror` (alongside `anyhow` for application-level errors), writing entries such as:

```toml
[dependencies]
serde = "1.0.229"
thiserror = "2.0.21"
```

---

## 2. Semantic Versioning (SemVer), Caret Ranges, and `Cargo.lock`

### `MAJOR.MINOR.PATCH`

Semantic Versioning encodes compatibility promises in three numbers (e.g., `1.1.0`):
- **`PATCH`** (third number): increments for backward-compatible bug fixes.
- **`MINOR`** (middle number): increments for backward-compatible new features.
- **`MAJOR`** (first number): increments when breaking changes may occur.

### Default Caret (`^`) Requirements: `1.x` vs. `0.x`

A plain version string in `Cargo.toml` is a **caret (`^`) requirement** by default, **not** an exact pin:

| Declaration in `Cargo.toml` | Meaning | Permitted Releases | Excluded Releases |
| :--- | :--- | :--- | :--- |
| `serde = "1.0.5"` (`^1.0.5`) | Compatible `1.x` releases | `1.0.230`, `1.4.2`, `1.99.0` | `2.0.0` and higher |
| `foo = "0.3.1"` (`^0.3.1`) | Pre-1.0 minor bump may break callers | `0.3.2`, `0.3.9` (`0.3.x`) | `0.4.0` and `1.0.0` |

Below `1.0.0`, Cargo treats minor increments as potentially breaking, so `"0.3.1"` restricts updates to patch versions within `0.3.x`.

### `Cargo.toml` Ranges vs. `Cargo.lock` Pins

- **`Cargo.toml`** declares the **allowed version range** (e.g., `^1.0.5`).
- **`Cargo.lock`** records the **exact version picked** from that range (e.g., `version = "1.0.230"`), keeping builds identical across team laptops.
- Running **`cargo update`** advances dependencies to the newest compatible releases within their `Cargo.toml` ranges and rewrites `Cargo.lock`.

---

## 3. Opt-In Crate Features (`serde --features derive`)

**Crate features** are opt-in optional modules inside a crate. Unenabled features are not compiled, keeping build times shorter and compiled artifacts smaller.

Generating serialization code for custom structs and enums in `serde` requires enabling its `derive` feature:

```bash
cargo add serde --features derive
```

---

## 4. Supply-Chain Risks, Vetting, and Continuous Auditing

### Build-Time Code Execution Risk

Adding an external crate grants its authors **code execution on your machine during compilation**—before your program even runs:
- **Build scripts (`build.rs`)** execute before compiling a crate.
- **Procedural macros** (such as those powering `#[derive(Serialize, Deserialize)]`) execute code at compile time.

### Typosquatting Warning

Attackers publish lookalike crates with subtly misspelled names—such as `serde_jsn` (missing one letter from `serde_json`)—containing arbitrary payloads. **Never type crate names from memory**; always copy the exact crate name from its official `crates.io` page or documentation.

### Crate Vetting Checklist (`crates.io` and `docs.rs`)

Before adding a dependency, inspect:
1. Its **`crates.io`** page: download counts, last release date (recent maintenance), named maintainers, and source repository link.
2. Its documentation on **`docs.rs`** (where `crates.io` documentation is hosted).

A crate with few downloads and no documentation is not automatically malicious, but it requires closer review before trusting it with build-time execution.

### Transitive Dependencies (`cargo tree`) vs. Standard Library Code

Every crate pulls in **transitive dependencies**—crates that your direct dependency itself depends on. For example, adding `serde` with `derive` pulls in `serde_core`, `serde_derive`, `proc-macro2`, `quote`, `syn`, and `unicode-ident`, which you can inspect with:

```bash
cargo tree -p serde
```

A web framework can pull in dozens of transitive crates that you ship and trust. For small jobs, writing a few lines using the Rust standard library may be preferable to adopting a large dependency tree.

### Ongoing Audits: `cargo audit` and `cargo deny`

Run automated checks **every time `Cargo.lock` changes** rather than once a year:
- **`cargo audit`**: Checks every locked crate version in `Cargo.lock` against the public **RustSec** advisory database (for example, catching known vulnerable versions of `time`, `chrono`, or `smallvec`).
- **`cargo deny`**: Extends auditing to enforce license policies and banned-crate lists across the dependency graph.

---

## Common Misconceptions

- **Misconception**: Writing `serde = "1.0.229"` in `Cargo.toml` pins the build to `1.0.229` only.
  - **Correction**: `Cargo.toml` specifies a caret range (`>=1.0.229, <2.0.0`); `Cargo.lock` is what pins the exact resolved version until `cargo update` runs.
- **Misconception**: An untrusted crate can only cause harm if you call its functions at runtime.
  - **Correction**: Build scripts and procedural macros run arbitrary code on your machine during `cargo build` / `cargo check`.

---

## Retrieval & Transfer Checks (Generator-Created Adaptation)

> **Note (Inference):** The prompts below are generator-created retrieval and transfer checks derived from the source demonstrations; they are not verbatim course quiz items.

1. **Retrieval**: A crate in `Cargo.toml` is declared as `parser = "0.4.2"`. Will `cargo update` upgrade it to `0.5.0`? Why or why not?
2. **Retrieval**: What single command shows you `proc-macro2`, `quote`, and `syn` underneath `serde`, and what happens to build-time execution when `derive` is enabled?
3. **Transfer**: Your CI workflow updates `Cargo.lock` via Dependabot. Which two checks should run automatically on that pull request, and what distinct risks does each catch?
