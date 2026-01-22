---
weight: 534
title: "How to Convert Between String and []byte with Zero Copy"
slug: /zero-conv
---

This is a classic example. We want to convert between strings and byte slices with `zero-copy`. Normally you would need to iterate over the string or byte slice and assign element by element.

To do this, we need to understand the underlying data structures of slice and string:

```golang
type StringHeader struct {
	Data uintptr
	Len  int
}

type SliceHeader struct {
	Data uintptr
	Len  int
	Cap  int
}
```

These structs are in the reflect package at `src/reflect/value.go`. As long as we share the underlying Data and Len, we can do `zero-copy`.

```golang
func string2bytes(s string) []byte {
	return *(*[]byte)(unsafe.Pointer(&s))
}
func bytes2string(b []byte) string{
	return *(*string)(unsafe.Pointer(&b))
}
```

The idea is pointer casting. The code is simple, so we will not expand further.
