---
weight: 202
title: "How Two Forms of map Get Are Implemented"
slug: /get
---

In Go, there are two ways to read from a map: with comma and without comma. When the key is not present, the comma form returns a bool indicating whether the key exists; the non-comma form returns the zero value of the value type. If the value type is int, it returns 0; if string, it returns an empty string.

```golang
package main

import "fmt"

func main() {
	ageMap := make(map[string]int)
	ageMap["qcrao"] = 18

    // without comma
	age1 := ageMap["stefno"]
	fmt.Println(age1)

    // with comma
	age2, ok := ageMap["stefno"]
	fmt.Println(age2, ok)
}
```

Output:

```shell
0
0 false
```

How is this implemented? The compiler rewrites the two forms to two different runtime functions.

```golang
// src/runtime/hashmap.go
func mapaccess1(t *maptype, h *hmap, key unsafe.Pointer) unsafe.Pointer
func mapaccess2(t *maptype, h *hmap, key unsafe.Pointer) (unsafe.Pointer, bool)
```

The naming is simple: suffix 1 and 2. `mapaccess2` returns an extra bool. The code is otherwise identical, except it returns false or true.

Additionally, based on key type, the compiler uses specialized functions for lookup, insert, and delete to improve performance:

| key type | lookup |
|---|---|
| uint32 | mapaccess1_fast32(t *maptype, h *hmap, key uint32) unsafe.Pointer |
| uint32 | mapaccess2_fast32(t *maptype, h *hmap, key uint32) (unsafe.Pointer, bool) |
| uint64 | mapaccess1_fast64(t *maptype, h *hmap, key uint64) unsafe.Pointer |
| uint64 | mapaccess2_fast64(t *maptype, h *hmap, key uint64) (unsafe.Pointer, bool) |
| string | mapaccess1_faststr(t *maptype, h *hmap, ky string) unsafe.Pointer |
| string | mapaccess2_faststr(t *maptype, h *hmap, ky string) (unsafe.Pointer, bool) |

These functions take concrete types (uint32, uint64, string). Because the key type is known, memory layout is clear and the code can be more efficient.

These functions are in `src/runtime/hashmap_fast.go`.
