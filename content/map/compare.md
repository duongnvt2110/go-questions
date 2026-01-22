---
weight: 211
title: "How to Compare Two Maps for Equality"
slug: /compare
---

Conditions for deep equality of maps:

```shell
1. both are nil
2. non-nil, same length, and point to the same map object
3. for each key, the values are deeply equal
```

Using `map1 == map2` is invalid. That syntax only checks whether a map is nil.

```golang
package main

import "fmt"

func main() {
	var m map[string]int
	var n map[string]int

	fmt.Println(m == nil)
	fmt.Println(n == nil)

	// does not compile
	//fmt.Println(m == n)
}
```

Output:

```golang
true
true
```

Therefore you must iterate through map elements and compare values for deep equality.
