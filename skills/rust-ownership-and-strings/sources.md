# Sources and coverage

Check course coverage, find original timestamps, or verify a claim. Partial or failed sources are listed explicitly.

## Course sources

| Source | Creator | Platform | Coverage | Notes |
|---|---|---|---|---|
| [RUST Full Course in 4 Hours [FREE]](https://www.youtube.com/watch?v=7eInvwz7m7U) | Cloud X Berry | youtube | complete | — |

## Course accounting

- Course coverage: **complete**
- Inputs checked: 1
- Inspection reports: 1

| Item | Kind | Status | Coverage | Source ID |
|---|---|---|---|---|
| RUST Full Course in 4 Hours [FREE] | active-source | accessible | complete | youtube-7eInvwz7m7U |
| RUST Full Course in 4 Hours [FREE] | inspection-entry | accessible | — | youtube-7eInvwz7m7U |


## Claim timestamps

- `claim-skill-stack-heap` — Fixed-size values live in fast LIFO stack frames, whereas runtime-sized or growable data such as String stores a 3-field header (ptr, len, cap) on the stack pointing to character bytes on the heap. _(high, observed; [RUST Full Course in 4 Hours [FREE] 49:40-51:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2980) (speech+visual+ocr))_
- `claim-skill-ownership-drop` — Every value has one owner at a time and is dropped deterministically at scope exit in reverse creation order without a runtime garbage collector. _(high, observed; [RUST Full Course in 4 Hours [FREE] 52:31-01:04:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3151) (speech+visual+ocr))_
- `claim-skill-move-copy-clone` — Stack-only types implement Copy (implicit cheap byte copy), while heap-owning types like String move their 24-byte stack header (E0382 on reuse) unless explicitly deep-copied via .clone(). _(high, observed; [RUST Full Course in 4 Hours [FREE] 53:39-57:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3218) (speech+visual+ocr))_
- `claim-skill-borrowing-nll` — Borrowing enforces 'many immutable readers (&T) or one mutable writer (&mut T)' and prevents dangling references (E0515) and data races at compile time, with borrows ending at last use (NLL). _(high, observed; [RUST Full Course in 4 Hours [FREE] 58:53-04:32:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3533) (speech+visual+ocr))_
- `claim-skill-strings-utf8` — String owns heap text while &str borrows a view; functions accept &str to read, accept or return String to own/build text, and UTF-8 means .len() counts bytes (1-4 per char) rather than characters. _(high, observed; [RUST Full Course in 4 Hours [FREE] 01:05:48-01:09:43](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3948) (speech+visual))_
- `claim-lp-roadmap` — Module 3 previews stack vs. heap storage, moves vs. Copy/Clone, borrowing, GC-free cleanup, and String vs. &str slices before Lecture 13. _(high, observed; [RUST Full Course in 4 Hours [FREE] 48:59-49:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2938) (speech+visual))_
- `claim-ch01-stack` — Stack frames store compile-time known-size values (u32, bool, [u32; 3]) in LIFO order, while runtime-sized input like stdin::read_line requires heap allocation. _(high, observed; [RUST Full Course in 4 Hours [FREE] 49:40-51:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2980) (speech+visual+ocr))_
- `claim-ch01-string-layout` — String::from("CXB-1042") starts with stack header (ptr 0x7A10, len 8, cap 8) pointing to heap bytes and reallocates to a new heap block when push_str("-EXP") exceeds cap. _(high, observed; [RUST Full Course in 4 Hours [FREE] 51:17-52:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3077) (speech+visual+ocr))_
- `claim-ch02-three-rules` — Rust enforces single ownership across lexical { } scopes (illustrated by CXB Parcels handoffs from code to sorted) and frees the heap value at scope exit. _(high, observed; [RUST Full Course in 4 Hours [FREE] 52:20-53:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3140) (speech+visual+ocr))_
- `claim-ch03-raii-drop` — Rust inserts compile-time cleanup at closing braces for memory and OS resources (files, sockets, locks), dropping same-scope values in reverse creation order (BufWriter before File). _(high, observed; [RUST Full Course in 4 Hours [FREE] 01:03:28-01:04:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3807) (speech+visual+ocr))_
- `claim-ref-drop-limits` — Types customize cleanup via Drop (Module 8); safe Rust prevents use-after-free and double free at compile time, though leaks remain possible in unusual cases (Module 10). _(high, observed; [RUST Full Course in 4 Hours [FREE] 01:05:18-01:05:46](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3917) (speech+visual+ocr))_
- `claim-ch04-moves-e0382` — Assigning or passing a String moves its 24-byte stack header without copying heap bytes, invalidating the prior binding statically (E0382) so blind .clone() should be avoided. _(high, observed; [RUST Full Course in 4 Hours [FREE] 53:11-55:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3190) (speech+visual+ocr))_
- `claim-pb-early-drop` — Moved values are never dropped at their old variable name, and calling drop(buffer) takes ownership to free a 50 MB buffer immediately before downstream calls. _(high, observed; [RUST Full Course in 4 Hours [FREE] 01:04:51-01:05:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3890) (speech+visual+ocr))_
- `claim-ch05-copy-clone` — Numeric types, bool, char, &T, and all-Copy tuples/arrays implement Copy (stack-only byte copy), whereas String requires explicit .clone() for an independent heap duplicate. _(high, observed; [RUST Full Course in 4 Hours [FREE] 55:24-57:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3324) (speech+visual+ocr))_
- `claim-ch06-shared-borrow` — Shared references (&T) borrow read-only without moving (E0596 on mutation), forbid returning references to local variables (E0515 / E0106), and have zero runtime overhead. _(high, observed; [RUST Full Course in 4 Hours [FREE] 57:37-01:00:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3457) (speech+visual+ocr))_
- `claim-ch07-mut-borrow` — Mutable references (&mut T) enforce 'many readers or one writer' (rejecting E0499), end at their last use (NLL), and prevent multi-threaded data races at compile time. _(high, observed; [RUST Full Course in 4 Hours [FREE] 01:00:31-01:03:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3631) (speech+visual+ocr))_
- `claim-ch07-e0502-visual` — Borrowing &weights[0] across weights.push(2300) triggers E0502 because Vec reallocation frees the old heap block; copying out the u32 or printing first before push resolves it. _(high, observed; [RUST Full Course in 4 Hours [FREE] 01:01:39-01:02:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3698) (speech+visual+ocr))_
- `claim-ch08-string-vs-str-visual` — Owned String holds (ptr, len, cap) for heap text while borrowed &str holds (ptr, len) viewing immutable binary literals or heap buffers. _(high, observed; [RUST Full Course in 4 Hours [FREE] 01:05:46-01:06:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3946) (speech+visual))_
- `claim-ch08-slices-params` — Slicing a String borrows without allocating under borrow-checker rules, functions prefer &str over &String to read text, &[T] generalizes slices, and non-ASCII/out-of-bounds slicing hazards require care. _(high, observed; [RUST Full Course in 4 Hours [FREE] 01:06:53-01:08:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4013) (speech+visual))_
- `claim-ch09-utf8-visual` — UTF-8 encodes characters in 1-4 bytes so "Zürich".len() returns 7 bytes (5A C3 BC 72 69 63 68) while .chars().count() returns 6 (distinct from grapheme clusters). _(high, observed; [RUST Full Course in 4 Hours [FREE] 01:08:53-01:10:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4132) (speech+visual))_
- `claim-ch09-methods-recap` — Rust forbids city[0] and panics on mid-char slicing (&city[0..2]); safe methods split into view slices (.trim, .split) vs. owned Strings (.to_uppercase, format!), synthesizing Module 3. _(high, observed; [RUST Full Course in 4 Hours [FREE] 01:10:00-04:32:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4200) (speech+visual))_
- `claim-pb-string-utf8` — Synthesizes the course's String vs. &str parameter rules, slicing constraints, and UTF-8 safe method pipeline into a unified text-handling playbook. _(high, inferred; [RUST Full Course in 4 Hours [FREE] 01:05:46-01:11:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3946) (speech+visual))_
- `claim-pb-borrow-recovery` — Organizes the course's demonstrated E0382, E0596, E0515, E0106, E0499, and E0502 compiler diagnostics into an error-code recovery playbook. _(high, inferred; [RUST Full Course in 4 Hours [FREE] 53:48-01:03:07](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3228) (speech+visual+ocr))_
- `claim-ref-decision-rules` — Distills the source's borrow-vs-clone, E0502 resolution, &str-vs-String signature, and slice-vs-String method rules into quick-lookup tables. _(high, inferred; [RUST Full Course in 4 Hours [FREE] 56:43-01:11:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3402) (speech+visual+ocr))_
- `claim-ex-practice-set` — Author-synthesized practice tasks, progressive hints, and retry loop built directly from the course's demonstrated code snippets, compiler errors, and UTF-8 examples. _(high, inferred; [RUST Full Course in 4 Hours [FREE] 51:33-01:11:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3093) (speech+visual+ocr))_
- `claim-sol-rubric` — After-attempt solutions and 12-point scored rubric synthesized from the course's verified cargo check diagnostics, memory layouts, and runtime outputs. _(high, inferred; [RUST Full Course in 4 Hours [FREE] 51:33-01:11:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=3093) (speech+visual+ocr))_

## Included visual evidence

- [Visual: Code (String::from("CXB-1042") + push_str("-EXP")) paired with String stack header (ptr: 0x7A10, len: 8, cap: 8) pointing to heap byte array.](assets/string-stack-heap-layout.png) (supports `claim-ch01-string-layout`)
- [Visual: Three-panel diagram summarizing Rust's ownership rules: (1) every value has an owner, (2) one owner at a time (code -> sorted), (3) dropped/freed at { } scope end.](assets/three-ownership-rules.png) (supports `claim-ch02-three-rules`)
- [Visual: Two-frame sequence showing E0502 where weights.push(2300) reallocates the Vec heap buffer (cap 3->6) leaving first: &u32 pointing at freed memory, followed by the two fixes.](assets/vec-reallocation-e0502-and-fixes.png) (supports `claim-ch07-e0502-visual`)
- [Visual: Stack-vs-heap diagram comparing owned String (ptr, len, cap) with borrowed &str slice (ptr, len) pointing into the heap buffer.](assets/string-vs-str-memory-diagram.png) (supports `claim-ch08-string-vs-str-visual`)
- [Visual: Code comparing city.len() and city.chars().count() on "Zürich", with hex byte breakdown (5A, C3 BC, 72, 69, 63, 68 = 7 bytes).](assets/utf8-zurich-bytes-vs-chars.png) (supports `claim-ch09-utf8-visual`)
