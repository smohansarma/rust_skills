# Exercise 1: Smart Pointers & Compiler/Runtime Diagnostics

> **Inferred Practice Adaptation**: The source course walks through these compiler diagnostics (`E0072`, `E0594`), runtime borrow panics, and `Rc` cycle leaks directly; this standalone practice lab is an inferred adaptation built from those verified cases. Attempt all tasks and run `cargo check` / `cargo run` before opening [solutions/01-smart-pointers-diagnostics.md](../solutions/01-smart-pointers-diagnostics.md).

## User Job

Diagnose and fix single-threaded ownership, interior-mutability, and reference-cycle bugs using `Box<T>`, `Rc<T>`, `RefCell<T>`, `Cell<T>`, and `Weak<T>`.

---

## Task 1: Fix Recursive Enum Infinite Size (`E0072`)

Given the failing definition from the CXB Parcels route model (`sh11-su-006`):

```rust
enum Route {
    Stop(String, Route),
    End,
}
```

1. Predict the exact compiler error code and why Rust rejects it.
2. Refactor `Route` to compile under `cargo check` and represent a two-stop route ending in `End`.

## Task 2: Fix `Rc` Mutation (`E0594`) and Runtime Borrow Panic

Start from this broken shared-van snippet (`sh11-su-014`, `sh11-su-018`):

```rust
use std::rc::Rc;

struct Van {
    id: &'static str,
    load_grams: u32,
}

fn main() {
    let van = Rc::new(Van { id: "VAN-3", load_grams: 0 });
    let morning = Rc::clone(&van);
    morning.load_grams += 1200;
}
```

1. Explain why `morning.load_grams += 1200` fails `cargo check` (`E0594`).
2. Wrap `Van` with interior mutability so both `morning` and `afternoon` can update `load_grams`, then demonstrate:
   - How holding `let desk = van.borrow();` across `van.borrow_mut().load_grams += 800;` triggers a runtime panic (`RefCell already borrowed`).
   - How to fix it without panicking (both with guard scoping / `drop(...)` and with `try_borrow_mut()`).
3. Add a `stops_done` integer counter on a `Plan` struct that updates inside `fn finish_stop(&self)` **without** any borrow-guard panic risk (`sh11-su-020`).

## Task 3: Break a `Depot` <-> `Van` Reference Cycle (`Weak<T>`)

A `Depot` holds `Vec<Rc<Van>>` and each `Van` holds a back-pointer to its `Depot` (`sh11-su-021`, `sh11-su-023`, `sh11-su-024`).

1. Explain why mutual `Rc` pointers leave `strong_count == 1` when `main` exits and leak memory even in safe Rust.
2. Refactor the back-pointer using `Weak<Depot>` (`Rc::downgrade` and `.upgrade()`) so dropping `depot` frees all vans cleanly and `back.upgrade()` handles both `Some(d)` and `None`.

---

## Success Criteria (Verify Before Checking Solutions)

- `cargo check` passes with zero errors (`E0072` and `E0594` resolved).
- `cargo run` prints the updated load (`1200` -> `2000` g) without panicking on `RefCell already borrowed`.
- `finish_stop(&self)` mutates `stops_done` via `&self` using `Cell<u32>`.
- Dropping the owning `Rc<Depot>` drops `Depot` and all `Van`s even if a `Weak<Depot>` remains.

## Progressive Hints

- **Hint 1 (Task 1)**: Look at `cargo check`'s help note for `E0072`: insert pointer indirection (`Box<Route>`).
- **Hint 2 (Task 2)**: `RefCell::borrow()` returns a `Ref` guard that stays alive until the end of its lexical scope (or `drop(guard)`). For `Copy` integers, `Cell<T>` uses `.get()` / `.set()` with no references.
- **Hint 3 (Task 3)**: Choose one owning direction (`Depot` owns `Van` via `Rc`), and downgrade the back-pointer (`Rc::downgrade(&depot)`).

## Retry Loop

If `cargo check` or `cargo run` fails:
1. Read the diagnostic code (`E0072`, `E0594`) or panic message (`RefCell already borrowed`).
2. Identify which guard or pointer has the wrong lifetime/ownership direction.
3. Apply the minimal fix and re-run `cargo check && cargo run` before checking [solutions/01-smart-pointers-diagnostics.md](../solutions/01-smart-pointers-diagnostics.md).
