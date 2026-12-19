# Practice Drills: Error Boundaries, State Transitions, and Lazy Iterators

> **Grounding Note (Inference):** These exercises are **inferred practice adaptations** grounded directly in the course's `E0004`, `TrackingCode::parse`, `Option::unwrap_or`, `Parcel::advance_to`, `?`, `ParcelError`, lazy iterator warning, and `collect::<Result<Vec<_>, _>>()` demonstrations.
>
> **Attempt First:** Complete all exercises and run `cargo check` before opening `practice/errors-and-iterators-drills-solutions.md`.

---

## Exercise 1: Exhaustiveness (`E0004`) and Private `TrackingCode::parse`
**Goal:** Experience compiler-guided enum refactoring and boundary validation.

1. Add a `Lost` variant to `ParcelStatus`, run `cargo check`, and fix every `error[E0004]` site in `status_line` and `is_final` without adding `_`.
2. Inside `mod tracking`, implement `TrackingCode::parse(text: &str) -> Result<TrackingCode, ParcelError>` enforcing 12 ASCII characters, `"CXB-"` prefix, `"-"` at byte `9..10`, 5 ASCII digits, and 2 uppercase ASCII letters.

### Progressive Hints
- **Hint 1:** Keep field `0` of `pub struct TrackingCode(String)` private so external code hits `E0603` if it tries to bypass `parse`.
- **Hint 2:** Check `!text.is_ascii() || text.len() != 12` before slicing `&text[4..9]` or `&text[10..]`.

---

## Exercise 2: `Option::unwrap_or`, `Parcel::advance_to`, `?`, and `ParcelError`
**Goal:** Handle missing slots, restrict transitions, and propagate structured errors cleanly.

1. Given `shelf: [Option<u32>; 4] = [Some(1250), Some(800), None, Some(2400)]`, sum total weight using `.unwrap_or(0)` instead of `.unwrap()`.
2. Implement `Parcel::advance_to(&mut self, next: ParcelStatus) -> Result<(), ParcelError>` matching `(&self.status, &next)` with an explicit `_` error arm for disallowed transitions.
3. Write `fn register(code: &str, weight: &str, city: &str) -> Result<Parcel, ParcelError>` using `?` for both `TrackingCode::parse(code)?` and `weight.trim().parse::<u32>()?` (via `impl From<ParseIntError> for ParcelError`).

### Progressive Hints
- **Hint 1:** Why is `_` appropriate in `advance_to`'s `(&self.status, &next)` match even though it is unsafe in `status_line`? Because every unlisted transition pair shares the single `Err(ParcelError::InvalidTransition { ... })` outcome.
- **Hint 2:** Implement `From<ParseIntError> for ParcelError` so `?` converts integer parse errors automatically.

---

## Exercise 3: Lazy Iterator Warning and `collect::<Result<Vec<Parcel>, ParcelError>>()`
**Goal:** Trigger and fix an unconsumed iterator warning, and batch-validate log entries.

1. Write `parcels.iter().map(|p| println!("{}", p.city));`, observe the `cargo check` warning (`unused Map that must be used`), and replace it with a `for` loop.
2. Given `raw_rows: &[(&str, &str, &str)]`, map each row through `register(c, w, city)` and collect into `Result<Vec<Parcel>, ParcelError>` so the first invalid row short-circuits and returns `Err`.

### Progressive Hints
- **Hint 1:** Iterators do zero work until consumed by `sum`, `count`, `collect`, or `for`.
- **Hint 2:** Annotate the result binding as `let batch: Result<Vec<Parcel>, ParcelError> = ... .collect();` (or use turbofish `.collect::<Result<Vec<Parcel>, ParcelError>>()`).

---

## Success Criteria
- Adding `ParcelStatus::Lost` produces zero `E0004` errors and no `_` fallback in single-enum matches.
- `TrackingCode::parse` rejects malformed input and `advance_to` rejects invalid transitions without mutating `self.status`.
- `register` compiles with `?` and `From<ParseIntError>`, and batch parsing short-circuits on the first `Err`.

## Retry Loop
1. Run `cargo check`.
2. Address one diagnostic (`E0004`, `E0277`, `E0603`, or `unused Map`) at a time.
3. Re-run `cargo check` until warning-free, then compare with `practice/errors-and-iterators-drills-solutions.md`.
