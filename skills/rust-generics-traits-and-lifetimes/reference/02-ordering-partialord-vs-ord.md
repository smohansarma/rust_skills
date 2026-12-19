# Reference: `PartialOrd` vs. `Ord` Ordering Guarantees

## User Job
Choose accurately between `PartialOrd` and `Ord` when writing trait bounds or deriving ordering traits.

## Comparison Table
| Trait | Mathematical Guarantee | Operations / APIs Enabled | Example Counterexample |
| :--- | :--- | :--- | :--- |
| `PartialOrd` | Partial order: some value pairs may be incomparable | `<`, `<=`, `>`, `>=` (e.g., `largest<T: PartialOrd + Copy>`) | `f64` (`NaN` is neither `<`, `>`, nor `==` to other floats) |
| `Ord` | Total order: any two values can be ordered (`Ordering::Less`, `Equal`, `Greater`) | `Vec::sort`, `BTreeMap` keys, total comparisons | Cannot be implemented by `f64` |

## Decision Rules
- Require `PartialOrd` in generic algorithms that only need `<` / `>` comparisons and should support types with partial orders.
- Require or derive `Ord` (which requires `PartialOrd` and `Eq`) whenever calling `Vec::sort` or needing a guaranteed total ordering across all possible values.
