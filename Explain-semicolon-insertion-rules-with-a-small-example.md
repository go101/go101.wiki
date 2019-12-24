Let's view a simple example:
```golang
package main

func f(i int) bool {
  return i%2 == 0
}

func main() {
	for i := range [10]struct{}{} {
		switch f(i) 
		{
		case true:
			print("X")
		case false:
			print("O")
		}
	}
}
```

What will the example program print? Please think for a moment. The answer is provided below.
You can also copy and paste the code then run it for the answer. But **_please note that, don't paste the code in an IDE which will do automatically go-formatting. It is best to paste the code in a notepad alike program_**.

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

The answer is `XXXXXXXXXX` (instead of `XOXOXOXOXO`).

Why? Isn't the `switch` comparison expression evaluated to interlaced `true` and `false` values?

Before answering the questions, let's learn [the semicolon insertion rules in Go](https://golang.org/ref/spec#Semicolons):

> The formal grammar uses semicolons ";" as terminators in a number of productions. Go programs may omit most of these semicolons using the following two rules:
>
>    1. When the input is broken into tokens, a semicolon is automatically inserted into the token stream immediately after a line's final token if that token is
>          * an identifier
>          * an integer, floating-point, imaginary, rune, or string literal
>          * one of the keywords `break`, `continue`, `fallthrough`, or `return`
>          * one of the operators and punctuation `++`, `--`, `)`, `]`, or `}`
>    1. To allow complex statements to occupy a single line, a semicolon may be omitted before a closing ")" or "}".

By the rules, Go compilers will think the formal form of the above example code as:
```golang
package main;

func f(i int) bool {
  return i%2 == 0;
};

func main() {
	for i := range [10]struct{}{} {
		switch f(i);
		{
		case true:
			print("X");
		case false:
			print("O");
		};
	};
};
```

To fully understand the behavior of this example program, we need knowing a detail in Go:
[the switch expression is optional, its default value is `true`](https://golang.org/ref/spec#Switch_statements).
In other words, if it is not present, compilers think it is `true`.

In the above example code, `f(i)` is not the the switch (comparison) expression, instead, it is the optional simple statement. So the above example program is equivalent to:

```golang
package main;

func f(i int) bool {
  return i%2 == 0;
};

func main() {
	for i := range [10]struct{}{} {
		switch f(i); true
		{
		case true:
			print("X");
		case false:
			print("O");
		};
	};
};
```

This is why the example program will print `XXXXXXXXXX` instead of `XOXOXOXOXO`.

The article [line breaks rules in Go](https://go101.org/article/line-break-rules.html) mentions semicolon insertion related details.