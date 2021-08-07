Go provides three built-in functions to manipulate slices:
1. `make` is used to create a slice with specified length and capacity. All the elements are set to their zero values.
1. `copy` is used to copy some elements from one slice to another if the two slices have identical element types.1. 
1. `append` is used to append some elements to a base slice and result a new slice. The new slice might share elements with the base slices or not, depending on the capacity of the base slice is large enough to hold the appended elements.

In fact, the `copy` function is not much essential, for it can be implemented by using `append`:
```golang
// Assume element type is T.
func copy(dest, src []T) int {
	if len(dest) < len(src) {
		_ = append(dest[:0], src[:len(dest)]...)
		return len(dest)
	} else {
		_ = append(dest[:0], src...)
		return len(src)
	}
}
```

Meanwhile, the three functions can't handle all situations in the most efficient way. 

### Case 1: when we want to merge N slices as one new slice. 

Assume N is 3, the code is like:
```golang
func merge(x, y, z []T) []T {
	r := make([]T, 0, len(x) + len(y) + len(z))
	r = append(r, x...)
	r = append(r, y...)
	r = append(r, z...)
	return r
}
```

There are three problems of the above `merge` implementation:
1. the code is verbose.
1. [the `make` call sets all elements as zero values](https://github.com/golang/go/issues/46079#issuecomment-847024295), which is totally unnecessary for this specified situation.

It looks it is possible for compilers to make an optimization to avoid the second problem for simple cases, but as of Go toolchain 1.16, this has not been done yet.

To avoid the first problem, a `merge` function call can be rewritten as one dirty line `append(x[:len(x):len(x)], append(y[:len(y):len(y)], z...)...)`. But [the one line implementation might need at most two allocations and some elements are unnecessarily copied twice](https://github.com/golang/go/issues/31592).

Does Go needs a builtin `func merge(...[]T) []T` function?

Some similar proposals:
* https://github.com/golang/go/issues/44628
* https://github.com/golang/go/issues/37694
* https://github.com/golang/go/issues/25828
* https://github.com/golang/go/issues/14325

### Case 2: there is not a simple way to decap slices

See:
* https://github.com/golang/go/issues/43341
* https://github.com/golang/go/issues/38081
* https://github.com/golang/go/issues/25638

### Case 3: not a simple and safe way to check whether or not elements of two slices overlap

The wireguard-go project provides [an unsafe way](https://github.com/golang/crypto/blob/eec23a3978ad/internal/subtle/aliasing.go#L15) to do this:
```Go
func AnyOverlap(x, y []byte) bool {
	return len(x) > 0 && len(y) > 0 &&
		uintptr(unsafe.Pointer(&x[0])) <= uintptr(unsafe.Pointer(&y[len(y)-1])) &&
		uintptr(unsafe.Pointer(&y[0])) <= uintptr(unsafe.Pointer(&x[len(x)-1]))
}
```

This unsafe way might be really unsafe, for no [official confirmed valid patterns](https://golang.org/pkg/unsafe/#Pointer) will guarantee this implementation is a valid unsafe use.

### Case 4: no safe ways to derive an array pointer (or an array) from a slice

Another missed functionality is [deriving an array pointer from a slice](https://github.com/golang/go/issues/395) safely without duplicating the underlying elements. Or, it would be [great if it is possible](https://github.com/golang/go/issues/46505) to [initialize an array from a slice](https://github.com/golang/go/issues/36890):
```golang
// S values can be used as map keys
type S struct {
    Foo [6]int
}

func f(v []int)
    var p = (*[2]byte)(v) // might panic at runtime (or result a nil), if v's capacity < 2
    ... // use p
    var a = [5]int(v) // might panic at runtime, if v's capacity < 5
    ... // use a
    var s = S {
        Foo: [6]int(v), // might panic at runtime, if v's capacity < 6
    }
    ... // use s
}
```

**[Update]: [deriving an array pointer from a slice](https://github.com/golang/go/issues/395) will be supported since Go 1.17.**

**[Update 2]: there is [a generic slice package proposal](https://github.com/golang/go/issues/45955), which should solve most of the problems mentioned above (still need a compiler optimization for the `merge` function to avoid initializing elements).**