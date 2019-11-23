Reasons:
1. the `syscall` package is OS specific.
1. the standard packages assume the addresses of `int32` and `uint32` values are always at least 4-byte aligned in memory. The official standard compiler (gc) and gccgo really make the guarantee, but third-party compilers might not.
1. many functions in standard packages assume that the result of `aString[a:b]` shares underlying bytes with `aString`, but not any official Go documentation admits this, though this is almost an established fact.
1. (More? Welcome anyone improve this list.)