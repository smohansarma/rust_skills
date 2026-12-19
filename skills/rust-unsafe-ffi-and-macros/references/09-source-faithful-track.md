# 09 — Source-Faithful Track: Module 12 Lecture Progression

> **Curriculum Path:** `source-faithful-module-12-sequence` (Alternative path for learners following the exact Module 12 chronological lecture order: Intro -> Lecture 60 -> Lecture 61 -> Lecture 62 -> Lecture 63 -> Recap)  
> **Covered semantic units (exact lecture order):** `su-34`–`su-45`, `u-s0-01`–`u-s0-16`, `u-s1-01`–`u-s1-10`, `u-s2-01`–`u-s2-11`, `u-s3-01`–`u-s3-03`

---

## Module 12 Intro: Why `unsafe`, FFI, Macros, and Pipeline Belong Together (`su-34`, `su-35`)

Module 12 introduces a new hardware label printer for **CXB Parcels** controlled by a vendor C library (`su-34`). Its roadmap progresses through four stages (`su-35`):
1. **Unsafe Rust** — what `unsafe` unlocks and what `rustc` still checks.
2. **Calling C (`main.rs -> scan-safe -> libscan`, implemented as `parcels-cli -> parcels-printer -> libcxb_label`)** — hiding risky FFI code inside one safe workspace crate.
3. **Macros** — multi-pattern `macro_rules!` macros taking names (`ident`) and types (`ty`).
4. **Machine Code** — tracing `rustc` from text to machine code and understanding zero-cost abstractions.

---

## Lecture 60: Unsafe Rust (`su-36`–`su-45`)

1. **Calling C needs `unsafe` (`su-36`):** Calling vendor C functions such as `labelkit`'s `lk_print_label` (`unsafe { lk_print_label(weight); }`) requires `unsafe` because `rustc` cannot verify C code.
2. **Borrow checking stays ON (`su-37`):** Putting two `&mut weights` borrows inside `unsafe { ... }` still fails `cargo check` with `E0499` and warns that the `unsafe` block is unnecessary.
3. **Exact five `unsafe` operations (`su-38`):** (1) dereference raw pointers (`*p`), (2) call `unsafe fn`, (3) read/modify `static mut`, (4) `unsafe impl` an unsafe trait (e.g., `Send`), (5) read `union` fields.
4. **Raw pointers (`su-39`):** `*const T` and `*mut T` carry no liveness, non-null, or exclusivity guarantees. Creating `&raw const weight` is safe; dereferencing `unsafe { *p }` requires `unsafe`.
5. **Undefined Behavior (`su-40`):** Violating invariants in `unsafe` causes UB: `cargo test` can pass (e.g., 12 tests) while `cargo run --release` miscompiles (`Label CXB-1042 · Weight: 0 g`, `Total: $0.00`).
6. **Safe wrapper pattern (`su-41`, `su-42`):** Confine small `unsafe` blocks inside safe functions that check preconditions first (e.g., `first_weight` checking `weights.is_empty()` and writing `// SAFETY: not empty, so index 0 is in range.` before `*weights.get_unchecked(0)`). In real code, prefer safe `.get(0)` (`su-42`).
7. **`unsafe fn` (`su-43`):** Shifts preconditions to callers using `/// # Safety` and call-site `// SAFETY:` comments; in Rust 2024, unsafe steps inside an `unsafe fn` still require explicit `unsafe { ... }` blocks or warn.
8. **Avoid `static mut` (`su-44`):** Concurrent threads racing on `static mut LABELS_PRINTED` cause data races, and Rust 2024 makes `&LABELS_PRINTED` an error by default; use atomics or `Mutex`es instead.
9. **Miri (`su-45`):** `cargo +nightly miri test` interprets tests step-by-step to catch UB such as dangling-pointer reads (`error: Undefined Behavior: pointer is dangling (memory was freed)`), but covers only tested execution paths and cannot prove UB absence everywhere.

---

## Lecture 61: Calling C with FFI (`u-s0-01`–`u-s0-16`)

1. **Vendor C artifacts (`u-s0-01`) & isolation (`u-s0-02`):** `libcxb_label` and `vendor/cxb_label.h` expose `cxb_print`, `cxb_last_error`, and `cxb_free`. Place all `unsafe` FFI code inside `parcels-printer/src/lib.rs` so `parcels-cli` stays safe.
2. **ABI & Rust 2024 `unsafe extern "C"` (`u-s0-03`–`u-s0-05`):** `extern "C"` specifies the C ABI. Rust 2024 requires `unsafe extern "C"`, promising Rust signatures match C (a mismatch like `i64` vs `int` is UB). Items remain `unsafe` unless marked `safe`.
3. **FFI types & `#[repr(C)]` (`u-s0-06`, `u-s0-07`):** Use `std::ffi::{c_char, c_int}` and annotate FFI structs with `#[repr(C)]` to preserve C field layout order.
4. **`&str` vs `CString` & `print_label` (`u-s0-08`–`u-s0-11`):** `&str` is `(ptr, len)` without `\0`; `CString::new(text)` allocates a `\0`-terminated buffer and rejects interior NUL bytes as `PrinterError::InteriorNul`. Guard `unsafe { cxb_print(c_text.as_ptr()) }` with `PRINTER.lock().unwrap()` and a `// SAFETY:` comment. Always bind `CString` to a variable—never call `.as_ptr()` on a temporary expression (`u-s0-11`).
5. **`CStr` & allocator symmetry (`u-s0-12`, `u-s0-13`):** In `last_error()`, check `ptr.is_null()`, borrow via `CStr::from_ptr(ptr)`, copy with `.to_string_lossy().into_owned()`, then free once via `unsafe { cxb_free(ptr) };`.
6. **`build.rs`, `bindgen`, & `parcels-cli` (`u-s0-14`–`u-s0-16`):** `parcels-printer/build.rs` emits `cargo:rustc-link-search=native=vendor` and `cargo:rustc-link-lib=static=cxb_label`. Use `bindgen` for large headers while authoring safe wrappers manually. `parcels-cli` calls `print_label(&text)` with zero `unsafe`, printing `printer error: paper out` to stderr and returning `ExitCode::from(1)`.

---

## Lecture 62: Declarative Macros (`u-s1-01`–`u-s1-10`)

1. **`macro_rules! label` (`u-s1-01`, `u-s1-02`):** Matches arms top-to-bottom: `() => { compile_error!("label! needs a line") };` catches empty calls at compile time, and `($($line:expr),+) => {{ ... }}` builds and returns one `String` expression.
2. **Hygiene (`u-s1-03`):** Internal locals like `let mut text = String::new();` never collide with a caller's `text` variable.
3. **Fragment specifiers (`u-s1-04`–`u-s1-06`):** `expr` (expressions), `ident` (identifiers, e.g., `field_line!($p:expr, $f:ident)` with `stringify!($f)`), and `ty` (types, e.g., `id_type!($name:ident, $inner:ty)` generating `VanId(u8)` and `ScannerId(u8)` with six derives).
4. **`vec!`, `cargo expand`, proc macros, & `fn` preference (`u-s1-07`–`u-s1-10`):** Standard `vec!` shows empty, repeated, and list arms; inspect expansions with `cargo expand`; procedural macros (`#[derive(...)]`, `#[tokio::main]`) are separate-crate Rust functions; prefer regular `fn`s for fixed typed arguments so errors point at user code.

---

## Lecture 63: How the Compiler Works (`u-s2-01`–`u-s2-11`)

1. **Build-time question (`u-s2-01`) & 7-stage pipeline (`u-s2-02`–`u-s2-06`):** Source text -> **Tokens** (`u-s2-02`, where `macro_rules!` operates) -> **AST** (`u-s2-03`, macro expansion & name resolution) -> **HIR** (`u-s2-04`, desugaring `for` loops & type checking/inference) -> **MIR** (`u-s2-05`, explicit borrow/move/drop basic steps where the borrow checker runs) -> **LLVM IR & Linking** (`u-s2-06`, LLVM optimization, machine code, and linking `libcxb_label`).
2. **Monomorphization & build times (`u-s2-07`–`u-s2-09`):** Generic functions like `largest<T: PartialOrd>` specialize per concrete type (`u32`, `usize`), driving release optimization work alongside proc macros and first-time dependencies; Cargo crate reuse, dev incremental builds, parallel workspace compilation, and `cargo check` (stopping before LLVM) speed up edits.
3. **Zero-cost abstractions (`u-s2-10`, `u-s2-11`):** Iterators, `Option<&T>` (null-pointer niche), and newtypes (`TrackingCode`) add no runtime overhead over equivalent hand-written code under release optimization, but shift cost to compile time and binary size, run slower in debug builds, and must be measured when speed matters.

---

## Module 12 Recap (`u-s3-01`, `u-s3-02`, `u-s3-03`)

1. **`unsafe` recap (`u-s3-01`):** Unlocks five operations while keeping normal checks; UB (like `*p.add(w.len())`) is guarded by `// SAFETY:` comments and tested with Miri.
2. **FFI & macros recap (`u-s3-02`):** `parcels-printer` isolates `unsafe extern "C"`, `CString`/`CStr`, and `cxb_free` so `parcels-cli` stays safe, while `macro_rules!` manipulates syntax tokens early.
3. **Pipeline & zero-cost recap (`u-s3-03`):** Tokens -> machine code with MIR borrow checking before LLVM, trading compile time and binary size for zero runtime overhead (`1.20 ms` plain loop vs. `1.20 ms` iterators/generics under release optimization).
