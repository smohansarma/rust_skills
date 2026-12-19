# 06 — Practice Drills & Capstone (`rust-unsafe-ffi-and-macros`)

> **Mode:** `practice` (`rust-unsafe-ffi-and-macros`)  
> **Covered affordances:** `focused-exercises`, `success-criteria`, `progressive-hints`, `retry-loop`, `capstone`  
> **Disclosure:** Prompts, success criteria, and progressive hints only. **Do not open [07-practice-solutions-rubric.md](07-practice-solutions-rubric.md) until you have completed an independent attempt.**
>
> *[Inferred Practice Exercises: The source course provides compiler error walkthroughs (`E0499`, Rust 2024 warnings/errors), Miri UB diagnostics, `parcels-printer` FFI code, and `macro_rules!` examples, but no standalone graded exercises. All drills, hints, and capstone prompts below are generator-authored inferences strictly grounded in the course's 52 semantic units.]*

---

## How to Use the Retry Loop

1. **Attempt** each drill or the capstone without looking at the solution file.
2. **Verify** your code or reasoning against the **Success Criteria** and run `cargo check`, `cargo expand`, or `cargo +nightly miri test` where applicable.
3. **If stuck**, reveal **one** hint tier at a time (Hint 1 -> Hint 2 -> Hint 3) and retry.
4. **After attempting**, compare your work against **[07-practice-solutions-rubric.md](07-practice-solutions-rubric.md)** to score yourself and identify any gaps to retry.

---

## Drill 1: Spot What `unsafe` Checks vs. Permits (`su-37`, `su-39`, `su-41`, `su-43`, `su-44`)

> *[Inferred Practice Exercise]*

Consider the following Rust 2024 snippet:

```rust
static mut PRINT_COUNT: u32 = 0;

pub unsafe fn read_first(weights: &[u32]) -> u32 {
    let a = &mut weights.to_vec();
    let b = a;
    let p = weights.as_ptr();
    PRINT_COUNT += 1;
    let count_ref = unsafe { &PRINT_COUNT };
    let _ = (b, count_ref);
    *p
}
```

Wait—let's make the borrow-check vs. `unsafe` contrast even sharper. Audit this second snippet too:

```rust
fn double_mut(weights: &mut Vec<u32>) {
    unsafe {
        let a = &mut *weights;
        let b = &mut *weights;
        a.push(1);
        b.push(2);
    }
}
```

**Your Task:**
1. Predict what `cargo check` reports on `double_mut` and why.
2. Identify **three** distinct Rust 2024 safety/diagnostic issues in `read_first` (one involving `static mut`, one involving `unsafe fn` body rules, and one involving unchecked slice preconditions).
3. Rewrite `read_first` as a **safe** function returning `Option<u32>` without `static mut`, and state what real-world method you should prefer over `.get_unchecked(0)`.

**Success Criteria:**
- Correctly names `E0499` and explains why `unsafe` does not disable borrow checking (`su-37`).
- Identifies the Rust 2024 `static mut` reference error (`su-44`), the Rust 2024 missing inner `unsafe { ... }` block warning inside `unsafe fn` (`su-43`), and the missing empty-slice precondition (`su-41`).
- Safe rewrite checks emptiness (or uses `.get(0).copied()`), replaces `static mut` with `Mutex` or an atomic, and documents any remaining `unsafe` block with `// SAFETY:` (`su-41`, `su-42`, `su-44`).

<details>
<summary>Hint 1 (Borrow Checker & Five Operations)</summary>
An `unsafe` block only unlocks five operations (`*p`, `unsafe fn`, `static mut`, `unsafe impl`, `union` reads). Does creating two `&mut` references require any of the five?
</details>

<details>
<summary>Hint 2 (Rust 2024 Rules)</summary>
Check `su-43` and `su-44`: what happens in Rust 2024 when you take `&PRINT_COUNT` on a `static mut`, and what happens when `*p` sits directly inside an `unsafe fn` without an inner `unsafe { ... }` block?
</details>

<details>
<summary>Hint 3 (Production Idiom)</summary>
Recall `su-42`: `first_weight` only uses `.get_unchecked(0)` to demonstrate the safe-wrapper shape; in real code, `.get(0)` avoids `unsafe` completely.
</details>

---

## Drill 2: Fix Three C FFI Bugs in a Wrapper Crate (`u-s0-04`, `u-s0-08`, `u-s0-09`, `u-s0-11`, `u-s0-12`, `u-s0-13`)

> *[Inferred Practice Exercise]*

A developer wrote this wrapper against `vendor/cxb_label.h` (`int cxb_print(const char *text);`, `char *cxb_last_error(void);`, `void cxb_free(char *s);`):

```rust
use std::ffi::{c_char, CStr, CString};

extern "C" {
    fn cxb_print(text: *const c_char) -> i64;
    fn cxb_last_error() -> *mut c_char;
    fn cxb_free(s: *mut c_char);
}

pub fn send_to_printer(text: &str) -> Result<(), String> {
    let ptr = CString::new(text).map_err(|_| "interior nul".to_string())?.as_ptr();
    let code = unsafe { cxb_print(ptr) };
    if code != 0 {
        let err_ptr = unsafe { cxb_last_error() };
        let msg = unsafe { CStr::from_ptr(err_ptr) }.to_str().unwrap().to_owned();
        return Err(msg);
    }
    Ok(())
}
```

**Your Task:**
Find and fix **all** FFI, Rust 2024, memory-lifetime, null-check, UTF-8, thread-safety, and allocator bugs in this code.

**Success Criteria:**
- Uses `unsafe extern "C"` and `c_int` matching `int` (`u-s0-04`, `u-s0-06`).
- Binds `CString` to a local variable so `.as_ptr()` does not dangle (`u-s0-11`).
- Synchronizes `cxb_print` with a `Mutex` (`u-s0-10`) and documents `// SAFETY:`.
- Checks `err_ptr.is_null()`, converts lossily via `.to_string_lossy().into_owned()`, and frees `err_ptr` once via `cxb_free(err_ptr)` (`u-s0-12`, `u-s0-13`).

<details>
<summary>Hint 1 (Declaration & ABI)</summary>
Check two things in the `extern "C"` block: Rust 2024 syntax (`u-s0-04`), and the return type of `cxb_print` (`c_int` vs `i64`).
</details>

<details>
<summary>Hint 2 (Pointer Lifetime & Concurrency)</summary>
When does `CString::new(text)...` drop in `let ptr = CString::new(text)...?.as_ptr();`? Also, does `cxb_label.h` guarantee thread safety?
</details>

<details>
<summary>Hint 3 (Error Retrieval & Ownership)</summary>
What if `cxb_last_error()` returns `NULL` or non-UTF-8 bytes (`0xFF`)? And who allocated `err_ptr`?
</details>

---

## Drill 3: Author `macro_rules!` Macros and Choose `fn` vs. Macro (`u-s1-01`–`u-s1-06`, `u-s1-10`)

> *[Inferred Practice Exercise]*

**Part A:** Write a `macro_rules! manifest_line` macro that:
1. Fails at compile time with `compile_error!("manifest_line! needs a parcel and at least one field")` if called with only `($p:expr)`.
2. Accepts `($p:expr, $($f:ident),+)` and returns a `String` expression containing lines formatted as `<field>: <value>\n` (using `stringify!($f)` and `$p.$f`), without colliding with a caller variable named `out`.

**Part B:** Decide whether each helper below should be a regular `fn` or a `macro_rules!`:
1. Computing shipping cents from `weight_grams: u32` and `rate_per_kg: u32`.
2. Generating `DepotId(u16)` and `RouteId(u16)` newtypes with `Debug, Clone, Copy, PartialEq, Eq, Hash`.

**Success Criteria:**
- Part A uses top-to-bottom arms (`($p:expr)` before `($p:expr, $($f:ident),+)`), `compile_error!`, `+` repetition, and `{{ ... }}` block expression (`u-s1-01`, `u-s1-02`, `u-s1-04`, `u-s1-05`).
- Explains hygiene for `out` (`u-s1-03`).
- Part B chooses `fn` for (1) and `macro_rules!` (`ident`, `ty`) for (2) with clear reasoning grounded in `u-s1-06` and `u-s1-10`.

<details>
<summary>Hint 1 (Arm Order)</summary>
In `macro_rules!`, arms are matched top-to-bottom (`u-s1-01`). Put the error-guard arm first.
</details>

<details>
<summary>Hint 2 (Fragment Specifiers & Hygiene)</summary>
Use `$p:expr` and `$f:ident` (`u-s1-04`, `u-s1-05`). Use double braces `{{ ... }}` so the macro expands to a single expression returning `String` (`u-s1-02`), and rely on macro hygiene (`u-s1-03`).
</details>

<details>
<summary>Hint 3 (Function vs. Macro)</summary>
Recall `u-s1-10`: fixed typed arguments belong in a regular `fn` for clear definition-site type errors; generating `struct` items with `ident` and `ty` requires a macro (`u-s1-06`).
</details>

---

## Drill 4: Trace `rustc` Pipeline Stages & Zero-Cost Trade-Offs (`u-s2-02`–`u-s2-11`)

> *[Inferred Practice Exercise]*

Answer these diagnostic questions concisely:
1. Why can `macro_rules!` accept a bare field identifier like `city`, whereas a regular function cannot? Name the stage where `macro_rules!` operates and the stage where macros expand.
2. In which IR does `rustc` desugar `for p in parcels` and infer types, and in which IR does the borrow checker verify moves and drops?
3. A developer runs `cargo test` (debug profile) to compare an iterator pipeline against a manual `for` loop, sees the iterator is slower, and concludes Rust's zero-cost abstractions are broken. What two facts from Module 12 correct this conclusion?

**Success Criteria:**
- Correctly identifies Tokens (`u-s2-02`) vs. AST expansion (`u-s2-03`), HIR (`u-s2-04`), and MIR (`u-s2-05`).
- Explains that debug builds skip most optimizations (`u-s2-11`) and that zero-cost applies under release optimization and must be measured rather than assumed (`u-s2-10`, `u-s2-11`).

<details>
<summary>Hint 1 (Early Stages)</summary>
Tokens (`u-s2-02`) -> AST (`u-s2-03`) -> HIR (`u-s2-04`) -> MIR (`u-s2-05`).
</details>

<details>
<summary>Hint 2 (Zero-Cost Caveats)</summary>
Review `u-s2-11`: where does the cost of zero-cost abstractions go, and what happens in debug builds?
</details>

---

## Capstone: Safe Label-Printer Subsystem (`parcels-printer` + Macros + Miri)

> *[Inferred Practice Exercise]*

Design and implement (on paper or in a Rust workspace) a minimal two-crate subsystem modeled on CXB Parcels:

1. **Crate `parcels-printer`:**
   - `build.rs` linking a static C library `cxb_label` located in `vendor`.
   - `unsafe extern "C"` declarations for `cxb_print`, `cxb_last_error`, and `cxb_free` using `std::ffi`.
   - A thread-safe `pub fn print_label(text: &str) -> Result<(), PrinterError>` with `PrinterError::InteriorNul` and `PrinterError::Device(String)`, proper `CString` lifetime, `// SAFETY:` comments, and `last_error()` freeing C strings via `cxb_free`.
   - A pure-Rust slice helper `first_weight(weights: &[u32]) -> Option<u32>` (and a unit test suite) that you verify under `cargo +nightly miri test`.
2. **Crate `parcels-cli`:**
   - Zero `unsafe` code.
   - Uses `id_type!(VanId, u8)` and `label![...]` (with empty-call `compile_error!` guard) to format a parcel label and pass it to `parcels_printer::print_label(&text)`, printing `printer error: <msg>` to stderr and returning `ExitCode::from(1)` on error.

**Success Criteria:**
- Zero `unsafe` tokens appear anywhere in `parcels-cli`.
- Every `unsafe` block in `parcels-printer` has a concrete `// SAFETY:` comment and no dangling temporary `CString`.
- `last_error()` handles `NULL`, lossy UTF-8, and single `cxb_free` call.
- `label!()` fails compilation with `compile_error!`; `label!["CXB-1042", "FRAGILE"]` compiles cleanly even if a local `let text = ...;` exists in scope.
- `cargo check` and `cargo +nightly miri test` (on the pure-Rust slice/macro tests) pass cleanly.
- You can articulate what Miri did **not** test (the external C `libcxb_label` binary) and why `cargo check` skips LLVM (`u-s2-09`, `su-45`).

<details>
<summary>Capstone Hint 1 (Crate Split & Linker)</summary>
Keep `build.rs` and `unsafe extern "C"` inside `parcels-printer`. `parcels-cli` depends only on `parcels-printer::print_label` (`u-s0-02`, `u-s0-14`, `u-s0-16`).
</details>

<details>
<summary>Capstone Hint 2 (Miri Scope)</summary>
Miri cannot interpret precompiled C object code (`libcxb_label.a`). Put your pure-Rust `unsafe` unit tests (e.g., `first_weight` / raw pointer checks) in tests that run without invoking the foreign C symbol, and run `cargo +nightly miri test` on those (`su-45`).
</details>

---

**Done attempting?** Proceed to **[07-practice-solutions-rubric.md](07-practice-solutions-rubric.md)** to review worked solutions and score your attempt.
