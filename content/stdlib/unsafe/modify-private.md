---
weight: 533
title: "How to Use unsafe to Modify Private Fields"
slug: /modify-private
---

For a struct, you can use the offset of a field to compute its address. By reading or writing the memory at that address, you can change the field value.

A memory allocation fact: a struct is allocated as a contiguous block of memory, and the struct's address is the address of its first field.

Example:

```golang
package main

import (
	"fmt"
	"unsafe"
)

type Programmer struct {
	name string
	language string
}

func main() {
	p := Programmer{"stefno", "go"}
	fmt.Println(p)
	
	name := (*string)(unsafe.Pointer(&p))
	*name = "qcrao"

	lang := (*string)(unsafe.Pointer(uintptr(unsafe.Pointer(&p)) + unsafe.Offsetof(p.language)))
	*lang = "Golang"

	fmt.Println(p)
}
```

Output:

```shell
{stefno go}
{qcrao Golang}
```

`name` is the first field of the struct, so you can directly treat `&p` as `*string`. This is the same principle used earlier when reading the map `count` field.

For private fields, unsafe.Pointer allows us to change their values.

If we extend `Programmer` with an extra field:

```golang
type Programmer struct {
	name string
	age int
	language string
}
```

And place it in another package, then in `main` all fields are unexported and cannot be modified directly. But with `unsafe.Sizeof()` we can compute field offsets and write memory directly.

```golang
func main() {
	p := Programmer{"stefno", 18, "go"}
	fmt.Println(p)

	lang := (*string)(unsafe.Pointer(uintptr(unsafe.Pointer(&p)) + unsafe.Sizeof(int(0)) + unsafe.Sizeof(string(""))))
	*lang = "Golang"

	fmt.Println(p)
}
```

Output:

```shell
{stefno 18 go}
{stefno 18 Golang}
```
