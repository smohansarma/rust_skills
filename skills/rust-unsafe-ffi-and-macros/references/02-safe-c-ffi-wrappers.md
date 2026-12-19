# 02 — Wrapping C Libraries Behind Safe Rust APIs (`parcels-printer`)

> **Theme 2 of 4** (`rust-unsafe-ffi-and-macros` — Selected Thematic Curriculum)  
> **Covered semantic units:** `u-s0-01`, `u-s0-02`, `u-s0-03`, `u-s0-04`, `u-s0-05`, `u-s0-06`, `u-s0-07`, `u-s0-08`, `u-s0-09`, `u-s0-10`, `u-s0-11`, `u-s0-12`, `u-s0-13`, `u-s0-14`, `u-s0-15`, `u-s0-16`

---

## Learning Objectives

By the end of this lesson, you will be able to:

1. Isolate all `unsafe` C FFI bindings inside a dedicated workspace crate (`parcels-printer`) so application crates (`parcels-cli`) contain zero `unsafe` code.
2. Declare C functions accurately inside `unsafe extern "C" { ... }` using `std::ffi::{c_char, c_int}` (and `#[repr(C)]` for shared structs).
3. Explain the memory layout difference between `&str`, `CString`, and `&CStr`, and convert strings across the FFI boundary without interior-NUL truncation or dangling temporary pointers.
4. Preserve **allocator symmetry**: copy C-owned error strings into Rust `String`s with `CStr::from_ptr` before freeing the original pointer via the C library's own `cxb_free` function.
5. Configure Cargo's `build.rs` to link a static vendor archive (`libcxb_label`), and know when to use `bindgen`.

---

## 1. The Vendor C Library & Crate Isolation Architecture

CXB Parcels' printer driver ships as a compiled static library (`libcxb_label` / `libcxb_label.a`) and a C header (`vendor/cxb_label.h`) declaring three functions (`u-s0-01`):

```c
int cxb_print(const char *text);   // returns 0 on success
char *cxb_last_error(void);        // returns latest error as a C string (or NULL)
void cxb_free(char *s);            // frees that error string back to the C library
```

Rather than scattering `unsafe` calls throughout the application, **isolate every `unsafe` FFI line inside a dedicated workspace crate** (`parcels-printer/src/lib.rs`) and expose a safe Rust API (`print_label`) to consumer crates such as `parcels-cli` (`u-s0-02`, `u-s0-16`).

---

## 2. `unsafe extern "C"` and `std::ffi` Types

### ABI and the Rust 2024 `unsafe extern "C"` Contract (`u-s0-03`, `u-s0-04`, `u-s0-05`)

`extern "C"` tells `rustc` to use the **C ABI (Application Binary Interface)**—the agreed calling convention for passing arguments and returning results across language boundaries (`u-s0-03`).

In the **Rust 2024 edition**, the entire `extern "C"` block must be marked **`unsafe extern "C"`**, representing the programmer's promise that the declared Rust signatures match the actual C definitions (`u-s0-04`):

```rust
use std::ffi::{c_char, c_int};

unsafe extern "C" {
    fn cxb_print(text: *const c_char) -> c_int;
    fn cxb_last_error() -> *mut c_char;
    fn cxb_free(s: *mut c_char);
}
```

- **Signature mismatch = UB (`u-s0-04`):** For instance, declaring `fn cxb_print(text: *const c_char) -> i64` when `cxb_label.h` returns `int` causes **Undefined Behavior**.
- **Functions stay `unsafe` (`u-s0-05`):** Items inside `unsafe extern "C"` remain `unsafe` to call unless individually marked `safe`. Because `cxb_print`, `cxb_last_error`, and `cxb_free` take or return raw pointers (`*const c_char`, `*mut c_char`), all three stay `unsafe` (`u-s0-05`).

### Platform-Matched C Primitives & `#[repr(C)]` (`u-s0-06`, `u-s0-07`)

- **FFI (Foreign Function Interface)** uses platform-matched primitive aliases from `std::ffi` (`u-s0-06`): on the illustrated platform, `c_char` matches C's `char` (`i8`) and `c_int` matches C's `int` (`i32`).
- **`#[repr(C)]` for structs (`u-s0-07`):** Without `#[repr(C)]`, `rustc` is free to reorder struct fields to save padding space. Annotating a shared FFI struct with `#[repr(C)]` guarantees fields remain in declaration order just like C.

---

## 3. Rust Strings vs. C Strings (`&str`, `CString`, `&CStr`)

Rust strings and C strings have fundamentally different memory representations (`u-s0-08`):

| Representation | Ownership | Layout & Terminator |
| :--- | :--- | :--- |
| `String` | Owned (Rust) | `(ptr, len, cap)` — no `\0` terminator |
| `&str` | Borrowed (Rust) | `(ptr, len)` — no `\0` terminator (e.g., `len: 8` for `"CXB-1042"`) |
| `CString` | Owned (Rust FFI) | Heap buffer ending in a single trailing `\0` byte (`CXB-1042\0`) |
| `&CStr` | Borrowed (C FFI) | Pointer to a null-terminated byte sequence ending at the first `\0` |

Because C stops reading at the **first zero (`\0`) byte**, passing a Rust string that contains an embedded `\0` would silently truncate the label (`u-s0-08`, `u-s0-09`).

---

## 4. Safe Outbound Calls: `print_label` and the Dangling-Temporary Trap

Here is the safe wrapper in `parcels-printer/src/lib.rs` (`u-s0-09`, `u-s0-10`):

```rust
pub fn print_label(text: &str) -> Result<(), PrinterError> {
    let c_text = CString::new(text)
        .map_err(|_| PrinterError::InteriorNul)?;
    let _lock = PRINTER.lock().unwrap();
    // SAFETY: c_text lives until the function ends,
    // and cxb_print does not keep the pointer.
    let code = unsafe { cxb_print(c_text.as_ptr()) };
    if code != 0 {
        return Err(PrinterError::Device(last_error()));
    }
    Ok(())
}
```

Why each step matters:
1. **`CString::new(text)` (`u-s0-09`):** Allocates an owned copy with a trailing `\0` and rejects any interior `\0` byte as `PrinterError::InteriorNul`, preventing half-printed labels.
2. **Thread safety via `PRINTER.lock()` (`u-s0-10`):** `cxb_label.h` makes no thread-safety guarantee, so `PRINTER.lock().unwrap()` serializes concurrent printer calls.
3. **Explicit `// SAFETY:` comment (`u-s0-10`):** Documents both lifetime invariants—`c_text` stays alive past the call, and `cxb_print` does not retain the pointer afterward.

### Warning: The Dangling Temporary `CString` Pitfall (`u-s0-11`)

Never chain `.as_ptr()` directly onto a temporary `CString` expression:

```rust
// BUG: CString temporary is dropped at the semicolon!
let p = CString::new(text).unwrap().as_ptr();
unsafe { cxb_print(p); } // p is a dangling pointer to freed memory!
```

Always bind the `CString` to its own local variable (`let c_text = ...;`) (`u-s0-11`). While `rustc` catches many cases with `warning: a dangling pointer will be produced`, it does not catch every variation (`u-s0-11`).

---

## 5. Safe Inbound Strings & Allocator Symmetry (`last_error`)

When `cxb_print` returns a non-zero code, `last_error()` retrieves the C-allocated error string (`u-s0-12`, `u-s0-13`):

```rust
fn last_error() -> String {
    let ptr = unsafe { cxb_last_error() };
    if ptr.is_null() {
        return String::from("unknown error");
    }
    // SAFETY: ptr is a C string the library made.
    let msg = unsafe { CStr::from_ptr(ptr) }
        .to_string_lossy()
        .into_owned();
    unsafe { cxb_free(ptr) };
    msg
}
```

Look closely at the ownership lifecycle (`u-s0-12`, `u-s0-13`):
1. **Null guard (`u-s0-12`):** Check `ptr.is_null()` before constructing a `&CStr`.
2. **Borrow and lossily copy (`u-s0-12`):** `CStr::from_ptr(ptr)` borrows the C buffer without taking ownership; `.to_string_lossy().into_owned()` copies it into a Rust `String`, safely replacing any invalid UTF-8 bytes (such as `0xFF`) with the replacement character.
3. **Allocator symmetry (`u-s0-13`):** Rust and C may use **different memory allocators**, so attempting to free a C-allocated pointer from Rust can corrupt memory. Always copy the text into Rust first, then free the original C pointer **exactly once** using the C library's own deallocator: `unsafe { cxb_free(ptr) };`.

---

## 6. Linking with `build.rs`, Scaling with `bindgen`, and Safe Consumers

### Cargo `build.rs` Linker Instructions (`u-s0-14`)

Before Cargo invokes `rustc` and the linker, it builds and runs `parcels-printer/build.rs`, which prints linker directives to stdout:

```rust
fn main() {
    println!("cargo:rustc-link-search=native=vendor");
    println!("cargo:rustc-link-lib=static=cxb_label");
}
```

The linker then locates `libcxb_label` in `vendor` and statically links it into the final executable (`u-s0-14`).

### `bindgen` for Large Headers (`u-s0-15`)

For large C headers, use **`bindgen`** to automate generating the `extern` declarations, while still authoring safe Rust wrappers (`parcels-printer`) manually (`u-s0-15`).

### Clean Consumer Code in `parcels-cli` (`u-s0-16`)

Because all `unsafe` FFI code is encapsulated inside `parcels-printer`, `parcels-cli` (`cmd_print`) simply looks up the parcel, builds its label text, and calls `print_label(&text)` with **zero `unsafe` code** (`u-s0-16`). On error (such as `cargo run -p parcels-cli -- print CXB-1042` when out of paper), it writes `printer error: paper out` to stderr and exits with `ExitCode::from(1)` (`u-s0-16`).

---

## Retrieval & Transfer Prompts

### Retrieval Prompts

1. What happens in Rust 2024 if you omit `unsafe` on an `extern "C"` block, or misdeclare a C `int` return type as `i64`? (`u-s0-04`)
2. Why does `CString::new(text)` reject strings containing an interior `\0` byte? (`u-s0-08`, `u-s0-09`)
3. Why is `let p = CString::new(text).unwrap().as_ptr();` dangerous even before calling `cxb_print(p)`? (`u-s0-11`)
4. Why must `last_error()` copy the string with `CStr::from_ptr(ptr).to_string_lossy().into_owned()` and then call `cxb_free(ptr)` instead of letting Rust drop `ptr`? (`u-s0-12`, `u-s0-13`)

### Transfer Prompts

1. Suppose a C sensor library exposes `struct Reading { uint32_t id; int32_t grams; };` and `int read_next(Reading *out, char **err_out);`. Sketch the Rust struct attribute, `unsafe extern "C"` block, and safe wrapper teardown order. (`u-s0-04`, `u-s0-06`, `u-s0-07`, `u-s0-13`)
2. You need to wrap a 2,000-line C header for a thermal printer SDK. Which parts can `bindgen` automate, and what must you still design and verify by hand? (`u-s0-15`, `u-s0-02`)
