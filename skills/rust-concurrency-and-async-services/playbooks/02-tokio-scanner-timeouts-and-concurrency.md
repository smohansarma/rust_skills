# Playbook 2: Tokio Async Scanner Intake, Timeouts & Concurrency Safety

## User Job

Migrate `parcels-server` scanner intake to Tokio so thousands of mostly idle connections multiplex onto a few worker threads without stalling workers, hitting `!Send` lock-guard errors, or corrupting two-step state on timeout cancellation.

## When to Use This Playbook

- The server must hold **thousands of mostly idle connections** where 2 MB OS thread stacks and context switching fail (`su-74-09`, `su-78-05`).

---

## Step-by-Step Operational Workflow

### 1. Boot Tokio & Convert Startup I/O
- Add `tokio` with the `full` feature via `cargo add tokio --features full` (`su-78-01`).
- Annotate `#[tokio::main] async fn main()` so Tokio boots a runtime (avoiding `E0752`) (`su-78-02`).
- Load independent startup files concurrently on one task with `let (parcels, scans) = tokio::join!(load_parcels(), load_scans());` (`su-78-07`).

### 2. Run Async Accept Loop & Spawned Scanner Tasks
- Bind `tokio::net::TcpListener::bind("0.0.0.0:7878").await?` (`su-78-03`).
- In the accept loop, `let (socket, _) = listener.accept().await?;`, clone `Arc::clone(&board)`, and call `tokio::spawn(handle_scanner(socket, board))`—moving owned state so the future satisfies `'static + Send` (`su-78-03`, `su-78-06`).
- Inside `handle_scanner`, wrap `socket` with `tokio::io::BufReader` + `AsyncBufReadExt` and read via `lines.next_line().await`, keeping pure CPU parsing (`parse_scan(&line)`) synchronous (`su-78-04`, `su-77-03`).

### 3. Eliminate Worker-Thread Blocking & `!Send` Guard Crossings
- Never call `std::fs::File`, `std::thread::sleep`, or long CPU loops directly inside an async task (`su-02`).
  - Use `tokio::fs::File` + `AsyncWriteExt::write_all(...).await?` and `tokio::time::sleep(...)`, **or**
  - Offload synchronous/CPU work via `tokio::task::spawn_blocking(|| ...).await` (`su-03`).
- For shared locks:
  - Prefer `std::sync::Mutex` / `RwLock` inside a tight `{ ... }` block whose guard drops **before** any `.await` (`su-06`, `su-07`).
  - Use `tokio::sync::Mutex` / `RwLock` only when a guard must remain held across an `.await` (`su-07`).

### 4. Apply Cancel-Safe 60s Silence Timeouts
- Use `tokio::time::timeout(Duration::from_secs(60), lines.next_line()).await` (concise equivalent of `select!` + `sleep`) to close idle sockets after 60s (`su-78-08`, `su-78-09`).
- **Keep multi-step state updates outside `timeout`**: `lines.next_line()` is cancel-safe, whereas timing out `log_scan` + `board.write().await.update(...)` risks partial writes if canceled mid-way (`su-09`, `su-10`, `su-11`).
- If dispatching save work into background sub-tasks, store them in a `tokio::task::JoinSet` and drain with `while let Some(res) = tasks.join_next().await { res??; }` instead of dropping `JoinHandle`s (`su-10`).

---

## Expected State

- `cargo check` passes with zero unused-`Future` warnings and zero `'future cannot be sent between threads safely'` errors (`su-77-05`, `su-04`).
- Idle scanner sockets disconnect cleanly after 60 seconds without losing buffered partial data or tearing `scans.log` vs. board state (`su-78-09`, `su-10`, `su-11`).
- Thousands of idle scanner connections consume ~1 KB per parked task rather than 2 MB stacks (`su-77-02`).

## Validation

- Confirm `#[tokio::main]` boots cleanly and `load_parcels()` + `load_scans()` complete via `tokio::join!` (`su-78-02`, `su-78-07`).
- Open an idle TCP connection and hold it silent for 60s; confirm the handler logs/breaks and closes the socket (`su-78-08`, `su-78-09`).
- Audit every `.await` inside `tokio::spawn` tasks to confirm no `std::sync` guard is live across `.await` and no `std::fs` / `std::thread::sleep` runs inline (`su-02`, `su-04`).

## Recovery

- **`error[E0752]: main function is not allowed to be async`**: Add `#[tokio::main]` above `async fn main` (`su-78-02`).
- **`future cannot be sent between threads safely`**: Scope `std::sync` guards inside `{ ... }` before `.await`, or switch to `tokio::sync::RwLock`/`Mutex` if the guard must span `.await` (`su-04`, `su-06`, `su-07`).
- **`error[E0277]: PhantomPinned cannot be unpinned` in `select!`**: Pin a re-polled future with `tokio::pin!(fut);` before passing `&mut fut` into `select!` (`su-12`).
- **Silent worker stalls under disk load**: Move `std::fs` calls to `tokio::fs` or `tokio::task::spawn_blocking` (`su-02`, `su-03`).
