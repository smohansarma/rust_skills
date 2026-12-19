# Chapter 8: `String` vs. `&str` and Slice Borrowing

> **User job:** Choose confidently between `String` and `&str` in variables and function signatures, slice strings and sequences (`&[T]`) without allocation, and avoid runtime slice panics.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Contrast the 3-word owned `String` (`ptr`, `len`, `cap`) with the 2-word borrowed `&str` slice (`ptr`, `len`).
2. Explain why string literals (`"CxB Parcels"`) have type `&str` and cannot be mutated, and convert them to `String`.
3. Apply the parameter & return rule: accept `&str` to read, accept `String` to own/store, return `String` to construct.
4. Generalize slices to `&[T]` on arrays and `Vec<T>`, and recognize runtime bounds and non-ASCII slicing hazards.

---

## 1. Two Primary String Types: `String` vs. `&str`

Nearly every Rust program uses both primary string types:
- **`String`** (owned text): growable, heap-allocated text represented on the stack by `(ptr, len, cap)`. When its owner goes out of scope, its heap text is dropped.
- **`&str`** (string slice / borrowed text): a non-owning view holding only `(ptr, len)`—a pointer to the first byte and a byte length. It cannot grow and never frees memory.

![Stack-vs-heap diagram comparing owned String code (ptr, len 12, cap 12) and borrowed &str view (ptr, len 4) pointing to "1042" inside CXBP-1042-NY on the heap](../assets/string-vs-str-memory-diagram.png)

### Why String Literals Are `&str`

String literals such as `"CxB Parcels"` have type `&str` and cannot be mutated because their bytes are baked directly into the compiled program binary (e.g., `cxb-parcels.exe`) for the entire program run.

To get a mutable, heap-allocated `String` from a literal, use `String::from(name)` or `name.to_string()`:

```rust
let name = "CxB Parcels";
let mut label = String::from(name);
let mut copy = name.to_string();
let part = &label[0..3];
```

---

## 2. Slicing a `String` Without Allocating

Range indexing a `String` borrows a `&str` slice directly into its existing heap buffer with zero allocation:

```rust
let code = String::from("CXBP-1042-NY");
let firm = &code[0..3];
let city = &code[10..];
println!("{firm} {city}"); // prints "CXB NY"
```

In memory, `firm` holds `(ptr at offset 0, len: 3)` and `city` holds `(ptr at offset 10, len: 2)` pointing right into `code`'s heap buffer.

### Slice Borrow Rules

Because a `&str` slice borrows its source `String`, borrow-checker rules forbid modifying or moving `code` while `firm` or `city` is still in use—guaranteeing a slice can never dangle or point at freed text.

---

## 3. Function Signatures: `&str` vs. `String` vs. `&String`

A recurring design question in every Rust project is: *which string type should a function accept or return?*

**Decision rule:**
- **Accept `&str`** when the function only needs to **read** text:
  ```rust
  fn print_label(code: &str) { ... }
  ```
- **Accept `String`** when the function needs to **store or own** the text:
  ```rust
  fn new_parcel(code: String) -> Parcel {
      Parcel { code }
  }
  ```
- **Return `String`** when the function **constructs new text**:
  ```rust
  fn label(city: &str) -> String {
      format!("Deliver to {city}")
  }
  ```

### Why `&str` Beats `&String` for Read-Only Parameters

An `&str` parameter accepts **both** string literals (`print_label("CXBP-1042-NY")`) **and** borrowed `String` values (`print_label(&code)` via automatic slice conversion), whereas `&String` rejects string literals.

---

## 4. Generalizing Slices (`&[T]`) & Runtime Bounds Warnings

Slices work on arrays and `Vec<T>` as well: `&[T]` lets a single function read sequences of any length without taking ownership or mutating:

```rust
fn total(weights: &[u32]) -> u32 {
    weights.iter().sum()
}
```

`total` works seamlessly on a 5-element array `shelf`, a 2-element array `cart`, a `vec!` `van`, or a subslice like `&shelf[1..3]` (viewing slots 1 and 2 as `&[u32]`).

### Two Slicing Warnings

1. **Runtime bounds panics:** Slices check bounds at runtime; requesting a range past the end panics just like out-of-bounds array indexing.
2. **Byte vs. letter qualification:** Byte-range slicing works safely on ASCII tracking codes like `CXBP-1042-NY` (1 byte per character), but for general text such as `"Café"`, bytes and letters are **not** one-to-one (`'é'` spans multiple bytes)—explored next in Chapter 9.

---

## Common Misconceptions

- **Misconception:** "Writing `tag: &String` is more idiomatic than `tag: &str` when callers have a `String`."
  **Correction:** Prefer `tag: &str`; it accepts `&String` automatically *and* also accepts string literals and subslices.
- **Misconception:** "Taking `&code[0..3]` copies 3 bytes into a new string."
  **Correction:** Slicing borrows a 2-word view `(ptr, len)` directly into `code`'s existing buffer with zero allocation.

---

## Practice Prompts

### Retrieval
1. What fields are in `&str` on the stack compared to `String`?
2. Why can't `"CxB Parcels"` be mutated in place, and what two calls create a mutable `String` from it?
3. When should a function parameter be `&str` vs. `String`, and why not `&String`?

### Transfer
- You have `let mut code = String::from("CXBP-1042-NY");`, `let firm = &code[0..3];`, then `code.push_str("-PRI");`, and finally `println!("{firm}");`. Predict what `cargo check` says and explain why.
