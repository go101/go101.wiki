https://twitter.com/go100and1/status/1581936784585261057

f0 and g0 both compile.

```Go
  func f0() int {
    return int((float32(0.02) - 0.01) * 100)
  }

  func g0() int {
    return int((float64(0.02) - 0.01) * 100)
  }
```

f1 compiles, g1 doesn't.

```Go
  func f1() int {
    return int((float32(0.03) - 0.02) * 100)
  }

  func g1() int {
    return int((float64(0.03) - 0.02) * 100)
  }
```

f2 fails to compile, g2 compiles.

```Go
  func f2() int {
    return int((float32(0.06) - 0.01) * 100)
  }

  func g2() int {
    return int((float64(0.06) - 0.01) * 100)
  }
```

Why, see the outputs:

```Go
package main

import "fmt"

func main() {
	fmt.Printf("%.32f \n", (float32(0.02) - 0.01) * 100)
	fmt.Printf("%.32f \n", (float64(0.02) - 0.01) * 100)
	
	fmt.Printf("%.32f \n", (float32(0.03) - 0.02) * 100)
	fmt.Printf("%.32f \n", (float64(0.03) - 0.02) * 100)
	
	fmt.Printf("%.32f \n", (float32(0.06) - 0.01) * 100)
	fmt.Printf("%.32f \n", (float64(0.06) - 0.01) * 100)
}
```

Outputs:
```
1.00000000000000000000000000000000 
1.00000000000000000000000000000000 

1.00000000000000000000000000000000 
0.99999999999999988897769753748435 

4.99999952316284179687500000000000 
5.00000000000000000000000000000000
```

More:
```Go
package main

import "fmt"

const A = (float64(0.09) - 0.08) * 100
const B = (float32(0.09) - 0.08) * 100

const C = (float64(0.13) - 0.12) * 100
const D = (float32(0.13) - 0.12) * 100

func main() {
	fmt.Println(A > 1, B > 1)
	fmt.Printf("%.32f \n", A)
	fmt.Printf("%.32f \n", B)
	fmt.Println(C > 1, D > 1)
	fmt.Printf("%.32f \n", C)
	fmt.Printf("%.32f \n", D)
}
```

And untype constants, ...

And variables, ...

More compile-time evaluation vs run-time evaluation ...