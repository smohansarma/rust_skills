# Chapter 2: OS Threads, `Send`/`Sync`, `mpsc` Channels, and `std::thread::scope`

## User Job

Spawn OS threads safely in Rust, understand the `Send` and `Sync` rules that prevent data races at compile time, coordinate log writing without sharing mutable state via `mpsc` channels, and borrow local slices across worker threads without cloning via `std::thread::scope`.

## Learning Objectives

- Spawn and join threads with `std::thread::spawn` and explain why `move` closures are required (`E0373`).
- Distinguish compile-time data-race prevention (`Send`/`Sync`, `E0277`) from logical race conditions and deadlocks.
- Design a "share-nothing" writer pipeline using `std::sync::mpsc::channel` (and bounded `sync_channel`), owned message structs, and explicit `drop(tx)`.
- Parallelize read-only slice work with zero clones using `std::thread::scope` and benchmark before assuming threads pay off.

---

## 1. Spawning Threads & Ownership Transfer (`E0373`)

Continuing directly from Module 9's preview that depot scanners will run concurrently and need safe cross-thread data sharing (`m9-s5-u04`), handheld scanners across the CXB depot read tracking codes concurrently; threads prevent one waiting scanner from blocking all others (`sh11-su-025`). A **thread** is one line of execution inside a program: every program starts with a `main` thread and can spawn OS-scheduled threads that run concurrently or in parallel on multi-core CPUs (`sh11-su-026`).

```rust
let mut handles = Vec::new();
for scanner_id in [1, 2, 3] {
    let handle = std::thread::spawn(move || {
        println!("scanner {scanner_id} ready");
    });
    handles.push(handle);
}
for handle in handles {
    handle.join().unwrap();
}
```

- `std::thread::spawn` starts a closure on a new OS thread and returns a `JoinHandle<T>` (`sh11-su-027`).
- Calling `.join()` waits for the thread to finish and returns a `Result` (`Err` if the thread panicked), preventing `main` from exiting before worker threads complete (`sh11-su-027`).
- **Non-determinism warning**: The OS scheduler chooses which thread runs when (Run 1 may print `scanner 2, 1, 3 ready`; Run 2 `scanner 1, 3, 2 ready`). Never rely on thread ordering without explicit coordination (`sh11-su-028`).
- **Why `move` is required (`E0373`)**: Omitting `move` triggers `error[E0373]: closure may outlive the current function, but it borrows 'scanner_id'`. Adding `move` transfers ownership into the spawned thread so it cannot outlive stack locals (`sh11-su-029`).

---

## 2. Data Races, `Send`, and `Sync` (`E0277`)

A **data race** occurs when two or more threads access the same value concurrently without synchronization and at least one thread writes (`sh11-su-030`). In Rust, a data race is **undefined behavior** ("no promise about what happens next")—it can corrupt counts, crash, or cause rare intermittent bugs.

### Why `Rc<Van>` and `Rc<RefCell<Van>>` Fail Across Threads (`E0277`)

Moving an `Rc<Van>` or `Rc<RefCell<Van>>` clone into `std::thread::spawn` fails `cargo check` with `error[E0277]: 'Rc<Van>' cannot be sent between threads safely` (`the trait Send is not implemented for Rc<Van>`) (`su-75-02`, `sh11-su-031`). Because `Rc` updates its reference count with non-atomic operations, concurrent clones/drops could lose updates and free memory prematurely.

### `Send` and `Sync` Auto Marker Traits

In `core::marker`:
- `Send` (`pub unsafe auto trait Send {}`): permits **moving** a value across threads.
- `Sync` (`pub unsafe auto trait Sync {}`): permits **sharing** `&T` across threads (`T` is `Sync` when `&T` is `Send`).
- `std::thread::spawn<F, T>(f: F)` requires `F: FnOnce() -> T + Send + 'static` and `T: Send + 'static` (`sh11-su-032`).
- Most Rust types are automatically both `Send` and `Sync` if their fields are; `Rc<T>` is **neither** `Send` nor `Sync`; `RefCell<T>` is `Send` (if `T: Send`) but **not** `Sync` (`sh11-su-032`).

### What Safe Rust Does Not Prevent

Safe Rust eliminates **data races** at compile time, but it does **not** prevent **logical race conditions** (timing-dependent outputs) or **deadlocks** (threads waiting on each other forever) (`sh11-su-033`).

---

## 3. Share-Nothing Message Passing with `mpsc` Channels

When threads cannot share an `Rc`, the simplest design is **share nothing**: send each scan to a single owning destination (`sh11-su-034`). If multiple scanner threads wrote directly to `scans.log`, partial lines could interleave (`09:13:57 SC-07 CXB-60942-CH Arrived`). Giving the file one dedicated writer thread fed by a channel eliminates mixed writes (`sh11-su-035`).

### `std::sync::mpsc::channel()`

`mpsc` (**multiple producer, single consumer**) creates a FIFO queue `(tx, rx)` (`sh11-su-036`):

```rust
use std::fs::File;
use std::io::{self, BufWriter, Write};
use std::sync::mpsc;
use std::thread;

let (tx, rx) = mpsc::channel();

for id in ["SC-02", "SC-05", "SC-07"] {
    let tx = tx.clone();
    thread::spawn(move || {
        for line in feed(id) {
            let scan = Scan::parse(&line);
            if tx.send(scan).is_err() {
                break; // the writer is gone
            }
        }
    });
}
drop(tx); // CRITICAL: drop the original sender so `rx` can close!

let writer = thread::spawn(move || -> io::Result<()> {
    let file = File::create("scans.log")?;
    let mut out = BufWriter::new(file);
    for scan in rx {
        writeln!(out, "{}", scan.line())?;
    }
    out.flush()
});
```

Key channel invariants:
- **Owned messages over borrows**: Channels require owned message types like `Scan` (owning `String` fields) rather than Module 8's borrowed `ScanLine<'a>`, because `ScanLine` borrows from a per-thread `line: String` buffer that gets overwritten on the next read (`sh11-su-037`).
- **Move on send**: `tx.send(scan)` moves ownership of `scan` into the channel; only one side holds the value at any moment (`sh11-su-038`).
- **Writer loop & `drop(tx)` pitfall**: `for scan in rx` ends only when **every** `tx` sender is dropped. Forgetting `drop(tx)` for the original sender in `main` causes the writer thread and `writer.join()` to hang forever (`sh11-su-039`, `sh11-su-040`).
- **Receiver gone**: In production, check `tx.send(scan).is_err()` to break cleanly instead of panicking if the writer exits (`sh11-su-041`).
- **Backpressure (`sync_channel`)**: Unbounded `mpsc::channel()` has no capacity limit, so fast producers can pile up messages in memory; `mpsc::sync_channel(bound)` takes a capacity bound and blocks senders while full (`sh11-su-042`).

---

## 4. Zero-Clone Borrowing Across Threads with `std::thread::scope`

Consider counting top-band parcels across 10,000 loaded `parcels`:

```rust
fn end_of_day() -> usize {
    let parcels = load_parcels(); // 10,000 parcels
    parcels.iter().filter(|p| p.in_top_band()).count()
}
```

`thread::spawn` cannot borrow the local `parcels` vector across 4 worker threads because a `'static` spawned thread might outlive `end_of_day`, forcing expensive clones of all 10,000 parcels (`sh11-su-043`).

`std::thread::scope` (stable since Rust 1.63) guarantees all scoped threads join before `scope` returns, so the borrow checker permits **zero-clone borrowing** of local slices (`sh11-su-044`):

```rust
let top = thread::scope(|s| {
    let hs: Vec<_> = parcels
        .chunks(2_500)
        .map(|chunk| s.spawn(move || count_top(chunk)))
        .collect();
    hs.into_iter().map(|h| h.join().unwrap()).sum::<usize>()
});
// e.g., Top band: 1,606 parcels (412 + 398 + 405 + 391), clones: 0
```

### Benchmark Before Parallelizing

Parallel threads only pay off when each chunk's work is large or slow enough to outweigh thread-spawning overhead. Counting 10,000 parcels in memory is cheap, so spawning four threads can cost more than sequential iteration—always measure both versions (`sh11-su-045`).

---

## Retrieval & Transfer Prompts

1. **Retrieval**: Why does `for scan in rx` hang forever if `main` forgets `drop(tx)`, and why can `std::thread::scope` borrow `&[Parcel]` without `'static` or cloning?
2. **Transfer**: You have 8 worker threads parsing incoming telemetry records and one background thread inserting them into a SQLite connection. Should you pass borrowed `&str` slices over `mpsc::channel()`, or owned structs over `mpsc::sync_channel(bound)`? Explain why.
