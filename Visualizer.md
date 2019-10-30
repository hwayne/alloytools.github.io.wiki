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

## Menu Bar Functions

### File

### Output options

The standard view is the **visualizer**. The other three options are

* Text

    pic

* Tree

    pic

* Table

    pic

**WARNING:** the table view shows the atoms in a human readable form, for example, writing `Root⁰` instead of `Root$0`. In the [[evaluator]], however, you need to write `Root$0`.

### Themes

See [[Themes]].
  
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

###