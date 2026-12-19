# 07 — Practice Solutions & Scored Rubric (After-Attempt Disclosure)

> **Mode:** `practice` (`rust-unsafe-ffi-and-macros`)  
> **Disclosure:** `after-attempt` — Open and use this file **only after** you have independently attempted the drills and capstone in [06-practice-drills.md](06-practice-drills.md).  
> **Covered affordance:** `scored-rubric`
>
> *[Inferred Solution & Scored Rubric: Worked answers and point rubrics below are generator-authored inferences grounded directly in the 52 canonical semantic units and observed Module 12 code/diagnostics.]*

---

## Solution 1: `unsafe` Checks vs. Permits (`su-37`, `su-41`–`su-44`)

> *[Inferred Solution]*

1. **`double_mut` (`su-37`):** `cargo check` fails with **`E0499`** (cannot borrow `*weights` as mutable more than once at a time) AND warns that the `unsafe` block is unnecessary. An `unsafe` block only unlocks the five extra operations (`su-38`); borrow checking remains active.
2. **Three issues in `read_first`:**
   - **Data race / Rust 2024 `static mut` error (`su-44`):** `PRINT_COUNT` is a `static mut`. Concurrent calls race on `+= 1`, and in Rust 2024 `&PRINT_COUNT` (taking a reference to a `static mut`) is a compile error by default.
   - **Missing inner `unsafe` block in `unsafe fn` (`su-43`):** In Rust 2024, `unsafe` operations inside an `unsafe fn` (`PRINT_COUNT += 1`, `*p`) require explicit `unsafe { ... }` blocks or the compiler warns.
   - **Unchecked empty-slice precondition (`su-41`):** If `weights` is empty, `weights.as_ptr()` is non-dereferenceable, so `*p` is Undefined Behavior (`su-40`).
3. **Safe rewrite (`su-41`, `su-42`, `su-44`):**
   ```rust
   use std::sync::atomic::{AtomicU32, Ordering};

   static PRINT_COUNT: AtomicU32 = AtomicU32::new(0);

   pub fn read_first(weights: &[u32]) -> Option<u32> {
       PRINT_COUNT.fetch_add(1, Ordering::Relaxed);
       weights.first().copied() // or weights.get(0).copied()
   }
   ```
   *(If demonstrating the `unsafe` wrapper shape from `su-41`, check `if weights.is_empty() { return None; }`, add `// SAFETY: not empty, so index 0 is in range.`, and call `Some(unsafe { *weights.get_unchecked(0) })`—noting from `su-42` that `.get(0)` is preferred in real code.)*

---

## Solution 2: Fixed C FFI Wrapper (`u-s0-04`, `u-s0-06`, `u-s0-09`–`u-s0-13`)

> *[Inferred Solution]*

Bugs in the original snippet:
1. `extern "C"` lacks `unsafe` (required in Rust 2024, `u-s0-04`).
2. `cxb_print` return type was `i64` instead of `c_int`—a signature mismatch causing UB (`u-s0-04`, `u-s0-06`).
3. `let ptr = CString::new(text)...?.as_ptr();` creates a **dangling pointer** because the temporary `CString` drops at the semicolon (`u-s0-11`).
4. No `Mutex` serializes calls to `cxb_print` (`u-s0-10`).
5. No `// SAFETY:` comments (`su-41`, `u-s0-10`).
6. `last_error` path omits `err_ptr.is_null()`, panics on non-UTF-8 via `.to_str().unwrap()` instead of `.to_string_lossy().into_owned()`, and **leaks** `err_ptr` by never calling `cxb_free(err_ptr)` (`u-s0-12`, `u-s0-13`).

**Fixed version:**

```rust
use std::ffi::{c_char, c_int, CStr, CString};
use std::sync::Mutex;

static PRINTER: Mutex<()> = Mutex::new(());

#[derive(Debug)]
pub enum PrinterError {
    InteriorNul,
    Device(String),
}

unsafe extern "C" {
    fn cxb_print(text: *const c_char) -> c_int;
    fn cxb_last_error() -> *mut c_char;
    fn cxb_free(s: *mut c_char);
}

fn last_error() -> String {
    let ptr = unsafe { cxb_last_error() };
    if ptr.is_null() {
        return String::from("unknown error");
    }
    // SAFETY: ptr is a C string the library made.
    let msg = unsafe { CStr::from_ptr(ptr) }
        .to_string_lossy()
        .into_owned();
    unsafe { cxb_free(ptr) };
    msg
}

pub fn print_label(text: &str) -> Result<(), PrinterError> {
    let c_text = CString::new(text)
        .map_err(|_| PrinterError::InteriorNul)?;
    let _lock = PRINTER.lock().unwrap();
    // SAFETY: c_text lives until the function ends,
    // and cxb_print does not keep the pointer.
    let code = unsafe { cxb_print(c_text.as_ptr()) };
    if code != 0 {
        return Err(PrinterError::Device(last_error()));
    }
    Ok(())
}
```

---

## Solution 3: `manifest_line!` Macro and `fn` vs. Macro Decisions (`u-s1-01`–`u-s1-06`, `u-s1-10`)

> *[Inferred Solution]*

**Part A:**

```rust
macro_rules! manifest_line {
    ($p:expr) => {
        compile_error!("manifest_line! needs a parcel and at least one field")
    };
    ($p:expr, $($f:ident),+) => {{
        let mut out = String::new();
        $( out.push_str(&format!("{}: {}\n", stringify!($f), $p.$f)); )+
        out
    }};
}
```

- Top-to-bottom matching catches `manifest_line!(parcel)` in Arm 1 with `compile_error!` (`u-s1-01`).
- Arm 2 uses `$p:expr`, `$f:ident`, `+` repetition, and `{{ ... }}` to return a `String` expression (`u-s1-02`, `u-s1-04`, `u-s1-05`).
- Macro hygiene prevents `let mut out` inside the macro from colliding with a caller's `out` variable (`u-s1-03`).

**Part B:**
1. **Shipping cents calculation:** Use a regular **`fn`** (`fn shipping_cents(weight_grams: u32, rate_per_kg: u32) -> u32`), because it takes a fixed number of typed values and gives clear definition-site compiler errors (`u-s1-10`).
2. **`DepotId(u16)` and `RouteId(u16)` newtypes:** Use **`macro_rules! id_type`** taking `($name:ident, $inner:ty)` (`u-s1-06`), because regular functions cannot accept type names or generate `struct` definitions (`u-s1-10`).

---

## Solution 4: `rustc` Pipeline & Zero-Cost Trade-Offs (`u-s2-02`–`u-s2-11`)

> *[Inferred Solution]*

1. `macro_rules!` operates on **tokens** produced during lexing (`u-s2-02`), before types exist, and expands during **AST** construction/name resolution (`u-s2-03`).
2. **HIR** desugars `for` loops into `Iterator::next` loops and performs type checking/inference (`u-s2-04`). **MIR** represents borrows, moves, and drops as explicit basic steps and runs the **borrow checker** (`u-s2-05`).
3. Two corrections (`u-s2-10`, `u-s2-11`):
   - **Debug builds skip most optimizations**, so iterator chains run slower in `cargo test` than in `--release` (`u-s2-11`).
   - "Zero-cost" describes what the **release optimizer** usually achieves—shifting cost to compile time and binary size—and is not a line-by-line guarantee; measure in release mode (`u-s2-11`, `u-s3-03`).

---

## Capstone Worked Reference (`parcels-printer` + `parcels-cli`)

> *[Inferred Solution]*

- **`parcels-printer/build.rs` (`u-s0-14`):**
  ```rust
  fn main() {
      println!("cargo:rustc-link-search=native=vendor");
      println!("cargo:rustc-link-lib=static=cxb_label");
  }
  ```
- **`parcels-printer/src/lib.rs` (`u-s0-02`, `u-s0-04`–`u-s0-13`, `su-41`, `su-45`):** Same `unsafe extern "C"`, `last_error()`, and `print_label()` shown in Solution 2, plus pure-Rust slice helpers tested under `cargo +nightly miri test`.
- **`parcels-cli/src/main.rs` (`u-s0-16`, `u-s1-01`–`u-s1-03`, `u-s1-06`):**
  - Uses `id_type!(VanId, u8);` and `macro_rules! label` (with `() => { compile_error!("label! needs a line") };` and `($($line:expr),+) => {{ ... }}`).
  - Calls `parcels_printer::print_label(&text)` with zero `unsafe`; on `Err(e)`, prints `eprintln!("printer error: {e}")` and returns `ExitCode::from(1)`.
- **Miri & `cargo check` reflection (`su-45`, `u-s2-09`):** `cargo check` skips LLVM (`u-s2-09`), and `cargo +nightly miri test` interprets pure-Rust tested paths (cannot check untested branches or native C machine code in `libcxb_label.a`, `su-45`).

---

## Scored Rubric (100 Points Total)

> *[Inferred Scored Rubric]*

| Criterion | Weight | Full Credit (100%) | Partial Credit (50%) | Zero (0%) |
| :--- | :---: | :--- | :--- | :--- |
| **1. `unsafe` & Rust 2024 Discipline** (`su-37`, `su-38`, `su-41`–`su-44`) | 20 | Explains `E0499` inside `unsafe`, fixes `static mut` & `unsafe fn` Rust 2024 issues, adds `// SAFETY:` comments, prefers `.get(0)` in production | Identifies some checks or missing `// SAFETY:`, misses Rust 2024 rules | Claims `unsafe` disables borrow checking or retains `static mut` |
| **2. Safe C FFI Contract** (`u-s0-02`–`u-s0-14`) | 30 | Isolates `unsafe` in `parcels-printer`, uses `unsafe extern "C"` + `std::ffi`, binds `CString` to a variable, mutex-guards calls, checks `NULL`, uses lossy `CStr`, calls `cxb_free` once, configures `build.rs` | Fixes most FFI issues but misses one critical safety invariant (e.g., temporary `CString`, `cxb_free`, or `is_null`) | Leaves dangling pointer, allocator mismatch, or `unsafe` leaked into `parcels-cli` |
| **3. Hygienic `macro_rules!` & `fn` Selection** (`u-s1-01`–`u-s1-06`, `u-s1-10`) | 20 | Correct arm order with `compile_error!`, `+` repetition, `{{ ... }}`, `ident`/`ty`/`expr` specifiers, hygiene explanation, and `fn`-first justification | Macro works on happy path but misses empty-arm guard, `{{ ... }}`, or `fn`-vs-macro rule | Uses macro for fixed-arg arithmetic or omits fragment specifiers |
| **4. `rustc` Pipeline, Miri Scope & Zero-Cost** (`su-45`, `u-s2-02`–`u-s2-11`) | 15 | Accurately maps Tokens/AST/HIR/MIR/LLVM, explains `cargo check` speed, states Miri path-coverage limit, and explains debug vs. release zero-cost caveats | Correct high-level stages but blurs HIR vs. MIR or overclaims Miri/zero-cost guarantees | Misstates borrow-check stage or claims Miri proves absence of UB |
| **5. Capstone Integration & Verification** (`u-s0-16`, `su-45`, `u-s1-08`) | 15 | Zero `unsafe` in `parcels-cli`, clean stderr/`ExitCode::from(1)` handling, and verified via `cargo check`, `cargo expand`, and Miri on pure-Rust tests | Partial integration or missing verification commands | Broken crate boundary or no verification plan |

**Mastery Threshold:** **85+ / 100** with zero critical safety misses in Criterion 2 (`CString` lifetime, `cxb_free`, `unsafe extern "C"` types). If below 85 or any Criterion 2 miss occurred, retry the corresponding drill before moving on.
