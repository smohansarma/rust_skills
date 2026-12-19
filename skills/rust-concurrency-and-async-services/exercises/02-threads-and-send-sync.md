# Exercise 2: Threads, `Send`/`Sync`, `mpsc` Channels & `thread::scope`

> **Inferred Practice Adaptation**: The source course walks through `E0373`, `E0277` (`Rc<RefCell<Van>>` / `Rc<Van>`), the `mpsc` `scans.log` writer hang, and `std::thread::scope` directly; this standalone practice lab is an inferred adaptation built from those verified cases. Attempt all tasks before opening [solutions/02-threads-and-send-sync.md](../solutions/02-threads-and-send-sync.md).

## User Job

Diagnose cross-thread ownership and `Send`/`Sync` errors (`E0373`, `E0277`), build a leak-free and hang-free `mpsc` writer pipeline, and parallelize slice counting without cloning.

---

## Task 1: Diagnose `E0373` and `E0277` (`Rc` Across Threads)

Examine these two failing snippets (`sh11-su-029`, `sh11-su-031`, `su-75-02`):

```rust
// Snippet A
for scanner_id in [1, 2, 3] {
    std::thread::spawn(|| {
        println!("scanner {scanner_id} ready");
    });
}

// Snippet B
let van = std::rc::Rc::new(Van::new("VAN-3"));
let for_scanner = std::rc::Rc::clone(&van);
std::thread::spawn(move || {
    println!("{}", for_scanner.name);
});
```

1. Identify the exact compiler diagnostic for Snippet A and Snippet B (`E0373` vs. `E0277`) and explain the root cause of each.
2. Fix Snippet A so all three threads join cleanly before `main` returns, and explain why output order varies across runs.
3. Explain why `Rc<Van>` (and `Rc<RefCell<Van>>`) fails `thread::spawn`'s `Send + 'static` bound.

## Task 2: Fix a Hanging `mpsc` Log Writer & Borrowed Message Bug

You want 3 scanner threads (`"SC-02"`, `"SC-05"`, `"SC-07"`) to send parsed scans to one `BufWriter` thread writing `scans.log` (`sh11-su-037`..`sh11-su-042`):

1. Why can't the channel carry Module 8's `ScanLine<'a>` (which borrows from a per-thread `line: String` buffer)?
2. Why does `writer.join()` hang forever if `main` forgets `drop(tx);` after spawning the scanner threads?
3. What changes if producers outpace the disk writer—which `mpsc` constructor adds backpressure?
4. How should a scanner thread react if `tx.send(scan)` returns `Err` because the writer exited?

## Task 3: Zero-Clone Parallel Aggregation (`std::thread::scope`)

You have `let parcels: Vec<Parcel> = load_parcels();` (10,000 items) and want 4 worker threads to count `p.in_top_band()` without cloning `parcels` (`sh11-su-043`..`sh11-su-045`).

1. Explain why `std::thread::spawn` refuses to borrow `&[Parcel]` chunks from `parcels`.
2. Write the `std::thread::scope` solution over `parcels.chunks(2_500)`.
3. State the performance qualification: when could spawning 4 threads actually be *slower* than sequential iteration?

---

## Success Criteria

- Both `E0373` and `E0277` causes and fixes are stated accurately (`move`, `JoinHandle::join`, `Arc` / `mpsc`).
- The `mpsc` pipeline uses owned `Scan`, drops original `tx` before `writer.join()`, handles `tx.send(...).is_err()`, and flushes `BufWriter`.
- The `std::thread::scope` version performs zero clones (`clones: 0`) and includes the benchmarking caveat.

## Progressive Hints

- **Hint 1**: `thread::spawn` requires `F: FnOnce() -> T + Send + 'static`; non-`move` closures borrow stack locals, and `Rc` is `!Send`.
- **Hint 2**: `for scan in rx` terminates only when **every** `Sender` clone—including the original `tx` in `main`—is dropped.
- **Hint 3**: `std::thread::scope` (Rust 1.63+) joins all scoped threads before returning, proving local borrows cannot dangle.

## Retry Loop

Run `cargo check` and `cargo run` on your channel and scoped-thread code. If `cargo run` hangs at exit, check whether an un-dropped `tx` remains in `main`, fix it, and re-run before opening [solutions/02-threads-and-send-sync.md](../solutions/02-threads-and-send-sync.md).
