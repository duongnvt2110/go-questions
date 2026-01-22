---
weight: 525
title: "How to Compare Two Objects for Deep Equality"
slug: /compare
---

Go provides a function for deep equality:

```golang
func DeepEqual(x, y interface{}) bool
```

`DeepEqual` accepts two interfaces, so it can compare any types. It returns true/false for deep equality.

First, if the types differ, even if underlying types and values are identical, they are not deeply equal.

```golang
type MyInt int
type YourInt int

func main() {
	m := MyInt(1)
	y := YourInt(1)

	fmt.Println(reflect.DeepEqual(m, y)) // false
}
```

m and y both have underlying int and value 1, but their static types differ, so DeepEqual is false.

The source comments summarize DeepEqual behavior by type:

| Type | Deep equality condition |
|---|---|
| Array | elements at same index are deeply equal |
| Struct | corresponding fields (exported and unexported) are deeply equal |
| Func | both are nil |
| Interface | stored concrete values are deeply equal |
| Map | (1) both nil; or (2) non-nil, same length, same map object; or values for corresponding keys are deeply equal |
| Pointer | (1) == is true; or (2) values pointed to are deeply equal |
| Slice | (1) both nil; or (2) non-nil, same length, same underlying array element (&x[0]==&y[0]) or elements at same index are deeply equal |
| numbers, bools, strings, channels | == is true |

In general, DeepEqual recursively compares values with ==.

But there are exceptions: func is not comparable except nil; float equality can be tricky; structs/interfaces/arrays containing func or float also complicate comparisons.

For pointers: if pointers are equal, DeepEqual is true regardless of what they point to (even if func/float). Similarly, two variables pointing to the same slice or map are deeply equal regardless of contents.

For cyclic types (e.g., cyclic lists), DeepEqual marks visited pairs to avoid infinite recursion. If a pair has been compared before, it returns true.

Source:

```golang
func DeepEqual(x, y interface{}) bool {
	if x == nil || y == nil {
		return x == y
	}
	v1 := ValueOf(x)
	v2 := ValueOf(y)
	if v1.Type() != v2.Type() {
		return false
	}
	return deepValueEqual(v1, v2, make(map[visit]bool), 0)
}
```

It first checks nils. Then it compares types (dynamic types). If different, return false. The core is `deepValueEqual`.

The logic is a switch over types, recursively calling deepValueEqual until it reaches primitive types.

A slightly complex example: map comparison:

```golang
// deepValueEqual
// ......

case Map:
	if v1.IsNil() != v2.IsNil() {
		return false
	}
	if v1.Len() != v2.Len() {
		return false
	}
	if v1.Pointer() == v2.Pointer() {
		return true
	}
	for _, k := range v1.MapKeys() {
		val1 := v1.MapIndex(k)
		val2 := v2.MapIndex(k)
		if !val1.IsValid() || !val2.IsValid() || !deepValueEqual(v1.MapIndex(k), v2.MapIndex(k), visited, depth+1) {
			return false
		}
	}
	return true
	
// ......	
```

This matches the table above.

`visited` is a map that records pairs already compared:

```golang
type visit struct {
	a1  unsafe.Pointer
	a2  unsafe.Pointer
	typ Type
}

map[visit]bool
```

If a pair appears again, it returns true to avoid cycles.
