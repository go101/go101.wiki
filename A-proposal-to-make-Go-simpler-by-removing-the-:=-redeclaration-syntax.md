_(This is a repost of [this comment](https://github.com/golang/go/issues/377#issuecomment-592849138))_

I just got an idea which acts like an inverse of [@niemeyer's idea](https://github.com/golang/go/issues/377#issuecomment-66049402). (**_edit: It is more like [@nsf's idea](https://github.com/golang/go/issues/377#issuecomment-66049410)_**)

The idea (almost) removes redeclaration `:=` syntax in standalone variable declarations (which is the different point to the ideas from @niemeyer and @nsf) and tries to solve both the problems mentioned in the current proposal and [this one](https://github.com/golang/go/issues/30318).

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
(**_edit: the `::id` syntax is not an essential element in this proposal idea._**)

Selectors, dereferences, element indexing, and the above mentioned `:id`/`::id` forms are allowed to show up in a variable declaration as long as there is at least one pure identifier in the declaration. **The pure identifiers represent new declared variables. The new variables are initialized, other are re-assigned with new values.**.
```golang
func bar() {
   var *p, t.i, t.s[1], err = 1, p, 2, ::err
   // Yes, the "::id" can be used as sources.
   // ":id" can also but it is a non-sense.
   ...
}
```

The `:=` redeclaration syntax should be kept, but ONLY in the first short statements in control flows, just for aesthetics reason. In other words `var ... = ...` is totally a shorthand of `... := ...` in the first short statements in control flows.
```golang
if a, b := c, d; a {
}
//<=>
if var a, b = c, d; a { // some ugly
}
```
However, personally, I also think the ugly version is acceptable.

The idea should be Go 1 compatible.

The benefits of this proposal idea:
* every pure identifier in variable declarations are new declared, which avoid many confusions.
* more convenient.
* more stick to the "one solution to do something" principle in Go.
