---
weight: 102
title: "How Does Slice Capacity Grow"
slug: /grow
---

Slice growth usually happens after appending elements. Appending uses the `append` function.

First, look at the `append` signature:

```golang
func append(slice []Type, elems ...Type) []Type
```

`append` accepts a variable number of arguments, so you can append multiple values to a slice. You can also pass a slice with `...` to append all its elements.

```golang
slice = append(slice, elem1, elem2)
slice = append(slice, anotherSlice...)
```

`append` returns a new slice. The Go compiler does not allow calling `append` without using its return value.

```golang
append(slice, elem1, elem2)
append(slice, anotherSlice...)
```

So the above usage is incorrect and will not compile.

Appending to a slice means adding elements to the backing array. But the backing array has a fixed length. If `len-1` already points to the last element, you cannot add more.

At that point, the slice moves to a new memory location. The new backing array length increases so it can hold new elements. To prepare for future appends, the new backing array reserves extra buffer. Otherwise every append would trigger a move, which would be too costly.

There is a pattern to the extra buffer. Before Go 1.18, most articles described slice growth like this:

> When the old slice capacity is less than `1024`, the new capacity becomes `2` times the old capacity. When the old capacity is greater than `1024`, the new capacity becomes `1.25` times the old capacity.

After Go 1.18, the growth strategy became:

> When old capacity (`oldcap`) is less than 256, new capacity (`newcap`) is 2 times old capacity. When old capacity is at least 256, new capacity is `oldcap + (oldcap + 3*256)/4`.

To illustrate, here is a small toy program:

```golang
package main

import "fmt"

func main() {
	s := make([]int, 0)

	oldCap := cap(s)

	for i := 0; i < 2048; i++ {
		s = append(s, i)

		newCap := cap(s)

		if newCap != oldCap {
			fmt.Printf("[%d -> %4d] cap = %-4d  |  after append %-4d  cap = %-4d\n", 0, i-1, oldCap, i, newCap)
			oldCap = newCap
		}
	}
}
```

We start with an empty slice, repeatedly append, record capacity changes, and print the old and new capacities. This lets us observe the pattern.

Output (before Go 1.18):

```shell
[0 ->   -1] cap = 0     |  after append 0     cap = 1   
[0 ->    0] cap = 1     |  after append 1     cap = 2   
[0 ->    1] cap = 2     |  after append 2     cap = 4   
[0 ->    3] cap = 4     |  after append 4     cap = 8   
[0 ->    7] cap = 8     |  after append 8     cap = 16  
[0 ->   15] cap = 16    |  after append 16    cap = 32  
[0 ->   31] cap = 32    |  after append 32    cap = 64  
[0 ->   63] cap = 64    |  after append 64    cap = 128 
[0 ->  127] cap = 128   |  after append 128   cap = 256 
[0 ->  255] cap = 256   |  after append 256   cap = 512 
[0 ->  511] cap = 512   |  after append 512   cap = 1024
[0 -> 1023] cap = 1024  |  after append 1024  cap = 1280
[0 -> 1279] cap = 1280  |  after append 1280  cap = 1696
[0 -> 1695] cap = 1696  |  after append 1696  cap = 2304
```

Output (Go 1.18):

```shell
[0 ->   -1] cap = 0     |  after append 0     cap = 1
[0 ->    0] cap = 1     |  after append 1     cap = 2   
[0 ->    1] cap = 2     |  after append 2     cap = 4   
[0 ->    3] cap = 4     |  after append 4     cap = 8   
[0 ->    7] cap = 8     |  after append 8     cap = 16  
[0 ->   15] cap = 16    |  after append 16    cap = 32  
[0 ->   31] cap = 32    |  after append 32    cap = 64  
[0 ->   63] cap = 64    |  after append 64    cap = 128 
[0 ->  127] cap = 128   |  after append 128   cap = 256 
[0 ->  255] cap = 256   |  after append 256   cap = 512 
[0 ->  511] cap = 512   |  after append 512   cap = 848 
[0 ->  847] cap = 848   |  after append 848   cap = 1280
[0 -> 1279] cap = 1280  |  after append 1280  cap = 1792
[0 -> 1791] cap = 1792  |  after append 1792  cap = 2560
```

From the results we can see that before Go 1.18:

When old capacity `oldcap` is less than 1024, the new capacity `newcap` is indeed 2 times `oldcap`.

But when `oldcap` is greater than or equal to 1024, it changes. When we appended element `1280`, the old capacity was 1280 and `newcap` became 1696, which is not 1.25 times (1696/1280 = 1.325). After appending 1696, the new capacity 2304 is also not 1.25 times 1696.

After Go 1.18:

When old capacity `oldcap` is less than 256, `newcap` is 2 times `oldcap`.

But when `oldcap` is at least 256, it changes. When we appended element `512`, the old capacity was 512 and became 848, which does not match `newcap = oldcap + (oldcap + 3*256)/4` (512 + (512 + 3*256)/4 = 832). After appending 848, the new capacity 1280 is also not what the formula predicts (1252).

So are the growth rules in many articles incorrect? Let's check the source. Source code leaves no secrets.

As seen in the assembly earlier, when appending to a slice and capacity is insufficient, it calls `growslice`, so we can inspect it directly.

**Go 1.9.5**

```golang
// go 1.9.5 src/runtime/slice.go:82
func growslice(et *_type, old slice, cap int) slice {
    // ......
    newcap := old.cap
	doublecap := newcap + newcap
	if cap > doublecap {
		newcap = cap
	} else {
		if old.len < 1024 {
			newcap = doublecap
		} else {
			for newcap < cap {
				newcap += newcap / 4
			}
		}
	}
	// ......
	
	capmem = roundupsize(uintptr(newcap) * ptrSize)
	newcap = int(capmem / ptrSize)
}
```

**Go 1.18**

```golang
// go 1.18 src/runtime/slice.go:178
func growslice(et *_type, old slice, cap int) slice {
    // ......
    newcap := old.cap
	doublecap := newcap + newcap
	if cap > doublecap {
		newcap = cap
	} else {
		const threshold = 256
		if old.cap < threshold {
			newcap = doublecap
		} else {
			for 0 < newcap && newcap < cap {
                // Transition from growing 2x for small slices
				// to growing 1.25x for large slices. This formula
				// gives a smooth-ish transition between the two.
				newcap += (newcap + 3*threshold) / 4
			}
			if newcap <= 0 {
				newcap = cap
			}
		}
	}
	// ......
    
	capmem = roundupsize(uintptr(newcap) * ptrSize)
	newcap = int(capmem / ptrSize)
}
```

See it? If you only read the first half, the commonly described `newcap` rules are correct. But in the second half, `newcap` is aligned for memory, which is related to the allocator strategy. After alignment, the new capacity is greater than or equal to the computed `newcap` from the first half.

Then Go's memory manager allocates memory, copies the old slice's data, and appends the new elements to the new backing array.

Finally, `growslice` returns a new slice. Its length does not change, but its capacity increases.

[Follow-up 1]

Here is an example from [this article](https://jiajunhuang.com/articles/2017_07_18-golang_slice.md.html):

```golang
package main

import "fmt"

func main() {
    s := []int{5}
    s = append(s, 7)
    s = append(s, 9)
    x := append(s, 11)
    y := append(s, 12)
    fmt.Println(s, x, y)
}
```

| Code | Slice state |
|---|---|
| s := []int{5} | s has one element: `[5]` |
| s = append(s, 7) | s grows, capacity becomes 2, `[5, 7]` |
| s = append(s, 9) | s grows, capacity becomes 4, `[5, 7, 9]`. Note: s length is 3 |
| x := append(s, 11) | There is still room in the backing array, so it does not grow. The backing array becomes `[5, 7, 9, 11]`. Now s = `[5, 7, 9]` with cap 4; x = `[5, 7, 9, 11]` with cap 4. s is unchanged |
| y := append(s, 12) | Append at the tail of s. Since len is 3 and cap is 4, it writes index 3. Result: s = `[5, 7, 9]`, y = `[5, 7, 9, 12]`, x = `[5, 7, 9, 12]`. x and y both have len 4 and cap 4 |

So the final output is:

```shell
[5 7 9] [5 7 9 12] [5 7 9 12]
```

Note that `append` returns a new slice and does not mutate the input slice variable itself.

[Follow-up 2]

Another example about `append`, from [Golang slice growth rules](https://jodezer.github.io/2017/05/golangSlice%E7%9A%84%E6%89%A9%E5%AE%B9%E8%A7%84%E5%88%99).

```golang
package main

import "fmt"

func main() {
	s := []int{1,2}
	s = append(s,4,5,6)
	fmt.Printf("len=%d, cap=%d",len(s),cap(s))
}
```

Output:

```shell
len=5, cap=6
```

If we followed the common rule that capacity doubles while the original capacity is less than 1024, then adding element 4 would make capacity 4, adding element 5 would keep it 4, and adding element 6 would double it to 8. That would produce:

```shell
len=5, cap=8
```

This is incorrect. Let's see why, again in code:

```golang
// go 1.9.5 src/runtime/slice.go:82
func growslice(et *_type, old slice, cap int) slice {
    // ......
    newcap := old.cap
	doublecap := newcap + newcap
	if cap > doublecap {
		newcap = cap
	} else {
		// ......
	}
	// ......
	
	capmem = roundupsize(uintptr(newcap) * ptrSize)
	newcap = int(capmem / ptrSize)
}
```

The parameters are: element type, old slice, and the minimum required capacity for the new slice.

In this example, `s` has len and cap 2. After appending three elements, the length is 5, so the minimum capacity is 5. That is the third parameter to `growslice`: cap = 5. Meanwhile, `doublecap` is 4, so `cap > doublecap` and `newcap` becomes 5.

Then `roundupsize` is called with 40 (ptrSize is 8 on 64-bit machines).

Now consider memory alignment in `roundupsize`:

```golang
// src/runtime/msize.go:13
func roundupsize(size uintptr) uintptr {
	if size < _MaxSmallSize {
		if size <= smallSizeMax-8 {
			return uintptr(class_to_size[size_to_class8[(size+smallSizeDiv-1)/smallSizeDiv]])
		} else {
			//......
		}
	}
    //......
}

const _MaxSmallSize = 32768
const smallSizeMax = 1024
const smallSizeDiv = 8
```

So the return value is:

```golang
class_to_size[size_to_class8[(size+smallSizeDiv-1)/smallSizeDiv]]
```

These two arrays are part of Go's allocator. `class_to_size` maps a span class to an object size, and `size_to_class8` maps a size to its span class.

```golang
var size_to_class8 = [smallSizeMax/smallSizeDiv + 1]uint8{0, 1, 2, 3, 4, 5, 5, 6, 6, 7, 7, 8, 8, 9, 9, 10, 10, 11, 11, 12, 12, 13, 13, 14, 14, 15, 15, 16, 16, 17, 17, 18, 18, 19, 19, 19, 19, 20, 20, 20, 20, 21, 21, 21, 21, 22, 22, 22, 22, 23, 23, 23, 23, 24, 24, 24, 24, 25, 25, 25, 25, 26, 26, 26, 26, 27, 27, 27, 27, 27, 27, 27, 27, 28, 28, 28, 28, 28, 28, 28, 28, 29, 29, 29, 29, 29, 29, 29, 29, 30, 30, 30, 30, 30, 30, 30, 30, 31, 31, 31, 31, 31, 31, 31, 31, 31, 31, 31, 31, 31, 31, 31, 31, 32, 32, 32, 32, 32, 32, 32, 32, 32, 32, 32, 32, 32, 32, 32, 32}

var class_to_size = [_NumSizeClasses]uint16{0, 8, 16, 24, 32, 48, 64, 80, 96, 112, 128, 144, 160, 176, 192, 208, 224, 240, 256, 288, 320, 352, 384, 416, 448, 480, 512, 576, 640, 704, 768, 896, 1024, 1152, 1280, 1408, 1536, 1792, 2048, 2304, 2688, 3072, 3200, 3456, 4096, 4864, 5376, 6144, 6528, 6784, 6912, 8192, 9472, 9728, 10240, 10880, 12288, 13568, 14336, 16384, 18432, 19072, 20480, 21760, 24576, 27264, 28672, 32768}
```

We passed size = 40, so `(size+smallSizeDiv-1)/smallSizeDiv = 5`. `size_to_class8[5]` is 5, and `class_to_size[5]` is 48.

So the final new capacity is 6:

```golang
newcap = int(capmem / ptrSize) // 6
```

We will not expand on the origin of these two "magic arrays" here.

[Follow-up 2]
What happens when you append to a nil slice? Why?

Both a nil slice and an empty slice can grow via `append`. Ultimately they call `mallocgc` to request memory from Go's memory manager, then assign that memory to the slice. The nil or empty slice then becomes a "real" slice with a backing array.
