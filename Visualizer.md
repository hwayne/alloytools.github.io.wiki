Given the following model

```alloy
abstract sig Object {}

sig File extends Object {}

sig Dir extends Object {contents: set Object}
one sig Root extends Dir { }


fact {
  Object in Root.*contents
}

assert RootTop {
  no o: Object | Root in o.contents
}
check RootTop // This assertion should produce a counterexample
```

One counterexample to `RootTop` is a root directory that contains itself. In the Visualizer, this looks like

![image](https://user-images.githubusercontent.com/2660212/67894971-9f837680-fb27-11e9-8eff-c31e2acacc3c.png)

This page will cover all functionality of the visualizer.

## Tip: Named values [MOVE THIS TO VISUALIZER SECTION??]
  The model visualizer names atoms like `Atom$0`, `Atom$1`, etc. This can sometimes be hard to follow in the visualizer. To give things qualified names, instead write:
  
  ```
  abstract sig Base {
   -- relations here
  }
  
  lone A, B, C, D extends Base {}
  
  run {} for 2 Base
  ```
  
  This will guarantee the values have better names.

## Menu Bar Functions


### File

* **Open/Export To**: Visualizations can either be exported to a graphviz diagram or to XML. Saved XML can be reloaded into the visualizer with the open option without needing to first reevaluate the spec.

### Instance

* **Show Next Solution/Next:** Returns another solution that satisfies the model (or is a valid counterexample). The evaluator can only move forward in solutions, not backwards. If you would like to see a previous solution, you will need to rerun the model.

### Output options

The standard view is the **visualizer**. The other three options are

* Text

```alloy
seq/Int={0, 1, 2, 3}
String={}
none={}
this/Object={Dir$0, File$0, Root$0}
this/Dir={Dir$0, Root$0}
this/Dir<:contents={Dir$0->Dir$0, Dir$0->File$0, Dir$0->Root$0, Root$0->Dir$0}
this/Root={Root$0}
this/File={File$0}
skolem $RootTop_o={Dir$0}
```

* Tree

    pic

* Table

    pic

**WARNING:** the table view shows the atoms in a human readable form, for example, writing `Root⁰` instead of `Root$0`. In the [[evaluator]], however, you need to write `Root$0`.

### Themes

See [[Themes]].
  
## Themes

A **Theme** lets you custopmize the presentation of the model for understanding or sharing it. You can see the possible changes by going to the "theme" command.

The following options are avialable:

**NOTE:** All options will not be changed until you click the "Apply" button
### General Graph Settings

Node Color Palette:
Edge Color Palette:
Font Size:

Hide Private sigs/relations:
Hide meta sigs/relations:



## Evaluator

The evaluator can be used to run arbitrary commands against the existing model. It cannot create new signatures, only investigate the current signatures and relations you currently have. You cannot define a new functions or predicates in the evaluator, only evaluate [[expressions]].

Insert image here

Note: while the evaluator can evaluate most expressions, it does not have the full capacity of the alloy analyzer. For example, polymorphic domain restriction will not work. Additionally, integer overflow will wrap instead of raise an error.

## Projection

Projections let you break on a complex model into multiple sub views. Instead of showing relations from the projected signature, each of you will correspond to one adamant that signature and shall predicates as the relation. This is easier to explain with an example:

Example goes here

In this case we're projecting over directory. The dearth signature no longer appears. The `contents ` relation is now represented by a text label on file.
