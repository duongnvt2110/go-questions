---
weight: 307
title: "Differences Between Type Conversion and Type Assertion"
slug: /assert
---

Go does not allow implicit type conversion, so the two sides of `=` must have the same type.

Type conversion and type assertion both convert one type to another. The difference is that type assertion applies to interface values.

# Type conversion
For conversion, the two types must be compatible. Syntax:

> <result> := <targetType>(<expression>)

```golang
package main

import "fmt"

func main() {
	var i int = 9

	var f float64
	f = float64(i)
	fmt.Printf("%T, %v\n", f, f)

	f = 10.8
	a := int(f)
	fmt.Printf("%T, %v\n", a, a)

	// s := []int(i)
}
```

Here int and float64 are compatible, so conversion works.

If you uncomment the last line, the compiler reports:

```shell
cannot convert i (type int) to type []int
```

# Type assertion
The empty interface `interface{}` has no methods, so all types implement it. When a function takes an `interface{}` parameter, you often need a type assertion to get the concrete type.

Syntax:

> <value>, <ok> := <expr>.(Type) // safe assertion
> <value> := <expr>.(Type)       // unsafe assertion

Type assertions are similar to conversions, but they operate on interface values.

Example:

```golang
package main

import "fmt"

type Student struct {
	Name string
	Age int
}

func main() {
	var i interface{} = new(Student)
	s := i.(Student)
	
	fmt.Println(s)
}
```

Running:

```shell
panic: interface conversion: interface {} is *main.Student, not main.Student
```

It panics because `i` is `*Student`, not `Student`. Use the safe form instead:

```golang
func main() {
	var i interface{} = new(Student)
	s, ok := i.(Student)
	if ok {
		fmt.Println(s)
	}
}
```

Now no panic even if the assertion fails.

Assertions also appear in type switches. Each case is checked in order, so ordering matters.

Example:

```golang
func main() {
	//var i interface{} = new(Student)
	//var i interface{} = (*Student)(nil)
	var i interface{}

	fmt.Printf("%p %v\n", &i, i)

	judge(i)
}

func judge(v interface{}) {
	fmt.Printf("%p %v\n", &v, v)

	switch v := v.(type) {
	case nil:
		fmt.Printf("%p %v\n", &v, v)
		fmt.Printf("nil type[%T] %v\n", v, v)

	case Student:
		fmt.Printf("%p %v\n", &v, v)
		fmt.Printf("Student type[%T] %v\n", v, v)

	case *Student:
		fmt.Printf("%p %v\n", &v, v)
		fmt.Printf("*Student type[%T] %v\n", v, v)

	default:
		fmt.Printf("%p %v\n", &v, v)
		fmt.Printf("unknow\n")
	}
}

type Student struct {
	Name string
	Age int
}

```

If you run each of the three declarations in main (comment the other two), you get:

```shell
// --- var i interface{} = new(Student)
0xc4200701b0 [Name: ], [Age: 0]
0xc4200701d0 [Name: ], [Age: 0]
0xc420080020 [Name: ], [Age: 0]
*Student type[*main.Student] [Name: ], [Age: 0]

// --- var i interface{} = (*Student)(nil)
0xc42000e1d0 <nil>
0xc42000e1f0 <nil>
0xc42000c030 <nil>
*Student type[*main.Student] <nil>

// --- var i interface{}
0xc42000e1d0 <nil>
0xc42000e1e0 <nil>
0xc42000e1f0 <nil>
nil type[<nil>] <nil>
```

For `var i interface{} = new(Student)`, `i` is `*Student`, so it matches the third case. The printed addresses differ because: main has a local `i`, the argument `v` is a copy, and the assertion makes another copy.

For `var i interface{} = (*Student)(nil)`, the dynamic type is `*Student` and value is nil. It is not a nil interface, so comparing to nil yields false.

For `var i interface{}` with no assignment, `i` is a nil interface.

[Follow-up 1]
`fmt.Println` takes `interface{}`. For built-in types, it uses a switch to determine type and print. For custom types, it checks whether the type implements `String()`. If so, it prints that; otherwise, it uses reflection to print fields.

Example:

```golang
package main

import "fmt"

type Student struct {
	Name string
	Age int
}

func main() {
	var s = Student{
		Name: "qcrao",
		Age: 18,
	}

	fmt.Println(s)
}
```

Since `Student` has no `String()` method, it prints via reflection:

```shell
{qcrao 18}
```

Add `String()`:

```golang
func (s Student) String() string {
	return fmt.Sprintf("[Name: %s], [Age: %d]", s.Name, s.Age)
}
```

Output:

```shell
[Name: qcrao], [Age: 18]
```

It uses your custom format.

[Follow-up 2]
If you change to a pointer receiver:

```goalng
func (s *Student) String() string {
	return fmt.Sprintf("[Name: %s], [Age: %d]", s.Name, s.Age)
}
```

Now only `*Student` implements `String()`. Output becomes:

```shell
{qcrao 18}
```

Why?

> Type `T` has methods with receiver `T`. Type `*T` has methods with receiver `T` and `*T`. The fact that `T` can call `*T` methods is just syntax sugar.

So if `Student` defines a value receiver `String()`, both `fmt.Println(s)` and `fmt.Println(&s)` use it. If it defines only a pointer receiver, only `fmt.Println(&s)` uses it.

# References
[Type conversion and assertion] https://www.cnblogs.com/zrtqsk/p/4157350.html

[Assertions] https://studygolang.com/articles/11419
