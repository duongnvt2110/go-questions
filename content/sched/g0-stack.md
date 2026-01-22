---
weight: 709
title: "How g0 Stack and User Stack Switch"
slug: /g0-stack
---

In the previous section we covered the main goroutine's birth. It is not the first; with g0 it is the second. But this goroutine will execute user code.

The g0 stack runs scheduler code. After scheduling, we jump to user code. This involves switching stacks and registers. Function calls and returns rely on CPU register changes; goroutine switching is similar.

Continue in `newproc1`. There's a section that adjusts stack space; the result is usually 0, so ignore. Then:

```golang
// args position
spArg := sp
```

Arguments are copied from g0 stack to newg stack:

```golang
// copy args from g0 stack to new g stack
memmove(unsafe.Pointer(spArg), unsafe.Pointer(argp), uintptr(narg))
```

Since main has no args, this does nothing.

Next, initialize newg fields, especially pc and sp:

```golang
// zero newg.sched
memclrNoHeapPointers(unsafe.Pointer(&newg.sched), unsafe.Sizeof(newg.sched))
// set sched fields
newg.sched.sp = sp
newg.stktopsp = sp
// newg.sched.pc: where newg starts executing
newg.sched.pc = funcPC(goexit) + sys.PCQuantum
newg.sched.g = guintptr(unsafe.Pointer(newg))
gostartcallfn(&newg.sched, fn)
newg.gopc = callerpc
// set startpc to fn.fn; used for traceback and stack shrink
// actual start is sched.pc
newg.startpc = fn.fn
if _g_.m.curg != nil {
	newg.labels = _g_.m.curg.labels
}
```

First, `memclrNoHeapPointers` zeros newg.sched. Then set sched.sp to the new stack top, so the scheduler can restore SP when running the goroutine.

Key line:

```golang
newg.sched.pc = funcPC(goexit) + sys.PCQuantum
```

It sets pc to the second instruction of `goexit`, which cleans up after a goroutine exits. Why? See below.

`newg.sched.g` is set to newg's address. Recall gobuf:

```golang
type gobuf struct {
	sp   uintptr // rsp
	pc   uintptr // rip
	g    guintptr
	ctxt unsafe.Pointer
	ret  sys.Uintreg
	lr   uintptr
	bp   uintptr
}
```

Now the key function:

```golang
gostartcallfn(&newg.sched, fn) // adjust sched and newg stack
```

Implementation:

```golang
func gostartcallfn(gobuf *gobuf, fv *funcval) {
	var fn unsafe.Pointer
	if fv != nil {
		// fn: goroutine entry, init is runtime.main
		fn = unsafe.Pointer(fv.fn)
	} else {
		fn = unsafe.Pointer(funcPC(nilfunc))
	}
	gostartcall(gobuf, fn, unsafe.Pointer(fv))
}

func gostartcall(buf *gobuf, fn, ctxt unsafe.Pointer) {
	// stack top: currently only fn args
	sp := buf.sp

	// ......

	// reserve space for return address
	sp -= sys.PtrSize
	// put buf.pc (goexit+1) as return address
	// pretend fn was called by goexit so fn returns to goexit cleanup
	*(*uintptr)(unsafe.Pointer(sp)) = buf.pc
	// reset sp
	buf.sp = sp
	// when scheduled, start at fn (runtime.main)
	buf.pc = uintptr(fn)
	buf.ctxt = ctxt
}
```

`gostartcallfn` extracts the function pointer from funcval and calls `gostartcall`. It decreases sp to reserve return address space, and writes buf.pc (goexit+1) at the top. Then it sets buf.pc to fn, which is the real entry (runtime.main).

Now when the scheduler runs this goroutine, it restores SP/PC from gobuf and the goroutine starts at runtime.main. When it returns, it jumps to goexit to run cleanup. So goexit "sneaks" its address onto the stack to ensure cleanup after every goroutine.

After setting newg.sched, the diagram advances:

![set newg.sched](../assets/27.png)

The diagram shows newg.sched.pc pointing to runtime.main, newg.sched.sp pointing to newg's stack top. The top of stack holds a return address to runtime.goexit. When goroutine exits, that address loads into PC and runs cleanup.

Then mark newg runnable and set its id:

```golang
// set status to runnable
casgstatus(newg, _Gdead, _Grunnable)
newg.goid = int64(_p_.goidcache)
```

Each P allocates ids in batches (16). Each new goroutine increments id. g0 has id 0, main has id 1.

Once runnable, newg is put into the P's local run queue, waiting to be scheduled. User code cannot control when it runs.

```golang
// put G into _p_ local run queue
runqput(_p_, newg, true)

// runqput tries to put g into local runnable queue.
// if next is false, put at tail; if true, put in p.runnext.
// if run queue is full, move to global queue.
// runnext has higher priority.
func runqput(_p_ *p, gp *g, next bool) {
	// ......

	if next {
	retryNext:
		oldnext := _p_.runnext
		if !_p_.runnext.cas(oldnext, guintptr(unsafe.Pointer(gp))) {
			// other threads modifying runnext; retry
			goto retryNext
		}
		if oldnext == 0 {
			return
		}
		// move old runnext into normal runq
		gp = oldnext.ptr()
	}

retry:
	h := atomic.Load(&_p_.runqhead)
	t := _p_.runqtail
	if t-h < uint32(len(_p_.runq)) {
		_p_.runq[t%uint32(len(_p_.runq))].set(gp)
		atomic.Store(&_p_.runqtail, t+1)
		return
	}
	// local queue full, put into global
	if runqputslow(_p_, gp, h, t) {
		return
	}
	// queue not full; retry
	goto retry
}
```

`runqput` adds the new goroutine to the P's local run queue. If the local queue is full, it goes to the global queue. If `next` is true, the goroutine goes to `runnext` with highest priority, ahead of normal queue.
