# Chapter 1: Stack Frames, Heap Allocation, and `String` Layout

> **User job:** Build the physical stack-vs-heap mental model so moves, `Copy`, `String` growth, and deallocation hazards become predictable instead of mysterious.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Explain how LIFO stack frames allocate and reclaim local variables on function call and return.
2. Apply Rust's compile-time known-size rule to determine whether a value can live solely on the stack or requires heap allocation.
3. Trace the 3-field stack header (`ptr`, `len`, `cap`) and heap buffer of a `String`, including reallocation during `.push_str()`.
4. Identify the three failure modes of manual heap deallocation that Rust's ownership model eliminates.

---

## 1. Two Primary Memory Areas: Stack and Heap

Every value in a running Rust program lives in memory, primarily in one of two areas: **the stack** or **the heap**. Knowing which area holds a value's data makes ownership, moves, and strings straightforward to follow.

### How the Stack Works (LIFO Stack Frames)

The **stack** stores a function's own local values while it runs inside a dedicated memory block called a **stack frame**:

1. When a function starts, it receives a frame on top of the stack.
2. When it calls another function, a new frame is pushed on top.
3. When the callee returns, its frame is discarded (popped) and the caller resumes.

Think of the call stack like a **stack of trays**: values are always pushed onto the top and popped from the top (last-in, first-out / LIFO). Because the next free space is always right on top—with no searching for free memory—stack allocation is very fast.

#### Example: `price_for(1200)`

```rust
fn price_for(weight: u32) -> u32 {
    match weight {
        0..=2000 => 450,
        _ => 820,
    }
}

fn main() {
    let cents = price_for(1200);
    println!("{cents}");
}
```

Calling `price_for(1200)` from `main` pushes a `price_for` frame onto the stack above `main`'s frame (`cents`) and pops `price_for` on return.

### The Stack Rule: Compile-Time Known Size

> **One rule: a known size.** Rust must know the exact size of every stack value at compile time.

Fixed-size primitive and array types live entirely on the stack:

```rust
fn main() {
    let weight: u32 = 1200;          // 4 bytes
    let fragile: bool = true;        // 1 byte
    let sizes: [u32; 3] = [30, 20, 15]; // 12 bytes
}
```

---

## 2. Why Runtime-Sized Values Need the Heap

Values whose length is unknown at compile time—or that can grow at runtime, such as user input read from standard input—cannot live purely on the stack and must store their variable-size data on the **heap**.

```rust
use std::io;

fn main() {
    let mut code = String::new();
    io::stdin().read_line(&mut code).expect("read failed");
}
```

When a user types `CXB-1042-EXP` at runtime, the compiler had no way to know the byte count (`? bytes`) ahead of time.

### How the Heap Allocator Works

The **heap** is a large shared memory pool:
1. The function (`main`) requests space for `code` from the **allocator**.
2. The allocator searches for a free block of the requested size (for example, at address `0x7A10`).
3. It returns that address—called a **pointer** (`ptr: 0x7A10`)—to be stored on the stack.

Because the allocator must find a suitable block and heap memory must be explicitly returned when finished, heap allocation is slower than stack allocation.

---

## 3. Anatomy of a `String`: Stack Header + Heap Buffer

A `String` uses **both** memory areas:
- **On the stack (fixed size):** a 3-field header containing:
  1. `ptr` — pointer to the heap buffer
  2. `len` — bytes currently in use
  3. `cap` — total bytes allocated in the heap block
- **On the heap:** the actual UTF-8 character bytes.

![Code calling String::from("CXB-1042") and push_str("-EXP") paired with stack frame main holding code (ptr 0x7A10, len 8, cap 8) pointing into the heap array](../assets/string-stack-heap-layout.png)

```rust
fn main() {
    let mut code = String::from("CXB-1042");
    code.push_str("-EXP");
}
```

At line 2, `code` on the stack starts with `ptr: 0x7A10`, `len: 8`, `cap: 8`. When `code.push_str("-EXP")` exceeds `cap` (`8`), `String` requests a larger heap block from the allocator, copies the existing bytes over, frees the old block, and updates `ptr`, `len`, and `cap` in the stack header. The heap buffer grows while the stack header stays a fixed size.

---

## 4. The Deallocation Dilemma & Ownership Motivation

Stack frames clean themselves up automatically when a function returns. Heap blocks **do not**—each heap block must be freed at the right moment, **exactly once**.

When heap deallocation is left manually to programmers, three classic failure modes occur:
1. **Freeing too early (use-after-free):** reading or writing memory after it has been freed.
2. **Freeing twice (double free):** corrupting the allocator's state by freeing the same block again.
3. **Never freeing (memory leak):** abandoning allocated blocks so memory grows unbounded.

**Ownership** is Rust's compile-time model for determining which variable is responsible for returning each heap block, preventing these errors without a garbage collector.

---

## Common Misconceptions

- **Misconception:** "A `String` lives entirely on the heap."
  **Correction:** The variable `code` itself is a fixed-size 3-field header (`ptr`, `len`, `cap`) on the **stack**; only its character buffer lives on the **heap**.
- **Misconception:** "Stack values are faster only because of CPU cache."
  **Correction:** Even before cache effects, pushing/popping a stack frame avoids searching for a free memory block—the next free space is always right on top.

---

## Practice Prompts

### Retrieval
1. What three fields make up a `String`'s stack header, and which one changes if `push_str` forces a reallocation?
2. Why can `[u32; 3]` live on the stack while `String::new()` populated by `io::stdin().read_line(&mut code)` must use the heap?
3. Name the three failure modes that occur when programmers manage heap deallocation manually.

### Transfer
- Suppose you store a parcel's weight (`u32`) and a variable-length delivery note (`String`) as local variables inside a `dispatch()` function. Trace which bytes live in `dispatch`'s stack frame, which live on the heap, and what happens to the stack frame when `dispatch()` returns.
