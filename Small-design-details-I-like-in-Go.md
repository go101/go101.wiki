
1. Go supports using `aValue.Method` as a function value without losing the `aValue` context. This is a so natural feature but I find that [no other popular static languages support it and even some dynamic languages don't support it well](The-main-sell-point-of-Go-is-not-simplicity%2C-but-overall-balance-and-flexibility).
1. Go supports declaring methods for any kinds of types
1. Go supports using different import names to distinguish same-name imported packages.
1. Except rare dot import style uses, Go forces using `pkg.` prefix to reference resources from imported packages (though personally, I think `pkg::` would be a little more readable).
1. [Many operations](https://go101.org/article/nil.html) [on nil values](https://go101.org/article/details.html#derive-from-nil-slice) [don't cause panics](https://go101.org/article/details.html#nil-map-element-retrieving).
1. [Many variations of `for` loops](https://go101.org/article/control-flows.html#for).
1. [The position of the `default` branch in a `switch` or `select` code block can be arbitrary](https://go101.org/article/details.html#default-branch-position).
1. Go supports declaring types in function bodies.
1. Go supports nesting function bodies in function bodies.
1. [The type deduction rule for the left untyped operand of a bit-shift operation depends on whether or not the right operand is a constant](https://go101.org/article/details.html#type-deduction-in-bit-shift).
1. [In some scenarios, it is ok to use array pointers as arrays](https://go101.org/article/details.html#use-pointer-as-array).
1. Go disallows cyclic imports.
1. `v++` and `v--` can only be used as statements.
1. non-boolean values can't be used as booleans.