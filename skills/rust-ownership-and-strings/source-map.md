# Source map

Full chronological index of ideas, examples, caveats, predictions, and open questions from the source material.

## RUST Full Course in 4 Hours [FREE]

### [48:59-49:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2938) · claim · `u51-module-3-ownership-roadmap`

Module 3 previews Rust's ownership system: stack vs. heap storage, moves vs. copies/clones, borrowing (many readers or one writer), GC-free cleanup, and String vs. &str slices.

Visual frames preview stack frames (`label: 0x40`, `weight: 2.4`, `qty: 3`, `zone: 2`) pointing to heap allocations (`0x40 -> "CXB-1042"`), plus `let name: String = String::from("Emma"); let code: &str = "CXB-1042"; let part = &code[0..3]; let hi = "Grüße";`.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Forward-looking module roadmap; detailed instructional content begins in subsequent sections not in this packet.

### [49:37-49:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2977) · open-question · `u-13-01`

Module context framing: upcoming module covers Rust's two string types, slices, and handling text across languages.

Boundary transition into Module 3 / Lecture 13 noting that string types, slices, and multilingual text handling build on stack vs. heap memory.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Module framing transition into Lecture 13.

### [49:40-49:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2980) · claim · `u-13-02`

Every value in a running Rust program lives in memory, primarily in one of two areas: the stack or the heap.

Understanding whether a value lives on the stack or the heap makes ownership, moves, and strings straightforward to follow.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [49:51-50:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2991) · definition · `u-13-03`

The stack stores a function's own local values while it runs inside a dedicated memory block called a stack frame.

When a function starts, it receives a frame on top of the stack; when it calls another function, a new frame is pushed on top; when that callee returns, its frame is discarded and the caller resumes.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [49:56-50:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2996) · example · `u-13-04`

Calling price_for(1200) from main pushes a price_for frame onto the stack above main's frame (cents) and pops it on return.

Code on screen (`main.rs`): ```rust fn price_for(weight: u32) -> u32 { match weight { 0..=2000 => 450, _ => 820, } } fn main() { let cents = price_for(1200); println!("{cents}"); } ```

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [50:10-50:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3009) · analogy · `u-13-05`

The call stack behaves like a stack of trays: values are always pushed onto the top and popped from the top (LIFO).

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [50:15-50:19](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3014) · reason · `u-13-06`

The stack is very fast because there is no searching for free memory—the next free space is always right on top.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [50:19-50:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3018) · qualification · `u-13-07`

Stack rule: Rust must know the exact size of every stack value at compile time.

Slide title: 'One rule: a known size'.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [50:27-50:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3026) · example · `u-13-08`

Fixed-size primitive and array types live on the stack: u32 (4 bytes), bool (1 byte), and [u32; 3] (12 bytes).

Code on screen (`main.rs`): ```rust fn main() { let weight: u32 = 1200; let fragile: bool = true; let sizes: [u32; 3] = [30, 20, 15]; } ``` Transcript refers back to Module 2 values.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [50:41-50:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3041) · example · `u-13-09`

Values whose length is unknown at compile time or that grow at runtime—such as user input via io::stdin().read_line(&mut code)—must live on the heap.

Code on screen (`main.rs`): ```rust use std::io; fn main() { let mut code = String::new(); io::stdin().read_line(&mut code).expect("read failed"); } ``` Terminal shows tracking code input `CXB-1042-EXP` with unknown compile-time byte count (`? bytes`).

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [50:57-51:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3056) · definition · `u-13-10`

The heap is a large shared memory pool; an allocator finds a free block of the requested size and returns its address, called a pointer.

Visual diagram shows 3 steps: (1) `main` requests space for `code` from the `ALLOCATOR`, (2) the allocator locates a free block at `0x7A10`, and (3) returns the pointer `ptr: 0x7A10` to `code` on the stack.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [51:10-51:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3069) · distinction · `u-13-11`

Heap allocation is slower than stack allocation, and heap memory must be explicitly returned when finished.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [51:17-51:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3077) · claim · `u-13-12`

A String uses both memory areas: a fixed-size header on the stack holding pointer, length, and capacity, plus the character bytes on the heap.

Stack header fields: (1) pointer (`ptr`) to the heap buffer, (2) length (`len`: bytes currently in use), and (3) capacity (`cap`: total bytes allocated in the heap block). The text bytes themselves live on the heap.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [51:33-51:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3093) · example · `u-13-13`

In `let mut code = String::from("CXB-1042"); code.push_str("-EXP");`, `code` on the stack starts with ptr 0x7A10, len 8, cap 8, and reallocates on push_str when full.

Code on screen (`main.rs`): ```rust fn main() { let mut code = String::from("CXB-1042"); code.push_str("-EXP"); } ``` When `push_str` exceeds `cap` (8), `String` requests a larger heap block, copies the text bytes, frees the old block, and updates `ptr`—so the heap text grows while the stack header stays fixed-size.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [51:50-52:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3109) · distinction · `u-13-14`

Stack frames clean themselves up automatically on function return, whereas heap blocks do not and must be freed at the right moment, exactly once.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [52:00-52:12](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3120) · warning · `u-13-15`

Leaving heap deallocation to programmers causes three failure modes: freeing too early (use-after-free), freeing twice (memory corruption), or never freeing (memory leak).

Recalls Module 1 discussion of manual memory management pitfalls ('Left to people').

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [52:12-52:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3132) · definition · `u-13-16`

Ownership is Rust's model for determining which variable is responsible for returning each heap block, setting Rust apart from most other languages.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [52:20-52:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3140) · analogy · `u-14-01`

CXB Parcels analogy: a parcel record (`CXB-1042`) passes from the front desk to the sorter to a van, with exactly one station responsible for it at any time.

Transcript auto-caption reads 'sorder' for 'sorter'. Slide 14 shows Front desk holding `CXB-1042 Emma Carter`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [52:31-52:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3151) · claim · `u-14-02`

Rust enforces three rules of ownership: (1) every value has an owner variable, (2) there is only one owner at a time, and (3) when the owner goes out of scope, the value is dropped (freed).

Slide 'Three rules of ownership' illustrates: 1. `code` owns `CXB-1042`; 2. `sorted` takes ownership while `code` becomes empty; 3. `{ code }` exits scope -> `FREE`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [52:49-52:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3168) · definition · `u-14-03`

A scope is the region between a pair of curly braces `{ }` where a variable is valid and can be used.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [52:53-53:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3173) · example · `u-14-04`

Creating `let code = String::from("CXB-1042");` in `main` makes `code` the owner; when `main` ends, `code` goes out of scope and Rust frees its heap block automatically.

Transcript auto-caption reads 'string col from' for `String::from`. Code on screen: ```rust fn main() { let code = String::from("CXB-1042"); let sorted = code; } ``` Stack `code` (`ptr`, `len: 8`, `cap: 8`) -> Heap `CXB-1042`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [53:11-53:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3190) · reason · `u-14-05`

Rust avoids automatic deep copying on `let sorted = code;` because heap copies can be slow, yet copying only the stack header would give two owners for one heap block and cause a double free.

Slide 'Two owners, a double free' shows `code` and `sorted` stack headers (`ptr`, `len: 8`, `cap: 8`) both pointing to the same heap block `CXB-1042`, causing a double free when `main` exits.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [53:39-53:48](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3218) · claim · `u-14-06`

After `let sorted = code;`, the String value has moved to `sorted` and `code` is invalidated, so only `sorted` owns and frees the heap block.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [53:48-54:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3228) · example · `u-14-07`

Printing `code` after `let sorted = code;` fails `cargo check` with `error[E0382]: borrow of moved value: code`, whose labels trace type (`String` lacks `Copy`), move site, and invalid reuse.

Exact terminal output on screen (`src/main.rs:4:20`): ``` error[E0382]: borrow of moved value: `code` --> src/main.rs:4:20 2 | let code = String::from("CXB-1042"); | ---- move occurs because `code` has type `String`, which does not implement the `Copy` trait 3 | let sorted = code; | ---- value moved here 4 | println!("{}", code); | ^^^^ value borrowed here after move help: consider cloning the value if the performance cost is acceptable 3 | let sorted = code.clone(); ```

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [54:18-54:23](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3257) · qualification · `u-14-08`

The compiler's `.clone()` suggestion in `E0382` is only sometimes the right fix and should not be applied blindly.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [54:23-54:47](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3262) · claim · `u-14-09`

Passing a `String` into a function (`load_van(code)`) moves ownership into the parameter, which is dropped when the function returns, causing `E0382` if the caller uses `code` afterward.

Code on screen (`main.rs`): ```rust fn load_van(code: String) { println!("Loaded {}", code); } fn main() { let code = String::from("CXB-1042"); load_van(code); println!("{}", code); // E0382 pointing at load_van(code) as move site } ```

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [54:47-54:55](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3287) · example · `u-14-10`

A function can return ownership back to its caller (`fn load_van(code: String) -> String`) via `let code = load_van(code);`.

Code on screen (`main.rs`): ```rust fn load_van(code: String) -> String { println!("Loaded {}", code); code } fn main() { let code = String::from("CXB-1042"); let code = load_van(code); println!("{}", code); } ```

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [54:55-55:07](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3294) · qualification · `u-14-11`

Returning ownership from functions gets clumsy fast; when a function only needs to inspect a value without keeping it, borrowing (Lecture 16) is preferred.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [55:07-55:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3306) · claim · `u-14-12`

Moves are cheap at runtime: only the 3-value, 24-byte stack header (ptr, len, cap) is copied regardless of heap length, and invalidating the old name has zero runtime cost.

Slide 'Moves are cheap' shows `code` and `sorted` (`ptr`, `len: 40`, `cap: 40`, labeled `3 values · 24 bytes`) pointing to heap string `"CXB-1042, Emma Carter, 2.4 kg, 14 Oak St"`. The compiler rejects old-name usage statically with nothing extra running at runtime.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [55:24-55:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3324) · example · `u-15-01`

Numeric values like `let weight: u32 = 1200;` can be reused across expressions and `let second = weight;` without moving because some types are copied instead of moved.

Code on screen (`main.rs`): ```rust fn main() { let weight: u32 = 1200; println!("Weight: {} g", weight); let price = weight * 3; println!("Label: {} g", weight); } ``` And: ```rust fn main() { let weight: u32 = 1200; let second = weight; println!("{} {}", weight, second); } ```

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [55:40-55:47](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3339) · definition · `u-15-02`

A type can implement Copy when copying its stack bytes alone is sufficient to produce a safe, complete, independent duplicate.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [55:47-56:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3347) · claim · `u-15-03`

All numeric types, bool, char, plain (shared) references, and tuples or arrays composed solely of Copy types are Copy (no heap block to double-free).

Transcript auto-caption reads 'tupil' for 'tuple'. For `let second = weight;` (`u32`), Rust copies 4 bytes on the stack and both names remain valid.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [56:06-56:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3366) · reason · `u-15-04`

String cannot be Copy because duplicating its stack header would create two owners of one heap block; therefore plain assignment on String moves.

Transcript auto-caption reads 'plane' for 'plain'.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [56:18-56:43](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3378) · definition · `u-15-05`

`.clone()` performs a deep copy: it allocates a new heap block and copies all bytes of the data, giving two independent owners each dropped separately.

Transcript auto-caption reads 'bite' for 'byte'. Code on screen (`main.rs`): ```rust fn main() { let code = String::from("CXB-1042-NYC"); let van_code = code.clone(); println!("{} {}", code, van_code); } ``` Stack shows separate `code` and `van_code` headers (`ptr`, `len: 12`, `cap: 12`) pointing to two separate 12-byte heap allocations.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [56:43-57:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3402) · distinction · `u-15-06`

Copy is implicit and quiet because it only copies a few stack bytes, whereas `.clone()` is explicit in source code because deep copies can be expensive.

Example contrast: cloning a 12-byte tracking code (`"CXB-1042-NYC"`) is negligible, whereas cloning a list of 100,000 parcels inside a loop has a major performance cost. Slide shows 'Copy: quiet (just a few bytes)' vs highlighted `.clone()`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [57:05-57:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3424) · recommendation · `u-15-07`

Use `.clone()` when (1) two parts of the program each need their own independent copy to keep or modify, or (2) the value is small, cloning keeps the code clearer, and speed is non-critical.

Slide 'When to clone' illustrates: (1) 'Each part needs its own copy' (read & modify independently), (2) 'Small value, simpler code' (`12 bytes`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [57:20-57:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3440) · warning · `u-15-08`

Do not sprinkle `.clone()` everywhere just to silence compiler errors; usually the function did not need ownership at all and only needed to read via a reference.

Transition slide 'It only needed to look' shows `fn print_label(code: &String)` called twice with `print_label(&code);` followed by `println!("Log: {}", code);`, compiling cleanly with `cargo build`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [57:37-57:59](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3457) · definition · `u-16-01`

Borrowing lends a value without transferring ownership using `&`; `&String` is the type of a reference to a String.

Transcript auto-caption reads 'amperand' for '&'. Code on screen (`main.rs`): ```rust fn print_label(tag: &String) { println!("Label: {}", tag); } fn main() { let code = String::from("CXB-1042-NYC"); print_label(&code); println!("Log: {}", code); } ```

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [57:59-58:19](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3478) · definition · `u-16-02`

A reference is a compiler-checked pointer to a value owned by someone else; the borrow ends when the function returns, leaving the original owner intact.

Transcript auto-caption reads 'Maine' for `main`. Stack diagram shows `tag` (`ptr`) pointing to `code` (`ptr`, `len: 12`, `cap: 12`) which points to heap `"CXB-1042-NYC"`. `main` can reuse or re-lend `code` as often as needed.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [58:19-58:35](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3499) · reason · `u-16-03`

Rust requires `&` in both the parameter type (`tag: &String`) and the call (`print_label(&code)`) so readers immediately know at the call site that the value is borrowed, not moved.

Slide 'The & in two places' shows `cargo run` output: `Label: CXB-1042-NYC` and `Log: CXB-1042-NYC`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [58:35-58:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3514) · claim · `u-16-04`

A plain reference (`&T`) is read-only; attempting to mutate through it (`tag.push_str(" FRAGILE")`) fails with `error[E0596]: cannot borrow *tag as mutable, as it is behind a & reference`.

Code & compiler output on screen (`src/main.rs:2:5`): ```rust fn print_label(tag: &String) { tag.push_str(" FRAGILE"); println!("Label: {}", tag); } ``` `error[E0596]: cannot borrow `*tag` as mutable, as it is behind a `&` reference`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [58:53-59:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3533) · claim · `u-16-05`

Borrowing invariant: a reference must never outlive the value it points to; dangling references (a classic C bug) do not compile in Rust.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [59:11-59:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3550) · example · `u-16-06`

Returning `&label` to a local `String` inside `make_label()` fails with `error[E0515]: cannot return reference to local variable label` because `label` is dropped when `make_label` returns.

Code & compiler output (`src/main.rs:3:5`): ```rust fn make_label() -> &String { let label = String::from("CXB-1042-NYC"); &label } ``` `error[E0515]: cannot return reference to local variable `label`` (`returns a reference to data owned by the current function`). Diagram shows `make_label()` stack frame gone, `HEAP` marked `FREE`, and `main()` `tag` dangling.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [59:38-59:45](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3577) · recommendation · `u-16-07`

Fix `E0515` by returning the owned `String` itself rather than `&String`, moving ownership out to the caller so the value is not dropped.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [59:45-01:00:04](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3585) · warning · `u-16-08`

Returning a reference from a function that takes no reference inputs triggers `error[E0106]: missing lifetime specifier` (`expected named lifetime parameter`).

Because `make_label()` takes `()` (no references in) and returns `&String`, Rust cannot infer what the returned reference borrows from. Lifetimes are covered in full in Module 8.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:00:04-01:00:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3604) · definition · `u-16-09`

The borrow checker is the compiler component that proves at compile time no reference is used after its value is dropped; at runtime, a reference is simply an address as fast as a C pointer.

Allows the desk (`main`) to lend `code` out repeatedly while retaining ownership, though `&T` only permits reading.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:00:31-01:00:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3631) · claim · `u-17-01`

Mutable references (`&mut T`) let a function temporarily modify a borrowed value without taking ownership, e.g., `fn add_shelf(note: &mut String) { note.push_str(" B4"); }`.

Transcript auto-caption reads 'mute' for `mut` and 'push strr' for `push_str`. Code on screen (`main.rs`): ```rust fn add_shelf(note: &mut String) { note.push_str(" B4"); } fn main() { let mut note = String::from("Fragile"); add_shelf(&mut note); println!("{note}"); } ```

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:00:53-01:01:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3653) · qualification · `u-17-02`

To pass `&mut`, the owner variable must itself be declared `mut` (`let mut note`) and the call site must explicitly write `&mut note`, signaling potential mutation at the call site.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:01:05-01:01:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3664) · claim · `u-17-03`

Strict borrowing rule ('many readers or one writer'): at any moment, a value may have any number of immutable (`&T`) references OR exactly one mutable (`&mut T`) reference, never both at once.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:01:20-01:01:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3679) · example · `u-17-04`

Creating two active mutable references (`let a = &mut note; let b = &mut note;`) and using both fails compilation with `error[E0499]: cannot borrow note as mutable more than once at a time`.

Code & compiler output (`src/main.rs:4:13`): ```rust let mut note = String::from("Fragile"); let a = &mut note; // first mutable borrow occurs here let b = &mut note; // second mutable borrow occurs here a.push_str(" B4"); // first borrow later used here b.push_str(" B5"); ``` `error[E0499]: cannot borrow `note` as mutable more than once at a time`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:01:39-01:02:04](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3698) · example · `u-17-05`

Borrowing `&weights[0]` on a `Vec` and then calling `weights.push(2300)` before printing `first` triggers `error[E0502]: cannot borrow weights as mutable because it is also borrowed as immutable`.

Transcript auto-caption reads 've' for `Vec`. Code on screen (`main.rs`): ```rust fn main() { let mut weights = vec![1200, 800, 450]; let first = &weights[0]; weights.push(2300); println!("{first}"); } ```

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:02:04-01:02:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3723) · reason · `u-17-06`

`E0502` prevents pointer invalidation: `Vec` stores items in a heap block, and `push` may reallocate to a larger block and free the old one, leaving `first` dangling.

Diagram on slide 'Read and write overlap: E0502' shows `weights` moving to a new heap block (`len: 4, cap: 6`) while `first: &u32` would still point into the freed 3-element block. `push` requires `&mut` while the immutable reader `first` is still active on line 5.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:02:40-01:02:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3760) · recommendation · `u-17-07`

Two fixes for `E0502`: either copy the `u32` value out (`let first = weights[0];`) since `u32` is `Copy`, or print `first` before calling `weights.push(2300)` so the read ends before the write begins.

Side-by-side slide 'Two fixes': Left ('copy it out'): `let first = weights[0]; weights.push(2300); println!("{first}");` (prints `1200`). Right ('print before you push'): `let first = &weights[0]; println!("{first}"); weights.push(2300);`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:02:53-01:03:07](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3773) · qualification · `u-17-08`

A borrow lasts only until its last use, not until the closing curly brace, so reading and mutating in the same block compiles whenever their active lifetimes do not overlap.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:03:07-01:03:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3787) · claim · `u-17-09`

The 'many readers or one writer' rule eliminates data races—two threads touching one value concurrently with at least one writing—at compile time in safe Rust.

References Module 10 (threads). Slide 'No data races' shows `Module 10 · threads` with `thread 1` and `thread 2`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:03:28-01:03:48](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3807) · claim · `u-18-01`

Rust drops values deterministically at the closing curly brace of the owner's scope by inserting cleanup code at compile time, with no runtime garbage collector.

Slide 'When a value is dropped' shows `code = String::from("CXB-1042")` freed at closing brace `}` of `main`. Slide 'Known while compiling' traces `code` across lines 2-7 while inner `{ let note = String::from("Fragile"); }` drops earlier at line 5.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:03:45-01:03:55](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3825) · example · `u-18-02`

Dropping a `String` returns its heap block; dropping a `Vec` drops every element inside it first and then returns the vector's own heap block.

Transcript auto-caption reads 've' for `Vec`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:04:06-01:04:28](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3846) · claim · `u-18-03`

Dropping handles non-memory resources too (RAII): files are closed, network sockets shut, and locks released (Module 10) automatically when their owner leaves scope, without manual `close` or `with` blocks.

Slide 'Nothing to forget' compares Python (`with open("orders.log") as f: data = f.read()`) against Rust (`use std::fs::File; fn main() { let log = File::open("orders.log").unwrap(); }`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:04:28-01:04:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3868) · claim · `u-18-04`

Values in the same scope are dropped in reverse order of creation (last created, first dropped), ensuring values created later that depend on earlier ones are cleaned up first.

Spoken example describes three values (tracking code, note, log file) dropped in reverse order (file closed first, tracking code last).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:04:44-01:04:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3883) · example · `u-18-05`

When `out = BufWriter::new(&log)` borrows `log: File`, `out` was created after `log`, so `out` is dropped/flushed first before `log` is closed.

Code on screen (`main.rs`, slide 'Why the order matters'): ```rust use std::fs::File; use std::io::{BufWriter, Write}; fn main() { let log = File::create("drop.log").unwrap(); let mut out = BufWriter::new(&log); writeln!(out, "CXB-1042 sorted").unwrap(); } ```

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:04:51-01:05:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3890) · qualification · `u-18-06`

A moved value is not dropped at its old variable name; only the current owner (`sorted`) drops it at the end of its own scope, ensuring every value is dropped exactly once.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:05:02-01:05:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3902) · recommendation · `u-18-07`

To free a large value before its scope ends, call `drop(value)` (e.g., `drop(buffer);`); `drop` takes ownership and immediately runs cleanup, making the name unusable afterward.

Code on screen (`main.rs`, slide 'Dropping early'): ```rust fn desk() { let buffer = vec![0u8; 50_000_000]; sort_parcels(&buffer); drop(buffer); print_labels(); wait_for_van(); } ``` Diagram notes `buffer · 50 MB` freed before `print_labels()` and `wait_for_van()`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:05:18-01:05:29](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3917) · claim · `u-18-08`

Types can define custom cleanup logic via the `Drop` trait (covered in Module 8); `File` and `String` already implement their own `Drop` steps.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:05:29-01:05:46](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3928) · qualification · `u-18-09`

Safe Rust prevents freeing memory too early or twice, but safe Rust can still leak memory in a few unusual cases (an example is shown in Module 10).

Slide 'One more thing' displays 3 cards: 'too early' (green shield), 'twice' (green shield), 'can still leak' (warning droplets).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:05:46-01:05:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3946) · open-question · `u-18-10`

Transition to next lecture: Rust has two string types (`String` and `&str`) that the learner has already encountered.

Boundary transition out of Lecture 18 into the string-types lecture.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Closing transition out of Lecture 18.

### [01:05:48-01:06:07](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3948) · distinction · `s25-string-vs-str-overview`

Rust has two primary string types—owned String and borrowed &str—and nearly every Rust program uses both.

Introduced in earlier modules as text in quotes (&str, e.g. "CxB Parcels") and String::new() (String).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:06:07-01:06:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3966) · definition · `s25-string-owned-definition`

String is owned, growable heap-allocated text represented on the stack by a pointer, length, and capacity.

Visual shows code on stack with (ptr, len: 12, cap: 12) pointing to "CXBP-1042-NY" on the heap; when its owner goes out of scope, its heap text is dropped.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:06:17-01:06:32](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3976) · definition · `s25-str-slice-definition`

&str (string slice) is borrowed text: a non-owning view holding only a pointer to the first byte and a byte length.

Visual shows view (string slice) on the stack with (ptr, len: 4) pointing to "1042" inside code's heap buffer. It cannot grow and never frees memory.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:06:32-01:06:45](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3991) · reason · `s25-string-literal-binary-reason`

String literals like "CxB Parcels" have type &str and cannot be mutated because their bytes live inside the compiled program binary for the entire run.

Slide depicts cxb-parcels.exe holding immutable bytes for "CxB Parcels" with a lock icon.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:06:45-01:06:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4004) · example · `s25-creating-mutable-string-example`

Create a mutable String from a &str literal with String::from(name) or name.to_string().

On-screen code: let name = "CxB Parcels"; let mut label = String::from(name); let mut copy = name.to_string(); let part = &label[0..3]; with label placed on the heap ("can change").

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:06:53-01:07:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4013) · example · `s25-string-slicing-example`

Range indexing a String borrows a &str slice directly into its heap buffer without allocating new text.

Code: let code = String::from("CXBP-1042-NY"); let firm = &code[0..3]; let city = &code[10..]; println!("{firm} {city}"); prints "CXB NY". Diagram shows firm (ptr at 0, len 3) and city (ptr at 10, len 2).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:07:16-01:07:28](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4036) · qualification · `s25-slice-borrow-rules-qualification`

Because a slice borrows its source text, borrow-checker rules forbid modifying or moving the String while a slice is in use.

This guarantees a slice can never dangle or point at text that has moved or been freed.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:07:28-01:07:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4048) · question · `s25-function-parameter-question`

Which string type should a Rust function accept or return?

Framed as a recurring design question in every Rust project.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:07:34-01:08:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4054) · recommendation · `s25-function-string-parameter-rule`

Accept &str when only reading text, accept String when storing/owning it, and return String when constructing new text.

Examples shown: fn print_label(code: &str), fn new_parcel(code: String) -> Parcel { Parcel { code } }, and fn label(city: &str) -> String { format!("Deliver to {city}") }.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:07:36-01:07:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4056) · reason · `s25-str-vs-ref-string-reason`

An &str parameter accepts both string literals and &String (via automatic slice conversion), whereas &String rejects literals.

On-screen example calls print_label("CXBP-1042-NY") and print_label(&code) where code is a String.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:08:05-01:08:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4085) · definition · `s25-array-vec-slice-generalization`

Slices (&[T]) also work on arrays and Vec<T>, enabling one function to read sequences of any length without taking ownership or mutating.

Code: fn total(weights: &[u32]) -> u32 { weights.iter().sum() } called on 5-element array shelf, 2-element array cart, and vec! van. Speech also notes &shelf[1..3] views slots 1 and 2 as &[u32].

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:08:31-01:08:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4110) · warning · `s25-slice-bounds-panic-warning`

Slices check bounds at runtime; requesting a range past the end panics just like out-of-bounds array indexing.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:08:43-01:08:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4123) · qualification · `s25-byte-vs-letter-qualification`

Byte-based slicing works safely for ASCII tracking codes, but for general text, bytes and letters are not always one-to-one.

Transition visual contrasts ASCII CXBP-1042-NY (1 byte per char) with "Café" where 'é' spans multiple bytes.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:08:53-01:09:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4132) · definition · `s26-utf8-encoding-definition`

Rust stores all text as UTF-8, encoding each character in 1 to 4 bytes across almost every writing system.

ASCII letters/digits take 1 byte, 'ü' (in Zürich) takes 2 bytes, many Chinese/Japanese characters take 3 bytes, and emojis (such as a parcel box) take 4 bytes.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:09:25-01:09:43](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4165) · distinction · `s26-len-vs-chars-count-distinction`

.len() counts UTF-8 bytes rather than characters; use .chars().count() to count Unicode characters.

Code & diagram for let city = "Zürich"; show city.len() == 7 (bytes 5A, C3 BC, 72, 69, 63, 68) while city.chars().count() == 6.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:09:43-01:10:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4183) · qualification · `s26-chars-vs-grapheme-qualification`

Even .chars() may differ from user-perceived letters because some symbols (flags, joined accented letters) combine multiple Unicode characters; use a crate when editing text letter-by-letter.

For most general tasks, .chars() is sufficient; specialized crates handle grapheme-cluster editing.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:10:00-01:10:12](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4200) · reason · `s26-no-string-indexing-reason`

Rust disallows indexing strings with city[0] because a single byte might be only part of a multi-byte character, forcing you to explicitly choose bytes or chars.

On-screen code highlights invalid `let first = city[0];` on `let city = "Zürich";`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:10:12-01:10:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4211) · warning · `s26-mid-char-slice-panic-warning`

Byte slicing inside a multi-byte UTF-8 character panics at runtime with 'byte index N is not a char boundary'.

Example: &city[0..2] on "Zürich" cuts between byte 1 (C3) and byte 2 (BC) of 'ü' (bytes 1..3), causing a panic that reports the byte index, character, and its byte span.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:10:42-01:10:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4241) · recommendation · `s26-char-safe-methods-recommendation`

For everyday text handling, prefer high-level string methods that work on characters/patterns rather than manual byte slicing.

Autocomplete visual lists trim, to_uppercase, starts_with, contains, split, and parse.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:10:50-01:11:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4250) · example · `s26-trim-check-split-parse-example`

Standard methods clean, inspect, split, and parse tracking codes: .trim(), .starts_with(), .contains(), .split('-'), and .parse().

Code: let typed = " cxb-48213-ny \n"; let code = typed.trim().to_uppercase(); for part in code.split('-') { println!("{part}"); }. trim strips spaces/newlines returning a slice without copying; starts_with/contains return bool; split('-') yields each segment; parse turns the middle segment into u32.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:11:00-01:11:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4259) · example · `s26-to-uppercase-and-format-example`

.to_uppercase() and format! construct new owned String values.

Code: let depot = "NY"; let number = 48213; let label = format!("{depot} depot, parcel {number}"); println!("{label}"); prints "NY depot, parcel 48213".

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:11:37-01:11:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4296) · distinction · `s26-methods-slice-vs-string-distinction`

String methods mirror the &str vs String split: view-only operations (trim, split) return slices, while text-building operations (to_uppercase, format!) return an owned String.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:12:00-01:12:14](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4319) · claim · `s27-recap-stack-heap`

Recap: The stack holds fixed-size values in per-call frames freed on return, while the heap holds growable data whose blocks must be explicitly returned.

Visual shows price_for(weight: u32) -> u32 under Stack & Heap step.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Recap of earlier Module 3 lectures retained for continuity context.

### [01:12:14-01:12:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4334) · claim · `s27-recap-ownership-move-copy-clone`

Recap: Every value has one owner and is dropped at scope end; Strings move on assignment/call (E0382 if reused), numbers copy, and .clone() deep-copies.

Visual shows load_van(sorted) followed by println!("{sorted}") triggering error[E0382]: borrow of moved value: `sorted`.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Recap of earlier Module 3 lectures retained for continuity context.

### [01:12:34-01:13:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4353) · claim · `s27-recap-borrowing-drop-strings`

Recap: Borrowing enforces many readers or one writer at compile time, Drop frees resources in reverse order, String owns text, &str views it, and .len() counts bytes.

Visual shows weights, log (File), and code (String) dropped in reverse order at closing brace.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Recap of earlier Module 3 lectures retained for continuity context.

### [04:32:16-04:32:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=16336) · reason · `u-96-02`

Module 3's ownership and borrowing rules—one owner per value, many shared borrows or one mutable borrow, freed on owner drop—underpin Rust's garbage-collector-free speed and compile-time bug prevention.

Every layer of CXB Parcels relies on ownership and borrowing: each value (`rec`) has one owner, can be borrowed multiple times for reading or once mutably (`&mut rec`), and is freed when its owner leaves scope. These compile-time rules eliminate whole classes of bugs before tests run without runtime GC overhead.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

## Relations

- `u-13-04` **exemplifies** `u-13-03` — price_for(1200) demonstrates stack frame push/pop.
- `u-13-05` **explains** `u-13-03` — Tray-stack analogy explains LIFO frame ordering.
- `u-13-07` **qualifies** `u-13-06` — Stack speed requires compile-time known value sizes.
- `u-13-08` **exemplifies** `u-13-07` — u32, bool, and [u32; 3] satisfy the known-size rule.
- `u-13-09` **contrasts-with** `u-13-07` — Runtime user input cannot satisfy compile-time known size, motivating heap allocation.
- `u-13-13` **exemplifies** `u-13-12` — String::from("CXB-1042") and push_str illustrate stack header + heap reallocation.
- `u-13-16` **explains** `u-13-14` — Ownership solves the manual heap deallocation dilemma.
- `u-13-16` **answers** `u-13-15` — Ownership prevents use-after-free, double free, and leaks.
- `u-14-01` **explains** `u-14-02` — Parcel handoff analogy illustrates single-owner responsibility.
- `u-14-05` **supports** `u-14-06` — Avoiding slow deep copies and double free explains why String assignment moves.
- `u-14-07` **exemplifies** `u-14-06` — E0382 demonstrates compiler enforcement after a move.
- `u-14-08` **qualifies** `u-14-07` — Warns against blindly following E0382's clone suggestion.
- `u-14-10` **answers** `u-14-09` — Returning the String restores ownership to the caller.
- `u-14-11` **qualifies** `u-14-10` — Returning ownership is verbose; borrowing is usually preferred.
- `u-15-03` **exemplifies** `u-15-02` — Lists concrete Copy types.
- `u-15-04` **contrasts-with** `u-15-02` — Explains why String cannot implement Copy.
- `u-15-06` **qualifies** `u-15-05` — Contrasts implicit cheap Copy with explicit potentially costly Clone.
- `u-15-08` **qualifies** `u-15-07` — Distinguishes legitimate clone use from clone-to-silence-errors anti-pattern.
- `u-16-01` **answers** `u-14-11` — Borrowing with & solves the clumsiness of returning ownership.
- `u-16-04` **qualifies** `u-16-01` — Specifies that plain &T references are read-only (E0596).
- `u-16-06` **exemplifies** `u-16-05` — make_label() returning &label demonstrates E0515 dangling-reference rejection.
- `u-16-07` **answers** `u-16-06` — Returning owned String resolves E0515.
- `u-16-08` **raises** `u-16-06` — Signature without reference inputs triggers E0106 and points to Module 8 lifetimes.
- `u-17-01` **contrasts-with** `u-16-04` — &mut T allows mutation whereas &T is read-only.
- `u-17-04` **exemplifies** `u-17-03` — E0499 demonstrates single-mutable-borrow enforcement.
- `u-17-05` **exemplifies** `u-17-03` — E0502 demonstrates conflict between active immutable and mutable borrows.
- `u-17-06` **explains** `u-17-05` — Vec heap reallocation explains why E0502 prevents a dangling reference.
- `u-17-07` **answers** `u-17-05` — Provides two valid ways to resolve E0502.
- `u-17-08` **explains** `u-17-07` — Non-lexical borrow lifetimes (ending at last use) explain why printing first fixes E0502.
- `u-18-03` **supports** `u-18-01` — Extends deterministic scope drop beyond heap memory to files, sockets, and locks.
- `u-18-05` **exemplifies** `u-18-04` — BufWriter over File demonstrates why reverse drop order is required.
- `u-18-09` **qualifies** `u-13-15` — Qualifies that while safe Rust prevents use-after-free and double free, memory leaks remain possible in unusual cases.
- `u-18-09` **qualifies** `u-13-16` — Clarifies the boundary of ownership's leak guarantee.
- `s25-string-literal-binary-reason` **explains** `s25-str-slice-definition` — Explains why string literals have type &str and cannot be modified.
- `s25-creating-mutable-string-example` **exemplifies** `s25-string-literal-binary-reason` — Shows how to allocate a mutable String from an immutable &str literal.
- `s25-slice-borrow-rules-qualification` **qualifies** `s25-string-slicing-example` — Constrains String slicing with borrow-checker aliasing/mutation rules.
- `s25-function-string-parameter-rule` **answers** `s25-function-parameter-question` — Provides the decision rule for &str vs String parameters and return types.
- `s25-str-vs-ref-string-reason` **supports** `s25-function-string-parameter-rule` — Justifies preferring &str over &String for read-only parameters.
- `s25-byte-vs-letter-qualification` **qualifies** `s25-string-slicing-example` — Limits byte-range slicing to ASCII text and introduces UTF-8.
- `s26-len-vs-chars-count-distinction` **depends-on** `s26-utf8-encoding-definition` — Because UTF-8 characters are 1-4 bytes, byte count (.len()) differs from char count.
- `s26-chars-vs-grapheme-qualification` **qualifies** `s26-len-vs-chars-count-distinction` — Notes that .chars() counts Unicode scalar values rather than user-perceived grapheme clusters.
- `s26-no-string-indexing-reason` **depends-on** `s26-utf8-encoding-definition` — Variable-width UTF-8 encoding explains why city[0] indexing is disallowed.
- `s26-mid-char-slice-panic-warning` **exemplifies** `s25-byte-vs-letter-qualification` — Demonstrates the runtime panic when byte slicing splits a multi-byte UTF-8 character.
- `s26-char-safe-methods-recommendation` **answers** `s26-mid-char-slice-panic-warning` — Recommends pattern/character-safe methods instead of manual byte slicing.
- `s26-methods-slice-vs-string-distinction` **supports** `s25-string-vs-str-overview` — Shows the &str vs String split reflected directly in standard method return types.
- `u51-module-3-ownership-roadmap` **explains** `u-13-02` — Module 3's ownership roadmap introduces stack vs. heap storage, which Lecture 13 immediately unpacks.
- `u-18-10` **explains** `s25-string-vs-str-overview` — Lecture 18 transitions directly to Lecture 19's String vs. &str breakdown.
