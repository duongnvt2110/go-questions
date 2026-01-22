---
weight: 203
title: "How Map Iteration Works"
slug: /range
---

At first glance, map iteration is simple: traverse all buckets and their overflow buckets, then scan each cell. Each bucket has 8 cells. For each cell with a key, return its key and value.

But it is more complex. Remember map growth: it is not atomic. Each step moves at most two buckets. If growth is triggered, the map remains in a transitional state for a long time: some buckets have moved to the new table, others remain in the old table.

Therefore, if iteration happens during growth, it must traverse both new and old buckets. That is the tricky part.

Consider this simple example:

```golang
package main

import "fmt"

func main() {
	ageMp := make(map[string]int)
	ageMp["qcrao"] = 18

	for name, age := range ageMp {
		fmt.Println(name, age)
	}
}
```

Run:

```shell
go tool compile -S main.go
```

This produces assembly. The key lines:

```golang
// ......
0x0124 00292 (test16.go:9)      CALL    runtime.mapiterinit(SB)

// ......
0x01fb 00507 (test16.go:9)      CALL    runtime.mapiternext(SB)
0x0200 00512 (test16.go:9)      MOVQ    ""..autotmp_4+160(SP), AX
0x0208 00520 (test16.go:9)      TESTQ   AX, AX
0x020b 00523 (test16.go:9)      JNE     302

// ......
```

So map iteration calls `mapiterinit` to initialize the iterator, then repeatedly calls `mapiternext`.

![map iter loop](../assets/4.png)

The iterator struct:

```golang
type hiter struct {
	// key pointer
	key         unsafe.Pointer
	// value pointer
	value       unsafe.Pointer
	// map type (contains key size etc.)
	t           *maptype
	// map header
	h           *hmap
	// buckets pointer at init
	buckets     unsafe.Pointer
	// current bmap
	bptr        *bmap
	overflow    [2]*[]*bmap
	// starting bucket number
	startBucket uintptr
	// starting cell index in bucket (8 cells per bucket)
	offset      uint8
	// whether wrapped to start
	wrapped     bool
	// B size
	B           uint8
	// current cell index
	i           uint8
	// current bucket number
	bucket      uintptr
	// bucket to check during growth
	checkBucket uintptr
}
```

`mapiterinit` initializes these fields.

As mentioned earlier, even iterating a fixed map yields results in random order. Here is how the start position is chosen:

```golang
// generate random r
r := uintptr(fastrand())
if h.B > 31-bucketCntBits {
	r += uintptr(fastrand()) << 31
}

// starting bucket
it.startBucket = r & (uintptr(1)<<h.B - 1)
// starting cell within bucket
it.offset = uint8(r >> h.B & (bucketCnt - 1))
```

For example, if B = 2, then `uintptr(1)<<h.B - 1` is 3, whose low bits are `0000 0011`. AND with r yields a bucket in 0..3. `bucketCnt - 1` is 7 (`0000 0111`), so shifting r right by 2 and ANDing with 7 yields a cell index 0..7.

Therefore, `mapiternext` starts from cell `it.offset` in bucket `it.startBucket`, returns key and value, and continues until it wraps back to the starting bucket.

The source is straightforward once the above is clear. Next we explain the iteration process with diagrams.

Assume a map like this: initially B = 1, two buckets. Then growth is triggered (ignore the exact condition), B becomes 2. Bucket 1 is evacuated and split into new buckets 1 and 3; bucket 0 has not been evacuated. Old buckets are referenced by `*oldbuckets`, new buckets by `*buckets`.

![map origin](../assets/5.png)

Now we iterate. Suppose startBucket = 3, offset = 2. The iteration starts at cell 2 of bucket 3. The starting state:

![map init](../assets/6.png)

Red indicates the starting position. Bucket traversal order: 3 -> 0 -> 1 -> 2.

Because bucket 3 corresponds to old bucket 1, we first check whether old bucket 1 has been evacuated. The check is:

```golang
func evacuated(b *bmap) bool {
	h := b.tophash[0]
	return h > empty && h < minTopHash
}
```

If b.tophash[0] is in (0,4), the bucket has been evacuated.

```golang
empty = 0
evacuatedEmpty = 1
evacuatedX = 2
evacuatedY = 3
minTopHash = 4
```

In this example, old bucket 1 has been evacuated, so we iterate only the new bucket 3.

We scan bucket 3, find the first non-empty key: element e. At this point `mapiternext` returns and the iteration result has one element:

![iter res](../assets/7.png)

Since the key is non-empty, iteration continues.

Continue from where we left off. In the overflow bucket of new bucket 3, we find elements f and g. The result grows:

![iter res](../assets/8.png)

After finishing new bucket 3, we move to new bucket 0. Bucket 0 corresponds to old bucket 0. Old bucket 0 has not been evacuated, so for new bucket 0 we iterate old bucket 0. But do we take all keys from old bucket 0?

Not exactly. Old bucket 0 will split into new buckets 0 and 2. Since we are currently iterating new bucket 0, we only take keys from old bucket 0 that would move to new bucket 0.

Therefore, keys with `lowbits == 00` are included:

![iter res](../assets/9.png)

Next, iterate new bucket 1. Old bucket 1 has been evacuated, so we just iterate elements in new bucket 1. The result becomes:

![iter res](../assets/10.png)

Next, iterate new bucket 2. It comes from old bucket 0, so we take keys from old bucket 0 that would split into new bucket 2, i.e. `lowbits == 10`.

The result becomes:

![iter res](../assets/11.png)

Finally, when returning to new bucket 3, all buckets have been traversed and iteration ends.

By the way, if a key is `math.NaN()` or similar, the handling is similar. The core is which bucket it would split into after growth. You only need the lowest bit of its top hash. If it is 0, it goes to the X part; if 1, it goes to the Y part. That decides whether the key is included in the current iteration.

The core of map iteration is understanding that in 2x growth, an old bucket splits into two new buckets. Iteration walks buckets in new-bucket order; when an old bucket has not been evacuated, we select only the keys that would move into the current new bucket.
