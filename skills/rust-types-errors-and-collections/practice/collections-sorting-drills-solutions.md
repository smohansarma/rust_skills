# Solutions & Scored Rubric: Collections and Sorting Drills (After-Attempt)

> **Disclosure:** Open this file **only after** attempting the exercises and verifying with `cargo check` / `cargo test`.

---

## Reference Solution: Exercise 1
```rust
use std::collections::HashMap;

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct TrackingCode(String);

fn parcel_code_at(parcels: &[Parcel], index: usize) -> Option<&str> {
    parcels.get(index).map(|p| p.code.as_str())
}

fn index_by_code(parcels: Vec<Parcel>) -> HashMap<TrackingCode, Parcel> {
    let mut by_code = HashMap::new();
    for parcel in parcels {
        by_code.insert(parcel.code.clone(), parcel);
    }
    by_code
}
```

## Reference Solution: Exercise 2
```rust
fn sort_by_weight(parcels: &mut Vec<Parcel>) {
    parcels.sort_by_key(|p| p.weight_grams);
}
```
- **Why `Fn` works for `FnMut`:** `sort_by_key` asks for `FnMut` so callers *may* mutate captured state if needed; any read-only `Fn` closure is also a valid `FnMut`.

---

## Scored Rubric (6 Points — Inference Adaptation)

| Criterion | Points | Evidence Check |
|---|---|---|
| Safe slice lookup with `.get(index)` | 2 | Takes `&[Parcel]` (not `&Vec<Parcel>`) and returns `Option` without `[index]` panic |
| `TrackingCode` key traits (`PartialEq, Eq, Hash`) | 2 | `HashMap<TrackingCode, Parcel>` compiles with zero `E0599` errors |
| Closure passed to `sort_by_key` | 2 | Uses `\|p\| p.weight_grams` and correctly explains `Fn` -> `FnMut` compatibility |
