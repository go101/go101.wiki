### Directives

Now, `go` and `defer` are the only two directives, more are ok.

So,
```
check f()
```

is better than
```
check(f())
```

More directives:
* `assert`
* `goexit`
* ...

In fact, `panic` should be also a directive instead of a function.

### Super types

Need a super type concept. Types are values.
* to make type assertion and type switch less weird.
* to make `make` and `new` function not special.

maybe, the macro concept is needed, to delay evaluate some expressions.

### Generic type denotations


Are built-in generic types design arbitrary?

`map[K]V`, `chan V`, `slice[]V`, `array[N]V`: all are `kind[type2]type1` forms.