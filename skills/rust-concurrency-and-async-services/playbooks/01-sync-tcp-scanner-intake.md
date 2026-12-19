# Playbook 1: Synchronous TCP Scanner Intake (`parcels-server`)

## User Job

Stand up and operate a multi-threaded synchronous TCP scanner intake pipeline for tens of LAN scanners using `TcpListener`, `mpsc` log-writer channels, `Arc<RwLock<...>>` / `Arc<Mutex<...>>`, `AtomicU64`, `OnceLock`/`LazyLock`, and a global lock order.

## When to Use This Playbook

- You are serving **tens of active scanners** (e.g., 10 depot scanners) on a trusted network and want simple, synchronous code without async coloring or a Tokio runtime dependency (`su-74-09`, `su-78-05`).
- Do **not** use thread-per-connection for thousands of mostly idle connections; switch to [Playbook 2](02-tokio-scanner-timeouts-and-concurrency.md) (`su-74-09`).

---

## Step-by-Step Operational Workflow

### 1. Initialize Global Configuration & Shared State
- Load read-only startup settings (listen address, `log_path`) once at startup via `OnceLock::set` (Rust 1.70+) or lazily via `LazyLock::new` (Rust 1.80+) (`su-74-07`, `su-74-08`).
- Track total scans lock-free with `static SCANS: AtomicU64 = AtomicU64::new(0);` updated via `SCANS.fetch_add(1, Ordering::Relaxed)` (or `Ordering::SeqCst` when unsure) (`su-73-07`, `su-73-09`).
- Wrap the shared parcel status `HashMap<TrackingCode, Status>` in `Arc<RwLock<HashMap<...>>>` (for read-heavy clerk lookups) or `Arc<Mutex<HashMap<...>>>` (when reads are very brief or balanced) (`sh11-su-049`, `su-73-04`, `su-73-06`).

### 2. Start the Dedicated `mpsc` File-Writer Thread
- Create `(tx, rx) = mpsc::channel()` (or `mpsc::sync_channel(bound)` to apply backpressure against fast producers) (`sh11-su-036`, `sh11-su-042`).
- Spawn one writer thread owning `rx` and `BufWriter::new(File::create("scans.log")?)`, iterating `for scan in rx`, writing `writeln!(out, "{}", scan.line())?`, and calling `out.flush()` on exit (`sh11-su-039`).
- **Critical**: Drop the original `tx` in `main` immediately after cloning `tx` for producers, or `for scan in rx` will hang forever (`sh11-su-040`).

### 3. Bind `TcpListener` on `0.0.0.0:7878` & Spawn Per-Connection Handlers
- Bind `TcpListener::bind("0.0.0.0:7878")?` so Wi-Fi/LAN scanners can connect across all IPv4 interfaces rather than only `127.0.0.1` (`su-74-02`, `su-74-03`).
- For each accepted `TcpStream` from `listener.incoming()`, call `thread::spawn(move || handle(stream))` (`su-74-04`).
- Inside `handle`, wrap `stream` in `BufReader::new(stream)` and loop over `reader.lines()`:
  - Parse with `parse_scan(&line)`; on `Ok(scan)`, convert with `scan.to_owned()` and record; on `Err(e)`, log with `eprintln!` and continue so one malformed line never crashes the server (`su-74-05`).
  - Handle channel shutdown cleanly: `if tx.send(scan).is_err() { break; }` (`sh11-su-041`).

### 4. Enforce Lock Hygiene & Global Lock Ordering
- Never hold a `MutexGuard` or `RwLock` guard across disk/network I/O—drop the guard at the end of a tight `{ ... }` block before logging (`su-054`).
- If any thread acquires multiple locks (e.g., `board` and `correction_log`), enforce **one global lock acquisition order** across the entire codebase (`su-73-16`).

---

## Expected State

- `cargo check` and `cargo run` succeed without `E0373` (missing `move`) or `E0277` (`Rc` not `Send`).
- `scans.log` records clean, non-interleaved lines (e.g., `09:13:57 SC-07 CXB-60942-CH Arrived`) (`sh11-su-035`).
- `SCANS.load(...)` equals the exact count of processed scans (`fetch_add`, zero lost increments) (`su-73-12`).
- Disconnecting a scanner closes its `TcpStream` cleanly without crashing other connections (`su-74-05`).

## Validation

- Connect from a non-localhost client on the LAN to verify `0.0.0.0:7878` reachability (`su-74-03`).
- Send one malformed line followed by a valid scan line; verify `eprintln!` warns on the bad line while the valid scan still updates the status board and `scans.log` (`su-74-05`).
- If using `RwLock`, benchmark under representative read/write traffic against `Mutex` to confirm `RwLock` actually improves throughput (`su-73-06`).

## Recovery & Explicit Security Boundaries

- **Writer hangs on shutdown**: Verify the original `tx` in `main` was dropped via `drop(tx)` (`sh11-su-040`).
- **Silent freeze (`0 rows` exported / stalled threads)**: Check for same-thread Mutex re-locking (`su-055`) or inverted multi-lock acquisition order (`su-73-14`, `su-73-16`).
- **Poisoned lock (`Err(PoisonError)`)**: Either propagate the panic via `.unwrap()` or recover with `err.into_inner()` only if the invariant of the protected data is verified intact (`sh11-su-052`).
- **Unbounded memory / missing auth**: The basic `BufReader::lines()` handler has **no TLS, no authentication, no max line length, and no read timeout** (`su-74-06`). Restrict to a trusted network or add those controls before untrusted exposure.
