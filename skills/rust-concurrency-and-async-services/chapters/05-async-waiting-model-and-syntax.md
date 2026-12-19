# Chapter 5: The Async Waiting Model, `async fn`, and `.await`

## User Job

Understand how async Rust multiplexes thousands of mostly idle I/O tasks onto a small pool of OS threads and write `async fn` and `.await` while keeping pure CPU helpers synchronous.

## Learning Objectives

- Contrast thread-per-connection (~2 MB stack per waiting thread) against async tasks (~1 KB parked state multiplexed on a few worker threads).
- Write `async fn` functions and `.await` expressions for I/O while keeping pure computation synchronous.

---

## 1. Why Waiting Wastes OS Threads

Consider a single handheld scanner over a 60-second window (`su-77-01`):
- Reading a scan line, parsing it, and updating the status board take thin **millisecond bursts**.
- For almost the entire 60 seconds, the dedicated OS thread sits **idle waiting** for the next line.

Module 11 handles many waiting jobs on a few threads via lazy `Future`s driven by an async runtime (`su-76-01`, `su-77-02`):

![Threads vs async waiting](../assets/threads-vs-async-waiting.png)

- **Thread-per-connection**: 6 scanners occupy 6 threads, each holding a **2 MB stack** while blocked.
- **Async tasks**: waiting jobs (e.g., scanners 1, 3, 4, 5, 7) yield their thread whenever they must wait, parking only the memory needed to remember where they stopped (**~1 KB** per waiting job) while 2 worker threads keep running ready jobs (scanners 2 and 6) (`su-77-02`).

---

## 2. `async fn` and `.await` Syntax

Rust writes asynchronous code with `async fn` and `.await`, while pure CPU helpers stay ordinary synchronous functions (`su-77-03`):

```rust
async fn handle_scanner(stream: TcpStream) {
    let mut reader = BufReader::new(stream);
    while let Some(line) = read_scan(&mut reader).await {
        let scan = parse_scan(&line); // stays synchronous: pure CPU, never waits
        record(scan);
    }
}
```

- Marking `handle_scanner` as `async fn` lets it pause at `read_scan(&mut reader).await` when waiting on network bytes (`su-77-03`).
- `parse_scan(&line)` performs no I/O wait, so it stays a normal synchronous `fn` (`su-77-03`).

---

## Retrieval & Transfer Prompts

1. **Retrieval**: Why does a synchronous scanner thread waste most of a 60-second window, and how much state does a parked async task retain?
2. **Transfer**: Explain how parked async tasks (~1 KB) avoid the ~2 MB stack cost of OS threads when thousands of depot connections wait on network bytes, and why `parse_scan(&line)` stays synchronous inside `handle_scanner`.
