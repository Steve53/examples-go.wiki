View the [source code](/Steve53/examples-go/blob/master/03-functions/functions.go).

`go run functions.go`

Demonstrates how to define functions, call functions
and receive return values.

Imports the
[fmt](https://golang.org/pkg/fmt/)
and
[math](https://golang.org/pkg/math/) packages from the 
[Go Standard Library](https://golang.org/pkg/#stdlib).

The **AddAndMultiply** function takes two integer arguments
and returns two integers.

    func AddAndMultiply(x, y int) (int, int) {
      return x + y, x * y
    }

The **swap** function takes one int argument and one
string argument. It returns a string and an int.

    func swap(age int, name string) (string, int) {
      return name, age
    }