---
weight: 103
title: "Slices as Function Parameters"
slug: /as-func-param
---

As mentioned earlier, a slice is a struct with three fields: len, cap, and array. They represent length, capacity, and the address of the backing array.

When a slice is passed as a function parameter, it is just a normal struct value. This is easy to understand: if you pass a slice value, the caller's slice variable itself does not change due to operations inside the function; if you pass a pointer to a slice, then the caller can see the slice variable change.

Note that whether you pass a slice or a pointer to a slice, if you modify the backing array data, the caller will observe the change. This is because the backing data is a pointer inside the slice struct. Even if the slice struct itself is not changed (the pointer value stays the same), you can still modify the data it points to. In code, this happens via operations like `s[i] = 10`.

Also note that Go only uses pass-by-value for function parameters; there is no pass-by-reference.

Here is a snippet:

```golang
package main

func main() {
	s := []int{1, 1, 1}
	f(s)
	fmt.Println(s)
}

func f(s []int) {
	// i is just a copy and cannot change elements in s
	/*for _, i := range s {
		i++
	}
	*/

	for i := range s {
		s[i] += 1
	}
}
```

Run it and the output is:

```shell
[2 2 2]
```

The original backing data was changed. We passed a copy of the slice, and inside `f`, `s` is just a copy of `main`'s `s`. Operations on the slice variable inside `f` do not change the outer slice variable itself.

To actually change the outer slice variable, you either assign the returned new slice to the original variable, or pass a pointer to the slice. For example:

```golang
package main

import "fmt"

func myAppend(s []int) []int {
	// s changes here, but it does not affect the outer s
	s = append(s, 100)
	return s
}

func myAppendPtr(s *[]int) {
	// This changes the outer s itself
	*s = append(*s, 100)
	return
}

func main() {
	s := []int{1, 1, 1}
	newS := myAppend(s)

	fmt.Println(s)
	fmt.Println(newS)

	s = newS

	myAppendPtr(&s)
	fmt.Println(s)
}
```

Output:

```shell
[1 1 1]
[1 1 1 100]
[1 1 1 100 100]
```

In `myAppend`, `s` changes but it is a value copy, so the outer `s` remains `[1 1 1]`.

`newS` is a new slice derived from `s`, so it prints `[1 1 1 100]`.

After assigning `newS` to `s`, `s` becomes the new slice. Then we pass a pointer to `s` into `myAppendPtr`, and it really changes the slice: `[1 1 1 100 100]`.
