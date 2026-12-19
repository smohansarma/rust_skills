# Memory Management Models: Manual C/C++, Garbage Collection, and Rust Ownership

## Learning Objectives

- Explain why every running program must reclaim unused memory and compare the two traditional solutions (manual deallocation vs. garbage collection).
- Trace a concrete **use-after-free** bug across two C modules and name two other manual memory bugs (double free, out-of-bounds write).
- Contrast garbage-collection runtime overhead with Rust's compile-time ownership checks.

## The Central Question: Why Another Language?

Every running program stores data in memory—such as CXB Parcels records (`CXB-0977`, `CXB-1042`, `CXB-1310`) occupying memory slots `0x10` through `0x80`—and must return that memory for reuse when finished. Traditionally, languages answered *"who frees memory?"* in two main ways, each with a sharp trade-off.

## Approach 1: Manual Memory Management (C / C++)

In languages such as C and C++, programmer code allocates memory explicitly (`malloc`) and returns it explicitly (`free`):

```c
// parcels.c
Record *rec = malloc(sizeof(Record));
print_label(rec);
free(rec);
```

Manual management delivers maximum speed and full control, **but works safely only if nobody ever makes a mistake**.

### Failure Mode: Use-After-Free, Double Free, and Out-of-Bounds Writes

- **Use-after-free:** One part of a program frees a memory block while another part retains the old address and reads from it later—potentially reading someone else's data.
  - In the course example across two C files, `dispatch.c` frees address `0x40` (`Record *rec = 0x40; free(rec);`), and slot `0x40` is later reused for `CXB-2210 Tom Reed`. When `labels.c` subsequently executes `Record *rec = 0x40; print_label(rec);`, the program silently prints `To: Tom Reed`—the wrong customer's data!
- **Double free:** Freeing the same memory block twice, corrupting allocator state.
- **Out-of-bounds writes:** Writing past the end of an allocated memory block and overwriting adjacent data.

![C use-after-free diagram](../assets/use-after-free-c-diagram.png)

### Why Memory Bugs Are Severe

Memory bugs cause crashes, **silent corruption** (the program keeps running with wrong data unnoticed, like printing the wrong parcel recipient), or security takeovers by attackers. Studies by **Microsoft (2019)** and **Google's Chrome team (2020)** both reported that most of their serious security vulnerabilities came from memory mistakes (exact percentage figures were not stated in the course audio or sampled frames).

## Approach 2: Automatic Runtime Memory Management (Garbage Collection)

Languages such as **Java**, **Go**, and **C#** use a garbage collector running alongside the program (and **Python** uses reference counting with a backup collector) to free unused memory automatically, eliminating most manual memory bugs.

However, garbage collection incurs **runtime overhead**: extra background CPU work, short pauses, and higher memory consumption. While that trade-off is fine for most applications, it becomes significant for latency-critical or resource-constrained software such as web browsers and operating systems.

## Approach 3: Rust's Third Path (Compile-Time Ownership)

Rust takes a third path with **no garbage collector**:

1. The compiler (`rustc`, which turns code into runnable machine code) checks ownership rules **before execution**.
2. It refuses to compile code that could use freed memory or leak across aliases.
3. It inserts frees at deterministic, compile-time-determined points (for example, freeing `parcel` at `0x20` and `route` at `0x50` automatically when they go out of scope).
4. The same compile-time ownership and borrowing model also prevents common concurrency bugs.

Thus Rust combines C-like speed and control with verified memory and concurrency safety.

## Common Misconceptions

- **Misconception:** *"Use-after-free always crashes immediately."*
  **Correction:** As shown by `dispatch.c` and `labels.c`, the program can keep running and silently print another customer's data (`To: Tom Reed`) after slot `0x40` is reallocated.
- **Misconception:** *"Rust uses reference counting like Python by default."*
  **Correction:** Normal Rust values are freed at compile-time-determined scope boundaries with zero garbage collector or background runtime tracking.

## Retrieval & Transfer Check

- **Retrieval prompt:** Compare how C/C++, Java/Go/C#, and Rust decide when memory is freed, and name the three classic manual memory bugs cited in the lesson.
- **Transfer prompt:** In a multi-file parcel tracker, module A releases a parcel buffer while module B still holds its pointer address. What happens in C versus what does Rust's compiler do?
