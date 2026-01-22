---
weight: 402
title: "What Is the Underlying Data Structure of Channel"
slug: /struct
---

# Data structure
The underlying structure is in the source (Go 1.9.2):

```golang
type hchan struct {
	// number of elements in channel
	qcount   uint
	// size of the underlying ring buffer
	dataqsiz uint
	// pointer to ring buffer
	// only for buffered channels
	buf      unsafe.Pointer
	// element size
	elemsize uint16
	// channel closed flag
	closed   uint32
	// element type
	elemtype *_type // element type
	// send index in ring buffer
	sendx    uint   // send index
	// receive index in ring buffer
	recvx    uint   // receive index
	// goroutines waiting to receive
	recvq    waitq  // list of recv waiters
	// goroutines waiting to send
	sendq    waitq  // list of send waiters

	// protects all fields in hchan
	lock mutex
}
```

The field meanings are in the comments. Key ones:

`buf` points to the ring buffer. Only buffered channels have it.

`sendx` and `recvx` are indices into the ring buffer for the next send/receive.

`sendq` and `recvq` are queues of blocked goroutines waiting to send or receive.

`waitq` is a doubly linked list of `sudog`, which wraps a goroutine:

```golang
type waitq struct {
	first *sudog
	last  *sudog
}
```

`lock` ensures each send/receive operation is atomic.

For example, a buffered channel of capacity 6 with int elements looks like:

![chan data structure](../assets/0.png)

# Creation
Channels are bidirectional in theory: send and receive. You can create send-only or receive-only channels, but those are usually for typed parameters; for creation, use a full channel.

```golang
// unbuffered channel
ch1 := make(chan int)
// buffered channel
ch2 := make(chan int, 10)
```

Assembly analysis shows that the underlying function is `makechan`:

```golang
func makechan(t *chantype, size int64) *hchan
```

This returns a pointer, so you can pass channels directly without taking their address.

Key logic:

```golang
const hchanSize = unsafe.Sizeof(hchan{}) + uintptr(-int(unsafe.Sizeof(hchan{}))&(maxAlign-1))

func makechan(t *chantype, size int64) *hchan {
	elem := t.elem

	// omit checks for size, align, etc.
	// ......

	var c *hchan
	// if element type has no pointers or size is 0 (unbuffered)
	// allocate once
	if elem.kind&kindNoPointers != 0 || size == 0 {
		// if hchan has no pointers, GC won't scan elements
		// allocate "hchan size + element size * count"
		c = (*hchan)(mallocgc(hchanSize+uintptr(size)*elem.size, nil, true))
		// buffered channel and element size != 0
		if size > 0 && elem.size != 0 {
			c.buf = add(unsafe.Pointer(c), hchanSize)
		} else {
			// race detector uses this location for synchronization
			// Also prevents us from pointing beyond the allocation (see issue 9401).
			// 1. unbuffered: buf is unused, point to chan start
			// 2. buffered with struct{} (size 0): safe
			// because only indexes are used; no actual data copy
			c.buf = unsafe.Pointer(c)
		}
	} else {
		// allocate twice
		c = new(hchan)
		c.buf = newarray(elem, int(size))
	}
	c.elemsize = uint16(elem.size)
	c.elemtype = elem
	// ring buffer length
	c.dataqsiz = uint(size)

	// return hchan pointer
	return c
}
```

After creating a channel, memory is allocated on the heap like this:

![make chan](../assets/1.png)

# References

[Kavya's GopherCon talk on channel design] https://speakerd.s3.amazonaws.com/presentations/10ac0b1d76a6463aa98ad6a9dec917a7/GopherCon_v10.0.pdf
