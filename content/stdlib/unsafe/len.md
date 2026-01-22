---
weight: 532
title: "How to Use unsafe to Get Slice and Map Lengths"
slug: /len
---

# Get slice length
From the earlier [article](https://mp.weixin.qq.com/s/MTZ0C9zYsNrb8wyIm2D8BA) on slices, we know the slice header definition:

```golang
// runtime/slice.go
type slice struct {
    array unsafe.Pointer // element pointer
    len   int // length
    cap   int // capacity
}
```

Creating a slice with `make` calls `makeslice`, which returns a slice struct:

```golang
func makeslice(et *_type, len, cap int) slice
```

So we can use unsafe.Pointer and uintptr conversions to read the slice fields.

```golang
func main() {
	s := make([]int, 9, 20)
	var Len = *(*int)(unsafe.Pointer(uintptr(unsafe.Pointer(&s)) + uintptr(8)))
	fmt.Println(Len, len(s)) // 9 9

	var Cap = *(*int)(unsafe.Pointer(uintptr(unsafe.Pointer(&s)) + uintptr(16)))
	fmt.Println(Cap, cap(s)) // 20 20
}
```

The conversion flow for Len and Cap is:

```golang
Len: &s => pointer => uintptr => pointer => *int => int
Cap: &s => pointer => uintptr => pointer => *int => int
```

# Get map length
Now look at map from the previous article:

```golang
type hmap struct {
	count     int
	flags     uint8
	B         uint8
	noverflow uint16
	hash0     uint32

	buckets    unsafe.Pointer
	oldbuckets unsafe.Pointer
	nevacuate  uintptr

	extra *mapextra
}
```

Unlike slices, `makemap` returns a pointer to hmap:

```golang
func makemap(t *maptype, hint int64, h *hmap, bucket unsafe.Pointer) *hmap
```

We can still use unsafe.Pointer and uintptr to read hmap fields, but now count becomes a double pointer:

```golang
func main() {
	mp := make(map[string]int)
	mp["qcrao"] = 100
	mp["stefno"] = 18

	count := **(**int)(unsafe.Pointer(&mp))
	fmt.Println(count, len(mp)) // 2 2
}
```

The conversion flow for count:

```golang
&mp => pointer => **int => int
```
