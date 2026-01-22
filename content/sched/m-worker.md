---
weight: 713
title: "How M finds work"
slug: /m-worker
---

In `schedule` we briefly mentioned how to find a runnable goroutine. In this article we analyze the source in detail.

A worker thread M will do everything it can to find a runnable goroutine. That is its job and responsibility. It will not stop until it succeeds. This persistence is worth learning from.

It goes through three steps: first search the local run queue; periodically check the global queue; and if still nothing, steal from other Ps. As shown below:

![How M finds work](../assets/4.png)

First, the local queue. The code is:

```golang
// Get a runnable g from the local run queue.
// If inheritTime is true, gp should inherit the time slice; otherwise start a new one.
func runqget(_p_ *p) (gp *g, inheritTime bool) {
	// If there's a runnext, it's the next G to run.
	// If runnext is not empty, it is the next G to run.
	for {
		next := _p_.runnext
		if next == 0 {
			// Empty: break out.
			break
		}
		// Re-check that next has not changed.
		if _p_.runnext.cas(next, 0) {
			// If unchanged, return the g pointed to by next and inherit the time slice.
			return next.ptr(), true
		}
	}

	for {
		// Load head
		h := atomic.Load(&_p_.runqhead) // load-acquire, synchronize with other consumers
		// Load tail
		t := _p_.runqtail
		if t == h {
			// Head == tail, local queue empty
			return nil, false
		}
		// Get g at head
		gp := _p_.runq[h%uint32(len(_p_.runq))].ptr()
		// CAS to avoid races with work stealing
		if atomic.Cas(&_p_.runqhead, h, h+1) { // cas-release, commits consume
			return gp, false
		}
	}
}
```

The structure is simple: two loops.

The first loop tries to return P's `runnext`, since it has the highest priority. If `runnext` is empty, it breaks to the second loop. Otherwise it CASes `runnext` to 0 and returns it. The CAS prevents races with other threads stealing work.

The second loop tries to return the head of the local queue. It loads the head atomically to avoid concurrent modifications by work stealing. The tail can be read directly because stealing only changes the head. If head equals tail, the queue is empty. Otherwise it reads the goroutine at the head and CASes the head forward.

That covers the local queue. Next is the global queue. In `schedule`:

```golang
// For fairness, every 61 schedule calls we try the global run queue.
if _g_.m.p.ptr().schedtick%61 == 0 && sched.runqsize > 0 {
	lock(&sched.lock)
	// Take at most 1 goroutine from the global queue
	gp = globrunqget(_g_.m.p.ptr(), 1)
	unlock(&sched.lock)
}
```

So it does not fetch from the global queue every time. It only does so every 61 scheduling ticks and only when the global queue is non-empty. Pulling from the global queue requires a lock, so the scheduler avoids it when possible.

Here is `globrunqget`:

```golang
// Try to get runnable goroutines from the global queue.
func globrunqget(_p_ *p, max int32) *g {
	// If queue is empty
	if sched.runqsize == 0 {
		return nil
	}

	// Split the global run queue roughly evenly across Ps
	n := sched.runqsize/gomaxprocs + 1
	if n > sched.runqsize {
		n = sched.runqsize // if gomaxprocs == 1
	}

	// Cap by max
	if max > 0 && n > max {
		n = max
	}
	// Take at most half of the local runq size
	if n > int32(len(_p_.runq))/2 {
		n = int32(len(_p_.runq)) / 2
	}

	// Update global run queue size
	sched.runqsize -= n
	// If everything is taken, reset tail
	if sched.runqsize == 0 {
		sched.runqtail = 0
	}

	// Get goroutine at head
	gp := sched.runqhead.ptr()
	// Move head forward
	sched.runqhead = gp.schedlink
	n--
	for ; n > 0; n-- {
		// Get current head
		gp1 := sched.runqhead.ptr()
		// Move head
		sched.runqhead = gp1.schedlink
		// Put into local runq so global gets more execution chances
		runqput(_p_, gp1, false)
	}
	// Return the first head goroutine
	return gp
}
```

First it computes how many goroutines each P should get based on the global queue size and total Ps. Then it caps that by `max` and by half of the local runq capacity. Then it moves `n-1` goroutines into the local queue and returns the first one (the global head), which most needs to run.

Moving goroutines from the global queue to the local queue gives global goroutines execution opportunities; otherwise they could be starved.

Finally, the third stage: stealing from other Ps:

```golang
// If no runnable goroutine from local or global queues,
// call findrunnable to steal from other Ps. If none, this M sleeps.
// findrunnable returns only after work is available.
if gp == nil {
	gp, inheritTime = findrunnable() // blocks until work is available
}
```

This is the most complex part:

```golang
// Find a goroutine to run from elsewhere.
func findrunnable() (gp *g, inheritTime bool) {
    _g_ := getg()

top:
    _p_ := _g_.m.p.ptr()

    // ……………………

    // local runq
    // Try local queue
    if gp, inheritTime := runqget(_p_); gp != nil {
        return gp, inheritTime
    }

    // global runq
    // Try global queue
    if sched.runqsize != 0 {
        lock(&sched.lock)
        gp := globrunqget(_p_, 0)
        unlock(&sched.lock)
        if gp != nil {
            return gp, false
        }
    }

    // ……………………

    // Steal work from other P's.

    // If all other Ps are idle, there is nothing to steal.
    procs := uint32(gomaxprocs)
    if atomic.Load(&sched.npidle) == procs-1 {
        goto stop
    }

    // If too many Ms are already spinning, stop to avoid wasting CPU.
    if !_g_.m.spinning && 2*atomic.Load(&sched.nmspinning) >= procs-atomic.Load(&sched.npidle) {
        goto stop
    }

    if !_g_.m.spinning {
        // Set spinning state
        _g_.m.spinning = true
        // Increment global spinning count
        atomic.Xadd(&sched.nmspinning, 1)
    }
    // Steal from other Ps' local run queues
    for i := 0; i < 4; i++ {
        for enum := stealOrder.start(fastrand()); !enum.done(); enum.next() {
            // ……………………
            stealRunNextG := i > 2 // first look for ready queues with more than 1 g
            if gp := runqsteal(_p_, allp[enum.position()], stealRunNextG); gp != nil {
                return gp, false
            }
        }
    }

stop:

    // ……………………

    // return P and block
    lock(&sched.lock)
    if sched.gcwaiting != 0 || _p_.runSafePointFn != 0 {
        unlock(&sched.lock)
        goto top
    }
    if sched.runqsize != 0 {
        gp := globrunqget(_p_, 0)
        unlock(&sched.lock)
        return gp, false
    }
    // Unbind this M from its P and prepare to sleep
    if releasep() != _p_ {
        throw("findrunnable: wrong p")
    }
    // Put P into idle queue
    pidleput(_p_)
    unlock(&sched.lock)

    wasSpinning := _g_.m.spinning
    if _g_.m.spinning {
        // M is going to sleep, no longer spinning
        _g_.m.spinning = false
        if int32(atomic.Xadd(&sched.nmspinning, -1)) < 0 {
            throw("findrunnable: negative nmspinning")
        }
    }

    // check all runqueues once again
    // Before sleeping, check all Ps for work
    for i := 0; i < int(gomaxprocs); i++ {
        _p_ := allp[i]
        if _p_ != nil && !runqempty(_p_) {
            lock(&sched.lock)
            _p_ = pidleget()
            unlock(&sched.lock)
            if _p_ != nil {
                acquirep(_p_)
                if wasSpinning {
                    _g_.m.spinning = true
                    atomic.Xadd(&sched.nmspinning, 1)
                }
                goto top
            }
            break
        }
    }

    // ……………………

    // Sleep
    stopm()
    goto top
}
```

This highlights M's persistence: it tries every run queue; if it still can't find work, it sleeps until another M wakes it.

First it gets the current g (g0), then the P bound to it.

It tries the local queue again; if that fails, it tries the global queue. If still nothing, it attempts to steal from other Ps.

Before stealing, it checks the overall situation. If all other Ps are idle, there is nothing to steal, so it jumps to `stop`. It also checks whether too many Ms are already spinning. If so, it avoids crowding and stops.

Before real stealing, it sets its spinning state to true and increments the global spinning count.

Now the stealing begins. Two nested loops: the outer loop controls the number of steal attempts, the inner loop controls the steal order and performs the steal. The inner loop visits all Ps, so overall it tries four full passes. That is persistent.

The inner loop does not always visit Ps in a fixed order. It uses a randomized order based on:

```golang
var stealOrder randomOrder

type randomOrder struct {
	count    uint32
	coprimes []uint32
}
```

On initialization, `count` might be 8, and `coprimes` is computed as the numbers less than 8 that are coprime with 8: `[1, 3, 5, 7]`.

Suppose the second loop starts with 2. The first P visited is P2. If the chosen coprime is 5, the next is 2+5=7, then 7+5=12, and 12%8=4, and so on.

On the final pass it even tries to steal the victim's `runnext`, because earlier failures show work is hard to find. `stealRunNextG` controls this:

```golang
stealRunNextG := i > 2
```

Once the target P is chosen, it calls `runqsteal(_p_, allp[enum.position()], stealRunNextG)`.

```golang
// Steal half of p2's work into _p_'s local queue.
func runqsteal(_p_, p2 *p, stealRunNextG bool) *g {
    // tail
    t := _p_.runqtail
    // Steal work from p2 into _p_.runq tail
    n := runqgrab(p2, &_p_.runq, t, stealRunNextG)
    if n == 0 {
        return nil
    }
    n--
    // Return the last g in the stolen batch
    gp := _p_.runq[(t+n)%uint32(len(_p_.runq))].ptr()
    if n == 0 {
        // Only one g was stolen
        return gp
    }
    // head
    h := atomic.Load(&_p_.runqhead) // load-acquire, synchronize with consumers
    // Check overflow
    if t-h+n >= uint32(len(_p_.runq)) {
        throw("runqsteal: runq overflow")
    }
    // Advance tail to include stolen work
    atomic.Store(&_p_.runqtail, t+n) // store-release, makes the item available for consumption
    return gp
}
```

`runqgrab` steals half of p2's work into `_p_`'s local runq:

```golang
n := runqgrab(p2, &_p_.runq, t, stealRunNextG)
```

`runqgrab` places the stolen work into `_p_.runq` starting at position `t`, which is `_p_`'s tail. So the work is quietly appended, and then `_p_.runqtail` is advanced to claim it.

Then it returns `n`, the number of stolen items. It decrements `n` and returns the last goroutine. If `n` becomes 0, only one goroutine was stolen and it returns immediately. Otherwise it advances the tail by `n` to commit the stolen work.

Now `runqgrab` itself:

```golang
// Grab runnable goroutines in bulk into batch.
// batch is a ring starting at batchHead.
// Return the number stolen; they can be run by any P.
func runqgrab(_p_ *p, batch *[256]guintptr, batchHead uint32, stealRunNextG bool) uint32 {
    for {
        // head
        h := atomic.Load(&_p_.runqhead) // load-acquire, synchronize with other consumers
        // tail
        t := atomic.Load(&_p_.runqtail) // load-acquire, synchronize with the producer
        // count
        n := t - h
        // take half
        n = n - n/2
        if n == 0 {
            if stealRunNextG {
                // Even steal runnext.
                // Try to steal from _p_.runnext.
                if next := _p_.runnext; next != 0 {
                    // Prevent stealing if _p_ is about to block and then run runnext.
                    // A synchronous channel recv/send takes ~50ns, so 3us gives ~50 chances.
                    if GOOS != "windows" {
                        usleep(3)
                    } else {
                        osyield()
                    }
                    if !_p_.runnext.cas(next, 0) {
                        continue
                    }
                    // Actually stole next
                    batch[batchHead%uint32(len(batch))] = next
                    // Return 1 stolen item
                    return 1
                }
            }
            // Nothing stolen
            return 0
        }
        // If n is too large, try again to avoid over-stealing
        if n > uint32(len(_p_.runq)/2) { // read inconsistent h and t
            continue
        }
        // Put g's into batch
        for i := uint32(0); i < n; i++ {
            g := _p_.runq[(h+i)%uint32(len(_p_.runq))]
            batch[(batchHead+i)%uint32(len(batch))] = g
        }
        // Commit by moving the head forward
        if atomic.Cas(&_p_.runqhead, h, h+n) { // cas-release, commits consume
            return n
        }
    }
}
```

The outer loop is infinite. It loads head and tail, computes half the number of goroutines, and if `n == 0` it checks `stealRunNextG`. If false, it returns 0. If true, it tries to steal `runnext`.

If `runnext` is non-empty, it sleeps 3us before stealing. This avoids stealing when the current g will block soon and then immediately run `runnext` (for example, a synchronous channel send). In that case stealing is not worth it. The sleep gives about 50 chances (at ~50ns each). Then it CASes `runnext` to 0 and returns 1.

Next, it checks whether `n` is still at most half the runq length. If another thread stole in the meantime, the queue may be smaller, so it retries.

Finally, it copies `n` goroutines into `batch` and CASes the head forward by `n`.

Back in `findrunnable`, after all this stealing, if it still cannot find work, it reaches the `stop` block.

It first locks so it can put P into the global idle-P list. But it checks the global queue one last time. If there is work, it tries the global queue again.

If not, it unbinds the current M from the current P:

```golang
// Unbind p from m
func releasep() *p {
	_g_ := getg()

	// ……………………

	_p_ := _g_.m.p.ptr()
	
	// ……………………

	// Clear some fields
	_g_.m.p = 0
	_g_.m.mcache = nil
	_p_.m = 0
	_p_.status = _Pidle
	return _p_
}
```

The main work is clearing `p.m` and setting the P state to `_Pidle`.

Then it puts P into the global idle-P list:

```golang
// Put p into the _Pidle list
//go:nowritebarrierrec
func pidleput(_p_ *p) {
	if !runqempty(_p_) {
		throw("pidleput: P has non-empty run queue")
	}
	_p_.link = sched.pidle
	sched.pidle.set(_p_)
	// Increase global idle P count
	atomic.Xadd(&sched.npidle, 1) // TODO: fast atomic
}
```

This is just list manipulation: point `p.link` to the previous head, then update `sched.pidle` to `p`.

Next it prepares to sleep, but still not giving up. It checks all Ps again; if any P has work (non-empty local queue), it grabs a P from the idle list:

```golang
// Try to get a p from the _Pidle list
//go:nowritebarrierrec
func pidleget() *p {
	_p_ := sched.pidle.ptr()
	if _p_ != nil {
		sched.pidle = _p_.link
		atomic.Xadd(&sched.npidle, -1) // TODO: fast atomic
	}
	return _p_
}
```

It gets the head and updates `sched.pidle`. It then calls `acquirep(_p_)` to bind the P to M, setting `p.m`, updating `p` to `_Prunning`, and setting `m.p`. Then it jumps back to `top` to try again.

Finally, it prepares to sleep:

```golang
// Sleep, stop executing until new work is available
func stopm() {
	// current goroutine, g0
	_g_ := getg()

	// ……………………
retry:
	lock(&sched.lock)
	// Put m into the global idle-m list
	mput(_g_.m)
	unlock(&sched.lock)
	// Enter sleep state
	notesleep(&_g_.m.park)
	// Woken by another M
	noteclear(&_g_.m.park)

	// ……………………

	acquirep(_g_.m.nextp.ptr())
	_g_.m.nextp = 0
}
```

It first puts M into the global idle-M list (requires a lock). Then it calls `notesleep(&_g_.m.park)` to sleep. Another M will wake it by calling `noteclear(&_g_.m.park)` when there is work. The parameter is the same in both calls: `&_g_.m.park`, which is of type:

```golang
type note struct {
	key uintptr
}
```

Just a single `key` field.

> The underlying implementation of `note` is OS-specific. Linux uses the `futex` syscall, while macOS uses `pthread_cond_t`. `note` abstracts these mechanisms.

> This abstraction makes it easy to add new platform support without changing higher-level code.

The paragraph above comes from ABO Zhang's series. Next let's look at `notesleep`:

```golang
// runtime/lock_futex.go
func notesleep(n *note) {
	// g0
	gp := getg()
	if gp != gp.m.g0 {
		throw("notesleep not on g0")
	}
	// -1 means sleep forever
	ns := int64(-1)

	// ……………………
	
	// We need a loop because futexsleep can return spuriously.
	// After futexsleep returns, check note.key; if it is still 0,
	// it means we were not woken by another thread and must sleep again.
	for atomic.Load(key32(&n.key)) == 0 {
		// Mark m as blocked
		gp.m.blocked = true
		futexsleep(key32(&n.key), 0, ns)

		// ……………………

		// Woken up, update flag
		gp.m.blocked = false
	}
}
```

Continue down the stack:

```golang
// runtime/os_linux.go
func futexsleep(addr *uint32, val uint32, ns int64) {
	var ts timespec

	if ns < 0 {
		futex(unsafe.Pointer(addr), _FUTEX_WAIT, val, nil, nil, 0)
		return
	}

	// ……………………
}
```

When `*addr == val`, it sleeps. `futex` is implemented in assembly:

```asm
TEXT runtime·futex(SB),NOSPLIT,$0
    // Prepare syscall arguments
	MOVQ	addr+0(FP), DI
	MOVL	op+8(FP), SI
	MOVL	val+12(FP), DX
	MOVQ	ts+16(FP), R10
	MOVQ	addr2+24(FP), R8
	MOVL	val3+32(FP), R9
	// Syscall number
	MOVL	$202, AX
	// Execute futex syscall and continue after wakeup
	SYSCALL
	// Save syscall return value
	MOVL	AX, ret+40(FP)
	RET
```

So when M cannot find work, it sleeps. When another thread finds work to do, it locates an idle M and wakes it via the `m.park` field. After wakeup it returns to `findrunnable`, continues searching, and once it finds a goroutine it returns to `schedule` and runs it.

This is the full process of how M finds work, after many efforts it finally succeeds.

# References

ABO Zhang: Goroutine scheduling strategy
https://mp.weixin.qq.com/s/2objs5JrlnKnwFbF4a2z2g
