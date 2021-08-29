Reasons:
1. the `syscall` package is OS specific.
1. the standard packages assume the addresses of `int32` and `uint32` values are always at least 4-byte aligned in memory. The official standard compiler (gc) and gccgo really make the guarantee, but third-party compilers might not.
1. many functions in standard packages assume that the result of `aString[a:b]` shares underlying bytes with `aString`, but no official Go documentation admits this, though this is almost an established fact.
1. [the memory ordering guarantees made by atomic operations are not specified in Go](https://github.com/go101/go101/wiki/About-memory-ordering-guarantees-made-by-atomic-operations-in-Go). The standard packages rely on the current official Go runtime implementation for the memory ordering guarantees made in atomic operations.
1. `reflect.SliceHeader` and `reflect.StringHeader` depend heavily on the implementation adopted in gc.
1. The standard packages use many compiler directives which only service for the gc compiler.
1. The standard packages call the `println` function in many places. This function is not guaranteed to exist in the future.
1. (More? Welcome anyone improve this list.)