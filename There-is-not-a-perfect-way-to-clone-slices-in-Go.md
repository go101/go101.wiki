I ever wrote a wiki article [[How to perfectly clone a slice?]] and got a conclusion that the perfect way is `append(s[:0:0], s...)`.
However, in fact, there is not a perfect slice clone way in Go.

Here, I list all the slice clone implementations and their respective drawbacks.

## The implementations

### 1. Two-line `make+copy`

```Go
sClone = make([]T, len(s))
copy(sClone, s)
```

This is the fastest way since Go toolchain v1.15.

* Drawback 1: if `s` is nil, the result `sClone` is not nil.
* Drawback 2: a little verbose.
* Drawback 3: need to import the containing package of type `T` if `T` is declared in another package.

### 2. One-line `make+append`

```Go
sClone = append(make([]T, 0, len(s)), s...)
```

* Drawback 1: if `s` is nil, the result `sClone` is not nil.
* Drawback 2: this way is always a slower than the above two-line `make+copy` way. [The larger the slices, the bigger the performance difference](https://github.com/golang/go/issues/46079).
* Drawback 3: need to import the containing package of type `T` if `T` is declared in another package.

### 3. One-line `append` implementation A

```Go
sClone = append([]T(nil), s...) // manner 1
// or
sClone = append([]T{}, s...) // manner 2
```

* Drawback 1: 
  * for manner 1, if `s` is a non-nil blank slice, the result `sClone` is nil.
  * for manner 2, if `s` is a nil blank slice, the result `sClone` is non-nil.
* Drawback 2: several extra element slots might be allocated to fit [a memory block class size](https://golang.org/src/runtime/sizeclasses.go), which might hurt performance a bit.
* Drawback 3: need to import the containing package of type `T` if `T` is declared in another package.

### 4. One-line `append` implementation B

```Go
sClone = append(s[:0:0], s...)
```

This implementation has two advantage: 
1. make sure that the result `sClone` is nil if `s` is nil, and is not nil if `s` is not nil.
1. don't need to import the containing package of type `T` even if `T` is declared in another package.

But it also has two drawbacks:
* Drawback 1: several extra element slots might be allocated to fit [a memory block class size](https://golang.org/src/runtime/sizeclasses.go), which might hurt performance a bit.
* Drawback 2: if the non-nil slice `s` is derived from a large slice and its length is zero, then `sClone` and the large slice will both reference the underlying element sequence. The underlying element sequence will never get garbage collected if `sClone` is still used, even if the capacity of `sClone` is zero.

### 5. The verbose implementation

```Go
if s != nil {
	sClone = make([]T, len(s))
	copy(sClone, s)
} else {
	sClone = nil
}
```

* Drawback 1: it is verbose.
* Drawback 2: need to import the containing package of type `T` if `T` is declared in another package.


### 6. The generics implementation

[Generics](https://github.com/golang/go/issues/45955) to rescue?
```Go
import "slices"

sClone = slices.Clone(s)
```

Drawback: need to import a package.

And the generic `Clone` function has used the `One-line append implementation B` introduced above [since Go 1.22](https://github.com/golang/go/commit/b581e447394b4ba7a08ea64b214781cae0f4ef6c). So it shares the same drawbacks as the `One-line append implementation B`.

## But

in practice, we rarely need a perfect way to clone a slice.
For a specified use case, it is very probably that one of the above ways could satisfy the need.

 
