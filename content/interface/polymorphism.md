---
weight: 309
title: "How to Implement Polymorphism with Interface"
slug: /polymorphism
---

Go does not have virtual functions, pure virtual functions, inheritance, or multiple inheritance, but it supports OOP features elegantly through interfaces.

Polymorphism is a runtime behavior with these characteristics:

> 1. A type can have multiple forms.
> 2. Different objects can respond differently to the same message.
> 3. Objects are treated uniformly through a common interface.
> 4. Non-dynamic languages achieve this via inheritance and interfaces.

Example:

```golang
package main

import "fmt"

func main() {
	qcrao := Student{age: 18}
	whatJob(&qcrao)

	growUp(&qcrao)
	fmt.Println(qcrao)

	stefno := Programmer{age: 100}
	whatJob(stefno)

	growUp(stefno)
	fmt.Println(stefno)
}

func whatJob(p Person) {
	p.job()
}

func growUp(p Person) {
	p.growUp()
}

type Person interface {
	job()
	growUp()
}

type Student struct {
	age int
}

func (p Student) job() {
	fmt.Println("I am a student.")
	return
}

func (p *Student) growUp() {
	p.age += 1
	return
}

type Programmer struct {
	age int
}

func (p Programmer) job() {
	fmt.Println("I am a programmer.")
	return
}

func (p Programmer) growUp() {
	// programmers age too fast ^_^
	p.age += 10
	return
}
```

We define a `Person` interface with two methods:

```golang
job()
growUp()
```

Then define two structs `Student` and `Programmer`. `*Student` and `Programmer` implement `Person`. Note: `*Student` implements the interface, but `Student` does not.

Then define functions that accept the `Person` interface:

```golang
func whatJob(p Person)
func growUp(p Person)
```

In `main`, we create `Student` and `Programmer` values, pass them to `whatJob` and `growUp`. The interface method calls dispatch to the concrete type's implementations. Different objects respond to the same message differently: polymorphism.

More deeply, inside `whatJob` or `growUp`, the interface `Person` binds to concrete types `*Student` or `Programmer`. As explained in `iface`, it calls through the `fun` table, e.g., `s.tab->fun[0]`. Since `fun` stores the concrete method pointers, different concrete types result in different method calls.

Run it:

```shell
I am a student.
{19}
I am a programmer.
{100}
```

# References
[OOP terminology] https://cyent.github.io/golang/other/oo/

[Polymorphism and duck typing] https://www.jb51.net/article/116025.htm
