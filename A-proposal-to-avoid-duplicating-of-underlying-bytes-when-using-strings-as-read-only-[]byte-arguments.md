We know that the commonly used `io.Writer` interface is defined as:
```golang
type Writer interface {
	Write(p []byte) (n int, err error)
}
```

Implementations of the `Write` method are expected not to modify the elements of the passed arguments.
But currently Go doesn't support declaring read-only parameters, so in theory there is no way to prevent
an implementation from violating the expectation. For this reason, if we want to pass a string as
argument to the `Write` method, the string must be converted to `[]byte` type. In the conversion,
the underlying bytes need to be duplicated. However, in practice, most implementations of the `Write` method
do obey our expectation: they don't modify the byte elements of the passed arguments.
So in practice, it is unnecessary to duplicate the underlying bytes when strings are passed as arguments.

It is quite hard for compilers and runtime to detect whether or not some `Write` alike functions will modify
the byte elements of their `[]byte` parameters. So here I made a proposal by introducing a new builtin type
`bytesview` to provide more information for compilers.

The proposal:

> `[]byte` values can be converted to `bytesview` type, implicitly.
> When a []byte value is converted to `bytesview` value, no duplication for byte elements is needed.
>
> `string` values can be concerted to `bytesview` type, implicitly.
> When a `string` value `x` is converted to `bytesview` value `y`, no duplication for byte elements is needed.
> The results `y.cap == -x.len`. The negative means the value `y` comes from a `string` value.
> 
> `bytesview` values can be converted to string type, explicitly.
> When a `bytesview` value `x` is converted to `string` and `x.cap > 0`, a duplication for byte elements is needed.
>
> `bytesview` values can be converted to `[]byte` type, explicitly.
> When a `bytesview` value `x` is converted to `[]byte`, a duplication for byte elements is always needed.
>
> Elements of `bytesview` values can't be modified, and can't be taken addresses.

Under this proposal, the `io.Writer` interface can be defined as
```golang
type Writer interface {
	Write(p bytesview) (n int, err error)
}
```

Then, either `[]byte` or `string` values can be passed to the `Write` methods, and no duplication for byte elements is needed when `string` values are passed.