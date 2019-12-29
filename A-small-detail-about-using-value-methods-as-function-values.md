```golang
package main

import (
	"fmt"
	"reflect"
)

type S struct {
	X int
}

func (s S) M() int {
	return s.X
}

type T struct {
	*S
}

type I interface {
	M() int
}

func bar() int {
	var v = &T{&S{X: 123}}
	f := v.M
	v.S = &S{X: 789}
	return f()
}

func egg() int {
	var v = &T{&S{X: 123}}
	f := reflect.ValueOf(v).MethodByName("M").Interface().(func() int)
	v.S = &S{X: 789}
	return f()
}


func foo() int {
	var v = &T{&S{X: 123}}
	var i I = v
	f := i.M
	v.S = &S{X: 789}
	return f()
}

func main() {
	fmt.Println(bar()) // 123
	fmt.Println(egg()) // 789
	fmt.Println(foo()) // 789
}
```

Refs:
* https://github.com/golang/go/issues/32035
* https://github.com/golang/go/issues/32021

