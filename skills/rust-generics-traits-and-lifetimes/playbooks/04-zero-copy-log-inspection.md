# Playbook 4: Structuring High-Volume Zero-Copy Log Inspection

## User Job
Decide whether a high-volume text parser (like CXB Parcels `scanner.log`) should borrow `&str` slices via a lifetime-annotated struct or allocate owned `String` fields.

## When to Use
Use this playbook when inspecting large line-oriented logs (e.g., 194,452 lines/day of `09:14:22 SC-07 CXB-48213-NY Arrived`) where most records are filtered or discarded immediately.

## Procedure
1. **Assess retention vs. discard ratio:**
   - If lines are inspected one at a time and immediately discarded (searching, filtering, counting), choose **zero-copy borrowing** (`ScanLine<'a>`) so each line copies 0 bytes and avoids four heap `String` allocations.
   - If parsed records must outlive the line buffer (e.g., stored in a cross-iteration `Vec` or sent to another thread), choose an **owned struct** with `String` fields.
2. **Read the borrow boundary:**
   - Borrowed records stay valid only while the source line buffer remains unmodified and in scope.

## Expected State
- Transient log inspection performs zero heap allocations per parsed field (`time`, `scanner`, `code`, `event`).
- Persistent records use owned `String` fields when retention across loop turns or threads is required.

## Validation
- Run `cargo check` to confirm borrowed `ScanLine<'_>` usage does not escape the line buffer's scope.
- Run `cargo test` against representative valid and malformed log lines.

## Recovery
- If collecting `ScanLine<'_>` across loop iterations fails with `error[E0597]` (`line` does not live long enough), either move processing (`search_one(&scan)`) inside the loop while `line` is alive, or switch the stored struct to owned `String` fields.
- Never attempt to silence the error by changing input parameters to `&'static str`.
