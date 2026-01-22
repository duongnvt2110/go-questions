---
weight: 206
title: "How Map Growth Works"
slug: /extend
---

The purpose of a hash table is fast lookup. As more keys are added, collisions increase. The 8 cells in a bucket fill up, and lookup/insert/delete become less efficient. The ideal case is one key per bucket for O(1), but that wastes too much space.

Go uses 8 keys per bucket, and then uses tophash to locate a key within a bucket. That trades some time for space.

But there must be a balance. If too many keys land in one bucket, the structure degenerates into a linked list and operations become O(n).

So we use a metric called the `load factor`. In Go source it is defined as:

```golang
loadFactor := count / (2^B)
```

count is the number of elements, 2^B is the number of buckets.

When does map growth happen? When inserting a new key, Go checks the following two conditions. If either is true, growth is triggered:

1. Load factor exceeds a threshold (6.5 in source).
2. Too many overflow buckets: when B < 15 (buckets < 2^15), if overflow buckets exceed 2^B; when B >= 15, if overflow buckets exceed 2^15.

From assembly we find insert uses `mapassign`. The growth check:

```golang
// src/runtime/hashmap.go/mapassign

// growth trigger
if !h.growing() && (overLoadFactor(int64(h.count), h.B) || tooManyOverflowBuckets(h.noverflow, h.B)) {
		hashGrow(t, h)
	}

// load factor > 6.5
func overLoadFactor(count int64, B uint8) bool {
	return count >= bucketCnt && float32(count) >= loadFactor*float32((uint64(1)<<B))
}

// too many overflow buckets
func tooManyOverflowBuckets(noverflow uint16, B uint8) bool {
	if B < 16 {
		return noverflow >= uint16(1)<<B
	}
	return noverflow >= 1<<15
}
```

Explanation:

For condition 1: Each bucket has 8 slots. If there are no overflows and all buckets are full, the load factor is 8. When load factor exceeds 6.5, many buckets are nearly full and lookup/insert become slower, so growth is needed.

Condition 2 complements condition 1. Even when load factor is low, lookup/insert can be slow if there are many overflow buckets. This happens when the numerator is small (few elements) but there are many buckets (including many overflow buckets). This can happen with repeated insert/delete. You might create many buckets, then delete elements so the load factor drops, then insert again, creating many overflow buckets without triggering condition 1. This is like a city with many houses but few residents spread out; finding someone is hard. So condition 2 handles this case.

Both conditions trigger growth, but the strategies differ.

For condition 1: too many elements, too few buckets. We increase B by 1, doubling the number of buckets. Old buckets remain until migrated. New buckets are 2x the old count.

For condition 2: not many elements, but too many overflow buckets. The fix is to allocate a new bucket array and move elements so keys are packed into fewer buckets, reducing overflow. This saves space and improves lookup/insert.

A note from Cao Da: if all keys hash to the same bucket, overflow will still be huge and the table degenerates to a list. Moving elements does not help; operations are O(n).

Now how does growth work? Growth must move all key/value pairs to new buckets. Moving many entries at once is costly, so Go uses incremental growth: each step moves at most two buckets.

The `hashGrow()` function does not move elements. It allocates the new buckets and puts the old buckets in oldbuckets. The actual migration happens in `growWork()`, which is called from `mapassign` and `mapdelete`. Every insert/update/delete attempts to do some migration work. It checks whether oldbuckets is nil to determine whether migration is complete.

First look at `hashGrow()`:

```golang
func hashGrow(t *maptype, h *hmap) {
	// B+1 means 2x space
	bigger := uint8(1)

	// condition 2
	if !overLoadFactor(int64(h.count), h.B) {
		// same-size growth, B unchanged
		bigger = 0
		h.flags |= sameSizeGrow
	}
	// keep old buckets
	oldbuckets := h.buckets
	// allocate new buckets
	newbuckets, nextOverflow := makeBucketArray(t, h.B+bigger)

	flags := h.flags &^ (iterator | oldIterator)
	if h.flags&iterator != 0 {
		flags |= oldIterator
	}
	// commit grow
	h.B += bigger
	h.flags = flags
	h.oldbuckets = oldbuckets
	h.buckets = newbuckets
	// migration progress
	h.nevacuate = 0
	// overflow count reset
	h.noverflow = 0

	// ......
}
```

It allocates new buckets and updates flags. For example nevacuate is set to 0.

Note the flags handling:

```golang
flags := h.flags &^ (iterator | oldIterator)
if h.flags&iterator != 0 {
	flags |= oldIterator
}
```

Operator `&^` is bit clear. Example:

```golang
x = 01010011
y = 01010100
z = x &^ y = 00000011
```

If a bit in y is 1, the corresponding bit in z is 0; otherwise z keeps x's bit.

So the code clears iterator and oldIterator. If iterator was set, it transfers the flag to oldIterator, meaning iterators are now using oldbuckets.

Flags:

```golang
// may be iterating buckets
iterator     = 1
// may be iterating oldbuckets
oldIterator  = 2
// a goroutine is writing
hashWriting  = 4
// same-size growth (condition 2)
sameSizeGrow = 8
```

Now the real migration in growWork():

```golang
func growWork(t *maptype, h *hmap, bucket uintptr) {
	// evacuate the old bucket corresponding to the bucket in use
	evacuate(t, h, bucket&h.oldbucketmask())

	// evacuate one more bucket to speed up progress
	if h.growing() {
		evacuate(t, h, h.nevacuate)
	}
}
```

`h.growing()` is:

```golang
func (h *hmap) growing() bool {
	return h.oldbuckets != nil
}
```

If oldbuckets is not nil, migration is still in progress.

`bucket&h.oldbucketmask()` ensures we evacuate the corresponding old bucket. `oldbucketmask()` returns the bucket mask for the pre-growth map.

Bucket mask determines bucket index by ANDing the hash. For B=5, the low 5 bits of the mask are 11111, others 0. Hash & mask picks the bucket.

Now focus on the core `evacuate` function. The source is long, but we annotate it below. After that, we explain the migration process in detail.

```golang
func evacuate(t *maptype, h *hmap, oldbucket uintptr) {
	// locate old bucket
	b := (*bmap)(add(h.oldbuckets, oldbucket*uintptr(t.bucketsize)))
	// newbit is 2^B, e.g. B=5 -> 32
	newbit := h.noldbuckets()
	// hash function
	alg := t.key.alg
	// if bucket not evacuated
	if !evacuated(b) {
		var (
			// target buckets
			x, y   *bmap
			// slot index in x,y
			xi, yi int
			// key pointers in x,y
			xk, yk unsafe.Pointer
			// value pointers in x,y
			xv, yv unsafe.Pointer
		)
		// default: same-size growth, bucket index unchanged
		// use x for migration
		x = (*bmap)(add(h.buckets, oldbucket*uintptr(t.bucketsize)))
		xi = 0
		xk = add(unsafe.Pointer(x), dataOffset)
		xv = add(xk, bucketCnt*uintptr(t.keysize))

		// if not same-size growth, bucket index may change
		// use y for migration
		if !h.sameSizeGrow() {
			// y bucket index = old + 2^B
			y = (*bmap)(add(h.buckets, (oldbucket+newbit)*uintptr(t.bucketsize)))
			yi = 0
			yk = add(unsafe.Pointer(y), dataOffset)
			yv = add(yk, bucketCnt*uintptr(t.keysize))
		}

		// iterate buckets including overflow
		for ; b != nil; b = b.overflow(t) {
			k := add(unsafe.Pointer(b), dataOffset)
			v := add(k, bucketCnt*uintptr(t.keysize))

			// iterate cells
			for i := 0; i < bucketCnt; i, k, v = i+1, add(k, uintptr(t.keysize)), add(v, uintptr(t.valuesize)) {
				// tophash of current cell
				top := b.tophash[i]
				// empty cell
				if top == empty {
					// mark evacuated
					b.tophash[i] = evacuatedEmpty
					continue
				}
				// should not happen: un-evacuated cell is empty or normal tophash
				if top < minTopHash {
					throw("bad map state")
				}

				k2 := k
				// if key is indirect, dereference
				if t.indirectkey {
					k2 = *((*unsafe.Pointer)(k2))
				}

				// default to X (same-size growth)
				useX := true
				// if not same-size growth
				if !h.sameSizeGrow() {
					// recompute hash
					hash := alg.hash(k2, uintptr(h.hash0))

					// if an iterator exists
					if h.flags&iterator != 0 {
						// if key is non-reflexive (NaN) and hash differs
						if !t.reflexivekey && !alg.equal(k2, k2) {
							// only for float NaN
							if top&1 != 0 {
								// set bit B
								hash |= newbit
							} else {
								// clear bit B
								hash &^= newbit
							}
							// recompute top hash
							top = uint8(hash >> (sys.PtrSize*8 - 8))
							if top < minTopHash {
								top += minTopHash
							}
						}
					}

					// decide X or Y by bit oldB+1
					useX = hash&newbit == 0
				}

				if useX {
					// mark old cell as evacuated to X
					b.tophash[i] = evacuatedX
					// if x is full, allocate overflow
					if xi == bucketCnt {
						newx := h.newoverflow(t, x)
						x = newx
						xi = 0
						xk = add(unsafe.Pointer(x), dataOffset)
						xv = add(xk, bucketCnt*uintptr(t.keysize))
					}
					// set tophash
					x.tophash[xi] = top
					// copy key
					if t.indirectkey {
						*(*unsafe.Pointer)(xk) = k2
					} else {
						typedmemmove(t.key, xk, k)
					}
					// copy value
					if t.indirectvalue {
						*(*unsafe.Pointer)(xv) = *(*unsafe.Pointer)(v)
					} else {
						typedmemmove(t.elem, xv, v)
					}

					// advance
					xi++
					xk = add(xk, uintptr(t.keysize))
					xv = add(xv, uintptr(t.valuesize))
				} else {
					// key goes to Y part; same as X case
					// ......
				}
			}
		}
		// if no iterator on old buckets, clear old data for GC
		if h.flags&oldIterator == 0 {
			b = (*bmap)(add(h.oldbuckets, oldbucket*uintptr(t.bucketsize)))
			// clear key/value region, keep tophash to indicate evacuation
			if t.bucket.kind&kindNoPointers == 0 {
				memclrHasPointers(add(unsafe.Pointer(b), dataOffset), uintptr(t.bucketsize)-dataOffset)
			} else {
				memclrNoHeapPointers(add(unsafe.Pointer(b), dataOffset), uintptr(t.bucketsize)-dataOffset)
			}
		}
	}

	// update evacuation progress
	if oldbucket == h.nevacuate {
		h.nevacuate = oldbucket + 1
		// check ahead up to 1024 buckets
		stop := h.nevacuate + 1024
		if stop > newbit {
			stop = newbit
		}
		// find next non-evacuated bucket
		for h.nevacuate != stop && bucketEvacuated(t, h, h.nevacuate) {
			h.nevacuate++
		}
		
		// buckets below h.nevacuate are done
		if h.nevacuate == newbit {
			// all done, clear old buckets
			h.oldbuckets = nil
			// clear old overflow buckets
			if h.extra != nil {
				h.extra.overflow[1] = nil
			}
			// clear growing flag
			h.flags &^= sameSizeGrow
		}
	}
}
```

The comments above explain the migration logic. Be patient and follow the flow.

Migration moves old buckets to new buckets. For condition 1, the new bucket count is doubled. For condition 2, the bucket count stays the same.

For condition 2, since the bucket count is unchanged, you can move bucket N to bucket N.

For condition 1, keys must be rehashed. For example, if B=5, the bucket is chosen by the low 5 bits. After growth, B=6, so the low 6 bits decide the bucket. This is rehashing.

![map rehash](../assets/12.png)

Thus a key may remain in the same bucket or move to bucket+2^B, depending on whether bit B of the hash is 0 or 1.

If B increases by 1, the bucket count doubles, and bucket 1 splits into two buckets.

Example: B=2, bucket 1 has two keys with low 3 hash bits 010 and 110. With B=2, the low 2 bits `10` place both in bucket 2. After growth B=3, `010` and `110` go to buckets 2 and 6.

![bucket split](../assets/13.png)

Understanding this is key for iteration later.

Key points in evacuate:

Each call evacuates one bucket. It scans all cells and copies non-empty ones to new buckets. It also traverses overflow buckets, so there are two nested loops (bucket list, then cells). This pattern appears throughout the map code.

The X and Y parts refer to the two halves of buckets after doubling. The old bucket splits into two new buckets, one in X part (first half) and one in Y part (second half). For each key, recompute the hash and look at one more bit to decide X or Y.

A special case: some keys produce different hash values on each hash call. This happens for `math.NaN()`, which is a float64 value meaning "not a number". As a map key, it causes a problem: rehashing during evacuation yields a different hash from insertion. Therefore a key `math.NaN()` can never be found via Get (`m[math.NaN()]`), only via iteration. You can insert any number of `math.NaN()` keys.

When evacuating a NaN key, the decision is based on the lowest bit of tophash. If that bit is 0, it goes to X; if 1, it goes to Y. This is derived by adjusting the hash based on tophash:

```golang
if top&1 != 0 {
    // lowest bit of top hash is 1
    // set bit B of new hash
	hash |= newbit
} else {
    // lowest bit of top hash is 0
    // clear bit B of new hash
	hash &^= newbit
}

// if bit B is 0, go to X
// when B = 5, newbit = 32 (binary low 6 bits 10 0000)
useX = hash&newbit == 0
```

These keys could be placed in either bucket, but this scheme keeps iteration behavior consistent. More on that in the iteration section.

After deciding the target bucket, the migration copies key/value data to the destination slot. It sets the old tophash to `evacuatedX` or `evacuatedY` to record where it went. The new tophash uses the high 8 bits of the hash.

Here is a high-level picture before and after growth.

Before growth: B=2, four buckets, lowbits are low hash bits. Suppose we focus on bucket 2 and trigger same-size growth (condition 2).

![before growth](../assets/14.png)

After growth, overflow buckets disappear and keys are packed into the bucket, improving lookup.

![same size growth](../assets/15.png)

If 2x growth happens, keys in old buckets split into two new buckets, one in X part and one in Y part. New buckets 0-3 are X part, 4-7 are Y part.

![2x growth](../assets/16.png)

The diagrams above ignore other buckets and show the fully migrated state. In reality, migration is incremental; oldbuckets still points to the old table, and evacuated keys are marked by special tophash values indicating where they moved.
