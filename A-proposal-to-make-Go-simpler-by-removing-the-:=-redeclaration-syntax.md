_(This is a repost of [this comment](https://github.com/golang/go/issues/377#issuecomment-592849138))_

I just got an idea which acts like an inverse of [@niemeyer's idea](https://github.com/golang/go/issues/377#issuecomment-66049402). (**_edit: It is more like [@nsf's idea](https://github.com/golang/go/issues/377#issuecomment-66049410)_**)

The idea removes redeclaration `:=` syntax (which is the different point to the ideas from @niemeyer and @nsf) and tries to solve both the problems mentioned in the current proposal and [this one](https://github.com/golang/go/issues/30318).

The following code shows the logic of the idea:
```golang
package main

var err error

type T struct {
	i *int
	s []int
}
var t T
var p = new(int)

func foo() {
   var x, err = f()
   ...
   // Here ":err" means the "err" declared above.
   var y, z, :err = g()
   ...
   {
   	// In fact, ":id" means the innermost already declared "id"
   	var w, :err = h()
   	...
   	// "::id" means the package-level declared "id".
   	var u, v, ::err = j()
   	...
   	// This "err" is a new declared one.
   	var m, n, err = k()
   	...
   }
}
```
(**_edit: the `::id` syntax is not essential in this idea._**)

Selectors, dereferences, element indexing, and the above mentioned `:id`/`::id` forms are allowed to show up in a variable declaration as long as there is at least one new declared identifier in the declaration:
```golang
func bar() {
   var *p, t.i, t.s[1], err = 1, p, 2, ::err
   // Yes, the "::id" can be used as sources.
   // ":id" can also but it is a non-sense.
   ...
}
```

The `var` keyword can be omitted in the short statements in all kinds of control flows.
For example,
```golang
if a, b = c, d; a {
}
//<=>
if var a, b = c, d; a {
}
```
(**_edit: Or maybe it is not a bad idea to keep the short declarations ONLY in the short statements in all kinds of control flows._**)

The idea should be Go 1 compatible.
