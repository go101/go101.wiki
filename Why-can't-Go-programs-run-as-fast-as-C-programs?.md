The reasons why a Go program will be always slower than a well-written corresponding C program:
1. For safety, Go runtime needs checking bounds in array/slice index expressions and subslice expressions, whereas most of the bounds are safe so it is a waste to check them. [Bounds check elimination](https://go101.org/article/bounds-check-elimination.html) can avoid some unnecessary bound checks, but not all.
1. For safety, sometimes, Go runtime needs allocating memory to [make duplication](https://github.com/golang/go/issues/18822), whereas [the duplication is unnecessary](https://github.com/golang/go/issues/2205).
1. For safety (and the complexity of [escape analysis implementation](https://github.com/golang/go/blob/master/src/cmd/compile/internal/gc/esc.go)), some values are actually safe to be allocated on stacks are allocated on heap.
1. To avoid unspecified behaviors, Go runtime need to [initialize some just allocated memory](https://github.com/go101/go101/wiki/Go-is-not-C%2C-so-there-is-not-an-extreme-fast-way-to-merge-slices), whereas sometimes [the initialization is unnecessary](https://github.com/golang/go/issues/31592).
1. Go runtime needs running the garbage collector from time to time.
1. Go runtime needs doing many schedule jobs.
1. Most types don't support ordering comparisons. which causes the difficulties to remove duplicated values of such types. An alternative sorting way or a map must be utilized.
1. Some std package designs make that there are no ways to do some jobs in the most effective way.
   * https://github.com/golang/go/issues/26262
   * https://github.com/golang/go/issues/50167
1. Lacking of macro/template, so function argument expressions will always be evaluated, [even if the evaluation results are not used in the end](https://github.com/golang/go/issues/37739).
1. ... (more? Welcome to improve this list.)

But, Go programs are fast enough for most use cases. And, the safety and convenience benefits provided by Go are big advantages over C.
