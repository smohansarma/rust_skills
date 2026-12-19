# Chapter 3: Shared Mutable State (`Arc`, `Mutex`, `RwLock`, `AtomicU64`) & Deadlocks

## User Job

Share mutable state safely across threads using `Arc<Mutex<T>>`, `Arc<RwLock<T>>`, and lock-free `AtomicU64` counters while avoiding poisoning surprises, slow critical sections, atomic lost updates, and lock-order deadlocks.

## Learning Objectives

- Contrast message passing (`mpsc`) against shared mutable state (`Arc<Mutex<T>>`, `Arc<RwLock<T>>`).
- Manage `MutexGuard` lifetimes, `LockResult` / `PoisonError`, and short critical sections without double-locking on one thread.
- Choose between `Mutex` and `RwLock` considering reader concurrency, short-read overhead, and OS-dependent writer starvation.
- Use `AtomicU64::fetch_add` with `Ordering::Relaxed` or `Ordering::SeqCst`, avoiding load-then-store race conditions.
- Prevent silent multi-lock deadlocks using a single global lock acquisition order.

---

## 1. Why the Depot Status Board Needs Shared Mutable State

Channels and `thread::scope` do not cover the depot status board, where every scanner thread must mutate **one shared `HashMap<TrackingCode, Status>`** (`CXB-48213-NY -> Arrived`, `CXB-51077-BO -> Sorted`) while the desk reads it (`sh11-su-046`, `sh11-su-047`).

### `Arc<T>`: Atomic Reference Counting

`Arc<T>` (**atomically reference counted**) is the multi-threaded counterpart to `Rc<T>`: it updates its reference count with indivisible CPU atomic operations so handles can be moved across threads safely (`sh11-su-048`). Because atomic instructions cost slightly more than non-atomic increments, `Rc<T>` remains preferable on a single thread.

Like `Rc<T>`, `Arc<T>` hands out only shared references (`&T`), so cross-thread mutation requires a synchronization wrapper (`sh11-su-049`).

---

## 2. `Arc<Mutex<T>>`: Mutual Exclusion

`Arc<Mutex<HashMap<...>>>` is the thread-safe counterpart of `Rc<RefCell<T>>` (`sh11-su-049`).

```rust
fn record(board: &Board, code: TrackingCode) {
    let mut map = board.lock().unwrap();
    map.insert(code, Status::Sorted);
} // MutexGuard drops here and releases the lock automatically
```

- `.lock()` blocks until the lock is free and returns a `MutexGuard` acting like `&mut T`. Dropping the guard releases the lock automatically—even on early returns—with no separate `unlock` method (`sh11-su-050`).
- Each scanner thread clones `Arc::clone(&board)`, locks the map inside its loop to insert a status, and lets the guard drop at the end of each iteration so idle scanners never hold the lock (`sh11-su-051`).

### Poisoning (`LockResult` and `PoisonError`)

`.lock()` returns `LockResult<MutexGuard<'_, T>>` (`Ok(guard)` or `Err(PoisonError)`) because if a thread panics while holding the guard, the protected data might be in a half-updated state, **poisoning** the `Mutex` (`sh11-su-052`).
- Calling `.unwrap()` propagates the panic to waiting threads.
- Calling `err.into_inner()` recovers the inner guard if you know the data remains valid (`sh11-su-052`).

### Critical Section Discipline & Pitfalls

1. **Temporary guard drop**: In `let status = board.lock().unwrap().get(code).cloned();`, the temporary `MutexGuard` drops immediately at the semicolon (`su-053`).
2. **Never hold a guard across slow I/O**: The most common `Mutex` mistake is holding the lock while writing to disk or network. Scope the lock tightly and drop it before I/O (`su-054`):

```rust
{
    let mut map = board.lock().unwrap();
    map.insert(scan.code, scan.status);
} // guard dropped before slow disk write
log.write_all(line.as_bytes())?;
```

3. **Never re-lock on the same thread**: Locking the same `std::sync::Mutex` twice on the same thread while the first guard is still alive will either wait forever (deadlock) or panic without guarantee (`su-055`).

---

## 3. `RwLock<T>`: Concurrent Readers, Exclusive Writer

With `Arc<Mutex<T>>`, every reader is treated like an exclusive writer (`su-056`). In the CXB depot, desk clerks answering customer calls read the status board far more often than scanners update it, yet `Mutex` forces two concurrent readers to block and wait for each other (`su-73-01`).

`std::sync::RwLock<T>` enforces "many readers **or** one writer" across threads at runtime (`su-73-02`):
- `.read()` returns `LockResult<RwLockReadGuard<'_, T>>`—many threads can hold read guards simultaneously (`su-73-02`, `su-73-03`).
- `.write()` returns `LockResult<RwLockWriteGuard<'_, T>>`—waits until all active read and write guards drop (`su-73-02`, `su-73-03`).
- Switching the status board to `Arc<RwLock<HashMap<...>>>` lets clerks read concurrently while a scanner write waits (`su-73-04`).

### `RwLock` Qualifications

- **OS-dependent writer starvation**: Whether a waiting writer jumps ahead of newly arriving readers depends on the OS (e.g., Windows vs. Linux). Under continuous overlapping reads, a waiting writer can be starved (`su-73-05`).
- **Measure before switching**: `RwLock` has higher bookkeeping cost than `Mutex`. When reads are brief, a `Mutex` often performs just as well—benchmark your workload before switching (`su-73-06`).

---

## 4. `AtomicU64`: Lock-Free Counters & Memory Ordering

For a single counter (such as total scans received today), `std::sync::atomic::AtomicU64` updates a `u64` using lock-free CPU atomic instructions and can live directly in a `static` without `Arc` (`su-73-07`):

```rust
use std::sync::atomic::{AtomicU64, Ordering};

static SCANS: AtomicU64 = AtomicU64::new(0);

// Inside scanner threads:
SCANS.fetch_add(1, Ordering::Relaxed);
let total = SCANS.load(Ordering::Relaxed);
```

- **Memory `Ordering` rules**: Use `Ordering::Relaxed` for a standalone counter that no other memory synchronization depends on, and `Ordering::SeqCst` (sequentially consistent) when unsure (`su-73-08`, `su-73-09`).
- **Safety vs. correctness**: All atomic `Ordering` values in Rust are memory-safe (no UB), yet choosing an ordering that is too weak can still break cross-thread logic (`su-73-10`).
- **Lost-update race condition**: Calling `let n = SCANS.load(SeqCst);` followed by `SCANS.store(n + 1, SeqCst);` has no data race and compiles cleanly, yet two threads can both load `40` and both store `41`, losing an increment (`su-73-11`). Replacing load-then-store with `SCANS.fetch_add(1, SeqCst)` performs the read and increment as **one indivisible atomic step** (`su-73-12`).

---

## 5. Deadlocks & Global Lock Ordering

A **deadlock** occurs when two threads each hold one lock and wait forever for the other thread's lock (`su-73-13`):

- Suppose a correction thread locks **board → correction log**, while an export thread locks **correction log → board** (`su-73-14`).
- Usually they do not overlap, but if both acquire their first lock simultaneously, the program freezes silently (`exported: 0 rows`) with no panic and no error (`su-73-14`).
- **Compiler boundary**: Unlike data races, deadlocks are memory-safe in Rust, so the compiler issues **zero warnings or errors** for lock-order cycles (`su-73-15`).
- **Fix**: Enforce **one global lock acquisition order** across the entire program (e.g., every thread that needs both locks must lock `board` first, then `correction log`) and hold two locks simultaneously as rarely as possible (`su-73-16`).

---

## Retrieval & Transfer Prompts

1. **Retrieval**: Why does `SCANS.load(SeqCst)` followed by `SCANS.store(n + 1, SeqCst)` compile without error yet still lose scan counts, and how does `fetch_add` fix it?
2. **Transfer**: A monitoring thread needs both `metrics_cache: Mutex<...>` and `alert_queue: Mutex<...>`, while an exporter thread also reads both. What concrete rule prevents silent hangs, and why won't `cargo check` catch a violation?
