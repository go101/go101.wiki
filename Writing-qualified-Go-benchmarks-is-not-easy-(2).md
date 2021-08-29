```
goos: linux
goarch: amd64
pkg: example.com
cpu: Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz

L1d cache:           32K
L1i cache:           32K
L2 cache:            256K
L3 cache:            3072K
```

Code 1:
```Go
package arrays

import "testing"

const N = 1 << 10

var r = make([]byte, N)
var s = make([]byte, N)

func init() {
	var n = 0
	for x := N >> 1; x > 0; x >>= 1 {
		n++
	}
	println("============= N = 1 <<", n)
}

func copy2(d, s []byte) {
	*(*[N]byte)(d) = *(*[N]byte)(s)
}

func Benchmark_Copy(b *testing.B) {
	for i := 0; i < b.N; i++ {
		copy(r, s)
	}
}

func Benchmark_Copy2(b *testing.B) {
	for i := 0; i < b.N; i++ {
		copy2(r, s)
	}
}
```

Benchmark results:
```
============= N = 1 << 3
Benchmark_Copy-4    	307289054	         3.859 ns/op
Benchmark_Copy2-4   	1000000000	         1.140 ns/op
============= N = 1 << 4
Benchmark_Copy-4    	278716825	         4.196 ns/op
Benchmark_Copy2-4   	1000000000	         1.144 ns/op
============= N = 1 << 5
Benchmark_Copy-4    	243209848	         4.561 ns/op
Benchmark_Copy2-4   	852655543	         1.397 ns/op
============= N = 1 << 6
Benchmark_Copy-4    	238323661	         4.941 ns/op
Benchmark_Copy2-4   	607145337	         1.963 ns/op
============= N = 1 << 7
Benchmark_Copy-4    	191057894	         6.093 ns/op
Benchmark_Copy2-4   	237992127	         5.070 ns/op
============= N = 1 << 8
Benchmark_Copy-4    	143230772	         7.931 ns/op
Benchmark_Copy2-4   	136904380	         8.611 ns/op
============= N = 1 << 9
Benchmark_Copy-4    	90361508	        12.99 ns/op
Benchmark_Copy2-4   	64860524	        15.52 ns/op
============= N = 1 << 10
Benchmark_Copy-4    	58347451	        19.27 ns/op
Benchmark_Copy2-4   	36206146	        29.15 ns/op
============= N = 1 << 11
Benchmark_Copy-4    	33852781	        32.04 ns/op
Benchmark_Copy2-4   	24412292	        48.25 ns/op
============= N = 1 << 12
Benchmark_Copy-4    	17771125	        60.35 ns/op
Benchmark_Copy2-4   	16151433	        69.07 ns/op
============= N = 1 << 13
Benchmark_Copy-4    	10766739	       105.0 ns/op
Benchmark_Copy2-4   	 9237463	       116.2 ns/op
============= N = 1 << 14
Benchmark_Copy-4    	 3964130	       285.5 ns/op
Benchmark_Copy2-4   	 4646456	       247.5 ns/op
============= N = 1 << 15
Benchmark_Copy-4    	  692235	      1580 ns/op
Benchmark_Copy2-4   	  708300	      1544 ns/op
============= N = 1 << 16
Benchmark_Copy-4    	  350407	      3167 ns/op
Benchmark_Copy2-4   	  365772	      3072 ns/op
============= N = 1 << 17
Benchmark_Copy-4    	  178909	      6314 ns/op
Benchmark_Copy2-4   	  183840	      6234 ns/op
============= N = 1 << 18
Benchmark_Copy-4    	   55940	     20741 ns/op
Benchmark_Copy2-4   	   73346	     14212 ns/op
============= N = 1 << 19
Benchmark_Copy-4    	   28227	     41710 ns/op
Benchmark_Copy2-4   	   34206	     34539 ns/op
============= N = 1 << 20
Benchmark_Copy-4    	   14760	     76836 ns/op
Benchmark_Copy2-4   	   16948	     68485 ns/op
============= N = 1 << 21
Benchmark_Copy-4    	    6390	    167592 ns/op
Benchmark_Copy2-4   	    5311	    189360 ns/op
============= N = 1 << 22
Benchmark_Copy-4    	    3724	    315876 ns/op
Benchmark_Copy2-4   	    3248	    357447 ns/op
```

Code 2:
```Go
package arrays

import "testing"

const N = 1 << 10

var rn [128][]byte
var sn [256][]byte

func init() {
	for i := range rn {
		rn[i] = make([]byte, N)
	}
	for i := range sn {
		sn[i] = make([]byte, N)
	}
	
	var n = 0
	for x := N >> 1; x > 0; x >>= 1 {
		n++
	}
	println("============= N = 1 <<", n)
}

func Benchmark_Copy(b *testing.B) {
	for i := 0; i < b.N; i++ {
		copy(rn[i&127], sn[i&255])
	}
}

func Benchmark_Copy2(b *testing.B) {
	for i := 0; i < b.N; i++ {
		*(*[N]byte)(rn[i&127]) = *(*[N]byte)(sn[i&255])
	}
}
```

Benchmark results:
```Go
============= N = 1 << 11
Benchmark_Copy-4    	33852781	        32.04 ns/op
Benchmark_Copy2-4   	24412292	        48.25 ns/op
============= N = 1 << 12
Benchmark_Copy-4    	17771125	        60.35 ns/op
Benchmark_Copy2-4   	16151433	        69.07 ns/op
============= N = 1 << 13
Benchmark_Copy-4    	10766739	       105.0 ns/op
Benchmark_Copy2-4   	 9237463	       116.2 ns/op
============= N = 1 << 14
Benchmark_Copy-4    	 3964130	       285.5 ns/op
Benchmark_Copy2-4   	 4646456	       247.5 ns/op
============= N = 1 << 15
Benchmark_Copy-4    	  692235	      1580 ns/op
Benchmark_Copy2-4   	  708300	      1544 ns/op
============= N = 1 << 16
Benchmark_Copy-4    	  350407	      3167 ns/op
Benchmark_Copy2-4   	  365772	      3072 ns/op
============= N = 1 << 17
Benchmark_Copy-4    	  178909	      6314 ns/op
Benchmark_Copy2-4   	  183840	      6234 ns/op
============= N = 1 << 18
Benchmark_Copy-4    	   55940	     20741 ns/op
Benchmark_Copy2-4   	   73346	     14212 ns/op
============= N = 1 << 19
Benchmark_Copy-4    	   28227	     41710 ns/op
Benchmark_Copy2-4   	   34206	     34539 ns/op
============= N = 1 << 20
Benchmark_Copy-4    	   14760	     76836 ns/op
Benchmark_Copy2-4   	   16948	     68485 ns/op
============= N = 1 << 21
Benchmark_Copy-4    	    6390	    167592 ns/op
Benchmark_Copy2-4   	    5311	    189360 ns/op
============= N = 1 << 22
Benchmark_Copy-4    	    3724	    315876 ns/op
Benchmark_Copy2-4   	    3248	    357447 ns/op
```

Code 3:
```Go
package arrays

import "testing"

const N = 1 << 22
const M = N - 1

var rn, rm [128][]byte
var sn, sm [256][]byte

func init() {
	for i := range rn {
		rn[i] = make([]byte, N)
	}
	for i := range sn {
		sn[i] = make([]byte, N)
	}
	for i := range rm {
		rm[i] = make([]byte, M)
	}
	for i := range sm {
		sm[i] = make([]byte, M)
	}
	
	var n = 0
	for x := N >> 1; x > 0; x >>= 1 {
		n++
	}
	println("============= N = 1 <<", n)
}

func Benchmark_Copy_n(b *testing.B) {
	for i := 0; i < b.N; i++ {
		copy(rn[i&127], sn[i&255])
	}
}

func Benchmark_Copy_m(b *testing.B) {
	for i := 0; i < b.N; i++ {
		copy(rm[i&127], sm[i&255])
	}
}

func Benchmark_Copy2_n(b *testing.B) {
	for i := 0; i < b.N; i++ {
		*(*[N]byte)(rn[i&127]) = *(*[N]byte)(sn[i&255])
	}
}

func Benchmark_Copy2_m(b *testing.B) {
	for i := 0; i < b.N; i++ {
		*(*[M]byte)(rm[i&127]) = *(*[M]byte)(sm[i&255])
	}
}
```

Benchmark results:
```
============= N = 1 << 14
Benchmark_Copy_n-4    	  428595	      2354 ns/op
Benchmark_Copy_m-4    	  551706	      2325 ns/op
Benchmark_Copy2_n-4   	  675447	      1807 ns/op
Benchmark_Copy2_m-4   	  568669	      2110 ns/op
============= N = 1 << 15
Benchmark_Copy_n-4    	  219590	      5174 ns/op
Benchmark_Copy_m-4    	  221893	      5572 ns/op
Benchmark_Copy2_n-4   	  297558	      4280 ns/op
Benchmark_Copy2_m-4   	  212109	      4803 ns/op
============= N = 1 << 16
Benchmark_Copy_n-4    	  100502	     11172 ns/op
Benchmark_Copy_m-4    	   93350	     11114 ns/op
Benchmark_Copy2_n-4   	  149019	      6897 ns/op
Benchmark_Copy2_m-4   	  158215	      8176 ns/op
============= N = 1 << 17
Benchmark_Copy_n-4    	   56467	     21956 ns/op
Benchmark_Copy_m-4    	   51625	     21333 ns/op
Benchmark_Copy2_n-4   	   89604	     11625 ns/op
Benchmark_Copy2_m-4   	   78048	     13544 ns/op
============= N = 1 << 18
Benchmark_Copy_n-4    	   26016	     44395 ns/op
Benchmark_Copy_m-4    	   26002	     45291 ns/op
Benchmark_Copy2_n-4   	   48373	     23375 ns/op
Benchmark_Copy2_m-4   	   37992	     26954 ns/op
============= N = 1 << 19
Benchmark_Copy_n-4    	   13270	     87092 ns/op
Benchmark_Copy_m-4    	   13975	     90640 ns/op
Benchmark_Copy2_n-4   	   25214	     43835 ns/op
Benchmark_Copy2_m-4   	   21451	     53059 ns/op
============= N = 1 << 20
Benchmark_Copy_n-4    	   14474	     82317 ns/op
Benchmark_Copy_m-4    	    7155	    178779 ns/op
Benchmark_Copy2_n-4   	   13558	     94638 ns/op
Benchmark_Copy2_m-4   	    9957	    114371 ns/op
============= N = 1 << 20
Benchmark_Copy_n-4    	   14388	     80484 ns/op
Benchmark_Copy_m-4    	    6687	    180851 ns/op
Benchmark_Copy2_n-4   	   12843	     88773 ns/op
Benchmark_Copy2_m-4   	    9808	    110755 ns/op
============= N = 1 << 21
Benchmark_Copy_n-4    	    7220	    153665 ns/op
Benchmark_Copy_m-4    	    7030	    152346 ns/op
Benchmark_Copy2_n-4   	    6622	    182537 ns/op
Benchmark_Copy2_m-4   	    5450	    208526 ns/op
============= N = 1 << 22
Benchmark_Copy_n-4    	    3416	    318973 ns/op
Benchmark_Copy_m-4    	    3512	    324593 ns/op
Benchmark_Copy2_n-4   	    3116	    366616 ns/op
Benchmark_Copy2_m-4   	    2745	    435371 ns/op
```