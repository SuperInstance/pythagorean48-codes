# pythagorean48-codes


![CI](https://github.com/SuperInstance/pythagorean48-codes/actions/workflows/rust-ci.yml/badge.svg)

## Install

```sh
cargo add pythagorean48-codes
```

or in Cargo.toml:

```toml
[dependencies]
pythagorean48-codes = "0.1.2"
```

Latest release: **0.1.2** — [docs.rs](https://docs.rs/pythagorean48-codes) · [source](https://github.com/SuperInstance/pythagorean48-codes) · [CHANGELOG](CHANGELOG.md)

## Version history

| Version | Released | What changed |
|---|---|---|
| 0.1.2 | 2026-12-25 | Released 2026-12-25. |
| 0.1.1 | 2026-12-25 | README: adding up two turns does not always give one of the 48 (616 of 2,304 pairs do). It used to say always. README: how far apart the dir |
| 0.1.0 | 2026-05-07 | First version. |


## Meta

**Domain:** other
**Depends on:** —
**Depended by:** —
**Implements:** Pythagorean-48 directional encoding — 48 compass points as exact integer pairs (...
**Related:** —


**Forty-eight exact directions. Zero drift, unlimited hops.**

A 48-direction compass rose where every vector lands exactly on the unit circle. No floating-point encoding. No error accumulation. Each direction is represented as a Pythagorean triple `(x, y)` where `x² + y² = 1` exactly — integer numerators over matching denominators.

## Why 48?

Forty-eight directions (`log₂(48) ≈ 5.585 bits per vector`) is enough granularity for most navigation, trust propagation, and consensus routing. But the key property isn't the angular resolution — it's that every one of them is exact. Send it, store it, compare it, a million hops: the same code means the same direction, to the last digit.

**Adding up turns is another matter.** Turn by one of the 48 and then by another, and about three times out of four (1,688 of 2,304 pairs) the result is not one of the 48. No finite set of exact directions can avoid this, except the four quarter turns. Rounding back to the 48 after each turn drifts. To check exactly that a chain of turns closes, use `Trail` in [pythagorean48](https://github.com/SuperInstance/pythagorean48), or the ledger in [constraint-theory-core](https://github.com/SuperInstance/constraint-theory-core).

The directions are not evenly spaced: the gaps go from 3.6° to 12.7°, so a direction can be off by up to 6.3°. The last four (21-20-29) have no swapped partners, so a quarter turn of those four is not in the set. The numbers 0 to 47 are not in order around the circle, and adding two numbers does not add two angles.

## Where it's used

- **fleet-coordinate** — trust topology encoding. Agents pass a direction on through the fleet. After 10,000 hops, the direction is exactly what it started as.
- **holonomy-consensus** — consensus verification. Cycle detection on directed trust graphs. Needs exact direction comparison. Float comparison would break on rounding.
- **aboracle** — research note encoding. Mapping ideas to exact directions for spatial indexing.

## Quick start

```rust
use pythagorean48_codes::TrustVector;

let v = TrustVector::from_f32(0.6, 0.8);
let (x, y) = v.to_f32(); // exact round-trip

let all = TrustVector::all_directions(); // the full 48-direction codebook
```

Python:

```python
from pythagorean48 import TrustVector

v = TrustVector.from_f32(0.6, 0.8)
x, y = v.to_f32()
```

## The math

Each direction is a Pythagorean triple `(xn/xd, yn/yd)` where `xn² + yn² = xd²`. The codebook draws from:

- 3-4-5 → 8 directions
- 5-12-13 → 8 directions
- 7-24-25 → 8 directions
- 8-15-17 → 8 directions
- 9-40-41 → 8 directions
- Cardinal axes → 4 directions
- Swapped variants → 4 directions

Every vector fits in 16 bits. No floats. No loss.

## Install

There is no Python package on PyPI yet. The Python lines above show what it would look like.
cargo add pythagorean48-codes
```

Python package published to PyPI.

## License

MIT OR Apache-2.0
