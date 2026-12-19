# 05 — Operational Playbook: Safe `unsafe`, C FFI Wrapping, Macros, and Verification

> **Mode:** `apply` (`rust-unsafe-ffi-and-macros`)  
> **Covered affordances:** `operational-playbook`, `expected-state`, `validation`, `recovery`  
> **Covered semantic units:** `su-37`, `su-38`, `su-41`, `su-43`, `su-44`, `su-45`, `u-s0-02`, `u-s0-04`, `u-s0-06`, `u-s0-07`, `u-s0-09`, `u-s0-10`, `u-s0-11`, `u-s0-12`, `u-s0-13`, `u-s0-14`, `u-s0-15`, `u-s0-16`, `u-s1-01`, `u-s1-02`, `u-s1-06`, `u-s1-08`, `u-s1-10`, `u-s2-09`

---

## Operational Playbook

Use this workflow when wrapping a C library, auditing `unsafe` Rust blocks, or adding `macro_rules!` utilities in a Rust 2024 workspace.

### Phase 1: Isolate `unsafe` and C FFI in a Dedicated Wrapper Crate (`u-s0-02`, `u-s0-14`, `u-s0-15`)

1. **Create a dedicated wrapper crate** (e.g., `parcels-printer`) so consumer crates (`parcels-cli`) contain **zero `unsafe` code** (`u-s0-02`, `u-s0-16`).
2. **Configure `build.rs`** in the wrapper crate to emit Cargo linker directives (`u-s0-14`):
   ```rust
   fn main() {
       println!("cargo:rustc-link-search=native=vendor");
       println!("cargo:rustc-link-lib=static=cxb_label");
   }
   ```
3. **Declare the C API inside `unsafe extern "C"`** (`u-s0-04`, `u-s0-06`):
   - Match every parameter and return type against the C header (`cxb_label.h`) using `std::ffi::{c_char, c_int}`.
   - If passing structs across FFI, annotate them with `#[repr(C)]` (`u-s0-07`).
   - For large C headers, generate `extern` declarations with `bindgen` and still author the safe Rust wrapper manually (`u-s0-15`).

### Phase 2: Build the Safe Rust API Boundary (`su-41`, `su-43`, `su-44`, `u-s0-09`–`u-s0-13`)

1. **Validate inputs before entering `unsafe` (`su-41`, `u-s0-09`):**
   - For strings passed to C, call `CString::new(text)` and return a typed error (`PrinterError::InteriorNul`) if an interior `\0` byte is present.
   - Bind the `CString` to a named local variable (`let c_text = ...;`) before calling `.as_ptr()` (`u-s0-11`).
2. **Synchronize non-thread-safe C state (`su-44`, `u-s0-10`):**
   - Never use `static mut` (`su-44`); guard non-thread-safe C calls with a `Mutex` (`let _lock = PRINTER.lock().unwrap();`) or atomics (`su-44`, `u-s0-10`).
3. **Keep `unsafe` blocks minimal with `// SAFETY:` comments (`su-41`, `su-43`, `u-s0-10`):**
   - Write an uppercase `// SAFETY:` comment above every `unsafe { ... }` block stating the exact invariants (e.g., lifetime of `c_text`, pointer non-retention by `cxb_print`).
   - If writing an `unsafe fn`, document preconditions under `/// # Safety` and keep explicit `unsafe { ... }` blocks inside the body for Rust 2024 (`su-43`).
4. **Enforce allocator symmetry on returned C pointers (`u-s0-12`, `u-s0-13`):**
   - Check `ptr.is_null()` before dereferencing.
   - Borrow via `CStr::from_ptr(ptr)` and copy into an owned Rust `String` via `.to_string_lossy().into_owned()`.
   - Free the C pointer **once** using the C library's free function (`unsafe { cxb_free(ptr) };`), never Rust's allocator.

### Phase 3: Author `macro_rules!` Only Where Functions Cannot Suffice (`u-s1-01`, `u-s1-02`, `u-s1-06`, `u-s1-10`)

1. **Check the function-first gate (`u-s1-10`):** If inputs have a fixed count and known types, write a regular `fn` instead.
2. **Use `macro_rules!` only for variadics, `ident`/`ty` arguments, or item generation (`u-s1-06`, `u-s1-10`):**
   - Guard empty calls with `() => { compile_error!("...") };` when blank invocations are invalid (`u-s1-01`).
   - Use `+` for one-or-more repetitions and `{{ ... }}` when returning a block expression (`u-s1-02`).

---

## Expected State

After completing the playbook on a crate such as `parcels-printer` + `parcels-cli`:

- **Boundary cleanliness (`u-s0-02`, `u-s0-16`):** All `unsafe` blocks and `unsafe extern "C"` declarations live strictly inside `parcels-printer/src/lib.rs`; `parcels-cli` calls `print_label(&text)` with zero `unsafe`.
- **Linker wiring (`u-s0-14`):** `parcels-printer/build.rs` links `libcxb_label` from `vendor` without manual linker flags.
- **Safety documentation (`su-41`, `su-43`):** Every `unsafe` block has a concrete `// SAFETY:` comment, and any `unsafe fn` has a `/// # Safety` section.
- **Macro expansion (`u-s1-01`, `u-s1-02`, `u-s1-06`):** `label!()` fails at compile time with `compile_error!`, `label![...]` builds one `String`, and `id_type!` generates distinct newtypes (`VanId`, `ScannerId`) with the six derived traits.

---

## Validation

Run these checks in order during development (`su-37`, `su-45`, `u-s1-08`, `u-s2-09`):

1. **Fast syntax/type/borrow check (`u-s2-09`, `su-37`):**
   ```bash
   cargo check
   ```
   Stops before LLVM; verifies borrow checking (including inside `unsafe` blocks), Rust 2024 `unsafe extern "C"` rules, and `macro_rules!` expansions.
2. **Inspect macro expansions (`u-s1-08`):**
   ```bash
   cargo expand
   ```
   Confirms generated `struct` definitions, hygienic locals, and `compile_error!` / block expressions.
3. **Run unit/integration tests and Miri on pure-Rust `unsafe` paths (`su-45`):**
   ```bash
   cargo test
   cargo +nightly miri test
   ```
   *(Scope reminder from `su-45`: Miri interprets pure-Rust tested paths and catches UB such as dangling pointers or out-of-bounds reads, but does not execute external C library machine code or prove UB absence on untested paths.)*
4. **Verify consumer CLI behavior (`u-s0-16`):**
   ```bash
   cargo run -p parcels-cli -- print CXB-1042
   ```
   Confirm errors surface cleanly (e.g., `printer error: paper out` on stderr with exit code `1`).

---

## Recovery

> *[Inferred Operational Recovery Checklist grounded in `su-37`, `su-40`, `su-44`, `su-45`, `u-s0-04`, `u-s0-11`, `u-s0-13`, `u-s1-01`, `u-s1-10`]*

| Symptom / Failure | Root Cause | Recovery Action |
| :--- | :--- | :--- |
| **`E0499` inside `unsafe { ... }`** (`su-37`) | Misconception that `unsafe` disables borrow checking; two `&mut` borrows coexist | Remove overlapping `&mut` borrows; `unsafe` only unlocks the five extra operations |
| **Rust 2024 error on `static mut` reference** (`su-44`) | Taking `&LABELS_PRINTED` on `static mut` is denied by default in Rust 2024 | Replace `static mut` with an atomic or `Mutex` |
| **Compiler warning: `a dangling pointer will be produced`** (`u-s0-11`) | Calling `.as_ptr()` on a temporary `CString::new(text).unwrap()` | Bind `let c_text = CString::new(text)...?;` to a local variable alive past the FFI call |
| **`cargo test` passes, `--release` prints wrong output** (`su-40`, `u-s0-04`) | Undefined Behavior (dangling/OOB pointer or `unsafe extern "C"` signature mismatch) | Audit every `unsafe extern "C"` type against the `.h` header; write unit tests targeting the `unsafe` path and run `cargo +nightly miri test` (`su-45`) |
| **Heap corruption / crash after reading C error string** (`u-s0-13`) | Freeing C-allocated memory with Rust's allocator or double-freeing `ptr` | Copy via `CStr::from_ptr(ptr).to_string_lossy().into_owned()` first, then call `unsafe { cxb_free(ptr) };` once |
| **Blank label reaches printer or cryptic macro error** (`u-s1-01`, `u-s1-10`) | Missing `()` -> `compile_error!` arm, or macro used where a regular `fn` fits | Add `() => { compile_error!(...) };` as the first arm, or replace fixed-arg macros with a regular `fn` |
