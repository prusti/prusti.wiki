This tutorial presents the basics of Prusti and some of the supported specifications.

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
 --> src/lib.rs:2:5
  |
2 |     unreachable!();
  |     ^^^^^^^^^^^^^^^
  |
```

This message correctly points out that the `unreachable!()` statement might actually be reachable.

The message says "might" because by design Prusti is conservative, so it reports a verification error *unless* it can prove that the statement is unreachable, like in the following example:

```rust
pub fn main() {
    let a = 5;
    if a <= 0 {
        unreachable!();
    }
}
```

On this program, Prusti proves that the condition of the `if` branch is `false`, so no verification error is reported.

Since Prusti is conservative, if it reports no verification errors then it means that the program is provably correct with regard to the checked properties.

# Overflow checks

There are two ways to enable overflow checks in Prusti, depending on how you use the tool:

* If you use Prusti from the IDE, create a file named `Prusti.toml` containing `CHECK_BINARY_OPERATIONS=true` in the same folder of the program that you want to verify.
* If you run Prusti from the command line, place the `Prusti.toml` in the folder from which you run Prusti, or set the `PRUSTI_CHECK_BINARY_OPERATIONS=true` environment variable.

By default, overflow checks are disabled and Prusti models each integer type as an unbounded integer. When overflow checks are enabled, instead, Prusti models integers as bounded values with a range that depends on the type of the integer. Values of `u32` types, for example, would be modeled to be between `0` and `2^32 - 1`.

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

The initial `extern crate prusti_contracts;` is needed by Prusti to typecheck the specifications, and `result` is a keyword for referring to the function's result.

Specifications must be deterministic and side-effect free. Therefore, they can call only deterministic and side-effect free functions, which we call *pure*. Pure functions are identified by the `#[pure]` attribute. They can take shared references as arguments, but currently they can return only integers and booleans.

Specifications are Rust boolean expressions extended with old expressions, quantifiers, and pledges.

**Old expressions** are used to refer to the value that a memory location pointed at by a mutable reference had at the beginning of the function:

```rust
extern crate prusti_contracts;

#[ensures="*x == old(*x) + 1"]
pub fn inc(x: &mut u32) {
    *x += 1;
}
```

**Quantifiers** are typically used for describing how a method call changes a container such as a vector:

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

**Pledges** are a construct that can be used to specify the behaviour of functions that reborrow.
For example, pledges should be used for modelling an assignment to a vector element because, in Rust, `v[i] = 4` is not a method call `v.store(i, 4)` but rather `let tmp = v.get_mut(i); *tmp = 4`, where `get_mut` is a method that reborrows the `v` receiver to return a reference to a particular element. As a full example, a wrapper around Rust `Vec<i32>` could be implemented as follows:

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

*Note:* the current specification parsing and error localisation mechanism is limited and not robust. We are working on improving it.


## Loop invariants

Loop invariants (starting from 15-06-2020) are evaluated and enforced **in the body, after the loop condition**. This enables Prusti to verify loops in which the loop-condition has side effects.

| Feature                                                | Status                               |
| ------------------------------------------------------ | ------------------------------------ |
| Loop conditions without side-effects                   | Supported :heavy_check_mark:         |
| Loop conditions with side-effects                      | Supported :heavy_check_mark:         |
| Loops with `break`, `continue`, or `return` statements | Supported :heavy_check_mark:         |
| Loans that cross a loop boundary (e.g. loans defined outside the loop, expiring in the loop) | Not supported yet :construction:     |

In general, given a loop 
```rust
#[invariant="I"]
while { G; g } {
  // <-- position of the loop invariant evaluation
  B
}
```
Prusti checks the following:
1. the first time that `G` has been executed, if `g` is `true` then the loop invariant must hold;
2. assuming that the loop invariant holds, after executing `B; G`, if `g` is `true` then the loop invariant must hold as well;

After the loop, Prusti knows that the program is in a state in which the loop condition evaluated to `false`. This can happen for two reasons:
1. The loop body has never been executed, because the first evaluation of the loop condition gave `false`. In this case, the loop invariant is never reached.
2. The loop executed some loop iterations, then after executing `B` the evaluation of `{ G; g }` gave `false`.

Finally, the loop invariant is not enforced when exiting from a loop with a `break` or `return` statement.

As an example, consider the following program. The loop condition calls `test_and_increment`, and the call has side effects:
```rust
#[ensures="result == (old(*i) >= 0)"]
#[ensures="*i == 1 + old(*i)"]
fn test_and_increment(i: &mut usize) -> bool {
    let old_i = *i;
    *i += 1;
    old_i >= 0
}

#[requires="*i > 0"]
fn work(i: &mut usize) {
    // ...
}

fn main() {
    let mut i = 0;

    #[invariant="i > 0"] // ----------------+
    while test_and_increment(&mut i) { //   |
        // <--------------------------------+ The loop invariant is evaluated here
        work(i);
    }

    assert!(i <= 0);
}
```
We can assert `i <= 0` after the loop, because in the last evaluation of the loop condition `i >= 0` was `false`, and `i` was then incremented by one.

Note that it would be wrong to assert `i < 0` after the loop, because it is possible to have `i == 0`. Note also that the loop invariant `i >= 0` is not strong enough to verify the program, since `work` requires `i > 0`. In fact, after `test_and_increment` returns `true`, `i` cannot be `0` because of the `+= 1`.


## Trait Contract Refinement

In some cases, marker traits simply modify the behavior of methods in their super-traits. For instance consider the `PartialEq<T>` and `Eq` traits. In order to consider this additional behavior for verification, traits support contract refinement on trait level:

```rust
pub trait PartialEq<Rhs: ?Sized = Self> {
    #[ensures="<partial equivalence formulas>"]
    fn eq(&self, other: &Rhs) -> bool;
}

#[refine_ensures(PartialEq::eq="self.eq(&self)")]
pub trait Eq: PartialEq<Self> {}
```

Thus, any client implementing `Eq` on a custom type can take advantage of the additional semantics of the total equivalence. Similarly `#[refine_requires]` can be used to refine the precondition of a super-trait.

> Such trait refinement is not scoped. Therefore, considering the previous example, implementing `Eq` on a type implies that the total equivalence contract is always considered on the type, irrespective of whether `Eq` is in scope or not.