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
var r [128][N]byte
var s = make([]byte, N)

func init() {
	var n = 0
	for x := N >> 1; x > 0; x >>= 1 {
		n++
	}
	println("============= N = 1 <<", n)
}

func Benchmark_CopyClone(b *testing.B) {
	for i := 0; i < b.N; i++ {
		copy(r[i&127][:], s)
	}
}

func Benchmark_ConvertClone(b *testing.B) {
	for i := 0; i < b.N; i++ {
		r[i&127] = *(*[N]byte)(s)
	}
}
```

Benchmark results:
```Go
============= N = 1 << 3
Benchmark_CopyClone-4      	280806273	         4.260 ns/op
Benchmark_ConvertClone-4   	1000000000	         1.010 ns/op
============= N = 1 << 4
Benchmark_CopyClone-4      	248275342	         4.514 ns/op
Benchmark_ConvertClone-4   	1000000000	         1.146 ns/op
============= N = 1 << 5
Benchmark_CopyClone-4      	253000100	         4.641 ns/op
Benchmark_ConvertClone-4   	781174644	         1.517 ns/op
============= N = 1 << 6
Benchmark_CopyClone-4      	223017984	         5.277 ns/op
Benchmark_ConvertClone-4   	580634124	         2.014 ns/op
============= N = 1 << 7
Benchmark_CopyClone-4      	192672502	         6.103 ns/op
Benchmark_ConvertClone-4   	225550989	         5.318 ns/op
============= N = 1 << 8
Benchmark_CopyClone-4      	135170872	         8.795 ns/op
Benchmark_ConvertClone-4   	134291156	         9.144 ns/op
============= N = 1 << 9
Benchmark_CopyClone-4      	47264134	        22.50 ns/op
Benchmark_ConvertClone-4   	52632157	        21.35 ns/op
============= N = 1 << 10
Benchmark_CopyClone-4      	28834956	        39.58 ns/op
Benchmark_ConvertClone-4   	28273344	        40.80 ns/op
============= N = 1 << 11
Benchmark_CopyClone-4      	11537875	        97.25 ns/op
Benchmark_ConvertClone-4   	11654025	        98.26 ns/op
============= N = 1 << 12
Benchmark_CopyClone-4      	 5157608	       228.7 ns/op
Benchmark_ConvertClone-4   	 6429177	       181.9 ns/op
============= N = 1 << 13
Benchmark_CopyClone-4      	 2653743	       440.7 ns/op
Benchmark_ConvertClone-4   	 3460558	       348.2 ns/op
============= N = 1 << 14
Benchmark_CopyClone-4      	 1278846	       889.1 ns/op
Benchmark_ConvertClone-4   	 1738795	       666.1 ns/op
============= N = 1 << 15
Benchmark_CopyClone-4      	  345087	      3082 ns/op
Benchmark_ConvertClone-4   	  637594	      1903 ns/op
============= N = 1 << 16
Benchmark_CopyClone-4      	  151293	      7044 ns/op
Benchmark_ConvertClone-4   	  256551	      4134 ns/op
============= N = 1 << 17
Benchmark_CopyClone-4      	   74962	     15266 ns/op
Benchmark_ConvertClone-4   	  131971	      8676 ns/op
============= N = 1 << 18
Benchmark_CopyClone-4      	   33540	     34701 ns/op
Benchmark_ConvertClone-4   	   63846	     18164 ns/op
============= N = 1 << 19
Benchmark_CopyClone-4      	   17342	     64960 ns/op
Benchmark_ConvertClone-4   	   26374	     44506 ns/op
============= N = 1 << 20
Benchmark_CopyClone-4      	   15128	     77026 ns/op
Benchmark_ConvertClone-4   	   14023	     89670 ns/op
============= N = 1 << 21
Benchmark_CopyClone-4      	    6922	    154174 ns/op
Benchmark_ConvertClone-4   	    6643	    183784 ns/op
============= N = 1 << 22
Benchmark_CopyClone-4      	    2870	    366225 ns/op
Benchmark_ConvertClone-4   	    2406	    523446 ns/op
```