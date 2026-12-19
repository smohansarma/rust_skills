# Playbook: `String`, `&str`, and UTF-8 Text Safety

> **User job:** Apply Module 3's string API rules directly in day-to-day Rust code—picking `&str` vs. `String` in signatures, cleaning and parsing input safely, and avoiding UTF-8 panics.

## 1. Choosing String Types at Function Boundaries

Follow this operational rule whenever writing a function that handles text:

| Need | Parameter / Return Type | Example |
| :--- | :--- | :--- |
| Read text without mutating or storing | Parameter: `&str` | `fn print_label(code: &str)` |
| Take ownership to store in a struct/collection | Parameter: `String` | `fn new_parcel(code: String) -> Parcel { Parcel { code } }` |
| Construct and return new formatted text | Return: `String` | `fn label(city: &str) -> String { format!("Deliver to {city}") }` |
| Read a slice of `u32` (arrays or `Vec<u32>`) | Parameter: `&[u32]` | `fn total(weights: &[u32]) -> u32 { weights.iter().sum() }` |

**Why `&str` instead of `&String`?** `fn print_label(code: &str)` accepts both literals (`print_label("CXBP-1042-NY")`) and `&String` (`print_label(&code)`) via automatic slice conversion, whereas `&String` rejects literals.

---

## 2. Creating Mutable Strings & Borrowing Slices Safely

1. **From literal (`&str` in program binary) to growable `String`:**
   ```rust
   let name = "CxB Parcels"; // &str (immutable binary bytes)
   let mut label = String::from(name);
   let mut copy = name.to_string();
   ```
2. **Slicing ASCII tracking codes without allocating:**
   ```rust
   let code = String::from("CXBP-1042-NY");
   let firm = &code[0..3];   // &str view ("CXB")
   let city = &code[10..];   // &str view ("NY")
   println!("{firm} {city}");
   ```
   - **Borrow rule:** Do not move or mutate `code` while `firm` or `city` is still used.
   - **Bounds rule:** Out-of-bounds slice ranges panic at runtime; byte slicing is only safe on confirmed ASCII segments, not arbitrary Unicode text (e.g., `"Café"`).

---

## 3. Standard Text Processing Pipeline (No Manual Byte Indexing)

Prefer character- and pattern-safe methods over byte indexing (`city[0]` does not compile) or manual byte slicing (`&city[0..2]` panics on `"Zürich"` with `byte index 2 is not a char boundary`):

```rust
let typed = " cxb-48213-ny \n";
let code = typed.trim().to_uppercase();
for part in code.split('-') {
    println!("{part}");
}
```

### Method Behavior & Return Types

| Operation | Return Type | Effect |
| :--- | :--- | :--- |
| `.trim()` | `&str` | Strips outer whitespace/newlines without copying |
| `.starts_with(...)` / `.contains(...)` | `bool` | Pattern inspection |
| `.split('-')` | Iterator of `&str` | Yields dash-separated slices without allocating |
| `.parse::<u32>()` | `Result<u32, _>` | Parses numeric segment (e.g., `"48213"` → `u32`) |
| `.to_uppercase()` | `String` | Constructs a new owned uppercase `String` |
| `format!("{depot} depot, parcel {number}")` | `String` | Constructs new owned `String` (e.g., `"NY depot, parcel 48213"`) |

---

## 4. Expected State, Validation, and Recovery

- **Counting characters vs. bytes:**
  - Expected on `"Zürich"`: `city.len() == 7` (UTF-8 bytes `5A C3 BC 72 69 63 68`), `city.chars().count() == 6`.
  - **Qualification:** Even `.chars()` can differ from user-perceived letters for flags or combined accents; use a grapheme-cluster crate if editing text letter-by-letter.
- **Validation:** Run `cargo check` to confirm zero type/borrow mismatches (`&str` vs. `String`) and `cargo run` / `cargo test` with multi-byte inputs like `"Zürich"` or `"Café"` to confirm no `not a char boundary` panic occurs.
- **Recovery from panic (`byte index N is not a char boundary`) or `city[0]` compile error:** Replace manual index/slice syntax with `.trim()`, `.split(...)`, `.starts_with(...)`, `.contains(...)`, or `.chars()`.
