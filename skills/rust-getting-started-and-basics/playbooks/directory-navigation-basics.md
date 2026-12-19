# Working Directory Navigation (`pwd`, `ls`, `cd`)

## The Working Directory Rule

The terminal always operates inside **one folder at a time**, called the **working directory** (*directory* means folder). Every relative file path and Cargo command executes from that current folder.

## Essential Navigation Commands

| Command | Purpose | Example Output / Effect |
| :--- | :--- | :--- |
| `pwd` | Print working directory | `/Users/tom` on macOS/Linux (`\` with drive letter such as `C:\Users\Tom` on Windows) |
| `ls` | List files and subfolders in the current directory | `Desktop  notes.txt  parcels` |
| `cd <name>` | Change directory into a subfolder | `cd parcels` moves into the `parcels` folder |
| `cd ..` | Move up one directory level (to the parent folder) | Returns from `parcels` back up to `/Users/tom` |

## Validation Check

Before compiling or running a Rust file or Cargo project, verify your location:

```bash
pwd
ls
```

**Expected state:** `ls` shows `main.rs` (for standalone `rustc` exercises) or `Cargo.toml` and `src/` (for Cargo projects).
