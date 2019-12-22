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
* Type assertion failed but only one return result is presented.
* Comparing interface values with the same incomparable dynamic type.
* Using interface value with incomparable dynamic types as map keys.
* Sending values to or closing closed channels.
* On 32-bit OS, applying 64 bit atomic operations on non-8-bytes aligned words.
* ... (more? Welcome everybody to improve this list.)

Crash cases, or fatal unrecoverable errors (some of them might be compiler dependent):
* Using nil function values as goroutine start functions.
* Stack overflow (dead loop, etc).
* Out of memory when allocating memory.
* Segmentation violation (generally by using `unsafe.Pointer` wrongly).
* Concurrent map read and map write detected.
* All goroutines are asleep - deadlock!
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
