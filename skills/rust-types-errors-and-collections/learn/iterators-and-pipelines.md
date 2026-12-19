# Iterators and Lazy Pipelines

## Learning Objectives
By the end of this lesson, you will be able to:
- Explain how iterators yield `Option<Item>` via `next()` and distinguish `.iter()`, `.iter_mut()`, and `.into_iter()`.
- Build declarative `filter` -> `map` -> `sum` / `collect` / `count` pipelines and explain pull-based laziness and zero-cost inlining.
- Apply core iterator combinators (`enumerate`, `zip`, `fold`, `find`, `position`, `any`, `all`, `chain`, `flat_map`, `take`, `skip`, `rev`, and `collect::<Result<Vec<_>, _>>()`).
- Debug iterator chains using `dbg!` and `.inspect()`, and fall back to a `for` loop when readability suffers.

---

## 1. Why Iterators? (`next()`, Borrow Forms, and Adapters)

Writing an imperative `for` loop that initializes `let mut total = 0;`, skips non-New-York parcels with `continue`, and mutates `total` spreads one declarative query across five lines.

An **iterator** yields items one at a time via `.next()`, returning `Option` (`Some(item)` or `None` when exhausted); `for` loops simply call `next()` until `None`.

### Three `Vec` Iteration Forms
Matching `for` loop syntax, a `Vec<T>` exposes three iterators:
- `.iter()` / `for p in &parcels` — yields `&T` (shared borrow)
- `.iter_mut()` / `for p in &mut parcels` — yields `&mut T` (mutable borrow)
- `.into_iter()` / `for p in parcels` — yields `T` (takes ownership and consumes the `Vec`)

### Adapters and the Core Depot Pipeline
**Iterator adapters** consume one iterator and return a new iterator that selects or transforms items:
- `filter` keeps items where a closure returns `true`.
- `map` transforms each item.

```rust
let total: u32 = parcels
    .iter()
    .filter(|p| p.city == "New York")
    .map(|p| p.weight_grams)
    .sum();
```

Declaring `total: u32` gives `sum()` the concrete numeric type it needs.

---

## 2. Pull-Based Laziness, `collect`, `count`, and Zero-Cost Abstraction

Iterator adapters are **lazy**: calling `filter` or `map` only describes the pipeline and performs **no work** until a terminal consumer (`sum`, `count`, `collect`, or a `for` loop) pulls items through.

![Conveyor diagram showing terminal sum pulling items backward through map and filter](../assets/iterator-pull-diagram.png)

### Key Consequences of Laziness
- **Unconsumed iterator warning:** Writing `parcels.iter().map(|p| println!("{}", p.city));` prints nothing and triggers a `cargo check` warning (`unused Map that must be used`). Use a `for` loop when the goal is side-effect printing.
- **No intermediate `Vec` allocations:** Each parcel travels all the way through `filter`, `map`, and `sum` one item at a time, avoiding temporary allocations between steps.
- **Zero-cost abstraction:** In release builds, the compiler inlines the known closures directly into a single loop matching hand-written loop machine code (explored deeper in Module 12).
- **`collect` and turbofish `::<>`:** Because `collect` can build many collection types, you must specify the target type either on the variable binding or with turbofish syntax:
  ```rust
  let new_york: Vec<&Parcel> = parcels.iter().filter(|p| p.city == "New York").collect();
  // or:
  let new_york = parcels.iter().filter(|p| p.city == "New York").collect::<Vec<&Parcel>>();
  ```
- **`count()`:** Terminal consumer that counts how many items reach the end of an iterator chain (e.g., parcels still in `Received` status).

---

## 3. Essential Iterator Methods for Daily Depot Reports

1. **`enumerate()`:** Pairs each item with its zero-based index `(i, item)` (add `1` for 1-based reports):
   ```rust
   fn print_list(parcels: &[Parcel]) {
       for (i, parcel) in parcels.iter().enumerate() {
           println!("{}. {}", i + 1, parcel.code.as_str());
       }
   }
   ```
2. **`zip(other)`:** Pairs items from two iterators in lockstep and stops as soon as the shorter iterator runs out:
   ```rust
   for (van, load) in vans.iter().zip(loads.iter()) {
       println!("Van {van}: {load} parcels");
   }
   ```
3. **`fold(init, |acc, item| ...)`:** Reduces an iterator to one result from an initial value and an accumulator closure (e.g., finding the heaviest parcel weight starting from `0`; `sum` and `count` could be built from `fold`).
4. **`find` vs. `position`:**
   - `find(|p| ...)` returns `Option<&T>` holding the **first matching item**.
   - `position(|p| ...)` returns `Option<usize>` holding that item's **index**.
5. **`any` and `all`:** `any` tests whether at least one item matches; `all` tests whether every item matches. Both **short-circuit** immediately (on the first `true` for `any`, or first `false` for `all`).
6. **`chain`:** Appends a second iterator onto the end of the first as one lazy stream (e.g., morning scans + afternoon scans) without allocating a merged `Vec`.
7. **`flat_map`:** Maps each item to an iterator/collection and flattens the results into one stream:
   ```rust
   let on_the_road = vans.iter().flat_map(|van| van.parcels.iter());
   ```
8. **`take(n)`, `skip(n)`, and `rev()`:** `take(n)` keeps the first `n` items, `skip(n)` skips the first `n` items, and `rev()` iterates backward (e.g., `.rev().take(3)` for the top 3 heaviest parcels after ascending sort).
9. **`collect` over `Result`:** Calling `.collect::<Result<Vec<Parcel>, ParcelError>>()` on an iterator of `Result` values returns `Ok(vec_of_parcels)` if all succeed, or **short-circuits on the first `Err`**—just like `?` over a list.

---

## 4. Debugging Chains and Knowing When to Use a `for` Loop

- **Debugging (`dbg!` and `.inspect()`):**
  - `dbg!(expr)` prints file, line, and value and returns the value transparently (great for spotting bugs like `limit_kg * 100` instead of `limit_kg * 1000`).
  - `.inspect(|x| ...)` sits between iterator steps to print items passing through; remove both once fixed.
- **Readability rule:** Format iterator chains one step per line. Both iterator chains and `for` loops are idiomatic Rust—fall back to a `for` loop whenever a chain would need comments for a reader to follow.

---

## Common Misconceptions
- **Misconception:** "Calling `.map(|p| log(p))` executes `log` for every item even without `.collect()`." -> **Reality:** Adapters are lazy; without a terminal consumer (`sum`, `count`, `collect`, `for`), zero items are processed and `cargo check` warns `unused Map`.
- **Misconception:** "`filter().map().sum()` allocates an intermediate `Vec` at each step." -> **Reality:** Items are pulled one at a time through the entire pipeline with no intermediate `Vec` allocations.

## Retrieval Prompts
1. What is the difference between `find` and `position`, and what do both return?
2. How does `collect` behave when applied to an iterator yielding `Result<Parcel, ParcelError>`?
3. When should you replace an iterator chain with a `for` loop?

## Transfer Prompts
1. Build a lazy iterator pipeline that scans all `vans`, flattens their parcels with `flat_map`, keeps only `Returned` parcels, and collects their codes into `Vec<&TrackingCode>`.
2. Add `.inspect(...)` between `.filter(...)` and `.map(...)` to trace why a report sum is lower than expected.
