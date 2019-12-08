Many articles think, and some surveys suggest, simplicity is the main reason why Go becomes popular.
I have different opinions.

Go is not the simplest language among popular ones, neither from syntax view nor concept set view.
It is really less verbose than Java, but from the aspect of how easy to learn a language, they are on a par with each other, so simplicity is the main reason why many programmers are moving from Java to Go.

In my opinion, the reason why it becomes popular depends on many factors:
1. Go be supported by Google and embraced by the industry.
1. Go programs have not an obvious weak point, though they are also not the strongest (comparing to other languages) in each of these points, which includes
    * memory saving
    * fast warming-up
    * fast execution speed
    * good reflection support
    * good static analysis support (tools)
    * good code readability
    * good cross-platform support
    * great guarantee for keeping compatibility
1. Go filled the blank of lacking of a static language which is still much flexible in the world.

Honestly, the second factor is the most important to Go's success.
However, personally, I think the last factor is the main sell point of Go.

Specifically, Go's flexibility is mainly reflect in the following aspects:
* great type deduction support in Go.
* Go supports a unique and interesting (and flexible) built-in concurrency programming model.
* Go supports function values perfectly.

Let's view some examples of the last aspect.

Of all the other static languages I have used, I feel they are all too rigid, in an unexpected way.
For example, C++ doesn't support methods (member functions) as function values.
```
class C {        // The class
  public:              // Access specifier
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

Java even doesn't support function values.

Many languages introduce lambda expressions to add some flexibility.
But this doesn't solve the rigid problem, member functions still can't be used as function values.
(Supporting lambda expressions is a compensation, not a solution, to become flexible.)

JavaScript is a dynamic language which supports function values.
It really supports using member functions as function values,
but the receiver context (or `this` in JavaScript) is lost in the process.
Programmers must bind a member function and an object together explicitly.
This is some weird and counter-intuitive.
(In fact, this is not the only place exposes the weirdness of `this` context in JavaScript.)

```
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
                   // the next line will run error,
                   // for this.name is undefined.
g(r.M);
```

Although JavaScript support function values well (despite the just mentioned drawback), now it also supports lambda expressions, which is not a necessary feature for JavaScript. I often have a feeling that JavaScript is becoming another C++ by supporting many new features in recent years in a surprising pace.

