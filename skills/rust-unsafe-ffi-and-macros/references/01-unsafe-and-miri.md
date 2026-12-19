# 01 — Unsafe Rust, Raw Pointers, Undefined Behavior, and Miri

> **Theme 1 of 4** (`rust-unsafe-ffi-and-macros` — Selected Thematic Curriculum)  
> **Covered semantic units:** `su-34`, `su-35`, `su-37`, `su-38`, `su-36`, `su-39`, `su-44`, `su-40`, `su-41`, `su-42`, `su-43`, `su-45`, `u-s3-01`

---

## Learning Objectives

By the end of this lesson, you will be able to:

1. Explain what `unsafe` does—and does **not**—change about Rust's compiler checks (especially borrow checking).
2. List the exact **five extra operations** unlocked inside an `unsafe` block.
3. Distinguish creating raw pointers (`*const T`, `*mut T`) from dereferencing them, and explain why dereferencing can cause Undefined Behavior (UB).
4. Confine `unsafe` blocks inside safe functions with documented `// SAFETY:` invariants, and distinguish safe wrappers from `unsafe fn` contracts (including Rust 2024 rules).
5. Avoid `static mut` globals in favor of atomics or `Mutex`es, and run `cargo +nightly miri test` to detect UB on tested paths while understanding Miri's coverage limits.

---

## 1. Why `unsafe` Exists: Reaching Outside What `rustc` Can Verify

In the **CXB Parcels** system, a new hardware label printer ships with a vendor-provided C library (`su-34`, `su-35`). Because `rustc` cannot analyze or verify C code, calling into that C driver requires the `unsafe` keyword (`su-35`, `su-36`).

For example, calling a vendor C function such as CXB Parcels' `labelkit` (`labelkit.h`, `labelkit.c`, `labelkit.lib`) function `lk_print_label` requires an `unsafe` block (`su-36`):

```rust
unsafe { lk_print_label(weight); }
```

*(Note: The Module 12 roadmap introduces the general crate-isolation pattern as `main.rs -> scan-safe -> libscan` (`su-35`), and Lecture 61 implements that pattern concretely as `parcels-cli -> parcels-printer -> libcxb_label` (`u-s0-01`, `u-s0-02`).)*

---

## 2. Misconception Check: `unsafe` Does Not Disable the Borrow Checker

> **Common Misconception:** Wrapping code in `unsafe { ... }` turns off all of Rust's safety checks.

**Reality (`su-37`):** An `unsafe` block does **not** disable Rust's borrow checker, type checker, or lifetime rules. Everything outside the five extra operations is checked as usual.

If you place two simultaneous mutable references inside an `unsafe` block:

```rust
unsafe {
    let a = &mut weights;
    let b = &mut weights;
}
```

`cargo check` still rejects the code with **`E0499`** (cannot borrow `weights` as mutable more than once at a time) and emits a warning that the `unsafe` block is unnecessary because nothing inside it uses any of the five `unsafe` operations (`su-37`).

---

## 3. The Five Operations Permitted Inside `unsafe`

Inside `unsafe { ... }`, the Rust compiler unlocks **exactly five** extra capabilities (`su-38`):

1. **Dereference a raw pointer** (`*p`)
2. **Call an `unsafe fn`** (including C FFI functions)
3. **Read or modify a `static mut`** global variable
4. **Implement an `unsafe trait`** (`unsafe impl`), promising an invariant the compiler cannot verify (such as `Send` in concurrent code)
5. **Read fields of a `union`** (primarily used to match C data layouts)

Every other Rust rule—ownership, moves, lifetimes, and `&` / `&mut` aliasing—remains strictly enforced (`su-37`, `su-38`).

---

## 4. Raw Pointers (`*const T` and `*mut T`)

Unlike Rust references (`&T` and `&mut T`), **raw pointers** (`*const T` and `*mut T`) are memory addresses with **no compiler-enforced guarantees** of pointing to live memory, being non-null, or satisfying exclusivity (`su-39`).

```rust
let p: *const u32 = &raw const weight;
let w = unsafe { *p };
```

- **Creating** a raw pointer (`&raw const weight`) is **safe** because nothing can go wrong until someone reads or writes through the address (`su-39`).
- **Dereferencing** (`*p`) requires an `unsafe` block because `rustc` cannot tell whether `p` points to live memory, freed memory, or address `0` (a null pointer) (`su-39`).

---

## 5. Avoid `static mut` Globals

Although reading or writing a `static mut` is one of the five `unsafe` operations, you should **avoid `static mut`** in practice (`su-44`):

```rust
static mut LABELS_PRINTED: u32 = 0;
// Concurrent threads racing on += 1 cause a data race (UB).
// In Rust 2024 edition, `unsafe { &LABELS_PRINTED }` (taking a reference
// to a static mut) is a compile error by default.
```

Because any thread can access a global `static mut`, concurrent updates easily introduce data races (Undefined Behavior), and in the **Rust 2024 edition**, creating a reference to a `static mut` is an **error by default** (`su-44`). Use **atomics** or **`Mutex`es** instead (`su-44`).

---

## 6. Undefined Behavior (UB): Why Violations Break Silently

When code inside an `unsafe` block violates Rust's invariants (for example, dereferencing a dangling or out-of-bounds pointer), the result is **Undefined Behavior (UB)** (`su-40`).

With UB, the language makes **no guarantees** about what the program will do:
- It may crash or corrupt memory.
- **Worse:** `cargo test` can pass (e.g., passing 12 tests in debug mode) while `cargo run --release` miscompiles because the optimizer assumes UB never happens—producing silent corruption far from the bug, such as printing `Label CXB-1042 · Weight: 0 g` and causing `billing.rs` to compute `Total: $0.00` (`su-40`).

---

## 7. Confining `unsafe`: Safe Wrappers, `// SAFETY:`, and `unsafe fn`

### Pattern A: Small `unsafe` Block Inside a Safe Function (`su-41`, `su-42`)

The standard Rust pattern—used internally by `Vec` and `String`—is to **confine a minimal `unsafe` block inside a safe function** that checks every required invariant first, and to document the proof with an uppercase **`// SAFETY:`** comment directly above the `unsafe` block (`su-41`):

```rust
fn first_weight(weights: &[u32]) -> Option<u32> {
    if weights.is_empty() {
        return None;
    }
    // SAFETY: not empty, so index 0 is in range.
    Some(unsafe { *weights.get_unchecked(0) })
}
```

**Important Qualification (`su-42`):** In real production code, use the safe `.get(0)` method rather than `.get_unchecked(0)`, because the optimizer often eliminates the bounds check anyway; `first_weight` is strictly a teaching example showing the safe-wrapper shape (`su-42`).

### Pattern B: `unsafe fn` and Rust 2024 Blocks (`su-43`)

Sometimes an API cannot enforce a precondition on its own and must shift that obligation to callers using `unsafe fn`, documented with a `/// # Safety` doc section (`su-43`):

```rust
/// # Safety
/// `index` must be in range (`index < self.len()`).
pub unsafe fn get_unchecked(&self, index: usize) -> &T {
    // ...
}
```

Callers must then verify the precondition and explain why at the call site:

```rust
// SAFETY: i was checked: i < weights.len()
```

In the **Rust 2024 edition**, `unsafe` operations performed inside the body of an `unsafe fn` still require an explicit `unsafe { ... }` block (otherwise the compiler warns), so the exact risky step inside the function stays clearly delimited (`su-43`).

---

## 8. Catching UB at Runtime with Miri

**Miri** is an interpreter for Rust tests that steps through executed code operation by operation and checks Rust's memory and aliasing rules (`su-45`, `u-s3-01`).

Consider a test with an out-of-bounds or dangling pointer bug:

```rust
let p = weights.as_ptr();
drop(weights);
let w = unsafe { *p };
```

Running Miri on the nightly toolchain:

```bash
cargo +nightly miri test
```

Miri immediately catches and reports the violation (`su-45`):

```text
error: Undefined Behavior: pointer is dangling (memory was freed)
```

*(Note: Miri also catches out-of-bounds reads such as `unsafe { *p.add(w.len()) }` in `weights.rs` (`u-s3-01`).)*

**Crucial Limitation (`su-45`):** Miri only inspects execution paths that your tests **actually run**. It catches real UB bugs in tested code, but it **cannot prove the absence of UB** across untested inputs or branches—nor can it interpret external C library machine code (`su-45`, `u-s3-01`).

---

## Retrieval & Transfer Prompts

### Retrieval Prompts (Check Yourself Without Looking Back)

1. What are the **exact five operations** unlocked by an `unsafe` block? (`su-38`)
2. If you write two `&mut` borrows to the same `Vec` inside `unsafe { ... }`, what does `cargo check` do? (`su-37`)
3. Why is creating `&raw const weight` safe while `*p` requires `unsafe`? (`su-39`)
4. Why can `cargo test` pass while `cargo run --release` outputs `Weight: 0 g` when UB is present? (`su-40`)
5. What does `cargo +nightly miri test` check, and why can a clean Miri run still leave UB in your crate? (`su-45`)

### Transfer Prompts (Apply the Mental Model)

1. **Design (`su-41`, `su-43`):** Suppose you write a helper that indexes a slice using a caller-supplied offset. When should it be a safe `fn` returning `Option<T>` vs. an `unsafe fn` with `/// # Safety`? Write the `// SAFETY:` comment a reviewer would expect.
2. **Rust 2024 Audit (`su-43`, `su-44`):** You inherit an older Rust crate containing `static mut COUNTER: u32 = 0` and an `unsafe fn` whose body dereferences a raw pointer without an inner `unsafe { ... }` block. What happens under Rust 2024, and how do you modernize both?
