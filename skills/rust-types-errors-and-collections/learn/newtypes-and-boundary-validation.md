# Newtypes and Boundary Validation (`TrackingCode`)

## Learning Objectives
By the end of this lesson, you will be able to:
- Explain why raw `String` fields risk silent validation gaps and swapped arguments (`Parcel::new`).
- Define a single-field tuple struct newtype (`pub struct TrackingCode(String)`) that catches type swaps (`E0308`) at zero runtime memory cost.
- Enforce invariants via module privacy (`mod tracking`, `E0603`) so `TrackingCode::parse(&str) -> Result<Self, String>` is the only external constructor.
- Write panic-free downstream methods (`depot(&self) -> &str`) backed by boundary-validated invariants.

---

## 1. Why Plain `String` Fails as a Domain Identifier

Representing a structured tracking code like `"CXB-01042-NY"` as a plain `String` creates two structural hazards:
1. **Repeated checks and missed call sites:** Any `String` (including `""` or `"hello"`) fits a `String` field. Every function—`sort`, `load_van`, `print_label`—must either re-validate or trust callers; if `print_label` omits the check, invalid codes reach the printer.
2. **Swapped arguments compile silently:** When `Parcel::new` takes `code: String` and `city: String`, passing `(city, weight, code)` in the wrong order still type-checks and compiles.

---

## 2. The Newtype Pattern (`struct TrackingCode(String);`)

A **tuple struct** uses positional fields instead of named fields. Wrapping one underlying value in a tuple struct to give it distinct domain meaning is the **newtype pattern**:

```rust
struct TrackingCode(String);
```

- **Compile-time swap protection (`E0308`):** `TrackingCode` and `String` are distinct types to the compiler. Passing `city: String` where `TrackingCode` is expected fails `cargo check` with `error[E0308]: expected TrackingCode, found String` (along with `help: swap these arguments`).
- **Zero runtime memory overhead:** At runtime, `TrackingCode` has the exact same memory representation as `String`.

---

## 3. Enforcing Validity with Module Privacy (`E0603`) and `parse`

A newtype alone cannot prevent someone from writing `TrackingCode(String::from("bad"))` unless construction is restricted. Inside a `mod tracking` block, everything is private by default unless marked `pub`:

```rust
mod tracking {
    #[derive(Debug, Clone, PartialEq, Eq, Hash)]
    pub struct TrackingCode(String);

    impl TrackingCode {
        pub fn parse(text: &str) -> Result<TrackingCode, String> {
            if !text.is_ascii() || text.len() != 12 {
                return Err(String::from("Use 12 plain characters"));
            }
            if !text.starts_with("CXB-") || &text[9..10] != "-" {
                return Err(String::from("Expected CXB-NNNNN-CC format"));
            }
            for b in text[4..9].bytes() {
                if !b.is_ascii_digit() {
                    return Err(String::from("Middle 5 characters must be digits"));
                }
            }
            for b in text[10..].bytes() {
                if !b.is_ascii_uppercase() {
                    return Err(String::from("Depot code must be uppercase ASCII"));
                }
            }
            Ok(TrackingCode(String::from(text)))
        }

        pub fn depot(&self) -> &str {
            &self.0[10..]
        }

        pub fn as_str(&self) -> &str {
            &self.0
        }
    }
}
```

### How Privacy Guarantees Invariants
- Because `pub struct TrackingCode(String);` marks the struct `pub` while leaving field `0` private, external code cannot call `TrackingCode(...)` directly (`error[E0603]: tuple struct constructor is private`).
- `TrackingCode::parse` is therefore the **only** construction path outside `mod tracking`.
- **Panic-free downstream methods:** Because `parse` verified `text.is_ascii()` and `text.len() == 12`, `depot(&self)` can safely slice `&self.0[10..]` without ever panicking on a multi-byte UTF-8 boundary (unlike arbitrary text such as `"Zürich"`). Functions accepting `TrackingCode` never need to re-validate.

---

## 4. Validate Once at the Boundary

**Core rule:** Validate external input *once* at the system boundary (such as the parcel desk), and convert it into a type that can only hold valid values:
- On `Err(msg)`: re-prompt the user with the error message.
- On `Ok(code)`: construct `Parcel`, guaranteeing that deeper depot functions never see an invalid tracking code.

**Qualification on state ordering:** An enum restricts valid individual states, and a newtype restricts valid field values—but rules about *which state may follow which* belong in transition methods that encapsulate the status field (covered in [State Machine Transitions](state-machine-transitions.md)).

---

## Common Misconceptions
- **Misconception:** "Making `pub struct TrackingCode(pub String)` gives me newtype safety." -> **Reality:** Making field `0` `pub` lets any caller bypass `TrackingCode::parse` and construct invalid codes directly.
- **Misconception:** "Wrapping `String` in `TrackingCode` allocates an extra heap object." -> **Reality:** A tuple struct newtype adds zero runtime memory overhead over the wrapped `String`.

## Retrieval Prompts
1. What compiler error does `mod tracking` trigger if external code tries to construct `TrackingCode(String::from("bad"))` directly?
2. Why is `&self.0[10..]` in `TrackingCode::depot` guaranteed never to panic on a UTF-8 character boundary?
3. What error code catches swapped `city: String` and `code: TrackingCode` arguments in `Parcel::new`?

## Transfer Prompts
1. Apply the same private-field newtype pattern to a `DepotWeightGrams(u32)` type that enforces `1..=30_000` at parse time.
2. Explain how moving `TrackingCode::parse` to the HTTP/CLI boundary simplifies every internal sorting and labeling function.
