# Module 8 Practice Solutions and Scored Rubric [Inferred Solutions & Rubric]

> **Disclosure Policy:** Withhold these solutions until the learner has completed an attempt or explicitly asked to see the answers.  
> **Source Grounding Note:** Solutions are grounded directly in Module 8's compiler-diagnostic walkthroughs; the 10-point scoring rubric is an **inferred** assessment aid because the source video does not include graded rubrics.

## Exercise 1: Unbounded Generic Comparison (`E0369`) {#exercise-1}
- **Fix:**
  ```rust
  fn largest<T: PartialOrd + Copy>(items: &[T]) -> Option<T> {
      let mut best = *items.first()?;
      for &item in items {
          if item > best {
              best = item;
          }
      }
      Some(best)
  }
  ```
- **Why:** `PartialOrd` enables `item > best`, and `Copy` permits copying `T` out of the borrowed slice `&[T]`. Calling `largest(&parcels)` later fails at compile time with `error[E0277]` (`no implementation for Parcel > Parcel`).

## Exercise 2: Custom Trait-Bounded Function (`E0277`) {#exercise-2}
- **Fix:**
  ```rust
  fn print_all<T: Label>(items: &[T]) {
      for item in items {
          item.print_label();
      }
  }
  ```
- **Why:** Calling `print_all(&codes)` fails `cargo check` at the call site with `error[E0277]` stating the trait bound `TrackingCode: Label` is not satisfied.

## Exercise 3: Missing Lifetime Specifier (`E0106`) {#exercise-3}
- **Fix:**
  ```rust
  fn longer_code<'a>(a: &'a str, b: &'a str) -> &'a str {
      if a.len() >= b.len() { a } else { b }
  }
  ```
- **Why:** Rust checks calls using only function signatures (never function bodies) so internal refactors cannot break caller type checks. `'a` resolves to the **shorter** of `a` and `b`'s lifetimes.

## Exercise 4: Signature-Level `E0597` Across Scopes {#exercise-4}
- **Fix:**
  ```rust
  let full_read = String::from("CXB-48213-NY");
  {
      let cut_read = String::from("CXB-4");
      let kept = longer_code(&full_read, &cut_read);
      println!("{kept}");
  }
  ```
- **Why:** Even though `full_read` is longer at runtime, `longer_code<'a>` says the return value may borrow from either `a` or `b`, so both `full_read` and `cut_read` must remain alive wherever `kept` is used.

## Exercise 5: Escaping the `&'static str` Anti-Pattern {#exercise-5}
- **Fix:**
  ```rust
  fn parse_scan(line: &str) -> Option<ScanLine<'_>> { ... }
  ```
- **Why:** String literals live in the program binary (`&'static str`), making literal-only unit tests pass while every runtime `String` caller fails. Borrowed `ScanLine<'_>` works for in-loop processing (`search_one(&scan)`); retaining parsed records past the loop requires an owned struct with `String` fields.

## Scored Rubric (10 Points Total) [Inferred Rubric]
| Criterion | 2 Points (Strong) | 1 Point (Partial) | 0 Points (Incomplete) |
| :--- | :--- | :--- | :--- |
| **Generic Bounds (`Ex 1`)** | Uses exact `PartialOrd + Copy` on `largest<T>`, explains `E0369`, and predicts `E0277` on `&parcels`. | Compiles with extra unnecessary bounds or omits `E0277` call-site explanation. | Fails `cargo check` or leaves `E0369` unresolved. |
| **Trait Bounds (`Ex 2`)** | Writes `print_all<T: Label>(items: &[T])` and predicts `E0277` (`TrackingCode: Label` not satisfied). | Signature compiles (`<T: Label>` or `&[impl Label]`) without predicting `E0277` accurately. | Fails `cargo check` or omits `Label` bound. |
| **Lifetime Signature (`Ex 3`)** | Adds `<'a>` cleanly and explains signature-only checking + shorter lifetime rule. | Adds `'a` accurately without explaining signature-only checking. | Keeps `E0106` or adds `'static`. |
| **Scope & `E0597` (`Ex 4`)** | Moves usage inside `cut_read`'s block without cloning and contrasts runtime vs signature. | Fixes by cloning instead of adjusting scope. | Leaves `E0597` unresolved. |
| **`'static` Clarity (`Ex 5`)** | Restores `-> Option<ScanLine<'_>>` and explains literal binary storage vs runtime `String`. | Restores signature without explaining why unit test passed. | Retains `&'static str` parameter. |
