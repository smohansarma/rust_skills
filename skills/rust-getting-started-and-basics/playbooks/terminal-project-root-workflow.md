# Terminal Shortcuts and Project-Root Discipline

## Daily Terminal Shortcuts

- **Up Arrow (`↑`):** Recall your previous command instead of retyping it.
- **Tab (`Tab`):** Autocomplete file and folder names accurately.

## Project-Root Discipline

Every command in this course runs from a terminal whose working directory is **inside the project folder** (later via `cargo run` inside `cxb-parcels`):

- Wrong location: running `rustc main.rs` from a parent/unrelated folder (`parcels % rustc main.rs`) when your Cargo project lives in `cxb-parcels`.
- Right location: `cxb-parcels % cargo run`.

## Recovery Rule

Whenever a terminal command reports that it cannot find a file or `Cargo.toml`, **check your current working directory first** (`pwd` and `ls`), then `cd` into the project root before retrying.
