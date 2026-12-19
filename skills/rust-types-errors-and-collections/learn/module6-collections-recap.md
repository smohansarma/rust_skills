# Module 6 Collections Checkpoint

Before moving into (or reviewing after) closures and iterators, lock in the five standard collection roles in the CXB Parcels depot:

| Collection | Primary Depot Role | Key Mechanism |
|---|---|---|
| `Vec<T>` | Default ordered parcel list | `.get(i)` -> `Option<&T>`, `Vec::with_capacity(n)` |
| `HashMap<K, V>` | Tracking-code lookup & frequency counts | Keys require `Eq + Hash`; `.entry(k).or_insert(0)` |
| `BTreeMap<K, V>` | City-sorted daily reports | Same API as `HashMap`, maintains sorted keys |
| `HashSet<T>` | Duplicate scan detection | `insert` returns `false` on duplicate keys |
| `VecDeque<T>` | FIFO sorting belt | Fast `push_back` and `pop_front` without shifting |
