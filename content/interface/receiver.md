---
weight: 302
title: "Differences Between Value and Pointer Receivers"
slug: /receiver
---

# Methods
Methods add behavior to user-defined types. The difference between a method and a function is that a method has a receiver. The receiver can be a value receiver or a pointer receiver.

When calling methods, a value can call both value-receiver and pointer-receiver methods; a pointer can also call both pointer-receiver and value-receiver methods.

In other words, regardless of receiver type, both value and pointer of that type can call the method. The caller does not have to match the receiver exactly.

Example:

```golang
package main

import "fmt"

type Person struct {
	age int
}

func (p Person) howOld() int {
	return p.age
}

func (p *Person) growUp() {
	p.age += 1
}

func main() {
	// qcrao is a value
	qcrao := Person{age: 18}

	// value calls value receiver
	fmt.Println(qcrao.howOld())

	// value calls pointer receiver
	qcrao.growUp()
	fmt.Println(qcrao.howOld())

	// ----------------------

	// stefno is a pointer
	stefno := &Person{age: 100}

	// pointer calls value receiver
	fmt.Println(stefno.howOld())

	// pointer calls pointer receiver
	stefno.growUp()
	fmt.Println(stefno.howOld())
}
```

Output:

```shell
18
19
100
101
```

After calling `growUp`, the age changes regardless of whether the caller is a value or pointer.

When the receiver type differs from the caller type, the compiler performs implicit conversions. Summary:

| Caller | Value receiver | Pointer receiver |
|---|---|---|
| value | method uses a copy of the caller (pass-by-value) | uses a reference to the value; `qcrao.growUp()` is `(&qcrao).growUp()` |
| pointer | pointer is dereferenced; `stefno.howOld()` is `(*stefno).howOld()` | also "pass-by-value" of the pointer; method can mutate the underlying value |

# Value vs pointer receivers
Earlier we noted that both value and pointer can call methods regardless of receiver type. This is compiler sugar.

Conclusion: If you implement a method with a value receiver, the pointer type automatically has that method too. But if you implement a method with a pointer receiver, the value type does not automatically have it.

Example:

```golang
package main

import "fmt"

type coder interface {
	code()
	debug()
}

type Gopher struct {
	language string
}

func (p Gopher) code() {
	fmt.Printf("I am coding %s language\n", p.language)
}

func (p *Gopher) debug() {
	fmt.Printf("I am debuging %s language\n", p.language)
}

func main() {
	var c coder = &Gopher{"Go"}
	c.code()
	c.debug()
}
```

This runs:

```shell
I am coding Go language
I am debuging Go language
```

But if we change main to:

```golang
func main() {
	var c coder = Gopher{"Go"}
	c.code()
	c.debug()
}
```

It fails:

```shell
src/main.go:23:6: cannot use Gopher literal (type Gopher) as type coder in assignment:
	Gopher does not implement coder (debug method has pointer receiver)
```

Why? `Gopher` does not implement `debug` (pointer receiver). `*Gopher` has both methods because `Gopher` has `code` and `*Gopher` adds `debug`.

A simple explanation: pointer-receiver methods usually modify the receiver, while value-receiver methods do not. Therefore if you define a value-receiver method, the pointer type can also use it safely. But if you define a pointer-receiver method, a value receiver would operate on a copy and would not have the same effect.

Remember:

> If you implement a method with a value receiver, the pointer type implicitly has it.

# When to use each
If the receiver is a value, modifications affect only a copy. If the receiver is a pointer, modifications affect the underlying value.

Reasons to use pointer receivers:

- The method needs to mutate the receiver.
- Avoid copying large values for performance.

Whether to use value or pointer is not solely based on whether the method mutates the receiver; it should be based on the type's nature.

If the type is "primitive" in nature (built-in types like strings, integers), use value receivers. Built-in reference types (slice, map, interface, channel) are special: they are headers designed to be copied, so value receivers are still fine.

If the type is non-primitive and should not be copied safely, use pointer receivers. For example, in Go's source, `os.File` should not be copied and should be shared as a single entity.

This is discussed in "Go in Action" 5.3.

# References
[Go in Action notes] https://www.flysnow.org/2017/04/03/go-in-action-go-interface.html

[When to use pointer receiver] http://ironxu.com/711

[Understanding Go Interface] http://lanlingzi.cn/post/technical/2016/0803_go_interface/

[Go in Action: type nature] Book "Go In Action"
