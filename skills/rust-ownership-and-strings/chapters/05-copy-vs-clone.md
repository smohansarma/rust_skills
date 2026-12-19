# Chapter 5: `Copy` vs. `.clone()`

> **User job:** Distinguish implicit `Copy` (stack-only byte duplication) from move semantics and explicit `.clone()` (deep heap duplication), and decide when `.clone()` is warranted versus borrowing.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Define the `Copy` rule and list the Rust types that implement `Copy` vs. why `String` cannot.
2. Trace what `.clone()` allocates on the stack and heap so two owners stay independent.
3. Apply the course's decision criteria for when `.clone()` is appropriate versus when to borrow instead.

---

## 1. Why Numbers Don't Move: The `Copy` Trait

Unlike `String`, numeric values like `u32` can be reused freely across expressions and reassignments:

```rust
fn main() {
    let weight: u32 = 1200;
    println!("Weight: {} g", weight);
    let price = weight * 3;
    println!("Label: {} g", weight);
}
```

And assigning to a second variable keeps both names valid:

```rust
fn main() {
    let weight: u32 = 1200;
    let second = weight;
    println!("{} {}", weight, second);
}
```

### When a Type Can Implement `Copy`

A type can implement `Copy` when **copying its stack bytes alone** is sufficient to produce a safe, complete, independent duplicate.

Types that are `Copy`:
- All numeric types (`u32`, `i32`, `f64`, etc.)
- `bool`
- `char`
- Plain (shared) references (`&T`)
- Tuples and arrays composed **solely** of `Copy` types (e.g., `(u32, bool)`, `[u32; 3]`)

For `let second = weight;` (`u32`), Rust simply copies 4 bytes on the stack, and there is no heap block to double-free.

### Why `String` Cannot Be `Copy`

`String` cannot implement `Copy` because duplicating only its 24-byte stack header (`ptr`, `len`, `cap`) would create **two owners of one heap block**. Therefore, plain assignment on `String` always **moves**.

---

## 2. Explicit Deep Copying with `.clone()`

`.clone()` performs a **deep copy**: it allocates a new heap block and copies all bytes of the data, producing two independent owners that are each dropped separately at scope exit.

```rust
fn main() {
    let code = String::from("CXB-1042-NYC");
    let van_code = code.clone();
    println!("{} {}", code, van_code);
}
```

In memory:
- `code` has its own stack header (`ptr`, `len: 12`, `cap: 12`) pointing to a 12-byte heap allocation `"CXB-1042-NYC"`.
- `van_code` has a separate stack header (`ptr`, `len: 12`, `cap: 12`) pointing to a **second, independent** 12-byte heap allocation `"CXB-1042-NYC"`.

### `Copy` vs. `.clone()` at a Glance

| Mechanism | Syntax | What Happens in Memory | Cost Visibility |
| :--- | :--- | :--- | :--- |
| **`Copy`** | Implicit (`let second = weight;`) | Quietly copies a few stack bytes | Quiet (cheap stack bytes) |
| **`.clone()`** | Explicit (`code.clone()`) | Allocates new heap block and copies all data | Loud in source code (can be costly) |

Cloning a 12-byte tracking code (`"CXB-1042-NYC"`) is negligible, whereas cloning a list of 100,000 parcels inside a loop has a major performance cost—which is why Rust forces `.clone()` to be explicit.

---

## 3. When to `.clone()` — and When Not To

Use `.clone()` when either condition holds:
1. **Two parts of the program each need their own independent copy** to keep or mutate independently.
2. **The value is small** (e.g., a 12-byte code), cloning makes the code noticeably simpler, and speed is non-critical.

> **Warning:** Do **not** sprinkle `.clone()` everywhere just to silence compiler errors (`E0382`). Usually the function did not need ownership at all—it only needed to **look** via a reference:

```rust
fn print_label(code: &String) {
    println!("Label: {}", code);
}

fn main() {
    let code = String::from("CXB-1042-NYC");
    print_label(&code);
    print_label(&code);
    println!("Log: {}", code);
}
```

---

## Common Misconceptions

- **Misconception:** "Any array or tuple is `Copy`."
  **Correction:** Only tuples and arrays composed **solely** of `Copy` types are `Copy`. An array or tuple containing a `String` moves on assignment.
- **Misconception:** "`.clone()` is always slow."
  **Correction:** Cloning a 12-byte string is cheap; the problem is **blindly** cloning large structures or cloning in loops when a read-only borrow works.

---

## Practice Prompts

### Retrieval
1. Why is `u32` `Copy` while `String` is not?
2. Which composite types (arrays, tuples) qualify for `Copy`?
3. What are the two valid situations for calling `.clone()`, and what anti-pattern should you avoid?

### Transfer
- You have a tuple `let parcel = (1200_u32, String::from("CXB-1042"));`. Does `let next = parcel;` copy or move, and why? How would that change if the tuple were `(1200_u32, true)`?
