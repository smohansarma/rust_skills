# Reference: `AsRef<T>` for Accepting Owned and Borrowed Inputs

## User Job
Widen read-only function parameters so callers can pass `&str`, `String`, or custom domain newtypes (`TrackingCode`) seamlessly.

## Why `AsRef<T>` Exists Beyond Deref Coercion
- **Deref coercion** (`&String` -> `&str`) applies **only to references**, never to owned values passed by value, and should not be implemented on domain newtypes (`TrackingCode`).
- **`AsRef<T>`** lets a function accept **both references and owned values** by borrowing them as `&T`.

## CXB Parcels Pattern
```rust
impl AsRef<str> for TrackingCode {
    fn as_ref(&self) -> &str {
        &self.0
    }
}

fn in_new_york(code: impl AsRef<str>) -> bool {
    code.as_ref().ends_with("-NY")
}
```

## Accepted Callers
`in_new_york` accepts `&str`, `String`, `&String`, `TrackingCode`, and `&TrackingCode` with zero allocations.

## Decision Rule
Use `impl AsRef<str>` on read-only parameters when callers legitimately pass custom domain wrappers alongside `&str` / `String`; keep `&str` when only standard string slices/owned `String`s are expected.
