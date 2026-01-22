---
weight: 210
title: "Can You Take the Address of a Map Element"
slug: /element-address
---

You cannot take the address of a map key or value. The following code does not compile:

```golang
package main

import "fmt"

func main() {
	m := make(map[string]int)

	fmt.Println(&m["qcrao"])
}
```

Compile error:

```shell
./main.go:8:14: cannot take the address of m["qcrao"]
```

Even if you obtain the address via hacks like unsafe.Pointer, you cannot keep it for long. When the map grows, keys and values move, so saved addresses become invalid.
