# Exercise 2: Writing a Custom Trait-Bounded Function (`E0277`) [Inferred Practice Adaptation]

> **Source Grounding Note:** This practice drill is an **inferred** adaptation grounded in the Module 8 `Label` trait-bound walkthrough across `Parcel`, `Pallet`, and `TrackingCode`.

## User Job
Write a generic function constrained by `Label` and predict how the compiler enforces that bound across `Parcel`, `Pallet`, and `TrackingCode`.

## Drill Task
Given `pub trait Label` (providing `fn label_text(&self) -> String` and default `fn print_label(&self)`), implemented for `Parcel` and `Pallet` but **not** for `TrackingCode`:

1. Write `fn print_all<...>(items: &[T])` that calls `item.print_label()` for every element.
2. Predict the exact compiler error code when calling `print_all(&codes)` where `codes: Vec<TrackingCode>`.
3. Explain why catching this at compile time prevents runtime failures.

## Success Criteria
- `print_all` compiles cleanly and accepts both `&[Parcel]` and `&[Pallet]` through the shared `Label` trait bound.
- Calling `print_all(&codes)` fails `cargo check` at the call site, and you accurately identify the exact compiler error code and unsatisfied trait bound for `TrackingCode`.
- You can explain why rejecting missing trait implementations at compile time prevents runtime failures.

## Retry Loop
1. Write `print_all` and run `cargo check` against `&[Parcel]`, `&[Pallet]`, and `&[TrackingCode]`.
2. If the compiler rejects `item.print_label()`, verify the `Label` bound is present on `T` and retry.
3. After your attempt, review [Module 8 Drill Solutions](../solutions/01-module8-drills-solutions-and-rubric.md#exercise-2).
