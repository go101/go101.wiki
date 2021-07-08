[The tricks using `append` shown in the official wiki](https://github.com/golang/go/wiki/SliceTricks#insert) are often (very) inefficient. In fact, [since Go 1.15](https://old.reddit.com/r/golang/comments/inorfa/til_makecopy_to_clone_a_slice_is_optimized_in_go/), `append` should be only used when the number of to be ~~inserted~~ pushed elements is hard to predict,

Don't be fooled by your cleverness!

```golang
package main

import  "testing"

func InsertA(s []int, k int, vs ...int) []int {
	return append(s[:k], append(vs, s[k:]...)...)
}

func InsertB(s []int, k int, vs ...int) []int {
	if len(s) + len(vs) <= cap(s) {
		return append(s[:k], append(vs, s[k:]...)...)
	}
	return append(s[:k:k], append(vs, s[k:]...)...)
}

func InsertC(s []int, k int, vs ...int) (r []int) {
	if n := len(s) + len(vs); n <= cap(s) {
		r = s[:n]
	} else {
		r = make([]int, len(s) + len(vs))
		copy(r, s[:k])
	}
	copy(r[k+len(vs):], s[k:])
	copy(r[k:], vs)
	return
}

const N, M, K, Cap = 1024, 64, N/2, N
var vs = make([]int, M)
var sa, sa2 = make([]int, N, Cap), []int(nil)
var sb, sb2 = make([]int, N, Cap), []int(nil)
var sc, sc2 = make([]int, N, Cap), []int(nil)

func init() {
	println(cap(InsertA(sa, K, vs...)), cap(InsertB(sb, K, vs...)), cap(InsertC(sc, K, vs...)))
}

func Benchmark_InsertA(b *testing.B) {
	for i := 0; i < b.N; i++ {
		sa2 = InsertA(sa, K, vs...)
	}
}

func Benchmark_InsertB(b *testing.B) {
	for i := 0; i < b.N; i++ {
		sb2 = InsertB(sb, K, vs...)
	}
}

func Benchmark_InsertC(b *testing.B) {
	for i := 0; i < b.N; i++ {
		sc2 = InsertC(sc, K, vs...)
	}
}
```

The benchmark result:
```
$ go version
go version go1.15 linux/amd64

# K == N/2, Cap == N+M

$ go test -bench=.
1088 1088 1088
goos: linux
goarch: amd64
Benchmark_InsertA-4   	  553712	      2012 ns/op
Benchmark_InsertB-4   	  578452	      1875 ns/op
Benchmark_InsertC-4   	 4779915	       276 ns/op

# K == N/2, Cap == N

$ go test -bench=.
2048 1184 1088
goos: linux
goarch: amd64
Benchmark_InsertA-4   	  168444	      7925 ns/op
Benchmark_InsertB-4   	  242209	      4902 ns/op
Benchmark_InsertC-4   	  342867	      3409 ns/op
```

**_(Note: as of Go toolchina 1.16, there is no way to implement slice insertion in the most efficient way. The `make` call in the `InsertC` function will [initialize all new allocated elements, which is actually unnecessary](https://github.com/golang/go/issues/46079#issuecomment-847024295).)_**

