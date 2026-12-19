# Chapter 4: Move Semantics, `E0382`, and Ownership Transfers

> **User job:** Understand why assigning or passing a `String` moves ownership rather than copying, how to read `error[E0382]`, and why moves are cheap at runtime.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Explain why `let sorted = code;` on a `String` moves ownership instead of performing an implicit deep copy or shallow pointer alias.
2. Read every diagnostic label of `error[E0382]: borrow of moved value` and recognize when **not** to apply the compiler's `.clone()` suggestion blindly.
3. Trace ownership transfers into and back out of functions (`load_van(code) -> String`) and explain why borrowing is usually cleaner.
4. State the exact runtime cost of a `String` move (copying the 24-byte stack header, zero heap copy, zero runtime invalidation cost).

---

## 1. Why `let sorted = code;` Moves Instead of Copying

Suppose you write `let sorted = code;` where `code` is a `String`:

- **Why not automatic deep copy?** Copying an arbitrarily large heap string on every assignment can be slow and hidden from the reader.
- **Why not copy only the stack header?** Duplicating `(ptr, len, cap)` while leaving both `code` and `sorted` valid would give **two owners** for the same heap block `"CXB-1042"`. When `main` exits, both `sorted` and `code` would try to free the same heap block—causing a **double free**.

Rust solves both problems cleanly: **`let sorted = code;` moves ownership** from `code` to `sorted`. `code` is marked invalidated at compile time, so only `sorted` owns and frees the heap block.

---

## 2. Reading `error[E0382]: borrow of moved value`

Attempting to read `code` after it has moved fails `cargo check` with `E0382`:

```rust
fn main() {
    let code = String::from("CXB-1042");
    let sorted = code;
    println!("{}", code);
}
```

Exact compiler diagnostic:

```text
error[E0382]: borrow of moved value: `code`
 --> src/main.rs:4:20
  |
2 |     let code = String::from("CXB-1042");
  |         ---- move occurs because `code` has type `String`, which does not implement the `Copy` trait
3 |     let sorted = code;
  |                  ---- value moved here
4 |     println!("{}", code);
  |                    ^^^^ value borrowed here after move
  |
help: consider cloning the value if the performance cost is acceptable
  |
3 |     let sorted = code.clone();
  |                      ++++++++
```

Notice the three diagnostic labels:
1. **Why it moved:** `code` has type `String`, which does not implement `Copy`.
2. **Where it moved:** line 3 (`let sorted = code;`).
3. **Where it was illegally reused:** line 4 (`println!("{}", code);`).

> **Qualification:** The compiler's `help: consider cloning` suggestion in `E0382` is only sometimes the right fix—do **not** apply `.clone()` blindly whenever you see `E0382`. Often the right answer is borrowing (`&String` / `&str`) instead of transferring ownership.

---

## 3. Moving Ownership Into and Out of Functions

Passing a `String` by value into a function works the same way as variable assignment:

```rust
fn load_van(code: String) {
    println!("Loaded {}", code);
} // parameter `code` is dropped here!

fn main() {
    let code = String::from("CXB-1042");
    load_van(code);          // ownership moves into `load_van`
    println!("{}", code);    // error[E0382]: value borrowed here after move
}
```

Because `load_van` took ownership of `code`, `code` is dropped when `load_van` returns, and `cargo check` flags `load_van(code)` as the move site.

### Returning Ownership (And Why It Gets Clumsy)

A function *can* hand ownership back to its caller by returning the `String`:

```rust
fn load_van(code: String) -> String {
    println!("Loaded {}", code);
    code
}

fn main() {
    let code = String::from("CXB-1042");
    let code = load_van(code);
    println!("{}", code);
}
```

However, returning ownership just so the caller can keep using its own value gets clumsy fast. When a function only needs to **inspect** a value without keeping it, **borrowing** (Chapter 6) is preferred.

---

## 4. Moves Are Cheap at Runtime

Even when a `String` holds a long heap payload—such as `"CXB-1042, Emma Carter, 2.4 kg, 14 Oak St"` (`len: 40`, `cap: 40`)—moving it does **not** touch the heap bytes:
- Only the **3-value, 24-byte stack header** (`ptr`, `len`, `cap`) is copied on the stack.
- Invalidating the old name (`code`) happens purely at **compile time** and costs **zero instructions** at runtime.

---

## Common Misconceptions

- **Misconception:** "Moving a long `String` into a function copies its text bytes."
  **Correction:** Only the 24-byte stack header (`ptr`, `len`, `cap`) moves regardless of whether the heap buffer is 8 bytes or 40+ megabytes.
- **Misconception:** "Whenever `E0382` suggests `.clone()`, adding `.clone()` is the idiomatic Rust fix."
  **Correction:** Treat `.clone()` suggestions critically; if the receiver only needs to read the value, borrowing (`&T` / `&str`) avoids both the move and any heap allocation.

---

## Practice Prompts

### Retrieval
1. What three pieces of information does `error[E0382]` point to in your source code?
2. Why does moving a 40-byte `String` cost the same at runtime as moving an 8-byte `String`?
3. What happens to `code` at the closing brace of `fn load_van(code: String)` if `load_van` does not return it?

### Transfer
- You call `archive_label(label)` where `fn archive_label(text: String)` logs `text` to stdout, and then you need to pass `label` to `send_sms(label)`. Explain why `send_sms(label)` fails `cargo check`, and compare the two ways to fix it without `.clone()` (returning ownership vs. changing `archive_label` to borrow).
