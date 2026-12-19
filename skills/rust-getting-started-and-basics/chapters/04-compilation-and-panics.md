# How `rustc` Compiles Source to Machine Code (Compile Errors vs. Panics)

## Learning Objectives

- Trace the `main.rs` -> `rustc` -> `main` compilation pipeline and explain why compiling and running happen at separate times.
- Distinguish compile-time errors (which block binary creation) from runtime **panics** (which halt safely at runtime).
- Explain why compiled Rust binaries can run on matching target machines without Rust installed.

## From `.rs` Source to Native Executable

Your computer's processor only understands **machine code** (numeric instructions). Rust's compiler, **`rustc`**, reads `.rs` source code, checks syntax, types, and memory rules, and compiles it into a standalone native executable (such as `main` on macOS/Linux or `main.exe` on Windows):

```text
main.rs  ──►  rustc (read + check + compile)  ──►  main (standalone executable)
```

This translation happens **once before the program runs**, not line-by-line while running.

## Two Separate Moments: Compile Time vs. Run Time

Because compiling and running happen at separate moments, `rustc` acts as a gatekeeper:

1. **Compile-time rejection (no executable produced):** Misspelled names, type mismatches, and ownership/memory violations are caught by `rustc` during compilation and abort **without producing an executable**, so those bugs never reach users.
   For example, compiling:
   ```rust
   let weight: f64 = "2.4";
   let code = "CXB-1042";
   println!("{} {}", cod, weight);
   ```
   produces both `error[E0308]: mismatched types` (line 2) and `error[E0425]: cannot find value \`cod\` in this scope` (line 4), blocking creation of `main`.
2. **Runtime panic (clean stop):** Problems that only appear while running—such as trying to index the 10th item of a 3-element list—cannot always be known before input arrives. Instead of reading out-of-bounds memory like C, Rust triggers a **panic**: a clean runtime stop with an error message. Most panics can later be eliminated by handling error cases in code.

## Standalone Distribution Advantage

Unlike Python or JavaScript, which require an interpreter or runtime engine installed on every host machine, a compiled Rust executable has no external language-runtime prerequisite and generally runs when copied directly to another machine of the same operating system and architecture.

## Common Misconception

- **Misconception:** *"If a Rust program compiles, it cannot fail while running."*
  **Correction:** Compile-time checks eliminate type, name, and memory-safety errors, but dynamic failures (such as out-of-bounds indexing on runtime values or unhandled `.expect()` failures) still trigger a clean runtime panic unless handled in code.

## Retrieval & Transfer Check

- **Retrieval prompt:** What happens to the output binary if `rustc` hits `E0308` or `E0425`, and how does a Rust panic differ from a C out-of-bounds read?
- **Transfer prompt:** You want to send a parcel-label CLI tool to a coworker's matching Linux workstation that does not have Rust installed. Why does sending the compiled Rust binary work, whereas sending a `.py` script would not work without Python?
