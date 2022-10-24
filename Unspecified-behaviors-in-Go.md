Go has much few unspecified behaviors than C, but there are still a few:
* In all non-constant conversions involving floating-point or complex values,
  if the result type cannot represent the value then the conversion succeeds
  but the result value is implementation-dependent.
* [[The capacity of the result byte (or rune) slice of a conversion from a string is unspecified]], different compilers may adopt different implementations.
* [[Some evaluation orders in multi value assignments are unspecified]].
* When an `append` call needs to re-allocate memory of the result slice, the capacity of the result slice is compiler dependent.
* ~[What is exactly a byte (or rune) slice](Some-details-about-byte-slices-and-rune-slices-in-Go)~.
* [Whether or not duplicated constant `case` comparison values are allowed is compiler dependent](https://github.com/golang/go/issues/28357).
* [A corner panic-recover case](https://github.com/golang/go/issues/34530), and [whether or not runtime.Goexit() can cancel a panic](https://github.com/golang/go/issues/35378) (It looks the answer is "not" but the current official implementation is wrong).
* Max channel element size is not specified in Go specification. The official standard Go compiler adopts 65535 as the max channel element size. gccgo doesn't make the limitation but will crash with fatal error `error: invalid type for make function` when make a channel with element size larger than 65535.
* ... More? Welcome everybody improve this list.
