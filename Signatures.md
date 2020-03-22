[This is way too tutorially to fit in with the rest of the stuff]

layout | page
-------|-------
title  | `signatures`
description | Signatures


A **signature** expresses a new type in your spec. It can be anything you want. Here are some example signatures:

* Time
* State
* File
* Person
* Msg
* Joke
* Pair

Each model will have some number of each signature, called **atoms**. Take the following spec:

```alloy
sig A {}
```

The following would be a valid model:

![image of a set of atoms](https://user-images.githubusercontent.com/2660212/66501659-65273c00-ea89-11e9-9a0a-0b7f516b0085.png)

Here we have two atoms `A$1` and `A$0`. Both count as instances of the `A` signature. See [[visualizer]] for more on how to read the visualizations.

Usually we care about the relationships between the parts of our systems. We don't just care that there are people and accounts, we care which people have which accounts. We do this by adding **relations** inside of the signature body.

```alloy
sig Person {}
sig Car {}

sig Registration {
  owner: Person,
  car: Car
}
```

This defines a new `Registration` type, where each Registration has an `owner`, which is a Person, and a `car`, which is a Car. The comma is required.

<!--
Generating spec:

run {
one Car

# Person = 2
Registration.owner = Person
}

-->

![image](https://user-images.githubusercontent.com/2660212/66501951-fe565280-ea89-11e9-867c-f77b4dc4e27a.png)

**TIP**: Extra commas are ignored. So you can write `Registration` instead like this:

```alloy
sig Registration {
  , owner: Person
  , car: Car
}
```

## Relations

The body of a signature is a list of **relations**, which show how the signatures are connected to each other.

Relations are separated by a comma. The list can also start and end with a comma. Standard convention is to prefix every relation with a comma.

Relations _can_ refer to the same signature. This is valid:

```alloy
sig Node {
  , edge: set Node
}
```

![image](https://user-images.githubusercontent.com/2660212/66502894-c819d280-ea8b-11e9-8598-97baaddda1c5.png)

Alloy can generate models where a relation points to the same atom. For this reason we often want to add contraints to our model, such as [[facts]] or [predicates]].

### Multiplicity

Each relation has a **multiplicity**, which represents how many atoms it can include. If you do not include a multiplicity, it's assumed to be `one`.

#### one

The default. `r: one A` states that there is _exactly one_ A in the set. [look at how DJ defines it]

```alloy
sig Key {}

sig Lock {
  , key: one Key
}
```

This says that every lock has exactly one Key. This does _not_ guarantee a 1-1 correspondence! Two locks can share the same key. 

![image](https://user-images.githubusercontent.com/2660212/66503056-1929c680-ea8c-11e9-897d-c9feaa49c120.png)

If no multiplicity is listed, Alloy assumes to be `one`. So the above relation can also be written as `key: Key`.

#### lone

`r: lone A` states that _either_ there is one A in the set, _or_ that the set is empty. You can also think of it as "optional".

```alloy
sig Directory {
  , parent: lone Directory
}
```

This says that every directory either has one parent, _or_ it does not have a parent (it's a root directory). 

![image](https://user-images.githubusercontent.com/2660212/66503196-63ab4300-ea8c-11e9-916c-15684c25f358.png)

#### set

`r: set A` states that there can be any number of A in the relation.

```alloy
sig User {}
sig Region {
  servers: set User
}
```

<!--
let many[Sig] {	some Sig not one Sig }

run {
many[User]
many[Region]
Region.servers = User
one servers.User
-->

![image](https://user-images.githubusercontent.com/2660212/66503559-298e7100-ea8d-11e9-8efa-e486006ac151.png)

#### some

`r: some A` states that there is _at least one_  A in the relation.

TODO EXAMPLE

#### [A] seq

TODO

#### NOTE

each relation in the body of a signature actually represents a [[relation]] type. If we have

sig A {r: B}

Then `r` is set of relations in `A -> B`. See [[sets-and-relations]] for more information.

Different signatures _may_ have relationships with the same name as long as the relationship is not [[ambiguous|child-relations]].

### [A] disjunct relations


### [A] Multirelations
..requires: relations, logic

[[TODO replace all instances of higher-arity relation as "multirelations"]]
Signatures can have [[multirelations]] as relations:

```alloy
sig Door {}
sig Card {}

sig Person {
  access: Card -> Door
}
```

In this case `access` is a ternary relationship, where each element of `access` is a relation of form `Person -> Card -> Door`.

Multirelations have a special kind of multiplicity:

```alloy
r: A m -> n B
```

This says that each member of `A` is mapped to `n` elements of B, and `m` elements of `A` map to each element of B. If not specified, the multiplicities are assumed to be `set`.

As an aide, use the following table:

 m | n | Meaning
---|---|---------
set | set | No restrictions
set | some | Each A used at least once
set | one | Each A is mapped to exactly one B (total function)
set | lone | Each A is mapped to at most one B  (partial function)
some | set | Each B mapped to at least once
some | some | Every A mapped from and every B mapped to
some | one | Each A used exactly once, each B used at least once
some | lone | Each A used at most once, each B used at least once
one | set | Each B used exactly once, no other restrictions (one A can map to two B atoms)
one | some | Each B used exactly once, each A used at least once
one | one | Only satisfiable if #A = #B, bijection
one | lone | At most #A arrows, exactly #B arrows, each A used at most once
lone | set | Each B used at most once
lone | some | Each A used at least once and each B used at most once [explain more]
lone | one | Each A used exactly once, each B used at most once
lone | lone | Each A used at most once, each B used at most once

Not all multiplicities will have valid models. For example,

```

sig A {}
sig B {}
one sig C {
  r: A one -> one B
}

run {} for exactly 3 A, exactly 2 B
```

Since `r` must be 1-1, and there's different numbers of A and B sigs, nothing satisfies this model.

## [A] Signature Multiplicity

In addition to having multiplicity relationships, we can put multiplicities on the signatures themselves.

```alloy
one sig Foo {}
some sig Bar {}
//etc
```

By default, signatures have multiplicity `set`, and there may be zero or more in the model. By making the signature `one`, every model will have exactly one atom of that signature. By writing `some`, there will be at least one. By writing `lone`, there will be zero or one.

## Subtypes

..requires:: signatures

We can make some signatures subtypes of other signatures.

### in

Writing `sig Child in Parent` creates an _inclusive_ subtype: any Parent atoms may or may not also be a Child. This is also called a "subset subtype". [I think this is supposed to be intentionally weird.]

```alloy
sig Person {}

sig Director in Person {}
sig Actor in Person {}
```

In this case, any Person can also be a Director, an Actor, both, or neither. [I really don't like this example. TODO change it to something better]


#### [A] +

A single inclusive subtype can be defined for many parent signatures. We can do this by using the set union operator on the parent signatures.



```
TK make this better

sig A, B {}

sig C in A + B {}
```



### extends

Writing `sig Child extends Parent` creates a subtype, as with `in`. Unlike `in`, though, any Parent atom can only match up to _one_ extension. 



```alloy
sig Machine {}

sig Server extends Machine {}
sig Client extends Machine {}
```

In this case, any Machine can also be a Server, a Client, or neither, but not both.

[img]

Something can belong to both `extend` and  `in` subtype.

```alloy
sig Machine {}
sig Broken in Machine {}

sig Server extends Machine {}
sig Client extends Machine {}
```

A machine can be both a Server and Broken, or a Client and Broken, or none of these things.

#### abstract

If you make a signature `abstract`, then all instances of the signature will be extensions, and there will be no signatures that are still the base.

```alloy
sig Machine {}
sig Broken in Machine {}

sig Server extends Machine {}
sig Client extends Machine {}
```

Here any machine **must** be either a Server or a Client. They still may or may not be Broken.

**WARNING:** If there is nothing extending an abstract signature, the abstract is ignored.

**TIP:** You can place multiple signatures on the same line.

```alloy
sig Server, Client extends Machine {}
```


### Subtypes and Relationships

All subtypes are also their parent type. So if we have

```alloy
sig B {}
sig C in B {}

sig A {
 , b: B
 , c: C
}

```

Then `b` can map `A -> C`, but `c` **cannot** map `A -> B`.

### Child Relations

Children automatically inherit all of their Parent properties, _and also_ can define their own properties. We can have:

```alloy
// better example? TK
sig A {
  , a: A
}

sig B in A {
  , c: C
}
```

Then all `A` atoms will have the `a` property, while all `B` atoms will have both an `a` property and a `c` property.

**NOTE:** This also applies to [[implicit facts]]. If A has an implicit fact, it automatically applies to B.

It is not possible redefine a relationship, only to add additional ones. 

<!-- find some way to use these:
sig A {

}

sig B extends A {
  , a: B
}

sig C extends A {
  , a: B
}

...

sig B in A {
  , a: B
}

sig C in A {
  , a: B
}



-->

## Enums

Enums are a special signature.

```alloy
enum Time {Morning, Noon, Night}
```

The enum will always have the defined atoms in it. Additionally, the atom will have an [[ordering]]. In this case, Morning will be the first element, Noon the second, and Night will be the third. You can use enums in facts and predicates, but you cannot add additional properties to them.

### TIP: Complex Enums

If you want to use an enumeration with properties, you can emulate this by using it `one` and signature extensions. TODO.

```alloy
abstract sig Time {}

one sig Morning, Noon, Night extends Time {
	time: Time
}
```

You can also use this to make enumerations without a fixed number of elements, by using `one` instead.
TODO integer relations

