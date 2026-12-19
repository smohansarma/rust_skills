# Manual `rustc` Compilation, `PATH` Resolution, and Setup Error Recovery

## Learning Objectives

- Compile and run a standalone `.rs` file manually with `rustc`.
- Explain why `./main` (or `.\main.exe`) is required instead of bare `main` via `PATH` resolution.
- Diagnose and recover from the two most common beginner setup errors (`command not found` and `os error 2`).

## Operational Playbook: Manual Compile and Run

1. Navigate into the folder holding `main.rs` (e.g. `println!("CXB-1042 Emma Carter 2.4 kg");`):
   ```bash
   cd parcels
   ```
2. Compile with `rustc`:
   ```bash
   rustc main.rs
   ```
3. Verify the generated executable with `ls`:
   - **macOS / Linux:** `main` and `main.rs`
   - **Windows:** `main.exe` and `main.rs`
4. Run the executable from the current folder:
   - **macOS / Linux:** `./main`
   - **Windows:** `.\main.exe`

**Expected output:**

```text
CXB-1042 Emma Carter 2.4 kg
```

## Why `./main` Instead of `main`? (`PATH` Explained)

When you type a bare command name (like `ls`, `git`, or `rustc`), the shell searches only the directories listed in the **`PATH`** environment variable (such as `/opt/homebrew/bin`, `/usr/local/bin`, `/usr/bin`, `/bin`). On macOS and Linux, the current directory (`.`) is omitted from `PATH` for safety, so `./` explicitly instructs the shell to run the executable in the current folder.

## Recovery: Two Classic Beginner Pitfalls

### Pitfall 1: `zsh: command not found: rustc` (or `cargo`)

- **Cause:** You ran `rustc` in a terminal session that was opened **before** `rustup` added `~/.cargo/bin` to `PATH`. That existing shell session still holds the old `PATH`.
- **Recovery:** Close or leave that session and **open a new terminal**, or verify `~/.cargo/bin` is listed on `PATH`.

### Pitfall 2: `error: couldn't read 'main.rs': No such file or directory (os error 2)`

- **Cause:** A fresh terminal starts in your home folder, while `main.rs` lives inside a subfolder (such as `parcels`).
- **Recovery:** Your file is fine—run `pwd` and `ls` to inspect where you are, then `cd` into the folder containing `main.rs` before running `rustc main.rs`.

## Retrieval Check

- **Retrieval prompt:** Why does bare `main` fail on macOS/Linux after `rustc main.rs`, and what causes `command not found: rustc` immediately after a fresh `rustup` installation?
