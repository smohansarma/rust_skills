# Quick Reference Cheatsheet: Types, Errors, Collections, and Iterators

## 1. Structs, `impl` Receivers, and Enums

| Construct | Syntax / Signature | Behavior |
|---|---|---|
| Immutable borrow method | `fn price_cents(&self) -> u32` | Reads fields; auto-borrowed at call site (`p.price_cents()`) |
| Mutable borrow method | `fn reweigh(&mut self, g: u32)` | Mutates in place; caller binding must be `mut` |
| Consuming method | `fn into_label(self) -> String` | Moves ownership; receiver cannot be used afterward |
| Associated function | `fn new(...) -> Self` | No `self`; called with `Parcel::new(...)` |
| Standard derives | `#[derive(Debug, Clone, PartialEq)]` | Enables `{:?}`, `.clone()`, and `==` / `!=` |
| Map key derives | `#[derive(Debug, Clone, PartialEq, Eq, Hash)]` | Required for `HashMap` / `HashSet` keys |

## 2. Pattern Matching Control Flow

- **`match`:** Exhaustive across all variants (`E0004` if any missed). Avoid `_` on enums you own; use `_` only where all remaining cases share one outcome (such as `advance_to`'s `(&self.status, &next)` pair table).
- **`if let`:** Concise single-pattern match (`if let ParcelStatus::Returned { reason } = &p.status { ... }`).
- **`let else`:** Binds variables in the outer scope; `else` block must diverge (`return`, `break`, etc.).
- **Guards & `@`:** `Variant { van } if *van > 5` (still needs unguarded fallback); `heavy @ 20_000..` binds the matched value.

## 3. Compiler Error Code Quick Lookup

| Error | Cause | Fix |
|---|---|---|
| `E0277` | Missing trait (`Debug`, `Display`, or `?` in non-`Result` `main`) | `#[derive(Debug)]`, `impl fmt::Display`, or `fn main() -> Result<(), E>` |
| `E0308` | Type mismatch (e.g., swapped `String` and `TrackingCode`) | Pass `TrackingCode` in the `code` position |
| `E0603` | Private tuple-struct constructor outside `mod` | Construct via `TrackingCode::parse(...)` |
| `E0004` | Non-exhaustive `match` after adding an enum variant | Add explicit arm for the new variant |
| `E0369` | Binary op directly on `Option<u32>` | Unwrap via `match`, `if let`, `unwrap_or`, `map`, or `?` |
| `E0599` | Missing `Eq` + `Hash` bounds on `HashMap` key | Add `#[derive(PartialEq, Eq, Hash)]` |
| `E0382` | Calling an `FnOnce` closure twice after moving a captured value | Borrow instead of moving, or call only once |

## 4. `Option<T>`, `Result<T, E>`, and `?`

- `Option<T>`: `Some(v)` / `None`; `Option<&T>` has `+0` bytes overhead.
- `Result<T, E>`: `Ok(v)` / `Err(e)`; `#[must_use]` warns if ignored.
- `?` on `Result`: unwraps `Ok(v)` or converts `Err` via `From` and returns early.
- `?` on `Option` inside `Result` function: convert first via `.ok_or(err)?`.

## 5. Collections, Closures, and Iterators

| Collection | Use When | Key API |
|---|---|---|
| `Vec<T>` | Default ordered list | `push`, `pop`, `.get(i)`, `with_capacity(n)`, accept `&[T]` |
| `HashMap<K, V>` | Fast key lookup (unordered) | `insert`, `get(&k)`, `.entry(k).or_insert(0)` |
| `BTreeMap<K, V>` | Sorted keys required | Same as `HashMap`, deterministic sorted iteration |
| `HashSet<T>` | Deduplication / membership | `insert(item) -> bool` (`false` if duplicate) |
| `VecDeque<T>` | FIFO queue | `push_back`, `pop_front` |

![Three closure capture modes: is_heavy (read borrow), count_heavy (mutable borrow), and file_notes (owned move)](assets/closure-three-capture-kinds.png)

- **Closure traits:** `Fn` (reads `&`), `FnMut` (mutates `&mut`, requires `mut` binding), `FnOnce` (moves/consumes; runs once); `move || ...` forces ownership transfer.
- **Iterator pipeline:** `.iter()` (`&T`), `.iter_mut()` (`&mut T`), `.into_iter()` (`T`); lazy adapters (`filter`, `map`, `enumerate`, `zip`, `chain`, `flat_map`, `take`, `skip`, `rev`, `inspect`) require a terminal consumer (`sum`, `count`, `collect`, `fold`, `find`, `position`, `any`, `all`, or `for`).
- **Module 6 Synthesis:** Closures pass custom rules (reading, mutating, consuming, or `move`-owning captures), while lazy iterator chains drive readable, zero-allocation daily reports.
