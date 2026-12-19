# Solution 1: Smart Pointers & Compiler/Runtime Diagnostics

> **After-Attempt Solution & Inferred Rubric**: Open this file only after attempting [exercises/01-smart-pointers-diagnostics.md](../exercises/01-smart-pointers-diagnostics.md). The scored rubric below is an **inferred assessment adaptation** grounded in the source's demonstrated diagnostics and runtime behavior.

---

## Task 1 Solution (`E0072`)

1. **Diagnosis**: `enum Route { Stop(String, Route), End }` fails `cargo check` with `error[E0072]: recursive type 'Route' has infinite size` (`recursive without indirection`) because Rust must compute every type's stack size at compile time (`sh11-su-006`).
2. **Fix** (`sh11-su-007`, `sh11-su-008`):
   ```rust
   enum Route {
       Stop(String, Box<Route>),
       End,
   }

   let route = Route::Stop(
       "Hub A".into(),
       Box::new(Route::Stop("Hub B".into(), Box::new(Route::End))),
   );
   ```
   Each `Box` has a fixed pointer size, and dropping the head drops the entire owned chain.

---

## Task 2 Solution (`E0594`, `RefCell`, `Cell`)

1. **`E0594` cause**: `Rc<T>` only hands out shared references (`&T`) and forbids direct mutation, producing `error[E0594]: cannot assign to data in an 'Rc'` (`sh11-su-013`, `sh11-su-014`).
2. **`Rc<RefCell<Van>>` & panic fix** (`sh11-su-017`, `sh11-su-018`):
   - Holding `let desk = van.borrow();` while calling `van.borrow_mut()` violates "many readers or one writer" at runtime and panics with `RefCell already borrowed`.
   - **Fix**:
     ```rust
     use std::cell::RefCell;
     use std::rc::Rc;

     let van = Rc::new(RefCell::new(Van { id: "VAN-3", load_grams: 0 }));
     van.borrow_mut().load_grams += 1200; // temporary guard drops at semicolon

     let desk = van.borrow();
     println!("Load: {} g", desk.load_grams); // prints 1200 g
     drop(desk); // or end an inner `{ ... }` scope before mutating
     van.borrow_mut().load_grams += 800; // load becomes 2000 g

     // Recoverable alternative:
     if let Ok(mut guard) = van.try_borrow_mut() {
         guard.load_grams += 100;
     }
     ```
3. **`Cell<u32>` counter** (`sh11-su-020`):
   ```rust
   use std::cell::Cell;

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

---

## Task 3 Solution (Breaking Reference Cycles with `Weak<T>`)

1. **Leak cause**: Safe Rust prevents **use-after-free**, not memory leaks (`sh11-su-022`). With mutual `Rc` links (`Depot` <-> `Van`), both start at `strong_count == 2` (`main` + partner) and drop to `1` when `main` ends, never hitting `0` (`sh11-su-021`).
2. **Fix** (`sh11-su-023`, `sh11-su-024`): Keep `Depot -> Vec<Rc<Van>>` as the owning direction and use `Weak<Depot>` for `Van -> Depot`:
   ```rust
   use std::rc::{Rc, Weak};

   let depot = Rc::new(Depot::new("CxB Depot"));
   let back: Weak<Depot> = Rc::downgrade(&depot);

   match back.upgrade() {
       Some(d) => println!("Depot: {}", d.name),
       None => println!("Depot gone"),
   }
   ```
   When `depot` drops in `main`, its strong count hits `0`, freeing `Depot` and its vans cleanly; subsequent `back.upgrade()` calls return `None`.

---

## Scored Rubric (Inferred — 10 Points)

| Criterion | Points | Evidence Required |
| :--- | :---: | :--- |
| `E0072` diagnosed & fixed with `Box<Route>` | 2 | Correct explanation of infinite size + boxed enum (`sh11-su-006`, `sh11-su-007`) |
| `E0594` explained (`Rc` shared refs only) | 2 | Explains why `Rc` forbids direct mutation (`sh11-su-013`, `sh11-su-014`) |
| `RefCell` guard panic prevented (`drop` / scope / `try_borrow_mut`) | 2 | Guard dropped before `borrow_mut()` (`sh11-su-017`, `sh11-su-018`) |
| `Cell<u32>` used in `finish_stop(&self)` | 2 | Uses `.get()` / `.set()` with no borrow guards (`sh11-su-020`) |
| `Weak<Depot>` breaks cycle (`downgrade` + `upgrade`) | 2 | One-way `Rc` ownership + `Weak` back-pointer (`sh11-su-021`..`sh11-su-024`) |
