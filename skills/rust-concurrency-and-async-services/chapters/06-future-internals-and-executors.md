# Chapter 6: Lazy `Future`s, State Machines, Executors, and CPU Limits

## User Job

Explain why `async fn` returns a lazy `impl Future` (and why forgetting `.await` does nothing), trace how `.await` suspends and resumes via compiler-generated enum state machines, `poll()`, and `Waker`s, and evaluate why `std` omits a runtime and why async never speeds up CPU math.

## Learning Objectives

- Explain why calling an `async fn` returns a lazy `impl Future<Output = T>` and why forgetting `.await` triggers an unused-`Future` warning.
- Explain what happens at `.await` when an inner `Future` returns `Ready` versus `Pending`.
- Describe how the Rust compiler compiles an `async fn` into an `enum` state machine storing only variables live across `.await` points.
- Trace the `Executor` (`poll()`) and `Waker` feedback loop that avoids busy-spinning on `Pending` tasks.
- Explain why `std` includes `Future`, `async`, and `.await` without a built-in runtime.
- Recognize why async improves I/O waiting concurrency, **never** CPU-bound calculation speed.

---

## 1. Futures Are Lazy (`impl Future`) & the Missing-`.await` Pitfall

Calling an `async fn` **does not run its body** (`su-77-04`). Under the hood, an `async fn` returns an unexecuted `Future` value:

```rust
async fn read_scan(r: &mut Reader) -> Option<String> { /* ... */ }

// Desugars conceptually to:
fn read_scan(r: &mut Reader) -> impl Future<Output = Option<String>>
```

- A `Future` is a **lazy** representation of work that has not started yet (`su-77-04`).
- **Forgetting `.await` pitfall**: Calling `read_scan(&mut reader);` without `.await` creates the `Future` and immediately drops it—the read **never happens** (`su-77-05`).
- Rust catches this mistake with an unused-`Future` compiler warning noting that futures do nothing unless you `.await` or poll them (`su-77-05`).

---

## 2. What `.await` Actually Does

Remember that calling an `async fn` returns a lazy `impl Future` that does not execute until awaited or polled (`su-77-04`). When execution reaches `.await` (`su-77-06`):

1. `.await` polls the inner future for its result.
2. If the inner future is **`Ready(value)`**, the async function unwraps `value` and continues immediately.
3. If the inner future is **`Pending`**, the **entire async function pauses** at that `.await` point and **yields its worker thread** back to the runtime so other ready tasks can run (`su-77-06`).

---

## 3. Compiler-Generated `enum` State Machines

How can a Rust function pause halfway through, give up its thread stack, and later resume right after `.await`?

The Rust compiler transforms each `async fn` into a **state machine `enum`** (`su-77-07`):
- Each state represents a phase between suspension points (e.g., `Start`, `Waiting`, `Done`—one variant per `.await` point).
- Each variant stores **only the local variables still needed after that suspension point**, which is why parked async tasks consume ~1 KB instead of a 2 MB thread stack (`su-77-02`, `su-77-07`).

---

## 4. Executors, `poll()`, and `Waker`

A state-machine `Future` cannot advance itself—it needs an **async runtime (executor)** (`su-77-08`):

1. **Poll**: The executor calls `poll()` on a ready `Future` to advance its state machine.
2. **Reply**:
   - `Poll::Ready(output)` -> the future finished and produced its value.
   - `Poll::Pending` -> the future is still waiting (e.g., waiting for TCP bytes); the executor sets it aside and polls other tasks (`su-77-08`).
3. **Wake**: Each `Pending` future holds a **`Waker`** handle passed in during `poll()`. When the OS signals that I/O is ready (or a timer fires), the `Waker` notifies the executor to **reschedule** the task so `poll()` is called again (`su-77-08`).

---

## 5. Why `std` Has No Built-In Runtime

Rust's standard library (`std`) includes the `Future` trait and the `async`/`.await` keywords, **deliberately leaving runtime execution to external crates** (`su-77-09`):

- **Servers**: `tokio` (rich multi-threaded work-stealing runtime, async net/fs/timers).
- **Lightweight / general**: `smol`.
- **Embedded (`no_std`, OS-less)**: `embassy` (`su-77-09`).

Keeping the executor out of `std` lets each Rust project choose a runtime tuned to its hardware and workload without baking server-specific assumptions into the language (`su-77-09`).

---

## 6. Counterpoint: Async Does Not Speed Up CPU Computation

A common misconception is that making a function `async` makes it run faster (`su-77-10`). In reality:

- Running CPU-bound calculation inside an async `Future` takes the **exact same wall-clock time** as running it on a thread (e.g., **40 ms vs. 40 ms**) (`su-77-10`).
- Worse, a busy-calculating future never yields at an `.await`, so it **monopolizes its worker thread** without hitting an `.await` and stalls other async tasks queued on that executor (`su-77-10`).
- **Rule**: Async only helps when most elapsed time is spent **waiting** (such as network or disk I/O), not computing (`su-77-10`).

---

## Retrieval & Transfer Prompts

1. **Retrieval**: Why does an async task only retain variables still needed after an `.await` point, and how does the executor avoid busy-polling a `Pending` future in a tight loop?
2. **Transfer**: A colleague proposes rewriting a 40 ms image-resizing function as `async fn resize_image(...)` to make the server faster, or moving a parcel-validation protocol onto a `no_std` scanner microcontroller. Explain both outcomes using executor and CPU-vs-I/O rules.
