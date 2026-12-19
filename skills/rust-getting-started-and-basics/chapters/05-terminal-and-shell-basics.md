# Terminal, Shell, and Prompt Essentials for Rust Developers

## Learning Objectives

- Explain why Rust developers rely on the terminal even when code editors include a Run button.
- Distinguish the **terminal** window, the **shell** program inside it, and the **prompt**.

## Why Terminal Fluency Matters in Rust

Rust developers do most building, checking, and running from the terminal. Even when an editor offers a Run button, official guides, compiler error messages, Cargo hints, and teammates assume you can run commands directly in a terminal.

## Terminal vs. Shell vs. Prompt

| Concept | Role | Examples |
| :--- | :--- | :--- |
| **Terminal** | The window application where you type text commands and view output | Terminal (macOS/Linux), Windows Terminal or PowerShell window (Windows) |
| **Shell** | The command-reading program running inside the terminal window | `zsh`, `bash` (macOS/Linux), `powershell` (e.g., PowerShell 7.4.6 on Windows) |
| **Prompt** | Short status line ending in a symbol indicating the shell is waiting for input | `tom@mac ~ %` (`$` or `%` on macOS/Linux), `PS C:\Users\Tom>` (Windows) |

For the purposes of this course, `zsh`, `bash`, and `powershell` behave nearly identically for navigating folders and running `rustc` and `cargo`.

## Retrieval Check

- **Retrieval prompt:** In `tom@mac ~ %`, what is the terminal, what is the shell, and what does the `%` (or `$`) prompt indicate?
