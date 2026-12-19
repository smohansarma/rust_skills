# Chapter 9: UTF-8 Encoding, `.len()` vs. `.chars()`, and Safe String Methods

> **User job:** Handle international UTF-8 text without byte-index panics, distinguish `.len()` from `.chars().count()`, and pick safe standard string methods that return `&str` views vs. owned `String` values.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Explain variable-width UTF-8 storage (1–4 bytes per character) and why `.len()` differs from `.chars().count()`.
2. Explain why Rust forbids `city[0]` indexing and why mid-character byte slicing (`&city[0..2]` on `"Zürich"`) panics at runtime.
3. Distinguish Unicode scalar values (`.chars()`) from user-perceived grapheme clusters.
4. Use high-level string methods (`.trim()`, `.starts_with()`, `.contains()`, `.split()`, `.parse()`, `.to_uppercase()`, `format!`) and predict whether each returns a slice or an owned `String`.

---

## 1. UTF-8 Encoding & `.len()` vs. `.chars().count()`

Rust stores all text as **UTF-8**, encoding each Unicode character in **1 to 4 bytes**:
- ASCII letters and digits: **1 byte**
- `'ü'` (e.g., in `"Zürich"`): **2 bytes**
- Many Chinese/Japanese characters: **3 bytes**
- Emojis (such as a parcel box): **4 bytes**

![Code comparing city.len() and city.chars().count() on "Zürich" with UTF-8 hex bytes 5A, C3 BC, 72, 69, 63, 68 totaling 7 bytes](../assets/utf8-zurich-bytes-vs-chars.png)

Because UTF-8 is variable-width, **`.len()` counts UTF-8 bytes, not characters**. To count Unicode characters, use `.chars().count()`:

```rust
fn main() {
    let city = "Zürich";
    println!("{}", city.len());           // 7 bytes: 5A, C3 BC, 72, 69, 63, 68
    println!("{}", city.chars().count()); // 6 characters
}
```

### Qualification: `.chars()` vs. Grapheme Clusters

Even `.chars()` can differ from user-perceived letters because some symbols—such as flags or joined accented letters—combine multiple Unicode characters. For most general tasks `.chars()` is sufficient, while specialized crates handle grapheme-cluster editing letter-by-letter.

---

## 2. Why `city[0]` Fails to Compile and `&city[0..2]` Panics

1. **No direct indexing (`city[0]`):** Rust disallows indexing strings with `city[0]` because a single byte might be only part of a multi-byte character, forcing you to choose explicitly between bytes and `.chars()`.
2. **Mid-character byte slicing panics:** In `"Zürich"`, `'ü'` occupies bytes `1..3` (`C3` and `BC`). Writing `&city[0..2]` cuts right between byte `1` (`C3`) and byte `2` (`BC`), causing a **runtime panic**:
   ```text
   byte index 2 is not a char boundary
   ```
   The panic message reports the invalid byte index, the character, and its byte span.

---

## 3. Prefer Character- and Pattern-Safe String Methods

For everyday text handling, avoid manual byte slicing and prefer standard methods that operate safely on characters and patterns:

```rust
let typed = " cxb-48213-ny \n";
let code = typed.trim().to_uppercase();
for part in code.split('-') {
    println!("{part}");
}
```

- **`.trim()`** strips leading/trailing spaces and newlines, returning a `&str` slice without copying.
- **`.starts_with(...)`** and **`.contains(...)`** inspect text and return `bool`.
- **`.split('-')`** yields each segment safely without byte math.
- **`.parse::<u32>()`** converts a numeric segment such as `"48213"` into `u32`.

### Building New Strings: `.to_uppercase()` and `format!`

```rust
let depot = "NY";
let number = 48213;
let label = format!("{depot} depot, parcel {number}");
println!("{label}"); // prints "NY depot, parcel 48213"
```

### Method Return Types Mirror `&str` vs. `String`

Standard string methods directly reflect Rust's borrowed-vs-owned split:
- **View-only operations** (`.trim()`, `.split(...)`) return **`&str` slices** into the original text.
- **Text-building operations** (`.to_uppercase()`, `format!`) allocate and return an **owned `String`**.

---

## 4. Module 3 Synthesis: How It Powers All of CXB Parcels

Across every layer of CXB Parcels:
- **Stack vs. heap:** Fixed-size values live in per-call stack frames freed on return; growable data lives on the heap and must be explicitly returned.
- **Ownership, moves, `Copy`, `.clone()`:** Every value has one owner and is dropped at scope end; `String` moves on assignment/call (`E0382` if reused), numbers `Copy`, and `.clone()` deep-copies.
- **Borrowing, `Drop`, and strings:** Borrowing enforces many readers or one writer at compile time (preventing data races and dangling references without GC), `Drop` frees resources in reverse order, `String` owns text, `&str` views it, and `.len()` counts bytes.

Together, these compile-time rules eliminate whole classes of memory and concurrency bugs before tests even run—with zero runtime garbage-collection overhead.

---

## Common Misconceptions

- **Misconception:** "`\"Zürich\".len()` returns `6` because there are 6 letters."
  **Correction:** `.len()` returns `7` (UTF-8 byte count) because `'ü'` takes 2 bytes (`C3 BC`); use `.chars().count()` for `6`.
- **Misconception:** "`.to_uppercase()` modifies or slices the string in place like `.trim()`."
  **Correction:** `.trim()` returns a zero-copy `&str` slice, whereas `.to_uppercase()` must build and return a new owned `String` (for example, case folding can change byte length).

---

## Practice Prompts

### Retrieval
1. In `"Zürich"`, what do `city.len()` and `city.chars().count()` return, and why?
2. Why does `&city[0..2]` panic on `"Zürich"`?
3. Which of `.trim()`, `.split('-')`, `.to_uppercase()`, and `format!` return `&str` slices vs. an owned `String`?

### Transfer
- You receive `"  zürich-48213  \n"` from user input and want the uppercase city name and parsed `u32` parcel number without ever risking a UTF-8 char-boundary panic. Outline the exact chain of standard methods you would call.
