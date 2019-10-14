Go has much few unspecified behaviors than C, but there are still a few:
* When explicitly convert a non-constant value to a floating or complex type,
  and overflow happens, then the result is compiler dependent.
* [[The capacity of the result byte (or rune) slice of a conversion from a string is undefined]], different compilers may adopt different implementations.
* [[Some evaluation orders in multi value assignments are unspecified]].
* [What is exactly a byte (or rune) slice](Some-details-about-byte-slices-and-rune-slices-in-Go).
* ... More? Welcome everybody improve this list.
