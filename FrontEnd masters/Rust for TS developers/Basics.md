## Why Rust?

- Ergonomics
    - it has more novel things
    - the skill ceilling is higher

### Variables
```rust
let foo = 5; // constant
let mut foo = 5; // mutable
```

### Shadowing
- using the same name as it changes
```rust
let foo = get_file(args); // FileHandle
let foo = read_file(foo); // String
let foo = tokenize_and_do_things_to_string(foo); // Vec<String>
```

### Conditions
```rust
if condition && second || this_one {  
...
} else if ...
else ...
```

### Loops
```rust
for i in 0..10 {
...
} 
// inclusive (includes 10)
for i in 0..=10 {}

while true {} // foreverloop {}

for x in some_array {}vec![1, 2, 3].iter().map(...)// Huge amount of things here
```

### Functions
```rust
function foo(arg1: number, arg2: number) {
...
}

// numbers can be a bit complicated
fn foo(arg1: f65, arg2: f64) {
...
}
```

### Returns
```rust
// you have to do return types in rust

fn foo() => usize {
	return 5;
}
```

### Closures
```rust
|x| => x + 1

|x| x + 1
```


### Classes
```rust

// Data and behavior are defined in two separate blocks
struct Foo {
	properties ...
	pub properties...
}

impl Foo {
	// these are both static methods
	fn this() // available usage within the file
	pub fn this() // available usage within the file
	
	// instance methods
	fn this(&self)...
	'fn this(&mut self)...
	
	// publis instance methods
	pub fn this(self)...
}
```

### Interfaces
```rust
trait Foo {
	// no properties
	fn method(&self) -> retType;
}

impl Foo for MyStruct {
	...
}
```

### Numbers and strings
```rust
i<NUMBER> // integer
u<NUMBER> // positive only
f<NUMBER> // number that requies decomal point
usize = // u<NUMBER> where <NUMBER> is your system arch (64bit = u64)
isize = // i<NUMBER> where <NUMBER> is your system arch (64bit = i64)


4 / 3 = 1
4.0 / 3 = not allowed
4 * -1 = -4
let foo = 4u32; 
```

### The difference between `String` and `&str`
- `String` is mutable
- `&str` is a view into a String
	- immutable 

### Basics on Rust
- **unwraps** and **clones** probably should not be used except at the beginning

## Vector, Tuple, Struct
#### Vector
vector and `[]` in TS are almost identical and functionally equivalent
```typescript
const a = [1, 2, 3] as const;
```
is the same as
```rust
let a = vec![1, 2, 3];
```

Mutating data
```rust
let a = vec![1, 2, 3];
a.push(6); // Error: a is not mutable

// but we can shadow
let mut a = a;
a.push(6);
```

Accessing Data
```rust
let a = vec![1, 2, 3];
let item = a[2]; // does work, but panics if out of bond
let item = a.get(2); // better, returns Option<T> where T can be i32, all things that can be undefined in rust must be sppecified with an Option
```

#### Tuple
- tuple is a fixed structure
```rust
const a = [5, "hello"];

// you can pattern match / destructure tuples
let a = (5, String::from("hello"));
let (my_num, my_str) = a;

// you can even pattern match a function
let a = (5, String::from("hello"));
fn bar((my_num, my_str): (i32, String)) {
}

bar(a);
```

#### Struct
```rust
struct MyStruct {
	x: usize,
	y: usize,
	z: usize,
}

fn bar(MyStruct { y, z, ..}: MyStruct) -> bool {
	return y * z < 100;
}

fn main() {
	let foo = MyStruct {
		x: 69,
		y: 420,
		z: 1337,
	}
	
	let MyStruct { x, .. } = foo;
	let MyStruct { y, z, .. } = foo;
	let MyStruct { x, y, z } = foo;
	
	if let MyStruct {x, .. } = foo {
		println!("things about x {}", x)
	}
}
```

## unwrap, todo, unreachables
- only exist in rust

#### todo
```rust
fn not_complete_fn(x: usize) -> bool {
	if x < 10 {
		return true;
	}
	
	todo!("finish later");  // good for specific error cases for example
}

fn main() {
}
```

#### unreachable
```rust
fn only_evens(x: usize) -> bool {
	if x % 2 {
		unreachable!("this should never happen");
	}
	
	todo!("finish later");  // good for specific error cases for example
}

fn main() {
}
```

#### unwrap
if you unwrap error or undefined the program crashes
```rust
fn not_complete_fn(x: usize) -> bool {
	if x < 10 {
		return true;
	}
	
	todo!("finish later");  // good for specific error cases for example
}

fn main() {
	let foo = some(5);
	let bar: i32 = foo.unwrap(); // lifts values from function
}
```