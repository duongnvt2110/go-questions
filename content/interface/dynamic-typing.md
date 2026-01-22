---
weight: 304
title: "Dynamic Type and Dynamic Value of Interfaces"
slug: /dynamic-typing
---

From the source: `iface` has two fields: `tab` is the interface table pointer that points to type information; `data` points to the concrete data. They are called the `dynamic type` and `dynamic value`. An interface value consists of both.

[Follow-up 1] Comparing an interface with `nil`

The zero value of an interface is when both dynamic type and dynamic value are `nil`. Only when both are `nil` does `interface == nil` evaluate to true.

Example:

```golang
package main

import "fmt"

type Coder interface {
	code()
}

type Gopher struct {
	name string
}

func (g Gopher) code() {
	fmt.Printf("%s is coding\n", g.name)
}

func main() {
	var c Coder
	fmt.Println(c == nil)
	fmt.Printf("c: %T, %v\n", c, c)

	var g *Gopher
	fmt.Println(g == nil)

	c = g
	fmt.Println(c == nil)
	fmt.Printf("c: %T, %v\n", c, c)
}
```

Output:

```shell
true
c: <nil>, <nil>
true
false
c: *main.Gopher, <nil>
```

Initially, both dynamic type and value of `c` are nil. `g` is nil. After assigning `g` to `c`, the dynamic type becomes `*main.Gopher` while dynamic value remains nil. So `c == nil` is false.

[Follow-up 2]

Example:

```golang
package main

import "fmt"

type MyError struct {}

func (i MyError) Error() string {
	return "MyError"
}

func main() {
	err := Process()
	fmt.Println(err)

	fmt.Println(err == nil)
}

func Process() error {
	var err *MyError = nil
	return err
}
```

Output:

```shell
<nil>
false
```

We define `MyError` and implement `error`. `Process` returns an `error` interface, so it performs an implicit conversion. The dynamic type is `*MyError` even though the value is nil, so `err == nil` is false.

[Follow-up 3] How to print dynamic type and value of an interface?

Example:

```golang
package main

import (
	"unsafe"
	"fmt"
)

type iface struct {
	itab, data uintptr
}

func main() {
	var a interface{} = nil

	var b interface{} = (*int)(nil)

	x := 5
	var c interface{} = (*int)(&x)
	
	ia := *(*iface)(unsafe.Pointer(&a))
	ib := *(*iface)(unsafe.Pointer(&b))
	ic := *(*iface)(unsafe.Pointer(&c))

	fmt.Println(ia, ib, ic)

	fmt.Println(*(*int)(unsafe.Pointer(ic.data)))
}
```

We define a local `iface` with two pointers for itab and data. Then we reinterpret a, b, c as iface and print their type/value addresses.

Output:

```shell
{0 0} {17426912 0} {17426912 842350714568}
5
```

`a` has both type and value 0 (nil). `b` and `c` have the same dynamic type `*int`. `c`'s dynamic value points to 5.

# References
[A non-nil interface containing a nil pointer] https://i6448038.github.io/2018/07/18/golang-mistakes/
