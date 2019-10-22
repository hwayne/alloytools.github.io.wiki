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

## Paragraph expressions

In the context of a constraint
Constraints can be placed in 
[Where expressions can appear]

## Bar expressions

A bar expression is one of the form:

```
  some x: Set | 
    expr
```

In this context, the expression is true iff `expr` is true.
