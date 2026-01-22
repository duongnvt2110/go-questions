---
weight: 101
title: "What Are the Similarities and Differences Between Arrays and Slices"
slug: /vs-array
---

A slice is backed by an array. A slice is a wrapper around an array and describes a segment of that array. Both can access elements by index.

Arrays are fixed-length. Once the length is defined, it cannot be changed. In Go, arrays are not common because length is part of the type, which limits expressiveness. For example, [3]int and [4]int are different types.

Slices are flexible and can grow dynamically. The slice type is independent of its length.

An array is a contiguous block of memory. A slice is actually a struct with three fields: length, capacity, and the backing array.

```golang
// runtime/slice.go
type slice struct {
	array unsafe.Pointer // element pointer
	len   int // length
	cap   int // capacity
}
```

The slice data structure looks like this:

![slice data structure](../assets/0.png)

Note that the backing array can be shared by multiple slices, so modifying elements in one slice can affect other slices.

[Follow-up 1]
Are [3]int and [4]int the same type?

No. Because array length is part of the type, which is one key difference from slices.

[Follow-up 2]
What is the output of the following code?

Note: This example is from Yu Hen's "Go Learning Notes" (4th ed., p. 43). Here we extend it and analyze with diagrams.

```golang
package main

import "fmt"

func main() {
	slice := []int{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
	s1 := slice[2:5]
	s2 := s1[2:6:7]

	s2 = append(s2, 100)
	s2 = append(s2, 200)

	s1[2] = 20

	fmt.Println(s1)
	fmt.Println(s2)
	fmt.Println(slice)
}
```

Result:

```shell
[2 3 20]
[4 5 6 7 100 200]
[0 1 2 3 20 5 6 7 100 9]
```

`s1` ranges from index 2 (inclusive) to index 5 (exclusive) of `slice` (so elements up to index 4). Its length is 3, and its capacity extends to the end of the array, so it is 8.
`s2` ranges from index 2 (inclusive) to index 6 (exclusive) of `s1` (so elements up to index 5). Its capacity extends to index 7 (exclusive, i.e., up to index 6), so it is 5.

![slice origin](../assets/1.png)

Next, append 100 to `s2`:

```golang
s2 = append(s2, 100)
```

`s2` has just enough capacity, so it appends in place. This modifies the backing array, which is visible to both the array and `s1`.

![append 100](../assets/2.png)

Append 200 to `s2` again:

```golang
s2 = append(s2, 200)
```

Now `s2` runs out of capacity and must grow. It allocates a new backing array, copies the elements, and increases its capacity. To accommodate future appends, it reserves some buffer, doubling the capacity to 10.

![append 200](../assets/3.png)

Finally, modify `s1` at index 2:

```golang
s1[2] = 20
```

This only affects the original backing array. It no longer affects `s2`, which has moved to a new backing array.

![s1[2]=20](../assets/4.png)

One more point: printing `s1` shows only elements within its length. So it prints three elements even though the backing array has more.
