# Solution 2: Threads, `Send`/`Sync`, `mpsc` Channels & `thread::scope`

> **After-Attempt Solution & Inferred Rubric**: Open this file only after attempting [exercises/02-threads-and-send-sync.md](../exercises/02-threads-and-send-sync.md). The scored rubric below is an **inferred assessment adaptation** grounded in the source's verified compiler errors and runtime behavior.

---

## Task 1 Solution (`E0373`, `E0277`)

1. **Diagnostics**:
   - **Snippet A**: `error[E0373]: closure may outlive the current function, but it borrows 'scanner_id'` (`sh11-su-029`).
   - **Snippet B**: `error[E0277]: 'Rc<Van>' cannot be sent between threads safely` (`the trait Send is not implemented for Rc<Van>`) (`su-75-02`; likewise `Rc<RefCell<Van>>` fails `E0277`, `sh11-su-031`).
2. **Snippet A fix** (`sh11-su-027`, `sh11-su-028`, `sh11-su-029`):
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
   Output order varies across runs (`2, 1, 3` vs. `1, 3, 2`) because the OS scheduler schedules threads non-deterministically.
3. **Why `Rc` fails `Send + 'static`**: `thread::spawn` requires `F: FnOnce() -> T + Send + 'static` (`sh11-su-032`). `Rc` uses a non-atomic counter that could lose concurrent updates and free memory prematurely, so Rust marks `Rc` as neither `Send` nor `Sync` (`sh11-su-031`, `sh11-su-032`).

---

## Task 2 Solution (`mpsc` Pipeline)

1. **Owned `Scan` vs. `ScanLine<'a>`**: `ScanLine<'a>` borrows from a per-thread `line: String` buffer that is overwritten on the next read; channels require an owned `Scan` with `String` fields so the message outlives the reader's buffer (`sh11-su-037`).
2. **`drop(tx)` hang**: `for scan in rx` exits only when **every** `Sender` is dropped. Keeping the original `tx` alive in `main` keeps the channel open forever, hanging the writer thread and `writer.join()` (`sh11-su-040`).
3. **Backpressure**: `mpsc::sync_channel(bound)` enforces a capacity limit and blocks fast producers when full, unlike unbounded `mpsc::channel()` (`sh11-su-042`).
4. **Receiver dropped**: Check `if tx.send(scan).is_err() { break; }` so senders exit cleanly if the writer stops (`sh11-su-041`).

---

## Task 3 Solution (`std::thread::scope`)

1. **Why `thread::spawn` rejects borrows**: Spawned threads have a `'static` bound because they might outlive `end_of_day()`, forcing a full clone of all 10,000 parcels (`sh11-su-043`).
2. **Scoped implementation** (`sh11-su-044`):
   ```rust
   let top = std::thread::scope(|s| {
       let hs: Vec<_> = parcels
           .chunks(2_500)
           .map(|chunk| s.spawn(move || count_top(chunk)))
           .collect();
       hs.into_iter().map(|h| h.join().unwrap()).sum::<usize>()
   });
   ```
   `std::thread::scope` (Rust 1.63+) joins all scoped threads before returning, allowing zero-clone borrowing (`clones: 0`).
3. **Performance qualification**: Counting 10,000 in-memory structs is cheap—spawning 4 threads can cost more than sequential iteration. Always measure both versions (`sh11-su-045`).

---

## Scored Rubric (Inferred — 10 Points)

| Criterion | Points | Evidence Required |
| :--- | :---: | :--- |
| `E0373` & `E0277` (`Rc<Van>`) diagnosed & fixed | 3 | `move`, `.join()`, `Send + 'static` explanation (`sh11-su-027`..`sh11-su-032`, `su-75-02`) |
| `mpsc` owned `Scan`, `drop(tx)`, `is_err()`, `sync_channel` | 4 | Explains `ScanLine<'a>` lifetime hazard, `drop(tx)` hang, backpressure (`sh11-su-037`..`sh11-su-042`) |
| `std::thread::scope` + benchmarking qualification | 3 | `chunks(2_500)` zero-clone borrow + overhead caveat (`sh11-su-043`..`sh11-su-045`) |
