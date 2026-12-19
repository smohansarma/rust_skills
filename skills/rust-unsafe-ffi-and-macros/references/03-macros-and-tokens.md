# 03 — Token-Level Lexing and Hygienic `macro_rules!` Macros

> **Theme 3 of 4** (`rust-unsafe-ffi-and-macros` — Selected Thematic Curriculum)  
> **Covered semantic units:** `u-s2-02`, `u-s1-01`, `u-s1-02`, `u-s1-03`, `u-s1-04`, `u-s1-05`, `u-s1-06`, `u-s1-07`, `u-s1-08`, `u-s1-09`, `u-s1-10`, `u-s3-02`

---

## Learning Objectives

By the end of this lesson, you will be able to:

1. Explain why `macro_rules!` operates on **tokens** (produced during lexing) rather than compiled values, enabling macros to accept field names (`ident`) and types (`ty`).
2. Write multi-arm `macro_rules!` macros with top-to-bottom pattern matching, `compile_error!` guards for empty calls, `+` vs `*` repetitions, and double-brace `{{ ... }}` block expressions.
3. Explain **macro hygiene** and why local variables inside a macro expansion do not collide with identically named caller variables.
4. Use `expr`, `ident`, and `ty` fragment specifiers to author `field_line!` and `id_type!` macros, and read standard library macros such as `vec!`.
5. Inspect macro expansions with `cargo expand`, distinguish declarative (`macro_rules!`) from procedural macros, and decide when to prefer a regular function over a macro.

---

## 1. Why Macros Can Do What Functions Cannot: Tokens (`u-s2-02`)

Before `rustc` parses functions, checks types, or compiles expressions, it reads source text and **lexes** it into **tokens**—the smallest indivisible pieces of code (`u-s2-02`):

For example, the header:

```rust
fn price_for(weight: u32) -> u32 {
```

lexes into individual tokens: `fn`, `price_for`, `(`, `weight`, `:`, `u32`, `)`, `->`, `u32`, `{` (`u-s2-02`).

Because **`macro_rules!` operates at this token level before compilation** (`u-s2-02`, `u-s1-05`, `u-s3-02`), a macro can accept raw syntax elements—such as a struct field name or a type name—that an ordinary runtime function cannot receive as arguments.

---

## 2. Rewriting `macro_rules! label`: Multi-Arm Matching, `compile_error!`, and Double Braces

Earlier in the course, `label!` printed lines directly; for `parcels-printer::print_label(&text)`, the macro needs to build and return one formatted `String` (`u-s1-01`, `u-s1-02`):

```rust
macro_rules! label {
    () => { compile_error!("label! needs a line") };
    ($($line:expr),+) => {{
        let mut text = String::new();
        $( text.push_str(&format!("| {}\n", $line)); )+
        text
    }};
}
```

Key mechanics (`u-s1-01`, `u-s1-02`):
1. **Top-to-bottom arm matching (`u-s1-01`):** Just like `match`, `rustc` tests arms from top to bottom and picks the first matching pattern.
2. **Compile-time empty guard (`u-s1-01`):** Arm 1 `()` expands to `compile_error!("label! needs a line")`, halting compilation with a clear message before a blank label can ever reach a parcel.
3. **One-or-more repetition (`+` vs `*`) (`u-s1-02`):** `$($line:expr),+` matches **one or more** comma-separated expressions (`*` would match zero or more).
4. **Double braces `{{ ... }}` (`u-s1-02`):** The outer `{ ... }` delimits the macro arm; the inner `{ let mut text = String::new(); ... text }` forms a Rust **block expression** so the macro expands to a single expression evaluating to `text: String`.

---

## 3. Macro Hygiene: Why Local Variables Do Not Collide (`u-s1-03`)

Suppose a caller already has a variable named `text`:

```rust
fn main() {
    let text = "FRAGILE";
    let body = label!["CXB-1042", text];
}
```

Even though `label!` internally declares `let mut text = String::new();`, it compiles cleanly without shadowing or mutating the caller's `text` (`u-s1-03`). **`macro_rules!` is hygienic**: identifiers created inside a macro live in a distinct syntax context from identifiers at the call site (`u-s1-03`).

---

## 4. Fragment Specifiers: `expr`, `ident`, and `ty`

Each metavariable `$name:kind` specifies a **fragment specifier** after the colon (`u-s1-04`):

- **`expr`** — expressions such as `42`, `weight(p)`, or `format!(...)`
- **`ident`** — identifiers such as variable names, struct names, or field names (`parcel`, `city`, `VanId`)
- **`ty`** — types such as `u8` or `String`

### `field_line!` (`expr` + `ident`) (`u-s1-05`)

```rust
macro_rules! field_line {
    ($p:expr, $f:ident) => {
        format!("{}: {}", stringify!($f), $p.$f)
    };
}

fn print_city(parcel: &Parcel) {
    println!("{}", field_line!(parcel, city)); // prints: city: New York
}
```

`stringify!($f)` converts the field identifier token `city` into `"city"`, while `$p.$f` reads `parcel.city`—something a regular function cannot do because functions cannot accept bare field names (`u-s1-05`).

### `id_type!` (`ident` + `ty`) (`u-s1-06`)

```rust
macro_rules! id_type {
    ($name:ident, $inner:ty) => {
        #[derive(Debug, Clone, Copy)]
        #[derive(PartialEq, Eq, Hash)]
        struct $name($inner);
    };
}

id_type!(VanId, u8);
id_type!(ScannerId, u8);
```

Each call generates a distinct newtype struct with six derived traits, so passing a `ScannerId` where a `VanId` is expected is caught as a compile-time type error (`u-s1-06`).

---

## 5. Reading Standard Library Macros (`vec!`) and Inspecting with `cargo expand`

### Three-Arm Pattern in `vec!` (`u-s1-07`)

A simplified view of `alloc/src/macros.rs` shows the same multi-arm techniques in the standard library:

```rust
macro_rules! vec {
    () => ( Vec::new() );
    ($elem:expr; $n:expr) => ( from_elem($elem, $n) );
    ($($x:expr),+) => ( <[_]>::into_vec(Box::new([$($x),+])) );
}
```

1. `vec![]` -> `Vec::new()`
2. `vec![0; 5]` -> five copies of `0` via `from_elem`
3. `vec![1, 2, 3]` -> heap-allocated slice converted into a `Vec` (`u-s1-07`)

### Debugging Expansions with `cargo expand` (`u-s1-08`)

To view the Rust code produced after all macros expand, install and run `cargo expand`:

```bash
cargo install cargo-expand
cargo expand
```

`cargo expand` prints the post-expansion source formatted with `rustfmt` (`u-s1-08`).

---

## 6. Declarative vs. Procedural Macros, and When to Prefer Functions

### Declarative vs. Procedural Macros (`u-s1-09`)

- **Declarative macros (`macro_rules!`)** match token patterns inside the same crate.
- **Procedural macros** are Rust functions compiled in a **separate crate** that take a token stream as input and return generated code—such as `#[derive(Debug, Clone, Serialize)]` and attribute macros like `#[tokio::main]` (`u-s1-09`). Writing custom procedural macros is much less common (`u-s1-09`).

### Decision Rule: Prefer Regular Functions (`u-s1-10`, `u-s3-02`)

**Prefer regular functions** whenever arguments have fixed, known types (`u-s1-10`):
- Functions are type-checked at their **definition** and produce clear diagnostics pointing straight at user code (e.g., `price(2.4, "3.50")`).
- Macro type errors often point inside **expanded code**, making them harder to read (`u-s1-10`).

Reserve `macro_rules!` for cases only macros can handle (`u-s1-10`, `u-s3-02`):
1. **Variadic arguments** (any number of inputs, like `label!`)
2. **Identifiers or types as inputs** (`ident`, `ty`, like `field_line!` and `id_type!`)
3. **Generating whole items** such as `struct` definitions (`id_type!`)

---

## Retrieval & Transfer Prompts

### Retrieval Prompts

1. Why does `label!` use double braces `{{ ... }}` in its second arm? (`u-s1-02`)
2. Why does `let text = "FRAGILE"; label!["CXB-1042", text]` compile even though `label!` declares `let mut text = String::new();` internally? (`u-s1-03`)
3. Which fragment specifiers match `parcel.city`'s `city` name vs. `u8` vs. `format!(...)`? (`u-s1-04`, `u-s1-05`, `u-s1-06`)
4. Why does `rustc` give clearer error locations for a regular function than for a `macro_rules!` macro? (`u-s1-10`)

### Transfer Prompts

1. A teammate wants to write `macro_rules! add_cents { ($a:expr, $b:expr) => { $a + $b }; }`. Should this be a macro or a function, and why? (`u-s1-10`)
2. You want a macro `flag_type!(FlagName)` that defines `#[derive(Debug, Clone, Copy, PartialEq, Eq)] struct FlagName(bool);`. Which fragment specifier must `$FlagName` use, and how can you inspect the exact code it generates? (`u-s1-04`, `u-s1-06`, `u-s1-08`)
