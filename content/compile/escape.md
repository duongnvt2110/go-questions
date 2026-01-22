---
weight: 601
title: "How Escape Analysis Works"
slug: /escape
---

In compiler theory, analyzing the dynamic scope of pointers is called escape analysis. Simply put, when a pointer to an object is referenced by multiple methods or threads, we say the pointer escapes.

Go's escape analysis is a compiler optimization based on static analysis. It decides whether a variable should be allocated on the heap or the stack.

In C/C++, you can allocate on the heap with malloc/new, and the programmer is responsible for freeing it. Forgetting to free causes memory leaks.

In Go, you rarely worry about leaks. Although there is `new`, memory returned by `new` is not necessarily on the heap. The compiler hides the heap/stack distinction.

The basic rule in Go: if a function returns a reference to a variable, it escapes.

More generally, the compiler analyzes code and lifetime. A variable is placed on the stack only if the compiler can prove it will not be referenced after the function returns. Otherwise it goes to the heap.

Go provides no keyword or function to force heap allocation. The compiler decides allocation based on analysis.

Taking the address of a variable may cause it to be heap allocated. But if escape analysis shows the variable does not outlive the function, it can still be on the stack.

The compiler decides escape based on external references:

> 1. If there is no external reference, prefer stack.
> 2. If there is an external reference, it must be on the heap.

In C/C++, to improve performance, programmers often switch pass-by-value to pass-by-reference to avoid copies and return pointers.

This hides a classic pitfall: returning the address of a local variable. Locals are on the stack; after the function returns, that memory is invalid, and dereferencing the pointer can crash.

```c
int *foo ( void )   
{   
    int t = 3;
    return &t;
}
```

A more "clever" approach is to allocate with new inside the function and return that pointer. The memory is on the heap, so it survives the function. But then who deletes it? The caller might forget, or pass it elsewhere, causing leaks. See Effective C++ Item 21.

C++ is known for complexity, but in Go the same pattern is safe. What is poison in C/C++ is sweet in Go.

Because C/C++ require manual memory management, programmers are constantly careful. The benefit is full control, but the cost is frequent leaks. Many modern languages use garbage collection.

Go's GC makes heap/stack transparent to programmers, freeing them to focus on business logic. The compiler handles memory management complexity.

Escape analysis allocates variables appropriately. Even if you use new, if the compiler sees the variable does not outlive the function, it can place it on the stack. Conversely, a normal local may be placed on the heap if it outlives the function.

If too many variables are on the heap, GC runs more often and costs CPU (up to ~25% overhead).

Heap allocation is flexible but slower and creates fragmentation. Stack allocation is fast. Stack allocation uses two CPU instructions (PUSH/RELEASE) to allocate and release. Heap allocation must find a suitable block and is reclaimed via GC.

Escape analysis tries to keep variables on the stack. Fewer heap allocations reduce cost and GC pressure, improving performance.

[Follow-up 1] How to check if a variable escapes?
Two methods: use `go` command to view escape analysis results, or disassemble.

Example:

```golang
package main

import "fmt"

func foo() *int {
	t := 3
	return &t;
}

func main() {
	x := foo()
	fmt.Println(*x)
}
```

Use go command:

```shell
go build -gcflags '-m -l' main.go
```

`-l` disables inlining. Output:

```shell
# command-line-arguments
src/main.go:7:9: &t escapes to heap
src/main.go:6:7: moved to heap: t
src/main.go:12:14: *x escapes to heap
src/main.go:12:13: main ... argument does not escape
```

`t` in foo escapes, as expected. Why does `x` in main escape? Some parameters are interface types (e.g. fmt.Println(a ...interface{})), and the compiler can't fully determine concrete types, so it may escape.

Disassembly:

```shell
go tool compile -S main.go
```

The marked part indicates `t` is allocated on the heap.

![disassembly](../assets/0.png)

[Follow-up 2] Do variables escape in the following examples?
Example 1: [source](http://www.agardner.me/golang/garbage/collection/gc/escape/analysis/2015/10/18/go-escape-analysis.html)

```golang
package main
type S struct {}

func main() {
  var x S
  _ = identity(x)
}

func identity(x S) S {
  return x
}
```

Analysis: Go passes by value. The call copies the argument on the stack. No escape.

Example 2:

```golang
package main

type S struct {}

func main() {
  var x S
  y := &x
  _ = *identity(y)
}

func identity(z *S) *S {
  return z
}
```

Analysis: identity returns its input directly; no additional references. The reference to x does not escape main's scope, so x does not escape.

Example 3:

```golang
package main

type S struct {}

func main() {
  var x S
  _ = *ref(x)
}

func ref(z S) *S {
  return &z
}
```

Analysis: z is a copy of x. ref returns &z, so z must escape to the heap. Even though main discards the result, the compiler isn't smart enough to optimize that away. x never has its address taken, so x does not escape.

Example 4: taking a reference to a struct field

```golang
package main

type S struct {
  M *int
}

func main() {
  var i int
  refStruct(i)
}

func refStruct(y int) (z S) {
  z.M = &y
  return z
}
```

Analysis: refStruct takes the address of y, so y escapes.

Example 5:

```golang
package main

type S struct {
  M *int
}

func main() {
  var i int
  refStruct(&i)
}

func refStruct(y *int) (z S) {
  z.M = y
  return z
}
```

Analysis: in main, i's address is taken and passed to refStruct. The reference stays within main's scope, so i does not escape. Compared with example 4, this changes allocation: in example 4, i is allocated on main's stack, then on refStruct's stack, then escapes to heap (three allocations). In this example, i is allocated once and passed by reference.

Example 6:

```golang
package main

type S struct {
  M *int
}

func main() {
  var x S
  var i int
  ref(&i, &x)
}

func ref(y *int, z *S) {
  z.M = y
}
```

Analysis: here i escapes. In example 5, i did not escape. The difference is that in example 5, S is a return value, so data flows out. In this example, S is an input parameter, so escape analysis is conservative and i must escape to the heap.
