_note:_ This is documentation, not tutorial.

# Sets

A set is a collection of unique, unordered elements. All Alloy expressions use sets of atoms and [[relations]]. All elements of a set must have the same arity, but can otherwise freely mix types of elements.

Adding a signature automatically defines the set of all atoms in that signature. Given

```alloy
sig Teacher {}
sig Student {
  teacher: Teacher
}
```

Then the spec recognizes `Student` as the set of all atoms of type `Student`, and likewise with the `Teacher` signature and the `teacher` relationship.

Everything in Alloy is a set. If `S1` is a `Student` atom, then `S1` is the set containing just `S1` as an element.

There are also two special sets:

* `none` is just the empty set. Saying `no Set` is the same as saying `Set = none`. See [[expressions]].
* `univ` is the set of all atoms in the model. In this example, `univ = Student + Teacher`.

**NOTE:** By default, the analyzer also generates a set of integers for each model, which will appear in `univ`. This can almost always be ignored in specifications (but see `#` below).

## Set Operators

Set operators can be used to construct new sets from existing ones, for use in expressions and predicates.

* `S1 + S2` is the set of all elements in either `S1` or `S2` (set union).
* `S1 - S2` is the set of all elements in `S1` but not `S2` (set difference).
* `S1 & S2` is the set of all elements in both `S1` and `S2` (set intersection).

``` alloy
S1 = {A, B}
S2 = {B, C}

S1 + S2 = {A, B, C}
S1 - S2 = {A}
S1 & S2 = {B}
```

### [A] Set Comprehensions

Set comprehensions are written as 

```alloy
{x: Set1, y: Set2, ... | F}
```

Set comprehensions can be used anywhere a set or set expression is valid.

## [A] Integers

Alloy has limited support for integers. To enforce bounded models, the numberical range is finite. By default, Alloy uses models with 4-bit signed integers: all integers between `-8` and `7`. If an arithmatic operation would cause this to overflow, then the predicate is automatically declared false. See TODO for more information. In the [[evaluator]], however, it will wrap the overflowed number. 

**TIP:** The numerical range can be changed by placing a [[scope]] on `Int`. The number of the scope is the number of bits in the signed integers. For example, if the scope is `5 Int`, the model will have all integers between `-16` and `15`.

All arithmatic operators are over the given model's numeric range. To avoid conflict with set and relation operators, the arithmetic operators are written as [[functions]]:

```alloy
add[1, 2]
sub[1, 2]
mul[1, 2]
div[3, 2] -- integer divison, drop remainder
rem[1, 2] -- remainder
```

You can use receiver syntax for this, and write `add[1, 2]` as `1.add[2]`. There are also the following comparison predicates:

```alloy
1 =< 2
1 < 2
1 > 2
1 >= 2
1 != 2
1 = 2
```

As there are no corresponding symbols for elements to overload, these operators are written as infixes.

**WARNING:** Sets of integers have non-intuitive properties and should be used with care.

### `#`

`#S` is the number of elements in `S`.

### [A, A] Sets of numbers

For set operations, a set of numbers are treated as a set. For arithmetic operations, however, a set of numbers is first summed before applying the operator. This is equivalent to using the `sum[]` function



```
(1 + 2) >= 3 -- true
(1 + 2) <= 3 -- true 
(1 + 2) = 3  -- false
(1 + 2).plus[0] = 3 -- true
(1 + 1).plus[0] = 2 -- false
```



# Relations

Given the following spec


```
sig Group {}
sig User {
  belongs_to: set Group
}
```

`belongs_to` describes a **relation** between `User` and `Group`. Each individual relation consists of a pair of atoms, the first being `User`, the second being `Group`. We write an individual relation with `->`. One possible model might have

```
belongs_to = {
  U1 -> G1 + 
  U2 -> G1 +
  U2 -> G2 
}
```

Relations do _not_ need to be 1-1: here two users map to `G1` and one user maps to both `G1` and `G2`.

<!--
abstract sig Group {}
abstract sig User {
    belongs_to: set Group
}

one sig U1, U2 extends User {}
one sig G1, G2 extends Group {}

fact {
  belongs_to = {
  U1 -> G1 + 
  U2 -> G1 +
  U2 -> G2 
}
}

-->

![image](https://user-images.githubusercontent.com/2660212/66722345-d6d8f000-edd1-11e9-8d0c-5757edcf19eb.png)

Relations in Alloy are first class objects, and can be manipulated and used in expressions. [This assumes you already know the set operations]. For example, we can reverse a relation by adding `~` before it:


```
~belongs_to = {
  G1 -> U1 + 
  G1 -> U2 +
  G2 -> U2 
}
```

## The . Operator

The dot (.) operator is the most common relationship operator, and has several different uses. The dot operator is left-binding: `a.b.c` is parsed as `(a.b).c`, not `a.(b.c)`.

### `Set.rel`

Return every element that elements in `Set` map to, via `rel`. [TODO probably should mention somewhere that a single element is just the set of itself]

```
U1.belongs_to = G1
(U1 + U2).belongs_to = {G1, G2}
```

**Tip:** In this case, we can find all groups in the relation with `User.belongs_to`. However, some relations may mix different types of atoms. In that case `univ.rel` is the domain of `rel`, and `rel.univ` is the range of `rel`.

### `rel.Set`

Writing `rel.Set` is equivalent to writing `Set.~rel`.

```
belongs_to.G1 = {U1, U2}
G1.~belongs_to = {U1, U2}
```

### `rel1.rel2`

We can use the dot operator with two relations. It returns the inner product of the two relations [TODO explain this better]. For example, given

```alloy
rel1 = {A -> B,         B -> A}
rel2 = {B -> C, 
        B -> D,         A -> E}

rel1.rel2 = {
        A -> C, 
        A -> D,         B -> E}
```

In our case with Users and Groups, `belongs_to.~belongs_to` maps every User to every other user that shares a group.

### [A] []

`rel[elem]` is equivalent to writing `elem.(rel)`. It has a lower precedence than the `.` operator, which makes it useful for [[higher-arity relations]]. If we have

```
sig Train {
   route: Route -> Phase
}
```
We could get the phase for route `R` with `T.route[R]`. It is also useful when joining multiple relationships, as we can write `a.b[c]` instead of `c.(a.b)`.

[TODO make this example less domain-knowledgy]

## iden

`iden` is the relationship mapping every element to itself. If we have an element `A` in our model, then `A -> A in iden`. 

An example of iden's usefulness: if we want to say that `rel` doesn't have any cycles, we can say `no iden & ^rel`.

## Additional Operators

**NOTE:** [note sure where to put this] you cannot use `~`, `^`, or `*` with higher-arity relations.

### `~rel`

As mentioned, `~rel` is the reverse of `rel`.

### `->` used as an operator

[Maybe put this in with the set operators instead of the relation operators]

Given two sets, `Set1 -> Set2` is the _Cartesian product_ of the two: the set of all relations that map any element of `Set1` to any element of `Set2`.

```
Set1 = {A, B}
Set2 = {X, Y, Z}

Set1 -> Set2 = { 
  A -> X, A -> Y, A -> Z,
  B -> X, B -> Y, B -> Z
}
```

As with other operators, keep in mind that a standalone atom is the set containing that atom. So we can write `A -> (X + Y)` to get `{A -> X, A -> Y}`.

**TIP:** `univ -> univ` is the set of all possible relations in your model.

### `^` and `*`

These are the _transitive closure_ relationships. Take the following example:

```alloy
sig Node {
  edge: set Node
}
```

`N.edge` is the set of all nodes that `N` connects to. `N.edge.edge` is the set of all nodes that an edge of `N` connects to. `N.edge.edge.edge` is the set of all nodes that are an edge of an edge of N, ad infinitum. If we want every node that connected to `N`, this is called the transitive closure and is written as `N.^edge`.

`^` does _not_ include the original atom unless it's transitively reachable! In the above example, `N in N.^edge` iff the graph has a cycle containing `N`. If we want to also include `N`, use `N.*edge` instead.

`^` operates on the relationship, so `^edge` is also itself a relationship and can be manipulated like any other. We can write both `~^edge` and `~^edge`. It also works on arbitrary relationships. `U1.^(belongs_to.~belongs_to)` is the set of people that share a group with `U1`, or share a group with people who share a group with `U1`, ad infinitum.

**WARNING:** by itself `*edge` will include `iden`! `*edge = ^edge + iden`. For best results only use `*` immediately before joining the closure with another set.

## [A] Advanced Operators



### `<:` and `:>`

`<:` is _domain restriction_. `Set <: rel` is all of the elements in `rel` that **start** with an element in `Set`. `:>` is the _range restriction_, and works similarly: `rel :> Set` is all the elements of `rel` that **end** with an element in Set.

This is mostly useful for directly manipulating relations. For example, given a set S, we can map every element to itself by doing `S <: iden`.

### `++`

`rel1 ++ rel2` is the union of the two relations, with one exception: any shared relationships are _overwritten_. Think of it like merging two dictionaries.

Formally speaking, we have

```alloy
rel1 ++ rel2 = rel1 - (univ.rel2 <: rel2) + rel2
```
Some examples of `++`:
```alloy
(A -> B + A -> C) ++ (A -> A) = (A -> A)
(A -> B + A -> C) ++ (A -> A + A -> C) = (A -> A + A -> C)
(A -> B + A -> C) ++ (C -> A) = (A -> B + A -> C + C -> A)
(A -> B + B -> C) ++ (A -> A) = (A -> A + B -> C)
```

It's mostly useful for modelling [[Time]].

### [A] Set Comprehensions

Set comprehensions are written as 

```alloy
{x: Set1, y: Set2, ... | F}
```

Set comprehensions can be used anywhere a set or set expression is valid.

