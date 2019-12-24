Let's view a simple example:
```golang
package main

func f(i int) bool {
  return false
}

func main() {
	for i := range [9]struct{}{} {
		switch f(i)
		{
		case true:
			print("X")
		case false:
			print("O")
		}
	}
}
``

What will the example program print? Please think for a moment. The answer is provide below.
You can also copy and paste the code then run it for the answer. But **(please note that, don't paste the code in an IDE which will do automatically go-formatting. It is best to paste code in a notepad alike program.)**
↓
↓
↓