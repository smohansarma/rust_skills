# Decision Rules and Idiomatic Patterns

## 1. Making Illegal States Unrepresentable (`enum` vs. `String` / `bool`s)
- **Rule:** Never model mutually exclusive states with a raw `String` (typos compile silently) or multiple `bool` flags (contradictory combinations compile). Attach variant-specific data (`OutForDelivery { van: u8 }`, `Returned { reason: String }`) only to the variants where it exists.

## 2. Boundary Validation (`TrackingCode::parse`)
- **Rule:** Validate external input once at the system boundary (desk/CLI/API) and wrap it in a module-private tuple struct newtype (`pub struct TrackingCode(String);` inside `mod tracking`). Downstream functions accept `TrackingCode` and never re-validate or panic on UTF-8 slicing.

## 3. `match` vs. `if let` / `let else` and When to Use `_`
- **Rule:** Use `match` with every variant named explicitly when handling an enum you own so adding a new variant triggers `E0004` everywhere that needs updating. Use `if let` or `let else` when only one variant is relevant.
- **Exception for `_`:** A catch-all `_` arm *is* appropriate in a two-value state-transition table `match (&self.status, &next)` inside `Parcel::advance_to`, where every unlisted pair shares the single `"not allowed"` error outcome.

## 4. `panic!` vs. `Result`, and `unwrap` / `expect`
- **Rule:** Use `panic!` (or `.expect("invariant reason")`) only for bugs in your own code (broken invariants, off-by-one internal indexing). Use `Result<T, E>` for expected operational failures (bad input, invalid transition, missing files). Avoid `.unwrap()` on user-facing paths.

## 5. `thiserror` vs. `anyhow` Error Boundary Split
- **Rule:** Use `thiserror` in libraries for structured, matchable error enums (`Display`, `Error`, `From`), and `anyhow` in applications to propagate arbitrary errors with contextual notes.

![Ecosystem boundary placing thiserror in libraries and anyhow in applications](assets/thiserror-vs-anyhow-split.png)

## 6. Collection Selection Rule
- Default to **`Vec<T>`** for ordered items (take `&[T]` in read-only functions; use `.get(i)` for external indices).
- Use **`HashMap<K, V>`** for fast key lookup, **`BTreeMap<K, V>`** when sorted output order matters, **`HashSet<T>`** for uniqueness/deduplication, and **`VecDeque<T>`** for FIFO queues.

## 7. Iterator Chain vs. `for` Loop
- **Rule:** Format iterator chains one step per line (`filter`, `map`, `sum`). Use a `for` loop when printing side effects or whenever an iterator chain becomes complex enough to need explanatory comments.
