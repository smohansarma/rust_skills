# Cargo Project Workflow: `cargo new`, `check`, `build`, `run`, and `--release`

## Learning Objectives

- Explain why real multi-file Rust projects use **Cargo** instead of manual `rustc` invocations.
- Read `Cargo.toml` (`[package]`, `[dependencies]`) and explain the roles of `Cargo.lock` and `target/`.
- Apply the daily Cargo workflow (`cargo check` -> `cargo run` -> `cargo build --release`) and avoid benchmarking unoptimized `dev` builds.

## Why Cargo?

Multi-file projects (`main.rs`, `parcel.rs`, `label.rs`, `tracking.rs`) with third-party dependencies, tests, and build profiles quickly outgrow manual `rustc` commands. **Cargo** is Rust's official build tool and package manager—it compiles multi-file projects, downloads and tracks dependencies, and runs your code.

## Operational Playbook: Creating and Running a Project

### 1. Scaffold a Project (`cargo new`)

```bash
cargo new parcel_label
cd parcel_label
```

`cargo new parcel_label` generates:
- `Cargo.toml` — the human-readable project manifest:
  ```toml
  [package]
  name = "parcel_label"
  version = "0.1.0"
  edition = "2024"

  [dependencies]
  ```
- `src/main.rs` — starter code containing `fn main() { println!("Hello, world!"); }`.
- `.git/` and `.gitignore` — initialized automatically if the folder is not already inside a Git repository.

### 2. Run the Project (`cargo run`)

Executing `cargo run` compiles and executes the program:

```text
   Compiling parcel_label v0.1.0 (~/projects/parcel_label)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.48s
     Running `target/debug/parcel_label`
```

Followed by your program's stdout.

### 3. Manage Generated Files (`target/` vs. `Cargo.lock`)

| File / Folder | Purpose | Version Control Rule |
| :--- | :--- | :--- |
| `Cargo.toml` | Package metadata, edition (`"2024"`), and dependency declarations | **Commit to Git** |
| `Cargo.lock` | Records the exact resolved version of every dependency for reproducible builds | **Commit to Git** |
| `target/` | Generated compiler outputs (e.g., `target/debug/parcel_label`, `target/release/parcel_label`) | **Keep out of Git** (`.gitignore`) and **never edit manually** |

You can also run the compiled binary directly (`./target/debug/parcel_label`) without Cargo.

## Daily Workflow: `check` vs. `build` vs. `run`

| Command | What It Does | Speed / Use Case |
| :--- | :--- | :--- |
| `cargo check` | Parses, type-checks, and borrow-checks code **without** generating machine code | **Fastest** — run continuously while editing |
| `cargo build` | Full compile to executable without running it | When you only need the compiled binary |
| `cargo run` | Compiles (if changed) and runs the executable | Trying the program interactively |
| `cargo build --release` | Compiles with optimizations (`release` profile) into `target/release/` | **Required** before benchmarking or shipping |

![cargo check pipeline](../assets/vis-07-cargo-check-pipeline.png)

## Critical Warning: Never Benchmark or Ship `dev` Builds

Default `cargo build` / `cargo run` uses the **`dev`** profile (`[unoptimized + debuginfo]`), which optimizes for fast compile times during development—not runtime speed. For example, a `dev` build may compile in `0.48s` and run in `4.80s`, whereas `cargo build --release` compiles in `1.92s` and runs in `0.40s`. Always pass `--release` when measuring speed or shipping binaries.

## Retrieval & Transfer Check

- **Retrieval prompt:** Why is `cargo check` faster than `cargo build`, and which of `target/` and `Cargo.lock` should be committed to Git?
- **Transfer prompt:** A teammate reports that your new Rust parcel sorter is surprisingly slow when timed via `cargo run`. What is the first Cargo flag they missed?
