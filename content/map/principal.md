---
weight: 201
title: "How Map Is Implemented"
slug: /principal
---

# What is a map
Wikipedia defines a map as:
> In computer science, an associative array, map, symbol table, or dictionary is an abstract data type composed of a collection of (key, value) pairs, such that each possible key appears at most once in the collection.

In short: an associative array, map, symbol table, or dictionary is an abstract data type composed of a set of `<key, value>` pairs, and each key appears at most once.

Two key points: a map is composed of `key-value` pairs; each `key` appears only once.

Operations on maps are mainly:

1. Add or insert a k-v pair
2. Remove or delete a k-v pair
3. Reassign the v for a key
4. Lookup the v for a key

In short, basic CRUD.

Map design is also called "The dictionary problem". The task is to design a data structure that maintains a set and supports insert, delete, update, and lookup. The two main approaches are `hash table` and `search tree`.

A hash table uses a hash function to assign keys to different buckets (indexes in an array). The main cost is the hash computation plus constant-time array access. In many scenarios, hash tables are fast.

Hash tables have collisions: different keys can hash to the same bucket. Common approaches are `chaining` and `open addressing`. Chaining makes each bucket a linked list; keys landing in the same bucket are inserted into the list. Open addressing probes for another empty slot in the array after a collision.

Search tree approaches usually use self-balancing trees, such as AVL trees and red-black trees. Interviewers often ask for red-black tree code, and many cannot write it themselves.

Self-balancing trees have worst-case lookup complexity O(logN), while hash tables have worst-case O(N). But the average lookup time for hash tables is O(1) if the hash function is good, and the worst case is rare. Also, traversing a self-balancing tree returns keys in order, while hash tables are unordered.

# How map is implemented under the hood

First, the Go version used here:

```shell
go version go1.9.2 darwin/amd64
```

Go uses a hash table and resolves collisions with chaining.

Next we explore the core principles and internal structure.

## Map memory model
In the source, the map structure is hmap (short for hashmap):

```golang
// A header for a Go map.
type hmap struct {
    // number of elements; len(map) returns this
	count     int
	flags     uint8
	// log_2 of number of buckets
	B         uint8
	// approximate number of overflow buckets
	noverflow uint16
	// random seed for hashing
	hash0     uint32
    // pointer to buckets array, size 2^B
    // nil if count == 0
	buckets    unsafe.Pointer
	// for same-size growth, buckets and oldbuckets are same length
	// for doubling, buckets is twice oldbuckets
	oldbuckets unsafe.Pointer
	// progress of evacuation; buckets below this have been migrated
	nevacuate  uintptr
	extra *mapextra // optional fields
}
```

`B` is log2 of the buckets array length, so the number of buckets is 2^B. Each bucket stores keys and values (explained below).

`buckets` points to a structure:

```golang
type bmap struct {
	tophash [bucketCnt]uint8
}
```

But this is only the surface structure in src/runtime/hashmap.go. The compiler expands it to a concrete structure:

```golang
type bmap struct {
    topbits  [8]uint8
    keys     [8]keytype
    values   [8]valuetype
    pad      uintptr
    overflow uintptr
}
```

`bmap` is a "bucket". Each bucket holds up to 8 keys. Keys land in the same bucket because their hashes fall into the same class. Within a bucket, the high 8 bits of the hash decide which slot the key occupies (there are 8 slots).

Overall picture:

![hashmap bmap](../assets/0.png)

When map key and value are both non-pointers and their sizes are < 128 bytes, bmap is marked as pointer-free, so GC can avoid scanning the entire hmap. But bmap has an `overflow` pointer, which breaks the pointer-free assumption, so overflow is moved to the extra field.

```golang
type mapextra struct {
	// overflow[0] contains overflow buckets for hmap.buckets.
	// overflow[1] contains overflow buckets for hmap.oldbuckets.
	overflow [2]*[]*bmap

	// nextOverflow contains preallocated overflow buckets
	nextOverflow *bmap
}
```

bmap is where key-value pairs live. Let's zoom in.

![bmap struct](../assets/1.png)

This is the bucket memory model. `HOB Hash` is the top hash. Note that keys and values are grouped separately rather than interleaved `key/value/key/value/...`. The source notes that this can avoid padding in some cases, saving memory.

Example map:

```golang
map[int64]int8
```

If stored as `key/value/key/value/...`, each key/value pair would need 7 bytes of padding. Grouping keys together and values together (`key/key/.../value/value/...`) needs only one padding at the end.

Each bucket can hold up to 8 key-value pairs. If a 9th pair lands in the bucket, an overflow bucket is allocated and linked via `overflow`.

## Creating a map
At the language level, creating a map is simple:

```golang
ageMp := make(map[string]int)
// specify length
ageMp := make(map[string]int, 8)

// ageMp is nil; adding elements panics
var ageMp map[string]int
```

From assembly, the underlying function is `makemap`. It initializes the hmap fields such as B and the hash seed hash0.

```golang
func makemap(t *maptype, hint int64, h *hmap, bucket unsafe.Pointer) *hmap {
	// omit checks...

	// find a B so that the load factor is in range
	B := uint8(0)
	for ; overLoadFactor(hint, B); B++ {
	}

	// initialize hash table
	// if B == 0, buckets are allocated later
	// large allocations take longer
	buckets := bucket
	var extra *mapextra
	if B != 0 {
		var nextOverflow *bmap
		buckets, nextOverflow = makeBucketArray(t, B)
		if nextOverflow != nil {
			extra = new(mapextra)
			extra.nextOverflow = nextOverflow
		}
	}

	// initialize hmap
	if h == nil {
		h = (*hmap)(newobject(t.hmap))
	}
	h.count = 0
	h.B = B
	h.extra = extra
	h.flags = 0
	h.hash0 = fastrand()
	h.buckets = buckets
	h.oldbuckets = nil
	h.nevacuate = 0
	h.noverflow = 0

	return h
}
```

[Follow-up 1] What is the difference between slice and map as function parameters?

Note the return type: `*hmap`, a pointer. By contrast, `makeslice` returns a `slice` struct:

```golang
func makeslice(et *_type, len, cap int) slice
```

Recall the slice struct:

```golang
// runtime/slice.go
type slice struct {
    array unsafe.Pointer // element pointer
    len   int // length
    cap   int // capacity
}
```

The struct contains a pointer to the underlying data.

Because makemap returns a pointer and makeslice returns a struct, the behavior differs: when map and slice are passed as function parameters, operations on the map inside the function affect the original map, but operations on the slice do not (as discussed in the slice article).

The main reason: one is a pointer (`*hmap`), the other is a struct (`slice`). Go passes arguments by value. Inside the function, arguments are copied. A copied `*hmap` still points to the same map, so modifications affect the original. A copied `slice` is a new slice value, and modifications to the slice variable do not affect the original variable.

## Hash function
A key point in maps is the choice of hash function. At program startup, Go checks whether the CPU supports AES. If so, it uses AES hash; otherwise it uses memhash. This happens in `alginit()` in `src/runtime/alg.go`.

> Hash functions can be cryptographic or non-cryptographic.
> Cryptographic functions are used for encryption and digests, such as md5, sha1, sha256, aes256.
> Non-cryptographic functions are used for lookup, which is the case for maps.
> The main considerations are performance and collision probability.

Earlier we discussed the _type structure:

```golang
type _type struct {
	size       uintptr
	ptrdata    uintptr // size of memory prefix holding all pointers
	hash       uint32
	tflag      tflag
	align      uint8
	fieldalign uint8
	kind       uint8
	alg        *typeAlg
	gcdata    *byte
	str       nameOff
	ptrToThis typeOff
}
```

The `alg` field is related to hashing. It points to:

```golang
// src/runtime/alg.go
type typeAlg struct {
	// (ptr to object, seed) -> hash
	hash func(unsafe.Pointer, uintptr) uintptr
	// (ptr to object A, ptr to object B) -> ==?
	equal func(unsafe.Pointer, unsafe.Pointer) bool
}
```

typeAlg contains two functions: hash computes a hash value, and equal determines whether two values are equal.

For string, the functions are:

```golang
func strhash(a unsafe.Pointer, h uintptr) uintptr {
	x := (*stringStruct)(a)
	return memhash(x.str, h, uintptr(x.len))
}

func strequal(p, q unsafe.Pointer) bool {
	return *(*string)(p) == *(*string)(q)
}
```

Based on the key type, the _type.alg field is set to the corresponding hash and equal functions.

## Key lookup process
A key is hashed to a 64-bit value (on 64-bit machines). When determining the bucket, Go uses only the lowest B bits. Recall B: if B = 5, the bucket array length is 2^5 = 32.

For example, suppose the hash is:

```shell
 10010111 | 000011110110110010001111001010100010010110010101010 │ 01010
```

The last 5 bits are `01010`, value 10, so this key goes into bucket 10. This is effectively a modulo operation, but bit operations are used instead for speed.

Then the high 8 bits of the hash decide the slot inside the bucket when searching for an existing key. At first, the bucket is empty, so a new key is placed in the first free slot.

Buckets are numbered. When two keys land in the same bucket, it is a collision. The resolution is chaining: find the first empty slot in the bucket, then continue into overflow buckets if needed. Lookup first finds the bucket, then scans keys in the bucket.

This diagram is from Cao Da's GitHub blog (original is ASCII art). See the references if interested.

![mapacess](../assets/2.png)

In the figure, B = 5, so there are 32 buckets. Compute the hash of the key, use the low 5 bits `00110` to select bucket 6. Then use the high 8 bits `10010111` (decimal 151) to find a matching tophash in bucket 6. It matches slot 2, and lookup ends.

If not found in the bucket and overflow is not nil, continue searching overflow buckets until found or exhausted.

Let's look at the source. From assembly we see that key lookup uses the `mapaccess` family. The functions are similar; differences are covered later. Here is `mapaccess1`:

```golang
func mapaccess1(t *maptype, h *hmap, key unsafe.Pointer) unsafe.Pointer {
	// ......
	
	// if h is empty, return zero value
	if h == nil || h.count == 0 {
		return unsafe.Pointer(&zeroVal[0])
	}
	
	// concurrent read/write check
	if h.flags&hashWriting != 0 {
		throw("concurrent map read and map write")
	}
	
	// hash algorithm determined at compile time by key type
	alg := t.key.alg
	
	// compute hash with hash0 seed
	hash := alg.hash(key, uintptr(h.hash0))
	
	// if B=5, m is 31 (all 1s)
	// bucket number determined by low bits of hash
	m := uintptr(1)<<h.B - 1
	
	// b is bucket address
	b := (*bmap)(add(h.buckets, (hash&m)*uintptr(t.bucketsize)))
	
	// if oldbuckets != nil, map is growing
	if c := h.oldbuckets; c != nil {
	    // if not same-size growth
		if !h.sameSizeGrow() {
			// new bucket count is double
			m >>= 1
		}
		
		// bucket in old map
		oldb := (*bmap)(add(c, (hash&m)*uintptr(t.bucketsize)))
		
		// if old bucket not evacuated, search old bucket
		if !evacuated(oldb) {
			b = oldb
		}
	}
	
	// high 8 bits of hash
	top := uint8(hash >> (sys.PtrSize*8 - 8))
	
	// add minTopHash
	if top < minTopHash {
		top += minTopHash
	}
	for {
	    // iterate 8 slots in bucket
		for i := uintptr(0); i < bucketCnt; i++ {
		    // tophash mismatch, continue
			if b.tophash[i] != top {
				continue
			}
			// tophash matches, locate key
			k := add(unsafe.Pointer(b), dataOffset+i*uintptr(t.keysize))
			// key is indirect
			if t.indirectkey {
				// dereference
				k = *((*unsafe.Pointer)(k))
			}
			// if key equal
			if alg.equal(key, k) {
			    // locate value
				v := add(unsafe.Pointer(b), dataOffset+bucketCnt*uintptr(t.keysize)+i*uintptr(t.valuesize))
				// value dereference
				if t.indirectvalue {
					v = *((*unsafe.Pointer)(v))
				}
				return v
			}
		}
		
		// scan overflow buckets
		b = b.overflow(t)
		// none left, return zero value
		if b == nil {
			return unsafe.Pointer(&zeroVal[0])
		}
	}
}
```

The function returns a pointer to h[key]. If h has no such key, it returns the zero value of the value type, not nil.

The code is straightforward. Follow the comments step by step.

Here is how key and value are located in a bucket:

```golang
// key location
k := add(unsafe.Pointer(b), dataOffset+i*uintptr(t.keysize))

// value location
v := add(unsafe.Pointer(b), dataOffset+bucketCnt*uintptr(t.keysize)+i*uintptr(t.valuesize))
```

`b` is the bmap address. In source it contains only tophash, but the compiler expands it to include key, value, overflow, etc. dataOffset is the offset of keys from the start of bmap:

```golang
dataOffset = unsafe.Offsetof(struct {
		b bmap
		v int64
	}{}.v)
```

So the key start address is unsafe.Pointer(b)+dataOffset. The i-th key address adds i*keysize. Values come after all keys, so the i-th value adds the total key size plus i*valuesize. With this, the formulas make sense.

Now about the loop structure. The outer loop is infinite. It traverses the bucket chain via:

```golang
b = b.overflow(t)
```

When a specific bucket is selected, the inner loop scans all cells (slots). There are bucketCnt=8 slots. The flow:

![mapacess loop](../assets/3.png)

About minTopHash: if a cell's tophash is less than minTopHash, it indicates migration status. Because that status value is stored in the tophash array, a normal hash is offset by minTopHash. That way we can distinguish normal top hash values from status markers.

The following values represent bucket states:

```golang
// empty cell, initial bucket state
empty          = 0
// empty cell, already evacuated to new bucket
evacuatedEmpty = 1
// key,value evacuated, keys are in low half of new bucket
evacuatedX     = 2
// same, keys are in high half
evacuatedY     = 3
// minimum normal tophash
minTopHash     = 4
```

The function used to check if a bucket is evacuated:

```golang
func evacuated(b *bmap) bool {
	h := b.tophash[0]
	return h > empty && h < minTopHash
}
```

It checks the first tophash value. If it is in (0,4), it means the bucket's keys have been evacuated.
