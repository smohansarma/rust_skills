# Chapter 8: Async Pitfalls — Blocking Workers & `!Send` Lock Guards

## User Job

Prevent the two silent/compile-time concurrency hazards caused by sharing Tokio worker threads across thousands of tasks: stalling a worker thread with blocking `std` calls, and holding `std::sync` lock guards across `.await` points.

## Learning Objectives

- Recognize why blocking `std` I/O (`std::fs::File`, `std::thread::sleep`) or long CPU work inside an `async fn` compiles cleanly yet stalls hundreds of tasks.
- Replace blocking operations with async equivalents (`tokio::fs::File`, `tokio::time::sleep`) or offload them to `tokio::task::spawn_blocking`.
- Explain why holding a `std::sync::MutexGuard` or `RwLockWriteGuard` across `.await` fails `tokio::spawn` with `'future cannot be sent between threads safely'`.
- Choose between scoping a `std::sync` lock in `{ ... }` before `.await` versus switching to `tokio::sync::Mutex` / `RwLock`.

---

## 1. Async Compiles Like Normal Rust—And Hides Worker-Thread Bugs

Sharing a small pool of worker threads across thousands of async tasks introduces mistakes that look valid on the page and pass `cargo build` cleanly (`su-78-10`, `su-01`).

For example, inside `async fn handle_scanner`:

```rust
// Compiles cleanly—yet blocks the Tokio worker thread!
let mut log = std::fs::File::options().append(true).open(LOG)?;
writeln!(log, "{line}")?;
```

---

## 2. Mistake 1: Blocking the Tokio Worker Thread

Calling blocking `std` functions or running long CPU calculations inside an async task **stalls the entire Tokio worker thread** and every other task queued on it—with **no compiler error or runtime warning** (`su-02`):

- **Blocking examples**: `std::fs::File` reads/writes (such as appending to `scans.log`), `std::thread::sleep`, and long CPU loops (`su-02`).
- **Blast radius**: On a slow disk, hundreds of scanner tasks queued behind that single stalled worker thread freeze silently (`su-02`).

### Fixes: Async Equivalents or `spawn_blocking`

Resolve worker-thread blocking in one of two ways (`su-03`):

1. **Use async equivalents when available**:
   - `tokio::time::sleep(...)` instead of `std::thread::sleep`.
   - `tokio::{fs::File, io::AsyncWriteExt}`:
     ```rust
     let mut log = tokio::fs::File::options().append(true).open(LOG).await?;
     log.write_all(line.as_bytes()).await?;
     ```
2. **Offload unavoidable blocking/CPU work with `tokio::task::spawn_blocking`**:
   - When no async API exists (or for heavy synchronous/CPU work), `spawn_blocking(|| ...)` runs the closure on Tokio's separate **blocking thread pool** and returns a `JoinHandle` you can `.await` without tying up a Tokio worker thread (`su-03`).

---

## 3. Mistake 2: Holding a `std::sync` Lock Guard Across `.await`

Consider sharing `Board` as `Arc<std::sync::RwLock<...>>` and binding a guard across an `.await` (`su-04`):

```rust
// Fails cargo check inside tokio::spawn!
let mut b = board.write().unwrap();
b.update(&scan);
log_scan(&line).await?; // `b` (RwLockWriteGuard) is still alive across .await!
```

`cargo check` rejects `tokio::spawn(...)` with: **`future cannot be sent between threads safely`** (`su-04`).

### Why `std` Lock Guards Are `!Send`

1. **Thread-affinity**: Some OS locking primitives require unlocking on the **same OS thread** that acquired the lock, so `std::sync::MutexGuard` and `RwLockWriteGuard` are `!Send` (`su-05`).
2. **Work-stealing migration**: At an `.await` point, a Tokio task can pause on worker thread A and resume on worker thread B—moving a `!Send` guard across threads would be unsafe (`su-05`).
3. **Starvation**: Even if single-threaded, sleeping across `.await` while holding a lock blocks every other task trying to acquire it (`su-05`).

### Fixes: Scope Before `.await` vs. `tokio::sync` Locks

1. **Preferred for short in-memory updates — scope the `std` lock in `{ ... }`** (`su-06`):
   ```rust
   {
       let mut b = board.write().unwrap();
       b.update(&scan);
   } // guard drops here, BEFORE the .await!
   log_scan(&line).await?;
   ```
2. **When a guard genuinely must stay held across `.await` — use `tokio::sync::Mutex` or `tokio::sync::RwLock`** (`su-07`):
   - `board.write().await` yields the task while waiting for the lock and returns a **`Send` guard** that can cross `.await` points.
   - **Rule of thumb**: Tokio's own documentation recommends keeping `std::sync::Mutex` (or `RwLock`) for short critical sections with **no `.await` inside**, because `std` locks are cheaper than `tokio::sync` locks (`su-07`).

---

## Retrieval & Transfer Prompts

1. **Retrieval**: Why does `tokio::spawn` reject holding a `std::sync::RwLockWriteGuard` across an `.await`, and why does Tokio recommend `std::sync::Mutex` over `tokio::sync::Mutex` when no `.await` happens inside the lock?
2. **Transfer**: Inside an `async fn` request handler, you need to call a synchronous compression library that takes 25 ms per payload, and then update an in-memory `HashMap` counter before writing to a socket. Which piece belongs in `spawn_blocking`, and how should you lock the `HashMap`?
