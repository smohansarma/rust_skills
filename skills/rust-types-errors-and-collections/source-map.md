# Source map

Full chronological index of ideas, examples, caveats, predictions, and open questions from the source material.

## RUST Full Course in 4 Hours [FREE]

### [01:13:02-01:13:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4381) · claim · `s28-module4-overview`

Module 4 turns a parcel from loose variables into custom types using structs, methods, #[derive], enums with data, match/if let/let else, and a self-validating TrackingCode type.

Roadmap shows 5 topics: 1 Structs, 2 Methods, 3 Enums, 4 Match, 5 Tracking Code. Preview frame shows pub struct TrackingCode(String); with parse(text: &str) -> Result<Self, String> checking text.len() != 12 || !text.starts_with("CXB-").

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:13:40-01:13:55](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4420) · reason · `s29-loose-variables-problem-reason`

Keeping tracking code, weight, and city as separate variables forces multi-parameter functions and expresses no structural link between them; a struct groups them into one type.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:13:55-01:14:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4435) · definition · `s29-struct-definition-instantiation-access`

A struct defines a custom type of typed named fields; you construct a value with StructName { field: value, ... } and read fields with dot syntax (parcel.city).

On-screen code: struct Parcel { code: String, weight_grams: u32, city: String, } and let parcel = Parcel { code: String::from("CXB-01042-NY"), weight_grams: 1200, city: String::from("New York"), }; println!("{}", parcel.city);.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:14:27-01:14:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4467) · qualification · `s29-struct-mutability-qualification`

To mutate a struct's field, the entire variable binding must be declared mut; Rust does not allow marking only one field mutable.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:14:32-01:14:43](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4471) · distinction · `s29-struct-vs-tuple-distinction`

Unlike a tuple—which stores values only by position—a struct names every part so the code documents what each value means.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:14:43-01:14:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4483) · claim · `s29-struct-ownership-and-move`

A struct owns its fields: dropping a Parcel frees both owned String heap allocations, and moving a Parcel moves all three fields together.

Visuals depict Parcel holding heap pointers for code and city, and all three fields moving together on a conveyor.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:14:56-01:15:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4495) · definition · `s29-impl-methods-definition`

Functions attached to a type go in an impl (implementation) block; methods take a self parameter and are called on a value with dot notation.

Code: impl Parcel { fn price_cents(&self) -> u32 { match self.weight_grams { 0..=999 => 450, 1000..=4999 => 790, 5000..=19999 => 1490, _ => 2900, } } }, called as parcel.price_cents().

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:15:26-01:15:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4526) · distinction · `s29-self-receiver-modes-distinction`

A method's first parameter determines its access: &self reads (borrows), &mut self mutates, and plain self takes ownership and consumes the value.

Code: fn reweigh(&mut self, grams: u32) { self.weight_grams = grams; } and fn into_label(self) -> String { format!("{} {}", self.code, self.city) }, after which the parcel is moved and unusable.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:15:53-01:16:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4552) · claim · `s29-method-auto-borrowing-claim`

You do not write & at method call sites; Rust inspects the method signature and automatically borrows the receiver as needed.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:16:00-01:16:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4559) · definition · `s29-associated-functions-and-new`

Functions in an impl block without self are associated functions called with Type::name(...); Self (capital S) refers to the enclosing type, and new is a convention rather than a keyword.

Examples: Parcel::new(...) returning Self and String::from(...). Slide lists Rust keywords (fn, let, impl, struct, match, self) vs 'new' ('just a name').

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:16:31-01:16:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4591) · warning · `s29-missing-debug-error-warning`

Printing a custom struct with {:?} fails cargo check with error[E0277] because structs do not implement Debug automatically.

Terminal output shows: error[E0277]: `Parcel` doesn't implement `Debug`, with compiler note suggesting `#[derive(Debug)]`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:16:49-01:17:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4609) · example · `s29-derive-attribute-example`

The #[derive(...)] compiler attribute invokes a macro to generate Debug, Clone, and PartialEq implementations automatically.

Code: #[derive(Debug, Clone, PartialEq)] struct Parcel { ... }; let copy = parcel.clone(); println!("{}", parcel == copy);. Debug prints type and fields, Clone clones each field, and PartialEq checks equality across all fields.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:17:21-01:17:29](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4641) · qualification · `s29-traits-deferred-qualification`

Debug, Clone, and PartialEq are traits (covered in Module 8); derive simply asks the compiler to write the standard implementation.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:17:29-01:17:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4649) · question · `s29-parcel-step-missing-question`

How should a Parcel represent which delivery step it is currently at?

Transition visual asks "Where is the parcel now?" (on the belt? in the van? handed over?).

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:17:50-01:18:07](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4670) · counterpoint · `s30-string-status-counterpoint`

Storing status as a String fails silently on typos: a misspelled status like "deliverd" still compiles while equality checks fail at runtime.

Code: parcel.status = String::from("deliverd"); if parcel.status == "delivered" { text_customer(&parcel); }.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:18:07-01:18:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4686) · counterpoint · `s30-bool-flags-counterpoint`

Using multiple bool fields (is_sorted, is_delivered, is_returned) permits contradictory states like delivered and returned at the same time.

Every caller would have to manually guard against invalid combinations.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:18:21-01:18:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4701) · definition · `s30-enum-definition-and-safety`

An enum (enumeration) defines a fixed set of mutually exclusive choices called variants, written EnumName::Variant, with unknown variants caught at compile time.

Code: enum ParcelStatus { Received, Sorted, OutForDelivery, Delivered, Returned, } and let status = ParcelStatus::Delivrred; (triggers compile error).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:18:58-01:19:19](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4737) · definition · `s30-enum-variants-with-data`

Rust enum variants can carry their own data: OutForDelivery { van: u8 } holds a van number and Returned { reason: String } holds a reason, while other variants carry nothing.

Code: enum ParcelStatus { Received, Sorted, OutForDelivery { van: u8 }, Delivered, Returned { reason: String }, }.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:19:19-01:19:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4759) · reason · `s30-illegal-states-unrepresentable-reason`

Attaching data only to the relevant enum variants makes invalid combinations unrepresentable in the type system.

A van number exists only while OutForDelivery and a reason exists only when Returned, eliminating empty fields on parcels still at the desk.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:19:33-01:19:55](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4773) · recommendation · `s30-variant-three-shapes-recommendation`

Enum variants come in three shapes matching structs—unit, struct-like { field: Type }, and tuple-like (Type)—and named fields are clearer when meaning isn't obvious.

Compares Sorted (unit), OutForDelivery { van: u8 } (named), and positional Returned(String) vs Returned { reason: String }.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:19:55-01:20:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4794) · example · `s30-parcel-status-field-example`

Parcel adds a status: ParcelStatus field initialized to ParcelStatus::Received in Parcel::new; reassigning status drops the previous variant and replaces it.

Code: impl Parcel { fn new(code: String, weight_grams: u32, city: String) -> Self { Self { code, weight_grams, city, status: ParcelStatus::Received } } }; later set to ParcelStatus::OutForDelivery { van: 3 }.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:20:13-01:20:35](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4813) · warning · `s30-enum-memory-size-warning`

An enum takes space for its largest variant plus a hidden discriminant tag, which Rust may pack into unused data space—so never assume an exact byte size.

Diagram shows Returned (reason: String) as the largest variant alongside a hidden tag value (0..4).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:20:35-01:21:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4834) · example · `s30-enum-impl-match-derive-example`

Enums can have impl blocks with methods using match (one arm per variant) and support #[derive(Debug, PartialEq)].

Code on screen: impl ParcelStatus { fn is_final(&self) -> bool { match self { ParcelStatus::Received => false, ParcelStatus::Sorted => false, ParcelStatus::OutForDelivery { .. } => false, ParcelStatus::Delivered => true, ParcelStatus::Returned { .. } => true, } } }. Debug prints e.g. OutForDelivery { van: 3 } and PartialEq enables ==.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:21:05-01:21:23](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4865) · example · `s30-result-and-option-stdlib-enums`

Rust's standard library Result<T, E> (Ok(T), Err(E)) is an enum with data, and Option<T> (Module 5) is an enum representing optional/missing values.

Visual shows pub enum Result<T, E> { Ok(T), Err(E), } with "1200".parse() -> Ok and "12oo".parse() -> Err.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:21:23-01:21:30](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4882) · open-question · `s30-reacting-to-variants-open-question`

How should code cleanly react to each enum variant beyond basic equality checks? (Deferred to the next lecture on match, if let, and let else.)

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:21:30-01:21:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4889) · example · `su-l23-status-line-match`

status_line matches on &ParcelStatus with one arm per enum variant to format a tracking page line.

fn status_line(status: &ParcelStatus) -> String matches on status with arms for Received | Sorted, OutForDelivery { van }, Delivered, and Returned { reason }, returning formatted Strings for the tracking UI.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:21:48-01:21:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4907) · definition · `su-l23-or-pattern`

A vertical bar (|) in a match arm joins multiple patterns with OR semantics so variants share one body.

ParcelStatus::Received | ParcelStatus::Sorted => { String::from("At the depot") } handles both Received and Sorted variants in a single arm.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:21:57-01:22:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4916) · definition · `su-l23-destructuring`

Destructuring in a match pattern checks the enum variant and binds its inner fields into local variables.

Matching ParcelStatus::OutForDelivery { van } and ParcelStatus::Returned { reason } pulls the variant's named field (van or reason) into a new variable available in that arm's body.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:22:17-01:22:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4936) · recommendation · `su-l23-match-on-reference`

When only reading data, match on a reference (&ParcelStatus) so fields are borrowed (&u8, &String) instead of moved.

Matching on &ParcelStatus binds van: &u8 and reason: &String, keeping the status whole inside the Parcel. Matching on an owned ParcelStatus would move the non-Copy reason String out of the parcel.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:22:37-01:23:03](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4956) · claim · `su-l23-exhaustive-e0004`

Adding a new enum variant causes cargo check to fail with error[E0004] at every non-exhaustive match, listing all sites to update.

Adding ParcelStatus::Lost triggers error[E0004]: non-exhaustive patterns: `&ParcelStatus::Lost` not covered across status_line, is_final, and label_color, giving a compiler-verified checklist in large codebases.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:23:03-01:23:19](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4982) · warning · `su-l23-underscore-warning`

Avoid a catch-all _ arm on enums you own because new variants fall into it silently without a compiler warning.

If status_line ends with `_ => String::from("At the depot")`, adding Lost compiles cleanly with cargo check and wrongly displays "At the depot" for a lost parcel. Naming every variant explicitly preserves exhaustiveness checks.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:23:19-01:23:42](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4999) · definition · `su-l23-match-guard`

A match guard adds an if condition after a pattern to refine when the arm matches.

ParcelStatus::OutForDelivery { van } if *van > 5 => format!("On contractor van {van}") distinguishes contractor vans (> 5) from depot vans (1..=5). Because van is &u8, *van dereferences it for comparison.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:23:42-01:23:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5022) · qualification · `su-l23-guard-exhaustiveness-qual`

The Rust compiler does not inspect match guard expressions for exhaustiveness, so an unguarded fallback arm is still required.

Even if guards logically cover all cases, an unguarded arm (e.g., ParcelStatus::OutForDelivery { van } => ...) must remain after the guarded arm for the match to compile.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:23:53-01:24:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5032) · definition · `su-l23-at-binding`

The @ operator tests a value against a pattern (such as a range) while binding the matched value to a variable.

In handling_note(weight_grams: u32), the arm `heavy @ 20_000.. => format!("Heavy: {heavy} g")` checks that weight_grams is at least 20,000 and binds it to `heavy` for use in the arm body.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:24:08-01:24:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5048) · claim · `su-l23-struct-destructuring-let`

Patterns work on structs in let statements, using .. inside braces to ignore unmentioned fields.

One let binding can destructure selected fields (such as code and weight) out of a Parcel struct while `..` ignores all remaining fields.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:24:18-01:24:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5058) · definition · `su-l23-if-let`

if let concisely matches a single pattern when you only care about one variant, optionally with an else branch.

`if let ParcelStatus::Returned { reason } = &parcel.status { println!("Reason: {reason}"); }` runs the block only when the status is Returned, avoiding a full match when other variants do nothing (or share one else block).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:24:36-01:25:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5076) · definition · `su-l23-let-else`

let else binds pattern variables for the rest of the enclosing scope or requires the else block to diverge (e.g., return).

`let ParcelStatus::OutForDelivery { van } = &parcel.status else { println!("Not on a van"); return; };` makes `van` available in the outer function body and keeps the main path flat without nesting. The compiler enforces that the else block always leaves the current path.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:25:02-01:25:12](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5101) · distinction · `su-l23-match-vs-if-let-else`

match handles every enum variant exhaustively (catching new variants at compile time), whereas if let and let else handle only one variant.

Use match when all variants matter so the compiler flags missing arms when the enum grows; use if let or let else when only a single variant is relevant.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:25:12-01:25:45](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5112) · reason · `su-l24-plain-string-risk`

Representing a structured tracking code (CXB-12345-NY) as a plain String forces repeated runtime checks and risks invalid values slipping through.

Because any String (e.g., "" or "hello") fits a String field, every function like sort, load_van, and print_label must re-check the format or rely on callers; if one place (like print_label) omits the check, bad codes reach the printer.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:25:45-01:25:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5145) · reason · `su-l24-swapped-string-args`

When multiple fields share the same raw type (String for code and city), swapping arguments compiles silently.

If Parcel::new takes code: String and city: String, passing city and code in the wrong order still type-checks and compiles.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:25:54-01:26:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5153) · definition · `su-l24-newtype-tuple-struct`

A tuple struct has positional fields instead of named fields; wrapping one value to give it domain meaning is the newtype pattern.

`struct TrackingCode(String);` defines a single-field tuple struct wrapping a String so it becomes a distinct domain type.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:26:13-01:26:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5172) · claim · `su-l24-newtype-type-safety-zero-cost`

TrackingCode and String are distinct types to the compiler (catching swaps with E0308) with zero runtime memory overhead.

Swapping city and code in `Parcel::new(city, 1250, code)` fails cargo check with error[E0308] (`expected TrackingCode, found String` and `help: swap these arguments`). At runtime, TrackingCode has the same memory footprint as String.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:26:34-01:27:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5194) · claim · `su-l24-module-privacy-e0603`

Wrapping TrackingCode inside a mod with a private inner field prevents unvalidated construction outside the module (E0603).

Inside a `mod tracking` block, everything is private unless marked `pub`. Marking `pub struct TrackingCode(String);` exposes the type while keeping field `0` private; trying to call `TrackingCode(...)` outside `mod tracking` fails with error E0603 (constructor is private).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:27:11-01:28:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5230) · example · `su-l24-parse-constructor`

TrackingCode::parse(&str) -> Result<TrackingCode, String> validates all format invariants once before returning Ok.

Associated function `parse(text: &str) -> Result<TrackingCode, String>` checks `!text.is_ascii() || text.len() != 12`, `!text.starts_with("CXB-") || &text[9..10] != "-"`, five digit bytes, and `for b in text[10..].bytes() { if !b.is_ascii_uppercase() ... }`, returning specific Err(String) messages early and wrapping `Ok(TrackingCode(String::from(text)))` only at the end.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:28:00-01:28:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5279) · claim · `su-l24-type-proves-validity`

Because parse is the only constructor outside mod tracking, the TrackingCode type proves validation succeeded and makes methods like depot(&self) panic-free.

Functions taking TrackingCode never need to re-validate. Method `depot(&self) -> &str` slices `&self.0[10..]` safely without risking a mid-UTF-8-character panic (unlike arbitrary text such as "Zürich"), because `parse` already guaranteed every character is 1-byte ASCII; `as_str(&self) -> &str` returns `&self.0`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:28:36-01:29:01](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5315) · recommendation · `su-l24-parse-at-boundary-rec`

Validate external data once at the system boundary (e.g., the parcel desk) and convert it into a type that can only hold valid values.

At the parcel desk, user input goes through parse first: Err prompts again with the error message, while Ok constructs the Parcel so deeper depot code never sees an invalid code. This boundary-parsing habit applies in any language.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:29:01-01:29:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5341) · qualification · `su-l24-state-transitions-qual`

An enum restricts valid individual states, but rules for which state may follow which belong in methods that check before changing status.

While ParcelStatus prevents impossible combinations of fields, ordering rules (state transitions) are separate and best enforced by encapsulating the field and checking inside transition methods.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:29:11-01:30:09](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5350) · claim · `su-m4-recap-summary`

Module 4 recap: structs/impl methods (&self, &mut self, self), #[derive(Debug, Clone, PartialEq)], ParcelStatus enum, pattern matching, and TrackingCode newtype.

Recaps turning Parcel into a struct (code, weight_grams, city) with impl methods and Parcel::new, deriving Debug/Clone/PartialEq, adding ParcelStatus, matching with destructuring/guards/@-bindings/if let/let else, compiler exhaustiveness when adding Lost, and wrapping String in private TrackingCode with parse (shown visually via a simplified `if !valid(t)` sketch).

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:30:14-01:30:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5413) · claim · `su-m5-intro-overview`

Module 5 introduces Rust's approach to missing values and fallible steps without null or exceptions: Option, Result, panic!, ?, and custom error enums.

Outlines the four parts of Module 5: Option for values that may be absent, Result (and when to panic) for failures needing a reason, the ? operator to propagate errors in one character, and a custom error enum (previewed visually as ParcelError with BadCode, BadWeight, TooHeavy, InvalidTransition) so callers can react differently to each failure.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:30:50-01:31:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5449) · warning · `su-l25-sentinel-and-null-trap`

Using sentinel values (like 0 for empty) or null references is a trap because the type system does not warn callers, leading to runtime crashes.

Representing an empty shelf slot with 0 fails when a caller forgets 0 is special. Similarly, languages with null (Java, C#, JavaScript, PHP; introduced by Tony Hoare in 1965 and later called his "billion-dollar mistake") allow any reference to be null, so any dereference can crash at runtime.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:31:24-01:31:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5483) · definition · `su-l25-option-definition`

Safe Rust has no null references; optional values use the standard library enum Option<T> with variants Some(T) and None.

In safe Rust, a reference can never be null. When a value might be missing, the type declares it with Option<T> (angle brackets specify the inner type held by Some, covered further in Module 8). Example: `[Option<u32>; 4] = [Some(1250), Some(800), None, Some(2400)]`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:31:58-01:32:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5518) · claim · `su-l25-option-not-inner-e0369`

Option<u32> is a different type from u32; trying to add 100 directly fails at compile time with error E0369.

cargo check stops with E0369 (cannot add a number to an Option), forcing you to handle the None case before using the value—whereas in languages with null, the code compiles and crashes only when a slot happens to be empty.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:32:24-01:32:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5544) · example · `su-l25-option-match-if-let`

match handles both Some(weight) and None explicitly, while if let handles just the Some case.

`match slot { Some(weight) => println!("{} g", weight), None => println!("This slot is empty"), }` handles both variants; if only a full slot matters, `if let` is shorter.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:32:37-01:33:04](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5557) · warning · `su-l25-option-unwrap-expect`

unwrap and expect extract the value from Some or panic on None; they are risky for values that can genuinely be missing.

`shelf[2].unwrap()` panics with `called Option::unwrap() on a None value`. `expect` panics with a caller-provided message to aid debugging. Both are only appropriate when None represents a bug in your own code, not genuinely absent data like an empty shelf slot.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:33:04-01:33:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5584) · example · `su-l25-option-unwrap-or`

unwrap_or(default) substitutes an explicit caller-chosen fallback when an Option is None.

`load += slot.unwrap_or(0);` treats empty shelf slots as 0 g when summing van load (`[Some(1250), Some(800), None, Some(2400)]` -> 4450 g), making the default explicit rather than hidden.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:33:15-01:33:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5595) · example · `su-l25-option-map-closure`

Option::map transforms the value inside Some using a closure (|x| ...) and leaves None untouched.

`let packed = slot.map(|weight| weight + 50);` turns Some(1250) into Some(1300) and leaves None as None. A closure is an unnamed inline function written between vertical bars (covered in Module 6).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:33:37-01:33:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5616) · example · `su-l25-checked-add`

checked_add returns Option: Some(sum) if the result fits, or None on integer overflow.

Fulfills the Module 2 promise: checked_add returns an Option so match can explicitly handle overflow (None) versus a valid sum (Some).

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:33:49-01:34:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5629) · claim · `su-l25-option-ref-zero-cost`

Option<&T> takes no extra memory compared to &T because Rust uses the all-zero bit pattern (never valid for a reference) to represent None.

Both `&Parcel` and `Option<&Parcel>` are 8 bytes (on 64-bit). Since a Rust reference is never zero, Rust encodes None as all zeros (`00 00 00 00 00 00 00 00`), giving Option safety with +0 bytes overhead.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:34:02-01:34:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5641) · qualification · `su-l25-option-no-why`

Option indicates that a value is missing, not why it failed; operations like parsing invalid input need an error reason.

None carries no explanation; when a clerk enters a bad tracking code, the desk needs the reason, motivating Result.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:34:10-01:34:45](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5650) · definition · `su-l26-result-definition`

Result<T, E> is an ordinary enum (Ok(T) or Err(E)) returned as a value for operations that can fail and must explain why; nothing is thrown.

When a function can fail and the caller needs the reason, it returns `enum Result<T, E> { Ok(T), Err(E) }`. No exception is thrown or jumped; the caller has two explicit exits and cannot access T without deciding how to handle Err(E).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:34:45-01:35:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5685) · warning · `su-l26-unused-result-warning`

Ignoring a returned Result triggers a cargo check warning ('unused Result that must be used') noting an Err may go unhandled.

Calling `TrackingCode::parse(text);` without using the Result still builds (it is a warning, not a compile error), but cargo check warns that the Result may be an Err variant that should be handled—and that warning is almost always right.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:35:05-01:36:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5704) · example · `su-l26-advance-to-state-machine`

Moving Parcel into its own mod with a private status field and advance_to(&mut self, next) -> Result<(), String> enforces valid state transitions.

To prevent invalid jumps like `parcel.status = ParcelStatus::Delivered` from Received, Parcel is placed in `mod parcel` with private `status`, a `status(&self) -> &ParcelStatus` reader, and `advance_to(&mut self, next: ParcelStatus) -> Result<(), String>`. Matching `(&self.status, &next)` allows (Received, Sorted), (Sorted, OutForDelivery {..}), (OutForDelivery {..}, Delivered), and (OutForDelivery {..}, Returned {..}), returning `Ok(())` (unit type `()`) on success or `Err(format!("can't go from {:?} to {:?}", self.status, next))` on invalid transitions.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:36:08-01:36:29](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5768) · qualification · `su-l26-underscore-pair-qual`

In advance_to's (&self.status, &next) tuple match, a catch-all _ arm is the right choice because every unlisted pair means 'not allowed'.

Unlike single-enum display matches where _ hides new variants, here every unlisted transition pair shares the exact same behavior (returning Err), so an invalid move is caught immediately at the call site and status cannot drift.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:36:29-01:37:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5788) · distinction · `su-l26-panic-vs-result`

Use panic! for bugs in your own code (broken invariants or off-by-one indexing); use Result for expected failures in normal operation.

A panic stops the current thread (ending a simple program) and is the honest choice when your own code has a bug (e.g., `if slot <= shelf.len()` causing `index out of bounds: the len is 3 but the index is 3`, or a violated mod invariant). Use Result for expected external/operational failures (bad user input, missing files, network down) so callers can re-prompt, retry, or report.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:37:10-01:37:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5829) · recommendation · `su-l26-result-unwrap-vs-expect`

Avoid unwrap on expected user-facing failures; use unwrap in prototypes or #[test]s, and prefer expect("reason") when an Err should be impossible.

Calling .unwrap() on an Err panics and prints the error payload (e.g., `called Result::unwrap() on an Err value: "Use 12 plain characters"`). While fine in quick prototypes or #[test]s that should fail loudly, user-facing code should not crash on expected errors. When you are sure failure is impossible, use .expect("...") documenting your assumption (e.g., "tracking codes are checked by parse") so any unexpected panic explains why.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual+ocr

### [01:37:54-01:38:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5874) · open-question · `su-l26-chained-match-open-question`

When several fallible steps occur in sequence, writing a match after every step becomes verbose—motivating the ? operator next.

Sets up Lecture 27 by highlighting the boilerplate problem of chaining multiple Result-returning calls with explicit match expressions.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:37:59-01:38:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5878) · reason · `su-37-01`

Matching after every fallible step obscures core logic with error-handling boilerplate.

In `fn register(code: &str, weight: &str, city: &str) -> Result<Parcel, String>`, both `TrackingCode::parse(code)` and `parse_weight(weight)` return `Result`. Writing explicit `match` blocks (`Ok(v) => v, Err(e) => return Err(e)`) for each step buries the main parcel-construction work and worsens as more fallible steps are added.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:38:34-01:39:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5914) · definition · `su-37-02`

The `?` operator unwraps `Ok(v)` or returns `Err(e)` early from the enclosing function.

Placing `?` after a `Result`-producing call (`let code = TrackingCode::parse(code)?; let weight = parse_weight(weight)?;`) has the exact control-flow semantics of `match ... { Ok(v) => v, Err(e) => return Err(e) }` in one character. With `?`, `register` reads top-to-bottom and returns `Ok(Parcel::new(code, weight, String::from(city)))`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:39:08-01:39:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5947) · claim · `su-37-03`

Every `?` in Rust explicitly marks a potential early-return exit point.

Nothing about failure propagation is hidden: when reading Rust code, each `?` visually flags an exit path where the function may return early to its caller while keeping the happy path concise.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:39:20-01:39:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5960) · qualification · `su-37-04`

In the initial `register` version, both fallible calls use `String` errors so types match without conversion.

`TrackingCode::parse` and the helper `parse_weight` (which manually converts the integer parsing error into a `String`) both return `String` as their error type. Combining different error types is deferred to Lecture 28.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:39:31-01:39:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5970) · warning · `su-37-05`

The `?` operator only compiles inside a function returning a compatible `Result` or `Option` (error E0277 otherwise).

Using `?` inside a plain `fn main()` fails `cargo check` with `error[E0277]`: the `?` operator can only be used in a function that returns `Result` or `Option`, because it needs a compatible return type to propagate failures into.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:39:50-01:40:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5989) · example · `su-37-06`

Two ways to handle `Result` at the entry point: match in `main` or return `Result<(), String>` from `main`.

You can either handle the `Result` with `match` (as the desk loop does) or change `main` to `fn main() -> Result<(), String>` and end with `Ok(())` so `?` works directly inside `main`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:40:06-01:40:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6006) · claim · `su-37-07`

When `main` returns `Err(e)`, the program prints `Error: <error>` and exits with a non-zero failure code.

On screen, running `.\cxb-parcels.exe` with bad input prints `Error: "Weight: invalid digit found in string"` and returns `exit code 1`. Scripts (such as PowerShell checking `$LASTEXITCODE -ne 0`) inspect that exit code to detect failure.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:40:20-01:40:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6020) · example · `su-37-08`

`?` works on `Option` by yielding the `Some` value or returning `None` early.

In `fn add_weights(a: u32, b: u32, c: u32) -> Option<u32>`, chaining `let sum = a.checked_add(b)?; let sum = sum.checked_add(c)?; Some(sum)` returns `None` if any step overflows, replacing two nested `match` blocks.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:40:40-01:40:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6039) · distinction · `su-37-09`

`Option` and `Result` do not mix automatically with `?`; convert `Option` to `Result` using `.ok_or(err)`.

In a function returning `Result`, applying `?` directly to an `Option` does not compile. Call `.ok_or(error_value)` on the `Option` to supply the error for the `None` case before applying `?`: `let sum = add_weights(a, b, c).ok_or(String::from("Total too big"))?;`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:40:56-01:41:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6055) · open-question · `su-37-10`

Plain-text `String` errors prevent callers from distinguishing failure causes programmatically without parsing text.

Even with `?`, errors remain plain `String` messages, so the desk cannot cleanly react differently to bad codes, overweight parcels, or invalid state transitions.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:41:05-01:41:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6065) · reason · `su-38-01`

Callers that react differently per failure need structured error variants rather than fragile string comparisons.

At the desk, a bad tracking code means asking the clerk again, a weight over 30,000 g routes to freight, and an invalid status transition indicates a program bug. Comparing error strings is the same fragile text-checking pattern eliminated for statuses in Module 4.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:41:31-01:41:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6091) · example · `su-38-02`

A custom `ParcelError` enum models each failure kind as a typed variant carrying relevant data.

`#[derive(Debug)] enum ParcelError` defines four variants: `BadCode(String)` for the parse message, `BadWeight(ParseIntError)` for integer parse errors, `TooHeavy(u32)` for weight in grams, and `InvalidTransition { from: ParcelStatus, to: ParcelStatus }` for invalid state changes. The compiler enforces exhaustive `match` coverage over every variant.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:41:53-01:42:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6113) · claim · `su-38-03`

Unifying `parse`, `advance_to`, and `register` under `Result<..., ParcelError>` gives one error type for all parcel operations.

`fn parse(text: &str) -> Result<TrackingCode, ParcelError>`, `fn advance_to(&mut self, next: ParcelStatus) -> Result<(), ParcelError>`, and `fn register(code: &str, weight: &str, city: &str) -> Result<Parcel, ParcelError>` all return `ParcelError`. `advance_to` clones the current `ParcelStatus` into `InvalidTransition`, explaining why `ParcelStatus` derived `Clone` in Module 4.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:42:17-01:42:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6136) · claim · `su-38-04`

User-facing formatting with `{}` requires implementing `std::fmt::Display` (`fn fmt`), while `Debug` stays for developers.

Formatting `ParcelError` with `println!("{error}")` fails `cargo check` with `error[E0277]: ParcelError doesn't implement std::fmt::Display`. Implementing `fmt::Display` writes `fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result`, matching `self` and writing each variant message with `write!(f, ...)`. `write!` behaves like `format!` but writes into the formatter `f`. Traits are covered in depth in Module 8.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:42:50-01:43:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6169) · claim · `su-38-05`

Implementing `std::error::Error` (and optionally `source`) integrates a custom enum with Rust's standard error ecosystem.

`impl std::error::Error for ParcelError {}` works with empty braces because all `Error` trait methods have default implementations, allowing generic error-handling code and crates to accept `ParcelError`. Optionally overriding `fn source(&self) -> Option<&(dyn Error + 'static)>` exposes underlying causes, returning `Some(e)` for `ParcelError::BadWeight(e)` and `None` otherwise.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:43:20-01:43:59](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6199) · claim · `su-38-06`

The `?` operator automatically converts errors using the `From` trait, eliminating manual wrapper helpers.

Parsing weight yields `std::num::ParseIntError`, while `register` returns `ParcelError`. Implementing `impl From<ParseIntError> for ParcelError { fn from(error: ParseIntError) -> ParcelError { ParcelError::BadWeight(error) } }` lets `?` automatically convert `ParseIntError` into `ParcelError::BadWeight`, removing the manual `parse_weight` string-conversion helper.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:43:59-01:44:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6238) · example · `su-38-07`

Desk-level `match` handles each `ParcelError` variant distinctly and enforces exhaustiveness even for unreachable variants.

`match register(&code, &weight, &city)` handles `Ok(parcel) => print_label(&parcel)`, `Err(error @ (ParcelError::BadCode(_) | ParcelError::BadWeight(_))) => { println!("{error}"); ask_again(); }`, `Err(ParcelError::TooHeavy(_)) => println!("Send it to freight")`, and `Err(ParcelError::InvalidTransition { .. }) => log_bug()`. Even though `register` never returns `InvalidTransition`, the arm is required by the type system; adding a new variant later causes incomplete matches to stop compiling.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:44:25-01:44:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6265) · recommendation · `su-38-08`

Use `thiserror` in libraries for structured error enums and `anyhow` in applications for contextual error propagation.

Writing `Display`, `Error`, and `From` by hand is repetitive. `thiserror` (`#[derive(Debug, Error)]` with `#[error(...)]` and `#[from]` attributes) generates those implementations for enums. `anyhow` provides `anyhow::Error` to hold any error with contextual notes (e.g., `registering CXB-48213-NY`). The common ecosystem split uses `thiserror` in libraries and `anyhow` at the top of an application (adding crates is covered in Module 7).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:44:54-01:45:03](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6293) · claim · `su-38-09`

Named, structured error enums enable variant-specific caller reactions verified at compile time.

Summary of Lecture 28: each failure has a name, a user-facing message, and a place in one type so callers handle every case with compiler-checked exhaustiveness.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Lecture closing summary reiterating su-38-02 and su-38-07.

### [01:45:03-01:45:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6303) · claim · `su-39-01`

Module 5 progression: `Option` replaces sentinel values, `Result` explains normal failures, `?` propagates concisely, and `ParcelError` types every failure.

Recap of Module 5: (1) Shelf slots use `Option<u32>` (`Some`/`None`) instead of sentinel `0`, handled via `match`/`if let` or `unwrap_or`/`map`; (2) `Result` handles expected normal-use failures (like `advance_to`) while `panic!` is reserved for bugs; (3) `?` shortens `register` while keeping early exits visible; (4) `ParcelError` + `Display` + `From` provide typed, formatted, auto-converted errors.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Module recap summarizing earlier Module 5 lectures and Lecture 27-28 material.

### [01:45:56-01:46:04](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6356) · claim · `su-39-02`

Module 6 scales the depot from a single parcel to collections of parcels processed with closures and iterators.

Transition preview: the depot will store lists and maps of parcels and produce daily reports using closures and iterators.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Transitional bridge to Module 6.

### [01:46:04-01:46:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6364) · claim · `su-40-01`

Module 6 introduces `Vec`, `HashMap`, specialized collections, closures that capture environment values, and iterator chains.

Overview of Module 6: `Vec` holds a growable list of parcels, `HashMap` provides fast key lookup, additional collections each fit one specific job, closures act as small functions able to use surrounding values (previewed on screen as `let is_heavy = |p: &Parcel| p.weight_grams > heavy_limit;`), and iterators express the daily report as a readable chain of steps.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:46:34-01:46:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6394) · distinction · `su-41-01`

`Vec<T>` grows dynamically at runtime, whereas arrays have a fixed compile-time length.

Because the number of parcels registered in a morning is not fixed when writing the code, an array cannot hold them; `Vec` (short for vector) provides a growable list.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:46:51-01:47:14](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6410) · example · `su-41-02`

`Vec::new()`, `mut`, `.push()`, and `.len()` create, append to, and measure a `Vec<Parcel>`.

`let mut parcels: Vec<Parcel> = Vec::new();` annotates the element type in angle brackets and marks the binding `mut` so `.push(parcel)` can append to the end. `parcels.len()` returns the number of stored elements.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:47:14-01:47:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6434) · example · `su-41-03`

The `vec!` macro constructs a `Vec` concisely when initial elements are already known.

Writing `let parcels = vec![first, second, third];` uses `vec!` with square brackets (previously introduced briefly in Module 2).

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:47:25-01:47:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6445) · claim · `su-41-04`

`pop()` removes and returns the last element as an `Option<T>` (`None` on an empty list) instead of crashing.

Calling `parcels.pop()` returns `Some(item)` or `None` if `parcels` is empty, mirroring the `Option` design used for shelf slots in Module 5.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:47:38-01:48:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6458) · distinction · `su-41-05`

Indexing with `[i]` panics when out of bounds, whereas `.get(i)` returns `Option<&T>` (`Some(&T)` or `None`).

Accessing `parcels[7]` on a length-3 `Vec` panics at runtime (`index out of bounds: the len is 3 but the index is 7`). `parcels.get(position)` returns `None` when out of bounds. Rule: use `[i]` when an invalid index can only be a program bug; use `.get(i)` when the index comes from external input such as user/clerk input.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:48:10-01:48:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6490) · distinction · `su-41-06`

`for` loop syntax determines whether `Vec` items are borrowed (`&vec`), mutably borrowed (`&mut vec`), or moved (`vec`).

`for parcel in &parcels` borrows each `&Parcel` to read; `for parcel in &mut parcels` borrows `&mut Parcel` to mutate in place (e.g., `parcel.weight_grams += 50;`); `for parcel in parcels` moves each item out and consumes the `Vec` so it cannot be used afterward. Prefer `&parcels` unless mutation or ownership transfer is needed.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:48:40-01:48:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6520) · recommendation · `su-41-07`

Read-only functions should take a slice `&[T]` rather than `&Vec<T>` so they work on vectors, arrays, and subslices.

Writing `fn total_weight(parcels: &[Parcel]) -> u32` instead of taking `&Vec<Parcel>` lets callers pass a `Vec`, an array, or a subslice of either (revisiting Module 3 slices).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:48:54-01:49:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6534) · claim · `su-41-08`

`Vec` stores elements contiguously on the heap, tracking `len` separately from `capacity` to amortize growth.

`Vec` keeps items side by side in one heap allocation. `len` counts stored items; `capacity` is how many fit before reallocating and moving items to a substantially larger block. Because spare room grows significantly on reallocation, most pushes write directly into spare capacity and reallocations get rarer. When approximate size is known upfront, `Vec::with_capacity(n)` reserves capacity at creation to avoid moves until `n` is exceeded.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:49:38-01:49:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6578) · warning · `su-41-09`

`Vec::remove(index)` shifts all subsequent elements down by one slot, making front/middle removals slow on long lists.

Removing an item by index via `remove` slides every trailing item left by one place, which becomes expensive on long lists (motivating `VecDeque` in Lecture 30).

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:49:51-01:49:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6590) · open-question · `su-41-10`

`Vec` supports fast positional access, but looking up a parcel by tracking code rather than index requires a different collection.

Customers provide a tracking code rather than a list position, setting up `HashMap` in Lecture 30.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:49:58-01:50:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6598) · claim · `su-42-01`

`HashMap<K, V>` stores key-value pairs and uses hashing for roughly constant average lookup time regardless of size.

Scanning a `Vec` one-by-one takes up to 50,000 checks for 50,000 parcels. `HashMap` maps keys (tracking codes) to values (parcels) by passing the key through a hash function to compute a number that selects a slot directly, making average lookup time roughly the same for 10 pairs or a million.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:50:39-01:51:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6639) · claim · `su-42-02`

`HashMap` keys must implement `Hash` and `Eq` (plus `PartialEq`); missing bounds trigger compiler error `E0599`.

Inserting a `TrackingCode` that only derives `Debug` fails `cargo check` with `error[E0599]`: `insert` exists on `HashMap<TrackingCode, Parcel>` but trait bounds `TrackingCode: Eq` and `TrackingCode: Hash` are not satisfied. Fixing it requires `#[derive(Debug, Clone, PartialEq, Eq, Hash)]` on `struct TrackingCode(String)` (`Clone` allows `by_code.insert(parcel.code.clone(), parcel)`). Module 8 explains these traits in detail.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:51:10-01:51:35](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6669) · claim · `su-42-03`

`HashMap::get(&key)` returns `Option<&V>` and `insert(key, value)` replaces any existing value and returns `Option<V>`.

`by_code.get(&code)` returns `None` when a well-formed key (`TrackingCode::parse(text)?`) is absent, or `Some(parcel)` when found. `by_code.insert(code, parcel)` returns `None` for a new key or `Some(old_value)` when an existing key's value is replaced.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:51:35-01:52:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6694) · example · `su-42-04`

The `.entry(key).or_insert(default)` pattern updates counts in place by dereferencing the returned `&mut` reference.

To count parcels per city: `*per_city.entry(parcel.city.clone()).or_insert(0) += 1;`. `entry` locates the slot or inserts `0` if empty and returns a mutable reference (`&mut`) to the value; prefix `*` dereferences it so `+= 1` updates the stored count directly.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:52:06-01:52:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6726) · distinction · `su-42-05`

`HashMap` iteration order is arbitrary and unstable across runs; use `BTreeMap` when sorted keys are required.

`HashMap` prints keys in no useful order and may change order between runs, so never rely on it. `BTreeMap` offers the same `insert`, `get`, and `entry` methods while keeping keys sorted, trading slightly slower lookups for ordered output (such as a city-sorted daily report).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:52:31-01:53:01](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6750) · example · `su-42-06`

`HashSet` stores unique keys without values and `insert` returns `false` on duplicates; composite structs model exact uniqueness.

`HashSet` acts like a map of keys with no values; `seen.insert(item)` returns `false` if the item is already present, making duplicate detection straightforward. For parcel scans, deriving `#[derive(PartialEq, Eq, Hash)]` on `struct Scan { code: TrackingCode, event: String, scanner: String, time: String }` ensures only exact repeats of all four fields are skipped while legitimate repeat events at different scanners/times are kept.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:53:01-01:53:22](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6780) · distinction · `su-42-07`

`VecDeque` (double-ended queue) supports fast `push_back` and `pop_front`, avoiding `Vec`'s front-removal shift cost.

On a FIFO sorting belt, parcels enter at the back and leave from the front. Removing from the front of a `Vec` shifts every remaining element down. `VecDeque::new()` with `belt.push_back(parcel)` and `belt.pop_front()` adds and removes at both ends efficiently.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:53:22-01:53:35](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6802) · recommendation · `su-42-08`

Collection selection rule: default to `Vec`; choose `HashMap`, `BTreeMap`, `HashSet`, or `VecDeque` by access pattern.

Start with `Vec` for ordered items. Use `HashMap` for key lookup, `BTreeMap` when key order matters, `HashSet` for membership/uniqueness only, and `VecDeque` for a queue.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:53:35-01:53:42](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6815) · claim · `su-42-09`

Passing custom sorting or checking rules to collection methods (like `sort_by_key`) motivates closures in the next lecture.

Visual preview shows `parcels.sort_by_key(our_rule);`, bridging into Lecture 31 (Closures).

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:53:40-01:54:01](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6819) · claim · `u-s43-01`

Closures let you pass custom rules directly as arguments to methods such as Vec::sort_by_key and Option::map.

Motivated by sorting a delivery van's parcel load by weight: Vec::sort_by_key takes a rule (a closure) that maps each parcel to the key value to sort on. Builds on brief exposure to closures inside Option::map in Module 5 (e.g., slot.map(|weight| weight + 50)).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:53:43-01:54:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6822) · example · `u-s43-03`

`parcels.sort_by_key(|p| p.weight_grams)` sorts a mutable Vec of parcels in ascending order from lightest to heaviest.

On-screen code (`main.rs`): `let mut parcels = todays_load(); parcels.sort_by_key(|p: &Parcel| p.weight_grams);`, sorting parcels with weights 800, 2400, 8200, 21000, and 26500 grams from lightest to heaviest. Note: transcript says 'P.Weight grams'; visual frame confirms field name `p.weight_grams`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:54:01-01:54:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6841) · definition · `u-s43-02`

A closure is an anonymous function whose parameters are enclosed in vertical bars (`|...|`) followed by its body expression or block.

Syntax demonstrated: `|weight| weight + 50` and `|p| p.weight_grams` (or `|p: &Parcel| p.weight_grams`). Parameters sit between two `|` characters and the body follows.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:54:20-01:54:29](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6859) · qualification · `u-s43-04`

Closure parameter and return types are normally omitted and inferred from usage, though explicit type annotations remain allowed.

Rust infers closure parameter/return types from how the closure is called or passed (e.g., rust-analyzer infers `|p: &Parcel|`). You can still annotate types with the same syntax used in `fn` definitions when needed.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:54:29-01:54:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6869) · distinction · `u-s43-05`

Unlike a nested `fn` item, a closure can capture variables from its enclosing scope.

A regular `fn` declared inside `main` cannot reference local variables from `main` at all, whereas a closure carries values from the surrounding code (its environment) along with it.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:54:37-01:54:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6876) · example · `u-s43-06`

A `fn is_heavy` inside `main` cannot see `let heavy_limit = 20_000;`, whereas an `is_heavy` closure captures `heavy_limit` automatically.

On-screen code (`periodic-000287.jpg`) contrasts `let heavy_limit = 20_000; fn is_heavy(p: &Parcel) -> bool { p.weight_grams > heavy_limit }` ('A function can't see it') against an `is_heavy` closure that captures `heavy_limit`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:54:54-01:55:09](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6894) · claim · `u-s43-07`

Rust infers the least-restrictive capture mode needed under ownership rules: a closure that only reads a captured variable borrows it immutably.

Following Module 3 ownership rules, Rust picks the lightest capture mode that works. Because `is_heavy` only reads `heavy_limit`, it borrows `heavy_limit` rather than mutating or taking ownership of it.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:55:09-01:55:22](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6908) · claim · `u-s43-08`

A closure that modifies a captured variable borrows it mutably, and the variable holding the closure must itself be marked `mut`.

Because invoking a closure that mutates captured state changes its environment, both the captured binding and the closure binding (`let mut ...`) require `mut`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:55:12-01:55:22](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6911) · example · `u-s43-09`

`let mut count_heavy = |p: &Parcel| { if p.weight_grams > heavy_limit { count += 1; } };` mutably borrows `count` while immutably borrowing `heavy_limit`.

On-screen code (`periodic-000288.jpg`): `let mut count = 0;` is incremented inside `count_heavy` when looped via `for p in &parcels { count_heavy(p); }`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:55:22-01:55:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6921) · warning · `u-s43-10`

While a closure holds a mutable borrow of a captured variable, no other code may read or write that variable.

Module 3's single-writer rule still applies: while `count_heavy` holds `&mut count`, nothing else can access `count` until the closure's last use ends the borrow.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:55:31-01:55:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6931) · claim · `u-s43-11`

A closure that gives away (consumes) a captured non-Copy value takes ownership of it and can run only once; calling it twice triggers error `E0382`.

When a closure moves a captured value out of its environment (the set of captured values), calling it a second time fails `cargo check` with `E0382` and a compiler note that the closure moves the variable out of its environment.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:55:34-01:55:44](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6933) · example · `u-s43-12`

`let file_notes = || van_log.push(notes);` moves `notes: String` into `van_log`, consuming `notes` on its first call.

On-screen code (`periodic-000289.jpg`): `let notes = String::from("Van 7 late"); let mut van_log = Vec::new(); let file_notes = || van_log.push(notes); file_notes();`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:55:54-01:56:09](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6953) · definition · `u-s43-13`

Rust's three closure traits are `Fn` (reads captured values), `FnMut` (can mutate captured values), and `FnOnce` (consumes captured values and can be called only once).

Visual (`periodic-000290.jpg`) pairs the three examples (`is_heavy`, `count_heavy`, `file_notes`) with read, mutable-borrow, and owned representations. Transcript capitalizes these as 'Fn', 'FN MUT', 'FN once'.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:56:09-01:56:19](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6968) · qualification · `u-s43-14`

A method taking a closure specifies which trait it requires; `sort_by_key` asks for `FnMut`, so a read-only `Fn` closure works there too.

Because any `Fn` closure can be called multiple times without mutating anything, it also satisfies an `FnMut` bound.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:56:19-01:56:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6979) · claim · `u-s43-15`

Writing `move` before the closure bars (`move || ...`) forces the closure to take ownership of everything it captures, even if it only reads them.

Needed when a closure may outlive the stack frame that created it—most commonly when spawning a thread in Module 10 that can keep running after the launching function returns.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:56:21-01:56:29](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6981) · example · `u-s43-16`

`let show_van = move || println!("{van}");` moves `van: String` into `show_van` despite `println!` only reading it.

On-screen code (`periodic-000291.jpg`): `let van = String::from("Van 7"); let show_van = move || println!("{van}"); show_van();`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:56:38-01:56:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6998) · claim · `u-s43-17`

Closures are most commonly used to supply per-step rules to iterator chains over collections.

Bridges Lecture 31 (Closures) into Lecture 32 (Iterators): a closure bundles a rule along with the captured values that rule needs.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:56:51-01:57:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7010) · reason · `u-s44-01`

A `for` loop that filters and sums parcel weights spreads one declarative idea over five imperative lines, motivating iterators.

To compute total weight of parcels going to New York with a `for` loop (`scene-000054.jpg`), you initialize `let mut total = 0;`, branch on `if parcel.city != "New York" { continue; }`, and mutate `total += parcel.weight_grams;`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:57:05-01:57:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7025) · definition · `u-s44-02`

An iterator yields items one at a time via `next()`, returning `Option` (`Some(item)` or `None` when finished); `for` loops call `next()` until `None`.

Visual (`periodic-000293.jpg`) shows an iterator machine with a `next()` button returning `Option` (`Some` with the next parcel or `None` when empty). Caption transcribed `Some` as 'sum'.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:57:21-01:57:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7041) · distinction · `u-s44-03`

A `Vec` provides three iterators matching the three `for` loop forms: shared borrow (`&T`), mutable borrow (`&mut T`), and owning (`into_iter`, which consumes the `Vec`).

On-screen code (`scene-000055.jpg`) shows `for parcel in &parcels`, `for parcel in &mut parcels`, and `for parcel in parcels { load(parcel); }`. Note: auto-caption omitted `.iter()`/`.iter_mut()` and transcribed `into_iter` as 'into it'.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:57:34-01:57:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7054) · definition · `u-s44-04`

Iterator adapters take one iterator and return a new iterator that transforms or selects items along the way; `filter` keeps items where a closure returns `true`, and `map` transforms each item.

Adapters such as `filter` and `map` compose into readable pipelines (`c0bd9a41280162e3cdf86ea5`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:57:49-01:58:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7068) · example · `u-s44-05`

`let total: u32 = parcels.iter().filter(|p| p.city == "New York").map(|p| p.weight_grams).sum();` computes the New York weight total with an explicit `: u32` target type for `sum()`.

Each step occupies one line from top to bottom (`scene-000057.jpg`, `periodic-000295.jpg`). Declaring `total: u32` gives `sum()` the concrete numeric type it needs to produce.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:58:15-01:58:32](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7095) · warning · `u-s44-06`

Iterator adapters are lazy: calling `filter` or `map` only describes the pipeline and performs no work until a consumer (`sum`, `count`, `collect`, or a `for` loop) pulls items through.

A chain without a terminal consumer does nothing at runtime (`e52ddcf899f80d5a84c32758`, `2aae81a14afed1d3bbe6f0ba`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:58:30-01:58:46](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7109) · warning · `u-s44-07`

Using `parcels.iter().map(|p| println!("{}", p.city));` without consuming it prints nothing and warns in `cargo check` (`unused Map that must be used`); use a `for` loop for printing.

On-screen code (`scene-000059.jpg`: 'No end, no work'). `cargo check` notes that iterators are lazy and do nothing unless consumed, and a `for` loop is clearer when the goal is side-effect printing.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:58:46-01:59:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7126) · claim · `u-s44-08`

`collect` consumes an iterator into a collection and requires a target collection type either on the variable (`let new_york: Vec<&Parcel> = ...`) or via turbofish syntax (`.collect::<Vec<&Parcel>>()`).

Because `collect` can build many collection types, omitting the type causes `cargo check` to ask for type annotations. Both annotated binding (`periodic-000297.jpg`) and turbofish `::<>` (`periodic-000298.jpg`, `cargo check` passing) are shown.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:59:12-01:59:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7151) · definition · `u-s44-09`

`count()` is a terminal consumer that counts how many items reach the end of an iterator chain.

Example given: counting how many parcels are still received.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [01:59:21-01:59:42](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7161) · claim · `u-s44-10`

Iterator chains with closures are a zero-cost abstraction: in release builds, the compiler inlines the known closures directly into the loop to match hand-written loop machine code.

Visual (`periodic-000299.jpg`) shows 'Built straight into the loop' with 'filter closure: 0', 'map closure: 0' extra cost. Forward-references Module 12 for deeper inspection of zero-cost abstractions.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:59:42-01:59:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7181) · reason · `u-s44-11`

Lazy evaluation avoids intermediate `Vec` allocations by pushing each item through the entire pipeline before pulling the next item.

Each parcel travels through `filter`, `map`, and `sum` one at a time (`scene-000060.jpg`: 'One parcel goes all the way'), so no temporary list is allocated between steps.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [01:59:58-02:00:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7197) · claim · `u-s44-12`

Formatting iterator chains one step per line makes each report transformation immediately readable; additional iterator methods cover numbering, pairing, and checks.

Transitions from `map`/`filter`/`collect` to Lecture 33 methods (`enumerate`, `zip`, `fold`, `any`, etc.).

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:00:18-02:00:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7217) · example · `u-s45-01`

`enumerate()` pairs each item with its zero-based index as a tuple `(i, item)`; add `1` when printing 1-based report numbers.

On-screen code (`periodic-000301.jpg`): `fn print_list(parcels: &[Parcel]) { for (i, parcel) in parcels.iter().enumerate() { println!("{}. {}", i + 1, parcel.code); } }`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:00:36-02:00:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7235) · claim · `u-s45-02`

`zip` pairs elements from two iterators in order and stops as soon as the shorter iterator runs out.

On-screen code (`periodic-000302.jpg`): `for (van, load) in vans.iter().zip(loads.iter()) { println!("Van {van}: {load} parcels"); }`, where a 4th van (`15`) with no matching load is skipped because `loads` has only 3 entries.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:00:49-02:01:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7249) · definition · `u-s45-03`

`fold` reduces an iterator to one result from a starting value and a closure receiving `(result_so_far, next_item)`.

Used when you need a reduction other than `sum()` (such as finding the heaviest parcel weight starting from `0`); `sum` and `count` could themselves be implemented with `fold`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:01:11-02:01:22](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7271) · distinction · `u-s45-04`

`find` returns `Option` holding the first matching item, whereas `position` returns `Option` holding that item's index.

On-screen code (`a69f0d1fcf03a6a57c62b8ab`): `let heavy = parcels.iter().find(|p| p.weight_grams > heavy_limit);`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:01:22-02:01:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7281) · claim · `u-s45-05`

`any` checks if at least one item matches and `all` checks if every item matches; both short-circuit immediately once the outcome is known.

On-screen code (`74b175ecadb07789361d470b`): `let too_heavy = parcels.iter().any(|p| p.weight_grams > heavy_limit);`. Diagram (`c6b953c6d64800cecfc7f401`) shows `any` stopping on the first `true` and `all` stopping on the first `false`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:01:40-02:01:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7299) · definition · `u-s45-06`

`chain` appends a second iterator onto the end of the first into a single lazy stream without copying elements into a new `Vec`.

Demonstrated by combining morning scans and afternoon scans into one stream without allocating a merged vector.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:01:53-02:02:04](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7313) · definition · `u-s45-07`

`flat_map` maps each item to an iterator/collection and flattens all resulting items into a single stream.

On-screen code (`periodic-000305.jpg`): `let on_the_road = vans.iter().flat_map(|van| van.parcels.iter());`, yielding every parcel across all vans.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:02:04-02:02:22](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7323) · claim · `u-s45-08`

`take(n)` keeps only the first `n` items, `skip(n)` skips the first `n` items, and `rev()` iterates backward (e.g., `.rev().take(3)` for the top 3 after sorting).

After sorting parcels by weight from lightest to heaviest, chaining `.rev()` and `.take(3)` extracts the three heaviest parcels.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:02:22-02:02:46](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7341) · claim · `u-s45-09`

`collect` on an iterator of `Result` values returns `Result<Vec<T>, E>`, short-circuiting on the first `Err` just like `?` over a list.

When every log line passes `register` returning `Ok(parcel)`, `collect` yields `Ok(vec_of_parcels)`; if any line returns `Err`, `collect` stops immediately and returns that first error.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:02:46-02:03:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7365) · recommendation · `u-s45-10`

Debug misbehaving iterator chains using `dbg!(expr)` (which prints file, line, and value and returns it) and `.inspect(|x| ...)` between steps, then remove both once fixed.

Visual frames show a bug where `let heavy_limit = limit_kg * 100;` produces `Heavy parcels: 4` instead of `2` (`periodic-000307.jpg`), then the fix `limit_kg * 1000` (`periodic-000308.jpg`). `dbg!` wraps expressions transparently, while `inspect` lets a closure print each item passing between adapters.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:03:15-02:03:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7394) · qualification · `u-s45-11`

Keep iterator chains one step per line, and fall back to a `for` loop whenever a chain needs comments for a reader to follow.

Both iterator chains and `for` loops are idiomatic Rust; readability should decide between them (`ce1c52280fe44c6b090b2061`).

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:03:33-02:04:04](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7412) · claim · `u-s46-01`

Module 6 collection recap: `Vec` (`get`, `with_capacity`), `HashMap` (`Eq`+`Hash` keys, `entry`), `BTreeMap` (ordered keys), `HashSet` (duplicate scans), and `VecDeque` (sorting belt).

Brief recap of Lectures 29-30 preceding Lectures 31-33 (`f54576f223cb7608f1845654`, `97514b7ae385a903e011897d`). Transcript rendered `derive(Eq, Hash)` as 'derived EQ and hash', `BTreeMap` as 'B tree map', and `VecDeque` as 'ved dq'.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Recap of earlier Lectures 29-30 outside this section group; kept for context.

### [02:04:04-02:04:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7444) · claim · `u-s46-02`

Module 6 closures and iterators recap: closures pass custom rules (reading, mutating, consuming, or `move`-owning captures), while lazy iterator chains drive the daily report.

Reinforces the core pipeline shown in `periodic-000311.jpg` (`parcels.iter().filter(...).map(...).sum()`).

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

## Relations

- `s29-loose-variables-problem-reason` **explains** `s29-struct-definition-instantiation-access` — Motivates grouping related fields into a struct.
- `s29-struct-mutability-qualification` **qualifies** `s29-struct-definition-instantiation-access` — Clarifies that mutability applies to the whole struct binding, not single fields.
- `s29-self-receiver-modes-distinction` **explains** `s29-impl-methods-definition` — Details the ownership and mutability semantics of &self, &mut self, and self.
- `s29-derive-attribute-example` **answers** `s29-missing-debug-error-warning` — Resolves E0277 by deriving Debug (along with Clone and PartialEq).
- `s29-traits-deferred-qualification` **qualifies** `s29-derive-attribute-example` — Defers the full mechanics of traits to Module 8.
- `s30-enum-definition-and-safety` **answers** `s29-parcel-step-missing-question` — Introduces enum ParcelStatus to represent the parcel's current step safely.
- `s30-enum-definition-and-safety` **contrasts-with** `s30-string-status-counterpoint` — Catches variant typos at compile time instead of failing silently at runtime.
- `s30-enum-definition-and-safety` **contrasts-with** `s30-bool-flags-counterpoint` — Enforces mutual exclusivity instead of allowing contradictory boolean flags.
- `s30-illegal-states-unrepresentable-reason` **explains** `s30-enum-variants-with-data` — Explains why binding data to specific variants eliminates invalid state combinations.
- `s30-enum-impl-match-derive-example` **raises** `s30-reacting-to-variants-open-question` — Introduces match inside is_final while deferring full pattern-matching control flow to the next lecture.
- `su-l23-or-pattern` **explains** `su-l23-status-line-match` — Explains how Received | Sorted shares one arm in status_line.
- `su-l23-destructuring` **explains** `su-l23-status-line-match` — Explains how OutForDelivery { van } and Returned { reason } extract fields in status_line.
- `su-l23-match-on-reference` **qualifies** `su-l23-destructuring` — Clarifies that matching on &ParcelStatus borrows destructured fields instead of moving them.
- `su-l23-underscore-warning` **contrasts-with** `su-l23-exhaustive-e0004` — Shows how a catch-all _ arm defeats the compiler's E0004 exhaustiveness check when a variant is added.
- `su-l23-guard-exhaustiveness-qual` **qualifies** `su-l23-match-guard` — Notes that the compiler ignores guard conditions during exhaustiveness analysis, requiring an unguarded arm.
- `su-l23-match-vs-if-let-else` **contrasts-with** `su-l23-if-let` — Contrasts single-variant if let with exhaustive match.
- `su-l23-match-vs-if-let-else` **contrasts-with** `su-l23-let-else` — Contrasts single-variant let else with exhaustive match.
- `su-l24-newtype-tuple-struct` **answers** `su-l24-plain-string-risk` — Addresses plain String validity risks by introducing the TrackingCode newtype.
- `su-l24-newtype-type-safety-zero-cost` **answers** `su-l24-swapped-string-args` — Distinct TrackingCode vs String types catch swapped arguments at compile time (E0308).
- `su-l24-module-privacy-e0603` **depends-on** `su-l24-newtype-tuple-struct` — Newtype alone cannot enforce invariants without module privacy hiding the inner field.
- `su-l24-parse-constructor` **depends-on** `su-l24-module-privacy-e0603` — TrackingCode::parse relies on field privacy so it is the only construction path outside mod tracking.
- `su-l24-type-proves-validity` **supports** `su-l24-parse-constructor` — Because parse validates once at construction, downstream methods like depot() cannot panic on UTF-8 slicing.
- `su-l24-parse-at-boundary-rec` **supports** `su-l24-type-proves-validity` — Generalizes the TrackingCode pattern into validating external data once at the boundary.
- `su-l24-state-transitions-qual` **raises** `su-l26-advance-to-state-machine` — Raises the need for method-enforced state transition checks, implemented in Lecture 26's advance_to.
- `su-l25-option-definition` **answers** `su-l25-sentinel-and-null-trap` — Option<T> replaces sentinel values and null references with compile-time type safety.
- `su-l25-option-not-inner-e0369` **supports** `su-l25-option-definition` — Demonstrates how Option<u32> cannot be used directly as u32 (E0369), forcing None handling.
- `su-l25-option-unwrap-expect` **contrasts-with** `su-l25-option-match-if-let` — Contrasts panicking shortcuts (unwrap/expect) with explicit pattern handling.
- `su-l25-option-unwrap-or` **contrasts-with** `su-l25-option-unwrap-expect` — Provides an explicit default value instead of panicking on None.
- `su-l25-option-no-why` **raises** `su-l26-result-definition` — Option's inability to explain why something failed motivates Result<T, E>.
- `su-l26-underscore-pair-qual` **qualifies** `su-l23-underscore-warning` — Qualifies the earlier warning against _ by showing when _ is appropriate in a valid-transition pair table.
- `su-l26-panic-vs-result` **qualifies** `su-l26-result-definition` — Defines the boundary between recoverable Result errors and unrecoverable panic! bugs.
- `su-l26-result-unwrap-vs-expect` **supports** `su-l26-panic-vs-result` — Applies the panic-vs-Result distinction to choosing between match/Result, expect, and unwrap.
- `su-l26-chained-match-open-question` **leaves-unresolved** `su-l26-result-definition` — Leaves verbose sequential match error-handling unresolved until the next lecture on ?.
- `su-37-02` **answers** `su-37-01` — The `?` operator solves the boilerplate problem of repeated `match` blocks.
- `su-37-03` **explains** `su-37-02` — Explains why `?` keeps control flow explicit despite brevity.
- `su-37-04` **qualifies** `su-37-02` — Notes that initial `register` works with `?` only because both steps return `String` errors.
- `su-37-05` **qualifies** `su-37-02` — Specifies the enclosing return-type constraint (`Result` or `Option`) required by `?`.
- `su-37-06` **answers** `su-37-05` — Shows how to resolve `E0277` in `main` via `match` or `Result<(), String>`.
- `su-37-07` **explains** `su-37-06` — Explains the runtime output and exit code when `main() -> Result<(), String>` returns `Err`.
- `su-37-08` **exemplifies** `su-37-02` — Demonstrates `?` working on `Option` via `checked_add`.
- `su-37-09` **qualifies** `su-37-08` — Clarifies that `Option` cannot be propagated with `?` directly inside a `Result` function without `.ok_or()`.
- `su-38-01` **answers** `su-37-10` — Addresses the plain-text error limitation raised at the end of Lecture 27.
- `su-38-02` **answers** `su-38-01` — `ParcelError` enum provides typed variants for distinct desk reactions.
- `su-38-03` **supports** `su-38-02` — Shows how parcel functions share `ParcelError` as a unified error type.
- `su-38-04` **supports** `su-38-02` — Adds user-facing `Display` formatting to `ParcelError`.
- `su-38-05` **supports** `su-38-02` — Marks `ParcelError` with `std::error::Error` and optional `source()` chaining.
- `su-38-06` **updates** `su-37-04` — Replaces the manual `parse_weight` string helper with automatic `From<ParseIntError>` conversion via `?`.
- `su-38-07` **exemplifies** `su-38-02` — Shows exhaustive caller `match` handling over all `ParcelError` variants.
- `su-38-08` **updates** `su-38-04` — Introduces `thiserror` and `anyhow` to eliminate manual `Display`/`Error`/`From` boilerplate.
- `su-39-01` **supports** `su-38-08` — Recaps Module 5 error-handling building blocks together.
- `su-41-01` **explains** `su-40-01` — Explains why `Vec` is needed over fixed-length arrays.
- `su-41-03` **contrasts-with** `su-41-02` — Contrasts `vec![...]` shorthand for known items with `Vec::new()` + `.push()`.
- `su-41-05` **supports** `su-41-04` — Extends `Option`-based safe access from `.pop()` to `.get(i)` vs panicking `[i]`.
- `su-41-07` **supports** `su-41-06` — Extends borrowing guidance to function parameters using `&[Parcel]` slices.
- `su-41-08` **explains** `su-41-02` — Explains heap allocation, `len` vs `capacity`, and `with_capacity` behind `push`.
- `su-42-01` **answers** `su-41-10` — `HashMap` solves key-based lookup by tracking code without linear scanning.
- `su-42-02` **depends-on** `su-42-01` — `HashMap` hashing and slot lookup depend on keys implementing `Hash` and `Eq`.
- `su-42-04` **exemplifies** `su-42-03` — Demonstrates `.entry().or_insert(0)` and dereferencing `*` for frequency counting.
- `su-42-05` **contrasts-with** `su-42-04` — Contrasts `HashMap`'s unstable iteration order with `BTreeMap`'s sorted keys.
- `su-42-06` **contrasts-with** `su-42-01` — Contrasts `HashSet` (keys only, deduplication) with `HashMap` (key-value pairs).
- `su-42-07` **answers** `su-41-09` — `VecDeque` solves `Vec::remove(0)`'s O(n) front-shift bottleneck for queues.
- `su-42-08` **supports** `su-42-07` — Synthesizes selection criteria across `Vec`, `HashMap`, `BTreeMap`, `HashSet`, and `VecDeque`.
- `u-s43-02` **explains** `u-s43-01` — Defines closure syntax used when passing rules to methods.
- `u-s43-03` **exemplifies** `u-s43-01` — Demonstrates passing a closure to Vec::sort_by_key.
- `u-s43-04` **qualifies** `u-s43-02` — Notes type inference vs optional explicit parameter/return type annotations.
- `u-s43-05` **contrasts-with** `u-s43-02` — Distinguishes closures from nested fn items via environment capturing.
- `u-s43-06` **exemplifies** `u-s43-05` — Illustrates fn failing to see heavy_limit while closure captures it.
- `u-s43-07` **explains** `u-s43-05` — Explains immutable borrow as the default read-only capture mode.
- `u-s43-09` **exemplifies** `u-s43-08` — Shows mutable closure count_heavy mutating count.
- `u-s43-10` **qualifies** `u-s43-08` — Applies single-writer borrow rule while a mutable-borrow closure is alive.
- `u-s43-12` **exemplifies** `u-s43-11` — Shows file_notes moving notes into van_log.
- `u-s43-13` **explains** `u-s43-07` — Names the three capture behaviors as Fn, FnMut, and FnOnce.
- `u-s43-14` **qualifies** `u-s43-13` — Clarifies that Fn closures also satisfy FnMut bounds like sort_by_key.
- `u-s43-16` **exemplifies** `u-s43-15` — Demonstrates move || capturing van by value despite only reading it.
- `u-s44-02` **answers** `u-s44-01` — Introduces iterators as a cleaner alternative to verbose imperative loops.
- `u-s44-05` **exemplifies** `u-s44-04` — Shows filter + map + sum computing total weight for New York.
- `u-s44-07` **exemplifies** `u-s44-06` — Shows unconsumed map doing nothing and triggering a compiler warning.
- `u-s44-10` **supports** `u-s44-05` — Explains why chained closures compile to loop-equivalent machine code.
- `u-s44-11` **supports** `u-s44-06` — Explains that laziness avoids allocating intermediate Vecs between steps.
- `u-s45-04` **contrasts-with** `u-s45-03` — Distinguishes searching methods (find/position) from reduction (fold).
- `u-s45-11` **qualifies** `u-s44-05` — Recommends falling back to a for loop if an iterator chain becomes hard to read.
- `u-s46-02` **supports** `u-s44-05` — Recaps closures and lazy iterator chains.
- `s30-reacting-to-variants-open-question` **answers** `su-l23-status-line-match` — Lecture 23 answers how to react cleanly to each ParcelStatus enum variant using exhaustive match arms.
- `su-l26-chained-match-open-question` **answers** `su-37-02` — Lecture 27 introduces the ? operator to eliminate the verbose chained-match boilerplate flagged at the end of Lecture 26.
- `su-42-09` **answers** `u-s43-01` — Closures in Lecture 31 fulfill Lecture 30's motivation for passing custom sorting/checking logic to collection methods.
