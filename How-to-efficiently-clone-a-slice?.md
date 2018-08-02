Consider the following two ways to clone a slice `a` of type `[]T`,
from the article [How to perfectly clone a slice?](How-to-perfectly-clone-a-slice%3F),
we have learned that way 2 is better than way 1 in logic.

```
// way 1:
b = make([]T, len(a))
copy(b, a)

// way 2:
b = append(a[:0:0], a...)
```

In fact, way 2 is also more efficient than way 1 (for the standard Go compiler).
The following benchmarks prove this fact.

```golang
package main

import (
	"testing"
)

const N = 1024 * 1024
type T = int64
var xForMakeCopy = make([]T, N)
var xForAppend = make([]T, N)
var yForMakeCopy []T
var yForAppend []T

func Benchmark_MakeAndCopy(b *testing.B) {
	for i := 0; i < b.N; i++ {
		yForMakeCopy = make([]T, N)
		copy(yForMakeCopy, xForMakeCopy)
	}
}

func Benchmark_Append(b *testing.B) {
	for i := 0; i < b.N; i++ {
		yForAppend = append(xForAppend[:0:0], xForAppend...)
	}
}
```

The result:
```
$ go version
go version go1.10.3 linux/amd64
$ go test -bench=.
goos: linux
goarch: amd64
Benchmark_MakeAndCopy-4   	     500	   2233397 ns/op
Benchmark_Append-4        	    2000	   1054217 ns/op
```

Wow! The efficiency difference is so large, which is unexpected.

***(NOTE 1: the conclusion in this article is only valid for the cases that slice element types don't contain pointer fields. If the slice element type is another slice type, then the append way is slower. If the slice element type is string or other non-basic types, then the efficiency differences between the two ways are small.)***

***(NOTE 2: the efficiency difference between the two ways may be eliminated by future compiler optimizations.)***