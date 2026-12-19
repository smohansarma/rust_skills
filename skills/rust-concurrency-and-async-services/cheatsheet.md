# Async & Tokio Worker-Thread Cheat Sheet

## User Job

Keep the essential `Future`, Tokio runtime, and worker-thread sharing rules on one page as you transition from `tokio::spawn` / `join!` / `select!` / `timeout` into async safety hazards (`su-78-10`).

---

## 1. Async Execution & Runtime Rules (`su-77-01`..`su-77-10`)

- **Why async scales**: Dedicated threads waste ~2 MB stacks waiting for I/O (`su-77-01`); async tasks yield when `Pending` and park ~1 KB of state (`su-77-02`).
- **Lazy `Future`s**: Every `async fn` returns `impl Future<Output = T>` and does nothing until `.await`ed or polled—forgetting `.await` triggers an unused-`Future` warning (`su-77-04`, `su-77-05`).
- **Compiler & executor**: `.await` suspends a compiler-generated `enum` state machine; an external executor (`tokio`, `smol`, `embassy`) calls `poll()` and waits on `Waker` notifications (`su-77-06`..`su-77-09`).
- **Sync helpers & CPU boundary**: Keep pure CPU helpers like `parse_scan(&line)` synchronous (`su-77-03`). Async never speeds up CPU calculation (40 ms stays 40 ms and stalls the worker) (`su-77-10`).

---

## 2. Tokio Runtime & Composition (`su-78-01`..`su-78-10`)

| Primitive | Purpose | Critical Rule / Bound |
| :--- | :--- | :--- |
| `#[tokio::main]` | Boots Tokio executor at entry | Fixes `error[E0752]: main function is not allowed to be async` (`su-78-02`) |
| `tokio::spawn(fut)` | Runs task across worker threads | Requires owned `'static` data + `Send` future (`su-78-03`, `su-78-06`) |
| `tokio::join!(a, b)` | Concurrent I/O on one task | Waits for all branches and returns tuple of results (`su-78-07`) |
| `tokio::select! { ... }` | Races futures, first wins | Drops losing futures—verify cancel-safety (`su-78-08`) |
| `tokio::time::timeout(d, f)` | Enforces deadline on `f` | Concise `select!` + `sleep`; returns `Err(_elapsed)` on timeout (`su-78-09`) |

### Transition: Sharing Worker Threads Safely (`su-78-10`)

Because Tokio multiplexes thousands of async tasks onto a handful of shared worker threads (`su-78-03`, `su-78-10`), three mistakes look like valid Rust on the page yet break correctness or liveness:
1. Blocking a worker thread with `std::fs` or `std::thread::sleep` (`chapters/08-async-pitfalls-blocking-and-locks.md`).
2. Holding `!Send` `std::sync` lock guards across `.await` (`chapters/08-async-pitfalls-blocking-and-locks.md`).
3. Dropping non-cancel-safe multi-step futures inside `select!` or `timeout` (`chapters/09-future-cancellation-joinset-and-pin.md`).
