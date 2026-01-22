---
weight: 303
title: "What Is the Difference Between iface and eface"
slug: /iface-eface
---

`iface` and `eface` are the internal structures for interfaces in Go. The difference is that `iface` represents an interface with methods, while `eface` represents the empty interface `interface{}`.

From source:

```golang
type iface struct {
	tab  *itab
	data unsafe.Pointer
}

type itab struct {
	inter  *interfacetype
	_type  *_type
	link   *itab
	hash   uint32 // copy of _type.hash. Used for type switches.
	bad    bool   // type does not implement interface
	inhash bool   // has this itab been added to hash?
	unused [2]byte
	fun    [1]uintptr // variable sized
}
```

`iface` has two pointers: `tab` points to an `itab`, which represents the interface type and the concrete type stored in it. `data` points to the concrete value, usually a pointer to heap memory.

`itab` in detail: `_type` describes the concrete type (alignment, size, etc.). `inter` describes the interface type. `fun` holds function pointers for the methods, enabling dynamic dispatch. This table is updated or cached when the interface is assigned.

Only methods required by the interface appear in `fun`. Other methods of the concrete type do not. If you know C++, this is similar to a vtable.

Why is `fun` size 1? It stores the first method pointer; additional method pointers are stored contiguously in memory after it. In assembly, you can access them via pointer arithmetic. Methods are stored in lexical order by name.

Now look at `interfacetype`:

```golang
type interfacetype struct {
	typ     _type
	pkgpath name
	mhdr    []imethod
}
```

It embeds `_type`, which describes Go types. `mhdr` is the list of methods defined by the interface, and `pkgpath` records the package that defines the interface.

Diagram of `iface`:

![iface overview](../assets/0.png)

Now `eface`:

```golang
type eface struct {
    _type *_type
    data  unsafe.Pointer
}
```

`eface` is simpler: only `_type` and `data`.

![eface overview](../assets/1.png)

Example:

```golang
package main

import "fmt"

func main() {
	x := 200
	var any interface{} = x
	fmt.Println(any)

	g := Gopher{"Go"}
	var c coder = g
	fmt.Println(c)
}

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

func (p Gopher) debug() {
	fmt.Printf("I am debuging %s language\n", p.language)
}
```

Disassemble:

```shell
go tool compile -S ./src/main.go
```

You will see two functions called in main:

```shell
func convT2E64(t *_type, elem unsafe.Pointer) (e eface)
func convT2I(tab *itab, elem unsafe.Pointer) (i iface)
```

The parameters correspond to fields in `eface` and `iface`: they assemble the interface value from type and data.

For completeness, `_type`:

```golang
type _type struct {
    // size of type
	size       uintptr
    ptrdata    uintptr
    // hash value
    hash       uint32
    // flags, reflection
    tflag      tflag
    // alignment
    align      uint8
    fieldalign uint8
    // kind: bool, slice, struct, etc.
	kind       uint8
	alg        *typeAlg
	// gc metadata
	gcdata    *byte
	str       nameOff
	ptrToThis typeOff
}
```

Go types are built by embedding `_type` and adding fields:

```golang
type arraytype struct {
	typ   _type
	elem  *_type
	slice *_type
	len   uintptr
}

type chantype struct {
	typ  _type
	elem *_type
	dir  uintptr
}

type slicetype struct {
	typ  _type
	elem *_type
}

type structtype struct {
	typ     _type
	pkgPath name
	fields  []structfield
}
```

These definitions are the basis for reflection.

# References
[Assembly analysis] http://legendtkl.com/2017/07/01/golang-interface-implement/

[Interface source walkthrough] http://wudaijun.com/2018/01/go-interface-implement/
