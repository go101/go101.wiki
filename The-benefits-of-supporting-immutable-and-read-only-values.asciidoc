
### Better security and more serious

Changing most exported package-level variables as immutable values makes Go programs more secure and makes Go code look more serious. (Variables means modification, they are not suitable to represent immutable values. Using variables to represent values which should not be modified is non-serious.)

```golang
const ErrNotFound = errors.New("not found")
```
is better than
```golang
var ErrNotFound = errors.New("not found")
```

### Better self-explained code and improve API quality

For example, implementations of the `io.Writer.Write(d []byte) error` methods should not modify the underlying bytes the inputted arguments. But now no rules in Go can prevent this from happening. Read-only parameters is a rescue.

```golang
type Writer interface {
    Write([]byte:readonly) error
}
```
is better than
```golang
type Writer interface {
    Write([]byte) error
}
```

### Avoid duplicated similar functions/methods for `string` and `[]byte` parameters.

Now, many functions in the `strings` and `bytes` standard package have similar functionalities and implementations. It is unnecessary to maintain two similar versions in the two packages for many of these functions.

For example, the following function accepts both string and byte slice arguments.
```golang
func Index(s, sep []byte:readonly) int
```

### Immutable and read-only values provide compiler/runtime more optimization chances

* no needs to duplicate the underlying bytes in some conversions between strings and byte slices.
* more BCE (bound check eliminate) chances. 

### References:
* https://docs.google.com/document/d/1-NzIYu0qnnsshMBpMPmuO21qd8unlimHgKjRD9qwp2A
* https://github.com/romshark/Go-1-2-Proposal---Immutability#12-benefits
* https://github.com/golang/go/issues/22876
* https://github.com/go101/immutable-value-proposal/blob/master/README-v9.a.md#rationales




