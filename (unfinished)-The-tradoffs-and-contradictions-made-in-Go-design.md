### Go promotes explicit ways to do something, but type implementations in Go are implicit. 

One one hand, implicit implementation increases the flexibility and convenience of Go programming, one the other hand, sometimes it really makes some obstacles in reading code written by others. Implicit implementation also makes obstacles for code static analyses and compiler optimizations.

### Go promotes "one manner to do something", but there are two variable declaration manners.

Too many overlapping.

And short variable declarations in nested scopes will cause some confusions for new gophers.

And it is not always clear which identifier is new declared and which is re-declared. (Not explicit.)

The original intention of short variable declarations is to make code less verbose. However, it makes code more verbose in several scenarios.

### Go promotes simplicity, but verbosity exists in several places.

1. The `if err != nil {...}` boilerplate.

2. To make a local function call itself, its type literal must present twice.

```golang
func _() {
    var f func(int) string
    f = func(n int) string {
        ...
        return f(n - 1)
    }
}
```

3. The latter two indexes in the three-index re-slice forms must both present.

```golang
type Config struct {
    Field []string
}

func _(c Config) {
    ...
    v := append(c.Field[:len(c.Field):len(c.Field)], "abc", "def")
    ...
}
```

4. 3-index slice form is verbose

5. some slice operations: [clone](https://github.com/golang/go/issues/45038) etc.

https://github.com/golang/go/issues/25638

### Simplicity vs. Less Performant

lazy value will improve performance, but increase complexity much

https://github.com/golang/go/issues/37739 

### making mas and slices builtin bring convenience, but also causes some unhappyness

slices and maps are not comparable:
* https://github.com/golang/go/issues/23725
* https://github.com/golang/go/issues/38377

### Interface brings much flexibility to Go, but it hurts performance.

It brings much difficulty to escape and inline analyzing and read-only parameter detection.

And it makes some hurdles in reading code sometime (using Golds may lower the hurdles much).

example: https://github.com/golang/go/issues/44808

### Programming with Go channels are flexible and enjoyable, but it is so enjoyable that some Go programmers would still like using channels to implement something even if channel is not the best solution for the job.

And many new gophers often overestimate their understanding of Go channels so that some racing code will be written when using channels.

### For consistency, Go uses `nil` as the zero values of many kinds of types, interfaces and non-interfaces. However the result of comparing nil interface and nil non-interface confuses many new gophers.

Some related proposals. (ToDo)

### Multi-value expressions and assignments make Go code less verbose, but also lead to [the complexity in expression evaluation order and the famous short variable declaration trap](Why Go supports multi value assignments and the influences of this decision).

And some core team members refuse to add some new features for the features need some adjustments on the parser code.

### Discard some features to ease Go programming but sometimes cause many inconveniences for lack of these features.

Immutable export package-level variables, so we must write a function to return the immutable values.
And the inconvenient way can't still solve all the problems.

Generic. Code generation is so ugly, k8s code base is typical negative example.

This also causes many small inconsistencies in Go (though Go is quite consistent in big view).

### The semicolon insertion rule ease the code parser implementation and unify code styles of different Go programmers, but many Go programmers think these rules limit their freedom.



### To ease code parser implementation, cyclic dependencies are disallowed, which makes standard packages too discrete so that even a simple Go program will import many standard packages.

On the other hand, this makes many custom packages huge. (Cyclic dependencies happen easily when the huge package is split into many easy-managed small packages.)

### Not support final exported values and provides a reason: final values are non-sense, no ones should change them.

But support directional channels. The inconsistency: sometimes using rules to avoid something happening, sometimes hoping programmers on their own initiative to avoid something happening.

### GC is a tradeoff.

convenient vs performance loss spike. 

* https://dgraph.io/blog/post/manual-memory-management-golang-jemalloc/ and cockroach/pepple
* https://github.com/golang/go/issues/42430
* https://github.com/golang/go/issues/39983

### Not support loop import like C++ and Java.

----
* ... (unfinished)