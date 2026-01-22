---
weight: 405
title: "How Closing a Channel Works"
slug: /close
---

Closing a channel calls `closechan`:

```golang
func closechan(c *hchan) {
	// closing a nil channel panics
	if c == nil {
		panic(plainError("close of nil channel"))
	}

	// lock
	lock(&c.lock)
	// if already closed
	if c.closed != 0 {
		unlock(&c.lock)
		panic(plainError("close of closed channel"))
	}

	// ......

	// mark closed
	c.closed = 1

	var glist *g

	// release all receivers waiting on the channel
	for {
		// dequeue a receiver
		sg := c.recvq.dequeue()
		if sg == nil {
			break
		}

		// if receiver expects a value, send zero value
		if sg.elem != nil {
			typedmemclr(c.elemtype, sg.elem)
			sg.elem = nil
		}
		if sg.releasetime != 0 {
			sg.releasetime = cputicks()
		}
		gp := sg.g
		gp.param = nil
		if raceenabled {
			raceacquireg(gp, unsafe.Pointer(c))
		}
		// link goroutines
		gp.schedlink.set(glist)
		glist = gp
	}

	// release all senders waiting on the channel
	// they will panic
	for {
		sg := c.sendq.dequeue()
		if sg == nil {
			break
		}

		sg.elem = nil
		if sg.releasetime != 0 {
			sg.releasetime = cputicks()
		}
		gp := sg.g
		gp.param = nil
		if raceenabled {
			raceacquireg(gp, unsafe.Pointer(c))
		}
		gp.schedlink.set(glist)
		glist = gp
	}
	unlock(&c.lock)

	// Ready all Gs now that we've dropped the channel lock.
	for glist != nil {
		gp := glist
		glist = glist.schedlink.ptr()
		gp.schedlink = 0
		goready(gp, 3)
	}
}
```

The close logic is straightforward. The channel has recvq and sendq queues for blocked receivers and senders. After closing:

- Waiting receivers get a zero value of the element type.
- Waiting senders panic.

Therefore you should not close a channel if you are not sure whether other goroutines might still send to it.

The close function takes the lock, links all blocked senders and receivers into a list, unlocks, then wakes them all.

After wakeup, senders continue in `chansend` after `goparkunlock`, detect the closed channel, and panic. Receivers clean up and return. In this scenario, `selected` is true, and `received` is false because the channel is closed.
