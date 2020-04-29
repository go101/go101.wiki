Go has much few unspecified behaviors than C, but there are still a few:
* When explicitly convert a non-constant value to a floating or complex type,
  and overflow happens, then the result is compiler dependent.
* [[The capacity of the result byte (or rune) slice of a conversion from a string is undefined]], different compilers may adopt different implementations.
* [[Some evaluation orders in multi value assignments are unspecified]].
* When an `append` call needs to re-allocate memory of the result slice, the capacity of the result slice is compiler dependent.
* [What is exactly a byte (or rune) slice](Some-details-about-byte-slices-and-rune-slices-in-Go).
* This a compile-time behavior. [Whether or not duplicated constant `case` comparison values are allowed is compiler dependent](https://github.com/golang/go/issues/28357).
* When comparing struct values or array values, [the field comparison and element comparison orders are unspecified](https://github.com/golang/go/issues/8606).
* ... More? Welcome everybody improve this list.
