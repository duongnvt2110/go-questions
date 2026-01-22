---
weight: 531
title: "What Is the Difference Between Go Pointers and unsafe.Pointer"
slug: /pointers
---

One of Go's authors, Ken Thompson, is also a C language author. So Go can be considered part of the C family, and many of its features are similar to C, including pointers.

However, Go pointers have many restrictions compared with C pointers. This is for safety. Modern languages like Java and Python do not even expose explicit pointers, and C/C++ require manual memory management. For Go, having pointers is already a compromise, even with restrictions.

Compared with the flexibility of C pointers, Go pointers add restrictions. This is part of Go's success: you get the convenience of pointers while avoiding much of the danger.

Restriction 1: `Go pointers cannot perform arithmetic`.

Example:

```golang
a := 5
p := &a

p++
p = &a + 3
```

This code will not compile. You get `invalid operation`, meaning pointer arithmetic is not allowed.

Restriction 2: `Pointers of different types cannot be converted to each other`.

For example:

```golang
func main() {
	a := int(100)
	var f *float64
	
	f = &a
}
```

This produces a compile error:

```shell
cannot use &a (type *int) as type *float64 in assignment
```

Restriction 3: `Pointers of different types cannot be compared with == or !=`.

Only when two pointer types are the same or convertible can they be compared. A pointer can be compared with `nil` using `==` or `!=`.

Restriction 4: `Pointers of different types cannot be assigned to each other`.

This is the same as restriction 3.

unsafe.Pointer is in the unsafe package:

```golang
type ArbitraryType int

type Pointer *ArbitraryType
```

By name, `Arbitrary` means "any", so Pointer can point to any type. It is similar to `void*` in C.

The unsafe package provides two important capabilities:

> 1. Any pointer type can be converted to and from unsafe.Pointer.
> 2. uintptr and unsafe.Pointer can be converted to each other.

![type pointer uintptr](../assets/0.png)

Pointers cannot do arithmetic directly, but you can convert to uintptr, do arithmetic, then convert back to a pointer.

```golang
// uintptr is an integer type large enough to store a pointer
 type uintptr uintptr
```

Note that uintptr does not have pointer semantics. That means the object it points to can be reclaimed by the GC. unsafe.Pointer has pointer semantics and can keep its referent alive when needed.

Functions in the unsafe package are evaluated at compile time. The compiler understands memory allocation. In `/usr/local/go/src/cmd/compile/internal/gc/unsafe.go`, you can see how the compiler handles unsafe functions at compile time.
