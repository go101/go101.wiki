(This post is moved here per @ianlancetaylor's suggestion.)

I like this proposal and I made a proposal which specifies more detailed rules for all kinds of operations and provides a possible implementation.

The following proposal should keep compatibility if it re-uses the `const` keyword instead of using a new keyword `final`.

_(The following is moved from https://github.com/golang/go/issues/36528)_

=====================

The main intention of this proposal is to let Go support package-level immutable values of any composite types, though local immutable values are also supported.

A new keyword `final` is introduced to declare final values. (Maybe we can re-use the `const` keyword. Both choices have their respective benefits and drawbacks.)

Basic values can't be declared as final values (they can be declared as constants already), though basic values might be presented as immutable elements of some composite values. (So maybe it is not bad to re-use the `const` keyword to declare final composite values.)

Final values can't be modified and should not be taken addresses. Taking addresses of final values doesn't compile or panics at run time.

The value referenced by a pointer, whether the pointer is final or not, is always modifiable.

If a final value is bound with a literal in its declaration, all the values presenting as sub-literals in the bound literal are also final values, **except the composite literals being taken addresses, either explicitly or implicitly.** (See below for examples.)

For convenience, final values can be assigned to variables, so that final values can be passed as function arguments.

Some modifications of final values can be detected at compile time, some others can only be detected at run time. Compile-time modifications of final values don't compile. Run-time modifications of final values cause panics (unrecoverable panics are recommended).

The modifications to final array elements and final struct fields can be detected and rejected at compile time.

The modifications to directly declared finals (the values bound to identifiers) can be detected and rejected at compile time.

The elements of final slices and maps might be final or not, depends on whether or not the elements are presented in the literals bound to declared final values. The elements of a slice or map, whether or not the slice or map is final, must be either all immutable (final) or all mutable (variable).

The elements of a slice derived from final arrays or a ~~final~~ slice whose elements are finals are also finals.

The memory blocks allocated for final elements of ~~final~~ slices and maps (and final arrays) will be tagged as immutable. An additional run-time condition check is needed when modifying slice/map elements or taking addresses of  slice elements. The additional check will not cause an obvious efficiency loss for map element modifications ~~(and address taking)~~, but might cause a small but non-ignorable efficiency loss (about 25% more overhead) for slice elements modifications (and address taking). This is a drawback of this proposal,

Example:
```golang
var s = []int{1, 2, 3}

func _() {
	//===== slice
	final x = [][]int{
		s, 
		[]int{7, 8, 9},
	}
	
	x[0] = nil   // panic
	x[0][0] = 5  // ok, elements of x[0] are mutable
	x[1][0] = 6  // panic, elements of x[1] are immutable
	_ = &x[1][0] // panic
	x = nil      // not compile
	
	x2 := x       // ok, x2 is a variable.
	x2[0][0] = 5  // ok
	x2[1][0] = 6  // panic
	_ = &x2[1][0] // panic
	x2 = nil      // ok
	
	// append calls should not modify immutable elements.
	_ = append(x[1][:1], 9) // panic
	_ = append(x[1], 9)     // ok, for a new memory block is allocated.
	
	//===== map
	type T struct{n int}
	final y = map[T][]int{
		T{1}: s,
		T{5}: x[1],
		T{3}: []int{7, 8, 9},
	}

	y[T{1}] = nil   // panic
	y[T{1}][1] = 5  // ok
	y[T{5}] = nil   // panic
	_ = &y[T{5}][0] // panic
	y[T{5}][0] = 5  // panic
	y[T{3}] = nil   // panic
	y[T{3}][2] = 5  // panic
	y = nil         // not compile
	
	y2 := y          // ok, y2 is a variable
	y2[T{1}] = nil   // panic
	y2[T{3}] = nil   // panic
	_ = &y2[T{5}][0] // panic
	y2[T{5}] = nil   // panic
	y2 = nil         // ok
	
	// Entries of final maps may not change.
	y[T{9}] = []int{} // panic
	delete(y, T{9})   // panic
	
	//===== function
	final f = func() {
		// f can call itself if it is a final (might be not a good idea).
	}
	f = nil  // not compile
	f2 := f  // ok, f2 is a variable
	f2 = nil // ok
	
	//===== channel
	final c = make(chan int, 10)
	c = nil // not compile
	
	// Sends to and receives from final channels are ok.
	c <- 1 // ok
	<-c    // ok
	
	//===== interface
	final ia interface{} = s
	final ib interface{} = []int{7, 8, 9}
	
	ia = nil // not compile
	ib = nil // not compile
	ia.([]int)[1] = 5 // ok
	ib.([]int)[1] = 5 // panic
	
	//===== pointer
	final p1 = new(int)
	final p2 = &struct{}
	
	p1 == nil // not compile
	p2 == nil // not compile
	
	// The values referenced by final pointers are always modifiable.
	*p = 5        // ok
	*p = struct{} // ok
}
```

```golang
func _ () {
	type T struct {
		x int
	}
	
	final ts = []*T {
		{1}, // <=> &T{1}
		{2}, // <=> &T{2}
	}
	
	// Both are ok.
	ts[0].x = 9
	ts[1].x = 9
	
	// Both are ok.
	*ts[0] = T{}
	*ts[1] = T{}
	
	// Both fail to compile.
	ts[0] = &T{}
	ts[1] = &T{}
}
```

```golang
func _ () {
	final ss = []*[]int {
		&[]int{1, 2, 3},
		{7, 8, 9}, // <=> &[]int{7, 8, 9}
	}
	
	// Both are ok.
	(*ss[0])[1] = 5
	(*ss[1])[1] = 5
	
	// Both are ok.
	*ss[0] = []int{}
	*ss[1] = []int{}
	
	// Both fail to compile.
	ss[0] = &[]int{}
	ss[1] = &[]int{}
}
```

## [Update]: some possible solutions to detect final elements of slices

### Possible solution 1

It looks the current slice element modification operations have already checked whether or not the target element is allocated on an immutable zone. See [the last example in the wiki page](https://github.com/go101/go101/wiki/Panic-and-crash-cases) for evidence. But I'm not sure whether or not this is true. If this is true, then final elements of slices can also be allocated in immutable zones so that the above mentioned "25% more overhead" will not exist.

[update]: [Ralph Corderoy explained that constant strings are allocated on read-only memory pages](https://groups.google.com/d/msg/golang-dev/R3QZsnl4dT4/6HZ50nTaDQAJ). So I think final strings can also be allocated on read-only memory pages. This is so great that the above mentioned "25% more overhead" can be avoided! **(_[update:] there is still a problem. Values allocated on read-only memory pages can be taken addresses, which is disallowed by this proposal. So maybe it is not a bad idea to merge this solution with the following solution 2 into one: taking addresses will check cap but modifying elements will not._)**

### Possible solution 2

Maybe it is not needed to tag map, slice and array element memory blocks as immutable. The internal structure of a map records whether or not the map is a final. For slices, maybe the final info can be recorded in the `cap` field, a negative cap means the elements of the corresponding slice are finals. So the slice element modification operation is like:
```golang
// Assume to modify slice x at index i with value v.
if i < 0 || i >= x.len {
   panic("index out of range")
}
// This condition judgement is the new overhead.
if x.cap < 0 {
   panic("final value can not be modified")
}
*(x.ptr+ i) = v
```

### Possible solution 3

The slice internal structure can be modified with one more indirection:
```
type slice struct {
    len, cap int
    elements *sturct {
        ptr       unsafe.Pointer
        immutable bool
    }
}
```
