# Chapter 6: Shared Borrowing (`&T`) and Lifetime Basics

> **User job:** Lend values to functions for read-only inspection without transferring ownership, and understand why Rust rejects mutation through `&T` (`E0596`) and dangling references (`E0515`, `E0106`).

## Learning Objectives

By the end of this chapter, you will be able to:
1. Pass and accept shared references (`&T` / `&String`) and trace the stack-pointer relationship back to the owner.
2. Explain why `&` appears at both the parameter type and the call site.
3. Diagnose and fix `E0596` (mutating through `&`), `E0515` (returning a reference to a dropped local variable), and `E0106` (missing lifetime specifier).
4. Describe what the borrow checker checks at compile time vs. what a reference compiles to at runtime.

---

## 1. Borrowing Without Moving (`&`)

**Borrowing** lends a value without transferring ownership using `&`. For example, `&String` is the type of a reference to a `String`:

```rust
fn print_label(tag: &String) {
    println!("Label: {}", tag);
}

fn main() {
    let code = String::from("CXB-1042-NYC");
    print_label(&code);
    println!("Log: {}", code);
}
```

Running `cargo run` prints:
```text
Label: CXB-1042-NYC
Log: CXB-1042-NYC
```

A **reference** is a compiler-checked pointer to a value owned by someone else:
- On the stack, `tag` holds a pointer pointing to `code` (`ptr`, `len: 12`, `cap: 12`), which points to `"CXB-1042-NYC"` on the heap.
- The borrow ends when `print_label` returns, leaving `code` intact in `main` to be reused or re-lent as often as needed.

### Why `&` Appears in Two Places

Rust requires `&` in **both** the parameter type (`tag: &String`) and the call site (`print_label(&code)`) so anyone reading the call immediately sees that `code` is being **borrowed**, not moved.

---

## 2. Shared References Are Read-Only (`E0596`)

A plain reference (`&T`) is **read-only**. Attempting to mutate through it fails compilation:

```rust
fn print_label(tag: &String) {
    tag.push_str(" FRAGILE");
    println!("Label: {}", tag);
}
```

Exact compiler error (`src/main.rs:2:5`):
```text
error[E0596]: cannot borrow `*tag` as mutable, as it is behind a `&` reference
```

---

## 3. Borrowing Invariant: No Dangling References (`E0515` & `E0106`)

Rust enforces a fundamental invariant: **a reference must never outlive the value it points to.** Dangling references—a classic C memory-safety bug—do not compile in Rust.

### Example: Returning a Reference to a Local Variable (`E0515`)

```rust
fn make_label() -> &String {
    let label = String::from("CXB-1042-NYC");
    &label
}
```

When `make_label()` returns, its stack frame is popped and `label` is dropped, freeing its heap buffer—so a returned `&label` would point into freed memory (`dangling`). `cargo check` rejects this (`src/main.rs:3:5`):

```text
error[E0515]: cannot return reference to local variable `label`
  returns a reference to data owned by the current function
```

Notice that because `make_label()` takes `()` (no reference parameters) and returns `&String`, Rust also cannot infer what the returned reference could possibly borrow from, triggering a second diagnostic:

```text
error[E0106]: missing lifetime specifier
  expected named lifetime parameter
```

*(Explicit lifetime parameters are covered in full in Module 8.)*

### Fixing `E0515`: Return Ownership Instead

Fix `E0515` by returning the **owned `String`** itself rather than `&String`:

```rust
fn make_label() -> String {
    String::from("CXB-1042-NYC")
}
```

Returning `String` moves ownership out to the caller so the value is not dropped when `make_label` exits.

---

## 4. What the Borrow Checker Costs at Runtime

The **borrow checker** is the compiler component that proves at **compile time** that no reference is ever used after its value is dropped. At **runtime**, a reference is simply a plain memory address—just as fast as a C pointer, with zero runtime tracking overhead.

---

## Common Misconceptions

- **Misconception:** "Borrowing adds runtime reference counting or pointer checks."
  **Correction:** All shared-borrow lifetime checks happen at compile time; at runtime `&T` is a plain address with zero overhead.
- **Misconception:** "Returning `&label` from a helper avoids copying."
  **Correction:** Returning `&label` creates a dangling pointer (`E0515`); returning the owned `String` moves only the 24-byte stack header to the caller without copying heap text.

---

## Practice Prompts

### Retrieval
1. Why does Rust require `&` at both `fn print_label(tag: &String)` and `print_label(&code)`?
2. What compiler error triggers when you try to call `tag.push_str(...)` on `tag: &String`?
3. Why does `fn make_label() -> &String` trigger both `E0515` and `E0106`, and how do you fix it?

### Transfer
- A helper `fn build_tag(id: u32) -> &String` fails to compile. Explain why the function cannot return a reference to a newly formatted `String`, and rewrite its signature and body so ownership transfers cleanly to the caller.
