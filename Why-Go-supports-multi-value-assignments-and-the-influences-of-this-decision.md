Why does Go supports multi-value assignments?
I believe that the main reason is Go prefers explicit error results and at the same time tries to avoid declaring many small structs with an `error` field.

The design decision is generally good, but there are some unexpected influences.

One consequence is the design decision brings [some complexities in assignment implementations](https://go101.org/article/evaluation-orders.html), which is [prone to](https://github.com/golang/go/issues/24448) causing [some bugs](https://github.com/golang/go/issues/23017) and [some](https://github.com/golang/go/issues/15620) [disputes](https://github.com/golang/go/issues/23188#issuecomment-403951267).

Multi-value assignments need multi-value expressions.
Unlike lua language, Go doesn't allow mixing a multi-value expression with other expressions to appear in the same containing multi-value expression. For example, the following uses of the `f()` calls are illegal:
```golang
func f() (int, int) {
    return 1, 2
}

var a, b, c = 0, f()
var x = make([]int, f())
fmt.Println(f(), f())
```

Another influence is the born of short variable declarations.
To make the following code at left more compact and cleaner,

<table>
<tr>
<th>
using standard variable declarations
</th>
<th>
using short variable declarations
</th>
</tr>
<tr>
<td>

```golang
var v0, err = f()
...
var v1 T1
var v2 T2
v1, v2, err = g()
```

</td>
<td>

```golang
v0, err := f()
...
v1, v2, err := g()
...
```

</td>
</tr>
</table>

Surely, another reason of why to support short variable declarations is to use short variable declarations as simple statements at some portions of all kinds of control flow code blocks. For aesthetic reasons, standard variable declarations are not suitable to be used as simple statements. For example, the following code is a little ugly:
```golang
for var v, err = f(); err != nil {
    ...
}
```

There is [a famous trap](https://github.com/golang/go/issues/377) when using short variable declarations, almost every new gophers ever dropped in it. ([A real-world example](https://github.com/Azure/go-ntlmssp/pull/24).)
```golang
func f() err {
    v1 , err := f()
    if err ! = nil {
        // Many new gophers would think the below err
        // is just a re-declaration of the outer one.
        // In fact, it is a totally new-declared one.
        v2, err := g()
        if err != nil {
            return err
        }
        v1 = v2
    }

    // use v1 ...

    return err
}
```

There is also [a famous quirk/limit](https://github.com/golang/go/issues/30318) relating to short variable declarations.
The items appearing in the left of a short declaration must be all identifiers. This causes many inconveniences.
```golang
func foo(a [5]int) {
    var t struct { i int }
    var p = new(int)
    t.i, x := 1, 2  // error: t.i is not an identifier
    a[1], x := 1, 2 // error: a[1] is not an identifier
    x, *p = 1, 2    // error: *p is not an identifier
    ...
}
```

[An interesting fact](https://github.com/golang/go/issues/36449) is, the standard Go compiler treat normal variable declarations and short variable declarations differently (not a bug):
```golang
package main

import "fmt"

func f(p *int) int {
	*p = 123
	return *p
}

func bar() {
	var x int
	y, z := x, f(&x)
	fmt.Println(y, z) // 123 123
}

func baz() {
	var x int
	var y, z = x, f(&x)
	fmt.Println(y, z) // 0 123
}

func main() {
	bar()
	baz()
}
```




