# Reference 2: Smart Pointers, Synchronization & Compiler Diagnostics

## User Job

Look up exact smart-pointer and synchronization selection rules, memory ordering guidelines, `OnceLock`/`LazyLock` versions, and compiler/runtime diagnostics across Modules 10–11.

---

## 1. Smart Pointer & Synchronization Selection Table

| Need | Type / Pattern | Thread Scope | Mutation Model & Key Rule |
| :--- | :--- | :--- | :--- |
| Single-owner heap allocation / trait objects / recursive types | `Box<T>` (`Box<dyn Label>`, `Box<Route>`) | Single or cross-thread (if `T: Send`) | 1-to-1 owner (`sh11-su-004`, `sh11-su-005`, `sh11-su-007`). |
| Shared ownership, read-only | `Rc<T>` (`Rc::clone(&x)`) | Single thread only (`!Send`, `!Sync`) | Shared refs only; drop occurs when `strong_count == 0` (`sh11-su-010`, `sh11-su-013`). |
| Shared single-thread mutation (general `T`) | `Rc<RefCell<T>>` | Single thread (`RefCell` is `Send`, `!Sync`) | Runtime borrow check (`READ`/`WRITE` guards); keep guards short or `drop()`/`try_borrow_mut()` (`sh11-su-015`, `sh11-su-018`). |
| Shared single-thread mutation (`Copy` `T`) | `Cell<T>` (`.get()`, `.set()`) | Single thread (`!Sync`) | Copies values in/out; never hands out references, zero borrow-panic risk (`sh11-su-020`). |
| Break `Rc` reference cycles | `Weak<T>` (`Rc::downgrade`, `.upgrade()`) | Single thread | Weak count does not keep value alive; `.upgrade()` returns `Option<Rc<T>>` (`sh11-su-023`, `sh11-su-024`). |
| Share-nothing message pipeline | `mpsc::channel()` / `mpsc::sync_channel(n)` | Cross-thread (`T: Send`) | Owned messages (not borrowed `ScanLine<'a>`); `drop(tx)` in `main` closes `rx` (`sh11-su-036`, `sh11-su-037`, `sh11-su-040`, `sh11-su-042`). |
| Borrow local slices across workers | `std::thread::scope` (Rust 1.63+) | Scoped cross-thread | Zero-clone slice borrowing; benchmark vs. sequential for cheap work (`sh11-su-044`, `sh11-su-045`). |
| Cross-thread shared ownership | `Arc<T>` (`Arc::clone(&x)`) | Multi-thread (requires `T: Send + Sync` for `&T` sharing) | Atomic reference counter (`sh11-su-048`). |
| Cross-thread shared mutable state | `Arc<Mutex<T>>` | Multi-thread | Exclusive `.lock()` -> `LockResult<MutexGuard>`; watch for slow I/O, re-locking, poisoning (`sh11-su-049`..`su-055`). |
| Read-heavy cross-thread map | `Arc<RwLock<T>>` | Multi-thread | Many `.read()` or one `.write()`; OS-dependent writer starvation; measure vs. `Mutex` (`su-73-02`..`su-73-06`). |
| Lock-free single counter | `static AtomicU64` (`fetch_add`, `load`) | Multi-thread | No `Arc` needed; use `fetch_add` (not `load` + `store`) with `Relaxed` or `SeqCst` (`su-73-07`..`su-73-12`). |
| Read-only runtime global config | `OnceLock<T>` (1.70+) / `LazyLock<T>` (1.80+) | Multi-thread | `OnceLock` uses explicit `.set(...)`; `LazyLock` runs closure on first read (`su-74-07`, `su-74-08`). |

---

## 2. Compiler Diagnostics & Runtime Failure Reference

| Error / Symptom | Exact Cause | Fix |
| :--- | :--- | :--- |
| `error[E0072]: recursive type 'Route' has infinite size` | Recursive enum variant without pointer indirection (`sh11-su-006`) | Wrap recursive field in `Box<Route>` (`sh11-su-007`). |
| `error[E0594]: cannot assign to data in an 'Rc'` | Attempting mutation directly through shared `Rc` (`sh11-su-014`) | Wrap interior mutable state in `RefCell<T>` or `Cell<T>` (`sh11-su-015`, `sh11-su-020`). |
| `RefCell already borrowed` (runtime panic) | Overlapping `.borrow()` and `.borrow_mut()` guards (`sh11-su-018`) | End guard scope, call `drop(guard)`, or use `try_borrow_mut()` (`sh11-su-018`). |
| Memory leak in safe Rust (`Rc` counts stay `1`) | Mutual `Rc` cycle (`Depot` <-> `Van`); safe Rust stops use-after-free, not leaks (`sh11-su-021`, `sh11-su-022`) | Make back-pointer `Weak<T>` via `Rc::downgrade` (`sh11-su-023`, `sh11-su-024`). |
| `error[E0373]: closure may outlive the current function` | `std::thread::spawn(\|\| ...)` borrowing stack variable (`sh11-su-029`) | Use `move \|\| ...` or `std::thread::scope` (`sh11-su-029`, `sh11-su-044`). |
| `error[E0277]: 'Rc<Van>' / 'Rc<RefCell<Van>>' cannot be sent between threads safely` | Moving `!Send` `Rc` across `thread::spawn` (`sh11-su-031`, `su-75-02`) | Use `Arc<T>` / `Arc<Mutex<T>>` / `mpsc` channels (`sh11-su-036`, `sh11-su-048`, `sh11-su-049`). |
| `for scan in rx` / `join()` hangs forever | Original `tx` in `main` was never dropped (`sh11-su-040`) | Call `drop(tx);` right after spawning producer threads (`sh11-su-040`). |
| `Err(PoisonError)` from `.lock()` / `.read()` / `.write()` | Another thread panicked while holding the lock (`sh11-su-052`, `su-73-03`) | Propagate via `.unwrap()` or recover via `err.into_inner()` if valid (`sh11-su-052`). |
| Lost atomic increments (compiles cleanly) | Separate `load()` + `store()` race condition (`su-73-11`) | Replace with indivisible `fetch_add(1, Ordering::SeqCst)` (`su-73-12`). |
| Silent program freeze (no compiler warning) | Same-thread Mutex re-lock (`su-055`) or opposite lock order across threads (`su-73-14`, `su-73-15`) | Enforce one global lock acquisition order (`su-73-16`). |
| `error[E0752]: main function is not allowed to be async` | `async fn main()` without an executor (`su-78-02`) | Annotate with `#[tokio::main]` (`su-78-02`). |
| `future cannot be sent between threads safely` | Holding `!Send` `std::sync` lock guard across `.await` (`su-04`, `su-05`) | Scope `std` lock in `{ ... }` before `.await`, or use `tokio::sync` locks (`su-06`, `su-07`). |
| `error[E0277]: PhantomPinned cannot be unpinned` | Polling `&mut fut` in `tokio::select!` without pinning (`su-12`) | Pin first with `tokio::pin!(fut);` (`su-12`). |

---

## 3. Core Decision Rules & Rust Safety Boundaries

- **Compile-time vs. developer responsibility**: Rust's ownership + `Send`/`Sync` rules eliminate **data races** (UB) at compile time, whereas **logical race conditions** (event ordering, weak atomic orderings, `load`+`store`), **reference-cycle memory leaks**, and **deadlocks** remain the developer's responsibility (`sh11-su-022`, `sh11-su-033`, `su-73-10`, `su-73-15`, `su-75-04`).
- **Concurrency scaling boundary**: Keep thread-per-connection (`std::net::TcpListener`) for tens of active scanners (`su-74-09`, `su-78-05`); adopt Tokio when thousands of mostly idle connections overwhelm 2 MB stacks (`su-74-09`, `su-78-03`).
- **Binding rule**: Bind `0.0.0.0:PORT` for LAN/Wi-Fi devices; `127.0.0.1:PORT` rejects remote clients (`su-74-03`).
