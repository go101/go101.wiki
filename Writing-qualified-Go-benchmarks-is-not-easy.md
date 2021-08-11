**_(Note: the results of some benchmark might depends on different CPU models and compiler versions. So the behaviors described here might be not the same on your machine.)_**

(Note, the following results are produced by `go version go1.17beta1 linux/amd64`, some of them have changed since `go version go1.17rc1 linux/amd64`.

The results of some benchmarks might surprise you.

An example:
```Go
package foo

import "testing"

const N = 8192

var struct3_0 struct{ a, b, c int }

func Benchmark_CopyStruct_3_fields(b *testing.B) {
	var struct3_1 struct{ a, b, c int }
	for i := 0; i < b.N; i++ {
		for range [N]struct{}{} {
			struct3_0 = struct3_1
		}
	}
}

func Benchmark_xxx(b *testing.B) {
	for i := 0; i < b.N; i++ {
	}
}

func Benchmark_yyy(b *testing.B) {
	for i := 0; i < b.N; i++ {
	}
}
```

Run the benchmarks, I got (goos: linux, goarch: amd64):
```
cpu: Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz
Benchmark_CopyStruct_3_fields-4   	   91976	     12509 ns/op
Benchmark_xxx-4                   	1000000000	         0.3925 ns/op
Benchmark_yyy-4                   	1000000000	         0.3975 ns/op
```

Looks nothing weird. Let's remove either of the `xxx` or `yyy` benchmark and run the other two again. I got:
```
cpu: Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz
Benchmark_CopyStruct_3_fields-4   	  182472	      6369 ns/op
Benchmark_xxx-4                   	1000000000	         0.3912 ns/op
```

Er!? What causes the difference for the `CopyStruct_3_field` benchmark in the two runs?
I don't get it. The only possible reasons I could think of are [CPU cache](https://perf.wiki.kernel.org/index.php/Tutorial), [memory alignment](https://danluu.com/3c-conflict/), [branch prediction and loop alignment](https://leveluppp.ghost.io/benchmarks-in-go-can-be-surprising/) which [I haven't understood much](https://nibblestew.blogspot.com/2021/02/why-most-programming-language.html) yet).

Let's change the line
```
	var struct3_1 struct{ a, b, c int }
```

to
```
	var struct3_1 = struct{ a, b, c int }{c: 1}
``` 

And run the benchmarks again, with or without the `yyy` benchmark, it is found that the result of `CopyStruct_3_fields` becomes constantly about
```
Benchmark_CopyStruct_3_fields-4   	  176892	      6355 ns/op
```

Viva! We removed the surprise in the benchmark results successfully!

But really? Wait a moment. Let's modify the code more:
```Go
package foo

import "testing"

const N = 8192

var struct3_0 struct{ a, b, c int }

func Benchmark_CopyStruct_3_fields_a(b *testing.B) {
	var struct3_1 = struct{ a, b, c int }{a: 1}
	for i := 0; i < b.N; i++ {
		for range [N]struct{}{} {
			struct3_0 = struct3_1
		}
	}
}

func Benchmark_CopyStruct_3_fields_b(b *testing.B) {
	var struct3_1 = struct{ a, b, c int }{b: 1}
	for i := 0; i < b.N; i++ {
		for range [N]struct{}{} {
			struct3_0 = struct3_1
		}
	}
}

func Benchmark_CopyStruct_3_fields_c(b *testing.B) {
	var struct3_1 = struct{ a, b, c int }{c: 1}
	for i := 0; i < b.N; i++ {
		for range [N]struct{}{} {
			struct3_0 = struct3_1
		}
	}
}
```

Run it, the result:
```
cpu: Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz
Benchmark_CopyStruct_3_fields_a-4   	   93795	     13317 ns/op
Benchmark_CopyStruct_3_fields_b-4   	  121293	      9249 ns/op
Benchmark_CopyStruct_3_fields_c-4   	  183008	      6146 ns/op
```

WTF! We just initialize different fields of `struct3_1`, then the performance differences are so large?!
(BTW, if the `CopyStruct_3_fields_c` benchmark is removed, then the same behavior happens as before for benchmark `CopyStruct_3_fields_a`.)

Okay, the last attempt:
```Go
package foo

import "testing"

const N = 8192

var struct3_0_a [N]struct{ a, b, c int }
func Benchmark_CopyStruct_3_fields_a(b *testing.B) {
	var struct3_1 = struct{ a, b, c int }{a: 1}
	for i := 0; i < b.N; i++ {
		for k := range struct3_0_a {
			struct3_0_a[k] = struct3_1
		}
	}
}

var struct3_0_b [N]struct{ a, b, c int }
func Benchmark_CopyStruct_3_fields_b(b *testing.B) {
	var struct3_1 = struct{ a, b, c int }{b: 1}
	for i := 0; i < b.N; i++ {
		for k := range struct3_0_b {
			struct3_0_b[k] = struct3_1
		}
	}
}

var struct3_0_c [N]struct{ a, b, c int }
func Benchmark_CopyStruct_3_fields_c(b *testing.B) {
	var struct3_1 = struct{ a, b, c int }{c: 1}
	for i := 0; i < b.N; i++ {
		for k := range struct3_0_c {
			struct3_0_c[k] = struct3_1
		}
	}
}
```

Run it, the result:
```
cpu: Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz
Benchmark_CopyStruct_3_fields_a-4   	  105168	     10928 ns/op
Benchmark_CopyStruct_3_fields_b-4   	  110257	     10881 ns/op
Benchmark_CopyStruct_3_fields_c-4   	  107017	     10987 ns/op
```

Finally, all looks normal now. I verified the benchmarks will not interfere with each other now (removing any will not affect the results).

So it looks we should not use a single destination variable in benchmarks. Let's apply the principle to the initial code:
```Go
package foo

import "testing"

const N = 8192

var struct3_0 [N]struct{ a, b, c int }
func Benchmark_CopyStruct_3_fields(b *testing.B) {
	var struct3_1 struct{ a, b, c int }
	for i := 0; i < b.N; i++ {
		for k := range struct3_0 {
			struct3_0[k] = struct3_1
		}
	}
}

func Benchmark_xxx(b *testing.B) {
	for i := 0; i < b.N; i++ {
	}
}

func Benchmark_yyy(b *testing.B) {
	for i := 0; i < b.N; i++ {
	}
}
```

I have verified that the `xxx` and `yyy` dummy benchmarks have no impacts on the `Benchmark_CopyStruct_3_fields` benchmark now.

