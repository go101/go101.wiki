The builtin `make` function may be used to allocate a slice.
As Go is a memory safe language which tries to remove the [unspecified behaviors](https://github.com/go101/go101/wiki/Unspecified-behaviors-in-Go) in C,
all the elements allocated by a `make` call will be reset to zero in the `make` call.

Go toolchain 1.15 introduces [an optimization](https://github.com/go101/go101/wiki/How-to-efficiently-clone-a-slice%3F)
to avoid resetting the elements in the `make` calls in the following alike code.

```Go
// clone a slice
y = make([]T, len(x))
copy(y, x)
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