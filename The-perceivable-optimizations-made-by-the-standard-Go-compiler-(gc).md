The list might be incomplete.

1. Generally, the conversions between byte slices and strings need to make a duplicate copy of the underlying bytes,   but for [some situations](https://go101.org/article/string.html#conversion-optimizations), `gc` optimizations eliminate such duplicate copies. ([This syntactic sugar](https://go101.org/article/string.html#conversion-optimizations#use-string-as-byte-slice) can also be viewed as such optimizations.)
1. Generally, The time complexity and space complexity of the conversions from strings to rune slices are both `O(n)`, but `gc` optimizations remove the `O(n)` space complexity (since Go Toolchain 1.11) when evaluating the `len([]rune(aString))` alike expressions.
1. String concatenations with the `+` operator are specially optimized so that only one memory allocation is made in each of such concatenations, no matter how many strings are concatenated in a `s0 + s1 + ... + sn` expression. A similar optimization is made for one-byte strings.)
1. One-case-plus-default-branches `select` blocks are specially optimized so that their executions are [as fast as](https://github.com/go101/go-benchmarks/tree/master/sync-cost) a mutex lock+unlock.


