---
weight: 523
title: "How Go Implements Reflection"
slug: /how
---

`interface` is Go's powerful abstraction. When you assign a concrete value to an interface, the interface stores type information for that value. Reflection uses that type information, so reflection is built on types.

Go defines various types in the reflect package. Through them you can inspect type info and modify values at runtime.

# Types and interface
Every variable in Go has a static type determined at compile time, e.g. `int`, `float64`, `[]int`. This is the declared type, not necessarily the underlying type.

The official Go blog gives an example:

```golang
type MyInt int

var i int
var j MyInt
```

Even though both i and j have underlying type int, they are different static types. They cannot appear on both sides of `=` without conversion. j's static type is `MyInt`.

Reflection is closely related to `interface{}`. The underlying interface structure (from the earlier interface section) is:

```golang
type iface struct {
	tab  *itab
	data unsafe.Pointer
}

type itab struct {
	inter  *interfacetype
	_type  *_type
	link   *itab
	hash   uint32
	bad    bool
	inhash bool
	unused [2]byte
	fun    [1]uintptr
}
```

`itab` combines concrete type `_type` and interface type `interfacetype`. `_type` is the concrete type, and `interfacetype` is the interface type the concrete type implements.

![iface overview](../assets/0.png)

`iface` represents non-empty interfaces (with methods). `eface` represents empty interfaces (no methods). All types implement the empty interface.

```golang
type eface struct {
    _type *_type
    data  unsafe.Pointer
}
```

`eface` is simpler: it only has `_type` and data.

![eface overview](../assets/1.png)

Let's use the Go blog example and explain with diagrams.

First, an interface value can store any type that implements its methods.

Two common interfaces:

```golang
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}
```

Example of assignments:

```golang
var r io.Reader
tty, err := os.OpenFile("/Users/qcrao/Desktop/test", os.O_RDWR, 0)
if err != nil {
    return nil, err
}
r = tty
```

`r` has static type `io.Reader`. Initially its dynamic type and value are nil. After `r = tty`, the dynamic type becomes `*os.File` and dynamic value is the file. So r can be represented as `<tty, *os.File>`.

![r=tty](../assets/2.png)

Note: `*os.File` also implements `io.Writer`, so the following works:

```golang
var w io.Writer
w = r.(io.Writer)
```

We use assertion because r's static type is `io.Reader` (not `io.Writer`). The assertion succeeds because r's dynamic type implements Writer.

Now w is also `<tty, *os.File>`, but w's method set depends on its static type `io.Writer`, so you can call `w.Write()`.

![w = r.(io.Writer)](../assets/3.png)

The only difference from r is the method table: `Read -> Write`.

Finally:

```golang
var empty interface{}
empty = w
```

`empty` is empty interface, so any type can be assigned without assertion.

![empty=w](../assets/4.png)

From the diagrams, an interface value has three components: `_type` (type info), `data` (pointer to value), and `itab` (type info including methods). For os.File:

![struct_type](../assets/5.png)

A useful trick: define "fake" iface and eface and reinterpret memory:

```golang
type iface struct {
	tab  *itab
	data unsafe.Pointer
}
type itab struct {
	inter uintptr
	_type uintptr
	link uintptr
	hash  uint32
	_     [4]byte
	fun   [1]uintptr
}

type eface struct {
	_type uintptr
	data unsafe.Pointer
}
```

Then reinterpret interface memory:

```golang
package main

import (
	"os"
	"fmt"
	"io"
	"unsafe"
)

func main() {
	var r io.Reader
	fmt.Printf("initial r: %T, %v\n", r, r)

	tty, _ := os.OpenFile("/Users/qcrao/Desktop/test", os.O_RDWR, 0)
	fmt.Printf("tty: %T, %v\n", tty, tty)

	// assign r
	r = tty
	fmt.Printf("r: %T, %v\n", r, r)

	rIface := (*iface)(unsafe.Pointer(&r))
	fmt.Printf("r: iface.tab._type = %#x, iface.data = %#x\n", rIface.tab._type, rIface.data)

	// assign w
	var w io.Writer
	w = r.(io.Writer)
	fmt.Printf("w: %T, %v\n", w, w)

	wIface := (*iface)(unsafe.Pointer(&w))
	fmt.Printf("w: iface.tab._type = %#x, iface.data = %#x\n", wIface.tab._type, wIface.data)

	// assign empty
	var empty interface{}
	empty = w
	fmt.Printf("empty: %T, %v\n", empty, empty)

	emptyEface := (*eface)(unsafe.Pointer(&empty))
	fmt.Printf("empty: eface._type = %#x, eface.data = %#x\n", emptyEface._type, emptyEface.data)
}
```

Output:

```golang
initial r: <nil>, <nil>
tty: *os.File, &{0xc4200820f0}
r: *os.File, &{0xc4200820f0}
r: iface.tab._type = 0x10bfcc0, iface.data = 0xc420080020
w: *os.File, &{0xc4200820f0}
w: iface.tab._type = 0x10bfcc0, iface.data = 0xc420080020
empty: *os.File, &{0xc4200820f0}
empty: eface._type = 0x10bfcc0, eface.data = 0xc420080020
```

`r`, `w`, and `empty` share the same dynamic type and value. See the diagrams.

# Basic reflection functions
The reflect package defines `reflect.Type` and `reflect.Value`, which let you inspect type info from interfaces.

`reflect.Type` provides type info, closely related to `_type`. `reflect.Value` combines `_type` and `data`, allowing you to read or even change values.

Two core functions:

```golang
func TypeOf(i interface{}) Type 
func ValueOf(i interface{}) Value
```

`TypeOf` extracts type info. The argument is converted to `interface{}`, so type info, method set, and value are stored in the interface.

Source:

```golang
func TypeOf(i interface{}) Type {
	eface := *(*emptyInterface)(unsafe.Pointer(&i))
	return toType(eface.typ)
}
```

`emptyInterface` is the same as `eface` (different package). `eface.typ` is the dynamic type.

```golang
type emptyInterface struct {
	typ  *rtype
	word unsafe.Pointer
}
```

`toType` just converts:

```golang
func toType(t *rtype) Type {
	if t == nil {
		return nil
	}
	return t
}
```

Return type `Type` is an interface with many methods; `*rtype` implements it.

```golang
type Type interface {
    // common methods
	Align() int
	FieldAlign() int
	Method(int) Method
	MethodByName(string) (Method, bool)
	NumMethod() int
	Name() string
	PkgPath() string
	Size() uintptr
	String() string
	Kind() Kind
	Implements(u Type) bool
	AssignableTo(u Type) bool
	ConvertibleTo(u Type) bool
	Comparable() bool

	// specific type methods
	Bits() int
	ChanDir() ChanDir
	IsVariadic() bool
	Elem() Type
	Field(i int) StructField
	FieldByIndex(index []int) StructField
	FieldByName(name string) (StructField, bool)
	FieldByNameFunc(match func(string) bool) (StructField, bool)
	In(i int) Type
	Key() Type
	Len() int
	NumField() int
	NumIn() int
	NumOut() int
	Out(i int) Type

	common() *rtype
	uncommon() *uncommonType
}
```

Type provides many methods to inspect types. Read them carefully.

The second-to-last method `common()` returns `rtype`, which corresponds to `_type`. Source comments say they must stay in sync:

```golang
 // rtype must be kept in sync with ../runtime/type.go:/^type._type.
```

```golang
type rtype struct {
	size       uintptr
	ptrdata    uintptr
	hash       uint32
	tflag      tflag
	align      uint8
	fieldAlign uint8
	kind       uint8
	alg        *typeAlg
	gcdata     *byte
	str        nameOff
	ptrToThis  typeOff
}
```

All types include `rtype` for common info and add their own specifics. For example:

```golang
// arrayType represents a fixed array type.
type arrayType struct {
	rtype `reflect:"array"`
	elem  *rtype // array element type
	slice *rtype // slice type
	len   uintptr
}

// chanType represents a channel type.
type chanType struct {
	rtype `reflect:"chan"`
	elem  *rtype  // channel element type
	dir   uintptr
}
```
