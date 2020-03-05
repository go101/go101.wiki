_(This is a modified version of [this comment](https://github.com/golang/go/issues/377#issuecomment-592849138))_

I just got an idea which acts like an inverse of [@niemeyer's idea](https://github.com/golang/go/issues/377#issuecomment-66049402). (**_edit: It is more like [@nsf's idea](https://github.com/golang/go/issues/377#issuecomment-66049410)_**)

The idea (almost) removes redeclaration `:=` syntax in standalone variable declarations (which is the different point to the ideas from @niemeyer and @nsf) and tries to solve both the problems mentioned in the current proposal and [this one](https://github.com/golang/go/issues/30318).

The following code shows the logic of the idea:
```golang
package bar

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
   	// This "err" is a new declared one.
   	var m, n, err = k()
   	...
   }
}
```

Selectors, dereferences, element indexing, and the above mentioned `:id` forms are allowed to show up in a variable declaration as long as there is at least one pure identifier in the declaration. **The pure identifiers represent new declared variables. The new variables are initialized, others are re-assigned with new values.**
```golang
type T struct {
	i *int
	s []int
}
var t T
var p = new(int)

func bar() {
   var *p, t.i, t.s[1], err = 1, p, 2, errors.New("bar")
   ...
}
```

The `:=` redeclaration syntax should be kept ONLY in the simple statements in control flows, just for aesthetics reason. In other words, `... := ...` is totally a shorthand of `var ... = ...` in the simple statements in control flows.
```golang
if a, b := c, d; a {
}
//<=>
if var a, b = c, d; a { // some ugly
}
// However, personally, I also think the ugly version is acceptable.
```

The idea should be Go 1 compatible. (What I mean here is the above proposed new syntax may coexist with the current standard and short variable declarations. And it is easy to let `go fix` translate short variable declarations into the above proposed new syntax. The short declarations in the simple statements in control flows don't need to be translated.)

The benefits of this proposal idea:
* every pure identifier in variable declarations are new declared, which avoid many confusions.
* more convenient.
* more stick to the "one solution to do something" principle in Go.

[Any opinions and criticisms are welcome](https://groups.google.com/forum/#!topic/golang-nuts/rwxS0syJiZ0).
