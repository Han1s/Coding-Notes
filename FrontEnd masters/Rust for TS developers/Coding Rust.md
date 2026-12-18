### value, mutable, immutable

#### value
```rust
x = 5 // x holds value 5
y = &x // references x read only
y = &mut x // references x mutable, but the x has to be also mutable

fn do_this(&self) // function that references itself
() // this is a unit, effectively nothing value, similiar to void
```