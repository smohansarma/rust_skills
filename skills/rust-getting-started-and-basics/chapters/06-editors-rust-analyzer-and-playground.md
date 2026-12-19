# Code Editors, `rust-analyzer` Diagnostics, and the Rust Playground

## Learning Objectives

- Explain why Rust developers prefer code editors with `rust-analyzer` over plain text editors.
- Name the four IDE capabilities provided by `rust-analyzer`.
- Contrast the Rust Playground (`play.rust-lang.org`) with a local Cargo project and explain why Rust has no REPL.

## Plain Text vs. Code Editors

Rust source files (such as `main.rs`) are plain text, so any text editor can open and edit them. In practice, however, developers use a **code editor** because it provides:

- **Syntax highlighting** for immediate readability, and
- **A built-in terminal** to run Cargo commands without switching windows.

## `rust-analyzer`: Live Compiler Intelligence in Your Editor

**`rust-analyzer`** is the official Rust language server—a background helper program used by most code editors that understands your project and surfaces compiler errors while you work. For example, misspelling `println!` as `prinln!` triggers an inline red underline (typically on save) and reports `cannot find macro 'prinln' in this scope` in the Problems panel (`src/main.rs Ln 8, Col 5`).

### Four Key `rust-analyzer` Capabilities

1. **Errors:** Inline red underlines without manually running Cargo.
2. **Types:** Hovering or inline inlay hints reveal deduced types (for example, `let code: &str`), which becomes especially helpful once types grow complex.
3. **Jump:** Jump directly to definitions across files.
4. **Suggest:** Context-aware name and method completions.

### Popular Editor Choices

- **VS Code** with the **rust-analyzer** extension
- **JetBrains RustRover** (built-in Rust support)

Rust's compiler rules are identical regardless of which editor you choose.

## Why Rust Has No REPL — and When to Use the Rust Playground

Unlike Python (which has an interactive line-by-line prompt like `>>> 2 + 3`), Rust **does not include an interactive REPL** because Rust compiles whole programs.

For quick zero-install experiments, developers use the **Rust Playground** (`play.rust-lang.org`), a web editor with `RUN`, `Debug`/`Stable` channel selectors, and a `Share` button that compiles and runs small programs on Rust's servers and prints Standard Output directly below.

### Playground Boundaries

- Great for sharing short, self-contained snippets via a `Share` link.
- **Limited** to small programs with no local files of your own and only a subset of popular crates—so real work belongs in a local project (`Cargo.toml`, `src/main.rs`, `src/parcel.rs`).

## Retrieval & Transfer Check

- **Retrieval prompt:** What are the four core capabilities `rust-analyzer` adds to an editor, and why does Rust use the Rust Playground instead of a line-by-line REPL?
- **Transfer prompt:** You want to test a 10-line `match` snippet with a teammate quickly, versus building a multi-file parcel tracker reading local files. Which environment fits each task?
