# 10 — Application-First Workshop Track: Ship C FFI & Macros, Then Audit Safety & Compiler Internals

> **Curriculum Path:** `application-first-ffi-and-macros-workshop` (Alternative workshop path for experienced Rust developers who want to build `parcels-printer` and `parcels-cli` first, then audit `unsafe`/Miri, write macros, and trace `rustc`)  
> **Covered semantic units (exact workshop order):** `su-34`, `su-35`, `u-s0-01`, `u-s0-02`, `u-s0-16`, `u-s0-14`, `u-s0-03`–`u-s0-07`, `u-s0-15`, `u-s0-08`–`u-s0-13`, `su-36`–`su-45`, `u-s3-01`, `u-s1-01`–`u-s1-10`, `u-s3-02`, `u-s2-01`–`u-s2-11`, `u-s3-03`

---

## Step 1: Workshop Goal & Crate Architecture (`su-34`, `su-35`, `u-s0-01`, `u-s0-02`, `u-s0-16`, `u-s0-14`)

CXB Parcels needs to drive a hardware label printer shipped as `libcxb_label` and `vendor/cxb_label.h` (`cxb_print`, `cxb_last_error`, `cxb_free`) (`su-34`, `u-s0-01`). Following the four-part roadmap (`su-35`), start by wiring the workspace boundary:
1. **Isolate all `unsafe` FFI code inside `parcels-printer/src/lib.rs`** (`u-s0-02`).
2. **Expose safe `print_label(&text)` to `parcels-cli` (`cmd_print`)**, which contains zero `unsafe`, prints `printer error: paper out` on failure, and returns `ExitCode::from(1)` (`u-s0-16`).
3. **Link `libcxb_label` in `parcels-printer/build.rs`** via `cargo:rustc-link-search=native=vendor` and `cargo:rustc-link-lib=static=cxb_label` (`u-s0-14`).

---

## Step 2: Declare and Implement the Safe FFI Boundary (`u-s0-03`–`u-s0-07`, `u-s0-15`, `u-s0-08`–`u-s0-13`)

1. **Declare `unsafe extern "C"` (`u-s0-03`–`u-s0-07`):** Use the C ABI with Rust 2024 `unsafe extern "C"`, matching C header types exactly via `std::ffi::{c_char, c_int}` (and `#[repr(C)]` on shared structs). Functions stay `unsafe` unless marked `safe`. For large headers, generate declarations with `bindgen` while writing safe wrappers manually (`u-s0-15`).
2. **Convert outbound `&str` via `CString` (`u-s0-08`–`u-s0-11`):** Build an owned null-terminated `CString::new(text)` rejecting interior NUL bytes (`PrinterError::InteriorNul`), bind it to a local variable `c_text` (never call `.as_ptr()` on a temporary `CString`, `u-s0-11`), lock `PRINTER.lock().unwrap()`, and document `// SAFETY:` above `unsafe { cxb_print(c_text.as_ptr()) }`.
3. **Read inbound errors via `CStr` & `cxb_free` (`u-s0-12`, `u-s0-13`):** In `last_error()`, check `ptr.is_null()`, copy via `CStr::from_ptr(ptr).to_string_lossy().into_owned()`, and free once using `unsafe { cxb_free(ptr) };` to respect allocator symmetry.

---

## Step 3: Audit `unsafe` Rules, UB, and Miri (`su-36`–`su-45`, `u-s3-01`)

Now deepen the safety model behind `parcels-printer`:
1. **What `unsafe` checks vs. unlocks (`su-36`–`su-38`):** Calling C (`lk_print_label`) requires `unsafe`, yet borrow checking still runs inside `unsafe { ... }` (two `&mut` borrows still trigger `E0499`). Only five operations are unlocked: `*p`, `unsafe fn`, `static mut`, `unsafe impl`, and `union` reads.
2. **Raw pointers & UB (`su-39`, `su-40`):** `&raw const weight` is safe; `*p` is `unsafe`. Violating invariants produces Undefined Behavior—tests can pass while `--release` outputs `Weight: 0 g` and `Total: $0.00`.
3. **Safe wrappers, `unsafe fn`, and `static mut` (`su-41`–`su-44`):** Confine minimal `unsafe` blocks inside safe invariant-checking wrappers (`first_weight`, though real code uses `.get(0)`), document `unsafe fn` preconditions with `/// # Safety` (and keep inner `unsafe` blocks in Rust 2024), and avoid `static mut` (error on reference in Rust 2024; use atomics/`Mutex`).
4. **Miri verification (`su-45`, `u-s3-01`):** Run `cargo +nightly miri test` to catch dangling or out-of-bounds reads (`*p.add(w.len())`) on tested paths, remembering Miri cannot prove UB absence everywhere.

---

## Step 4: Author `macro_rules!` Macros (`u-s1-01`–`u-s1-10`, `u-s3-02`)

1. **`label!` rewrite (`u-s1-01`–`u-s1-03`):** First arm `() => { compile_error!("label! needs a line") };`; second arm `($($line:expr),+) => {{ ... }}` builds and returns one `String` hygienically without colliding with a caller's `text` variable.
2. **Fragment specifiers (`u-s1-04`–`u-s1-06`):** `expr`, `ident`, `ty` power `field_line!($p:expr, $f:ident)` (via `stringify!($f)`) and `id_type!($name:ident, $inner:ty)` (generating `VanId(u8)` and `ScannerId(u8)` with six derives).
3. **Ecosystem & function-first rule (`u-s1-07`–`u-s1-10`, `u-s3-02`):** Read `vec!`, inspect expansions with `cargo expand`, know procedural macros live in separate crates, and prefer regular `fn`s for fixed typed arguments.

---

## Step 5: Examine `rustc` Compilation Pipeline & Zero-Cost Trade-Offs (`u-s2-01`–`u-s2-11`, `u-s3-03`)

1. **Seven stages (`u-s2-01`–`u-s2-06`):** Text -> **Tokens** (`macro_rules!`) -> **AST** (macro expansion & name resolution) -> **HIR** (desugaring & type checking) -> **MIR** (borrow checker) -> **LLVM IR & Linker**.
2. **Monomorphization & build iteration (`u-s2-07`–`u-s2-09`):** Per-type generic copies, LLVM optimizations, proc macros, and initial dependency builds drive clean release time; crate caching, dev incremental builds, parallel workspace builds, and `cargo check` keep edits fast.
3. **Zero-cost trade-offs (`u-s2-10`, `u-s2-11`, `u-s3-03`):** Iterators, `Option<&T>`, and newtypes add zero runtime overhead under release optimization (`1.20 ms` vs. `1.20 ms`), shifting cost to compile time and binary size, running slower in debug builds, and requiring measurement when speed matters.
