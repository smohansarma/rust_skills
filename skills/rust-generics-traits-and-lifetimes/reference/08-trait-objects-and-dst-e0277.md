# Reference: Traits, Dynamically Sized Trait Objects (`dyn Trait`), and `E0277`

## User Job
Diagnose why `Vec<Label>` and `Vec<dyn Label>` fail to compile and understand why `dyn Trait` is a dynamically sized type (DST).

## Type-System Distinction
| Construct | Kind | Known Size at Compile Time? | Valid Inside `Vec<...>`? |
| :--- | :--- | :--- | :--- |
| `Label` | Trait (not a type) | N/A | **No** (syntax/type error) |
| `dyn Label` | Dynamically sized trait object type (DST) | **No** (`Parcel` = 56 bytes, `Pallet` = 48 bytes) | **No** (`error[E0277]: size for values of type dyn Label cannot be known at compilation time`) |
| `Box<dyn Label>` | Fat pointer (heap `data` + `vtable`) | **Yes** (2 pointer words) | **Yes** (`Vec<Box<dyn Label>>`) |
| `&dyn Label` | Borrowed fat pointer (`data` + `vtable`) | **Yes** (2 pointer words) | **Yes** (`Vec<&dyn Label>`, subject to borrow lifetime) |

## Decision Rule
Whenever `cargo check` reports `E0277` on `dyn Trait` needing `Sized`, place `dyn Trait` behind a pointer (`&dyn Trait`, `&mut dyn Trait`, or `Box<dyn Trait>`).
