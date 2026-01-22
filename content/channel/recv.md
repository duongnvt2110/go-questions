---
weight: 404
title: "How Receiving from a Channel Works"
slug: /recv
---

# Source analysis
Let's look at the receive logic. After understanding the flow, we'll analyze an example.

There are two receive forms: with "ok" and without "ok". The "ok" form reports whether the channel is closed. The non-ok form cannot distinguish between a real value and a zero value produced by a closed channel. Both forms are useful in different scenarios.

After compilation, they map to these functions:

```golang
// entry points for <- c from compiled code
func chanrecv1(c *hchan, elem unsafe.Pointer) {
	chanrecv(c, elem, true)
}

func chanrecv2(c *hchan, elem unsafe.Pointer) (received bool) {
	_, received = chanrecv(c, elem, true)
	return
}
```

`chanrecv1` handles the non-ok case. `chanrecv2` returns `received` to indicate whether the channel is closed. The value is written into the address `elem` points to. If the code ignores the value, `elem` is nil.

Both call `chanrecv`:

```golang
// in src/runtime/chan.go

// chanrecv receives from channel c and writes to ep.
// If ep is nil, the value is ignored.
// If block == false (non-blocking) and no value is available, returns (false, false)
// If c is closed, clears ep and returns (true, false)
// Otherwise writes the value into ep and returns (true, true)
// If ep is not nil, it must point to heap or caller's stack

func chanrecv(c *hchan, ep unsafe.Pointer, block bool) (selected, received bool) {
	// omit debug...

	// if channel is nil
	if c == nil {
		// non-blocking: return (false, false)
		if !block {
			return
		}
		// blocking: park goroutine
		gopark(nil, nil, "chan receive (nil chan)", traceEvGoStop, 2)
		throw("unreachable")
	}

	// non-blocking fast path without lock
	// If we observe: channel not ready to receive
	// 1. unbuffered, sendq empty
	// 2. buffered, buffer empty
	// and then observe closed == 0, we can return (false, false)
	if !block && (c.dataqsiz == 0 && c.sendq.first == nil ||
		c.dataqsiz > 0 && atomic.Loaduint(&c.qcount) == 0) &&
		atomic.Load(&c.closed) == 0 {
		return
	}

	var t0 int64
	if blockprofilerate > 0 {
		t0 = cputicks()
	}

	// lock
	lock(&c.lock)

	// channel closed and buffer empty
	// covers closed unbuffered and closed buffered with no elements
	if c.closed != 0 && c.qcount == 0 {
		if raceenabled {
			raceacquire(unsafe.Pointer(c))
		}
		unlock(&c.lock)
		if ep != nil {
			// return zero value for closed channel
			typedmemclr(c.elemtype, ep)
		}
		// selected true, received false
		return true, false
	}

	// if a sender is waiting, channel is full
	// either unbuffered, or buffered and full
	// for unbuffered: copy sender -> receiver
	// for buffered full: take head, put sender at tail
	if sg := c.sendq.dequeue(); sg != nil {
		// Found a waiting sender. If buffer is size 0, receive value
		// directly from sender. Otherwise, receive from head of queue
		// and add sender's value to the tail of the queue (both map to
		// the same buffer slot because the queue is full).
		recv(c, sg, ep, func() { unlock(&c.lock) }, 3)
		return true, true
	}

	// buffered channel with elements
	if c.qcount > 0 {
		// get element at recvx
		qp := chanbuf(c, c.recvx)

		// ......

		if ep != nil {
			typedmemmove(c.elemtype, ep, qp)
		}
		// clear slot
		typedmemclr(c.elemtype, qp)
		// advance recv index
		c.recvx++
		if c.recvx == c.dataqsiz {
			c.recvx = 0
		}
		c.qcount--
		unlock(&c.lock)
		return true, true
	}

	if !block {
		unlock(&c.lock)
		return false, false
	}

	// blocking receive
	gp := getg()
	mysg := acquireSudog()
	mysg.releasetime = 0
	if t0 != 0 {
		mysg.releasetime = -1
	}

	// store receive address
	mysg.elem = ep
	mysg.waitlink = nil
	gp.waiting = mysg
	mysg.g = gp
	mysg.selectdone = nil
	mysg.c = c
	gp.param = nil
	// enqueue receiver
	c.recvq.enqueue(mysg)
	// park goroutine
	goparkunlock(&c.lock, "chan receive", traceEvGoBlockRecv, 3)

	// resumed
	if mysg != gp.waiting {
		throw("G waiting list is corrupted")
	}
	gp.waiting = nil
	if mysg.releasetime > 0 {
		blockevent(mysg.releasetime-t0, 2)
	}
	closed := gp.param == nil
	gp.param = nil
	mysg.c = nil
	releaseSudog(mysg)
	return true, !closed
}
```

Explanation:

- If channel is nil, non-blocking receive returns immediately; blocking receive parks forever. You cannot close a nil channel (panic), so it never wakes.

- A non-blocking fast path returns (false, false) without locking when the channel is not ready to receive and is not closed.

```golang
if !block && (c.dataqsiz == 0 && c.sendq.first == nil ||
	c.dataqsiz > 0 && atomic.Loaduint(&c.qcount) == 0) &&
	atomic.Load(&c.closed) == 0 {
	return
}
```

Observations: channel not ready to receive (unbuffered without senders, or buffered empty), and closed == 0. Since closed channels are never reopened, the earlier observation implies it was also open, so returning (false, false) is safe.

- Next, the channel is locked. If closed and buffer empty, return zero value and received=false. This includes closed unbuffered and closed buffered with no elements. In select, this case is "selected". Many notification patterns use this.

- If there is a waiting sender, the channel is full (unbuffered or buffered full). In both cases, receive can proceed. It calls `recv`.

```golang
func recv(c *hchan, sg *sudog, ep unsafe.Pointer, unlockf func(), skip int) {
	// unbuffered
	if c.dataqsiz == 0 {
		if raceenabled {
			racesync(c, sg)
		}
		if ep != nil {
			// direct copy sender -> receiver
			recvDirect(c.elemtype, sg, ep)
		}
	} else {
		// buffered and full
		// copy head to receiver, then sender to tail
		qp := chanbuf(c, c.recvx)
		// ......
		if ep != nil {
			typedmemmove(c.elemtype, ep, qp)
		}

		// copy sender to buffer slot
		typedmemmove(c.elemtype, qp, sg.elem)
		// advance indexes
		c.recvx++
		if c.recvx == c.dataqsiz {
			c.recvx = 0
		}
		c.sendx = c.recvx
	}
	sg.elem = nil
	gp := sg.g

	unlockf()
	gp.param = unsafe.Pointer(sg)
	if sg.releasetime != 0 {
		sg.releasetime = cputicks()
	}

	// wake sender
	goready(gp, skip+1)
}
```

For unbuffered channels, it copies directly from sender to receiver:

```golang
func recvDirect(t *_type, sg *sudog, dst unsafe.Pointer) {
	// dst on our stack or heap, src on another stack.
	src := sg.elem
	typeBitsBulkBarrier(t, uintptr(dst), uintptr(src), t.size)
	memmove(dst, src, t.size)
}
```

For buffered full channels, it copies the head element to receiver, then copies the sender's value into that same slot (sendx==recvx when full), and advances indexes.

- If buffer has elements, receive normally: copy from recvx slot to ep, clear the slot, advance recvx, decrement qcount.

- If still no value and block==false, return (false, false).

- Otherwise, block: create sudog, store ep in `elem`, enqueue in recvq, park. When resumed, cleanup and return (true, !closed).

# Example analysis
We'll use the same example for send/receive:

```golang
func goroutineA(a <-chan int) {
	val := <- a
	fmt.Println("G1 received data: ", val)
	return
}

func goroutineB(b <-chan int) {
	val := <- b
	fmt.Println("G2 received data: ", val)
	return
}

func main() {
	ch := make(chan int)
	go goroutineA(ch)
	go goroutineB(ch)
	ch <- 3
	time.Sleep(time.Second)
}
```

First, create an unbuffered channel. We look at key fields of the chan state; initially empty:

![unbuffered chan](../assets/4.png)

Then lines 15 and 16 start two goroutines, each receiving. From the source analysis, both goroutines (call them G1 and G2) block on receive. They are enqueued in recvq as a doubly linked list of sudog.

Before line 17, the channel state:

![chan struct at the runtime](../assets/5.png)

`buf` points to an array of length 0, qcount is 0. The key fields are `recvq` and `sendq`. `recvq` holds blocked receivers; `sendq` holds blocked senders. Each sudog contains a `g` field pointing to a goroutine.

At this moment, recvq contains G1 and G2. Since the channel is unbuffered and no sender exists, both are blocked. sendq is empty.

`recvq` structure:

![recvq structure](../assets/6.png)

Overall channel state:

![chan state](../assets/7.png)

G1 and G2 are in `WAITING`. Goroutines are user-space coroutines managed by the Go runtime. Kernel threads are managed by the OS. Goroutines are lightweight, so you can create many.

A kernel thread can run multiple goroutines. When one goroutine blocks, the thread can run another goroutine. The thread itself does not block. This is the `M:N` model:

![M:N scheduling](../assets/8.png)

The model has three parts: M, P, G. M is a kernel thread that runs goroutines. P is the context that holds runnable goroutines and scheduling state. G is a goroutine.

![MGP](../assets/9.png)

Back to the example. Suppose there is only one M. When G1 (`go goroutineA(ch)`) executes `val := <- a`, it transitions from running to waiting (after gopark):

![G1 running](../assets/10.png)

G1 detaches from M. The scheduler then runs another goroutine:

![G1 waiting](../assets/11.png)

G2 has the same fate. Now both G1 and G2 are blocked, waiting for a sender to rescue them.

# References
[Deep dive into channel internals] https://codeburst.io/diving-deep-into-the-golang-channels-549fd4ed21a8

[Kavya's GopherCon talk on channel design] https://speakerd.s3.amazonaws.com/presentations/10ac0b1d76a6463aa98ad6a9dec917a7/GopherCon_v10.0.pdf
