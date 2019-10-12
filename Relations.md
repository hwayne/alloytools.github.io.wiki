_note:_ This is documentation, not tutorial.

  Intro
    `A -> B` is the relationship that maps A to B. 
  Dot operator
  [A] []
  Operators
    ~
    ->
    ^
    *
  [A] Special Relationships
    none
      `none` is just the empty set. Saying `no Set` is the same as saying `Set = none`.
    univ
      `univ` is the set of _all_ elements in the model. It can be used like any other set in a dot operation. So given a relationship `rel`, `rel.univ` is the [domain] of `rel`, and `univ.rel` is the [range] of `rel`. EXAMPLE TK
      [tip]: `univ -> univ` is the set of all possible relations in your model.
    iden
      `iden` is the relationship mapping every element to itself. If we have an element `A` in our model, then `A -> A in iden`. 
      An example of iden's usefulness: if we want to say that `rel` doesn't have any cycles, we can say `no iden & ^rel`.
  [A] Advanced Operators
    <:
    :>
    ++
      Overwrite
      (A -> B + A -> C) ++ (A -> A) = (A -> A)
      (A -> B + A -> C) ++ (A -> A + A -> C) = (A -> A + A -> C)
      (A -> B + A -> C) ++ (C -> A) = (A -> B + A -> C + C -> A)
      (A -> B + B -> C) ++ (A -> A) = (A -> A + B -> C)
