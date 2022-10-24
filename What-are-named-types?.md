
**(Update: since Go 1.18, the `named type` terminology comes back to Go specification. So most problems mentioned in this article are gone now.)**

----

Before Go 1.9, type alias has not been supported yet, the definition of `named type` is clear: `a type which is denoted by an identifier`.

Since Go 1.9, the terminology `named type` is removed from Go specification, some of its uses are replaced by `defined type`. A `defined type` is a type declared in a type definition declaration (which is different to type alias declaration).

The intention of this change is avoid some confusions in some explanations.
Since Go 1.9, the terminology `named type` is intended to be used for the type declared in a type declaration (either type definition declaration or type alias declaration), but this is never written down in any official Go document. The new definition of `named type` makes the explanations in some old tutorial/articles [become inaccurate](https://github.com/golang/go/issues/32496).

For example, the old specification (for Go 1.8 and before) said `we may declared methods for a named type declared in the current package`. This is not true by using the new `named type` definition, for we are not allowed to declare methods for the following declared type alias.

```golang
type T = map[int]int
```

The new specification (for Go 1.9 and later) says `we may declared methods for a defined type declared in the current package`. Because `T` is not a defined types, so we couldn't declare methods for it.

The change also causes [an embarrassing situation](https://github.com/golang/example/tree/master/gotypes#named-types).

In consideration of the above problems, I suggest that [it might be a good idea to revert the `defined type` definition to `named type`, and not call type alias as types, but just say "a type alias represents a type"](https://github.com/golang/go/issues/35091), to keep the explanations in old tutorial/articles still valid and avoid the just mentioned embarrassing situation.




