# Playbook: Borrow-Checker Error Recovery (`E0382`, `E0596`, `E0515`, `E0106`, `E0499`, `E0502`)

> **User job:** Diagnose and fix Module 3's ownership and borrowing compiler errors in `cargo check` using the exact rule, root cause, and idiomatic fix for each error code.

## Quick Diagnostic Workflow

1. Run `cargo check` and read the **error code** and **three span labels** (definition/type, first borrow or move site, conflicting reuse site).
2. Locate the matching error entry below.
3. Apply the minimal idiomatic fix (preferring borrowing over unnecessary `.clone()`), then re-run `cargo check`.

---

## 1. `E0382`: Borrow of Moved Value

- **Observed failure:**
  ```rust
  let code = String::from("CXB-1042");
  let sorted = code; // or load_van(code);
  println!("{}", code);
  ```
  `error[E0382]: borrow of moved value: code` — `String` does not implement `Copy`, so assignment or passing by value transfers ownership and invalidates `code`.
- **Why not blindly apply `.clone()`?** The compiler's `help: consider cloning` hint is only right when two parts genuinely need independent owned copies (or the value is small and clarity beats allocation).
- **Recovery options:**
  1. **Borrow instead of moving (preferred for read-only helpers):** Change `fn load_van(code: String)` to `fn load_van(code: &String)` (or `code: &str`) and call `load_van(&code)`.
  2. **Return ownership (only when needed):** `fn load_van(code: String) -> String { ... code }` and `let code = load_van(code);` (clumsy if repeated; prefer borrowing).
  3. **Explicit `.clone()` (when independent ownership is required):** `let van_code = code.clone();` for small values or when both owners mutate/store independently.
- **Validation:** `cargo check` passes cleanly; `cargo run` prints both values as expected.

---

## 2. `E0596`: Cannot Borrow `*tag` as Mutable Behind `&`

- **Observed failure:**
  ```rust
  fn print_label(tag: &String) {
      tag.push_str(" FRAGILE");
  }
  ```
  `error[E0596]: cannot borrow *tag as mutable, as it is behind a & reference`
- **Recovery:**
  - If mutation is **unintended**, remove the mutating call so `&T` remains read-only.
  - If mutation is **intended**, require both:
    1. Mutable owner binding: `let mut note = String::from("Fragile");`
    2. Mutable reference type and call-site marker: `fn add_shelf(note: &mut String)` and `add_shelf(&mut note);`.
- **Validation:** `cargo check` passes; `cargo run` reflects the mutated `String` (`Fragile B4`).

---

## 3. `E0515` & `E0106`: Returning a Reference to a Local Variable

- **Observed failure:**
  ```rust
  fn make_label() -> &String {
      let label = String::from("CXB-1042-NYC");
      &label
  }
  ```
  - `error[E0515]: cannot return reference to local variable label` (`label` drops when `make_label` exits, so `&label` would dangle).
  - `error[E0106]: missing lifetime specifier` (no reference inputs exist to tie the output lifetime to; full lifetimes are covered in Module 8).
- **Recovery:** Return the **owned `String`** instead of `&String`:
  ```rust
  fn make_label() -> String {
      String::from("CXB-1042-NYC")
  }
  ```
- **Validation:** `cargo check` compiles with no `E0515` or `E0106` error.

---

## 4. `E0499`: Multiple Active Mutable Borrows

- **Observed failure:**
  ```rust
  let mut note = String::from("Fragile");
  let a = &mut note;
  let b = &mut note;
  a.push_str(" B4");
  b.push_str(" B5");
  ```
  `error[E0499]: cannot borrow note as mutable more than once at a time` — violates "many readers or one writer."
- **Recovery:** Sequence the mutable borrows so the first `&mut` reaches its **last use** before the second `&mut` is created (or use `&mut note` directly at each step):
  ```rust
  let mut note = String::from("Fragile");
  let a = &mut note;
  a.push_str(" B4"); // last use of `a` (NLL ends borrow here)
  let b = &mut note;
  b.push_str(" B5");
  ```
- **Validation:** `cargo check` passes.

---

## 5. `E0502`: Mutable Borrow While Immutable Borrow Is Active

- **Observed failure:**
  ```rust
  let mut weights = vec![1200, 800, 450];
  let first = &weights[0];
  weights.push(2300);
  println!("{first}");
  ```
  `error[E0502]: cannot borrow weights as mutable because it is also borrowed as immutable` (`weights.push(2300)` may reallocate the `Vec` heap block and invalidate `first`).
- **Recovery (two verified patterns):**
  1. **Copy it out (for `Copy` elements like `u32`):**
     ```rust
     let first = weights[0];
     weights.push(2300);
     println!("{first}"); // prints 1200
     ```
  2. **Finish the read before mutating (NLL — borrow ends at last use):**
     ```rust
     let first = &weights[0];
     println!("{first}"); // last use of `first`
     weights.push(2300);
     ```
- **Validation:** `cargo check` passes and `cargo run` prints `1200` without risk of dangling pointers.
