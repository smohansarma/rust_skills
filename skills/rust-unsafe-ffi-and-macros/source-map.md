# Source map

Full chronological index of ideas, examples, caveats, predictions, and open questions from the source material.

## RUST Full Course in 4 Hours [FREE]

### [03:52:47-03:52:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13967) · claim · `su-34`

Module 12 introduces a label printer driven by a C library and shows how Rust interfaces with it safely.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:52:53-03:53:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13973) · claim · `su-35`

Module 12 covers what unsafe allows and still checks, wrapping a C library inside one safe crate (e.g., scan-safe over libscan), multi-pattern declarative macros, and compilation from text to machine code.

Roadmap visual lists four stages: 1. Unsafe Rust, 2. Calling C (main.rs -> scan-safe -> libscan), 3. Macros, 4. Machine Code (zero-cost abstractions).

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:53:26-03:53:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14005) · example · `su-36`

Calling a vendor's C library (such as CXB Parcels' labelkit function lk_print_label) requires an unsafe block because the Rust compiler cannot check C code.

Slide shows `unsafe { lk_print_label(weight); }` calling into vendor package `labelkit` (`labelkit.h`, `labelkit.c`, `labelkit.lib`).

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:53:41-03:54:12](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14020) · counterpoint · `su-37`

An unsafe block does not disable Rust's borrow checker or other checks; it only unlocks five extra operations, so two &mut borrows inside unsafe still fail cargo check with E0499.

Rebuts the common misconception that unsafe turns off all checks. Putting `let a = &mut weights; let b = &mut weights;` inside `unsafe { ... }` still triggers E0499 plus a warning that the unsafe block is unnecessary.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:54:12-03:54:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14051) · definition · `su-38`

unsafe permits exactly five extra operations: dereferencing a raw pointer, calling an unsafe fn, reading/writing a static mut, implementing an unsafe trait (e.g., Send), and reading union fields.

1) Dereference a raw pointer (`*p`); 2) Call an `unsafe fn`; 3) Read or modify `static mut`; 4) `unsafe impl` an unsafe trait promising an invariant the compiler cannot verify; 5) Read fields of a `union` (mostly for matching C data).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:54:41-03:55:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14081) · distinction · `su-39`

Unlike references, raw pointers (*const T and *mut T) carry no guarantees of being live, non-null, or exclusive; creating one (&raw const weight) is safe, while dereferencing (*p) requires unsafe.

Syntax shown: `let p: *const u32 = &raw const weight; let w = unsafe { *p };`. Dereferencing needs unsafe because the compiler cannot verify whether the address points to live memory, freed memory, or address 0 (null pointer).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:55:13-03:55:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14113) · warning · `su-40`

Violating rules in unsafe code causes Undefined Behavior (UB): tests can pass while release builds miscompile due to optimizer assumptions, producing crashes or silent corruption far from the bug.

Visual shows `cargo test` passing 12 tests while `cargo run --release` outputs `Label CXB-1042 · Weight: 0 g`, causing `billing.rs` to compute `Total: $0.00` because the optimizer assumes UB rules hold.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:55:37-03:56:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14137) · recommendation · `su-41`

Confine small unsafe blocks inside safe functions that enforce invariants (like Vec and String do), and write an uppercase // SAFETY: comment above every unsafe block for reviewers.

Example `first_weight(weights: &[u32]) -> Option<u32>` checks `if weights.is_empty() { return None; }`, adds `// SAFETY: not empty, so index 0 is in range.`, and calls `Some(unsafe { *weights.get_unchecked(0) })`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:56:08-03:56:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14167) · qualification · `su-42`

In real code, use safe .get(0) rather than .get_unchecked(0) because the optimizer often eliminates the bounds check anyway; first_weight only demonstrates the safe-wrapper shape.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:56:18-03:56:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14177) · definition · `su-43`

An unsafe fn (documented with /// # Safety) shifts unchecked preconditions to callers; in the Rust 2024 edition, unsafe steps inside an unsafe fn still require an explicit unsafe block or warn.

Shows `pub unsafe fn get_unchecked(&self, index: usize) -> &T` with `/// # Safety` (`index` must be in range) and call site `// SAFETY: i was checked: i < weights.len()`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:56:40-03:56:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14200) · warning · `su-44`

Avoid static mut globals because concurrent access causes data races, and in Rust 2024 taking a reference to a static mut is an error by default; use atomics or Mutexes instead.

Example `static mut LABELS_PRINTED: u32 = 0;` shows thread 1 and thread 2 racing on `+= 1` and `unsafe { &LABELS_PRINTED }` returning `&'static u32`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:56:57-03:57:23](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14216) · qualification · `su-45`

Miri (cargo +nightly miri test) interprets tests step-by-step to catch UB like dangling-pointer reads, but only covers tested execution paths and cannot prove the absence of UB.

Test creates `let p = weights.as_ptr(); drop(weights); let w = unsafe { *p };`; running `cargo +nightly miri test` reports `error: Undefined Behavior: pointer is dangling (memory was freed)`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:57:21-03:57:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14240) · example · `u-s0-01`

Vendor C printer library ships compiled archive libcxb_label and header cxb_label.h with three C functions.

In vendor/cxb_label.h: `int cxb_print(const char *text);` (returns 0 on success), `char *cxb_last_error(void);` (returns latest error as a C string), and `void cxb_free(char *s);` (frees that error string's memory back to the C library).

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:57:53-03:57:59](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14273) · recommendation · `u-s0-02`

Isolate all unsafe FFI bindings in a dedicated workspace crate (`parcels-printer`) so consumer crates stay safe.

All `unsafe` code for calling `libcxb_label` is placed in `parcels-printer/src/lib.rs`, exposing a safe Rust API (`print_label`) to `parcels-cli`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:57:59-03:58:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14278) · definition · `u-s0-03`

`extern "C"` declares foreign functions using the C ABI (Application Binary Interface).

The C ABI defines the agreed calling convention for how compiled code passes arguments and returns results across language boundaries.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:58:15-03:58:28](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14295) · warning · `u-s0-04`

In Rust 2024 edition, `extern "C"` blocks must be marked `unsafe extern "C"`; any signature mismatch causes undefined behavior.

Writing `unsafe extern "C"` is the programmer's promise that declared Rust signatures match the real C functions. For example, declaring `fn cxb_print(text: *const c_char) -> i64` when `cxb_label.h` returns `int` causes undefined behavior.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:58:28-03:58:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14307) · qualification · `u-s0-05`

Functions inside `unsafe extern "C"` remain `unsafe` to call unless explicitly marked `safe`; raw-pointer functions stay `unsafe`.

Because `cxb_print`, `cxb_last_error`, and `cxb_free` take or return raw pointers (`*const c_char`, `*mut c_char`), all three stay `unsafe` to call.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:58:36-03:58:48](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14315) · definition · `u-s0-06`

FFI (Foreign Function Interface) uses platform-matched C primitive aliases from `std::ffi`, such as `c_char` and `c_int`.

On the illustrated platform, `std::ffi::c_char` maps to C `char` (`i8`) and `std::ffi::c_int` maps to C `int` (`i32`), matching the target build platform.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:58:48-03:59:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14327) · recommendation · `u-s0-07`

Annotate Rust structs shared across FFI with `#[repr(C)]` to preserve C field layout order.

Without `#[repr(C)]`, the Rust compiler may reorder struct fields to save space; `#[repr(C)]` forces fields to be laid out in declaration order like C.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:59:00-03:59:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14340) · distinction · `u-s0-08`

Rust `&str` stores a pointer and length without a terminator, whereas a C string is a byte pointer ending at the first zero (`\0`) byte.

Shown visually: `&str` has `{ptr, len: 8}` pointing to `CXB-1042`, whereas `CString` is an owned null-terminated buffer `CXB-1042\0`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:59:08-03:59:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14347) · example · `u-s0-09`

`print_label` builds an owned `CString` via `CString::new(text)`, rejecting interior zero bytes as `PrinterError::InteriorNul`.

`CString::new(text).map_err(|_| PrinterError::InteriorNul)?` allocates an owned copy with a trailing `\0` and fails if `text` already contains an interior zero byte, preventing C from stopping early and printing half a label.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:59:24-03:59:47](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14364) · reason · `u-s0-10`

Calling `unsafe { cxb_print(c_text.as_ptr()) }` is guarded by a `SAFETY` comment and a `PRINTER.lock()` mutex.

The `SAFETY` comment documents that `c_text` lives until `print_label` ends and `cxb_print` does not retain the pointer. Because `cxb_label.h` makes no thread-safety guarantee, `let _lock = PRINTER.lock().unwrap();` serializes calls.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:59:47-04:00:04](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14386) · warning · `u-s0-11`

Calling `.as_ptr()` directly on a temporary `CString` expression creates a dangling pointer to freed memory.

In `let p = CString::new(text).unwrap().as_ptr();`, the temporary `CString` is dropped at the semicolon before `unsafe { cxb_print(p) }` runs. Always bind the `CString` to its own variable; `rustc` warns about many dangling-pointer cases (`warning: a dangling pointer will be produced`), but not all.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:00:04-04:00:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14403) · example · `u-s0-12`

`last_error` checks `ptr.is_null()`, borrows the C string via `CStr::from_ptr(ptr)`, and copies it lossily into a Rust `String`.

`CStr` is to `CString` what `&str` is to `String` (borrowed vs owned). `CStr::from_ptr(ptr).to_string_lossy().into_owned()` borrows the C buffer without copying first, then allocates a Rust `String` while replacing non-UTF-8 bytes (e.g., `0xFF`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:00:26-04:00:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14426) · warning · `u-s0-13`

Memory allocated by a C library must be freed by that library (`cxb_free`) and only once, never by Rust's allocator.

Rust and C may use different memory allocators, so freeing a C-allocated pointer from Rust can corrupt memory; `last_error` copies the text into a Rust `String` first and then calls `unsafe { cxb_free(ptr) };`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:00:41-04:00:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14441) · example · `u-s0-14`

A Cargo `build.rs` script emits linker instructions so the linker locates and statically links `libcxb_label`.

`parcels-printer/build.rs` prints `cargo:rustc-link-search=native=vendor` and `cargo:rustc-link-lib=static=cxb_label` before Cargo invokes `rustc` and the linker to produce the executable.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:00:58-04:01:04](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14457) · recommendation · `u-s0-15`

Use `bindgen` to generate FFI declarations for large C headers, while still authoring safe Rust wrappers manually.

`bindgen` automates writing `extern` signatures from large headers, whereas wrapping raw pointers and lifetimes safely (`parcels-printer`) remains the developer's responsibility.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [04:01:04-04:01:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14464) · example · `u-s0-16`

`parcels-cli` (`cmd_print`) calls `print_label(&text)` without any `unsafe` code, reporting failures via stderr and exit code 1.

Running `cargo run -p parcels-cli -- print CXB-1042` prints `printer error: paper out` to stderr and returns `ExitCode::from(1)`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:01:24-04:01:55](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14483) · example · `u-s1-01`

Rewritten `macro_rules! label` matches arms top-to-bottom and rejects empty calls at compile time with `compile_error!`.

Arm 1 `() => { compile_error!("label! needs a line") };` halts compilation with a custom message if invoked empty, catching blank labels before runtime.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:01:55-04:02:19](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14514) · example · `u-s1-02`

The variadic arm `($($line:expr),+) => {{ ... }}` uses `+` (one or more) and double braces to return one `String` expression.

`+` matches one or more comma-separated expressions (whereas `*` matches zero or more). Outer `{ ... }` delimits the macro arm; inner `{ let mut text = String::new(); ... text }` forms a block expression evaluating to the built `String`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:02:19-04:02:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14539) · definition · `u-s1-03`

`macro_rules!` is hygienic: local variables declared inside a macro cannot clash with identically named variables at the call site.

In `main()`, `let text = "FRAGILE";` can be passed into `label!["CXB-1042", text,]` even though `label!` internally declares `let mut text = String::new();`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:02:34-04:02:55](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14553) · definition · `u-s1-04`

Macro metavariables specify fragment types after a colon: `expr` (expressions), `ident` (names), and `ty` (types).

`expr` matches expressions like `42`, `weight(p)`, or `format!(...)`; `ident` matches identifiers like variable or field names (`parcel`); `ty` matches types like `u8` or `String`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:02:55-04:03:19](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14574) · example · `u-s1-05`

`field_line!($p:expr, $f:ident)` formats a struct field name and value using `stringify!($f)` and `$p.$f`.

Calling `field_line!(parcel, city)` expands to `format!("{}: {}", stringify!(city), parcel.city)` -> `city: New York`. Functions cannot accept a bare field name as an argument, whereas macros operate on syntax before compilation.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:03:19-04:03:44](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14599) · example · `u-s1-06`

`id_type!($name:ident, $inner:ty)` generates distinct newtype structs (`VanId(u8)`, `ScannerId(u8)`) with six derived traits.

Each invocation emits `#[derive(Debug, Clone, Copy)] #[derive(PartialEq, Eq, Hash)] struct $name($inner);`, making `VanId` and `ScannerId` separate types so passing one for the other is a compile error.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:03:44-04:04:07](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14623) · example · `u-s1-07`

The standard library `vec!` macro demonstrates three-arm matching for empty, repeated-element, and list forms.

Simplified `alloc/src/macros.rs`: `() => ( Vec::new() )`, `($elem:expr; $n:expr) => ( from_elem($elem, $n) )`, and `($($x:expr),+) => ( <[_]>::into_vec(Box::new([$($x),+])) )`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:04:07-04:04:23](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14646) · recommendation · `u-s1-08`

Inspect generated macro code with `cargo expand` (`cargo install cargo-expand`) formatted with `rustfmt`.

`cargo expand` prints source code after all macro invocations have been expanded.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [04:04:23-04:04:46](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14663) · distinction · `u-s1-09`

Procedural macros are Rust functions transforming code in a separate crate (e.g., `#[derive(...)]`, `#[tokio::main]`), unlike declarative `macro_rules!`.

Attributes like `#[tokio::main]` and derives like `#[derive(Debug, Clone, Serialize)]` are procedural macros; writing custom procedural macros is less common and requires a dedicated crate.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:04:46-04:05:14](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14685) · recommendation · `u-s1-10`

Prefer functions over macros for fixed typed arguments; reserve macros for variadic inputs, names/types, or item generation.

Functions type-check at their definition and report clearer errors pointing at user code (e.g., `price(2.4, "3.50")`), whereas macro errors can point inside expanded code.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:05:16-04:05:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14715) · question · `u-s2-01`

Why does a clean release build take minutes while a one-line edit in `parcels-core` yields a seconds-long debug rebuild?

Answered by tracing `rustc`'s seven-stage compilation pipeline from source text to machine code.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:05:31-04:05:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14731) · definition · `u-s2-02`

Stages 1–2 (Text to Tokens): `rustc` lexes source text into tokens, which is the level `macro_rules!` operates on.

For `fn price_for(weight: u32) -> u32 {`, `fn`, `price_for`, `(`, `weight`, `:`, `u32`, `)`, `->`, `u32`, `{` are individual tokens, explaining why `macro_rules!` can accept names and types.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:05:50-04:06:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14749) · definition · `u-s2-03`

Stage 3 (AST): Parsing arranges tokens into the Abstract Syntax Tree; macros are expanded and names resolved here.

The AST captures hierarchical program structure (such as a function containing arguments, a macro call, and a `match` with arms), expands macros, and resolves each name to its target item.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:06:06-04:06:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14766) · definition · `u-s2-04`

Stage 4 (HIR): High-level Intermediate Representation desugars constructs like `for` loops and runs type checking and inference.

An intermediate representation is the compiler's own representation between text and machine code. In HIR, `for p in parcels` becomes `into_iter()` plus a `loop` matching `Iterator::next(&mut iter)`, and type checking fills in inferred types.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:06:27-04:06:45](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14787) · definition · `u-s2-05`

Stage 5 (MIR): Mid-level Intermediate Representation breaks functions into basic steps and jumps where the borrow checker runs.

Every borrow, move, and drop is represented as an explicit step in MIR so borrow-checking rules can be verified precisely.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [04:06:45-04:07:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14805) · definition · `u-s2-06`

Stages 6–7 (LLVM IR & Linking): `rustc` lowers MIR to LLVM IR, LLVM optimizes and emits machine code, and the linker builds the final binary.

LLVM (also used by Clang for C/C++) optimizes LLVM IR (e.g., `@price_for(i32 %weight)`) into target machine code, then the linker joins compiled crates and native libraries such as `libcxb_label` into one executable.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:07:08-04:07:30](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14828) · definition · `u-s2-07`

Monomorphization generates separate type-specialized machine-code copies of generic functions on the way to LLVM.

Calling `largest<T: PartialOrd>` with `Vec<u32>` and `Vec<usize>` produces two specialized functions optimized for each type—delivering hand-written speed at the cost of extra LLVM work and larger executable size.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:07:30-04:07:47](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14850) · reason · `u-s2-08`

Compile times are dominated by monomorphized generic copies, LLVM release optimizations, procedural macro execution, and initial dependency builds.

Slide illustrates a `3m 12s` release build split largely across LLVM optimizing and per-type generic copies, plus pre-compiling proc macros and first-time dependencies.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:07:47-04:08:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14867) · recommendation · `u-s2-09`

Cargo crate reuse, incremental compilation (`dev` default), parallel workspace crate builds, and `cargo check` accelerate iteration.

Unchanged crates (`serde`, `chrono`, `cxb-label`) are reused while only modified `parcels-core` rebuilds; `target/debug/incremental` reuses unchanged functions (`incremental = true` in `[profile.dev]`, `false` in `[profile.release]` by default); `cargo check` stops before LLVM.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:08:13-04:08:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14892) · definition · `u-s2-10`

"Zero-cost abstractions" means using an abstraction adds no runtime overhead compared with equivalent hand-written code.

Examples: `p.iter().map(|x| x.price()).sum()` typically compiles to the same machine code as a manual `for` loop; `Option<&T>` is pointer-sized because `None` uses address 0; newtype `TrackingCode` adds zero runtime overhead beyond its inner `String`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:08:41-04:09:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14920) · qualification · `u-s2-11`

Zero-cost abstractions are not "free": cost shifts to compile time and binary size, debug builds run slower, and optimization must be measured.

Debug builds skip most optimizations so iterator chains run slower there, and "zero-cost" describes what the optimizer usually achieves rather than a line-by-line guarantee—measure when performance matters.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:09:00-04:09:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14939) · claim · `u-s3-01`

Recap: `unsafe` unlocks five extra operations while keeping normal checks; breaking invariants causes undefined behavior, tested with safety comments and Miri.

Slide shows `unsafe { *p.add(w.len()) }` out-of-bounds undefined behavior in `weights.rs`. Auto-caption transcribes "Miri" as "MRI".

- Importance: supporting
- Status: included
- Confidence: medium
- Origin: observed
- Modalities: speech+visual

### [04:09:21-04:09:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14960) · claim · `u-s3-02`

Recap: `parcels-printer` isolates `unsafe extern "C"`, `CString`/`CStr`, and `cxb_free` so `parcels-cli` stays safe, while declarative macros manipulate syntax early.

Summarizes Lectures 60–62 across `unsafe`, FFI ownership (`cxb_free`), and `macro_rules!` (`label!`, `ident`, `ty`).

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:09:51-04:10:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14991) · claim · `u-s3-03`

Recap: Compilation moves from tokens to machine code with MIR borrow checking before LLVM, trading compile time and binary size for zero runtime overhead.

Slide compares plain loop (`1.20 ms`) vs iterators and generics (`1.20 ms`) under release optimization.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

## Relations

- `su-37` **qualifies** `su-36` — Clarifies that while C calls require unsafe, unsafe blocks still enforce borrow checking.
- `su-38` **explains** `su-37` — Enumerates the exact five operations allowed inside unsafe.
- `su-39` **exemplifies** `su-38` — Details raw pointer creation and dereferencing as the most common unsafe operation.
- `su-40` **explains** `su-39` — Explains why dereferencing invalid raw pointers causes Undefined Behavior.
- `su-41` **answers** `su-40` — Wrapping minimal unsafe blocks behind safe invariant checks and // SAFETY: comments mitigates UB risk.
- `su-42` **qualifies** `su-41` — Recommends safe .get() over .get_unchecked() in real code despite the pedagogical example.
- `su-43` **contrasts-with** `su-41` — Contrasts safe wrappers containing unsafe blocks with unsafe fn declarations that delegate invariant obligations to callers.
- `su-44` **qualifies** `su-38` — Advises against static mut (and notes Rust 2024 reference error) in favor of atomics or Mutexes.
- `su-45` **supports** `su-40` — Miri dynamically detects UB in unsafe test paths at runtime.
- `u-s0-03` **explains** `u-s0-02` — Explains the extern "C" ABI contract isolated inside parcels-printer.
- `u-s0-04` **qualifies** `u-s0-03` — Edition 2024 requires unsafe extern "C" and warns of UB on signature mismatch.
- `u-s0-05` **qualifies** `u-s0-04` — Clarifies that functions in unsafe extern "C" stay unsafe unless marked safe.
- `u-s0-09` **depends-on** `u-s0-08` — Converting &str to CString relies on the null-termination distinction.
- `u-s0-10` **supports** `u-s0-09` — Justifies safety invariants and mutex locking around cxb_print.
- `u-s0-11` **contrasts-with** `u-s0-10` — Contrasts the dangling temporary CString pitfall against holding c_text in a variable.
- `u-s0-13` **qualifies** `u-s0-12` — Requires freeing the borrowed error pointer via cxb_free after copying into String.
- `u-s0-16` **exemplifies** `u-s0-02` — Shows parcels-cli calling print_label with zero unsafe code.
- `u-s1-02` **supports** `u-s1-01` — Details the second arm of label! matching one or more lines.
- `u-s1-03` **explains** `u-s1-02` — Explains why local `text` inside label! does not collide with caller's `text`.
- `u-s1-05` **exemplifies** `u-s1-04` — Demonstrates `expr` and `ident` fragment specifiers in field_line!.
- `u-s1-06` **exemplifies** `u-s1-04` — Demonstrates `ident` and `ty` fragment specifiers in id_type!.
- `u-s1-10` **qualifies** `u-s1-09` — Advises preferring regular functions over macros unless macro-only syntax features are needed.
- `u-s2-02` **explains** `u-s1-05` — Explains why macros can pass field names and types: macro_rules! operates on tokens.
- `u-s2-03` **depends-on** `u-s2-02` — Parsing builds the AST from tokens produced by lexing.
- `u-s2-04` **depends-on** `u-s2-03` — HIR lowers the macro-expanded, name-resolved AST.
- `u-s2-05` **depends-on** `u-s2-04` — MIR lowers type-checked HIR for borrow checking.
- `u-s2-06` **depends-on** `u-s2-05` — LLVM IR lowering and linking follow borrow-checked MIR.
- `u-s2-07` **explains** `u-s2-06` — Monomorphization duplicates generics before LLVM emits machine code.
- `u-s2-08` **answers** `u-s2-01` — Explains why clean release builds take minutes.
- `u-s2-09` **answers** `u-s2-01` — Explains why incremental one-line debug edits take seconds.
- `u-s2-11` **qualifies** `u-s2-10` — Clarifies compile-time/binary-size cost, debug-build slowness, and non-absolute optimizer guarantees.
- `su-45` **supports** `u-s0-02` — Module 11's unsafe rules and Miri UB detection underpin Module 12's isolated unsafe C FFI wrapper crate (parcels-printer).
