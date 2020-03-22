[TODO do we want to avoid qualified predicates?]

# Predicates

A predicate is like a programming function that returns a [[boolean|constraints]].  While they are a special case of Alloy functions, they are more fundamental to modeling and addressed first.

Predicates take the form

```alloy
pred name {
  constraint
}
```

Once defined, predicates can be used as part of boolean expressions. The following is a valid spec:

```alloy
sig A {}

pred at_least_one_a {
  some A
}

pred more_than_one_a {
  at_least_one_a and not one A
}

run more_than_one_a
```

**WARNING**: Predicates and functions **cannot**, in the general case, be recursive. Limited recursion is possible, see [[here|Commands#Recursion-Depth]] for more info.

## Parameters

Predicates can also take arguments.

```alloy
pred foo[a: Set1, b: Set2...] {
  expr
}
```

The predicate is called with `foo[x, y]`, **using brackets, not parens**. In the body of the predicate, `a` and `b` would have the corresponding values.

### [A] Receiver Syntax

The initial argument to a predicate can be passed in via a `.` join. The following two are equivalent:

```alloy
pred[x, y, z]
x.pred[y, z]
```

# Functions

Alloy functions are equivalent to programming functions. They have the same structure as predicates, but also return a value:

```alloy
fun name[a: Set1, b: Set2]: output_type {
  expression
}

```

**TIP:** if a function is constant (does not take any parameters), the analyzer casts it to a constant set. This means if we have a function of parameter


```alloy
fun foo: A -> B {
  expression
}

```

Then `^foo` is a valid expression.

## [A] Parameter Overrides

The parameters of a function (or predicate) can shadow a global value. In this case, you can retrieve the original global value by using `@val`. See also [[TK]] and [[TK]]


```alloy
TK
```


# Facts

A fact has the same form as a global predicate:

```alloy
fact name {
  constraint
}
```

A fact is _always_ considered true by the Analyzer. Any models that would violate the fact are discarded instead of checked. This means that if a potential model both violates an assertion and a fact, it is not considered a counterexample.

```alloy
sig A {}

-- This has a counterexample
check {no A}

-- Unless we add this fact
fact {no A}
```

**TIP:** For facts, the name is optional. In addition, the name can be a string. So this is a valid fact:


```alloy
fact "no cycles" {
  all n: Node | n not in n.^edge
}
```

### [A] Implicit Facts

You can write a fact as part of a signature. The implicit fact goes after the signature definition and relations. Inside of implicit fact, you can get the current atom with `this`.


```
TK
```

Fields are automatically expanded in the implicit fact to `this.field`. This means you cannot apply the relation to another atom of the same signature inside the implicit fact. You can access the original relation by using the `@` operator:

```
-- undirected graphs only

sig node {
, edge: set node
} {
  all link: edge| this in link.edge -- invalid
  all link: edge| this in link.@edge -- valid
} 

```



