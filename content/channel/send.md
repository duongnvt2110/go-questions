---
weight: 403
title: "How Sending to a Channel Works"
slug: /send
---

# Source analysis
A send operation is implemented by `chansend`. Here is the source (Go runtime), with most of the flow annotated:

```golang
// in src/runtime/chan.go

func chansend(c *hchan, ep unsafe.Pointer, block bool, callerpc uintptr) bool {
	// if channel is nil
	if c == nil {
		// non-blocking send fails immediately
		if !block {
			return false
		}
		// current goroutine is parked
		gopark(nil, nil, "chan send (nil chan)", traceEvGoStop, 2)
		throw("unreachable")
	}

	// omit debug...

	// for non-blocking send, fast-path check for failure
	//
	// if channel is not closed and has no buffer space left. This can be:
	// 1. unbuffered channel with no waiting receiver
	// 2. buffered channel whose ring buffer is full
	if !block && c.closed == 0 && ((c.dataqsiz == 0 && c.recvq.first == nil) ||
		(c.dataqsiz > 0 && c.qcount == c.dataqsiz)) {
		return false
	}

	var t0 int64
	if blockprofilerate > 0 {
		t0 = cputicks()
	}

	// lock channel
	lock(&c.lock)

	// if channel closed
	if c.closed != 0 {
		unlock(&c.lock)
		panic(plainError("send on closed channel"))
	}

	// if a receiver is waiting, copy directly to it
	if sg := c.recvq.dequeue(); sg != nil {
		send(c, sg, ep, func() { unlock(&c.lock) }, 3)
		return true
	}

	// buffered channel with space
	if c.qcount < c.dataqsiz {
		// qp points to sendx in buffer
		qp := chanbuf(c, c.sendx)

		// ......

		// copy ep to qp
		typedmemmove(c.elemtype, qp, ep)
		// advance send index
		c.sendx++
		if c.sendx == c.dataqsiz {
			c.sendx = 0
		}
		// increment count
		c.qcount++

		unlock(&c.lock)
		return true
	}

	// non-blocking and no space
	if !block {
		unlock(&c.lock)
		return false
	}

	// channel full: block sender and create sudog

	gp := getg()
	mysg := acquireSudog()
	mysg.releasetime = 0
	if t0 != 0 {
		mysg.releasetime = -1
	}

	mysg.elem = ep
	mysg.waitlink = nil
	mysg.g = gp
	mysg.selectdone = nil
	mysg.c = c
	gp.waiting = mysg
	gp.param = nil

	// enqueue sender
	c.sendq.enqueue(mysg)

	// park current goroutine
	goparkunlock(&c.lock, "chan send", traceEvGoBlockSend, 3)

	// resumed
	if mysg != gp.waiting {
		throw("G waiting list is corrupted")
	}
	gp.waiting = nil
	if gp.param == nil {
		if c.closed == 0 {
			throw("chansend: spurious wakeup")
		}
		// channel closed after wakeup
		panic(plainError("send on closed channel"))
	}
	gp.param = nil
	if mysg.releasetime > 0 {
		blockevent(mysg.releasetime-t0, 2)
	}
	// release sudog
	mysg.c = nil
	releaseSudog(mysg)
	return true
}
```

Key points:

- If channel is nil, the goroutine is parked (blocking send), or a non-blocking send returns false.

- For non-blocking send, if channel is not closed and not ready (unbuffered with no receiver, or buffered and full), return false. This is a fast path to avoid locking.

```golang
if !block && c.closed == 0 && ((c.dataqsiz == 0 && c.recvq.first == nil) || (c.dataqsiz > 0 && c.qcount == c.dataqsiz)) {
	return false
}
```

The source explains why this can be done without locking. The condition reads `block` and `c.closed` (block is parameter, closed can change). The last part reads `c.dataqsiz`, `c.recvq.first` (unbuffered) or `c.qcount` (buffered). `c.dataqsiz` is fixed at creation; the races are with `c.qcount` and `c.recvq.first`.

The check observes two conditions: channel not closed, and channel not ready for sending. These can be inconsistent because there is no lock. For example, channel might close between the two observations. But a closed channel cannot change the state from "ready for sending" to "not ready for sending". So if we observed "not ready" and then channel closed, at some point both conditions were true. Returning false is still valid. The point is to avoid locking and improve performance.

- If the channel is closed, panic.

- If a receiver is waiting in recvq, the sender copies data directly to the receiver's stack (no buffer). This is handled by `send` and `sendDirect`.

```golang
// send handles sending to an empty channel
// ep is the element pointer to send
// sg is the receiver sudog
// c must be locked; unlockf will unlock

func send(c *hchan, sg *sudog, ep unsafe.Pointer, unlockf func(), skip int) {
	// ......

	// sg.elem is where the receiver stores the value
	if sg.elem != nil {
		// direct copy from sender to receiver
		sendDirect(c.elemtype, sg, ep)
		sg.elem = nil
	}
	gp := sg.g
	unlockf()
	gp.param = unsafe.Pointer(sg)
	if sg.releasetime != 0 {
		sg.releasetime = cputicks()
	}
	// wake receiver
	goready(gp, skip+1)
}
```

`sendDirect`:

```golang
// sending to an unbuffered channel or receiving from an empty channel
// can cause one goroutine to write another goroutine's stack.
// GC assumes stack writes only happen in the running goroutine.
// so we use a write barrier.
func sendDirect(t *_type, sg *sudog, src unsafe.Pointer) {
	// src on sender stack, dst on receiver stack

	// direct memory move with barrier
	dst := sg.elem
	typeBitsBulkBarrier(t, uintptr(dst), uintptr(src), t.size)
	memmove(dst, src, t.size)
}
```

This writes from one goroutine's stack to another. To satisfy GC assumptions, a write barrier is used. The benefit is one less copy: direct sender-to-receiver without using the channel buffer.

- If buffered channel has space, it copies into the ring buffer and advances indexes:

```golang
qp := chanbuf(c, c.sendx)

// returns address of i-th element in ring buffer
func chanbuf(c *hchan, i uint) unsafe.Pointer {
	return add(c.buf, uintptr(i)*uintptr(c.elemsize))
}
```

Then `typedmemmove`, `sendx++`, `qcount++`, unlock and return.

- If full, the sender blocks. It creates a sudog, enqueues in sendq, and parks with `goparkunlock`. When woken, it continues after that line. The sudog holds the element pointer and the channel pointer. The goroutine is linked via `gp.waiting`.

# Example analysis
Consider this code:

```golang
func goroutineA(a <-chan int) {
	val := <- a
	fmt.Println("goroutine A received data: ", val)
	return
}

func goroutineB(b <-chan int) {
	val := <- b
	fmt.Println("goroutine B received data: ", val)
	return
}

func main() {
	ch := make(chan int)
	go goroutineA(ch)
	go goroutineB(ch)
	ch <- 3
	time.Sleep(time.Second)

	ch1 := make(chan struct{})
}
```

In the send section, G1 and G2 are blocked waiting for a sender. At line 17, the main goroutine sends 3 to `ch`. The sender sees a waiting receiver in recvq, dequeues one sudog, and pushes its goroutine into the runnable queue. The sender copies the value into the receiver's stack, and calls `goready` to wake G1.

![G1 runnable](../assets/2.png)

When the scheduler runs G1, goroutineA continues. G represents other goroutines.

This is a direct sender-to-receiver stack copy, no buffer involved, which is efficient.

![send direct](../assets/3.png)

Here `3` is copied to a location on G1's stack (val's address), stored in the sudog's elem.

# References
[Deep dive into channel internals] https://codeburst.io/diving-deep-into-the-golang-channels-549fd4ed21a8

[Kavya's GopherCon talk on channel design] https://speakerd.s3.amazonaws.com/presentations/10ac0b1d76a6463aa98ad6a9dec917a7/GopherCon_v10.0.pdf
