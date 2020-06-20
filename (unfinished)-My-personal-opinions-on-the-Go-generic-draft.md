
* The syntax is inconsistent with builtin ones.
* The syntax is verbose and repetitive.
* Using `interface` as constraints might avoid some confusion, but it also brings some others. It is not a good orthogonality.
  * interface is just one type of all kinds of constraints.
  * type list is an underlying type constraint.
* The constraint definition system is too limited, it doesn't explore the features/power of Go fully.
  * no ways to indicates conversion relations
  * no ways to use common fields
  * no ways to indicate 

It is not a good idea to reuse the `interface` keyword to avoid adding the `contract` keyword. The new draft just says `contract` and `interface` and too alike to make people confused. It is true for the current constraint definition possibilities. But if we can expand the constraint definition possibilities much, so that interface is just one kind of many possible constraints, then people will not get confused.

