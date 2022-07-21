For the standard Go compiler, the following cases will cause run-time recoverable panics (some of them might be compiler dependent):
* An interger value is divided by zero.
* Nil dereference:
  * Nil pointer dereference, including 
    * [evaluating promoted value-receiver methods on nil embedded pointer fields](https://github.com/golang/go/issues/32021) (this behavior might be changed later, or not).
    * [calling a promoted value-receiver methods corresponding to a nil embedded pointer field on an interface value](https://github.com/golang/go/issues/32035).
  * Nil slice indexing.
  * Add entries to nil maps.
  * Calling nil function values (not as goroutine start functions).
  * Access methods of nil interface values.
* Index out of range.
  * Index out of range when indexing array/slice elements.
  * Index out of range when deriving slices from arrays/slices.
* Create slices with too large capacities.
* Type assertion failed but only one return result is presented.
* Comparing interface values with the same incomparable dynamic type.
* Using interface value with incomparable dynamic types as map keys.
* Sending values to or closing closed channels.
* On 32-bit OS, applying 64 bit atomic operations on non-8-bytes aligned words (by using the `[Load|Store|Swap][I|Ui]nt64`functions).
* (Since Go Toolchain 1.14,) [when `-gcflags=all=-d=checkptr` compiler dynamic analysis option is used,
  many incorrect unsafe pointer uses will be detected at run time](https://github.com/golang/go/issues/22218).
  Such incorrect uses causes panics.
* ... (more? Welcome everybody to improve this list.)

Crash cases, or fatal unrecoverable errors (some of them might be compiler dependent):
* Using nil function values as goroutine start functions.
* Stack overflow (dead loop, etc).
* Out of memory when allocating memory.
* Segmentation violation (generally by using `unsafe.Pointer` wrongly).
* Concurrent map read and map write detected.
* Unlock an unlocked mutex.
* All goroutines are asleep - deadlock!
* A goroutine exceeds the MaxStack limit while growing its stack.
* Modify immutable memory zone (mainly through unsafe ways. See the last example below.).
* When [data race detector](https://golang.org/doc/articles/race_detector.html)
  compiler dynamic analysis option is used, many data race cases will be detected at run time.
  Once a data race is detected, program crashes.
* Set finalizer for an address twice.
* No goroutines (main called runtime.Goexit) - deadlock!


An example for the last crash case:
```golang
package main

import (
	"runtime"
	"time"
)

func main() {
	go func() {
		time.Sleep(time.Second)
	}()
	
	runtime.Goexit()
}
```

An example of modifying immutable memory zone:
```golang
package main

import (
	"fmt"
	"strings"
	"unsafe"
)
var _ = strings.Join

type SliceHeader struct {
	Data unsafe.Pointer
	Len  int
	Cap  int
}

type StringHeader struct {
	Data unsafe.Pointer
	Len  int
}

func String2ByteSlice(str string) (bs []byte) {
	strHdr := (*StringHeader)(unsafe.Pointer(&str))
	sliceHdr := (*SliceHeader)(unsafe.Pointer(&bs))
	sliceHdr.Data = strHdr.Data
	sliceHdr.Len = strHdr.Len
	sliceHdr.Cap = strHdr.Len

	return
}

//var Golang = strings.Join([]string{"Go", "lang"}, "") // not cause panicking
var Golang = "Golang"                                   // causes panicking

func main() {
	var goland = String2ByteSlice(Golang)
	goland[5] = 'd' // fatal error: unexpected fault address
	fmt.Printf("%s\n", goland)
}
```
