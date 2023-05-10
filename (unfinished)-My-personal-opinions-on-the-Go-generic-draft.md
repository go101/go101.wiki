

----

Alternative title: Go custom generic: an opportunity to solve some problems and remove specialties/weirdness in Go 1
* specialty: type switch
* some functions are evaluated at compile time some times
* problem: no overall immutable value support
* problem: no simple way to construct simple implementors https://github.com/golang/go/issues/21670 https://github.com/golang/go/issues/25860
* problem: no way to implement https://github.com/golang/go/issues/47487 (function to one-method interface)
* 

We should make the complexity in Go convergent, instead of divergent, by remove old (and avoid adding new) specialties and inconsistencies

Removing specialties/divergences/inconsistencies should be a goal.

Reduce inconsistency means reducing complexity.

-----------------

* mergeByteSlice(... ByteSliceOrString), and mergeString(... ByteSliceOrString)
* 

----------------

consistency could reduce complexity.

// A good Go generic design should be compatible with the current builtin ones.
// This is the minimum requirement. 

--------------

func f[T string|[]byte](vs ...T) {}

Problem: all values in vs must be all string or []byte, no fixing.

---------------

interfaces should be viewed just only one kind of type constraints

----------------------

This is neither a counter-proposal nor a deny of the official proposal. It just provides more ideas and thinking.

Experiments are important, even if the current road is not the best one.
Many ideas could not spring up without experiments.

It just the personal taste from me, a general go user.

The current proposal spends much effort to define a Go 1 compatible way to define contracts.

A good design should contain Go 1 builtin generics.

----


possibilities brought by generics
* Join(...string|[]string)
* Write(string|[]byte)
* Wrap arbitrary function and add a new results: `_ = debug && alwaysTrue(log.Println)(....)`
* Convert functions values by discarding some or all returns.
* ...

```
// Two styles of function declaration/call:
func f(v T)
func make(T container, ...int)
```

vs.

```
// Three styles of function declaration/call:
func f(v T)
func make(T container, ...int)
func MyMake[T MyContainer, ...int)
```

vs.

```
// One style:
func f(T1 contract1, T2 contract2, v1 type1, v2 type2)
```

----

Use interface for both method set and constraints might confuse some people: https://groups.google.com/g/golang-nuts/c/pO2sclKEoQs

constraints are not unions: https://groups.google.com/g/golang-nuts/c/_N6m0ViD_xU

----

I write this post is just to express may personal opinion, otally from user view, instead of implementation development view.
It should not be viewed as a criticism, as it is normal for a draft design having some shortcomings at this phase.
In fact, the draft design and the implementation made in the translation tool are quite well in many aspects.
There are so many praises and so less negative feedback for the new draft version (and the previous version)
that I worry about this will make the generic design team too confident about the design.

we see the progresses, that is good.
* the first version, almost full Go features supported, but too non-serious, sometimes not very readable, sometimes causes ambiguities.
* the second version, much more serious, but must less Go features supported. More verbose. some confusing.
* the third version (the current version), save one keyword. Even more verbose. Confusing in another way.

I have three worry-abouts:
* generic receivers are verbose and make code hard to read.
* constraints are not enough, and it is still not sure whether or not it is a good idea to reuse interfaces as type constraints
* some complex constraints need carefully thinking to define.

Type inference is implemented quite good in the translation tool. 
Type inference is important, whatever generic design will be adopted later.
So it is good to implement and experiment this feature as earlier as possible.

It should be a good chance to remove some weirdness in Go.
Or even better, to solve some unsolved problems in Go:
* support immutable values.
* lazy evaluation

At the same time, the generic design should try to not introduce new weirdness.

If some generic type constraints are declared as unexported, how
outer packages use an exported ones, and at the same times need the unexported ones.

The shortcomings:
* The syntax set is inconsistent with builtin ones.
* The syntax is verbose and repetitive.
* Using `interface` as constraints might avoid some awful and confusion, but it also brings some others. It is not a good orthogonality.
  * interface is just one type of all kinds of constraints (it defines a method set).
  * type list is an underlying type constraint.
* The constraint definition system is too limited, it doesn't explore the features/power of Go fully.
  * no ways to indicate values of a type are convertible to another type (http://golang.org/design/go2draft-type-parameters#no-way-to-express-convertibility)
  * no ways to indicate values of values of two types are comparable
  * no ways to indicate a types has a specified field (lack of field set definition)
  * no ways to indicate a type is embeddable
  * no ways (or difficultly) to indicate a type is one kind of a kind list, as long as their is a composite type kind in the list
  * no ways to indicate the output result list definition of a function type but ignore the input parameter list definition.
    Similarly, no ways to indicate the key type a map type but ignore the value type of the map type.
  * no ways to constraint a type is any of a type list (instead of the underlying types of the list).
    This is useful to [define overloaded methods](A proposal to avoid duplicating underlying bytes when using strings as read only []byte arguments).
* All declared generic types are treated as named types. This might cause some subtle problems.

By the current design, there is not an efficient way to convert slice.
Someone suggests that using a `convert` callback function to solve this problem,
which is actually an ironical to the design, for this solution is against the intention of generics: make code look simple and efficient.

But this is not a serious problem, for it is easy to add a convertible(To, From) builtin constraint.
Other missing constraints might also be possible to be added later, but that will make the constraint interfaces look even more awful.

The design team said, in this design draft that not all possible constraints are going to be permitted.
Whether or not one kind of constraints will be supported is based on experience using real code.
That means some kinds of constraints will not get supported if there are many real important enough use cases found.

My personal opinion is a perfect design should try to support all possible constraints in Go.
Because it is hard to predict how useful one kind of constraints will be.
It is hard to get all the experiences in a not-long-enough period (such as several years).

And, even if some kind constraints are not useful as others, supporting them will get good long-tail effect.

More constraints
* https://groups.google.com/g/golang-nuts/c/_umohvLU2NY
* underlying type match problem. `[]MyByte` can't be used as type arguments constrained by `[]byte`
* parameterized interface methods

Using interface as type constraints not only destroys the purity of interface, and limits the constraint possibilities.

The syntax set proposed in the draft is inconsistent with the syntax sets of builtin functions and types.
This increases much learning cost.
We should recall how builtin generic syntax sets was designed. There is a reason to design them as that.
* https://github.com/golang/go/issues/43404

The syntax sets of builtin functions and types are different. So I think the syntax sets for custom generic functions and types should be also different.

If is st to keep the consistency if it is possible. Otherwise, it increases the learning burden.

The new draft version just says `contract` and `interface` and too alike to make people confused. However, using `interface` to define constraints make people (even more) confused in another way. It is true for the current constraint definition possibilities. But if we can expand the constraint definition possibilities much, so that people know that interface is just one kind of many possible constraints, then people will not get confused.

The new draft also makes it possible that each multi-type constraint can be decomposed into several one-type constraints. This really brings some convenience, but it also brings many complexities. If the relations between some parameter types are complex, then there will be many one-type constraints needed, which might make the code hard to read. In fact, the Graph example in the draft is already some quirk.

(todo: slice conversion. I can't believe some gophers can bear this solution. They are not qualified gophers in my honest opinion.)

The draft recommends all elementary types should present in the generic declarations, even if these types are not used in implementation code. For examples, for iterate a map:
```golang
func filter(type K comparable, V interface{})(s map[K]V) {
	for k, v := range s {
		fmt.Printf("%s -> %s\n", k, v)
	}

}
```
The type `K` and `V` are not used in the code, they are just for type inference purpose.
Do we need a type kind constraint?

Another example, which get the keys of a map by using the current draft design (from bottom to top),
```golang

```

If we think it in another way (from top to bottom), we can get the key type from a map type:
```golang
```

For many use cases, the from-top-to-bottom way doesn't need to declare many interface constraints.

Example:
```golang
```

Maybe we should introduce generics eventually. For example, 
* at the first step, we can support types as function parameters, in the way of some builtin functions, so that the builtin functions don't look special.
* at the second step, we can support generic types, in the way of builtin container types, so that the builtin types don't look special.

One key point in design custom generics is still the constraint design.

We should view the non-generic syntax as a special case of the future generic syntax. So that it is only needed to explain one generic syntax in Go to gophers.

And we should try to make the weirdness in Go look normal. It is a good chance to achieve this.
* iota (compile-time variables)
* The current type switch syntax is much weird. 

A functionality-limited generic design which removes the weirdness and make Go more consistent and simpler is much better than a functionality-rich generic design which introduces many complexities and more weirdness to Go.


```
	switch v := x.(type) {
	...
	}

	// <=>

	switch T, v := x.type, x.(x.type); T {
	...
	}

var x int
var y x.type // similar to decltype in C++
```

We can conclude that the zero value of a generic type is nil.
The `if` and `switch` syntax needs to extend as:
```
if simpleStmt1; simpleStmt2; ..., simpleStmtN; condition {
}

switch simpleStmt1; simpleStmt2; ..., simpleStmtN; cmpOprand {
}
```

Operator overloading should be a thing in the generic design.
At least we should be add more builtin types which use operator overloading.
Matrix?

Could we design the generics to make Go 1 is a special case of custom generics?
For example, for a Go 1 function `foo(T1, T2)`. it can be viewed as `foo[T1 constraint1, T2 constraint2](T1, T2)` by compiler,
where `constraint1` and `constraint2` are two constraints created implicitly by compiler.

Could generics solve some problems in Go 1?
* accept both read-only byte slices and strings as arguments of io.Reader.Read.
  Or even for `[]byte` return results: https://groups.google.com/g/golang-nuts/c/3Wpphh61-T4
* or even more general read-only values problem
* lazy evaluations
* need more compile time functions, including some simple custom ones

The cost of change will become larger and larger. It would be great to solve some problems in Go 2.
It is a chance.

There would be benefits and cost by supporting generics.
If the benefits are not large enough and the cost is not small enough, Go will get lost.

It is best to get the effect that letting people think Go 1 is one special case of Go 2.

To keep Go still compete with other languages, the design must be excellent.
I mean it must be much better than other languages. It determines Go's future.

In the end, I need to say that there is nothing wrong the ....

Need more openness for ideas and need more discussions on all kinds of sub-topics. Go 1.18 is too hurry-up.
* explicit type list is good `func (v string|[]byte)`

I just feedback some opinions from an end user and Go lover.

```
interfaces are special contracts, they restrict single types.
Go generics need a more type-intervening restation defition

in fact, a type is also a contract. For example, a slice type []T means
* its elements must be of T
* types specified memory layouts
  * this is the key different between interfaces and contracts
  * 

Is it possible to discard the type argument concept totally?
* contract oriented instead of type oriented
* the type concept is still needed, but they are viewed as special contracts
* assignment is the main obstacle. There are implications or type oriented parameters:
  * values of the same type can be assigned and converted (from/to) and compared.

```

https://lobste.rs/s/wigfz6/go_generics_have_new_type_sets_way_doing



