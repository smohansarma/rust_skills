# Reference: Dyn-Compatibility Rules (`E0038`)

## User Job
Determine before designing a trait whether it can be used as `dyn Trait`, and resolve `error[E0038]` when a trait is rejected for dynamic dispatch.

## Rule
A trait is **dyn-compatible** only if **every method** on the trait can be invoked through a runtime vtable without knowing the concrete underlying type's size or generic parameters.

## Common `E0038` Disqualifiers
| Feature in Trait Method | Example | Why Vtable Fails | Result |
| :--- | :--- | :--- | :--- |
| Returns `Self` by value | `Clone` (`fn clone(&self) -> Self`) | Caller cannot allocate return space without knowing concrete `Self` size | `Box<dyn Clone>` fails with **`E0038`** |
| Generic method type parameter | `pub trait Export { fn export<W: Write>(&self, out: W); }` | A fixed vtable cannot store an entry for every possible concrete `W` | `dyn Export` fails with **`E0038`** |
| Receiver `&self` / `&mut self`, concrete return/args | `Label` (`fn label_text(&self) -> String`, `fn print_label(&self)`) | Fixed vtable slot per method | **Dyn-compatible** (`Box<dyn Label>` compiles) |

## Decision Rule
Keep traits intended for `dyn Trait` free of `Self`-by-value returns and generic method parameters (or split non-dyn-compatible helper methods into a separate trait).
