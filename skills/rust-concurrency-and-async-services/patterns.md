# Shared Ownership, Synchronization & Global Initialization Patterns

## User Job

Select the minimal safe Rust pattern for shared state or one-time global configuration in multi-threaded services without over-synchronizing or introducing deadlocks.

## 1. Decision Matrix: `Arc<Mutex<T>>` vs. `Arc<RwLock<T>>` vs. `AtomicU64` vs. `OnceLock` / `LazyLock`

| Workload / State Shape | Recommended Pattern | Why It Fits | Key Caveat |
| :--- | :--- | :--- | :--- |
| Multi-owner shared ownership across threads (`Arc<T>`) | `Arc::new(val)` + `Arc::clone(&x)` | Atomic reference count safely moves handles across threads (`sh11-su-048`) | Slightly higher increment/decrement cost than `Rc`; still read-only without interior mutability |
| Balanced or write-heavy shared mutable state | `Arc<Mutex<T>>` | One thread at a time accesses `&mut T` (`sh11-su-049`); simple, often matches `RwLock` when reads are brief (`su-73-06`) | Serializes concurrent readers (`su-73-01`); holding a guard across slow I/O stalls other threads |
| Read-heavy shared map (e.g., parcel status board) | `Arc<RwLock<HashMap<...>>>` | Allows many concurrent `.read()` clerks or one exclusive `.write()` scanner (`su-73-02`, `su-73-04`) | Writer priority is OS-dependent; continuous readers can starve waiting writers (`su-73-05`) |
| Single independent numeric counter | `static SCANS: AtomicU64 = AtomicU64::new(0);` | Lock-free CPU atomic operations (`fetch_add`, `load`), no `Arc` wrapper needed (`su-73-07`) | Separate `load` + `store` loses updates; compound read-modify-write requires `fetch_add` |
| Read-only runtime startup config (`OnceLock`) | `static SETTINGS: OnceLock<Settings> = OnceLock::new();` | Populated once via `.set(...)` in `main` and read everywhere via `.get()` (Rust 1.70, `su-74-07`) | Requires explicit initialization call before workers read it |
| Read-only lazy runtime config (`LazyLock`) | `static SETTINGS: LazyLock<Settings> = LazyLock::new(\|\| ...);` | Runs initialization closure automatically on first read (Rust 1.80, `su-74-08`) | Same one-time write-once semantics; choose `OnceLock` if `main` must pass startup arguments explicitly |

## 2. One-Time Global Initialization (`OnceLock` and `LazyLock`)

Read-only startup configuration such as the server listen address and `log_path` is unknown at compile time, so a plain `static` cannot construct it directly.

### Explicit Startup Set with `std::sync::OnceLock` (Rust 1.70+)

```rust
use std::sync::OnceLock;

static SETTINGS: OnceLock<Settings> = OnceLock::new();

fn main() {
    SETTINGS.set(Settings::load()).unwrap();
    // Worker threads later call SETTINGS.get().unwrap()
}
```

- Starts empty and is initialized once at runtime.
- Concurrent `.set()` calls synchronize so one wins and others wait (`su-74-07`).

### Closure-Driven Initialization with `std::sync::LazyLock` (Rust 1.80+)

- `LazyLock` extends `OnceLock` by storing an initialization closure and running it automatically the first time any thread reads the static (`su-74-08`).
- Prefer `OnceLock` when `main` explicitly loads or parses startup settings at a deterministic point; prefer `LazyLock` when self-contained lazy initialization on first access is sufficient.

## 3. Global Lock Ordering Rule (Deadlock Prevention)

Rust's compiler prevents data races, **not** deadlocks (`su-73-15`). Whenever multiple locks exist (such as the parcel status board and a `Mutex<Vec<...>>` correction log):

1. Define one global lock acquisition order (e.g., always lock **board** before **correction log**).
2. Never acquire a second lock while holding another unless every thread follows that exact order (`su-73-16`).
3. Keep critical sections short: clone what you need and drop the guard before disk/network I/O.

## Validation & Recovery Checklist

- **Expected state**: Shared read-only configuration is set once; readers do not block each other on `RwLock` when reads dominate; counters update atomically via `fetch_add`; no thread acquires locks out of global order.
- **Recovery**: If `RwLock` exhibits writer starvation or brief-read overhead, benchmark `Mutex` vs `RwLock` (`su-73-06`). If two threads hang silently (`0 rows` exported), audit every lock acquisition site for cycle inversion and enforce a single global order (`su-73-14`, `su-73-16`).
