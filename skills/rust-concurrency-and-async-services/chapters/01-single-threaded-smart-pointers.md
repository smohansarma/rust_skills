# Chapter 1: Single-Threaded Smart Pointers (`Box`, `Rc`, `RefCell`, `Cell`, `Weak`)

## User Job

Choose and compose Rust's single-threaded smart pointers (`Box<T>`, `Rc<T>`, `RefCell<T>`, `Cell<T>`, and `Weak<T>`) to represent heap-allocated trait objects, recursive types, multi-owner graphs, interior mutability, and cycle-free back-pointers.

## Learning Objectives

- Explain why `Box<T>` enables heterogeneous `Vec<Box<dyn Label>>` collections and breaks infinite-size recursive types (`E0072`).
- Use `Rc<T>` for shared single-threaded ownership and recognize why `Rc` forbids mutation (`E0594`) and cross-thread transfer.
- Apply `RefCell<T>` and `Cell<T>` for interior mutability while avoiding runtime borrow panics.
- Identify reference-cycle memory leaks in safe Rust and break them with `Weak<T>` (`Rc::downgrade` and `.upgrade()`).

---

## 1. Module 10 Scope & Motivation

Module 10 covers shared-ownership smart pointers (`Box`, `Rc`, `RefCell`, `Cell`, `Weak`) in its first half and multi-threaded concurrency (`thread::spawn`, channels, `Arc`, `Mutex`, `RwLock`, atomics, deadlocks, and a TCP server) in its second half (`sh11-su-001`).

The starting motivation comes from Module 8: the CXB Parcels desk stores parcels and pallets together in a `Vec<Box<dyn Label>>` (`sh11-su-002`). Why does that vector require `Box`?

## 2. `Box<T>`: Single-Owner Heap Allocation

A **smart pointer** acts like a reference while also **owning** the value it points to; `Box<T>` is Rust's simplest smart pointer (`sh11-su-003`).

```rust
let parcel = Parcel::new("CXB-1042", 2400);
let b = Box::new(parcel);
```

- `Box::new` moves a value onto the heap while keeping a single-owner pointer on the stack (`sh11-su-004`).
- `Box` maintains a strict **1-to-1** owner-to-value relationship: dropping `b` drops the heap-allocated `Parcel` with it (`sh11-su-004`).

### Why `Vec<Box<dyn Label>>` Needs `Box`

Rust requires element sizes in a `Vec` to be known at compile time. `Parcel` and `Pallet` have different concrete sizes, whereas every `Box<dyn Label>` is a fixed-size **fat pointer** (storing the heap address of the value plus the vtable pointer for its `Label` methods) (`sh11-su-005`).

### Breaking Recursive Type Cycles (`E0072`)

A recursive type without pointer indirection cannot be sized at compile time (`sh11-su-006`):

```rust
enum Route {
    Stop(String, Route), // fails cargo check: E0072
    End,
}
```

Compiler diagnostic:
`error[E0072]: recursive type 'Route' has infinite size` (`recursive without indirection`), with help suggesting `Box`, `Rc`, or `&`.

Wrapping the recursive field in `Box<Route>` fixes the size (`sh11-su-007`):

```rust
enum Route {
    Stop(String, Box<Route>),
    End,
}
```

In a boxed recursive chain (a two-stop `Route` ending in `End`), each `Box` owns the rest of the chain, so dropping the first stop drops the entire chain (`sh11-su-008`).

---

## 3. `Rc<T>`: Single-Threaded Reference Counting

`Box` permits only **one** owner. That fails when two independent route plans—a morning plan and an afternoon plan—must share one van (`Van 3`), and either plan could finish and be dropped first (`sh11-su-009`).

`Rc<T>` (reference counted) enables multiple owners on a single thread (`sh11-su-010`):

```rust
use std::rc::Rc;

let van = Rc::new(Van::new("Van 3"));
let owner2 = Rc::clone(&van);
```

- `Rc::new` allocates the value on the heap alongside a strong counter starting at `1`.
- `Rc::clone(&van)` copies **only the heap address** and increments the counter—no deep clone of the underlying `Van` occurs (`sh11-su-010`).
- When `main` plus the morning and afternoon plans each hold an `Rc`, `strong_count` is `3`. Dropping each owner decrements the counter, and the `Van` is dropped only when the counter hits `0` (`sh11-su-011`).
- **Convention**: Prefer `Rc::clone(&van)` over `van.clone()` so readers immediately see a cheap pointer/counter increment rather than an expensive deep copy (`sh11-su-012`).

### Two Compiler-Enforced Limits of `Rc<T>` (`E0594`)

Rust enforces two strict boundaries on `Rc<T>` (`sh11-su-013`):
1. **Shared references only** (read allowed, direct mutation disallowed).
2. **One thread only** (non-atomic counter is not `Send`).

Attempting to mutate through an `Rc` fails `cargo check` with **`E0594`** (`sh11-su-014`):

```rust
let van = Rc::new(Van::new("VAN-3"));
let morning = Plan::new(Rc::clone(&van));
let afternoon = Plan::new(Rc::clone(&van));
morning.van.load_grams += 1200; // error[E0594]: cannot assign to data in an `Rc`
```

---

## 4. `RefCell<T>` and `Cell<T>`: Interior Mutability

### `RefCell<T>` and Runtime Borrow Guards

`RefCell<T>` provides **interior mutability**—mutating a value through a shared reference—by enforcing Rust's "many readers or one writer" borrow rule at **runtime** instead of compile time (`sh11-su-015`).

![RefCell borrow guards](../assets/refcell-borrow-guards.png)

- `.borrow()` increments the active `READ` counter and returns a read guard (`Ref<T>`).
- `.borrow_mut()` checks that no readers or writers are active, increments `WRITE` to `1`, and returns a `RefMut<T>` write guard (`sh11-su-016`).
- Dropping a guard decrements its counter automatically (RAII).

Combining `Rc` and `RefCell` lets shared owners mutate sequentially when guards are temporary (`sh11-su-017`):

```rust
let van = Rc::new(RefCell::new(Van::new("VAN-3")));
van.borrow_mut().load_grams += 1200; // RefMut guard drops at semicolon
```

### Runtime Borrow Panic & Fixes

Breaking `RefCell`'s borrow rule at runtime causes a **panic** (`RefCell already borrowed`) (`sh11-su-018`):

```rust
// Buggy: `desk` read guard stays in scope while `borrow_mut()` runs -> panic
let desk = van.borrow();
println!("Load: {} g", desk.load_grams);
van.borrow_mut().load_grams += 800;
```

Fixes (`sh11-su-018`):
- End the guard's `{ ... }` scope, or call `drop(desk);` before `van.borrow_mut()`.
- Use `try_borrow_mut()`, which returns a `Result` for recoverable error handling instead of panicking.

**Trade-off**: `RefCell` defers borrow errors from compile time to runtime; keeping each guard's lifetime as short as possible makes runtime borrow panics rare (`sh11-su-019`).

### `Cell<T>` for Small `Copy` Types

For small `Copy` types (like a counter), `Cell<T>` is a lighter interior-mutability tool that **never hands out references** and therefore cannot panic on overlapping borrows (`sh11-su-020`):

```rust
struct Plan {
    stops_done: Cell<u32>,
}

impl Plan {
    fn finish_stop(&self) {
        let n = self.stops_done.get();
        self.stops_done.set(n + 1);
    }
}
```

`finish_stop(&self)` takes a shared `&self` yet safely updates `stops_done` by copying values in and out with `.get()` and `.set()` (`sh11-su-020`).

---

## 5. Reference Cycles and `Weak<T>`

### Safe Rust Prevents Use-After-Free, Not Memory Leaks

If a `Depot` holds `Vec<Rc<Van>>` and each `Van` holds `Rc<Depot>`, they form a **reference cycle**: initially both have `Rc = 2` (`main` + partner). When `main` ends, both counts drop to `1` and never reach `0`, so neither is ever dropped or freed (`sh11-su-021`).

- Safe Rust guarantees **no use-after-free**, **not** that every value is freed (`sh11-su-022`).
- In long-running servers, reference cycles leak memory continuously.

### Breaking Cycles with `Weak<T>`

`Weak<T>` is a non-owning pointer created via `Rc::downgrade(&rc)`. It increments a separate **weak count** that does not keep the heap value alive, and `.upgrade()` returns `Option<Rc<T>>` (`sh11-su-023`).

![Weak pointer downgrade and upgrade](../assets/weak-pointer-upgrade.png)

```rust
use std::rc::{Rc, Weak};

fn main() {
    let depot = Rc::new(Depot::new("CxB Depot"));
    let back: Weak<Depot> = Rc::downgrade(&depot);

    match back.upgrade() {
        Some(d) => println!("Depot: {}", d.name),
        None => println!("Depot gone"),
    }
}
```

- When `strong_count` reaches `0`, the value is dropped even if `weak_count > 0`, and `.upgrade()` returns `None`.
- **Architectural rule**: Choose one owning direction with `Rc` (the `Depot` owns `Vec<Rc<Van>>`) and make the back-pointer `Weak` (`Van` points back to `Depot` with `Weak<Depot>`). When `main` drops `depot`, its strong count hits `0` and all vans free cleanly (`sh11-su-024`).
- **Scope boundary**: All of `Rc`, `RefCell`, `Cell`, and `Weak` assume a **single thread** (`sh11-su-024`).

---

## Retrieval & Transfer Prompts

1. **Retrieval**: Why does `Box::new` solve `error[E0072]` on `enum Route`, and why does `Rc::clone(&van)` trigger `error[E0594]` when you try to mutate `van.load_grams`?
2. **Transfer**: Suppose a single-threaded UI widget tree needs parent-to-child ownership and child-to-parent traversal, plus a `Copy` hover-count integer on each widget. Which smart pointer combination avoids both borrow panics on the counter and reference-cycle memory leaks?
