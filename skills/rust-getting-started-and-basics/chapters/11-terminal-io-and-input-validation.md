# Interactive Terminal I/O, `Result` Handling, and Type-Driven Input Validation

## Learning Objectives

- Import `std::io`, allocate a mutable `String` buffer, and read keyboard lines via `io::stdin().read_line(&mut weight)`.
- Explain why `read_line` and `.parse()` return a `Result` (`Ok` or `Err`), and contrast `.expect()` prototyping with a non-crashing `loop` + `match` retry loop.
- Use `.trim().parse()` with variable shadowing and type-driven `u32` parsing to reject invalid, negative, and decimal inputs automatically.

## Reading Keyboard Input with `std::io`

Terminal I/O lives in **`std::io`** inside the standard library (alongside `collections`, `env`, `net`, `fmt`, `thread`, `fs`, and `time`). Importing `use std::io;` lets your code refer to `io` directly:

```rust
use std::io;

let mut weight = String::new();
io::stdin()
    .read_line(&mut weight)
    .expect("Could not read input");
```

### How Each Piece Works

1. **`let mut weight = String::new();`** creates an empty, mutable, growable `String` buffer.
2. **`read_line(&mut weight)`** waits for the user to press Enter and **appends** their typed input (including the trailing newline `\n`) into `weight`.
3. **Mutable borrow preview (`&mut weight`):** Passing `&mut weight` lets `read_line` modify `weight` without taking ownership—this is called **borrowing** (covered in detail along with `String` internals in Module 3).
4. **`Result` and `.expect()`:** Because reading input can fail (`Err(io::Error)` vs. `Ok`), Rust requires you to handle the `Result`. Calling `.expect("Could not read input")` unwraps `Ok` or panics with that message. *(Qualification: `.expect()` is fine for a prototype; Module 5 introduces non-panicking error-handling patterns.)*

## Parsing Input: `.trim().parse()` and Shadowing

Because `read_line` appends a trailing `\n` (and users may type extra spaces), chain **`.trim().parse()`** and shadow the binding with an explicit numeric type annotation:

```rust
let weight: u32 = weight
    .trim()
    .parse()
    .expect("Please type a number");
```

- **Shadowing** reuses the name `weight` for the parsed `u32` value.
- **`: u32`** tells `.parse()` which numeric type to produce.
- **Panic on bad input:** `.parse()` also returns a `Result`. Typing `1200` succeeds, whereas typing `1.2 kg` with `.expect()` panics at runtime:
  ```text
  thread 'main' panicked at src/main.rs:8:10:
  Please type a number: ParseIntError { kind: InvalidDigit }
  ```

## Production Pattern: Retry Loop with `loop` + `match` + `break`

To avoid crashing on user typos, place reading and parsing inside a `loop`, match on `parse()`'s `Result`, return the valid number with `break`, or print a helpful hint and retry on `Err`:

```rust
let weight: u32 = loop {
    let mut input = String::new();
    io::stdin()
        .read_line(&mut input)
        .expect("Could not read input");

    match input.trim().parse() {
        Ok(num) => break num,
        Err(_) => println!("Please enter a whole number in grams."),
    }
};
```

### Type-Driven Input Validation

Choosing **`u32`** as the parsed target type automatically enforces domain constraints without extra `if` checks: both negative numbers (`-5`) and decimals (`1.2`) return `Err` from `.parse::<u32>()`, triggering the retry arm!

## Common Misconceptions

- **Misconception:** *"Calling `.parse()` without `.trim()` works fine after `read_line`."*
  **Correction:** `read_line` includes the trailing newline (`\n`), so `.trim()` is required before `.parse()` can convert the text to `u32`.
- **Misconception:** *"You need manual `if` checks after parsing `u32` to reject `-5` or `1.2`."*
  **Correction:** `u32` only accepts non-negative whole integers, so `.parse()` rejects both `-5` and `1.2` as `Err` automatically.

## Retrieval & Transfer Check

- **Retrieval prompt:** Why does `read_line` require `&mut weight` and `.trim()`, and what error kind does `.parse::<u32>()` panic with when given `"1.2 kg"` under `.expect()`?
- **Transfer prompt:** Adapt the retry loop pattern to accept parcel weights in whole grams and print an explanatory hint when an operator enters `"1.2 kg"` or `"-5"`.
