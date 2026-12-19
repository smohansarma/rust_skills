# Practice Drills: Collections and Closure Sorting

> **Grounding Note (Inference):** These exercises are **inferred practice adaptations** grounded directly in the course's `Vec::get`, `HashMap` key trait bounds (`E0599`), and `Vec::sort_by_key` closure demonstrations.
>
> **Attempt First:** Complete both exercises and run `cargo check` / `cargo test` before opening `practice/collections-sorting-drills-solutions.md`.

---

## Exercise 1: Safe `Vec` Lookup and `HashMap` Key Indexing (`E0599`)
**Goal:** Avoid out-of-bounds panics on clerk input and fix missing `Hash`/`Eq` bounds.

1. Write `fn parcel_code_at(parcels: &[Parcel], index: usize) -> Option<&str>` using `.get(index)` instead of `parcels[index]`.
2. Create a `HashMap<TrackingCode, Parcel>` where `TrackingCode` initially derives only `#[derive(Debug, Clone)]`. Run `cargo check`, inspect `error[E0599]`, and add the missing traits.

### Progressive Hints
- **Hint 1:** `.get(index)` returns `Option<&Parcel>`, which you can transform with `.map(|p| p.code.as_str())`.
- **Hint 2:** `HashMap` keys require `PartialEq`, `Eq`, and `Hash` in `#[derive(...)]`.

---

## Exercise 2: Sort a Depot Load with a Closure (`Vec::sort_by_key`)
**Goal:** Pass a custom sorting rule to `Vec::sort_by_key` without mutating captured state.

1. Given `let mut parcels: Vec<Parcel> = todays_load();`, sort `parcels` in ascending order of `weight_grams` using `sort_by_key(|p| ...)`.
2. Explain why a read-only `Fn` closure satisfies `sort_by_key`'s `FnMut` parameter bound.

### Progressive Hints
- **Hint 1:** Closure parameters sit between vertical bars: `|p| p.weight_grams`.
- **Hint 2:** Any `Fn` closure can be called multiple times without mutating captured variables, so it also implements `FnMut`.

---

## Success Criteria
- `parcel_code_at` returns `None` on out-of-bounds indices without panicking.
- `HashMap<TrackingCode, Parcel>` compiles cleanly with `PartialEq, Eq, Hash`.
- `parcels.sort_by_key(|p| p.weight_grams)` orders weights from lightest to heaviest.

## Retry Loop
1. Run `cargo check`.
2. If `E0599` appears on `by_code.insert(...)`, inspect which trait bound (`Eq` or `Hash`) is missing on `TrackingCode`.
3. Re-run `cargo check` and `cargo test`, then compare with `practice/collections-sorting-drills-solutions.md`.
