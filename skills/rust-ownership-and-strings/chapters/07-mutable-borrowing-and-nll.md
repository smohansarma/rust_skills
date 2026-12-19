# Chapter 7: Mutable Borrowing (`&mut T`), `E0502`, and NLL

> **User job:** Mutate borrowed values safely with `&mut T`, enforce Rust's "many readers or one writer" invariant, and use Non-Lexical Lifetimes (NLL) to resolve `E0499` and `E0502`.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Declare and pass mutable references (`&mut T`) with matching `let mut` and `&mut` call-site markers.
2. State the "many readers or one writer" rule and explain how it prevents both pointer invalidation (`Vec` reallocation) and multi-threaded data races.
3. Diagnose and resolve `E0499` (multiple mutable borrows) and `E0502` (overlapping read and write borrows).
4. Apply Non-Lexical Lifetimes (NLL): a borrow ends at its **last use**, not at the closing brace `}`.

---

## 1. Mutable References (`&mut T`)

**Mutable references** (`&mut T`) let a function temporarily modify a borrowed value without taking ownership:

```rust
fn add_shelf(note: &mut String) {
    note.push_str(" B4");
}

fn main() {
    let mut note = String::from("Fragile");
    add_shelf(&mut note);
    println!("{note}");
}
```

Two explicit requirements apply:
1. The owner variable must be declared mutable (`let mut note`).
2. The call site must explicitly write `&mut note`, signaling to anyone reading `main` that `add_shelf` can modify `note`.

---

## 2. The Strict Rule: "Many Readers or One Writer"

At any point in time, a value may have **either**:
- **Any number** of immutable (`&T`) references, **OR**
- **Exactly one** mutable (`&mut T`) reference,

**never both at once.**

### Error `E0499`: Two Active Mutable Borrows

Creating two mutable borrows and keeping both active triggers `E0499`:

```rust
let mut note = String::from("Fragile");
let a = &mut note; // first mutable borrow occurs here
let b = &mut note; // second mutable borrow occurs here
a.push_str(" B4"); // first borrow later used here
b.push_str(" B5");
```

Compiler error (`src/main.rs:4:13`):
```text
error[E0499]: cannot borrow `note` as mutable more than once at a time
```

---

## 3. Why Read + Write Overlap Fails: `E0502` and `Vec` Reallocation

![Two-frame diagram showing E0502 where weights.push(2300) reallocates the Vec heap buffer from cap 3 to cap 6 while first: &u32 still points to freed memory, followed by the two fixes: copy it out or print before you push](../assets/vec-reallocation-e0502-and-fixes.png)

Consider borrowing the first element of a `Vec<u32>` and pushing a new weight before reading `first`:

```rust
fn main() {
    let mut weights = vec![1200, 800, 450];
    let first = &weights[0];
    weights.push(2300);
    println!("{first}");
}
```

`cargo check` rejects this with:
```text
error[E0502]: cannot borrow `weights` as mutable because it is also borrowed as immutable
```

**Why `E0502` protects memory safety:**
- `Vec` stores its items in a contiguous heap block (`len: 3, cap: 3`).
- Calling `weights.push(2300)` requires `&mut weights` and may **reallocate** to a larger heap block (`len: 4, cap: 6`) and free the old 3-element block.
- Because `first: &u32` is still read on line 5 (`println!("{first}")`), allowing `push` on line 4 would leave `first` pointing into the freed 3-element heap block—a dangling pointer!

### Two Fixes for `E0502`

1. **Copy the `u32` value out** (since `u32` is `Copy`, no borrow remains active):
   ```rust
   let mut weights = vec![1200, 800, 450];
   let first = weights[0]; // copies u32, does not borrow weights
   weights.push(2300);
   println!("{first}");    // prints 1200
   ```
2. **Finish using the immutable borrow before the mutable borrow** ("print before you push"):
   ```rust
   let mut weights = vec![1200, 800, 450];
   let first = &weights[0];
   println!("{first}");    // last use of `first`
   weights.push(2300);     // safe: no active reader
   ```

---

## 4. Non-Lexical Lifetimes (NLL) & Data-Race Freedom

Why does the second fix ("print before you push") compile inside the same `{ }` block?
Because in Rust, **a borrow lasts only until its last use**, not until the closing curly brace. Whenever an immutable borrow's active lifetime finishes before a mutable borrow begins, reading and mutating in the same block compile cleanly.

### Compile-Time Prevention of Data Races

The same "many readers or one writer" invariant also eliminates **data races**—two threads accessing the same memory concurrently with at least one writing—at compile time in safe Rust (applied across threads in Module 10).

---

## Common Misconceptions

- **Misconception:** "Once I create `let r = &vec[0];`, `vec` stays locked until the closing `}` of the function."
  **Correction:** Borrow lifetimes end at their **last use** (NLL), so calling `println!("{r}");` before `vec.push(...)` ends `r`'s borrow immediately after `println!`.
- **Misconception:** "`E0502` is just an arbitrary compiler annoyance when I know the vector won't hurt my element."
  **Correction:** Because `Vec::push` can reallocate and free the old buffer, `E0502` directly prevents a real use-after-free dangling pointer.

---

## Practice Prompts

### Retrieval
1. What two syntax markers does Rust require to mutate a value via a helper function?
2. Explain the concrete heap hazard behind `error[E0502]` when calling `weights.push(2300)` while `first = &weights[0]` is still live.
3. When does a borrow end in Rust: at the closing brace `}` or at its last use?

### Transfer
- You hold `let r = &names[0];` on a `Vec<String>`, call `names.push(String::from("Zürich"));`, and then call `println!("{r}");`. Why does `copy it out` with `let r = names[0];` fail here (unlike `u32`), and how would you resolve it?
