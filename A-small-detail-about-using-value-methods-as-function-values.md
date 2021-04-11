```golang
package main

import r "reflect"

type (
	I interface{M() int}
	S struct {x int}
	V struct {*S}
)

func (s S) M() int {return s.x}

var (
	v = &V{&S{1}}
	i I = v

	// Here, the method will be promoted immediately. So vm <=> (*v.S).M
	vm = v.M
	// Here, im <=> v.M
	im = i.M 
	// Here, one more indirect.
	rm = r.ValueOf(&i).Elem().MethodByName("M").Interface().(func() int)
)

func main() {
	v.S = &S{9}
	*v = V{&S{2}}
	i = &V{&S{3}}
	println(vm(), im(), rm()) // 1 2 3
}
```

Note, the behaviors of this program might change later (or not).

Refs:
* https://github.com/golang/go/issues/32035
* https://github.com/golang/go/issues/32021
* Go 1.1 Function Calls https://docs.google.com/document/d/1bMwCey-gmqZVTpRax-ESeVuZGmjwbocYs1iHplK-cjo/pub

