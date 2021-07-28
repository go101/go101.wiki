The builtin `make` function may be used to allocate a slice.
As Go is a memory safe language which tries to remove the [unspecified behaviors](https://github.com/go101/go101/wiki/Unspecified-behaviors-in-Go) in C,
all the elements allocated by a `make` call will be reset to zero in the `make` call.

Go toolchain 1.15 introduces [an optimization](https://github.com/go101/go101/wiki/How-to-efficiently-clone-a-slice%3F)
to avoid resetting the elements in the `make` calls in the following alike code.

```Go
// clone a slice
y = make([]T, len(x))
copy(y, x)

// merge two slices
y = make([]T, len(x1) + len(x2))
copy(y, x1)
copy(y[len(x1):], x2)

// merge 3 slices
y = make([]T, len(x1) + len(x2) + len(x3))
copy(y, x1)
copy(y[len(x1):], x2)
copy(y[len(x1)+len(x2):], x3)
```

For [other scenarios](https://github.com/golang/go/issues/46079), `make` calls will still reset elements,
which is often unnecessary in practice.
For example, the `make` call in the following code.

```Go
func MergeSlices(data ...[]int) []int {
	n := 0
	for _, s := range data {
		n += len(s)
	}
	r := make([]int, 0, n)
	for _, s := range data {
		r = append(r, s...)
	}
	return r
}
```

That means there is not an extreme fast way to merge slices in Go.

How large is the performance downgrade caused by the unnecessary element resetting? From 1% to 45%, depending on sizes of the merged slices and CPU models. For example, on my machine, the downgrade in merging the 3 slices shown in the following code is about 20%.

```Go
package main

import "testing"

var (
	x = make([]byte, 10000)
	y = make([]byte, 20000)
	z = make([]byte, 50000)
	
	w = MergeSlices(x, y, z)
	
	r [128][]byte
)

func MergeSlices(data ...[]byte) []byte {
	type _ int
	n := 0
	for _, s := range data {
		n += len(s)
	}
	r := make([]byte, 0, n)
	for _, s := range data {
		r = append(r, s...)
	}
	return r
}

func ClearSlice(data []byte) []byte {
	type _ int

	// The following loop will be optimized
	// as a memclr call internally.
	for i := range data {
		data[i] = 0
	}
	return data
}

func Benchmark_MergeSlices(b *testing.B) {
	for i := 0; i < b.N; i++ {
		r[i&127] = MergeSlices(x, y, z)
	}
}

func Benchmark_ClearSlice(b *testing.B) {
	for i := 0; i < b.N; i++ {
		r[i&127] = ClearSlice(w)
	}
}
```

The benchmark result:
```
goos: linux
goarch: amd64
cpu: Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz
Benchmark_MergeSlices-4     66850       17283 ns/op      81920 B/op      1 allocs/op
Benchmark_ClearSlice-4      375154       2998 ns/op	     0 B/op      0 allocs/op
```

2998.0 / (17283 - 2998) == 0.21

**_(The methodology used in this article is in a rough way. So I accept [Axel Wagner's criticism](https://gist.github.com/Merovius/ce87350f880dbb3b6a78c6ea3eb813c2).)_**
