_note:_ This is documentation, not tutorial.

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

The dot (.) operator is the most common relationship operator, and has several different uses. The dot operator is left-associative: `a.b.c` is parsed as `(a.b).c`, not `a.(b.c)` [TODO CONFIRM]

### `Set.rel`

Return every element that elements in `Set` map to, via `rel`. [probably should mention somewhere that a single element is just the set of itself]

```
U1.belongs_to = G1
(U1 + U2).belongs_to = {G1, G2}
```

**TIP:** In this case, `User` is the set of all users and `Group` is the set of all groups. If we want to see every group mapped to by `belongs_to`, we could write `User.belongs_to`.

### `rel.Set`

Writing `rel.Set` is equivalent to writing `Set.~rel`.

```
belongs_to.G1 = {U1, U2}
G1.~belongs_to = {U1, U2}
```

### `rel1.rel2`

We can use the dot operator with two relations. It returns the inner product of the two relations [explain this better]. For example, given

```alloy
rel1 = {A -> B,         B -> A}
rel2 = {B -> C, 
        B -> D,         A -> E}

rel1.rel2 = {
        A -> C, 
        A -> D,         B -> E}
```

In our case with Users and Groups, `belongs_to.~belongs_to` maps every User to every other user that shares a group.

## [A] []

`rel[elem]` is equivalent to writing `elem.(rel)`. It has a lower precedence than the `.` operator, which makes it useful for [[higher-arity relations]]. If we have

```
sig Train {
   route: Route -> Phase
}
```
We could get the phase for route `R` with `T.route[R]`. It is also useful when joining multiple relationships, as we can write `a.b[c]` instead of `c.(a.b)`.

[TODO make this example less domain-knowledgy]

## Additional Operators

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

###  `<:` and `:>`

`<:` is _domain restriction_. `Set <: rel` is all of the elements in `rel` that **start** with an element in `Set`. `:>` is the _range restriction_, and works similarly: `rel :> Set` is all the elements of `rel` that **end** with an element in Set.

[TODO an example of why we care about this]

### `++`

`rel1 ++ rel2` is the union of the two relations, with one exception: any shared relationships are _overwritten_. [TODO I have no idea how to describe this.]

Formally speaking, we have

```alloy
rel1 ++ rel2 = rel1 - (univ <: rel2) + rel2
```
Some examples of `++`:
```alloy
(A -> B + A -> C) ++ (A -> A) = (A -> A)
(A -> B + A -> C) ++ (A -> A + A -> C) = (A -> A + A -> C)
(A -> B + A -> C) ++ (C -> A) = (A -> B + A -> C + C -> A)
(A -> B + B -> C) ++ (A -> A) = (A -> A + B -> C)
```

It's mostly useful for modelling [[Time]].

### [A] Sets
    none
      `none` is just the empty set. Saying `no Set` is the same as saying `Set = none`.
    univ
      `univ` is the set of _all_ elements in the model. It can be used like any other set in a dot operation. So given a relationship `rel`, `rel.univ` is the [domain] of `rel`, and `univ.rel` is the [range] of `rel`. EXAMPLE TK
      [tip] `univ -> univ` is the set of all possible relations in your model.
    iden
      `iden` is the relationship mapping every element to itself. If we have an element `A` in our model, then `A -> A in iden`. 
      An example of iden's usefulness: if we want to say that `rel` doesn't have any cycles, we can say `no iden & ^rel`.
