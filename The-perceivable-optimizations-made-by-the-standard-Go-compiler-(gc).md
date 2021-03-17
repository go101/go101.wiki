The list might be incomplete.

1. Generally, the conversions between byte slices and strings need to make a duplicate copy of the underlying bytes,   but for [some situations](https://go101.org/article/string.html#conversion-optimizations), `gc` optimizations eliminate such duplicate copies. ([This syntactic sugar](https://go101.org/article/string.html#conversion-optimizations#use-string-as-byte-slice) can also be viewed as such optimizations.)

1. Generally, The time complexity and space complexity of the conversions from strings to rune slices are both `O(n)`, but `gc` optimizations remove the `O(n)` space complexity (since Go Toolchain 1.11) when evaluating the `len([]rune(aString))` alike expressions.

1. String concatenations with the `+` operator are specially optimized so that only one memory allocation is made in each of such concatenations, no matter how many strings are concatenated in a `s0 + s1 + ... + sn` expression. A similar optimization is made for one-byte strings.)

1. Since Go Toolchain 1.11, the make function call in the expression `append(a, make([]T, n)...)` [doesn't allocate memory](https://github.com/golang/go/issues/21266).

1. Since Go Toolchain 1.5, a loop with its form as `for i := range anArrayOrSlice {anArrayOrSlice[i] = zeroElement}` will be optimized to [a `memclr` operation](https://go101.org/article/container.html#memclr).

1. Similarly, since Go Toolchain 1.11, the form for `k = range m {delete(m, k)}` will [be optimized as a map clearing operation](https://golang.org/doc/go1.11#performance-compiler). However, this optimization is hard to be perceivable, for this form is the only way to clear a map. (Please note, the length of the underlying hashtable array of a map never shrink, so if you do want to release the underlying allocated memory, you should create a new map for `m`: `m = make(Tm)`.)

1. For a value `m` of type `map[K]IntType`, `m[k]++` and `m[k] += 1` is more efficient than `m[k] = m[k] + 1`.  
   For a value `m` of type `map[K]StringType`, `m[k] += x` is more efficient than `m[k] = m[k] + x`.  
   For a value `m` of type `map[K][]T`, `m[k] = append(m[k], ts...)` is [more efficient](https://github.com/golang/go/issues/24364) than `x := m[k]; x = append(x, ts...); m[k] = x`.  

1. [All sorts](https://go101.org/article/bounds-check-elimination.html) of [bounds check elimination optimizations](https://go101.org/article/tips.html#make-use-of-bce) (there are so many small BCE optimizations that the two articles couldn't list them all).
Copying small-sized values are specially optimized.

1. Generally, boxing a value into an interface value causes an allocation for storing the copy of the boxed value. However, boxing a pointer value doesn't cause such an allocation. (Since Go Toolchain 1.15, boxing small integer values, from 0 to 255, also doesn't cause such allocations. A similar optimization is made for one-byte strings long before Go 1.15.)

1. Since Go Toolchain 1.15, [using `make+copy` to clone slices is specially optimized](https://github.com/golang/go/issues/26252) to avoid the unnecessary element reset between the `make` call and the `copy` call. The optimization makes that [the `make+copy` clone way is always more efficient the `append` clone way](How-to-efficiently-clone-a-slice%3F) now.

1. Copying small-sized values are [specially optimized](https://go-review.googlesource.com/c/go/+/100718). There is not a clear definition for what are small-size values. We can think [struct values with no more than 4 native words as small-size values](https://github.com/golang/go/issues/24416). Note: [arrays with lengths >= 2 are not viewed as small-size values](https://github.com/inetaf/netaddr/pull/106).

1. One-case-plus-default-branches `select` blocks are specially optimized so that their executions are [as fast as](https://github.com/go101/go-benchmarks/tree/master/sync-cost) a mutex lock+unlock.



