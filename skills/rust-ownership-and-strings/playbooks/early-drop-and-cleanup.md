# Playbook: Early `drop()` and Post-Move Cleanup

> **User job:** Release large heap allocations before a scope ends with `drop(value)` while understanding why moved-from variables are never double-dropped.

## When to Use

Use this operational procedure when a function allocates a large buffer (for example, a 50 MB `Vec<u8>`), finishes processing it early in the function body, and then performs slow work (`print_labels()`, `wait_for_van()`) where holding the memory until `}` is wasteful.

---

## 1. How Ownership Prevents Double Drop on Moved Values

Before calling `drop()` manually, keep Rust's move-and-drop invariant in mind:
- **A moved value is not dropped at its old variable name.**
- Only the **current owner** drops the value at the end of its own scope, ensuring every value is dropped **exactly once**.

---

## 2. Procedure: Freeing a Large Buffer Early with `drop(buffer)`

1. Allocate and use the large buffer via borrows while it is still needed (`sort_parcels(&buffer)`).
2. Call `drop(buffer);` as soon as you no longer need the data.
   - `drop` takes ownership of `buffer` and immediately runs cleanup, freeing the 50 MB heap allocation before the remaining calls run.
3. Proceed with subsequent work (`print_labels(); wait_for_van();`).

```rust
fn desk() {
    let buffer = vec![0u8; 50_000_000];
    sort_parcels(&buffer);
    drop(buffer);       // 50 MB freed immediately here
    print_labels();
    wait_for_van();
}
```

---

## 3. Expected State & Validation

- **Expected compile state:** `cargo check` succeeds with zero errors, and `buffer` is statically invalidated immediately after `drop(buffer);` (making accidental post-drop use impossible).
- **Expected runtime state:** The 50 MB buffer is freed before `print_labels()` and `wait_for_van()` execute rather than waiting until `desk()`'s closing `}`.
- **Validation:** Run `cargo check` (and `cargo run` / `cargo test` in your crate) after moving `drop(buffer);` right after the last read/borrow of `buffer`.

---

## 4. Recovery (If `cargo check` Fails After Adding `drop(...)`)

- **Symptom:** `error[E0382]: borrow of moved value: buffer` on a line below `drop(buffer);`.
- **Cause:** Because `drop(buffer)` takes ownership of `buffer`, the name `buffer` cannot be read or borrowed afterward—or an active borrow (`&buffer`) was still used after `drop(buffer)`.
- **Fix:** Move `drop(buffer);` strictly **after** the last expression that reads or borrows `buffer`.
