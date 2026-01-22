---
weight: 208
title: "Can float Be Used as a Map Key"
slug: /float-as-key
---

Syntactically, yes. In Go, any comparable type can be a key. Except for slice, map, and function, other types are OK. That includes booleans, numbers, strings, pointers, channels, interfaces, structs, and arrays composed of those types. These types support `==` and `!=`. If `k1 == k2`, they are the same key. For structs, keys are the same only if both the hash and the literal value are equal. Values can be any type, including map.

Example:

```golang
func main() {
	m := make(map[float64]int)
	m[1.4] = 1
	m[2.4] = 2
	m[math.NaN()] = 3
	m[math.NaN()] = 3

	for k, v := range m {
		fmt.Printf("[%v, %d] ", k, v)
	}

	fmt.Printf("\nk: %v, v: %d\n", math.NaN(), m[math.NaN()])
	fmt.Printf("k: %v, v: %d\n", 2.400000000001, m[2.400000000001])
	fmt.Printf("k: %v, v: %d\n", 2.4000000000000000000000001, m[2.4000000000000000000000001])

	fmt.Println(math.NaN() == math.NaN())
}
```

Output:

```shell
[2.4, 2] [NaN, 3] [NaN, 3] [1.4, 1] 
k: NaN, v: 0
k: 2.400000000001, v: 0
k: 2.4, v: 2
false
```

We inserted 4 keys: 1.4, 2.4, NaN, NaN. Iteration prints 4 keys. Since NaN != NaN, the two NaN keys are distinct.

Then we queried keys. NaN is not found, 2.400000000001 is not found, but 2.4000000000000000000000001 is found. Strange?

From assembly we learn that when float64 is a key, it is converted to uint64 first. This uses `Float64frombits`:

```golang
// Float64frombits returns the floating point number corresponding
// the IEEE 754 binary representation b.
func Float64frombits(b uint64) float64 { return *(*float64)(unsafe.Pointer(&b)) }
```

So the float is represented in IEEE 754. For example, in assembly:

```asm
0x00bd 00189 (test18.go:9)      LEAQ    "".statictmp_0(SB), DX
0x00c4 00196 (test18.go:9)      MOVQ    DX, 16(SP)
0x00c9 00201 (test18.go:9)      PCDATA  $0, $2
0x00c9 00201 (test18.go:9)      CALL    runtime.mapassign(SB)
```

The `"".statictmp_0(SB)` variable is:

```asm
"".statictmp_0 SRODATA size=8
        0x0000 33 33 33 33 33 33 03 40
"".statictmp_1 SRODATA size=8
        0x0000 ff 3b 33 33 33 33 03 40
"".statictmp_2 SRODATA size=8
        0x0000 33 33 33 33 33 33 03 40
```

Now print bits:

```golang
package main

import (
	"fmt"
	"math"
)

func main() {
	m := make(map[float64]int)
	m[2.4] = 2

    fmt.Println(math.Float64bits(2.4))
	fmt.Println(math.Float64bits(2.400000000001))
	fmt.Println(math.Float64bits(2.4000000000000000000000001))
}
```

```shell
4612586738352862003
4612586738352864255
4612586738352862003
```

Hex:

```shell
0x4003333333333333
0x4003333333333BFF
0x4003333333333333
```

Compare with `"".statictmp_0`. The bits for 2.4 and 2.4000000000000000000000001 are identical. So the map sees them as the same key.

Now NaN:

```golang
// NaN returns an IEEE 754 ``not-a-number'' value.
func NaN() float64 { return Float64frombits(uvnan) }
```

uvnan is:

```golang
uvnan    = 0x7FF8000000000001
```

NaN is built from a constant. Why are NaNs inserted as different keys? Because of the hash function. For float64:

```golang
func f64hash(p unsafe.Pointer, h uintptr) uintptr {
	f := *(*float64)(p)
	switch {
	case f == 0:
		return c1 * (c0 ^ h) // +0, -0
	case f != f:
		return c1 * (c0 ^ h ^ uintptr(fastrand())) // any kind of NaN
	default:
		return memhash(p, h, 8)
	}
}
```

The `f != f` case is NaN, and it adds a random value. So:

```
NaN != NaN
hash(NaN) != hash(NaN)
```

Therefore NaN lookups fail, and multiple NaNs appear as distinct keys.

Conclusion: float can be a key, but due to precision it can lead to surprising behavior. Use with caution.

---

When keys are reference types, two keys are equal only if both hash and literal equality match. Example contributed by @WuMingyu:

```go
func TestT(t *testing.T) {
	type S struct {
		ID	int
	}
	s1 := S{ID: 1}
	s2 := S{ID: 1}

	var h = map[*S]int {}
	h[&s1] = 1
	t.Log(h[&s1])
	t.Log(h[&s2])
	t.Log(s1 == s2)
}
```

test output:

```shell
=== RUN   TestT
--- PASS: TestT (0.00s)
    endpoint_test.go:74: 1
    endpoint_test.go:75: 0
    endpoint_test.go:76: true
PASS

Process finished with exit code 0
```
