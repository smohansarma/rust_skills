# Exercises: Ownership, Borrowing, and UTF-8 Strings

> **User job:** Practice diagnosing and fixing Module 3 compiler errors (`E0382`, `E0596`, `E0515`, `E0499`, `E0502`), memory-layout questions, and UTF-8 string hazards before checking solutions.

> **Grounding Note (Inference):** The source course demonstrates these compiler errors, code snippets, and runtime panics as worked examples rather than standalone graded prompts. The exercises, progressive hints, and retry loop below are **author-synthesized practice tasks** derived directly from those verified source demonstrations.

---

## Retry Loop & How to Use This Practice Set

1. **Attempt first:** Predict the compiler output (`cargo check`), runtime output, or panic—and write your corrected Rust code—without opening the solution file.
2. **Verify locally (optional):** Paste into a scratch `main.rs` and run `cargo check` / `cargo run`.
3. **Use progressive hints only if stuck:** Reveal **Hint 1** (diagnostic focus) before **Hint 2** (target pattern).
4. **Compare and retry:** Check your attempt against [Solutions & Scored Rubric](../solutions/ownership-borrowing-and-strings.md) **only after attempting** (or if you explicitly ask to skip ahead), then re-attempt any missed exercise from scratch until every success criterion passes.

---

## Exercise 1: Heap Growth & `String` Reallocation
**Task:** Trace what happens to `code` on the stack (`ptr`, `len`, `cap`) and on the heap when executing:
```rust
fn main() {
    let mut code = String::from("CXB-1042");
    code.push_str("-EXP");
}
```
Explain what changes when `push_str` exceeds `cap = 8`, and what stays fixed-size.

- **Success criteria:** Accurately identifies the 3 stack fields (`ptr`, `len`, `cap`), explains reallocation/copy/free of the old heap block, and notes that the stack header stays fixed-size.
- **Hint 1:** Look at whether `len` fits inside `cap = 8` after appending `"-EXP"` (4 more bytes).
- **Hint 2:** Reallocation allocates a new larger heap block, copies `"CXB-1042"`, frees the old block, and updates `ptr`, `len`, and `cap` on the stack.

---

## Exercise 2: Fixing `E0382` Without Blind `.clone()`
**Task:** The code below fails `cargo check` with `E0382`:
```rust
fn load_van(code: String) {
    println!("Loaded {}", code);
}

fn main() {
    let code = String::from("CXB-1042");
    load_van(code);
    println!("{}", code);
}
```
1. Explain why `cargo check` rejects line 8 even though `load_van` only prints `code`.
2. Rewrite `load_van` and its call site so `cargo check` passes **without** calling `.clone()` and without returning `String`.

- **Success criteria:** Correctly identifies move of `String` into `load_van` and scope drop on return; rewrites signature to borrow (`&str` or `&String`) and passes `&code`.
- **Hint 1:** `load_van` only reads `code`; it never needs to store or own it.
- **Hint 2:** Change the parameter type to `&str` (or `&String`) and pass `&code` at the call site.

---

## Exercise 3: Deep Copy vs. Shared Borrow (`Copy` & `.clone()`)
**Task:** You need two independent variables `code` and `van_code` starting from `let code = String::from("CXB-1042-NYC");` so both can be printed—and later modified independently—without `E0382`.
1. Write the statement that creates `van_code` with its own heap allocation.
2. Contrast what happens in memory with `let second = weight;` where `weight: u32 = 1200`.

- **Success criteria:** Uses `.clone()` for `String` (explaining separate stack headers and two 12-byte heap blocks) and contrasts with implicit 4-byte stack-only `Copy` on `u32`.
- **Hint 1:** `String` does not implement `Copy`, so `let van_code = code;` would move instead of copying.
- **Hint 2:** Use the explicit deep-copy method `.clone()` for `van_code`.

---

## Exercise 4: Read-Only `&T` (`E0596`) vs. Dangling Reference (`E0515`)
**Task:** Diagnose **both** broken functions below and rewrite each so `cargo check` passes:
```rust
fn print_label(tag: &String) {
    tag.push_str(" FRAGILE");
    println!("Label: {}", tag);
}

fn make_label() -> &String {
    let label = String::from("CXB-1042-NYC");
    &label
}
```

- **Success criteria:** Identifies `E0596` on `print_label` (fixes via `&mut String` + `let mut` or removing mutation) and `E0515`/`E0106` on `make_label` (fixes by returning owned `String`).
- **Hint 1:** Plain `&String` cannot mutate (`E0596`), and returning `&label` points to a local variable dropped at `}` (`E0515`).
- **Hint 2:** For `make_label`, change the return type to `String`; for `print_label`, either drop the mutation or use `tag: &mut String`.

---

## Exercise 5: Resolving `E0499` and `E0502` with NLL
**Task:** Both snippets fail `cargo check`. Name each error code, explain the underlying memory-safety hazard for Snippet B, and fix **both** snippets (give **two** distinct fixes for Snippet B):

**Snippet A:**
```rust
let mut note = String::from("Fragile");
let a = &mut note;
let b = &mut note;
a.push_str(" B4");
b.push_str(" B5");
```

**Snippet B:**
```rust
let mut weights = vec![1200, 800, 450];
let first = &weights[0];
weights.push(2300);
println!("{first}");
```

- **Success criteria:** Names `E0499` (A) and `E0502` (B); explains `Vec` reallocation dangling `first`; fixes A by ending `a` before creating `b`; fixes B via (1) `let first = weights[0];` (`Copy`) and (2) `println!("{first}");` before `weights.push(2300);` (NLL).
- **Hint 1:** Remember "many readers or one writer" and that a borrow ends at its **last use**.
- **Hint 2:** In Snippet B, `u32` is `Copy`, and printing `first` before `push` ends `first`'s borrow before mutation starts.

---

## Exercise 6: `String` Slicing, UTF-8 Counts, and Safe Parsing
**Task:** Predict the exact output or runtime failure of each snippet, then rewrite Snippet C safely without manual byte slicing:

**Snippet A:**
```rust
let code = String::from("CXBP-1042-NY");
let firm = &code[0..3];
let city = &code[10..];
println!("{firm} {city}");
```

**Snippet B:**
```rust
let city = "Zürich";
println!("{} {}", city.len(), city.chars().count());
```

**Snippet C:**
```rust
let city = "Zürich";
let prefix = &city[0..2]; // intended: first 2 letters
```

**Snippet D:** Normalize `" cxb-48213-ny \n"` with `.trim()`, `.to_uppercase()`, and `.split('-')`, and identify which calls return `&str` slices vs. an owned `String`.

- **Success criteria:** Predicts `"CXB NY"` (A), `7 6` (B), runtime char-boundary panic at byte index 2 cutting `'ü'` (`C3 BC`) (C), and writes the `.trim().to_uppercase()` + `.split('-')` pipeline distinguishing `&str` views from owned `String` (D).
- **Hint 1:** `'ü'` in `"Zürich"` uses 2 UTF-8 bytes (`C3` and `BC`) at indices `1..3`.
- **Hint 2:** Use `.chars().take(2)` (or standard pattern methods like `.trim()`, `.split('-')`, `.to_uppercase()`) instead of `&city[0..2]`.
