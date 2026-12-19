# Source map

Full chronological index of ideas, examples, caveats, predictions, and open questions from the source material.

## RUST Full Course in 4 Hours [FREE]

### [03:03:50-03:03:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11030) · prediction · `m9-s5-u04`

Module 10 preview: the depot's scanners will run concurrently, requiring safe data sharing across threads.

Forward pointer at the end of Module 9 introducing concurrency in Module 10.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:03:55-03:04:35](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11034) · claim · `sh11-su-001`

Module 10 covers shared ownership smart pointers (Box, Rc, RefCell, Cell, Weak) in its first half and multi-threaded concurrency (threads, channels, Arc, Mutex, RwLock, atomics, deadlocks, TCP server) in its second half.

Module 10 addresses concurrent work requiring safe data sharing across threads. Roadmap shown on screen (periodic-000460.jpg, periodic-000461.jpg): First Half: (1) Box (heap allocation), (2) Rc (shared van ownership between routes), (3) RefCell, Cell & Weak (mutating shared values and preventing reference-cycle leaks). Second Half: (4) Threads & Channels (depot scanners on threads sending scans to one writer for scans.log), (5) Arc & Mutex (+ RwLock guarding a shared Status Board), (6) Atomics & Deadlock (with fix), (7) TCP Server receiving scans from real devices.

- Speaker: Narrator
- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Module-level roadmap introducing topics covered in detail in Lectures 48-52 and later lectures outside this packet.

### [03:04:33-03:04:48](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11072) · question · `sh11-su-002`

Motivation from Module 8: why does storing parcels and pallets together in a Vec<Box<dyn Label>> require Box?

The CXB Parcels desk stores parcels and pallets together in a Vec<Box<dyn Label>> introduced in Module 8, motivating an examination of what Box does and why the vector needs it.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Connects prior trait-object usage to smart-pointer mechanics.

### [03:04:48-03:04:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11088) · definition · `sh11-su-003`

A smart pointer acts like a reference while also owning the value it points to; Box<T> is the simplest smart pointer.

Shown visually as Box<Parcel> holding a pointer to a heap-allocated parcel box (periodic-000462.jpg).

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:04:57-03:05:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11096) · claim · `sh11-su-004`

Box::new moves a value onto the heap while keeping a single-owner pointer on the stack; dropping the Box drops the heap value with it.

Code on screen (periodic-000463.jpg): `let parcel = Parcel::new("CXB-1042", 2400); let b = Box::new(parcel);`. The Box itself stores only the heap address and lives wherever its owner keeps it (e.g., stack), maintaining a 1-to-1 owner-to-value relationship.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:05:13-03:05:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11113) · reason · `sh11-su-005`

Box enables Vec<Box<dyn Label>> because Rust requires compile-time known sizes: Parcel and Pallet have different sizes, whereas every Box<dyn Label> has the same fixed size.

A Box<dyn Label> fat pointer stores where the heap value lives and which methods (vtable) to call on it, which is why trait objects usually sit behind a Box.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:05:37-03:06:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11137) · example · `sh11-su-006`

A recursive type like `enum Route { Stop(String, Route), End }` fails cargo check with error E0072 because Rust cannot compute an infinite size without pointer indirection.

Code on screen (periodic-000465.jpg): `enum Route { Stop(String, Route), End, }`. Compiler output: `error[E0072]: recursive type 'Route' has infinite size` (`recursive without indirection`), with `help: insert some indirection (e.g., a 'Box', 'Rc', or '&') to break the cycle`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:06:15-03:06:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11174) · claim · `sh11-su-007`

Wrapping the recursive field in `Box<Route>` (`Stop(String, Box<Route>)`) gives the enum a fixed size and passes `cargo check`.

Code & diagram on screen (periodic-000466.jpg): `enum Route { Stop(String, Box<Route>), End, }`. Stop stores a String plus one fixed-size Box pointer while the next Route lives on the heap.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:06:26-03:06:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11186) · claim · `sh11-su-008`

In a boxed recursive chain (a two-stop Route ending in End), each Box owns the rest of the chain so dropping the first stop drops the entire chain.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:06:37-03:06:52](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11197) · distinction · `sh11-su-009`

Box permits only one owner, which fails when two independent route plans (morning and afternoon) must share one van and either could be dropped first.

Because neither route plan can be designated as the single owner when either might finish and drop first, shared ownership is required (periodic-000467.jpg).

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:06:52-03:07:12](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11212) · definition · `sh11-su-010`

Rc<T> (reference counted) enables multiple owners: Rc::new allocates on the heap next to a counter starting at 1, and Rc::clone copies only the address and increments the counter.

Code on screen (periodic-000468.jpg): `use std::rc::Rc; let van = Rc::new(Van::new("Van 3")); let owner2 = Rc::clone(&van);`. Diagram shows both stack variables pointing to heap address `0x7F20` with `count: 2` ('cheap: one address'), avoiding deep copies of large values.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:07:12-03:07:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11232) · example · `sh11-su-011`

With `van` in `main` plus morning and afternoon plans each holding an `Rc`, `strong_count` is 3; dropping each owner decrements the counter and the value is dropped only when the count hits 0.

Thus an Rc-managed value lives as long as its last surviving owner and no longer.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:07:36-03:07:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11255) · recommendation · `sh11-su-012`

Prefer `Rc::clone(&van)` over `van.clone()` by convention: both do the same cheap counter increment, but `Rc::clone` visually signals no deep copy is happening.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:07:50-03:08:07](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11270) · qualification · `sh11-su-013`

Rc has two compiler-enforced limits: (1) it hands out only shared references (no mutation), and (2) its non-atomic counter restricts it to a single thread.

Diagram on screen (periodic-000470.jpg) labels both limits enforced by Rust: (1) 'shared references only' (read allowed, change disallowed), (2) 'one thread only'.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:08:07-03:08:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11287) · example · `sh11-su-014`

Mutating a field through an `Rc` (`morning.van.load_grams += 1200;`) fails `cargo check` with error E0594 ('cannot assign to data in an Rc') because shared ownership only permits shared references.

Code on screen (periodic-000471.jpg): `let van = Rc::new(Van::new("VAN-3")); let morning = Plan::new(Rc::clone(&van)); let afternoon = Plan::new(Rc::clone(&van)); morning.van.load_grams += 1200;`. Terminal: `error[E0594]: cannot assign to data in an 'Rc'`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:08:39-03:09:01](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11319) · definition · `sh11-su-015`

RefCell<T> provides interior mutability—mutating a value through a shared reference—by checking the 'many readers or one writer' borrow rule at runtime instead of compile time.

Diagram (periodic-000472.jpg) contrasts the compile-time borrow checker against runtime checking for the same 'many readers or one writer' invariant.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:09:01-03:09:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11340) · claim · `sh11-su-016`

RefCell::borrow() returns a read guard and RefCell::borrow_mut() returns a write guard (RefMut); RefCell counts active guards and decrements the count when a guard is dropped.

Diagram (periodic-000473.jpg) shows `RefCell<Van>` tracking `READ` and `WRITE` counters, with `.borrow_mut()` yielding a `RefMut` write guard (`WRITE: 1`).

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:09:17-03:09:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11357) · example · `sh11-su-017`

Wrapping the van in `Rc<RefCell<Van>>` lets shared owners mutate sequentially when borrow guards are temporary and drop at the end of a statement.

Code on screen (periodic-000474.jpg): `let van = Rc::new(RefCell::new(Van::new("VAN-3"))); van.borrow_mut().load_grams += 1200;` drops the write guard at the semicolon so later borrows succeed.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:09:33-03:10:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11373) · warning · `sh11-su-018`

Breaking RefCell's borrow rule at runtime causes a panic ('RefCell already borrowed'); fix it by ending the guard's scope, calling `drop(guard)`, or using `try_borrow_mut()`.

Buggy code (periodic-000474.jpg): `let desk = van.borrow(); println!("Load: {} g", desk.load_grams); van.borrow_mut().load_grams += 800;` panics because `desk` is still in scope. Fix shown (periodic-000475.jpg): adding `drop(desk);` before `van.borrow_mut()` lets `cargo run` succeed (`Load: 1200 g`, van load becomes `2000 g`). `try_borrow_mut()` returns a `Result` for recoverable handling instead of panicking.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:10:05-03:10:12](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11405) · qualification · `sh11-su-019`

RefCell's trade-off is deferring borrow errors from compile time to runtime; keeping each guard short makes runtime borrow panics rare.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:10:12-03:10:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11412) · distinction · `sh11-su-020`

For small `Copy` types, `Cell<T>` is a lighter interior-mutability tool that never hands out references, instead copying values in and out via `.get()` and `.set()`.

Code on screen (periodic-000476.jpg): `struct Plan { stops_done: Cell<u32>, }` and `fn finish_stop(&self) { let n = self.stops_done.get(); self.stops_done.set(n + 1); }`. Takes `&self` yet mutates `stops_done` without borrow guards or panic risk.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:10:31-03:11:03](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11431) · warning · `sh11-su-021`

Mutual `Rc` pointers (Depot holding `Vec<Rc<Van>>` and Van holding `Rc<Depot>`) create a reference cycle whose counts drop to 1 when `main` ends, leaking memory.

Diagrams (periodic-000477.jpg, periodic-000478.jpg): Initially Depot has Rc=2 (main + VAN-3) and VAN-3 has Rc=2 (main + Depot). When `main` ends, both drop to Rc=1, never reaching 0, so neither Depot nor VAN-3 is dropped or freed.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:11:03-03:11:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11463) · qualification · `sh11-su-022`

Safe Rust prevents use-after-free, not memory leaks: reference cycles leak memory in safe Rust and can grow continuously in long-running servers.

Visual checklist (periodic-000478.jpg): 'no use after free' (checked), 'every value freed' (crossed out).

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:11:16-03:11:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11476) · definition · `sh11-su-023`

Weak<T> is a non-owning pointer created with `Rc::downgrade`; it increments a separate weak count that does not keep the value alive, and `.upgrade()` returns `Option<Rc<T>>`.

Code on screen (periodic-000479.jpg): `use std::rc::{Rc, Weak}; let depot = Rc::new(Depot::new("CxB Depot")); let back: Weak<Depot> = Rc::downgrade(&depot); match back.upgrade() { Some(d) => println!("Depot: {}", d.name), None => println!("Depot gone"), }`. `.upgrade()` returns `Some(Rc<Depot>)` while the depot exists or `None` once strong count reaches 0.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:11:38-03:12:01](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11497) · recommendation · `sh11-su-024`

To break any cycle, choose one owning direction with `Rc` (Depot owns vans) and make the back-pointer `Weak` (van points to depot); all of Rc/RefCell/Cell/Weak assume a single thread.

When `main` ends, Depot's strong count drops to 0, dropping Depot, its `Vec<Rc<Van>>`, and the vans cleanly. Single-threaded depot logic ends here, transitioning to multi-threaded depot scanners.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:12:01-03:12:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11520) · reason · `sh11-su-025`

Handheld scanners across the CXB depot read tracking codes concurrently; threads prevent one waiting scanner from blocking all others.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:12:17-03:12:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11537) · definition · `sh11-su-026`

A thread is one line of execution inside a program; every program starts with a main thread and can spawn OS-scheduled threads that run concurrently or in parallel on multi-core CPUs.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:12:36-03:13:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11555) · claim · `sh11-su-027`

`std::thread::spawn` runs a closure on a new thread and returns a `JoinHandle`; calling `.join()` waits for completion and returns a `Result` (`Err` if the thread panicked), preventing `main` from terminating active threads prematurely.

Code on screen (periodic-000482.jpg): `for scanner_id in [1, 2, 3] { let handle = std::thread::spawn(move || { println!("scanner {scanner_id} ready"); }); handles.push(handle); } for handle in handles { handle.join().unwrap(); }`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:13:10-03:13:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11589) · warning · `sh11-su-028`

Thread execution order is non-deterministic because the OS scheduler decides which thread runs when; never rely on thread ordering without explicit coordination.

Terminal on screen (periodic-000483.jpg): Run 1 prints scanner 2, 1, 3 ready; Run 2 prints scanner 1, 3, 2 ready.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:13:18-03:13:45](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11598) · example · `sh11-su-029`

Omitting `move` in `std::thread::spawn` triggers error E0373 ('closure may outlive the current function, but it borrows scanner_id'); `move` transfers ownership into the thread so it cannot outlive its data.

Code & terminal on screen (periodic-000484.jpg): `std::thread::spawn(|| { ... })` fails `cargo check` with `error[E0373]: closure may outlive the current function, but it borrows 'scanner_id', which is owned by the current function`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:13:45-03:14:07](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11625) · definition · `sh11-su-030`

A data race—two threads accessing one value concurrently without synchronization with at least one writing—is undefined behavior in Rust, allowing wrong counts, crashes, or rare intermittent bugs.

Slide (periodic-000485.jpg): 'undefined behavior: no promise about what happens next'.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:14:07-03:14:44](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11647) · example · `sh11-su-031`

Moving an `Rc<RefCell<Van>>` clone into `thread::spawn` fails `cargo check` with error E0277 (`Send` is not implemented) because Rc's non-atomic counter could lose concurrent updates and free memory early.

Code & terminal on screen (periodic-000486.jpg): `let van3 = Rc::new(RefCell::new(Van::new(3))); let for_scanner = Rc::clone(&van3); thread::spawn(move || { for_scanner.borrow_mut().load(1200); });` -> `error[E0277]: 'Rc<RefCell<Van>>' cannot be sent between threads safely`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:14:44-03:15:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11684) · definition · `sh11-su-032`

Send and Sync are empty auto marker traits derived from a type's fields: Send permits moving a value across threads, Sync permits sharing `&T` across threads; `thread::spawn` requires `Send + 'static`.

Shown in `core/src/marker.rs` (periodic-000487.jpg): `pub unsafe auto trait Send { // empty. }` and `pub unsafe auto trait Sync { // empty. }`. Shown in `std/src/thread/mod.rs` (periodic-000488.jpg): `pub fn spawn<F, T>(f: F) -> JoinHandle<T> where F: FnOnce() -> T + Send + 'static, T: Send + 'static`. Most types are both `Send` and `Sync`; `Rc` is neither; `RefCell` is `Send` but not `Sync`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:15:17-03:15:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11717) · qualification · `sh11-su-033`

Safe Rust stops data races at compile time, but it does NOT prevent logical race conditions (timing-dependent outputs) or deadlocks (threads waiting on each other forever).

Notes that both race conditions and deadlocks are examined later in Module 10.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:15:34-03:15:42](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11733) · recommendation · `sh11-su-034`

When threads cannot share an Rc, the simplest design is 'share nothing' and send each scan to a single owning destination.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:15:42-03:16:01](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11741) · reason · `sh11-su-035`

Multiple scanner threads writing directly to `scans.log` can interleave partial lines; giving the file one dedicated writer thread that receives scans over a channel avoids mixed writes.

Log format shown on screen (periodic-000490.jpg): `09:13:57 SC-07 CXB-60942-CH Arrived`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:16:01-03:16:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11760) · definition · `sh11-su-036`

A channel is a FIFO queue between threads; `std::sync::mpsc::channel()` (multiple producer, single consumer) returns a `(tx, rx)` sender/receiver pair.

Code on screen (periodic-000491.jpg): `use std::sync::mpsc; use std::thread; let (tx, rx) = mpsc::channel();`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:16:37-03:16:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11797) · distinction · `sh11-su-037`

Channels require owned message types like `Scan` rather than Module 8's borrowed `ScanLine<'a>`, because `ScanLine` borrows from a per-thread `line: String` buffer overwritten on the next read.

Code on screen (periodic-000492.jpg): `struct ScanLine<'a> { time: &'a str, scanner: &'a str, code: &'a str, event: &'a str, }` borrowing from `line: String` on the `SC-07` thread. `Scan` owns its `String` fields so the message outlives the scanner's read buffer.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:16:58-03:17:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11818) · claim · `sh11-su-038`

Each scanner thread gets a `tx.clone()` and calls `tx.send(scan)`, which moves ownership of `scan` into the channel so the sender can no longer access it.

Code on screen (periodic-000493.jpg): `for id in ["SC-02", "SC-05", "SC-07"] { let tx = tx.clone(); thread::spawn(move || { for line in feed(id) { let scan = Scan::parse(&line); tx.send(scan).unwrap(); } }); }`. Only one side holds the value at any moment.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:17:16-03:17:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11836) · example · `sh11-su-039`

The single writer thread owns `rx` and a `BufWriter` over `scans.log`, iterating `for scan in rx` to write each line sequentially and calling `out.flush()` when the channel closes.

Code on screen (periodic-000494.jpg): `let writer = thread::spawn(move || -> io::Result<()> { let file = File::create("scans.log")?; let mut out = BufWriter::new(file); for scan in rx { writeln!(out, "{}", scan.line())?; } out.flush() });`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:17:36-03:17:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11855) · warning · `sh11-su-040`

The `for scan in rx` loop ends only when every `tx` sender is dropped; forgetting to drop the original `tx` in `main` causes the writer and `join()` to hang forever.

Fix: `main` must call `drop(tx);` right after spawning the scanner threads that cloned `tx`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:17:56-03:18:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11876) · claim · `sh11-su-041`

In production, `tx.send(scan)` returns `Err` if the receiver has been dropped, allowing senders to break cleanly instead of panicking.

Code on screen (periodic-000495.jpg): `if tx.send(scan).is_err() { break; // the writer is gone }` inside `fn scan_loop(id: &'static str, tx: Sender<Scan>)`.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:18:02-03:18:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11882) · qualification · `sh11-su-042`

`mpsc::channel()` has no capacity limit so fast producers can pile up messages in memory; `mpsc::sync_channel` takes a bound and blocks senders while full.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:18:15-03:18:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11895) · reason · `sh11-su-043`

`thread::spawn` cannot borrow a local `parcels` vector across 4 worker threads because spawned threads might outlive the function, which would force cloning all 10,000 parcels.

Baseline sequential code on screen (periodic-000496.jpg): `fn end_of_day() -> usize { let parcels = load_parcels(); // 10,000 parcels.iter().filter(|p| p.in_top_band()).count() }`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:18:41-03:19:14](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11920) · example · `sh11-su-044`

`std::thread::scope` (stable since Rust 1.63) joins all scoped threads before returning, letting the borrow checker allow zero-clone borrowing of local slices (`parcels.chunks(2_500)`).

Code on screen (periodic-000497.jpg, periodic-000498.jpg): `thread::scope(|s| { let hs: Vec<_> = parcels.chunks(2_500).map(|chunk| s.spawn(move || count_top(chunk))).collect(); hs.into_iter().map(|h| h.join().unwrap()).sum() })`. Terminal output: `Top band: 1,606 parcels` (`412 + 398 + 405 + 391`), `clones: 0`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:19:14-03:19:29](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11954) · qualification · `sh11-su-045`

Parallel threads only pay off when the work is large or slow enough to outweigh thread-spawning overhead; always measure both sequential and parallel versions.

Counting 10,000 parcels in memory is cheap, so spawning four threads can cost more than it saves.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:19:29-03:19:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11968) · distinction · `sh11-su-046`

Channels and scoped threads do not cover the depot status board, where every scanner thread must mutate one shared map.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:19:36-03:19:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11975) · example · `sh11-su-047`

The depot status board is a `HashMap` from tracking code to parcel status that multiple scanner threads update concurrently while the desk reads it.

Visual status board (periodic-000499.jpg) maps tracking codes (e.g., `CXB-48213-NY`, `CXB-51077-BO`) to statuses (`Arrived`, `Loaded`, `Sorted`).

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:19:54-03:20:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11993) · definition · `sh11-su-048`

Arc<T> (atomically reference counted) shares ownership across threads by updating its counter with indivisible CPU atomic operations; because atomics cost slightly more, Rc remains preferable on one thread.

Diagram (periodic-000500.jpg) contrasts `A-R-C` (atomically reference counted) against `R-C`, with three scanners holding `Arc` handles (count=4).

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:20:21-03:20:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12020) · definition · `sh11-su-049`

Like Rc, Arc hands out only shared references; mutating shared data requires a `Mutex` (mutual exclusion), making `Arc<Mutex<HashMap<...>>>` the thread-safe counterpart of `Rc<RefCell<T>>`.

Mutex wraps a value and allows only one thread at a time to reach it (periodic-000501.jpg).

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:20:41-03:21:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12040) · claim · `sh11-su-050`

`.lock()` waits until the lock is free and returns a `MutexGuard` acting like `&mut T`; dropping the guard releases the lock automatically, even on early returns, with no separate unlock method.

Code on screen (periodic-000502.jpg): `fn record(board: &Board, code: TrackingCode) { let mut map = board.lock().unwrap(); map.insert(code, Status::Sorted); }`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:21:02-03:21:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12061) · example · `sh11-su-051`

Each scanner thread gets an `Arc::clone(&board)`, locks the map inside its loop to insert a status, and drops the guard at the end of each iteration so idle scanners never hold the lock.

Code on screen (periodic-000503.jpg): `for id in ["SC-02", "SC-05", "SC-07"] { let board = Arc::clone(&board); thread::spawn(move || { for scan in scanner(id) { let mut map = board.lock().unwrap(); map.insert(scan.code, scan.status); } }); }`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:21:21-03:21:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12081) · claim · `sh11-su-052`

`.lock()` returns `LockResult` (`Ok(guard)` or `Err(PoisonError)`) because a thread panicking while holding the guard poisons the Mutex; `.unwrap()` propagates the panic, while `err.into_inner()` recovers the guard if the data is known to be valid.

Diagram (periodic-000504.jpg): `lock() returns LockResult` -> `Ok(guard)` vs `Err(PoisonError)` when thread SC-05 panics holding the guard, marking Mutex 'poisoned'.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:21:54-03:22:09](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12113) · example · `su-053`

When `.lock()` is chained in a single statement (`board.lock().unwrap().get(code).cloned()`), the temporary `MutexGuard` is dropped immediately at the semicolon so the lock is held only for that line.

Code on screen (periodic-000505.jpg): `fn status_of(board: &Board, code: &str) -> Option<Status> { let status = board.lock().unwrap().get(code).cloned(); status }`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:22:09-03:22:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12128) · warning · `su-054`

The most common Mutex mistake is holding the guard across slow work like disk I/O; keep the critical section small by cloning needed data and ending the guard scope or calling `drop()` first.

Code on screen (periodic-000506.jpg): `{ let mut map = board.lock().unwrap(); map.insert(scan.code, scan.status); } // guard dropped log.write_all(line.as_bytes())?;`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:22:31-03:22:48](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12151) · warning · `su-055`

Locking the same Mutex twice on the same thread while the first guard is still alive may wait forever (deadlock) or panic without guarantee; never acquire a lock you might already hold.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:22:48-03:23:01](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12168) · qualification · `su-056`

While `Arc<Mutex<T>>` enables safe concurrent mutation, a Mutex treats every reader like an exclusive writer, creating contention when reads vastly outnumber writes.

Diagram (periodic-000507.jpg): 'Arc + Mutex, and the readers' shows scanners queued behind the Mutex lock while the desk reads far more often than scanners write.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:22:59-03:23:12](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12178) · reason · `su-73-01`

Mutex forces concurrent readers to take turns on read-heavy state, causing unnecessary waiting.

In the CXB Parcels depot, desk clerks answer customer calls and read the parcel status board far more often than scanners update it. When protected by a Mutex, two clerks reading simultaneously still block and wait for each other even though neither mutates the board.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:23:12-03:23:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12192) · definition · `su-73-02`

RwLock (reader-writer lock) allows either many concurrent readers or one exclusive writer, checked at runtime.

std::sync::RwLock exposes read(), which returns a read guard (RwLockReadGuard) that many threads can hold simultaneously, and write(), which returns a write guard (RwLockWriteGuard) only when no thread holds either a read or write guard. Like Mutex, borrowing rules across threads are enforced dynamically at runtime.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:23:34-03:23:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12213) · claim · `su-73-03`

RwLock::read() and RwLock::write() both return LockResult because an RwLock can become poisoned.

Calling board.read() returns LockResult<RwLockReadGuard> and board.write() returns LockResult<RwLockWriteGuard>, yielding Ok(guard) on success or Err(PoisonError) if a thread panicked while holding the lock.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:23:39-03:23:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12218) · example · `su-73-04`

Using Arc<RwLock<HashMap<...>>> lets multiple desk clerks read the parcel board concurrently while a scanner write waits.

The status board becomes Arc<RwLock<HashMap<...>>>; desk clerks call read() and execute concurrently, while a scanner thread calling write() waits until all active read guards drop.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:23:53-03:24:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12233) · qualification · `su-73-05`

RwLock writer priority depends on the operating system, so continuous readers can starve a waiting writer.

Whether a waiting writer goes ahead of newly arriving readers is OS-dependent (illustrated with Windows and Linux). On some systems, a steady stream of overlapping readers can keep a writer waiting for a long time.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:24:05-03:24:14](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12244) · recommendation · `su-73-06`

RwLock is not always faster than Mutex; measure workloads before switching when reads are brief.

When each read operation is short, a Mutex often performs just as well as an RwLock. Measure actual performance before switching from Mutex to RwLock.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:24:14-03:24:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12253) · definition · `su-73-07`

AtomicU64 provides lock-free atomic updates to a single u64 counter and can live in a static without Arc.

For a single counter (such as the count of scans received today), std::sync::atomic::AtomicU64 lets multiple threads mutate a u64 using atomic CPU operations with no lock, and can be stored in a static (e.g., static SCANS: AtomicU64 = AtomicU64::new(0);) without wrapping in Arc.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:24:33-03:24:48](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12272) · example · `su-73-08`

AtomicU64 methods like fetch_add and load take a memory Ordering controlling cross-thread visibility.

In scans.rs, SCANS.fetch_add(1, Ordering::Relaxed) increments the counter and returns the old value in one atomic step, while SCANS.load(Ordering::Relaxed) reads it. The Ordering argument specifies how this atomic operation is ordered relative to other memory reads/writes observed by other threads.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:24:48-03:25:03](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12288) · recommendation · `su-73-09`

Use Ordering::Relaxed for an independent counter, and Ordering::SeqCst when unsure.

For a standalone counter that no other memory synchronization depends on, Ordering::Relaxed is sufficient. When uncertain about ordering requirements, use Ordering::SeqCst (sequentially consistent), the strictest and easiest ordering to reason about.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:25:03-03:25:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12303) · warning · `su-73-10`

All atomic Orderings in Rust are memory-safe, but a too-weak ordering can still cause logic bugs.

Choosing a weaker Ordering will not introduce undefined behavior or memory unsafety in Rust, but it can still make cross-thread program logic incorrect.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:25:08-03:25:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12308) · distinction · `su-73-11`

Separate atomic load-then-store has no data race and compiles, yet still creates a lost-update race condition.

Calling let n = SCANS.load(SeqCst); followed by SCANS.store(n + 1, SeqCst); uses atomic operations so there is no data race and Rust compiles it without warning. However, two threads can both load 40 and both store 41, losing an increment—a timing-dependent race condition.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:25:34-03:25:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12333) · claim · `su-73-12`

SCANS.fetch_add(1, SeqCst) executes the read and write as one indivisible atomic step.

Replacing load-add-store with SCANS.fetch_add(1, SeqCst) performs the read and increment together so another thread cannot interleave between them and lose a scan.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:25:38-03:25:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12338) · definition · `su-73-13`

A deadlock occurs when two threads each hold one lock and wait forever for the other thread's lock.

When thread A holds lock 1 and waits for lock 2 while thread B holds lock 2 and waits for lock 1, neither can proceed and both wait indefinitely.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:25:49-03:26:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12348) · example · `su-73-14`

Acquiring board then correction log in one thread and log then board in another deadlocks silently with no panic.

With two locks—the status board and a Mutex<Vec<...>> correction log—a correction thread locks board then log while an export thread locks log then board. Usually they do not overlap, but if both acquire their first lock simultaneously, each blocks waiting for the other and the program freezes (exported: 0 rows) without panicking or printing an error.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:26:25-03:26:30](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12385) · warning · `su-73-15`

Rust does not prevent deadlocks and the compiler issues no warning about lock-order cycles.

Unlike data races, deadlocks are memory-safe in Rust's model, so the compiler will compile cyclic lock-acquisition code without any warning or error.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:26:30-03:26:43](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12389) · recommendation · `su-73-16`

Prevent deadlocks by enforcing one global lock acquisition order and minimizing simultaneous lock holds.

Ensure every thread that needs both locks acquires the board first and then the correction log, making it impossible to hold the log while waiting for the board. Also hold two locks simultaneously as rarely as possible.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:26:43-03:26:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12403) · claim · `su-73-17`

With board, atomic counter, and log writer in place, the depot needs network connectivity for handheld scanners.

Transition from in-process synchronization to networked scanner intake in parcels-server.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Section transition summarizing prior components and motivating Lecture 54.

### [03:26:50-03:27:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12410) · definition · `su-74-01`

Handheld scanners connect to parcels-server over TCP, which delivers bytes in order and retransmits lost packets.

Handheld Wi-Fi scanners open a connection to the parcels-server workspace crate (stubbed with todo! in Module 7) and send one scan per line over TCP (Transmission Control Protocol), ensuring ordered, reliable byte delivery.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:27:18-03:27:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12437) · definition · `su-74-02`

TcpListener::bind listens for incoming TCP connections on an IP address and port number.

A port identifies a specific program on a host machine. In parcels-server, std::net::TcpListener::bind("0.0.0.0:7878")? opens a listener on port 7878.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:27:34-03:27:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12454) · distinction · `su-74-03`

Binding 0.0.0.0 accepts connections on all IPv4 interfaces, whereas 127.0.0.1 accepts only local-machine connections.

Binding to 0.0.0.0 allows Wi-Fi scanners on the network (e.g., reaching 192.168.1.20) to connect, while 127.0.0.1 restricts connections to programs on the same host—a common reason a server works on a developer laptop yet fails from external devices.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:27:53-03:28:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12473) · example · `su-74-04`

Thread-per-connection server spawns a thread for each TcpStream yielded by listener.incoming().

listener.incoming() yields io::Result<TcpStream> (a bidirectional byte stream per client). Calling thread::spawn(move || handle(stream)) moves each stream into its own thread so one slow scanner cannot stall other scanners.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:28:15-03:28:52](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12495) · example · `su-74-05`

The synchronous handler wraps TcpStream in BufReader::lines(), parses scans, logs bad lines, and closes on disconnect.

fn handle(stream: TcpStream) wraps stream in BufReader::new(stream) and loops over reader.lines(). Each line is validated with parse_scan(&line) (using TrackingCode::parse from Module 8); Ok(scan) is converted with scan.to_owned() and passed to record(...), while Err(e) logs a warning with eprintln! and continues so one bad scanner cannot crash the server. When the client disconnects, lines() ends and dropping stream closes the TCP connection.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:28:52-03:29:09](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12531) · warning · `su-74-06`

The basic TCP handler trusts every line and lacks TLS, authentication, line-length limits, and read timeouts.

Because anyone on the network can connect and BufReader::lines() reads until newline, a single endless line can exhaust server memory. Before production deployment with real scanners, the server requires a trusted network or TLS encryption with authentication, a maximum line size limit, and read timeouts.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:29:09-03:29:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12549) · definition · `su-74-07`

std::sync::OnceLock enables a static global value initialized once at runtime and shared read-only across threads.

Read-only startup configuration (such as listen address and log_path) is unknown at compile time, so a plain static cannot hold it directly. static SETTINGS: OnceLock<Settings> = OnceLock::new(); starts empty, is populated once in main via SETTINGS.set(Settings::load()).unwrap(), and is read by worker threads via SETTINGS.get().unwrap(). Concurrent set() calls synchronize so one wins and others wait.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:29:41-03:29:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12581) · distinction · `su-74-08`

LazyLock (Rust 1.80) extends OnceLock (Rust 1.70) by running an initialization closure on first read.

While OnceLock requires an explicit set() call (introduced in Rust 1.70), LazyLock (introduced in Rust 1.80) holds a closure and automatically runs it the first time any thread reads the value.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:29:57-03:30:47](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12596) · reason · `su-74-09`

Thread-per-connection breaks down at thousands of mostly idle connections due to 2 MB stacks, OS limits, and context switching.

While 10 threads for 10 scanners is trivial, serving thousands of mostly idle web tracking connections via one thread per connection hits limits: each thread gets a ~2 MB stack by default (mostly reserved), the OS tracks and caps process thread counts, and switching across thousands of threads consumes real CPU time—meaning cost comes from waiting rather than work.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:30:47-03:31:07](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12647) · claim · `su-75-01`

Module 10 single-threaded smart pointers recap: Box, Rc, RefCell (runtime panic on invalid borrow), and Weak.

Summarizes earlier Module 10 lectures (outside this packet): Box puts recursive routes on the heap, Rc enables shared ownership across route plans, RefCell allows interior mutability where a broken borrow panics at runtime rather than failing at compile time, and Weak breaks reference cycles to prevent memory leaks.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Recap summary of earlier Module 10 lectures (Box/Rc/RefCell/Weak) outside the current section group.

### [03:31:07-03:31:14](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12666) · claim · `su-75-02`

Rc<T> cannot be moved across threads (error[E0277]) because it does not implement Send.

Passing an Rc<Van> clone into thread::spawn fails cargo check with error[E0277]: `Rc<Van>` cannot be sent between threads safely (= help: the trait `Send` is not implemented for `Rc<Van>`).

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:31:14-03:31:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12674) · claim · `su-75-03`

Module 10 concurrency recap: channels, thread::scope, Arc<Mutex<T>>, Arc<RwLock<T>>, AtomicU64, and fixed lock order.

Summarizes Module 10 concurrency tools: channels pass owned scans to a writer thread, thread::scope lets workers borrow local slices, Arc<Mutex<T>> and Arc<RwLock<T>> share mutable state with guards dropped automatically at scope end, AtomicU64 counts scans lock-free, and a fixed lock order prevents deadlocks.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Recap synthesis of Module 10 concurrency lectures; details for Sections 73-74 are covered in dedicated units.

### [03:31:33-03:31:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12692) · distinction · `su-75-04`

Rust prevents data races at compile time, while race conditions (event ordering) and deadlocks remain the developer's responsibility.

Recap key takeaway: Rust's Send/Sync and ownership rules eliminate data races, whereas logic-level race conditions (order of events) and deadlocks are not prevented by the compiler.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:31:40-03:31:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12700) · claim · `su-75-05`

Module 11 transitions parcels-server from thread-per-connection TCP to async Rust for thousands of concurrent connections.

Bridge statement connecting Module 10's synchronous TCP server to Module 11's async Rust architecture.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Forward-looking transition from Module 10 Recap into Module 11.

### [03:31:49-03:32:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12709) · definition · `su-76-01`

Async Rust handles many waiting jobs on a few threads via lazy Futures driven by the Tokio runtime.

Module 11 introduces async Rust—explaining what a Future is, why it does nothing until awaited, and how Tokio runs thousands of scanner connections as lightweight tasks on few threads.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Module 11 roadmap intro; Futures and Tokio are analyzed in detail in Sections 77 and 78.

### [03:32:05-03:32:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12724) · claim · `su-76-02`

Later Module 11 lectures cover common async mistakes, an Axum JSON tracking API, logging, timeouts, and graceful shutdown.

Roadmap preview (Lectures 57-59, outside this packet): three common async mistakes, building a parcel-tracking JSON API with Axum (Router::new().route("/track/{id}", get(track))), tracing_subscriber + TraceLayer, TimeoutLayer, and axum::serve(...).with_graceful_shutdown(stop()).await.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Forward roadmap preview of Lectures 57-59 not included in this section group.

### [03:32:25-03:32:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12745) · reason · `su-77-01`

A scanner thread spends almost an entire minute waiting for thin millisecond bursts of parsing and board updates.

On a one-minute timeline for a single scanner sending a line every few seconds, reading a line and updating the board takes milliseconds, while the OS thread remains occupied for the entire 60 seconds mostly idle waiting for the next line.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:32:58-03:33:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12777) · definition · `su-77-02`

Async Rust shares a few threads across many waiting jobs that yield when waiting and occupy only ~1 KB of state.

Instead of dedicating a 2 MB thread stack per connection, async jobs step aside whenever they must wait so the thread can run another ready job. Each parked waiting job only retains the memory needed to remember where it stopped (~1 KB shown on screen).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:33:15-03:33:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12794) · example · `su-77-03`

Rust writes async code with async fn and .await, while pure CPU helpers like parse_scan stay synchronous.

async fn handle_scanner(stream: TcpStream) marks the function asynchronous and awaits read_scan(&mut reader).await inside its loop, then calls the unchanged synchronous parse_scan(&line) function.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:33:39-03:34:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12819) · definition · `su-77-04`

Calling an async fn returns a lazy impl Future without running its body until it is awaited or polled.

async fn read_scan(r: &mut Reader) -> Option<String> really has signature fn read_scan(r: &mut Reader) -> impl Future<Output = Option<String>>. Futures are lazy values representing unexecuted work; nothing runs until something .awaits or polls them.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:34:02-03:34:22](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12842) · warning · `su-77-05`

Forgetting .await on a Future leaves work unexecuted and triggers Rust's unused Future compiler warning.

Calling read_scan(...) without .await does nothing; Rust warns that an unused implementer of Future must be used, with a note stating that futures do nothing unless you .await or poll them.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:34:22-03:34:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12862) · definition · `su-77-06`

.await asks a future for its result, continuing immediately if ready or suspending and yielding the thread if not.

When execution reaches .await, it checks the future: if ready, the function proceeds; if pending, the entire async function pauses at that point and gives its thread back to the runtime.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:34:34-03:34:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12874) · claim · `su-77-07`

The Rust compiler transforms each async fn into an enum state machine storing variables needed across .await points.

To pause and resume mid-function, the compiler builds a state machine (an enum with states like Start, Waiting, Done—one state per .await suspension point) holding only the local variables still needed after that suspension point.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:34:58-03:35:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12897) · definition · `su-77-08`

An async runtime (executor) drives futures via poll(), getting Ready or Pending, and uses a Waker to reschedule.

The executor calls poll() on each future to advance it. A future replies Ready with its output or Pending if still waiting; a Pending future is set aside while other futures are polled, and holds a Waker handle used to notify the runtime when it can make progress so the runtime polls it again.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:35:27-03:35:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12926) · claim · `su-77-09`

Rust's std includes the Future trait and async/.await keywords, deliberately leaving runtime selection to external crates.

std provides Future, async, and .await, with no built-in executor. Keeping the runtime out of std lets each project pick an appropriate runtime crate (such as tokio for servers, smol, or embassy for tiny OS-less embedded devices).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:35:49-03:36:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12949) · counterpoint · `su-77-10`

Async does not make CPU computation faster; a busy-calculating future holds its thread just like synchronous code.

Running CPU-bound work in an async future takes the same time as in a thread (e.g., 40 ms vs 40 ms) and monopolizes its worker thread without yielding. Async only helps when most elapsed time is spent waiting (like I/O).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:36:06-03:36:23](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12966) · claim · `su-78-01`

Tokio is the predominant async runtime for Rust servers, added via cargo add with the full feature.

Adding tokio to parcels-server with cargo add and enabling its full feature brings in async networking, timers, file I/O, and runtime support, though the underlying async concepts apply to any runtime.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:36:23-03:36:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12983) · example · `su-78-02`

main cannot be async directly (error E0752); #[tokio::main] generates a synchronous main that starts Tokio.

Writing async fn main directly fails cargo check with error E0752 (main function is not allowed to be async) because no runtime exists yet at program entry to poll it. Adding #[tokio::main] expands async fn main into a normal fn main that boots the Tokio runtime and drives the async body to completion.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:36:56-03:37:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13016) · example · `su-78-03`

Tokio scanner intake awaits TcpListener::accept and spawns lightweight tasks via tokio::spawn onto worker threads.

Using Tokio's TcpListener::bind("0.0.0.0:7878").await?, the accept loop runs let (socket, _) = listener.accept().await?; clones Arc(&board), and calls tokio::spawn(handle_scanner(socket, board)). A spawned task is a runtime-managed future much lighter than an OS thread; Tokio runs thousands of tasks across a handful of worker threads (defaulting to one per CPU core), switching tasks whenever one awaits.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:37:34-03:37:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13053) · example · `su-78-04`

Inside handle_scanner, Tokio's BufReader and AsyncBufReadExt provide async lines.next_line().await while parse_scan stays sync.

Using tokio::io::{AsyncBufReadExt, BufReader} and tokio::net::TcpStream, handle_scanner creates let mut lines = BufReader::new(socket).lines(); and loops with while let Ok(Some(line)) = lines.next_line().await. Pure computation parse_scan(&line) remains synchronous because it never waits.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:37:49-03:38:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13068) · qualification · `su-78-05`

Async adds function-coloring virality, a runtime dependency, and longer errors; prefer threads for small connection counts.

For a few dozen scanners, Module 10's synchronous thread-per-connection server is simpler and sufficient. Because any function calling .await must itself be async, async spreads upward through callers (main -> run_intake -> handle_scanner), introduces a runtime dependency, and lengthens compiler diagnostics—justified here only by needing to hold thousands of mostly idle connections.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:38:17-03:38:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13096) · claim · `su-78-06`

Futures passed to tokio::spawn must own their data (no local borrows) and implement Send.

tokio::spawn enforces two bounds: (1) a spawned task may outlive the spawning scope, so it cannot borrow main's local variables and must own its state (hence moving socket by value and cloning Arc(&board)); (2) the future must be Send because Tokio's multi-threaded work-stealing runtime may move the task across worker threads.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:38:40-03:39:04](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13119) · example · `su-78-07`

tokio::join! drives multiple independent futures concurrently on the same task and returns a tuple of all results.

At startup, let (parcels, scans) = tokio::join!(load_parcels(), load_scans()); reads parcels.json and scans.log concurrently on one task so one can progress while the other waits for disk I/O, returning both results as a tuple once both complete.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:39:04-03:39:28](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13144) · example · `su-78-08`

tokio::select! races multiple futures, executes the first branch to finish, and drops the losing futures.

handle_scanner uses tokio::select! to race lines.next_line() against sleep(Duration::from_secs(60)). Whichever future completes first wins and runs its arm while the other is dropped, allowing the handler to log "scanner went quiet" and close the connection after 60 seconds of silence.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:39:28-03:39:46](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13168) · example · `su-78-09`

timeout(duration, future).await wraps a future with a deadline, returning Ok(result) or Err(_elapsed).

For the common select-with-sleep timeout pattern, Tokio's timeout(quiet, lines.next_line()).await takes a Duration and a future, returning Ok(Ok(Some(line))) when a line arrives in time or Err(_elapsed) if the 60-second deadline expires.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:39:46-03:39:52](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13186) · claim · `su-78-10`

Sharing worker threads across thousands of async tasks introduces common async mistakes covered in the next lecture.

Bridge statement leading from Lecture 56 into Lecture 57 (Common Async Mistakes, outside this packet).

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Forward transition to Lecture 57 outside the current section group.

### [03:39:51-03:40:01](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13190) · claim · `su-01`

Async Rust compiles like ordinary Rust, and three common mistakes from sharing worker threads look valid on the page.

Slide 57 ('Three async mistakes') shows handle_scanner using std::fs::File::options().append(true).open(LOG)? and writeln!(log, "{line}")?, which passes cargo build cleanly despite blocking the worker.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:40:01-03:40:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13200) · warning · `su-02`

Calling blocking std functions or long CPU work inside an async task stalls the Tokio worker thread and every task queued on it without reporting an error.

Examples of blocking operations named: std::fs::File writes (e.g., appending to scans.log inside handle_scanner), std::thread::sleep, and long CPU calculations. On a slow disk, hundreds of scanner tasks queued behind the blocked worker stall silently.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:40:34-03:40:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13233) · recommendation · `su-03`

Fix blocking inside async tasks by switching to async equivalents when available or offloading blocking closures to tokio::task::spawn_blocking.

Async replacements shown include tokio::time::sleep and tokio::{fs::File, io::AsyncWriteExt} (File::options().append(true).open(LOG).await? and log.write_all(line.as_bytes()).await?). When no async API exists, spawn_blocking runs a closure on Tokio's separate blocking thread pool and returns a handle that can be awaited without holding a Tokio worker.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:40:58-03:41:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13257) · warning · `su-04`

Holding a std::sync lock guard alive across an .await causes cargo check to fail with 'future cannot be sent between threads safely'.

With Board as Arc<std::sync::RwLock<...>>, binding `let mut b = board.write().unwrap(); b.update(&scan);` and then calling `log_scan(&line).await?;` before `b` drops keeps the RwLockWriteGuard alive across the .await, triggering the Send error.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:41:21-03:41:44](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13281) · reason · `su-05`

A std lock guard is not Send (because some systems require unlocking on the locking thread) while tokio::spawn requires a Send future, and sleeping under a lock blocks all other tasks wanting it.

At an .await point, a task can pause on one Tokio worker and resume on a different worker thread, which would move the std guard to another thread where it cannot safely be released.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:41:44-03:41:55](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13303) · recommendation · `su-06`

Normally fix lock-across-await errors by scoping the std lock update inside its own { ... } block so the guard drops before the .await.

Placing the locked read/write inside braces drops the guard at the closing brace before any subsequent .await executes.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:41:55-03:42:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13315) · qualification · `su-07`

Use tokio::sync::Mutex or RwLock when a guard must cross an .await, but prefer std::sync::Mutex for short updates with no .await inside because it is cheaper.

Tokio's own locks (e.g., board.write().await) are awaited and produce Send guards that can cross .await. Tokio's documentation recommends std::sync::Mutex when no .await occurs inside the critical section.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:42:11-03:42:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13331) · definition · `su-08`

Dropping a future (when it loses a select! or a timeout expires) cancels it at the .await where it paused; subsequent code never runs and no error is reported.

Visualized as step 1 completing, pausing at .await, and 'code after it' never executing once the future is dropped.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:42:27-03:42:42](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13346) · example · `su-09`

Wrapping a two-step log write and board update in a timeout risks canceling between steps, leaving scans.log updated while the parcel board shows stale status.

If timeout expires after writing to scans.log and before updating the board, a customer querying the API sees an outdated parcel status.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:42:42-03:43:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13362) · recommendation · `su-10`

Keep multi-step state updates outside timeout, timing only cancel-safe waits; if running work as spawned tasks, track handles in a JoinSet rather than dropping JoinHandles.

Code shown: `let next = timeout(SIXTY, lines.next_line()); let Some(line) = next.await?? else { break };` followed by awaiting log_scan and board.write().await.update(&scan) outside the timeout. Alternatively, `tasks.spawn(save(line, scan, board.clone()));` in a JoinSet drained with `while let Some(res) = tasks.join_next().await { res??; }`, though two separate steps can still disagree if the process dies between them.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:43:17-03:43:30](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13397) · definition · `su-11`

Cancel-safe means dropping a future mid-way loses nothing; Tokio's docs mark cancel-safety per method, and lines.next_line() is cancel-safe.

Because BufReader::lines().next_line() is cancel-safe, wrapping it in a 60-second silence timeout does not lose partial buffered data.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:43:30-03:43:45](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13409) · definition · `su-12`

Pin is a wrapper promising a value will not move in memory so self-referential paused futures stay valid when polled; Tokio and Axum usually handle pinning for you.

Slide shows `let sleep = tokio::time::sleep(SIXTY); tokio::select! { _ = &mut sleep => {} }` failing with `error[E0277]: PhantomPinned cannot be unpinned` and `help: consider using the pin! macro`, alongside a memory layout of `state` at 0x50 pointed to by `ptr` at 0x70.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:43:45-03:43:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13424) · claim · `su-13`

While scanner intake uses TCP line protocols, customer phones query the parcel system over HTTP.

Bridges Lecture 57 (scanner intake async safety) to Lecture 58 (customer-facing HTTP API in Axum).

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:43:50-03:44:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13429) · definition · `su-14`

HTTP is the request-response protocol used by browsers and mobile apps: requests carry a method (such as GET) and path, and servers respond with a status code and body.

Example request shown: `GET /parcels/CXB-1042` (or `CXB-48213NY`) from a browser or mobile tracking app.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:44:15-03:44:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13455) · definition · `su-15`

Axum is a widely used Rust web framework built on Tokio where a Router maps HTTP methods and paths to async handler functions that turn requests into replies.

Diagram shows `GET /parcels/CXB-48213NY` -> Router (`GET /parcels/{code}`) -> `get_parcel` handler.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:44:31-03:44:47](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13470) · qualification · `su-16`

In current versions of Axum, dynamic path parameters in routes are written in curly braces, such as /parcels/{code}.

Curly braces mark the variable segment of the path (as opposed to older Axum colon syntax); routed to `get(get_parcel)`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:44:47-03:45:30](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13486) · example · `su-17`

Share the parcel map between the Axum API and scanner intake via Arc<AppState> containing a tokio::sync::RwLock<HashMap<TrackingCode, Parcel>> attached with .with_state(state).

Parcels load from parcels.json at startup. RwLock suits many concurrent customer readers and a single scanner-intake writer (which takes the write lock and calls advance_to). tokio::sync::RwLock yields the worker while waiting; std::sync::RwLock also works if no guard crosses .await.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:45:30-03:45:44](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13530) · definition · `su-18`

Axum handler arguments are extractors that pull pieces out of a request, such as State<Arc<AppState>> for shared state and Path<String> for URL path segments.

Signature shown: `async fn get_parcel(State(app): State<Arc<AppState>>, Path(code): Path<String>) -> Result<Json<ParcelView>, StatusCode>`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:45:44-03:46:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13543) · example · `su-19`

get_parcel validates the tracking code (mapping parse failure to 400 Bad Request), takes a read lock, and returns 404 Not Found if missing.

Code shown: `let code = TrackingCode::parse(&code).map_err(|_| StatusCode::BAD_REQUEST)?; let map = app.parcels.read().await; let p = map.get(&code).ok_or(StatusCode::NOT_FOUND)?;`. 400 indicates malformed caller input.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:46:08-03:46:43](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13568) · reason · `su-20`

Return a #[derive(Serialize)] ParcelView DTO wrapped in Json(...) rather than the stored Parcel struct so internal fields like weight_g do not leak or break API responses.

Parcel has code, city, status, and weight_g: u32; ParcelView exposes only code, city, and status. Axum's Json wrapper sets content-type: application/json and 200 OK, and Result<Json<ParcelView>, StatusCode> lets Axum convert either Ok or Err into an HTTP response.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:46:43-03:47:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13603) · example · `su-21`

Testing with curl verifies 200 OK JSON for known codes, 404 Not Found for valid unknown codes, and 400 Bad Request for unparseable codes, reflecting custom and enum Serde formats.

`curl -i localhost:8080/parcels/CXB-48213NY` -> `HTTP/1.1 200 OK`, `content-type: application/json`, `{"code":"CXB-48213NY","city":"Denver","status":{"Van":{"number":12}}}` (TrackingCode implements Serialize via s.collect_str(self); Status::Van { number: u32 } serializes as a nested object). `CXB-00000AA` -> `404 Not Found`; `HELLO` -> `400 Bad Request`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:47:16-03:47:47](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13635) · example · `su-22`

Run the scanner intake (port 7878) and Axum API (port 8080) sharing one AppState and await both with tokio::select! so either stopping terminates main with diagnostics.

Keeping intake's JoinHandle in `tokio::select! { r = intake => ..., r = serve => ... }` prevents the API from silently serving a stale parcel board if intake fails to bind or stops.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:47:49-03:48:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13668) · reason · `su-23`

Concurrent println! output from thousands of requests gets interleaved without context, so async Rust typically uses the tracing crate.

Terminal example shows mixed lines (`looking up CXB-2210`, `looking up CXB-1042`) with no way to correlate one customer's request.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:48:06-03:48:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13686) · definition · `su-24`

tracing separates recording structured events (macros like info!/warn! with key-value fields) and spans (named work units whose fields propagate to inner events) from subscribers that route output.

Code shown: `tracing_subscriber::fmt::init();` at the top of main, and inside get_parcel: `info!(code = %code, "looking up parcel");` and `warn!(code = %code, "no such parcel");`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:48:41-03:49:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13720) · definition · `su-25`

A Tower layer wraps every Axum handler before and after each request; tower-http's TraceLayer::new_for_http() opens a request span and logs status and duration at DEBUG level by default.

Added to Router via `.layer(TraceLayer::new_for_http())`; produces spans like `request{method=GET uri=/parcels/...}` and debug completion logs (`DEBUG finished 200`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:49:05-03:49:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13745) · warning · `su-26`

tower-http's timeout layer returns 408 Request Timeout and drops slow handler futures (e.g., at 10s), which cancels them—so atomic multi-step work must stay out of cancelable timeouts.

Protects against slow disks or stuck locks hanging requests indefinitely, while reinforcing Lecture 57's cancellation rule.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:49:31-03:50:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13770) · definition · `su-27`

Graceful shutdown stops accepting new connections and lets in-flight requests finish before exiting, wired via axum::serve(...).with_graceful_shutdown(shutdown_signal()) awaiting tokio::signal::ctrl_c().

Without graceful shutdown, Ctrl+C cuts off active requests mid-flight. Once Tokio listens for ctrl_c(), pressing Ctrl+C resolves the future instead of killing the process immediately.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:50:05-03:50:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13804) · example · `su-28`

Coordinate shutdown across both Axum and the separate scanner intake using tokio_util::sync::CancellationToken so intake stops accepting and finishes active two-step scans before main exits.

When `main` returns, the Tokio runtime drops any remaining tasks. Canceling one CancellationToken notifies every cloned holder; `main` awaits `axum::serve(...).with_graceful_shutdown(...).await?` and then `intake.await??`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:50:38-03:50:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13838) · qualification · `su-29`

If intake drains before the last HTTP request finishes after Ctrl+C, main must still wait for axum::serve, whereas an intake exit without cancellation remains a failure.

Highlights why naive select! termination is insufficient during coordinated shutdown when one subsystem drains faster than the other.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:50:56-03:51:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13855) · example · `su-30`

Read the listening port from std::env::var("PORT"), defaulting to 8080 when missing, and fail fast at startup if PORT is set to a non-numeric value.

Code shown: `let port: u16 = match std::env::var("PORT") { Ok(p) => p.parse().expect("PORT must be a number"), Err(_) => 8080 };` bound via `TcpListener::bind(("0.0.0.0", port)).await?`. Failing on invalid PORT prevents typos from silently binding port 8080.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:51:31-03:51:52](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13890) · qualification · `su-31`

Even with tracing, 10s timeouts, graceful shutdown, and PORT configuration (leaving get_parcel unchanged), auth, TLS, rate limits, health checks, and a shutdown deadline are still missing.

Explicitly scopes what the server now achieves versus remaining production requirements.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:51:50-03:52:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13910) · claim · `su-32`

Async lets a few threads share waiting across connections: async fn returns a lazy Future compiled to a state machine polled by Tokio, with join/select/timeout composing futures.

Recaps that std provides no async runtime (hence Tokio) and nothing runs until awaited.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:52:21-03:52:47](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13941) · claim · `su-33`

Module 11 recap: avoid blocking workers (use spawn_blocking), never hold std lock guards across .await, handle dropped futures stopping at .await, and pair Axum (200/404/400) with tracing, timeouts, PORT config, and coordinated shutdown.

Summarizes the five Module 11 pillars: Futures, Tokio Tasks, Async Mistakes, Axum API, and Shutdown.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

## Relations

- `sh11-su-003` **answers** `sh11-su-002` — Defines smart pointers and Box to explain why Vec<Box<dyn Label>> uses Box.
- `sh11-su-005` **answers** `sh11-su-002` — Explains fixed-size fat-pointer representation enabling heterogeneous trait objects in Vec.
- `sh11-su-004` **explains** `sh11-su-003` — Details stack-to-heap ownership and drop semantics of Box::new.
- `sh11-su-007` **updates** `sh11-su-006` — Fixes recursive enum Route E0072 infinite-size error by wrapping Route in Box<Route>.
- `sh11-su-008` **exemplifies** `sh11-su-007` — Shows chained ownership and drop behavior on a two-stop Route.
- `sh11-su-009` **contrasts-with** `sh11-su-004` — Contrasts single-owner Box against the multi-owner morning/afternoon route problem.
- `sh11-su-010` **answers** `sh11-su-009` — Introduces Rc<T> and Rc::clone to solve shared ownership.
- `sh11-su-011` **exemplifies** `sh11-su-010` — Traces strong_count=3 and drop-to-zero behavior on the van plans.
- `sh11-su-012` **qualifies** `sh11-su-010` — Recommends Rc::clone(&x) syntax over x.clone() for code clarity.
- `sh11-su-013` **qualifies** `sh11-su-010` — States Rc's two compiler-enforced limits: immutable shared refs only and single-threaded only.
- `sh11-su-014` **exemplifies** `sh11-su-013` — Demonstrates E0594 when attempting to mutate through Rc.
- `sh11-su-015` **answers** `sh11-su-014` — Introduces RefCell<T> runtime borrow checking to allow mutation through shared references.
- `sh11-su-016` **explains** `sh11-su-015` — Explains Ref/RefMut borrow guards and active guard counting.
- `sh11-su-017` **exemplifies** `sh11-su-015` — Demonstrates Rc<RefCell<Van>> supporting sequential shared mutations.
- `sh11-su-018` **qualifies** `sh11-su-016` — Shows runtime panic when overlapping read/write guards break the rule and how drop()/try_borrow_mut() fix it.
- `sh11-su-019` **qualifies** `sh11-su-015` — Highlights the compile-time-to-runtime error trade-off of RefCell.
- `sh11-su-020` **contrasts-with** `sh11-su-015` — Contrasts Cell<T> (copy-in/out, no references, no panic) with RefCell<T>.
- `sh11-su-021` **qualifies** `sh11-su-010` — Illustrates how mutual Rc references create a reference cycle that leaks memory.
- `sh11-su-022` **explains** `sh11-su-021` — Clarifies that safe Rust stops use-after-free, not reference-cycle memory leaks.
- `sh11-su-023` **updates** `sh11-su-021` — Introduces Weak<T> (Rc::downgrade and upgrade) to break Rc reference cycles.
- `sh11-su-024` **supports** `sh11-su-023` — Gives the architectural rule: owning side uses Rc, back-pointer uses Weak; single-thread scope.
- `sh11-su-027` **exemplifies** `sh11-su-026` — Demonstrates spawning and joining three scanner threads.
- `sh11-su-028` **qualifies** `sh11-su-027` — Shows OS scheduling causes non-deterministic output order across runs.
- `sh11-su-029` **depends-on** `sh11-su-027` — Explains why thread::spawn closures require `move` (E0373 without it).
- `sh11-su-031` **exemplifies** `sh11-su-030` — Shows Rust preventing potential data races on Rc's non-atomic counter via E0277.
- `sh11-su-032` **explains** `sh11-su-031` — Explains Send and Sync marker traits and thread::spawn's Send + 'static bound behind E0277.
- `sh11-su-033` **qualifies** `sh11-su-030` — Distinguishes data races (prevented in safe Rust) from logical race conditions and deadlocks (still possible).
- `sh11-su-034` **answers** `sh11-su-031` — Proposes share-nothing message passing when Rc cannot be shared across threads.
- `sh11-su-036` **answers** `sh11-su-035` — Introduces mpsc::channel() to connect multiple scanner producers to one file-owning writer thread.
- `sh11-su-037` **qualifies** `sh11-su-036` — Explains why channel messages must own their data (Scan) instead of borrowing (ScanLine<'a>).
- `sh11-su-038` **exemplifies** `sh11-su-036` — Shows tx.clone() and move-on-send in scanner threads.
- `sh11-su-039` **exemplifies** `sh11-su-036` — Shows the writer thread receiving via `for scan in rx` and flushing BufWriter.
- `sh11-su-040` **qualifies** `sh11-su-039` — Warns that keeping the original tx in main prevents the rx loop from ever ending.
- `sh11-su-041` **qualifies** `sh11-su-038` — Shows handling Err from tx.send when the receiver is dropped.
- `sh11-su-042` **contrasts-with** `sh11-su-036` — Contrasts unbounded mpsc::channel with bounded mpsc::sync_channel for backpressure.
- `sh11-su-044` **answers** `sh11-su-043` — Solves thread::spawn's inability to borrow local slices via std::thread::scope.
- `sh11-su-045` **qualifies** `sh11-su-044` — Warns that spawning threads for cheap work can be slower than sequential code; benchmark both.
- `sh11-su-046` **contrasts-with** `sh11-su-036` — Contrasts message-passing/read-splitting against shared mutable map access needed by the status board.
- `sh11-su-048` **answers** `sh11-su-047` — Introduces Arc<T> for thread-safe shared ownership of the status board.
- `sh11-su-048` **contrasts-with** `sh11-su-010` — Contrasts atomic Arc with single-threaded non-atomic Rc.
- `sh11-su-049` **updates** `sh11-su-048` — Adds Mutex<T> around HashMap inside Arc<Mutex<T>> to enable synchronized cross-thread mutation.
- `sh11-su-050` **explains** `sh11-su-049` — Explains .lock(), MutexGuard, and automatic unlock on drop.
- `sh11-su-051` **exemplifies** `sh11-su-050` — Shows three scanner threads locking and releasing the shared status board per scan.
- `sh11-su-052` **qualifies** `sh11-su-050` — Explains LockResult, Mutex poisoning on panic, and PoisonError::into_inner().
- `su-053` **exemplifies** `sh11-su-050` — Shows temporary MutexGuard dropping at the semicolon in single-statement reads.
- `su-054` **qualifies** `sh11-su-051` — Warns against holding a MutexGuard across slow disk I/O and shows scoping it tightly.
- `su-055` **qualifies** `sh11-su-050` — Warns against re-locking the same Mutex on one thread (deadlock or panic).
- `su-056` **leaves-unresolved** `sh11-su-049` — Highlights that Mutex blocks concurrent readers on read-heavy workloads, motivating RwLock beyond Lecture 52.
- `su-73-02` **answers** `su-73-01` — RwLock resolves Mutex's reader-serialization bottleneck by permitting concurrent readers.
- `su-73-03` **qualifies** `su-73-02` — Read and write acquisitions return LockResult because RwLock can be poisoned.
- `su-73-04` **exemplifies** `su-73-02` — Demonstrates RwLock on the parcel status board shared across clerks and scanners.
- `su-73-05` **qualifies** `su-73-02` — OS-dependent scheduling can allow continuous readers to starve a waiting writer.
- `su-73-06` **qualifies** `su-73-02` — RwLock is not always faster than Mutex when reads are very short.
- `su-73-08` **exemplifies** `su-73-07` — Shows AtomicU64 fetch_add and load calls with Ordering parameters.
- `su-73-09` **supports** `su-73-08` — Gives practical rules for selecting Ordering::Relaxed vs Ordering::SeqCst.
- `su-73-10` **qualifies** `su-73-09` — Clarifies that weak memory orderings remain memory-safe in Rust yet can still break logic.
- `su-73-12` **contrasts-with** `su-73-11` — Single-step fetch_add eliminates the lost-update race condition present in separate load-then-store.
- `su-73-14` **exemplifies** `su-73-13` — Illustrates a deadlock between correction and export threads locking board and log in opposite orders.
- `su-73-15` **qualifies** `su-73-13` — Notes that Rust's compiler neither prevents nor warns about deadlocks.
- `su-73-16` **answers** `su-73-14` — Enforcing a single global lock acquisition order prevents the board/log deadlock.
- `su-74-03` **qualifies** `su-74-02` — Distinguishes binding 0.0.0.0 for LAN/Wi-Fi clients from 127.0.0.1 for localhost only.
- `su-74-04` **explains** `su-74-01` — Explains how parcels-server accepts TCP connections using thread-per-connection.
- `su-74-05` **explains** `su-74-04` — Details per-connection line reading, parsing, error logging, and stream drop.
- `su-74-06` **raises** `su-74-05` — Identifies missing TLS/auth, unbounded line memory risk, and missing read timeouts in the basic handler.
- `su-74-08` **contrasts-with** `su-74-07` — Compares LazyLock's lazy closure initialization (Rust 1.80) with OnceLock's explicit set() (Rust 1.70).
- `su-74-09` **qualifies** `su-74-04` — Explains why 2 MB thread stacks and OS limits prevent thread-per-connection from scaling to thousands of idle connections.
- `su-75-02` **contrasts-with** `su-75-01` — Shows why single-threaded Rc fails to cross threads (not Send) compared to multi-threaded Arc.
- `su-75-04` **supports** `su-73-15` — Reiterates that Rust eliminates data races while race conditions and deadlocks remain the developer's responsibility.
- `su-77-01` **supports** `su-74-09` — Provides the single-scanner 60-second timeline showing why threads sit idle waiting.
- `su-77-02` **answers** `su-77-01` — Async tasks yield threads while waiting and retain only ~1 KB state.
- `su-77-03` **exemplifies** `su-77-02` — Shows async fn handle_scanner and .await syntax on the scanner handler.
- `su-77-04` **explains** `su-77-03` — Explains that async fn returns a lazy impl Future instead of executing eagerly.
- `su-77-05` **qualifies** `su-77-04` — Explains the compiler warning and silent no-op when forgetting .await on a Future.
- `su-77-06` **explains** `su-77-03` — Explains how .await polls a future and suspends if Pending.
- `su-77-07` **explains** `su-77-06` — Explains the compiler-generated enum state machine enabling suspension across .await.
- `su-77-08` **depends-on** `su-77-07` — State-machine futures require an executor/runtime calling poll() and a Waker to resume.
- `su-77-09` **qualifies** `su-77-08` — Notes that std lacks a runtime so projects select external crates like tokio, smol, or embassy.
- `su-77-10` **qualifies** `su-77-02` — Clarifies that async does not speed up CPU-bound computation and only helps I/O-bound waiting.
- `su-78-01` **exemplifies** `su-77-09` — Selects Tokio as the concrete runtime crate for parcels-server.
- `su-78-02` **explains** `su-78-01` — Shows #[tokio::main] initializing the runtime to resolve error E0752.
- `su-78-03` **updates** `su-74-04` — Replaces std thread-per-connection accept loop with async Tokio TcpListener and tokio::spawn.
- `su-78-04` **updates** `su-74-05` — Replaces blocking std::io::BufReader handler with Tokio's async BufReader and next_line().await.
- `su-78-05` **qualifies** `su-78-03` — Balances async scalability against async virality, dependency cost, and longer compiler errors.
- `su-78-06` **qualifies** `su-78-03` — Specifies 'static ownership and Send bounds required for futures passed to tokio::spawn.
- `su-78-07` **exemplifies** `su-78-01` — Demonstrates tokio::join! for concurrent startup file reads on a single task.
- `su-78-08` **exemplifies** `su-78-01` — Demonstrates tokio::select! to race line reads against a 60-second sleep timer.
- `su-78-09` **updates** `su-78-08` — Replaces manual select! + sleep(60s) with the more concise tokio::time::timeout helper.
- `su-78-09` **updates** `su-74-06` — Partially addresses the missing read-timeout gap from Lecture 54 with a 60s timeout on next_line().
- `su-03` **answers** `su-02` — Using async APIs or spawn_blocking resolves worker-thread blocking.
- `su-05` **explains** `su-04` — Explains why std lock guards are !Send and why holding them across .await fails tokio::spawn.
- `su-06` **answers** `su-04` — Scoping the std lock in braces drops the guard before the .await.
- `su-07` **qualifies** `su-06` — Specifies when to use tokio::sync locks instead of scoped std locks, while keeping std::sync::Mutex for short non-awaited updates.
- `su-09` **exemplifies** `su-08` — Two-step log-then-board-update wrapped in a timeout illustrates partial state from dropped futures.
- `su-10` **answers** `su-09` — Moving multi-step updates outside timeout and tracking spawned tasks in JoinSet fixes timeout truncation.
- `su-11` **supports** `su-10` — Cancel-safety of lines.next_line() justifies timing out only the socket read wait.
- `su-15` **depends-on** `su-14` — Axum routing and handlers implement HTTP request/response handling.
- `su-16` **qualifies** `su-15` — Notes curly-brace {code} parameter syntax applies to current Axum versions.
- `su-17` **exemplifies** `su-07` — AppState uses tokio::sync::RwLock (with std::sync::RwLock noted as valid if no guard crosses .await).
- `su-19` **exemplifies** `su-18` — get_parcel uses State and Path extractors to validate and look up parcels.
- `su-20` **explains** `su-19` — Explains why get_parcel returns ParcelView inside Json rather than raw Parcel.
- `su-21` **exemplifies** `su-20` — curl outputs confirm 200 JSON ParcelView, 404, and 400 behavior.
- `su-24` **answers** `su-23` — Structured tracing events and spans solve interleaved println! logs.
- `su-25` **supports** `su-24` — TraceLayer automatically creates per-request spans for tracing events.
- `su-26` **depends-on** `su-08` — Request timeout cancellation relies on the same dropped-future semantics explained in Lecture 57.
- `su-28` **updates** `su-27` — Extends Axum graceful shutdown to also drain scanner intake via CancellationToken.
- `su-29` **qualifies** `su-28` — Clarifies that main must still await axum::serve when intake finishes draining first.
- `su-31` **qualifies** `su-30` — Notes that even after tracing, timeouts, shutdown, and PORT env config, production features remain unimplemented.
- `m9-s5-u04` **explains** `sh11-su-025` — Module 10's concurrency section addresses the concurrent scanner workload previewed at the end of Module 9.
- `su-056` **answers** `su-73-02` — RwLock solves the reader-contention bottleneck of Arc<Mutex<T>> identified at the end of Module 10.
- `su-78-10` **answers** `su-01` — Lecture 56's closing preview of async pitfalls leads directly into Lecture 57's analysis of blocking workers, !Send guards, and cancellation.
- `su-74-05` **updates** `su-31` — Module 11 adds Axum HTTP, TraceLayer, TimeoutLayer, and CancellationToken shutdown while explicitly leaving TLS, auth, rate limits, health checks, and shutdown deadline unimplemented.
