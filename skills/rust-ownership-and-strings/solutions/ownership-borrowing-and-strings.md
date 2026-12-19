# Solutions & Scored Rubric: Ownership, Borrowing, and UTF-8 Strings

> **Disclosure policy (`after-attempt`):** Review these solutions and rubric **only after attempting** the prompts in [Exercises](../exercises/ownership-borrowing-and-strings.md) or explicitly requesting answers.

> **Grounding Note (Inference):** Answers below are grounded in the verified Module 3 demonstrations (`cargo check` diagnostics, memory-layout diagrams, and `cargo run` outputs); the 12-point rubric is an **author-synthesized grading aid** derived from those source outcomes.

---

## Solutions

### Exercise 1: Heap Growth & `String` Reallocation
- `String::from("CXB-1042")` creates a fixed-size stack header for `code` (`ptr: 0x7A10`, `len: 8`, `cap: 8`) pointing to the 8-byte heap allocation `"CXB-1042"`.
- Appending `"-EXP"` (4 bytes) exceeds `cap = 8`.
- `String` requests a larger heap block from the allocator, copies `"CXB-1042"` (plus `"-EXP"`), frees the old heap block, and updates `ptr`, `len`, and `cap` inside `code`'s fixed-size stack header.

---

### Exercise 2: Fixing `E0382` Without Blind `.clone()`
1. **Why it fails:** `String` does not implement `Copy`. Calling `load_van(code)` moves ownership of `code` into `load_van`'s parameter, which is dropped when `load_van` returns—so `println!("{}", code)` triggers `error[E0382]: borrow of moved value: code`.
2. **Idiomatic fix (borrow via `&str`):**
   ```rust
   fn load_van(code: &str) {
       println!("Loaded {}", code);
   }

   fn main() {
       let code = String::from("CXB-1042");
       load_van(&code);
       println!("{}", code);
   }
   ```
   *(Note: `code: &String` also compiles, though `&str` is preferred for read-only text parameters because it accepts both `&String` and string literals.)*

---

### Exercise 3: Deep Copy vs. Shared Borrow
1. **Independent `String` deep copy:**
   ```rust
   let code = String::from("CXB-1042-NYC");
   let van_code = code.clone();
   println!("{} {}", code, van_code);
   ```
   `code` and `van_code` have separate stack headers pointing to two independent 12-byte heap blocks, each dropped separately.
2. **Comparison with `u32`:** `let second = weight;` implicitly copies 4 stack bytes because `u32` implements `Copy` (no heap allocation to double-free).

---

### Exercise 4: `E0596` and `E0515`
1. **`print_label` (`error[E0596]: cannot borrow *tag as mutable, as it is behind a & reference`):**
   Either keep `print_label` read-only (`tag: &str` without `push_str`), or accept `&mut String` with a `let mut` owner:
   ```rust
   fn append_fragile(tag: &mut String) {
       tag.push_str(" FRAGILE");
       println!("Label: {}", tag);
   }
   ```
2. **`make_label` (`error[E0515]: cannot return reference to local variable label` and `error[E0106]: missing lifetime specifier`):**
   Return the owned `String` so ownership moves out to the caller instead of dangling:
   ```rust
   fn make_label() -> String {
       String::from("CXB-1042-NYC")
   }
   ```

---

### Exercise 5: Resolving `E0499` and `E0502` with NLL
- **Snippet A (`error[E0499]: cannot borrow note as mutable more than once at a time`):**
  Finish using `a` before creating `b` (NLL ends `a` at its last use):
  ```rust
  let mut note = String::from("Fragile");
  let a = &mut note;
  a.push_str(" B4");
  let b = &mut note;
  b.push_str(" B5");
  ```
- **Snippet B (`error[E0502]: cannot borrow weights as mutable because it is also borrowed as immutable`):**
  - **Hazard:** `weights.push(2300)` may reallocate `weights`'s heap buffer (e.g., `cap` 3 → 6) and free the old block while `first: &u32` still points into it.
  - **Fix 1 (copy out `Copy` value):**
    ```rust
    let mut weights = vec![1200, 800, 450];
    let first = weights[0];
    weights.push(2300);
    println!("{first}"); // prints 1200
    ```
  - **Fix 2 (finish read before write via NLL):**
    ```rust
    let mut weights = vec![1200, 800, 450];
    let first = &weights[0];
    println!("{first}");
    weights.push(2300);
    ```

---

### Exercise 6: Slicing, UTF-8, and Safe Methods
- **Snippet A:** Prints `CXB NY` (`firm` views bytes `0..3` `"CXB"`, `city` views `10..` `"NY"` with zero heap allocation).
- **Snippet B:** Prints `7 6` (`"Zürich"` is 7 UTF-8 bytes `5A C3 BC 72 69 63 68`, 6 Unicode characters).
- **Snippet C:** Panics at runtime with `byte index 2 is not a char boundary` because byte 2 sits in the middle of `'ü'` (`1..3`). Safe replacement using `.chars()`:
  ```rust
  let city = "Zürich";
  let prefix: String = city.chars().take(2).collect();
  ```
- **Snippet D:**
  ```rust
  let typed = " cxb-48213-ny \n";
  let code = typed.trim().to_uppercase();
  for part in code.split('-') {
      println!("{part}");
  }
  ```
  - **Return `&str` views (no allocation):** `.trim()`, `.split('-')`
  - **Return owned `String` (allocates):** `.to_uppercase()`, `format!(...)`

---

## Scored Rubric (12 Points Total — Inferred Assessment Guide)

| Criterion | 2 Points (Full) | 1 Point (Partial) | 0 Points |
| :--- | :--- | :--- | :--- |
| **1. Stack/Heap `String` Model (Ex 1)** | Explains `(ptr, len, cap)` on stack, heap buffer reallocation/free, and fixed stack header | Mentions heap growth without stack-header or old-block free detail | Confuses stack vs. heap placement |
| **2. Move & `E0382` Fix (Ex 2)** | Explains move + drop and borrows via `&str`/`&String` without `.clone()` | Fixes with `.clone()` or ownership return without noting borrow alternative | Leaves `E0382` unresolved |
| **3. `Copy` vs. `.clone()` (Ex 3)** | Uses `.clone()` with separate heap blocks and contrasts 4-byte stack `Copy` | Uses `.clone()` without contrasting stack-only `Copy` | Claims `String` is `Copy` |
| **4. `&T` & Dangling Refs (Ex 4)** | Correctly fixes both `E0596` and `E0515`/`E0106` (returns owned `String`) | Fixes one function or misses `E0515` dangling-pointer reason | Attempts to return `&label` |
| **5. `&mut` & NLL (`E0499`/`E0502`) (Ex 5)** | Fixes A via NLL and gives **both** B fixes (`Copy` out + print before push) with `Vec` reallocation explanation | Gives one fix for B or misses `Vec` reallocation hazard | Cannot resolve borrow overlap |
| **6. UTF-8 & String Methods (Ex 6)** | Predicts `CXB NY`, `7 6`, char-boundary panic on `'ü'`, and classifies `&str` vs. `String` returns | Correct outputs but misses `C3 BC` char-boundary reason or slice-vs-String split | Claims `.len()` returns `6` |

- **Pass threshold:** **10–12 / 12** with zero missed safety invariants (`E0515` dangling return, `E0502` reallocation hazard, UTF-8 char-boundary panic). Below 10, revisit the corresponding chapter and retry missed items before moving on.
