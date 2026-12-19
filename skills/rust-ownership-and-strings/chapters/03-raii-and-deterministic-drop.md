# Chapter 3: Deterministic Cleanup and RAII `Drop`

> **User job:** Learn exactly when and in what order Rust frees memory, closes files, and flushes buffers at scope exit without a runtime garbage collector.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Contrast Rust's compile-time deterministic drop insertion against runtime garbage collection and manual `close`/`with` blocks.
2. Predict how nested scopes drop inner values earlier than outer values, and how `Vec` drops its elements before its buffer.
3. Explain why Rust drops variables in **reverse order of creation** (LIFO) using the `BufWriter(&log)` dependency pattern.

---

## 1. Deterministic Drop Without a Garbage Collector

Rust drops values deterministically at the **closing curly brace `}`** of the owner's scope by inserting cleanup code at **compile time**—there is no background runtime garbage collector pausing your program to scan memory.

### Inner Scopes Drop Earlier

Consider an inner block inside `main`:
- An outer `code = String::from("CXB-1042")` stays alive across the entire outer function body.
- An inner `{ let note = String::from("Fragile"); }` is valid only inside its inner braces and is dropped immediately at the inner closing brace `}`.

### Nested Container Cleanup (`String` vs. `Vec`)

- Dropping a `String` returns its heap character buffer.
- Dropping a `Vec` drops **every element inside it first** (for example, each owned `String` inside a `Vec<String>`), and **then** returns the vector's own heap buffer.

---

## 2. RAII: Beyond Heap Memory

Ownership cleanup (often called **RAII** — Resource Acquisition Is Initialization) applies to non-memory resources too. When an owner leaves scope:
- **Files** are closed.
- **Network sockets** are shut down.
- **Locks** (covered in Module 10) are released.

Because cleanup is tied to scope exit, you do not need manual `close()` calls or special `with` statements to prevent forgetting cleanup.

| Language | File Cleanup Pattern |
| :--- | :--- |
| **Python** | `with open("orders.log") as f:` / `data = f.read()` (special context block required) |
| **Rust** | `use std::fs::File;` / `let log = File::open("orders.log").unwrap();` (automatically closed at `}`) |

---

## 3. Reverse Drop Order (Last Created, First Dropped)

Values declared in the same scope are dropped in **reverse order of creation**: last created, first dropped.

For example, if a scope creates a tracking code, then a note, then opens a log file, at scope exit the log file is closed first, the note second, and the tracking code last.

### Why Reverse Order Matters: `BufWriter` Borrowing `File`

```rust
use std::fs::File;
use std::io::{BufWriter, Write};

fn main() {
    let log = File::create("drop.log").unwrap();
    let mut out = BufWriter::new(&log);
    writeln!(out, "CXB-1042 sorted").unwrap();
}
```

Here `out` (`BufWriter`) borrows `log` (`File`) and was created **after** `log`:
- If `log` were closed before `out` flushed, buffered bytes would fail to write to a closed file!
- Because Rust drops in reverse creation order, `out` is dropped and flushed **first**, and `log` is closed **second**—preserving both data integrity and reference validity.

---

## Common Misconceptions

- **Misconception:** "Without a garbage collector, Rust only frees heap strings automatically and still needs manual `file.close()` calls."
  **Correction:** Deterministic scope drop runs on **all** owned types with cleanup logic (`String`, `Vec`, `File`, sockets, locks).
- **Misconception:** "Variables in a function are dropped top-to-bottom in declaration order."
  **Correction:** They are always dropped **bottom-to-top** (reverse creation order) so later variables that borrow or wrap earlier variables are cleaned up first.

---

## Practice Prompts

### Retrieval
1. How does Rust free owned values at scope exit without running a garbage collector?
2. When a `Vec<String>` goes out of scope, in what order are the elements and the vector's outer buffer freed?
3. In `let log = File::create("drop.log").unwrap(); let mut out = BufWriter::new(&log);`, which variable drops first and why is that order essential?

### Transfer
- Suppose a scope creates `let dir_path = String::from("logs");` and then `let writer = BufWriter::new(File::create("logs/out.log").unwrap());`. Trace the exact drop sequence at `}`. What would break if Rust dropped variables top-to-bottom instead?
