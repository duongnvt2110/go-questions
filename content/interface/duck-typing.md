---
weight: 301
title: "Go and Duck Typing"
slug: /duck-typing
---

Let's start with Wikipedia's definition:

> If it looks like a duck, swims like a duck, and quacks like a duck, then it probably is a duck.

In other words: if something looks like a duck, swims like a duck, and quacks like a duck, it can be treated as a duck.

Duck typing is a strategy in dynamic languages that focuses on how an object can be used, not its declared type. Go is a static language, but it supports duck typing through interfaces.

For example, in Python, you can define:

```python
def hello_world(coder):
    coder.say_hello()
```

When calling this function, you can pass any type as long as it implements `say_hello()`. If it doesn't, you'll get a runtime error.

In static languages like Java or C++, you must explicitly declare that a type implements an interface before you can use it where that interface is required. If you call `hello_world` with a type that doesn't implement `say_hello()`, it fails at compile time. This is why static languages are generally safer.

This highlights the difference: static languages catch type mismatches at compile time; dynamic languages only fail at runtime. This is one reason I don't like Python. Of course, static languages require programmers to declare types, which increases verbosity and coding effort. Dynamic languages are more flexible and often faster to write.

Go, as a modern static language, combines the convenience of dynamic languages with static type checking. Go does not require explicit "implements" declarations; if a type has the required methods, the compiler verifies it.

Example:

Define an interface and a function that accepts it:

```golang
type IGreeting interface {
	sayHello()
}

func sayHello(i IGreeting) {
	i.sayHello()
}
```

Define two structs:

```golang
type Go struct {}
func (g Go) sayHello() {
	fmt.Println("Hi, I am GO!")
}

type PHP struct {}
func (p PHP) sayHello() {
	fmt.Println("Hi, I am PHP!")
}
```

Call sayHello in main:

```golang
func main() {
	golang := Go{}
	php := PHP{}

	sayHello(golang)
	sayHello(php)
}
```

Output:

```shell
Hi, I am GO!
Hi, I am PHP!
```

In main, we pass `golang` and `php` to sayHello. They do not explicitly declare that they implement IGreeting, but they implement `sayHello()`. The compiler implicitly converts them to IGreeting, which is static type checking in action.

Dynamic language traits:

> Variable types are not fixed and are only known at runtime.
> Functions/methods can accept any type without compile-time checks.
> No need to implement interfaces.

Summary: duck typing is a dynamic-language style where an object's semantics are defined by its current methods and properties, not by inheritance or explicit interface implementation. Go is static but supports duck typing through interfaces, with the compiler handling implicit conversions.

# References
[Wikipedia] https://en.wikipedia.org/wiki/Duck_test

[Golang and duck typing] https://blog.csdn.net/cszhouwei/article/details/33741731

[OOP terminology] https://cyent.github.io/golang/other/oo/

[Polymorphism and duck typing] https://www.jb51.net/article/116025.htm

[Duck typing and dynamic/static languages] https://www.jianshu.com/p/650485b78d11
