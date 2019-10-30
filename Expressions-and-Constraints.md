[Not sure if we want to use "constraint" or something else. / Boolean Expressions / Whatever we want to call this]

# Expressions

Expressions are anything that returns a number, boolean, or set. Boolean expressions are also called [[constraints]].

Information about relational expressions are found in the [[sets|Sets-and-Relations#sets]] and [[relations|Sets-and-Relations#relations]] chapters. There are two additional constructs that can be used with both boolean and relational expressions.

[todo link to integer expressions].

### implies - else

When used in conjunction with `else`, `implies` acts as a conditional. `p implies A else B` returns A if p is true and B if p is false. `p` must be a boolean expression.

See below for using `=>` as a constraint.

### [A] Let

`let` defines a local value for the purposes of the subexpression.

```alloy
let x = A + B, y = C + D |
   x + y
```

In the context of the `let` expression `x + y = (A + B) + (C + D)`. `let` is mostly used to simplify complex expressions and give meaningful names to intermediate computations.

If writing a boolean expression, you may use a [[{}]] instead of `|`.

`let` bindings are not recursive. [Explain what this means]

**WARNING:** As with [[predicate]] parameters, `let` can shadow a global value.

# Constraints

## Bar expressions

A bar expression is one of the form:

```
  some x: Set | 
    expr
```

In this context, the expression is true iff `expr` is true.

[TODO I think this is only for quantifiers, might move there]

## Paragraph expressions

If multiple constraints are surrounded with braces, they are all `and`ed together. The following two are equivalent: 

```alloy
  expr1 or {
    expr2
    expr3
      ...
  }

  expr1 or (expr 2 and expr3 and ...)
```

## Constraint Types

All constraints can be inverted with `not` or `!`. To say that A is not a subset of B, you can write `A !in B`, `A not in B`, `!(A in B)`, etc.

### Relation Constraints 

#### `=`

`A = B` means that both sets of atoms or relations have the exact same elements. `=` can **not** be used to compare two booleans. Use `iff` instead.

#### `in`

* `A in B` means that every element of A is also an element of B. This is also known as a "subset" relation. 
* `x in A` means that x is an element of the set A.

**Note:** The above two definitions are equivalent as all atoms are singleton sets: x is the set containing x, so `x in A` is "the set containing just x is a subset of A".

#### size expressions

There are four constraints on the number of elements in a set:

* `no A` means A is empty.
* `some A` means A has _at least one_ element.
* `one A` means A has _exactly one_ element.
* `lone A` means A is either empty or has exactly one element.

In practice, `no` and `some` are considerably more useful than `one` and `lone`.

**NOTE:** Relations are each exactly one element, no matter the order of the relation. If `a`, `b,` and `c` are individual atoms, `(a -> b -> c)` is exactly one element, while `(a -> b) + (a -> c)` is two.

#### `disj[A, B]`

`disj[A, B]` is the predicate "A and B share no elements in common". Any number of arguments can be used, in which case `disj` is _pairwise-disjoint_. This means that `disj[A, B, C]` is equivalent to `disj[A, B] and disj[B, C] and disj[A, C]`.


### Boolean Constraints

Boolean constraints operate on booleans or predicates. They can be used to create more complex constraints.

All boolean constraints have two different forms, a symbolic form and an English form. For example, `A && B` can also be written `A and B`.

word | symbol
-----|-----
`and`| `&&`
`or` | `||`
`not`| `!`
`implies` | `=>`
`iff` | `<=>`

The first three are self-explanatory. The other two are covered below:

[TODO precedence]

#### `implies`/`=>`

`P implies Q` is true if Q is true whenever P is true. If P is true and Q is false, then `P implies Q` is false. If P is false, then `P implies Q` is automatically true.


[TODO is more explanation necessary?]
(Consider the statement `x > 5 implies x > 3`).

#### `iff`/`<=>`

`P iff Q` is true if P and Q are both true or both false. Use this for booleans instead of `=`.

**TIP:** `xor[A, B]` can be written as `A <=> !B`.

### Quantifiers

A **quantifier** is an expression about the elements of a set. All of them have the form

```
  some x: A | 
    expr
```

This expression is true if `expr` is true for any element of the set of atoms `A`. As with `let`, `x` becomes a valid identifier in the body of the constraint.

Instead of using a pipe, you can also write it as

```
  some x: Set { 
    expr1
    ...
  }
```

In which case it is treated as a standard paragraph expression.

The following quantifiers are available:

* `some x: A`: `expr` is true for _at least one_ element in `A`.
* `all x: A`: `expr` is true for _every_ element in `A`.
* `no x: A`: `expr` is **false** for every element of `A`.
* [A] `one x: A`: `expr` is true for exactly one element of `A`.
* [A] `lone x: A`: equivalent to `(one x: A | expr) or (no x: A | expr)`.

As discussed below, `one` and `lone` can have some unintuitive consequences.

**TIP:** As with all constraints, `A` can be any set expression. So you can write `some x: (A + B - C).rel`, etc.

#### Multiple Quantifiers

There are two syntaxes to quantify over multiple elements:

```alloy
-- 1
some x, y, ...: A | expr

-- 2
some x: A, y: B, ... | expr
```

For case (1) all elements will be drawn from `A`. For case (2) the quantifier will be over all possible combinations of elements from A and B. The two forms can be combined, as in `all x, y: A, z: B, ... | expr`.

Elements drawn do **not** need to be distinct. This means, for example, that the following is automatically false if A has any elements:

```alloy
all x, y: A |
  x.rel != y.rel
```

As we can pick the same element for `x` and `y`. If this is not your intention, there are two ways to fix this:

```alloy
-- 1
all x, y: A |
  x != y => x.rel != y.rel

-- 2
all disj x, y: A |
  x.rel != y.rel
```

For case (1) we can still select the same element for `x` and `y`; however, the `x != y` clause will be false, making the whole clause true. For case (2), using `disj` in a quantifier means we cannot select the same element for two variables.

[TODO warn about `one` and `lone`]

#### Relational Quantifiers

TODO
