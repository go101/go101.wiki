[Go official wiki](https://github.com/golang/go/wiki/SliceTricks) lists two ways to clone/copy a slice:
```golang
b = make([]T, len(a))
copy(b, a)
```
and
```goalng
b = append([]T(nil), a...)
```

However, both of the two are not perfect.
* For the first way, the result slice `b` is not nil even if the source slice `a` is nil.
* For the second way, the result slice `b` is nil even if the source slice `a` is a non-nil blank slice.

The following code will fix the problems of the above two ways.
```golang
b = nil
if a != nil {
	b = make([]T, len(a))
	copy(b, a)
}
```
The new way is quite verbose. Is there a one-line perfect solution?
Yes, the following way is the best slice clone solution according to what I know.

```golang
b = append(a[:0:0], a...)
```

This solution guarantees that `b` is nil if `a` is nil and `b` is not nil if `a` is no nil.
It makes use of the fact that [a slice derived from a nil slice is still a nil slice](https://go101.org/article/container.html#subslice). And the three-index subslice form ensures that the result slice will not share any elements with the source slice.

**_(Note: The way introduced in this article is not the best solution universally. For some scenarios, the target slice is expected to be nil even if the source slice is a non-nil blank one, to avoid sharing underlying elements.)_**

**_(Note 2: There is an imperfection in the perfect clone implementation: [the capacity of the result slice might be not the same as the length of the result slice](https://github.com/go101/go101/issues/79), which leads to the following note 3.)_**

**_(Note 3: [the `append` way is a little inefficient in execution than the `make+copy` way](How-to-efficiently-clone-a-slice%3F) per pure-clone purpose.)_**

**[update]: [[There is not a perfect way to clone slices in Go]] actually.**