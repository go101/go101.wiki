(Unfinished)

Some contents listed here are criticisms, instead, they are just known problems which have not been solved.
And please note that, some of the criticisms are just corner cases, ...
It would be pity if you think Go is not a good language after you read this article.


Mention that there are many other criticisms of Go, most of them are not reasonable.

* inconsistent function name styles in std packages. `flag.NArg`, `NumXXX`, ..., and `testing.T`, `metadata.MD`, `context.Context`: https://github.com/golang/go/issues/42877#issuecomment-737443216. `reflect`: https://github.com/golang/go/issues/41563#issue-706724309, `.Foo() bool` generally, but sometimes `.IsFoo() bool`.
  * `bytes.(*Buffer).Len` and more: https://twitter.com/cuonglm_/status/1367698805584322564
* not support immutable exported values, use variables as finals, and don't think it is a problem.
* redeclaration causes confusions. (It looks it is awared of at the starting: [compiler do vet thing](https://github.com/golang/go/issues/54019)) 
* some rules are too complicated to be explained clearly. Embedding rules. Selector rules.
* inconsistent design details.
* nil for many kinds of types.
* some weirdness. Type switch, type assertion. make and new.
* Goexit is generall function, but it behaves as builtin one.
* panic/recover/Goexit mechanism is still not well defined.
* what are byte slices are still not defined clearly.
* still has some unsolved alias problems
* CoC problem
* atomic memory order not defined, makes difficulties for custom high performant libs
* go is not c, often hard to make an extreme implementation
* reject ideas just for some complexities are added to code parser instead of from the view of user experience. 
   * in the try/check proposal
   * in the contract proposal
   * https://changelog.com/gotime/98 `using angle brackets, but we couldn’t figure out how to make that work in Go… Because Go has the ability that you can parse the syntax without knowing the types of the names ...` 
   * https://github.com/golang/go/issues/36177#issuecomment-567679298

  And it looks Go author tries to avoid add more keywords.
* sometimes, no ways to get the most efficient way to do something
* pure runtime tuning. Not much control for runtime parameters, GOGC, stack size, ... (separated as a new article: Go runtime needs more customization)
  * runtime is ok for 99% programs, but not for some cases. 2-minute force gc. Unified max and initial stack sizes.
    * Lack of customization.
      * GC policy. Two-minutes force GC.
      * initial stack size and max stack size.
    * do we need some custom hooks callbacks to do some custom adjustments? Such callbacks can only be set in main packages.
  * "out of memory" handling: https://github.com/golang/go/issues/14162 https://github.com/golang/go/issues/16843 https://github.com/golang/go/issues/29696
* make system hang or almost not interactive when consumed memory reaches the limit
* depending on compiler optimizations to fix some inefficiency caused by weak syntax. (string, []byte, ...)
* lame features, not polished, cgo, gomobile, wasm, ...
* String() method produce garbage fast
* generics still has many problems
* multiple value assignments many problems. evaluation order
* package level variables, immutable, initialization order
* ...

it looks Go core team is only willing to make some small changes to Go to get some big features.
Maybe it is inevitable that Go 2 needs a big change.
However, big change doesn't mean Go will become complicated.
On the contrary, small adjustments for big features mihgt hurt the simplicity and readibility, and more importantly user experience, of Go.