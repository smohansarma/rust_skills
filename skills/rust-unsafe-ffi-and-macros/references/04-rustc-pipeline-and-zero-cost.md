# 04 — The `rustc` Compilation Pipeline and Zero-Cost Abstractions

> **Theme 4 of 4** (`rust-unsafe-ffi-and-macros` — Selected Thematic Curriculum)  
> **Covered semantic units:** `u-s2-01`, `u-s2-03`, `u-s2-04`, `u-s2-05`, `u-s2-06`, `u-s2-07`, `u-s2-08`, `u-s2-09`, `u-s2-10`, `u-s2-11`, `u-s3-03`

---

## Learning Objectives

By the end of this lesson, you will be able to:

1. Trace Rust source code through `rustc`'s compilation stages from source text and tokens (`u-s2-02`) through **AST**, **HIR**, **MIR**, **LLVM IR**, and **linking** (`u-s2-03`–`u-s2-06`).
2. Pinpoint **which stage** performs macro expansion, name resolution, type inference, borrow checking, and generic **monomorphization**.
3. Explain why a clean release build can take minutes while a one-line edit in `parcels-core` rebuilds in seconds in debug mode (`u-s2-01`, `u-s2-08`, `u-s2-09`).
4. Define **zero-cost abstractions** accurately—and state their real trade-offs in compile time, binary size, debug-mode speed, and measurement discipline (`u-s2-10`, `u-s2-11`, `u-s3-03`).

---

## 1. The Build-Time Question (`u-s2-01`)

Why can a clean release build of the entire CXB Parcels workspace take several minutes (e.g., `3m 12s`), whereas a one-line edit in `parcels-core` produces a debug rebuild in seconds (`u-s2-01`, `u-s2-08`, `u-s2-09`)?

Answering this requires following code step-by-step through `rustc`'s seven-stage pipeline (`u-s2-01`, `u-s2-02`–`u-s2-06`).

---

## 2. Stages 3–7 of the `rustc` Pipeline

*(Stages 1–2—reading source text and lexing into tokens for `macro_rules!`—are covered in Theme 3, `u-s2-02`.)*

| Stage | Representation | Key Work Performed | Unit |
| :--- | :--- | :--- | :--- |
| **1–2** | Source Text -> **Tokens** | Lexing text into tokens (`fn`, `price_for`, `(`, ...); `macro_rules!` operates here | `u-s2-02` |
| **3** | **AST** (Abstract Syntax Tree) | Parsing tokens into hierarchical structure (functions, calls, `match` arms); **macro expansion** and **name resolution** run here | `u-s2-03` |
| **4** | **HIR** (High-level IR) | Desugaring syntax (e.g., `for p in parcels` -> `into_iter()` + `loop` matching `Iterator::next(&mut iter)`); **type checking & inference** fill in omitted types | `u-s2-04` |
| **5** | **MIR** (Mid-level IR) | Breaks functions into basic steps and jumps with explicit borrow, move, and drop steps; **borrow checking** runs here | `u-s2-05` |
| **6** | **LLVM IR** | **Monomorphization** duplicates generic functions per concrete type (`u-s2-07`); `rustc` lowers MIR to LLVM IR (`@price_for(i32 %weight)`), and **LLVM** optimizes and emits machine code | `u-s2-06`, `u-s2-07` |
| **7** | **Linking** | Linker joins compiled crates and native libraries (such as `libcxb_label`) into the final binary | `u-s2-06` |

### Key Takeaways Across Stages

- **Why HIR exists (`u-s2-04`):** An intermediate representation (IR) sits between human source syntax and machine code. Simplifying `for` loops into `Iterator::next` loops in HIR lets type checking run on uniform constructs.
- **Why borrow checking runs on MIR (`u-s2-05`):** Making every borrow, move, and drop an explicit basic step with control-flow jumps enables precise lifetime and borrow analysis before codegen.
- **Shared LLVM backend (`u-s2-06`):** LLVM is the same compiler backend used by Clang for C and C++.

---

## 3. Monomorphization (`u-s2-07`)

On the way to LLVM, `rustc` performs **monomorphization**: generating a separate, type-specialized copy of each generic function for every concrete type used (`u-s2-07`).

For example, calling `largest<T: PartialOrd>` with both `Vec<u32>` and `Vec<usize>` produces two distinct specialized functions (`u-s2-07`):
- **Benefit:** LLVM optimizes each concrete copy individually, running as fast as hand-written non-generic code.
- **Cost:** Every concrete instantiation creates more work for LLVM and more machine-code bytes in the final executable (`u-s2-07`).

---

## 4. Why Clean Release Builds Are Slow and Incremental Debug Edits Are Fast

### Where Clean Release Build Time Goes (`u-s2-08`)

1. **LLVM optimizations** (especially in release mode)
2. **Monomorphized generic copies** multiplied across concrete types
3. **Procedural macros**, which must be compiled and executed before downstream code can compile
4. **First-time compilation of all dependencies** (such as `serde`, `chrono`, etc.)

### How Cargo & `rustc` Accelerate Iteration (`u-s2-09`)

1. **Crate reuse:** Unchanged crates (`serde`, `chrono`, `cxb-label`) are cached and reused; only modified `parcels-core` (and dependents) rebuild.
2. **Incremental compilation:** Saves per-function compiler state in `target/debug/incremental` (`incremental = true` by default in `[profile.dev]`, `false` in `[profile.release]`) and reuses unchanged functions.
3. **Parallel workspace builds:** Independent crates in a Cargo workspace compile concurrently.
4. **`cargo check`:** Runs parsing, macro expansion, HIR type checking, and MIR borrow checking, then **stops before LLVM**, making it the fastest feedback loop while editing (`u-s2-09`).

---

## 5. Zero-Cost Abstractions: Meaning and Real-World Costs

### What "Zero-Cost Abstraction" Means (`u-s2-10`)

**Zero-cost abstraction** means using a high-level abstraction adds **no runtime overhead** compared with equivalent hand-written low-level code (`u-s2-10`):

- **Iterators:** `p.iter().map(|x| x.price()).sum()` typically compiles to the exact same machine code as a manual `for` loop (`1.20 ms` vs. `1.20 ms` under release optimization, `u-s2-10`, `u-s3-03`).
- **`Option<&T>`:** Takes the same size as a single pointer because `None` is represented using address `0` (`u-s2-10`).
- **Newtypes:** `TrackingCode(String)` adds zero runtime overhead beyond its inner `String` (`u-s2-10`).

### Why "Zero-Cost" Does Not Mean "Free" (`u-s2-11`, `u-s3-03`)

1. **Cost shifts to compile time and binary size:** Generics and optimizer passes take longer to compile and can enlarge executables (`u-s2-11`, `u-s3-03`).
2. **Debug builds skip most optimizations:** Iterator chains run slower in debug builds than in `--release` builds (`u-s2-11`).
3. **Optimizer assumption, not a line-by-line guarantee:** "Zero-cost" describes what the release optimizer *usually* achieves—never a blind guarantee on every line. **Measure when performance matters** rather than assuming (`u-s2-11`).

---

## Retrieval & Transfer Prompts

### Retrieval Prompts

1. At which `rustc` stage are `macro_rules!` expanded, at which stage are `for` loops desugared and types inferred, and at which stage does the borrow checker run? (`u-s2-03`, `u-s2-04`, `u-s2-05`)
2. Why does `cargo check` finish dramatically faster than `cargo build --release`? (`u-s2-08`, `u-s2-09`)
3. How does `Option<&T>` achieve zero memory overhead over `&T`? (`u-s2-10`)
4. What three caveats apply to the slogan "Rust has zero-cost abstractions"? (`u-s2-11`)

### Transfer Prompts

1. You add a new generic helper `summarize<T: Display>(items: &[T])` and call it with 12 distinct structs across a workspace, noticing slower release builds and a larger binary. Which compilation mechanism explains both effects? (`u-s2-07`, `u-s2-08`, `u-s2-11`)
2. A benchmark of an iterator pipeline in `cargo test` looks 5x slower than a manual `for` loop. What build-profile mistake likely caused this, and what rule should you follow? (`u-s2-11`)
