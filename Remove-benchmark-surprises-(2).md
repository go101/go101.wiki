**_(Note: the surprise is [not presented on some CPU models](https://groups.google.com/g/golang-nuts/c/qSeTnOR00yI/m/ztVHz37ZDQAJ).)_**

Here is the code to compare two filter functions.
```Go
package filters

import "testing"
import "math/rand"
import "time"

var now = time.Now().UnixNano()

func init() {
	s3 := Filter3(buildOrginalData())
	s4 := Filter4(buildOrginalData())
	if len(s3) != len(s4) {
		panic("len(s3) != len(s4)")
	}
	for i := range s3 {
		if s3[i] != s4[i] {
			panic("s3 != s4")
		}
	}
}

func buildOrginalData() []int {
	rand.Seed(now)
	s := make([]int, 1024)
	for i := range s {
		s[i] = rand.Int()
	}
	return s
}

func check(v int) bool {
	return v%2 == 0
}

// Lose elements.
func Filter3(data []int) []int {
	var k = 0
	for _, v := range data {
		if check(v) {
			data[k] = v
			k++
		}
	}
	return data[:k]
}

// Keep all elements.
func Filter4(data []int) []int {
	var k = 0
	for i, v := range data {
		if check(v) {
			data[i] = data[k]
			data[k] = v
			k++
		}
	}
	return data[:k]
}

func BenchmarkFilter3(b *testing.B) {
	data := buildOrginalData()
	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		_ = Filter3(data)
	}
}

func BenchmarkFilter4(b *testing.B) {
	data := buildOrginalData()
	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		_ = Filter4(data)
	}
}
```

In theory, the function `Filter3` should consume less time than the function `Filter4`,
because the function `Filter4` has one more statement: `data[i] = data[k]`.
However, the benchmark results show the inverse:
```
$ go test -bench=. -benchtime=3s
goos: linux
goarch: amd64
pkg: go101.org/benchmarks/filters
cpu: Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz
BenchmarkFilter3-4   	 1000000	      1095 ns/op
BenchmarkFilter4-4   	 1297081	       892.8 ns/op
```

Surprising? Surely. Is it because the generated machine code for the function `Filter4` is more performant?
Not at all. Two more `MOVQ` instructions are generated for function `Filter4` than function `Filter3`.

```
$ go test -gcflags=-S .
(...)

"".Filter3 STEXT nosplit size=105 args=0x18 locals=0x18 funcid=0x0
	0x0000 00000 (filters_test.go:31)	TEXT	"".Filter3(SB), NOSPLIT|ABIInternal, $24-24
(...)
	0x0034 00052 (filters_test.go:35)	MOVQ	DI, (AX)(SI*8)
	0x0038 00056 (filters_test.go:36)	INCQ	SI
(...)

"".Filter4 STEXT nosplit size=113 args=0x18 locals=0x18 funcid=0x0
	0x0000 00000 (filters_test.go:43)	TEXT	"".Filter4(SB), NOSPLIT|ABIInternal, $24-24
(...)
	0x0034 00052 (filters_test.go:47)	MOVQ	(AX)(SI*8), R8
	0x0038 00056 (filters_test.go:47)	MOVQ	R8, (AX)(DX*8)
	0x003c 00060 (filters_test.go:48)	MOVQ	DI, (AX)(SI*8)
	0x0040 00064 (filters_test.go:49)	INCQ	SI
(...)
```

I don't know what is the reason for the surprising results. I could only guess the cause is related to CPU cache alike things.

----

It is found that the test file is not written correctly.
The filtered data should be reset in each loop.
The corrected one:
```Go
package filters

import "testing"
import "math/rand"
import "time"

var now = time.Now().UnixNano()

func init() {
	s3 := Filter3(buildOrginalData())
	s4 := Filter4(buildOrginalData())
	if len(s3) != len(s4) {
		panic("len(s3) != len(s4)")
	}
	for i := range s3 {
		if s3[i] != s4[i] {
			panic("s3 != s4")
		}
	}
}

func buildOrginalData() []int {
	rand.Seed(now)
	s := make([]int, 1024)
	for i := range s {
		s[i] = rand.Int()
	}
	return s
}

func check(v int) bool {
	return v%2 == 0
}

// Lose elements.
func Filter3(data []int) []int {
	var k = 0
	for _, v := range data {
		if check(v) {
			data[k] = v
			k++
		}
	}
	return data[:k]
}

// Keep all elements.
func Filter4(data []int) []int {
	var k = 0
	for i, v := range data {
		if check(v) {
			data[i] = data[k]
			data[k] = v
			k++
		}
	}
	return data[:k]
}

func BenchmarkFilter3(b *testing.B) {
	data := buildOrginalData()
	data2 := make([]int, len(data))
	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		copy(data2, data)
		_ = Filter3(data2)
	}
}

func BenchmarkFilter4(b *testing.B) {
	data := buildOrginalData()
	data2 := make([]int, len(data))
	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		copy(data2, data)
		_ = Filter4(data2)
	}
}
```

The benchmark results:
```
BenchmarkFilter3-4   	  951205	      1159 ns/op
BenchmarkFilter4-4   	  804158	      1455 ns/op
```

No surprises here. ;D