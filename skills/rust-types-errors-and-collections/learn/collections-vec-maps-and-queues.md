# Collections: `Vec`, `HashMap`, `BTreeMap`, `HashSet`, and `VecDeque`

## Learning Objectives
By the end of this lesson, you will be able to:
- Store dynamic lists in `Vec<T>`, iterate with `&vec`, `&mut vec`, or `vec`, accept `&[T]` slices in read-only functions, and choose `.get(i)` vs. `[i]`.
- Explain how `Vec` tracks `len` separately from `capacity` to amortize heap reallocations and when to use `Vec::with_capacity(n)`.
- Use `HashMap<K, V>` for constant-average-time key lookup (`E0599` for missing `Hash`/`Eq`), `.entry(key).or_insert(default)` for updates, and `BTreeMap` when sorted keys are required.
- Deduplicate composite items with `HashSet`, run FIFO queues with `VecDeque`, and select the right collection by access pattern.

---

## 1. From Single Parcels to Collections (`Vec<T>`)

*(Context: Module 6 scales the CXB Parcels depot from a single parcel to in-memory collections processed with closures and iterator chains.)*

Because the number of parcels registered in a morning is not fixed at compile time, fixed-length arrays cannot hold them. `Vec<T>` (vector) grows dynamically at runtime:

```rust
let mut parcels: Vec<Parcel> = Vec::new();
parcels.push(parcel);
println!("Count: {}", parcels.len());

// Or construct concisely when initial items are known:
let batch = vec![first, second, third];
```

### Safe Removal and Indexing
- **`pop()`:** Removes and returns the last element as `Option<T>` (`Some(item)` or `None` if empty) instead of crashing.
- **`[i]` vs. `.get(i)`:** Indexing `parcels[7]` on a length-3 `Vec` **panics** (`index out of bounds: the len is 3 but the index is 7`), whereas `parcels.get(position)` returns `Option<&T>` (`Some(&T)` or `None`).
  - **Rule:** Use `[i]` only when an out-of-bounds index can only be a program bug; use `.get(i)` whenever the index comes from external/clerk input.

### Loop Borrow Modes and Slice Parameters
- **`for` loop access modes:**
  - `for parcel in &parcels` borrows each `&Parcel` (read-only; **prefer this default**).
  - `for parcel in &mut parcels` borrows `&mut Parcel` to mutate in place (e.g., `parcel.weight_grams += 50;`).
  - `for parcel in parcels` moves each item out and **consumes** the `Vec` so it cannot be used afterward.
- **Accept `&[T]` in read-only functions:** Write `fn total_weight(parcels: &[Parcel]) -> u32` rather than `&Vec<Parcel>` so callers can pass a `Vec`, an array, or a subslice of either.

### Memory Growth (`len` vs. `capacity`) and `remove` Warning
- `Vec` stores elements contiguously on the heap, tracking `len` (stored items) separately from `capacity` (allocated slots). When `len` exceeds `capacity`, `Vec` reallocates to a substantially larger buffer and moves elements once; most pushes write into spare capacity. Use `Vec::with_capacity(n)` when approximate size is known upfront.
- **Warning on `Vec::remove(index)`:** Removing from the front or middle shifts every trailing element down by one slot, which becomes expensive on long lists (motivating `VecDeque`).
- **Limitation:** `Vec` supports fast positional access, but looking up a parcel by tracking code requires scanning up to $N$ elements—motivating `HashMap`.

---

## 2. Key-Value Lookup: `HashMap<K, V>` and `BTreeMap<K, V>`

`HashMap<K, V>` hashes keys to select slots directly, providing roughly constant average lookup time whether storing 10 pairs or 1,000,000.

### Key Trait Bounds (`Hash` + `Eq`, `E0599`)
`HashMap` keys must implement `Hash` and `Eq` (plus `PartialEq`). Trying to insert a `TrackingCode` that only derives `Debug` fails `cargo check` with **`error[E0599]`** (`insert` exists on `HashMap<TrackingCode, Parcel>` but trait bounds `TrackingCode: Eq` and `TrackingCode: Hash` are not satisfied):

```rust
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct TrackingCode(String);
```
(`Clone` lets callers insert `parcel.code.clone()`.)

### Lookup, Insertion, and `.entry().or_insert()`
- `by_code.get(&code)` returns `Option<&V>` (`None` when absent, `Some(parcel)` when found).
- `by_code.insert(code, parcel)` returns `Option<V>` (`None` for a new key, or `Some(old_value)` when replacing an existing key).
- **In-place updates with `entry`:**
  ```rust
  let mut per_city: HashMap<String, u32> = HashMap::new();
  *per_city.entry(parcel.city.clone()).or_insert(0) += 1;
  ```
  `entry` locates the slot or inserts `0` and returns `&mut u32`; prefix `*` dereferences it so `+= 1` updates the stored count directly.

### `HashMap` vs. `BTreeMap` Ordering
`HashMap` iteration order is **arbitrary and unstable across runs**—never rely on it. When sorted keys are required (such as a city-sorted daily report), use **`BTreeMap`**, which offers the same `insert`, `get`, and `entry` API while keeping keys ordered (trading slightly slower lookups for deterministic sorted order).

---

## 3. Specialized Collections: `HashSet` and `VecDeque`

- **`HashSet<T>` (uniqueness and membership):** Like a map of keys with no values; `seen.insert(item)` returns `false` if already present. Deriving `#[derive(PartialEq, Eq, Hash)]` on a composite struct such as:
  ```rust
  #[derive(PartialEq, Eq, Hash)]
  struct Scan {
      code: TrackingCode,
      event: String,
      scanner: String,
      time: String,
  }
  ```
  skips exact duplicates of all four fields while keeping legitimate repeat events at different scanners or times.
- **`VecDeque<T>` (FIFO double-ended queue):** Supports fast `push_back` and `pop_front` (e.g., a depot sorting belt), avoiding `Vec::remove(0)`'s shift cost.

---

## 4. Collection Selection Rule

- **Default to `Vec<T>`** for ordered lists.
- Choose **`HashMap<K, V>`** for fast key lookup.
- Choose **`BTreeMap<K, V>`** when sorted key order matters.
- Choose **`HashSet<T>`** for uniqueness / membership only.
- Choose **`VecDeque<T>`** for FIFO queue operations (`push_back` / `pop_front`).

Next step: passing custom sorting or checking rules to collection methods (`parcels.sort_by_key(our_rule)`) leads directly to **closures** in [Closures and Capture Modes](closures-and-capture-modes.md).

---

## Common Misconceptions
- **Misconception:** "`HashMap` iterates in insertion order." -> **Reality:** `HashMap` order is arbitrary and unstable across runs; use `BTreeMap` when sorted keys are needed.
- **Misconception:** "Read-only helpers should take `&Vec<Parcel>`." -> **Reality:** Take `&[Parcel]` so the function accepts `Vec`, arrays, and subslices alike.

## Retrieval Prompts
1. When should you use `parcels.get(i)` instead of `parcels[i]`?
2. Which derived traits fix `E0599` when using `TrackingCode` as a `HashMap` key?
3. Why does `VecDeque` outperform `Vec` for a FIFO parcel sorting belt?

## Transfer Prompts
1. Use `HashMap::entry` to group parcels into `HashMap<String, Vec<Parcel>>` keyed by destination city.
2. Model an idempotent scanner intake log using `HashSet<Scan>` where duplicate scans at the same scanner and timestamp are ignored.
