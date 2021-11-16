We know that the commonly used `io.Writer` interface is defined as:
```golang
type Writer interface {
	Write(p []byte) (n int, err error)
}
```

Implementations of the `Write` method are expected not to modify the elements of the passed arguments.
But currently Go doesn't support declaring read-only parameters, so in theory there is no way to prevent
an implementation from violating the expectation. For this reason, if we want to pass a string as
argument to the `Write` method, the string must be converted to `[]byte` type firstly. In the conversion,
the underlying bytes need to be duplicated. However, in practice, most implementations of the `Write` method
do obey our expectation: they don't modify the byte elements of the passed arguments.
So in practice, it is unnecessary to duplicate the underlying bytes when strings are passed as arguments.

Please read the related issues for more information:
* https://github.com/golang/go/issues/18822: optimize `Write([]byte(stringVal))` to not copy the string
* https://github.com/golang/go/issues/2205: read-only escape analysis and avoiding `string` <-> `[]byte` copies
* https://github.com/golang/go/issues/13848: optimize `WriteTo` to use an intermediate buffer for large strings
* https://github.com/golang/go/issues/26210: `os.File.WriteString()` makes a copy of the string
* https://github.com/golang/go/issues/5376: byte view: type that can represent a `[]byte` or `string`

It is quite hard for compilers and runtime to detect whether or not some `Write` alike functions will modify
the byte elements of their `[]byte` parameters. So here I made a proposal by introducing a new builtin type
`bytesview` to provide more information for compilers.

The proposal:

> `[]byte` values can be converted to `bytesview` type, implicitly.
> When a `[]byte` value `x` is converted to `bytesview` value `y`, no duplication for byte elements is needed.
> This results `y.cap == x.len`.
>
> `string` values can be concerted to `bytesview` type, implicitly.
> When a `string` value `x` is converted to `bytesview` value `y`, no duplication for byte elements is needed.
> The results `y.cap == -x.len`. The negative means the value `y` comes from a `string` value.
> 
> `bytesview` values can be converted to string type, explicitly.
> When a `bytesview` value `x` is converted to `string` and `x.cap < 0`, no duplication is needed.
> Otherwise, a duplication for byte elements is needed **(Edit: but if compiler could prove the result string
> is only used in the current goroutine, then the duplication may be avoided)**.
>
> `bytesview` values can be converted to `[]byte` type, explicitly.
> When a `bytesview` value `x` is converted to `[]byte`, a duplication for byte elements is always needed.
> **(Edit: maybe such conversions should be forbidden.)**
>
> Elements of `bytesview` values can't be modified, and can't be taken addresses.
> Deriving from `bytesview` values results `bytesview` values.
> `bytesview` values may not be used as the first arguments of `append` and `copy` calls.
> The second parameters of the builtin function `append` and `copy` are viewed as `bytesview` values.

Under this proposal, the `io.Writer` interface can be defined as
```golang
type Writer interface {
	Write(p bytesview) (n int, err error)
}
```

Then, either `[]byte` or `string` values can be passed to the `Write` methods, and no duplication for byte elements is needed when `string` values are passed.

In fact, some (but not all) common functions in the standard `strings` and `bytes` packages can be put in a `bytesview` package to avoid duplicated code.

**[Update 2]: Sorry, the following update 1 is proved not workable.**

**~[Update 1]: maybe this proposal can be more easily implemented in the custom generics age.~**

```golang
type bytesview interface {
	string | []byte
}

type BytesWriter[T bytesview] interface {
	Write(data T) (n int, err error)
}

type StringWriter = BytesWriter[string]
type Writer = BytesWriter[[]byte] // to be compatible with Go 1

// *Buffer implements both StringWriter and Writer
type Buffer struct{
	// ...
}

// Yes, here we use the type constraint "bytesview" as a parameter value type.
// That means the *Buffer type has two methods with the name "Write".
// One has a "string" parameter and the other has a "[]byte" parameter.
// This is some like function overloading in C++, but there is only one method
// declaration in the supposed Go design.
func (buf *Buffer) Write(data bytesview) (n int, err error) {
	// ...
	return
}
```
