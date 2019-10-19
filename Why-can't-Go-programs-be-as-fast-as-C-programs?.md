The reasons why a Go program will be always slower than a well-written corresponding C program:
1. For safety, Go runtime needs checking bounds in array/slice index expressions and subslice expressions, whereas most of the bound checks are unnecessary. [Bounds check elimination](https://go101.org/article/bounds-check-elimination.html) can avoid some unnecessary bound checks, but not all.
2. For safety, sometimes, Go runtime needs allocating memory to [make duplication](https://github.com/golang/go/issues/18822), whereas [the duplication is unnecessary](https://github.com/golang/go/issues/2205).
3. To avoid unspecified behaviors, Go runtime needs initializing some just allocated memory, whereas sometimes [the initialization is unnecessary](https://github.com/golang/go/issues/31592).
4. Go runtime needs running the garbage collector from time to time.
5. ... (more? Welcome to improve this list.)

But, Go programs are fast enough for most use cases. And, the safety and convenience benefits provided by Go are big advantages over C.
