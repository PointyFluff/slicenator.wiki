# Slicenator

## Usausage:

```rust
use slicenator::*;

const QFACTOR: i32 = 198;

fn main() {
    let t: Vec<_> = (0..10).step_by(2).collect();
    let u: Vec<_> = (0..20).step_by(4).collect();

    let e: Vec<_> = vec![0, 8, 32, 72, 128);
    let q: Vec<_> = mul_slice(&t, &u);
    assert_eq!(e, q);

    let e: i32 = 42;
    let q: i32 = dot_slice(&t, &u) - QFACTOR;
    assert_eq!(e, q);
}
```