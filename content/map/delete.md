---
weight: 205
title: "How Map Deletion Works"
slug: /delete
---

The delete operation calls `mapdelete`:

```golang
func mapdelete(t *maptype, h *hmap, key unsafe.Pointer) 
```

Based on key type, deletion is optimized to more specific functions:

| key type | delete |
|---|---|
| uint32 | mapdelete_fast32(t *maptype, h *hmap, key uint32) |
| uint64 | mapdelete_fast64(t *maptype, h *hmap, key uint64) |
| string | mapdelete_faststr(t *maptype, h *hmap, ky string) |

We focus on `mapdelete`. It first checks h.flags. If the write flag is 1, it panics, indicating another goroutine is writing.

It computes the key hash, finds the bucket. If the map is growing, it triggers an evacuation step.

Deletion uses a two-level loop, just like lookup. It scans buckets and cells to find the key.

Once found, it clears the key and/or value:

```golang
// clear key
if t.indirectkey {
	*(*unsafe.Pointer)(k) = nil
} else {
	typedmemclr(t.key, k)
}

// clear value
if t.indirectvalue {
	*(*unsafe.Pointer)(v) = nil
} else {
	typedmemclr(t.elem, v)
}
```

Finally, it decrements the count and sets the tophash slot to `Empty`.

The source here is straightforward; feel free to read it directly.
