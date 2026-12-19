# Reference: `Drop` Trait and Safe Rust Memory-Safety Boundaries

> **User job:** Verify how `Drop` customization fits into Rust's ownership model and understand the exact boundary between guarantees safe Rust enforces (no use-after-free, no double free) and leaks that remain possible.

## 1. Built-In vs. Custom `Drop` Behavior

- Types such as `String` and `File` already implement their own `Drop` steps (freeing heap buffers, closing OS file handles).
- User-defined types can also define custom cleanup logic by implementing the **`Drop` trait** (covered in Module 8).

---

## 2. What Safe Rust Guarantees vs. What Can Still Happen

| Failure Mode | Safe Rust Guarantee | Module Notes |
| :--- | :--- | :--- |
| **Freeing too early (use-after-free)** | **Prevented at compile time** by ownership and the borrow checker | Enforced across `&T` and `&mut T` lifetimes |
| **Freeing twice (double free)** | **Prevented at compile time** by single ownership and move invalidation | Moved-from names are never dropped |
| **Memory leaks** | **Not 100% impossible** in safe Rust | Unusual cases can still leak memory (an example is shown in Module 10) |

---

## Decision Rule

Rely on scope-based `Drop` and the borrow checker for deterministic cleanup and freedom from dangling pointers and double frees—while remembering that safe Rust does **not** make memory leaks strictly impossible in every edge case (such as reference cycles covered in Module 10).
