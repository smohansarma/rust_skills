# Chapter 2: Ownership Rules and Lexical Scopes

> **User job:** Understand Rust's three foundational ownership invariants and how `{ }` lexical scopes define variable validity and cleanup boundaries.

## Learning Objectives

By the end of this chapter, you will be able to:
1. State Rust's three rules of ownership and map them to the CXB Parcels single-custodian analogy.
2. Identify the exact `{ }` scope boundary where an owned variable becomes invalid and its heap block is freed.

---

## 1. The CXB Parcels Analogy: One Station at a Time

In the CXB Parcels depot, a parcel record (`CXB-1042 Emma Carter`) moves from the **front desk** to the **sorter** to a **van**. At any given moment, **exactly one station** is responsible for that parcel. No two stations hold duplicate responsibility for disposing of the same physical parcel.

Rust applies the exact same single-custodian principle to memory and resources.

---

## 2. The Three Rules of Ownership

![Three-panel diagram showing Rust's three ownership rules: (1) every value has an owner (code holds CXB-1042), (2) one owner at a time (code transfers to sorted leaving code empty), (3) out of scope it is dropped (FREE at closing brace)](../assets/three-ownership-rules.png)

Rust enforces three invariants at compile time:

1. **Every value has an owner** (a variable bound to it).
2. **There can only be one owner at a time** (assigning `let sorted = code;` transfers responsibility to `sorted` and leaves `code` empty/unusable).
3. **When the owner goes out of scope, the value is dropped (freed).**

---

## 3. Lexical Scopes (`{ }`)

A **scope** is the region between a pair of curly braces `{ }` where a variable is valid and can be used.

```rust
fn main() {
    let code = String::from("CXB-1042");
    let sorted = code;
} // `sorted` goes out of scope here -> heap block "CXB-1042" is freed
```

In this example:
- Creating `let code = String::from("CXB-1042");` inside `main` makes `code` the owner of the heap allocation `"CXB-1042"` (via its stack header `ptr`, `len: 8`, `cap: 8`).
- Transferring ownership to `sorted` makes `sorted` the sole owner.
- When `main` reaches its closing `}`, the current owner goes out of scope and Rust automatically frees the heap block.

---

## Common Misconceptions

- **Misconception:** "Scope only means visibility of variable names, like in Python or JavaScript."
  **Correction:** In Rust, `{ }` scopes are also deterministic **destruction boundaries**—reaching the closing brace triggers immediate cleanup of owned values still held in that scope.

---

## Practice Prompts

### Retrieval
1. What are Rust's three rules of ownership?
2. What syntactic boundary defines a variable's scope in Rust?

### Transfer
- If a block `{ let temp_label = String::from("TEST"); }` opens and closes inside `main()` before `main()` finishes, at which closing brace is `"TEST"` freed?
