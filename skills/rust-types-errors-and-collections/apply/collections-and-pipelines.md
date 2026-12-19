# Apply Playbook: Collections, Closures, and Reporting Pipelines

This operational playbook provides the working CXB Parcels in-memory storage, deduplication, sorting, and iterator reporting workflows.

---

## 1. Operational Playbook: Depot Collections & Daily Reports

### Step 1: Store and Index Parcels Safely
```rust
use std::collections::{BTreeMap, HashMap, HashSet, VecDeque};

// 1. Ordered parcel list (Vec)
let mut parcels: Vec<Parcel> = Vec::new();
parcels.push(first_parcel);
// Read safely by external index:
if let Some(p) = parcels.get(position) {
    println!("{}", p.code.as_str());
}
// Mutate in place:
for parcel in &mut parcels {
    parcel.weight_grams += 50;
}
```

### Step 2: Fast Key Lookup (`HashMap`), Sorted Counts (`BTreeMap`), Deduplication (`HashSet`), and FIFO Belt (`VecDeque`)
```rust
// Fast lookup by validated TrackingCode (requires Eq + Hash + PartialEq):
let mut by_code: HashMap<TrackingCode, Parcel> = HashMap::new();
by_code.insert(parcel.code.clone(), parcel);
let found: Option<&Parcel> = by_code.get(&target_code);

// Sorted city frequency report (BTreeMap keeps keys sorted):
let mut per_city: BTreeMap<String, u32> = BTreeMap::new();
for p in &parcels {
    *per_city.entry(p.city.clone()).or_insert(0) += 1;
}

// Composite duplicate scan filtering (HashSet):
#[derive(PartialEq, Eq, Hash)]
struct Scan {
    code: TrackingCode,
    event: String,
    scanner: String,
    time: String,
}
let mut seen: HashSet<Scan> = HashSet::new();
if seen.insert(scan) {
    // Process non-duplicate scan
}

// FIFO sorting belt (VecDeque):
let mut belt: VecDeque<Parcel> = VecDeque::new();
belt.push_back(incoming);
if let Some(next_parcel) = belt.pop_front() {
    // Route next_parcel
}
```

### Step 3: Sort with Closures and Run Lazy Iterator Reports
```rust
// Sort ascending by weight:
parcels.sort_by_key(|p| p.weight_grams);

// Total weight for New York:
let ny_total: u32 = parcels
    .iter()
    .filter(|p| p.city == "New York")
    .map(|p| p.weight_grams)
    .sum();

// Collect subset (with turbofish or type annotation):
let ny_parcels = parcels
    .iter()
    .filter(|p| p.city == "New York")
    .collect::<Vec<&Parcel>>();

// Numbered report, paired vans/loads, reduction, search, short-circuiting, flattening, batch parsing:
for (i, parcel) in parcels.iter().enumerate() {
    println!("{}. {}", i + 1, parcel.code.as_str());
}
for (van, load) in vans.iter().zip(loads.iter()) {
    println!("Van {van}: {load} parcels");
}
let heaviest = parcels.iter().fold(0u32, |max_w, p| max_w.max(p.weight_grams));
let first_heavy = parcels.iter().find(|p| p.weight_grams > 20_000);
let any_heavy = parcels.iter().any(|p| p.weight_grams > 20_000);
let combined = morning_scans.iter().chain(afternoon_scans.iter());
let on_road = vans.iter().flat_map(|van| van.parcels.iter());
let top3: Vec<&Parcel> = parcels.iter().rev().take(3).collect();
let parsed: Result<Vec<Parcel>, ParcelError> = raw_lines
    .iter()
    .map(|line| register(line.code, line.weight, line.city))
    .collect();
```

---

## 2. Expected State

- `parcels.get(i)` returns `None` rather than panicking on out-of-bounds clerk input.
- `BTreeMap` produces deterministic alphabetically sorted city totals across runs.
- `seen.insert(scan)` accepts unique `(code, event, scanner, time)` tuples and drops exact repeats.
- Iterator pipelines execute lazily with no intermediate `Vec` allocations until consumed.

## 3. Validation

- Run `cargo check` to ensure `TrackingCode` derives `PartialEq, Eq, Hash` (`E0599`), `collect` targets have explicit types, and no unconsumed iterator warnings appear (`unused Map`).
- Temporarily place `dbg!(...)` or `.inspect(|p| eprintln!("{p:?}"))` between pipeline stages if counts look wrong, then remove before committing.

## 4. Recovery

- **`error[E0599]` on `HashMap::insert`:** Derive `PartialEq, Eq, Hash` on the key struct.
- **Unconsumed iterator prints nothing:** Terminate side-effect printing with a `for` loop instead of `.map(...)`.
- **Non-deterministic key order in reports:** Switch `HashMap` to `BTreeMap`.
- **Wrong filtered count (e.g., `limit_kg * 100` vs `* 1000`):** Wrap suspect unit conversions in `dbg!(...)` or trace item-by-item with `.inspect(...)`.
