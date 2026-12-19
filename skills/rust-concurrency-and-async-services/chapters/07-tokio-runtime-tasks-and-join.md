# Chapter 7: Tokio Runtime, `tokio::spawn`, and `tokio::join!`

## User Job

Convert `parcels-server` from synchronous thread-per-connection TCP intake to Tokio async tasks, satisfy `tokio::spawn`'s `'static` and `Send` bounds, and run concurrent startup I/O with `tokio::join!`.

## Learning Objectives

- Boot Tokio with `#[tokio::main]` and explain why `async fn main` alone fails with `E0752`.
- Migrate `TcpListener` and `BufReader::lines()` to Tokio async tasks with `tokio::spawn` while keeping `parse_scan` synchronous.
- Satisfy `tokio::spawn`'s `'static` ownership and `Send` bounds and weigh async's complexity trade-offs (virality, runtime dependency, longer errors).
- Compose concurrent startup futures on one task with `tokio::join!`.

---

## 1. Adding Tokio & Booting with `#[tokio::main]` (`E0752`)

Tokio is the predominant async runtime for Rust servers; add it to `parcels-server` with `cargo add tokio --features full` (or enabling the `full` feature) to bring in async networking, timers, file I/O, and runtime support (`su-78-01`).

Writing `async fn main()` directly fails `cargo check` with **`error[E0752]: main function is not allowed to be async`** because no executor exists at program entry to poll `main` (`su-78-02`).

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    // Macro expands to a normal `fn main()` that boots the Tokio runtime
    // and drives this async body to completion.
    Ok(())
}
```

---

## 2. Async TCP Intake & `tokio::spawn` Bounds

Replacing Module 10's synchronous TCP loop (`su-74-04`, `su-74-05`) with Tokio (`su-78-03`, `su-78-04`):

```rust
use std::sync::Arc;
use tokio::io::{AsyncBufReadExt, BufReader};
use tokio::net::{TcpListener, TcpStream};

let listener = TcpListener::bind("0.0.0.0:7878").await?;
loop {
    let (socket, _) = listener.accept().await?;
    let board = Arc::clone(&board);
    tokio::spawn(handle_scanner(socket, board));
}

async fn handle_scanner(socket: TcpStream, board: Arc<Board>) {
    let mut lines = BufReader::new(socket).lines();
    while let Ok(Some(line)) = lines.next_line().await {
        let scan = parse_scan(&line); // pure CPU stays synchronous!
        // ...
    }
}
```

- **Lightweight tasks**: `tokio::spawn` creates a runtime-managed task far lighter than an OS thread; Tokio multiplexes thousands of tasks across a handful of worker threads (defaulting to one per CPU core) (`su-78-03`).
- **Sync helpers stay sync**: `parse_scan(&line)` never waits on I/O, so it remains a synchronous function (`su-78-04`).
- **Two `tokio::spawn` bounds (`'static` + `Send`)** (`su-78-06`):
  1. **Owned (`'static`)**: A spawned task may outlive the spawning scope, so it cannot borrow local variables from `main` (move `socket` by value and `Arc::clone(&board)`).
  2. **`Send`**: Tokio's multi-threaded work-stealing runtime may resume a paused task on a **different** worker thread after `.await`, so the future must implement `Send`.

### Trade-Off: When Async Is Not Worth It

Async introduces **function-coloring virality** (any caller awaiting an `async fn` must itself be `async`: `main -> run_intake -> handle_scanner`), a runtime crate dependency, and longer compiler error messages (`su-78-05`). For a few dozen scanners, Module 10's synchronous thread-per-connection server is simpler and sufficient—adopt Tokio when you need thousands of mostly idle connections (`su-78-05`).

---

## 3. Concurrent Startup with `tokio::join!`

`tokio::join!` drives multiple independent futures **concurrently on the same task** and returns a tuple of all results once every future completes (`su-78-07`):

```rust
let (parcels, scans) = tokio::join!(load_parcels(), load_scans());
```

At startup, `parcels.json` and `scans.log` load concurrently so one can make progress while the other waits on disk I/O (`su-78-07`).

*(Before introducing `tokio::select!` and `tokio::time::timeout`, Chapter 8 covers worker-thread blocking and `!Send` lock guards, and Chapter 9 pairs `select!`/`timeout` directly with cancellation safety.)*

---

## Retrieval & Transfer Prompts

1. **Retrieval**: Why does `tokio::spawn` require both `'static` (no local borrows) and `Send` on the spawned future?
2. **Transfer**: At server startup you need to read `routes.json`, `depots.json`, and `parcels.json` before binding HTTP. Which Tokio macro runs all three reads concurrently on one task without spawning three separate tasks, and why does that avoid `'static` ownership constraints?
