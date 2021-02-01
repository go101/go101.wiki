The current official Go toolchain doesn't provide a mechanism to specify the minimum Go toolchain version required by a package. Here, what I mean is, if the maintainers of a package decide that one of their package should not be compiled by old versions of the official Go compiler, there is not a formal way to do this. (The `go 1.N` directive in the `go.mod` file [doesn't help](https://github.com/golang/go/issues/30791) at this point, because its effect is the same as the `-gcflags="-lang=go1.N"` build option. And the `// +build go1.N` build constraint is used to specify the minimum Go toolchain version for compilers to select which source files will be compiled.)

This might be not a common feature needed frequently in Go programming, but sometimes it is really needed. Then how to specify the minimum Go version required by a package? It is easy. In the package, we can deliberately import some new packages or use some new exported identifiers introduced in the minimum Go version (if this hasn't been done). 

For example, `switch` (a package requires it must be compiled with the minimum Go toolchain version)`{`
* `case` 1.16`:` then the package can import `io/fs` or `embed` package, or it can use the `archive/zip.Reader.Open` method, `flag.Func`/`log.Default` function, etc.
* `case` 1.15`:` then the package can use `sync.(*Map).LoadAndDelete`/`time.(*Ticker).Reset` method, or `bufio.ErrBadReadCount` variable, etc.

`}`

Ref:
* https://github.com/golang/proposal/blob/master/design/28221-go2-transitions.md#proposal-go-2-transition

We can find the new packages and new exported identifiers from the corresponding Go release notes.
