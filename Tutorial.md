# Basic usage

With the default settings, Prusti checks absence of panics. For example, consider the following program which always panics when executed:

```rust
pub fn main() {
    unreachable!();
}
```

When run on the previous program, Prusti reports a verification error:

```plain
error[P0004]: unreachable!(..) statement might be reachable
 --> src/lib.rs:4:5
  |
4 |     unreachable!();
  |     ^^^^^^^^^^^^^^^
  |
```

This message correctly points out that the `unreachable!()` statement is actually reachable.

By design Prusti is conservative, so it will report a verification error *unless* it can prove that the statement is unreachable. For example, in the following program Prusti proves that the condition of the `if` branch is `false`, so no verification error is reported:

```rust
extern crate prusti_contracts;
pub fn main() {
    let a = 5;
    if a <= 0 {
        unreachable!();
    }
}
```

Since Prusti is conservative, if it reports no verification errors then it means that the program is provably correct with regard to the checked properties.

# Overflow checks

There are two ways to enable overflow checks in Prusti, depending on how you use the tool:

* If you use Prusti from the IDE, create a file named `Prusti.toml` containing `CHECK_BINARY_OPERATIONS=true` in the same folder of the program that you want to verify.
* If you run Prusti from the command line, place the `Prusti.toml` in the folder from which you run Prusti, or set the `PRUSTI_CHECK_BINARY_OPERATIONS=true` environment variable.

By default, overflow checks are disabled and Prusti models each integer type as an unbounded integer. When overflow checks are enabled, however, Prusti models integers as bounded values, whose range depends on the type of the integer. Values of `u32` types, for example, are thus known to be between `0` and `2^32 - 1`.

# Specifications

In Prusti, the functional behaviour of a function can be specified by
using preconditions, postconditions, and loop invariants. They can be
provided by using the Rust attribute syntax:

+   `#[requires="precondition"]` 
+   `#[ensures="postcondition"]` 
+   `#[invariant="loop invariant"]` 

For example, specification for a `max` function could be provided as follows:

```rust
extern crate prusti_contracts;

#[pure]
#[ensures="result >= a && result >= b"]
#[ensures="result == a || result == b"]
fn max(a: i32, b: i32) -> i32 {
    if a < b {
        b
    } else {
        a
    }
}
```

The initial `extern crate prusti_contracts;` is needed by Prusti to typecheck the
specifications, and `result` is a keyword for referring to the function's result.

Specifications must be side-effect free and, therefore, they can call
only pure functions. Pure functions are identified by marking them with
an attribute `#[pure]`. They can take shared references as arguments,
but can return only integers and booleans.

Specifications are Rust boolean expressions extended with old
expressions, quantifiers, and pledges.

**Old expressions** are used to refer to the value that a memory
location pointed at by a mutable reference had at the beginning of the
function:

```rust
extern crate prusti_contracts;

#[ensures="*x == old(*x) + 1"]
pub fn inc(x: &mut u32) {
    *x += 1;
}
```

**Quantifiers** are typically used for describing how a method call
changes a container such as a vector:

```rust
#[requires="0 <= index && index < self.len()"]
#[ensures="self.len() == old(self.len())"]
#[ensures="self.lookup(index) == value"]
#[ensures="
    forall i: usize :: (0 <= i && i < self.len() && i != index) ==>
    self.lookup(i) == old(self.lookup(i))"]
pub fn store(&mut self, index: usize, value: i32) {
    ...
}
```

The supported syntax of quantifiers is:
```plain
forall <bounded variable>: <bounded variable type> :: <filter> ==> <expression>
```

However, **pledges** should be used for modelling an assignment to
vector element because, in Rust, `v[i] = 4` is not a method call
`v.store(i, 4)` but a reborrow `let tmp = v.get_mut(i); *tmp = 4`. For
example, a wrapper around Rust `Vec<i32>` could be implemented as
follows:
```rust
extern crate prusti_contracts;

pub struct VecWrapperI32{
    v: Vec<i32>
}

impl VecWrapperI32 {
    #[trusted]
    #[pure]
    #[ensures="result >= 0"]
    pub fn len(&self) -> usize {
        self.v.len()
    }

    /// A ghost function for specifying values stored in the vector.
    #[trusted]
    #[pure]
    #[requires="0 <= index && index < self.len()"]
    pub fn lookup(&self, index: usize) -> i32 {
        self.v[index]
    }

    #[trusted]
    #[requires="0 <= index && index < self.len()"]
    #[ensures="*result == old(self.lookup(index))"]
    #[ensures="after_expiry(
        self.len() == old(self.len()) &&
        self.lookup(index) == before_expiry(*result) &&
        (
            forall i: usize :: (0 <= i && i < self.len() && i != index) ==>
            self.lookup(i) == old(self.lookup(i))
        )
        )"]
    pub fn index_mut(&mut self, index: usize) -> &mut i32 {
        self.v.get_mut(index).unwrap()
    }
}
```

The syntax for a pledge is `after_expiry<reference>(condition)` where
`reference` is the reborrowing reference (defaults to `result`, which is
currently the only thing one can write until we have support for
reference fields) and `condition` specifies how the borrowed data
structure will look once the borrow expires. To refer to the state that
a memory location pointed at by the reference has just before expiring,
use `before_expiry(*reference)`.

`#[trusted]` annotation instructs Prusti to do not verify the body of
the function. This allows providing trusted wrappers over standard
library functions.

*Note:* the current specification parsing and error localisation
mechanism is limited and not robust. We are currently writing a new
version that is based on the procedural macro interface.
