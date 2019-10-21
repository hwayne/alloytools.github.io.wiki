# Commands

A **command** is what actually runs the analyzer. It can either find models that satisfy your specification, or counterexamples to given properties.

By default, the analyzer will run the top command in the file. A specific command can be run under the `Execute` menu option.

## `run`

**run** tells the analyzer to find a matching example of the spec.

### `run pred`

Find examples where `pred` is true. If no examples match, the analyzer will suggest the predicate is inconsistent (see [unsat core]). The predicate may be consistent if the [scope] is off. 

```alloy
sig Node {
	edge: set Node
}

pred self_loop[n: Node] {
  n in n.edge
}

pred all_self_loop {
  all n: Node | self_loop[n]
}

run all_self_loop
```
The analyzer will title the command as the predicate.

![image](https://user-images.githubusercontent.com/2660212/67243759-ee415a00-f41d-11e9-881f-2fde6a88eb2c.png)


### `run {constraint}`

Finds an example satisfying the ad-hoc constraint in the braces.

```alloy
// some node with a self loop
run {some n: Node | self_loop[n]}
```

**TIP:** The analyzer will title the command `run${num}`. You can give the command a name by prepending the `run` with `name:`:

```alloy
some_self_loop:run {some n: Node | self_loop[n]}
```

## `check`

**check** tells the Analyzer to find a counterexample to a given constraint. You can use it to check that your specification behaves as you expect it to.

Unlike with `run` commands, `check` uses **assertions**:


```alloy
assert no_self_loops {
	no n: Node | self_loop[n]
}

check no_self_loops
```

Asserts may be used in `check` commands but not `run` commands. Assertions may not be called by other predicates or assertions.

You can also call `check` with an ad-hoc constraint:

```alloy
check {no n: Node | self_loop[n]}
```


## Scopes

All alloy models are **bounded**: they are must have a maximum possible size. If not specified, the analyzer will assume that there may be up to three of each top-level signature and any number of relations. This is called the **scope**, and can be changed for each command.

Given the following spec:

```alloy
sig A {}
sig B {}
```

We can write the following scopes:


* `run {} for 5`: Analyzer will look for models with up to five instances of each A and B.
* `run {} for 5 but 2 A`: Analyzer will look for models with up to two instances of A.
* `run {} for 5 but exactly 2 A`: Analyzer will only look for models with _exactly two_ A. The exact scope _may_ be higher than the general scope.
* `run {} for 5 but 2 A, 3 B`: Places scopes on A and B.

If you are placing scopes on all of the signatures, the `for N except` is unnecessary: the last command can be written as `run {} for 2 A, 3 B`.


**TIP:** When using [[Arithmatic Operators]], you can specify `Int` like any other signature:

```alloy
run foo for 3 Int
```

**NOTE:** You cannot place scopes on relations. Instead, use a predicate.

```alloy
sig A {
  rel: A
}

run {#rel = 2}
```


### [A] Scopes on Subtypes

Special scopes _may_ be placed on extensional subtypes. The following is valid:

```alloy
sig Plant {}

sig Tree extends Plant {}
sig Grass extends Plant {}

run {} for 4 Plant, exactly 2 Tree
```

`Grass` does not need to be scoped, as it is considered part of `Plant`. The maximum number of atoms for a subtype is either it or its parent's scope, whichever is lower. The parent scope is shared across all children. In this command, there are a maximum of four `Plant`s, exactly two of which will be `Tree` atoms. Therefore there may be at most two `Grass` atoms.

In contrast, special scopes _may not_ be placed on subset types. The following is invalid:

```alloy
sig Plant {}

sig Seedling in Plant {}

run {} for 4 Plant, exactly 2 Seedling
```

Since `Seedling` is a subset type, it may not have a scope. If you need to scope on a subtype, use a constraint:

```alloy
run {#Seedling = 2} for 4 Plant
```

## [A] Configuring the Analyzer

The analyzer converts the model into a SAT [TODO LINK] expression to solve. Some of the options are configurable. By default you should not need to change any of these- most performance issues are better solved by improving the spec itself. The following all affect the runtime of the analyzer. All of these are under the "Options" toolbar of the IDE:

* **Allow Warnings:** When "no", the analyzer will halt if the model has any warnings. Warnings usually, but not always, correspond to errors in the spec.
* **Maximum Memory:** How much RAM the analyzer is allowed to use when solving.
* **Maximum Stack:** [TODO]
* **Solver:** The SAT solver to use for finding the model. Different solvers may have different performance on different specs. The SAT model and Kodkod model can also be output to a temporay file here. There are additional special options for `MiniSat with Unsat Core`, below.
* **Skolem Depth:** see below
* **Recursion Depth:** see below
* **Record the Kodkod input/output:** when `true`, the Kodkod output for the run can be seen by clicking the _Predicate_ link in the output.

![image](https://user-images.githubusercontent.com/2660212/67243672-b803da80-f41d-11e9-8ad3-96bc670d5a5a.png)


* **Prevent Overflows:** If an [arithmatic] operation would overflow the model, the predicate is treated as false.

### [A] Skolem Depth

TODO figure out who knows this. From [here](http://alloytools.org/quickguide/gui.html):

> Skolem Depth: This controls the maximum depth of alternating universal-vs-existential quantifier that we will permit when generating a skolem function. If a formula exceeds this depth, we will not generate a skolem function for it.

but that doesn't explain it in a way that's useful for most readers

### [A] Recursion Depth

[TODO add this also to the section on functions]

Predicates and functions are normally not recursive- the may not call themselves. The following is an invalid predicate:

```alloy
sig Node {
	edge: set Node
}

fact {no iden & ^edge}

pred binary_tree[n: Node] {
	#n.edge <= 2
	all child: n.edge |
    // recursive call
		binary_tree[child]
}

run {some n: Node | binary_tree[n]}
```

This is invalid because all Alloy models must be bound, and recursive calls can lead to an unbound model. Normally you should restructure your model to not need a recursive call. If you _must_ have a recursive predicate or function, you can set the `recursion depth` to a maximum of 3. 

The recursion depth is treated as a "fact": the analyzer will not look for models with a greater recursion depth, even if it would lead to a valid example or counterexample.

**WARNING:** Increasing the recursion depth will slow down your spec.

### [A] Infer Partial Instances

[TODO figure out who knows this]

### [A] Unsat Core
[TODO Is Minisat packaged on windows?]

 By default Alloy is packaged with [Minisat](http://minisat.se/), which also has an _Unsat Core_. When "MiniSat with Unsat Core" is selected as the solver, the analyzer can isolate which constraints prevent the analyzer from finding a counter/example. See [here](http://alloytools.org/quickguide/unsat.html) for more information.

[TODO we should integrate it into the guide, but this is MVP right now]

**WARNING:** The "Core Granularity" option is not strictly increasing in terms of information: a slower setting might, in some circumstances, lead to the core providing _less_ information. Given the following model:

```alloy
sig Node {
	edge: some Node
}

fact {some Node}

run {no edge}
```

All granularity settings will highlight three formulas _except_  for "expand quantifiers", which will only highlight two. However, all three constraints are required to make the predicate inconsistent.
