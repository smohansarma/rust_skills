# std::fs File I/O, Validated JSON Serialization, and Atomic Saves

## User Job

Persist domain data to disk with `std::fs` and `serde_json`, close deserialization bypasses with `#[serde(try_from)]` validation gates, surface disk vs. JSON errors cleanly via `StoreError`, and prevent file corruption with buffered flushing and atomic temp-file renames.

## Learning Objectives

After completing this chapter, you will be able to:
- Read and write files with `std::fs::read_to_string`, `fs::write`, and `BufReader::lines()`.
- Distinguish borrowed `&Path` from owned `PathBuf` and construct cross-platform paths with `.join()`.
- Handle first-run missing files cleanly using `io::ErrorKind::NotFound`.
- Configure `serde` + `serde_json` and enforce `FromStr` / domain invariants during deserialization via `#[serde(try_from = ..., into = ...)]`.
- Combine disk and parse errors in `StoreError` using `From` implementations.
- Implement corruption-resistant saves using `BufWriter::new`, explicit `writer.flush()?`, a `.json.tmp` staging file, and `fs::rename`.

---

## 1. Why Persistence Is Needed and `std::fs` Basics

> **Note on Module 8 Preview vs. Module 9 Implementation:** Module 8's closing recap briefly previewed storing depot data in `depot.csv`, whereas Module 9's actual implementation persists parcels in JSON (`parcels.json`) using `serde` and `serde_json`.

When you run `cargo run -p parcels-cli` and register parcels in RAM, that in-memory list disappears as soon as the program exits (`Desk closed.`). Module 9 adds persistent file storage by serializing parcels to JSON, loading them back safely, and handling corrupted files.

### Whole-File I/O in `std::fs`

Rust's filesystem utilities live in `std::fs`, where `fs::read_to_string` reads an entire file into a `String` and `fs::write` writes text to a file. In `parcels-core/src/store.rs`:

```rust
fn read(path: &Path) -> io::Result<String> {
    fs::read_to_string(path)
}

fn save(path: &Path, t: &str) -> io::Result<()> {
    fs::write(path, t)
}
```

### `&Path` vs. `PathBuf`

Rust models filesystem paths with two types parallel to text:
- **`&Path`** is a borrowed path view (parallel to `&str`).
- **`PathBuf`** is an owned path (parallel to `String`).

Calling `.join(...)` on a `Path` builds an owned `PathBuf` using the operating system's native path separator:

```rust
let dir = Path::new("data");
let file_path: PathBuf = dir.join("parcels.json");
```

### Handling First-Run Missing Files (`ErrorKind::NotFound`)

`fs::read_to_string` and `fs::write` return `io::Result<T>` (`Ok(T)` or `Err(io::Error)`). Inspecting `e.kind()` distinguishes causes such as a missing file from permission denied, allowing `load` to start with an empty `Vec::new()` on first run while propagating real disk errors:

```rust
match fs::read_to_string(path) {
    Ok(text) => { /* deserialize */ }
    Err(e) if e.kind() == io::ErrorKind::NotFound => return Ok(Vec::new()),
    Err(e) => return Err(e.into()),
}
```

### Incremental Line Streaming with `BufReader`

To read a growing log file incrementally without loading the entire file into memory at once, wrap `File::open(path)?` in `BufReader::new(file)` and iterate over `reader.lines()`. Shown in `parcels-core/src/scan.rs`:

```rust
let file = File::open(path)?;
let reader = BufReader::new(file);
for line in reader.lines() {
    scans.push(parse_scan(&line?));
}
```

`BufReader` reads in large blocks and yields one `io::Result<String>` per line.

---

## 2. Format-Independent Serialization with `serde` and `serde_json`

JSON is a text format of names and values inside curly braces (`{ ... }`). Converting a Rust value into text is **serializing**, and reading text back into Rust values is **deserializing**.

In `parcels-core/Cargo.toml`:

```toml
[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

The lasting design idea is decoupling data-shape description (`serde` with `derive`) from any specific format crate (`serde_json`): types describe their fields once, while format crates handle encoding and decoding.

Deriving `Serialize` and `Deserialize` on `Parcel` and `ParcelStatus` serializes a `Parcel` to a JSON object with `code`, `weight`, `city`, and `status`, and serializes data-carrying enum variants like `OutForDelivery` (carrying a van number) as JSON objects holding their variant payload.

---

## 3. Closing Deserialization Validation Bypasses with `#[serde(try_from)]`

### Warning: Plain `#[derive(Deserialize)]` Bypasses `FromStr`

Adding `#[derive(Serialize, Deserialize)]` directly onto a validated newtype like `TrackingCode(String)` allows `serde_json` to read `"hello"` straight into `TrackingCode` **without calling `from_str`**.

To force every deserialized `TrackingCode` through validation (`s.parse()`), configure `#[serde(try_from = "String", into = "String")]` in `parcels-core/src/tracking.rs` alongside `TryFrom<String>` and `From<TrackingCode> for String`:

- Deserialization goes through `impl TryFrom<String> for TrackingCode` (which calls `s.parse()`).
- Serialization goes through `impl From<TrackingCode> for String` (returning `c.0`).

### Validating Multi-Field / Numeric Invariants (`ParcelRecord`)

Cross-field or numeric invariants require the exact same gate. Without one, a hand-edited `parcels.json` could load a `50,000` g parcel, bypassing `Parcel::register`'s `30,000` g weight limit.

In `parcels-core/src/parcel.rs`, `Parcel` uses an unchecked intermediate `ParcelRecord` struct:

```rust
#[derive(Serialize, Deserialize)]
#[serde(try_from = "ParcelRecord")]
pub struct Parcel {
    // ...
}
```

`serde` deserializes the raw JSON into `ParcelRecord` first, then calls `TryFrom<ParcelRecord> for Parcel` to enforce the `30,000` g limit and other invariants before constructing a `Parcel`.

---

## 4. `StoreError`: Combining Disk and JSON Failures

In `parcels-core/src/store.rs`, `StoreError` separates disk I/O errors from JSON/validation errors while enabling seamless `?` propagation via `From` implementations:

```rust
#[derive(Debug)]
pub enum StoreError {
    Io(io::Error),
    Json(serde_json::Error),
}

impl From<io::Error> for StoreError {
    fn from(e: io::Error) -> Self {
        StoreError::Io(e)
    }
}

impl From<serde_json::Error> for StoreError {
    fn from(e: serde_json::Error) -> Self {
        StoreError::Json(e)
    }
}
```

When `parcels.json` is manually edited to drop a digit from a tracking code, loading halts cleanly with `StoreError::Json` containing the parse/validation error message plus the exact **line and column**, keeping invalid data out of the program.

---

## 5. Buffered Writes, Explicit Flush, and Atomic Saves

### Why `writer.flush()?` Is Mandatory with `BufWriter`

`save` wraps the output file in `BufWriter::new(file)` to batch writes efficiently for `serde_json::to_writer_pretty(&mut writer, parcels)?`. Because `Drop::drop` returns `()`, `BufWriter`'s automatic drop-time flush **silently discards any final flush error**. You must call `writer.flush()?` explicitly so any disk write failure surfaces as `StoreError::Io`.

### Why Direct `File::create` Risks Data Loss—and the Atomic Temp-File Rename Fix

Because `File::create(path)` truncates an existing file to zero bytes immediately, writing directly to `parcels.json` destroys the previous contents before the new JSON is written; any mid-write failure leaves a half-written, corrupted file.

The final, corruption-resistant `save` implementation writes to a temporary file in the same directory, flushes explicitly, and atomically replaces the target with `fs::rename`:

```rust
let tmp = path.with_extension("json.tmp");
let mut writer = BufWriter::new(File::create(&tmp)?);
serde_json::to_writer_pretty(&mut writer, parcels)?;
writer.flush()?;
fs::rename(&tmp, path)?;
Ok(())
```

If serializing or flushing fails midway, `parcels.json` remains intact with the last valid parcel list.

---

## Common Misconceptions

- **Misconception**: `#[derive(Deserialize)]` automatically runs `FromStr` or constructor checks on structs and newtypes.
  - **Correction**: `#[derive(Deserialize)]` populates fields directly; you must add `#[serde(try_from = ...)]` to enforce `TrackingCode::from_str` and `Parcel`'s `30,000` g weight limit.
- **Misconception**: `BufWriter` flushes safely when it goes out of scope, so `writer.flush()?` is redundant.
  - **Correction**: `Drop::drop` cannot return a `Result`, so `BufWriter` silently swallows any I/O error during drop-time flushing.

---

## Retrieval & Transfer Checks (Generator-Created Adaptation)

> **Note (Inference):** The prompts below are generator-created retrieval and transfer checks derived from the source demonstrations; they are not verbatim course quiz items.

1. **Retrieval**: Why does `load` match `e.kind() == ErrorKind::NotFound` instead of treating all `io::Error` values as an empty `Vec`?
2. **Retrieval**: Explain what happens to `parcels.json` if a power loss or disk-full error occurs midway through `serde_json::to_writer_pretty` under (a) direct `File::create(path)` vs. (b) `path.with_extension("json.tmp")` + `writer.flush()?` + `fs::rename(&tmp, path)?`.
3. **Transfer**: Suppose `Parcel` gains a second validated newtype `CityCode(String)` parsed via `FromStr`. Without any `serde` attributes, what happens when a hand-edited JSON file contains `"city": ""`, and which two trait implementations plus `#[serde(...)]` attribute prevent that invalid value from loading?
