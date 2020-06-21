
* The syntax set is inconsistent with builtin ones.
* The syntax is verbose and repetitive.
* Using `interface` as constraints might avoid some confusion, but it also brings some others. It is not a good orthogonality.
  * interface is just one type of all kinds of constraints (it defines a method set).
  * type list is an underlying type constraint.
* The constraint definition system is too limited, it doesn't explore the features/power of Go fully.
  * no ways to indicate values of a type are convertible to another type
  * no ways to indicate values of values of two types are comparable
  * no ways to indicate a types has a specified field (lack of field set definition)
  * no ways to indicate a type is embeddable
  * no ways to indicate a type is one kind of a kind list, as long as their is a composite type kind in the list
* All declared generic types are treated as named types. This might cause some subtle problems.

It is not a good idea to reuse the `interface` keyword to avoid adding the `contract` keyword. The new draft just says `contract` and `interface` and too alike to make people confused. It is true for the current constraint definition possibilities. But if we can expand the constraint definition possibilities much, so that people know that interface is just one kind of many possible constraints, then people will not get confused.

The draft recommends show all the elementary types in code in declaring generic types/functions. For examples, to declare a generic map type, the key and element types of the generic map type must present in code.

