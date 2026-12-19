# 08 — Quick Reference & Decision Rules (`rust-unsafe-ffi-and-macros`)

> **Mode:** `reference` (`rust-unsafe-ffi-and-macros`)  
> **Covered affordances:** `quick-reference`, `decision-rules`  
> **Covered semantic units:** `su-38`, `su-39`, `su-41`, `su-42`, `su-43`, `su-44`, `su-45`, `u-s0-03`, `u-s0-04`, `u-s0-05`, `u-s0-06`, `u-s0-07`, `u-s0-08`, `u-s0-11`, `u-s0-12`, `u-s0-13`, `u-s0-14`, `u-s0-15`, `u-s1-04`, `u-s1-08`, `u-s1-09`, `u-s1-10`, `u-s2-02`, `u-s2-03`, `u-s2-04`, `u-s2-05`, `u-s2-06`, `u-s2-07`, `u-s2-08`, `u-s2-09`, `u-s2-10`, `u-s2-11`

---

## 1. Quick Reference: `unsafe` Rust & Rust 2024 Rules

### The Five Extra Operations Permitted in `unsafe` (`su-38`)

1. Dereference a raw pointer (`*p`)
2. Call an `unsafe fn`
3. Read or modify a `static mut`
4. `unsafe impl` an unsafe trait (e.g., `Send`)
5. Read fields of a `union`

### Quick Syntax & Tooling Table

| Topic | Idiom / Command | Key Rule / Caveat | Unit |
| :--- | :--- | :--- | :--- |
| Create raw ptr | `let p: *const u32 = &raw const w;` | Safe to create; deref (`unsafe { *p }`) is unsafe | `su-39` |
| Safe wrapper | `// SAFETY: ...` above `unsafe { ... }` | Prefer `.get(0)` over `.get_unchecked(0)` in real code | `su-41`, `su-42` |
| `unsafe fn` | `/// # Safety` doc + inner `unsafe { ... }` | Rust 2024 warns if inner `unsafe` block omitted | `su-43` |
| Global state | Atomic or `Mutex` instead of `static mut` | Rust 2024 errors by default on `&STATIC_MUT` | `su-44` |
| UB detector | `cargo +nightly miri test` | Checks tested execution paths only; cannot prove UB absence | `su-45` |

---

## 2. Quick Reference: Safe C FFI (`std::ffi` & `build.rs`)

| Construct | Purpose / Rule | Unit |
| :--- | :--- | :--- |
| `unsafe extern "C" { ... }` | Required in Rust 2024; signature mismatch = UB; items stay `unsafe` unless marked `safe` | `u-s0-03`–`u-s0-05` |
| `std::ffi::{c_char, c_int}` | Platform-matched C primitive aliases (`i8`/`i32` on illustrated platform) | `u-s0-06` |
| `#[repr(C)]` | Preserves C field declaration order on FFI structs | `u-s0-07` |
| `CString` vs. `&str` | `CString` owns a `\0`-terminated buffer; `CString::new` rejects interior `\0` | `u-s0-08`, `u-s0-09` |
| `CString` pointer lifetime | Bind `let c_text = CString::new(...)?;` to a variable; never `.unwrap().as_ptr()` temporary | `u-s0-11` |
| `&CStr` (`CStr::from_ptr`) | Check `ptr.is_null()`, `.to_string_lossy().into_owned()` into `String`, then `cxb_free(ptr)` once | `u-s0-12`, `u-s0-13` |
| `build.rs` directives | `println!("cargo:rustc-link-search=native=vendor");` & `cargo:rustc-link-lib=static=cxb_label` | `u-s0-14` |
| `bindgen` | Generates `extern` bindings for large C headers; still write safe Rust wrappers manually | `u-s0-15` |

---

## 3. Quick Reference: `macro_rules!` & Expansion Tooling

- **Fragment specifiers (`u-s1-04`):** `expr` (expressions), `ident` (variable/field/type identifiers), `ty` (types).
- **Repetitions (`u-s1-02`):** `+` = one or more; `*` = zero or more.
- **Block return (`u-s1-02`):** `{{ ... }}` wraps statements into one expression.
- **Hygiene (`u-s1-03`):** Local bindings inside `macro_rules!` do not clash with identically named caller variables.
- **Inspect expansion (`u-s1-08`):** `cargo install cargo-expand` -> `cargo expand`.
- **Procedural macros (`u-s1-09`):** Separate crate; Rust functions transforming code (`#[derive(...)]`, `#[tokio::main]`).

---

## 4. Quick Reference: `rustc` 7-Stage Pipeline

| Stage | Artifact / IR | Primary Responsibility | Unit |
| :--- | :--- | :--- | :--- |
| 1–2 | Source Text -> **Tokens** | Lexing; `macro_rules!` operates on tokens | `u-s2-02` |
| 3 | **AST** | Parsing, macro expansion, name resolution | `u-s2-03` |
| 4 | **HIR** | Desugaring (`for` -> `loop` + `Iterator::next`), type checking & inference | `u-s2-04` |
| 5 | **MIR** | Explicit borrow/move/drop basic blocks; **borrow checker runs here** | `u-s2-05` |
| 6 | **LLVM IR** | Monomorphization (`u-s2-07`), optimization, machine code emission | `u-s2-06`, `u-s2-07` |
| 7 | **Linker** | Links crates + native libraries (`libcxb_label`) into final binary | `u-s2-06` |

---

## 5. Decision Rules

### Decision Rule 1: Safe `fn` vs. `unsafe` Block vs. `unsafe fn` (`su-41`, `su-42`, `su-43`)

- **Can safe Rust express it (e.g., `.get(0)`)?** -> Use safe Rust (`su-42`).
- **Can your function validate all preconditions itself?** -> Keep the public signature safe (`fn`) and confine a minimal `unsafe { ... }` block inside with `// SAFETY:` (`su-41`).
- **Must the caller uphold an unchecked precondition?** -> Mark `pub unsafe fn`, document `/// # Safety`, and in Rust 2024 keep inner `unsafe { ... }` blocks around unsafe steps (`su-43`).

### Decision Rule 2: Manual `extern` vs. `bindgen` (`u-s0-02`, `u-s0-14`, `u-s0-15`)

- **Small C header (e.g., 3 functions in `cxb_label.h`)?** -> Hand-write `unsafe extern "C"` inside a dedicated safe wrapper crate (`parcels-printer`) (`u-s0-02`, `u-s0-04`).
- **Large C header?** -> Generate declarations with `bindgen`, and still author the safe Rust wrapper crate manually (`u-s0-15`).

### Decision Rule 3: Regular `fn` vs. `macro_rules!` vs. Proc Macro (`u-s1-09`, `u-s1-10`)

- **Fixed list of arguments with known types?** -> Write a regular **`fn`** for definition-site type checking and clearer error messages (`u-s1-10`).
- **Variadic inputs, `ident`/`ty` arguments, or generating `struct`/item boilerplate?** -> Use **`macro_rules!`** (`u-s1-10`).
- **Custom `#[derive(...)]` or attribute transformation?** -> Requires a **procedural macro** in its own crate (`u-s1-09`).

### Decision Rule 4: Build Speed & Zero-Cost Performance (`u-s2-08`–`u-s2-11`)

- **Iterating while editing?** -> Use `cargo check` (stops before LLVM) and dev incremental builds (`u-s2-09`).
- **Judging iterator/generic runtime speed?** -> Never benchmark debug builds (`u-s2-11`); measure in `--release`, knowing monomorphization trades compile time and binary size for runtime specialization (`u-s2-07`, `u-s2-11`).
