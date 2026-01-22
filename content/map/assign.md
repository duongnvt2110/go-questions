---
weight: 204
title: "How Map Assignment Works"
slug: /assign
---

From assembly we can see that inserting or updating a key calls `mapassign`.

The syntax for insert and update is the same; the difference is whether the key exists.

`mapassign` has a family of functions. Based on key type, the compiler uses optimized "fast" versions.

| key type | insert |
|---|---|
| uint32 | mapassign_fast32(t *maptype, h *hmap, key uint32) unsafe.Pointer |
| uint64 | mapassign_fast64(t *maptype, h *hmap, key uint64) unsafe.Pointer |
| string | mapassign_faststr(t *maptype, h *hmap, ky string) unsafe.Pointer |

We focus on the general `mapassign`.

At a high level, the flow is simple: compute the hash for the key, find the target location by the usual process (either insert a new key or update an existing one), then write to that location.

The source structure is similar to lookup: a double loop. The outer loop scans buckets and overflow buckets; the inner loop scans cells. To keep this short, we omit the detailed comments here; if you understand the earlier sections, the code is readable.

Key points:

First, the function checks the map flags. If the write flag is already set, another goroutine is writing, so it panics. This shows that maps are not safe for concurrent writes.

Map growth is incremental. If the map is in the middle of growth, and a key lands in a bucket, we must ensure the corresponding old bucket has been evacuated to the new buckets (split into two new buckets) before inserting or updating. This happens early in the function; only after evacuation can we safely insert or update in the new bucket.

Now we locate the insertion position. Two pointers are prepared: one (`inserti`) points to the position in the tophash array; another (`insertk`) points to the key's cell address. The value address is derived from the key position. The index in tophash determines the slot within the bucket (8 keys), and the value position is after the 8 keys.

During the scan, `inserti` and `insertk` point to the first empty cell. If the key is not found, that empty cell becomes the insertion point (tophash is empty).

If all 8 slots in the bucket are full, then after the loop `inserti` and `insertk` are still nil. In that case, an overflow bucket is allocated and linked (possibly multiple levels). This means too many keys hashed to the same bucket.

Before inserting, the function checks whether the map needs to grow. If growth conditions are met, it triggers growth.

After growth, the entire key search process must run again, because key distribution has changed.

Finally, map metadata is updated. If a new key is inserted, the element count increases. The write flag `hashWriting` is cleared.

One more important point: earlier we said it assigns the value, but the `mapassign` signature has no value parameter, so where does the value write happen?

```golang
func mapassign(t *maptype, h *hmap, key unsafe.Pointer) unsafe.Pointer
```

The answer is in assembly. `mapassign` returns a pointer to the value slot for the key. With that address, the caller writes the value.
