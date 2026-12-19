# Chapter 4: Synchronous TCP Server (`parcels-server`) & the Scaling Wall

## User Job

Build the multi-threaded synchronous TCP intake server in `parcels-server` using `std::net::TcpListener`, `BufReader::lines()`, and `OnceLock`/`LazyLock`, and diagnose both its security/hardening gaps and why thread-per-connection hits a scaling wall at thousands of idle connections.

## Learning Objectives

- Bind `TcpListener` to `0.0.0.0:7878` vs. `127.0.0.1:7878` and explain why LAN/Wi-Fi scanners fail on localhost-bound servers.
- Implement a thread-per-connection `BufReader::lines()` loop that parses scans, logs malformed lines with `eprintln!`, and closes cleanly on disconnect.
- Initialize read-only runtime configuration once across threads using `OnceLock` (Rust 1.70) and `LazyLock` (Rust 1.80).
- Identify missing production hardening (TLS, authentication, line-length limits, read timeouts) and explain why ~2 MB thread stacks, OS limits, and context switching fail at thousands of mostly idle connections.

---

## 1. Connecting Handheld Scanners Over TCP (`parcels-server`)

With the parcel status board, atomic counter, and log writer in place (`su-73-17`), handheld Wi-Fi scanners across the CXB depot need to send scans over the network to the `parcels-server` workspace crate (stubbed with `todo!` in Module 7) (`su-74-01`).

- **Why TCP**: Transmission Control Protocol (TCP) delivers bytes in order and retransmits lost packets, matching a one-scan-per-line intake protocol (`su-74-01`).
- **Port & `TcpListener::bind`**: A port identifies a specific program on a host machine. `std::net::TcpListener::bind("0.0.0.0:7878")?` opens a listener on port `7878` (`su-74-02`).

### `0.0.0.0` vs. `127.0.0.1`

| Bind Address | Reachability | When to Use |
| :--- | :--- | :--- |
| `0.0.0.0:7878` | Accepts connections on **all IPv4 interfaces** (e.g., Wi-Fi scanners reaching `192.168.1.20`) | Networked depot devices / LAN clients (`su-74-03`) |
| `127.0.0.1:7878` | Accepts **localhost-only** connections from the same machine | Local testing only—binding `127.0.0.1` is a common reason a server works on a developer laptop yet fails from external scanners (`su-74-03`) |

---

## 2. Thread-Per-Connection TCP Handler

`listener.incoming()` yields `io::Result<TcpStream>`—a bidirectional byte stream per client (`su-74-04`). Spawning a thread per accepted stream prevents one slow scanner from stalling other scanners:

```rust
use std::io::{BufRead, BufReader};
use std::net::{TcpListener, TcpStream};
use std::thread;

let listener = TcpListener::bind("0.0.0.0:7878")?;
for stream in listener.incoming() {
    let stream = stream?;
    thread::spawn(move || handle(stream));
}

fn handle(stream: TcpStream) {
    let reader = BufReader::new(stream);
    for line in reader.lines() {
        let Ok(line) = line else { break };
        match parse_scan(&line) {
            Ok(scan) => record(scan.to_owned()),
            Err(e) => eprintln!("bad scan line: {e}"),
        }
    }
} // dropping `stream` (owned inside `reader`) closes the TCP connection
```

Key handler mechanics (`su-74-05`):
- Wrap `TcpStream` in `BufReader::new(stream)` and iterate `reader.lines()`.
- Validate each line with `parse_scan(&line)` (built on `TrackingCode::parse` from Module 8).
- Convert `Ok(scan)` with `scan.to_owned()` so owned data passes to `record(...)`.
- On `Err(e)`, log a warning with `eprintln!` and **continue** so one bad scanner line cannot crash the server.
- When the client disconnects, `lines()` ends and dropping `stream` closes the TCP connection.

### Missing Hardening in the Basic TCP Handler

The basic handler trusts every incoming line and leaves four production gaps (`su-74-06`):
1. **No TLS or authentication**: anyone on the network can connect and inject lines.
2. **Unbounded line memory**: `BufReader::lines()` reads until newline, so a single endless line without `\n` can exhaust server memory.
3. **No read timeouts**: an idle or stalled socket can hold its thread open indefinitely (partially addressed in Module 11 via a 60-second read timeout).
4. **No trusted-network boundary**: production deployment with real scanners requires either a trusted network or TLS + authentication, a maximum line-size limit, and read timeouts (`su-74-06`).

---

## 3. One-Time Global Initialization (`OnceLock` & `LazyLock`)

Read-only startup configuration—such as the server listen address and `log_path`—is unknown at compile time, so a plain `static` cannot construct it directly (`su-74-07`).

### `std::sync::OnceLock` (Rust 1.70+)

```rust
use std::sync::OnceLock;

static SETTINGS: OnceLock<Settings> = OnceLock::new();

fn main() {
    SETTINGS.set(Settings::load()).unwrap();
    // Worker threads later read SETTINGS.get().unwrap()
}
```

- `OnceLock::new()` starts empty and is populated once at runtime via `.set(...)`.
- Concurrent `.set()` calls synchronize so one wins and others wait; workers read via `.get().unwrap()` (`su-74-07`).

### `std::sync::LazyLock` (Rust 1.80+)

- `LazyLock` extends `OnceLock` by holding an initialization closure and running it automatically the first time any thread reads the static (`su-74-08`).
- Choose `OnceLock` when `main` explicitly loads startup settings; choose `LazyLock` when self-contained lazy initialization on first access fits best.

---

## 4. Why Thread-Per-Connection Fails at Scale

Ten threads for ten depot scanners is trivial (`su-74-09`). However, serving **thousands of mostly idle web tracking connections** with one OS thread per connection hits three physical and OS walls (`su-74-09`):

1. **~2 MB default stack per thread**: each thread reserves roughly 2 MB of stack memory even while idle.
2. **OS thread limits**: the operating system tracks every thread and caps process thread counts.
3. **Context-switching overhead**: switching the CPU across thousands of threads burns real CPU time.

The cost comes from **waiting**, not from active CPU work—motivating Module 11's shift to async Rust (`su-74-09`, `su-75-05`). And across both synchronous and async Rust, remember the core boundary: Rust eliminates **data races** at compile time, whereas **race conditions** (event ordering) and **deadlocks** remain the developer's responsibility (`su-75-04`).

---

## Retrieval & Transfer Prompts

1. **Retrieval**: Why does binding `127.0.0.1:7878` break Wi-Fi scanners while working locally, and what specific memory risk does `BufReader::lines()` introduce against untrusted clients?
2. **Transfer**: Your telemetry collector currently handles 15 persistent sensor devices on a trusted LAN with `thread::spawn` per socket. Should you rewrite it in Tokio immediately, or keep thread-per-connection while adding read timeouts and line-length bounds? Explain your trade-off.
