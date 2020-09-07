There are [some slice tricks in official Go wiki](https://github.com/golang/go/wiki/SliceTricks), some of them look simple but not always efficient. If you do care about the efficiency, you need to know the capacities of the manipulated slices.

Case 1: append one element then never append anymore. If you know the capacity is not sufficient, then use make+copy+assign, which is more efficient than using append.
```golang
package main

import  "testing"

func pushA(s []int, v int) []int {
	return append(s, v)
}

func pushB(s []int, v int) []int {
	if n := len(s); n < cap(s) {
		s = s[:n+1]
		s[n] = v
		return s
	} else {
		s2 := make([]int, n+1)
		copy(s2, s)
		s2[n] = v
		return s2
	}
}

const N = 1024
var x = make([]int, N)
var y = make([]int, N)
var x2, y2 []int

func init() {
	println(cap(pushA(x, 1)), cap(pushB(x, 1)))
}

func Benchmark_PushA(b *testing.B) {
	for i := 0; i < b.N; i++ {
		x2 = pushA(x, 1)
	}
}

func Benchmark_PushB(b *testing.B) {
	for i := 0; i < b.N; i++ {
		y2 = pushB(y, 1)
	}
}

/*
$ go test -bench=.
1280 1025
goos: linux
goarch: amd64
Benchmark_PushA-4   	  321700	      3308 ns/op
Benchmark_PushB-4   	  450408	      2731 ns/op
*/
```


