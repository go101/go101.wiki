_(**Bold lines are syntax changes**, others are semantic changes.)_

* Go 1.1:
    1. integer division by a constant zero started to fail to compile.
    1. **started to support [method values](https://golang.org/ref/spec#Method_values).**
    1. **more kinds of [terminating statements were](https://golang.org/ref/spec#Terminating_statements) added. Go 1.0 only had two kinds of terminating statements: `return` and `panic`.**
* Go 1.2:
    1. fixed [nil pointer problem](https://docs.google.com/document/d/14DgGJKGQeBTNJDXo3YxnlSwv7ouRqvj7BMmZw17vWV0/pub).
    1. **started to support three-index (sub-)slice syntax.**
* **Go 1.4: started to support no-iteration-variable `for-range` loop: `for range aContainer`.**
* **Go 1.5: some map literals started to be able to [be simplified](https://golang.org/doc/go1.5#language).**
* Go 1.8: ignore field tags, values of two struct types with the same underlying type can be converted to each other's type.
* **Go 1.9: started to support type aliases.**
* **Go 1.10: relaxed method expression receiver requirements. That means `struct{io.Reader}.Read` started to become valid** in specification (though it had been accepted by the official Go compiler for a long time).
* **Go 1.13:**
    1. **started to support `0b` and `0B` prefixed binary integer literals.**
    1. **started to support `0o` and `0O` prefixed octal integer literals.**
    1. **started to support hexadecimal floating point literals.**
    1. **started to support use `_` as separators in numeric literals to enhance code readability.**
    1. **started to allow the imaginary suffix `i` be prefixed with any number literals.**
    1. right operands in bit-shift operations can be signed integers.
* Go 1.14: started to [allow embedding overlapping interface types](https://github.com/golang/go/issues/6977).
* _(For 1.14+ changes, please read [the specification](https://tip.golang.org/ref/spec#Appendix))_

     