__(Note: the results of some benchmark might depends on different CPU models.)__

The results of some benchmark might surprise you.

Example 1:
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

Run the benchmarks, I got:
```
cpu: Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz
Benchmark_CopyStruct_3_fields-4   	   91976	     12509 ns/op
Benchmark_xxx-4                   	1000000000	         0.3925 ns/op
Benchmark_yyy-4                   	1000000000	         0.3975 ns/op
```

Nothing weird? Let's remove either of the `xxx` or `yyy` benchmark and run the other two again. I got:
```
cpu: Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz
Benchmark_CopyStruct_3_fields-4   	  182472	      6369 ns/op
Benchmark_xxx-4                   	1000000000	         0.3912 ns/op
```

Er!? Why causes the difference for the `CopyStruct_3_field` benchmark in the two runs?
I don't get it. The only reason I could think of is CPU cache.
