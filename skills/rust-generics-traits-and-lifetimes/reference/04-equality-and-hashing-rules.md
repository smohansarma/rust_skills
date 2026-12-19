# Reference: `PartialEq`, `Eq`, and `Hash` Key Rules

## User Job
Determine when a type can implement `Eq` and serve as a `HashMap` key, and why `f64` is rejected.

## Comparison Table
| Trait | Contract | Floating-Point (`f64`) Status | Required for `HashMap` Keys? |
| :--- | :--- | :--- | :--- |
| `PartialEq` | Enables `==` and `!=` (symmetric & transitive, not necessarily reflexive) | Implemented | No (not sufficient alone) |
| `Eq` | Marker supertrait promising reflexivity (`x == x` for every value) | **Not implemented** because IEEE `NaN != NaN` | **Yes** (`K: Eq + Hash`) |
| `Hash` | Maps a value deterministically to a hash number | **Not implemented** for `f64` | **Yes** (`K: Eq + Hash`) |

## Decision Rules
- Derive `PartialEq, Eq, Hash` together on domain identifier types such as `TrackingCode` so they work directly as `HashMap<TrackingCode, Parcel>` keys.
- Never attempt to use raw `f64` directly as a `HashMap` key; store exact integer units (such as whole cents `u32` or `weight_grams: u32`) when equality and hashing are required.
