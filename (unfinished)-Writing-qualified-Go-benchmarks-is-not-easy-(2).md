A small value change causes big change benchmark result changes:

```Go
package allocate

import "testing"
import "math/rand"
import "time"

var M = 16385
var H = 16384
var W = 16384
var k = M/2
var xm, xh, xw []byte

func init() {
	rand.Seed(time.Now().UnixNano())
	xm = make([]byte, M)
	xh = make([]byte, H)
	xw = make([]byte, W)
	init := func(s []byte) {
		for i := range s {
			s[i] = byte(rand.Intn(256))
		}
	}
	init(xm)
	init(xh)
	init(xw)
	
	insert := func(s1, s2 []byte) {
		a := Insert(s1, k, s2)
		b := Insert2(s1, k, s2)
		if len(a) != len(b) {
			panic("len(a) != len(b)")
		}
		for i, v := range a {
			if v != b[i] {
				panic("a[i] != b[i]")
			}
		}
	}
	insert(xm, xw)
	insert(xh, xw)
}

func Insert(s []byte, k int, vs []byte) []byte {
	s2 := make([]byte, len(s) + len(vs))
	copy(s2, s[:k])
	copy(s2[k:], vs)
	copy(s2[k+len(vs):], s[k:])
	return s2
}

func Insert2(s []byte, k int, vs []byte) []byte {
	a, b, c := s[:k], vs, s[k:]
	s2 := make([]byte, len(a) + len(b) + len(c))
	copy(s2, a)
	copy(s2[len(a):], b)
	copy(s2[len(a)+len(b):], c)
	return s2
}

var r [128][]byte

func Benchmark_Insert(b *testing.B) {
	for i := 0; i < b.N; i++ {
		r[i&127] = Insert(xm, k, xw)
	}
}

func Benchmark_Insertb(b *testing.B) {
	for i := 0; i < b.N; i++ {
		r[i&127] = Insert(xh, k, xw)
	}
}

func Benchmark_Insert2(b *testing.B) {
	for i := 0; i < b.N; i++ {
		r[i&127] = Insert2(xm, k, xw)
	}
}

func Benchmark_Insert2b(b *testing.B) {
	for i := 0; i < b.N; i++ {
		r[i&127] = Insert2(xh, k, xw)
	}
}
```

The benchmark results:
```
goos: linux
goarch: amd64
cpu: Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz
Benchmark_Insert-4     	  386293	      9490 ns/op
Benchmark_Insertb-4    	  383284	      8346 ns/op
Benchmark_Insert2-4    	  409016	      7791 ns/op
Benchmark_Insert2b-4   	  386398	      8697 ns/op
```

Which function is more efficient on earth? `Insert` or `Insert2`? Hard to get a conclusion.