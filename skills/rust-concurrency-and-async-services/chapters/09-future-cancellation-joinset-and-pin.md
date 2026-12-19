# Chapter 9: `tokio::select!`, `timeout`, Future Cancellation, `JoinSet`, and `Pin`

## User Job

Race futures with `tokio::select!`, enforce socket deadlines with `tokio::time::timeout`, prevent silent half-completed state bugs when dropped futures cancel, track spawned sub-tasks with `JoinSet`, and understand what `Pin` guarantees for paused self-referential futures.

## Learning Objectives

- Race concurrent futures with `tokio::select!` and enforce deadlines concisely with `tokio::time::timeout`.
- Trace what happens when a losing `select!` future or timed-out future is dropped at an `.await` point.
- Prevent torn state between `scans.log` and the parcel status board by keeping multi-step updates outside cancelable timeouts.
- Explain what **cancel-safe** means (using `lines.next_line()` as a verified example) and track spawned tasks cleanly with `JoinSet`.
- Explain why `Pin` exists for self-referential paused futures (`E0277: PhantomPinned cannot be unpinned`) and when `pin!` is needed.

---

## 1. Racing Futures with `tokio::select!` and `tokio::time::timeout`

To close idle scanner connections after 60 seconds of silence (addressing part of Module 10's missing read-timeout gap, `su-74-06`):

- **`tokio::select!`**: Races multiple futures, executes the first branch to finish, and **drops** the losing futures (`su-78-08`):
  ```rust
  tokio::select! {
      line = lines.next_line() => { /* handle line */ }
      _ = tokio::time::sleep(Duration::from_secs(60)) => {
          eprintln!("scanner went quiet");
          break;
      }
  }
  ```
- **`tokio::time::timeout`**: Replaces manual `select!` + `sleep` with `timeout(duration, future).await`, returning `Ok(result)` (e.g., `Ok(Ok(Some(line)))`) or `Err(_elapsed)` (`su-78-09`).

---

## 2. Mistake 3: Dropped Futures Cancel Silently at `.await`

Dropping a `Future`—for instance, when it loses a `tokio::select!` race (`su-78-08`) or when `tokio::time::timeout` expires (`su-78-09`)—**cancels** it right at the `.await` where it was paused (`su-08`):

- Step 1 runs, the future suspends at `.await`, and once dropped, **all code after that `.await` never executes** (`su-08`).
- **No error is reported** by the canceled future itself (`su-08`).

### How Timeouts Tear Two-Step State

Suppose you wrap both writing to `scans.log` and updating the parcel status board inside a single `timeout(...)`:

- If the timeout expires **after** writing to `scans.log` and **before** updating the board, `scans.log` records the scan while a customer querying the API still sees the **stale parcel status** (`su-09`).

---

## 3. Keeping Multi-Step Updates Outside Timeouts & Cancel-Safety

Only wrap operations that are **cancel-safe** inside `timeout` or `select!`, and keep multi-step state updates outside (`su-10`):

```rust
let next = tokio::time::timeout(SIXTY, lines.next_line());
let Some(line) = next.await?? else { break };

// Outside the cancelable timeout:
log_scan(&line).await?;
board.write().await.update(&scan);
```

- **Cancel-safe**: A method is cancel-safe when dropping its future mid-way loses nothing (`su-11`). Tokio's documentation marks cancel-safety per method; `BufReader::lines().next_line()` **is cancel-safe**, so timing out a silent scanner socket never drops partial buffered bytes (`su-11`).
- **Tracking spawned work with `JoinSet`**: If you offload saving to spawned tasks instead of awaiting inline, track their handles in a `tokio::task::JoinSet` rather than dropping `JoinHandle`s (`su-10`):
  ```rust
  tasks.spawn(save(line, scan, board.clone()));
  // Later / on drain:
  while let Some(res) = tasks.join_next().await {
      res??;
  }
  ```
  *(Caveat: two separate steps—disk log + in-memory board—can still disagree if the process crashes between them (`su-10`).)*

---

## 4. `Pin` and Self-Referential Futures (`E0277`)

Remember from Chapter 6 that the compiler turns an `async fn` into an `enum` state machine (`su-77-07`). Sometimes a paused state stores an internal pointer to another field **inside the same future struct** (for example, `ptr` at `0x70` pointing to `state` at `0x50`) (`su-12`).

If that future moved in memory while paused, the internal pointer would dangle. **`Pin`** is a wrapper promising a value will **not move in memory** so self-referential paused futures stay valid when polled (`su-12`).

- **When you hit it directly**: Re-polling an existing future across loop iterations in `tokio::select!`:
  ```rust
  let sleep = tokio::time::sleep(SIXTY);
  tokio::select! {
      _ = &mut sleep => {} // error[E0277]: PhantomPinned cannot be unpinned
  }
  ```
  Compiler help suggests **`consider using the pin! macro`** (`tokio::pin!(sleep);`) (`su-12`).
- In normal `async fn`, `.await`, and `Axum` handlers, Tokio and Axum handle pinning for you automatically (`su-12`).

---

## Retrieval & Transfer Prompts

1. **Retrieval**: Why is wrapping `lines.next_line()` in a 60-second `timeout` safe, whereas wrapping `log_scan(&line)` followed by `board.write().await.update(&scan)` in a `timeout` can leave `scans.log` and the status board inconsistent?
2. **Transfer**: You write a loop using `tokio::select!` that races a single shared `sleep(Duration::from_secs(30))` timer across multiple incoming messages without resetting the timer. Why does `&mut sleep` trigger `PhantomPinned cannot be unpinned`, and what macro resolves it?
