# Closures and Capture Modes (`Fn`, `FnMut`, `FnOnce`, `move`)

## Learning Objectives
By the end of this lesson, you will be able to:
- Write inline closures (`|...|`) with inferred or explicit types and pass them to methods like `Vec::sort_by_key` and `Option::map`.
- Contrast closures with nested `fn` items by explaining environment capture.
- Predict which capture mode Rust infers—`Fn` (immutable borrow), `FnMut` (mutable borrow + `mut` closure binding), or `FnOnce` (moves/consumes captured value, `E0382` on a second call).
- Use `move || ...` when a closure must own its captured environment (such as spawned threads).

---

## 1. Closure Syntax and `Vec::sort_by_key`

Closures let you pass custom rules directly as arguments to methods such as `Vec::sort_by_key` and `Option::map` (e.g., `slot.map(|weight| weight + 50)`).

A **closure** is an anonymous function whose parameters sit between vertical bars (`|...|`) followed by its body expression or block:

```rust
let mut parcels = todays_load();
parcels.sort_by_key(|p| p.weight_grams);
```

- **Type inference:** Closure parameter and return types are normally omitted and inferred from usage (e.g., `|p: &Parcel|` inferred by `rust-analyzer`), though explicit annotations (`|p: &Parcel| -> u32`) remain allowed.

---

## 2. Environment Capture vs. Nested `fn` Items

Unlike a nested `fn` item, a closure can **capture variables from its enclosing scope**:

```rust
let heavy_limit = 20_000;
// A nested `fn is_heavy(p: &Parcel) -> bool { p.weight_grams > heavy_limit }` CANNOT see `heavy_limit`!
let is_heavy = |p: &Parcel| p.weight_grams > heavy_limit;
```

---

## 3. Three Capture Modes: `Fn`, `FnMut`, `FnOnce`

Following Module 3 ownership rules, Rust automatically infers the **least-restrictive capture mode** needed:

1. **`Fn` (immutable borrow):** A closure that only reads a captured variable borrows it immutably (`is_heavy` borrows `&heavy_limit`).
2. **`FnMut` (mutable borrow):** A closure that modifies a captured variable borrows it mutably, and the variable holding the closure must itself be marked `mut`:
   ```rust
   let mut count = 0;
   let mut count_heavy = |p: &Parcel| {
       if p.weight_grams > heavy_limit {
           count += 1;
       }
   };
   for p in &parcels {
       count_heavy(p);
   }
   ```
   **Borrow-checker warning:** While `count_heavy` holds `&mut count`, Module 3's single-writer rule forbids any other code from reading or writing `count` until the closure's last use ends the borrow.
3. **`FnOnce` (consumes / moves):** A closure that moves a captured non-`Copy` value out of its environment takes ownership of it and can run **only once**; calling it a second time fails `cargo check` with **`error[E0382]`**:
   ```rust
   let notes = String::from("Van 7 late");
   let mut van_log = Vec::new();
   let file_notes = || van_log.push(notes);
   file_notes(); // Valid once; calling `file_notes()` again triggers E0382.
   ```

![Three closure capture modes: is_heavy (read borrow), count_heavy (mutable borrow), and file_notes (owned move)](../assets/closure-three-capture-kinds.png)

### Trait Compatibility Qualification
A method taking a closure specifies which trait bound it requires. `Vec::sort_by_key` asks for `FnMut`, and a read-only `Fn` closure satisfies an `FnMut` bound too because it can be called repeatedly without mutating anything.

---

## 4. Forcing Ownership with `move`

Writing `move` before the closure bars (`move || ...`) forces the closure to take **ownership** of everything it captures, even if the body only reads them:

```rust
let van = String::from("Van 7");
let show_van = move || println!("{van}");
show_van();
```

This is essential when a closure may outlive the stack frame that created it—most commonly when spawning a thread (Module 10) that continues running after the launching function returns.

**Bridge to Iterators:** Closures are most commonly used to supply per-step rules to lazy iterator chains over collections.

---

## Common Misconceptions
- **Misconception:** "Writing `move ||` makes a closure `FnOnce`." -> **Reality:** `move` controls *how variables enter the closure* (by ownership move rather than borrow). If the closure body only reads `van` (`println!("{van}")`), `show_van` can still implement `Fn` and be called multiple times.
- **Misconception:** "I can print `count` inside the loop while `count_heavy` is still being called." -> **Reality:** While `count_heavy` holds `&mut count`, no other read or write of `count` is allowed until after the closure's last use.

## Retrieval Prompts
1. Why can a closure access `heavy_limit` while a nested `fn` inside `main` cannot?
2. Why does `count_heavy` require `let mut count_heavy`, and why can `sort_by_key` (`FnMut`) accept an `Fn` closure?
3. What compiler error triggers if you call `file_notes()` twice after it moves `notes: String` into `van_log`?

## Transfer Prompts
1. Write a closure that sorts parcels by city name and verify whether it implements `Fn`, `FnMut`, or `FnOnce`.
2. Predict why a closure passed to `std::thread::spawn` requires `move` when referencing a local `String`.
