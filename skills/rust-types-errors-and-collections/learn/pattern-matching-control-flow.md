# Pattern Matching and Control Flow (`match`, `if let`, `let else`)

## Learning Objectives
By the end of this lesson, you will be able to:
- Write exhaustive `match` expressions over enums using `|` or-patterns and field destructuring.
- Match on references (`&ParcelStatus`) to borrow variant payloads instead of moving non-`Copy` values like `String`.
- Use compiler exhaustiveness (`E0004`) as a refactoring safety net by avoiding catch-all `_` arms on enums you own.
- Refine patterns with `if` match guards, `@` range bindings, struct `let` destructuring, `if let`, and `let else`.

---

## 1. Exhaustive `match` with Or-Patterns and Destructuring

To react cleanly to every `ParcelStatus` variant—for example, formatting a tracking page line—`match` checks each variant in turn:

```rust
fn status_line(status: &ParcelStatus) -> String {
    match status {
        ParcelStatus::Received | ParcelStatus::Sorted => {
            String::from("At the depot")
        }
        ParcelStatus::OutForDelivery { van } => {
            format!("Out on van {van}")
        }
        ParcelStatus::Delivered => String::from("Delivered"),
        ParcelStatus::Returned { reason } => {
            format!("Returned: {reason}")
        }
    }
}
```

Key mechanics demonstrated here:
- **Or-pattern (`|`):** A vertical bar joins multiple patterns so variants like `Received | Sorted` share one arm body.
- **Destructuring:** Patterns like `ParcelStatus::OutForDelivery { van }` and `ParcelStatus::Returned { reason }` check the variant and bind its inner fields into local variables for that arm.

---

## 2. Matching on a Reference (`&ParcelStatus`)

When you only need to read variant data, match on a reference (`&ParcelStatus`) rather than an owned value.

- Matching on `&ParcelStatus` binds `van: &u8` and `reason: &String`, leaving `status` intact inside the `Parcel`.
- Matching on an owned `ParcelStatus` would **move** the non-`Copy` `reason: String` out of the enum.

---

## 3. Compiler Exhaustiveness (`E0004`) vs. the `_` Catch-All Trap

If you add a new variant to `ParcelStatus` (such as `ParcelStatus::Lost`), running `cargo check` immediately fails with **`error[E0004]`**:

```text
error[E0004]: non-exhaustive patterns: `&ParcelStatus::Lost` not covered
```

The compiler flags every `match` site across the codebase (`status_line`, `is_final`, `label_color`), giving you a compiler-verified update checklist.

**Warning — avoid `_` on enums you own:** If `status_line` ended with `_ => String::from("At the depot")`, adding `ParcelStatus::Lost` would compile silently and display `"At the depot"` for a lost parcel. Naming every variant explicitly preserves `E0004` exhaustiveness protection.

---

## 4. Match Guards and `@` Bindings

### Match Guards (`if` Conditions)
A **match guard** adds an `if` condition after a pattern to refine when an arm matches:

```rust
ParcelStatus::OutForDelivery { van } if *van > 5 => {
    format!("On contractor van {van}")
}
ParcelStatus::OutForDelivery { van } => {
    format!("On depot van {van}")
}
```

Because `status` was matched by reference, `van` has type `&u8`, so `*van` dereferences it for comparison.

**Qualification:** The Rust compiler does **not** analyze guard expressions for exhaustiveness. Even if guards logically cover every possibility, an unguarded fallback arm (here, `ParcelStatus::OutForDelivery { van } => ...`) is still required for `match` to compile.

### `@` Bindings
The `@` operator tests a value against a pattern (such as an open range) while simultaneously binding the matched value to a variable:

```rust
fn handling_note(weight_grams: u32) -> String {
    match weight_grams {
        heavy @ 20_000.. => format!("Heavy: {heavy} g"),
        _ => String::from("Standard handling"),
    }
}
```

---

## 5. Struct Destructuring, `if let`, and `let else`

Patterns also work outside `match`:

- **Struct destructuring in `let`:** One `let` binding can extract selected fields out of a `Parcel` while `..` ignores all remaining fields:
  ```rust
  let Parcel { code, weight_grams, .. } = &parcel;
  ```
- **`if let` for a single variant:** When you only care about one pattern (optionally with an `else` branch), `if let` avoids writing out every other variant:
  ```rust
  if let ParcelStatus::Returned { reason } = &parcel.status {
      println!("Reason: {reason}");
  }
  ```
- **`let else` for flat early-exit paths:** `let else` binds pattern variables into the **enclosing scope** and requires the `else` block to diverge (such as `return`):
  ```rust
  let ParcelStatus::OutForDelivery { van } = &parcel.status else {
      println!("Not on a van");
      return;
  };
  println!("Dispatched on van {van}");
  ```
  The compiler enforces that the `else` block leaves the current path, keeping the main code flat without extra indentation.

### Choosing Between `match`, `if let`, and `let else`
- Use **`match`** when every variant matters so `cargo check` catches missing arms if the enum grows.
- Use **`if let`** or **`let else`** when only one specific variant is relevant to the operation.

---

## Common Misconceptions
- **Misconception:** "Adding `_ => ...` to a `match` on my own enum is harmless defensive coding." -> **Reality:** It disables `E0004` exhaustiveness checks when you add new variants later.
- **Misconception:** "Two guarded arms like `if *van > 5` and `if *van <= 5` satisfy the compiler's exhaustiveness check." -> **Reality:** The compiler ignores guard logic when checking exhaustiveness and requires an unguarded arm.

## Retrieval Prompts
1. Why does matching on `&ParcelStatus` bind `reason: &String` instead of moving the `String`?
2. What does `cargo check` enforce about the `else` block of a `let ... else { ... }` statement?
3. When should you prefer `match` over `if let` or `let else`?

## Transfer Prompts
1. Refactor a function that checks `if matches!(status, ParcelStatus::OutForDelivery { .. })` followed by an inner `match` into a single flat `let else` block.
2. Add a `HeldAtCustoms { fee_cents: u32 }` variant to `ParcelStatus` and trace which compiler errors guide your updates if no `_` arm is present.
