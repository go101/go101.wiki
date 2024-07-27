Many articles think, and some surveys suggest, simplicity is the main reason why Go becomes popular.
I have different opinions.

Go is not the simplest language among popular ones, either from syntax view or from concept set view.
At least, there are several other popular language which are also easy to learn as Go and on a par with Go from the simplicity view.

In my opinion, the reason why Go becomes popular is due to it achieves a good balance between the following factors:

* small memory consumption
* short warming-up time
* fast code execution speed
* great code readability
* low learning curve

Surely, other factors also matter:

* good reflection support
* good static analysis support (tools)
* good cross-platform support
* ~~great backward compatibility~~ (not that good as before since Go 1.22)
* supported by Google and embraced by the industry

However, the fact that Go is very flexible despite it is a static language interests me most.
I mean, Go fills the market blank of programming languages which are both static and flexible as the same time in the world.

Specifically, Go's flexibility is mainly reflected from the following aspects:

* great type deduction support.
* supporting a fun and flexible built-in concurrency programming model.
* supporting function values (as first-class citizen) perfectly. Every function can be viewed as a closure.

Let's view some examples of the last aspect.

In Go, we can use methods as general function values:
```golang
package main

type C struct {
	Name string
}

func (c *C) M() {
	println(c.Name)
}

func g(f func()) {
	f()
}

func main() {
    var c = C{"foo"}
    g(c.M) // foo
}
```

Of all the other static languages I have used, I feel they are all too rigid, in an unexpected difficult way.
For example, C++ doesn't support using methods (member functions) as function values.
```C++
class C {
  public:
    void M() {}
};

void f() {}

void g(void (*fptr)()) {
    fptr();
}

int main() {
  C c;
  
  g(f);     // ok
  //g(c.M); // not ok
  
  return 0;
}
```

(Yes, we can use the following shown JavaScript-style way with [the help of `std::bind` and `std::function`](https://gist.github.com/go101/28ecd6ad2425898f2cbf68b7302bd95f) to use member functions as callbacks, but this is so weird, verbose, and unnatural.)

Java even doesn't support function values. A single-method interface is needed to simulate function callbacks.

Many languages introduce lambda expressions to achieve the flexibility,
but which increases language complexity.

JavaScript is a dynamic language which supports function values.
It really supports using member functions as function values,
but the receiver context (or `this` in JavaScript) is lost in the process.
Programmers must bind a member function and an object together explicitly.
This is some weird and counter-intuitive.
(In fact, this is not the only place which exposes the weirdness of `this` context in JavaScript.)

```JavaScript
class C {
  constructor(name) {
    this.name = name;
  }
  
  M() {
    console.log(this.name);
  }
}

function g(f) {
  f();
}

var r = new C("bar");
r.M();
r.M = r.M.bind(r); // If this line is missing, 
                   // the next line will run error:
                   // TypeError: Cannot read property 'name' of undefined
g(r.M);
```

Although JavaScript supports function values well (despite the just mentioned drawback), now it also supports arrow functions (kind of lambda expressions), which in fact is not a necessary feature for JavaScript. I often have a feeling that JavaScript is becoming another C++ by supporting many new features (with duplicate functionalities) in recent years in a surprising fast pace, which leads to that there are many ways to do the same thing in modern JavaScript.

