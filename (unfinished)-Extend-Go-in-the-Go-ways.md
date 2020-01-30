Now, `go` and `defer` are the only two directives, more are ok.

So,
```
check f()
```

is better than
```
check(f())
```

Need a super type concept. Types are values.
* to make type assertion and type switch less weird.
* to make `make` and `new` function not special.