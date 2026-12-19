# `Option<T>` and `Result<T, E>` Fundamentals

## Learning Objectives
By the end of this lesson, you will be able to:
- Explain why sentinel values (`0`) and `null` references cause runtime crashes, and how `Option<T>` enforces explicit handling at compile time (`E0369`).
- Handle `Option<T>` using `match`, `if let`, `unwrap_or`, and `map` while reserving `unwrap`/`expect` for invariants.
- Explain why `Option<&T>` adds `+0` bytes of memory overhead via null-pointer optimization.
- Distinguish `Option<T>` (value may be absent) from `Result<T, E>` (operation can fail and must explain why) and recognize `#[must_use]` warnings.

---

## 1. Module 5 Overview: Errors and Absence Without `null` or Exceptions

Module 5 replaces `null` references and thrown exceptions with explicit, compiler-checked return types:
1. `Option<T>` for values that may be absent.
2. `Result<T, E>` (and `panic!` when appropriate) for failures that need a reason.
3. The `?` operator to propagate errors concisely.
4. A custom error enum (`ParcelError` with `BadCode`, `BadWeight`, `TooHeavy`, `InvalidTransition`) so callers react differently to each failure.

---

## 2. The Sentinel and `null` Trap

Using a magic sentinel value (such as `0` for an empty shelf slot) is a trap because the type system gives callers no warning—if any caller forgets `0` is special, calculations silently produce corrupt totals.

Similarly, languages with `null` references (Java, C#, JavaScript, PHP; introduced by Tony Hoare in 1965 and later called his "billion-dollar mistake") allow any reference to be `null`, so any dereference can crash at runtime.

---

## 3. `Option<T>`: Safe Optional Values (`Some(T)` / `None`)

Safe Rust has **no `null` references**. A value that might be missing uses the standard library enum `Option<T>` (`Some(T)` or `None`):

```rust
let shelf: [Option<u32>; 4] = [Some(1250), Some(800), None, Some(2400)];
```

*(Angle brackets `<T>` specify the inner type held by `Some`, covered further in Module 8.)*

### Compile-Time Separation (`E0369`)
`Option<u32>` is a **different type** from `u32`. Trying to add `100` directly to an `Option<u32>` fails `cargo check` with **`error[E0369]`** (cannot add a number to an `Option`), forcing you to handle `None` before using the inner value.

### Working with `Option<T>`
- **`match` and `if let`:**
  ```rust
  match slot {
      Some(weight) => println!("{} g", weight),
      None => println!("This slot is empty"),
  }
  ```
  When only the `Some` case matters, `if let Some(weight) = slot { ... }` is shorter.
- **`unwrap()` and `expect("...")` (warning):** Both extract the value from `Some` or **panic** on `None` (`shelf[2].unwrap()` panics with `called Option::unwrap() on a None value`; `expect` includes your message). Reserve both for cases where `None` would indicate a bug in your own code, never for genuinely empty slots.
- **`unwrap_or(default)`:** Substitutes an explicit caller-chosen fallback on `None`:
  ```rust
  load += slot.unwrap_or(0); // [Some(1250), Some(800), None, Some(2400)] -> 4450 g
  ```
- **`map(|x| ...)`:** Transforms the value inside `Some` with a closure and leaves `None` untouched:
  ```rust
  let packed = slot.map(|weight| weight + 50); // Some(1250) -> Some(1300), None -> None
  ```
- **Checked arithmetic (`checked_add`):** Fulfilling Module 2's overflow rule, `checked_add` returns `Option`: `Some(sum)` if it fits, or `None` on integer overflow.

### Zero-Cost Representation of `Option<&T>`
`Option<&T>` takes **no extra memory** compared to `&T`. On a 64-bit system, both `&Parcel` and `Option<&Parcel>` are 8 bytes: because a valid Rust reference is never `0`, Rust encodes `None` as all-zero bytes (`00 00 00 00 00 00 00 00`), giving Option safety with `+0` bytes of overhead.

![8-byte memory layout comparing &Parcel and Option<&Parcel> with zero extra bytes](../assets/l25-option-ref-memory-layout.png)

---

## 4. From `Option` to `Result<T, E>`

`Option` tells you *that* a value is missing (`None`), not *why* an operation failed. When a clerk enters a bad tracking code, the desk needs the error reason.

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

- **Returned as a value:** Nothing is thrown or jumped. A caller has two explicit exits and cannot access `T` without deciding how to handle `Err(E)`.
- **Unused `Result` warning:** Calling `TrackingCode::parse(text);` without using the returned `Result` triggers a `cargo check` warning (`unused Result that must be used` noting an `Err` may go unhandled). That warning is almost always right.

---

## Common Misconceptions
- **Misconception:** "Checking `if slot != None` lets me use `slot` as a `u32`." -> **Reality:** `Option<u32>` remains a distinct type (`E0369`); you must unwrap it via `match`, `if let`, `unwrap_or`, `map`, or `?`.
- **Misconception:** "Wrapping `&Parcel` in `Option<&Parcel>` doubles its memory size to store a tag." -> **Reality:** Null-pointer niche optimization uses the impossible all-zero address for `None`, adding 0 bytes.

## Retrieval Prompts
1. Why does `Option<u32> + 100` fail with `E0369`, and how does that prevent null-pointer bugs?
2. Compare `unwrap()`, `unwrap_or(0)`, and `map(|w| w + 50)` on `[Some(1250), None]`.
3. Why does ignoring a `Result` trigger a compiler warning instead of silent execution?

## Transfer Prompts
1. Replace a sentinel `-1` return value in a parcel bin lookup function with `Option<usize>` and handle the empty case with `unwrap_or` or `match`.
2. Use `checked_add` to compute total pallet weight safely and decide when to return `Option<u32>` vs. `Result<u32, String>`.
