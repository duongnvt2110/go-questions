---
weight: 708
title: "How the Main Goroutine Is Created"
slug: /main-goroutine
---

In the previous section we covered scheduler initialization. Now the scheduler is ready, but we need runnable entities. This article explains how the main goroutine is born and scheduled.

Continuing from the code: after `schedinit` in `runtime·rt0_go`, we see:

```asm
// create a new goroutine to start the program
MOVQ	$runtime·mainPC(SB), AX		// entry
// push second arg to newproc: function to execute
// AX = &funcval{runtime·main},
PUSHQ	AX
// push first arg: size of args for runtime.main (0)
PUSHQ	$0			// arg size
// create main goroutine
CALL	runtime·newproc(SB)
POPQ	AX
POPQ	AX

// start this M
// main thread enters scheduling loop and runs the new goroutine
CALL	runtime·mstart(SB)

// should never return; if it does, crash
MOVL	$0xf1, 0xf1  // crash
RET
```

The lines before `newproc` build the call stack. After `runtime·newproc`, a new goroutine runs mainPC, i.e. `runtime.main()`. `runtime.main()` eventually calls the user `main` function.

Focus on `newproc`:

```golang
// src/runtime/proc.go
// create a new g to run fn with siz bytes of args
// put it on the G queue
// compiler rewrites go statements to this

//go:nosplit
func newproc(siz int32, fn *funcval)
```

When you write:

```golang
go func() {
    // work
}()
```

The compiler translates it to `newproc`.

`newproc` needs two params: the function to run (fn) and the size of its args.

In our case, the first arg is 0 because `runtime.main` takes no args:

```golang
// src/runtime/proc.go

func main()
```

The second arg is the address of `runtime.main`.

Why pass arg size? Each goroutine has its own stack (initially 2K, grows). `newproc` creates a new goroutine to run fn, which uses the new goroutine's stack. The arguments are on the old goroutine's stack, so they must be copied to the new stack. The size determines how much to copy.

`newproc`'s second argument is a `funcval`:

```golang
type funcval struct {
	fn uintptr
	// variable-size, fn-specific data here
}
```

It's variable-length: the first field is a pointer to the function, and the arguments are stored immediately after.

Reference example:

```golang
package main

func hello(msg string) {
	println(msg)
}

func main() {
	go hello("hello world")
}
```

Stack layout:

![fn and args](../assets/25.png)

Stack top holds siz, then function address, then arguments. For string, it's an address. So we push arg address, then arg size.

Now `newproc`:

```golang
// src/runtime/proc.go

//go:nosplit
func newproc(siz int32, fn *funcval) {
	// address of first argument
	argp := add(unsafe.Pointer(&fn), sys.PtrSize)
	// caller pc: return address pushed by call
	pc := getcallerpc(unsafe.Pointer(&siz))
	// systemstack switches to g0 stack to run the function
	// create goroutine on g0 stack
	// parameters: fn entry, argp, siz, caller pc
	
	systemstack(func() {
		newproc1(fn, (*uint8)(argp), siz, 0, pc)
	})
}
```

`argp` skips fn to get the address of fn's arguments.

`getcallerpc` returns the caller PC, i.e., the address after `CALL runtime·newproc(SB)` (the `POPQ AX` in `runtime·rt0_go`).

`systemstack` runs on g0 stack. In initialization, `runtime·rt0_go` is already on g0, so it runs directly. For user `go xxx`, it switches to g0 and back.

Next, `newproc1`. For continuity, here's the full function with comments. This article focuses on key parts.

```golang
// create a new g to run fn
func newproc1(fn *funcval, argp *uint8, narg int32, nret int32, callerpc uintptr) *g {
	// current goroutine pointer
	// because we are on g0 stack, _g_ = g0
	_g_ := getg()

	if fn == nil {
		_g_.m.throwing = -1 // do not dump full stacks
		throw("go of nil func value")
	}
	_g_.m.locks++ // disable preemption because it can be holding p in a local var

	// args + return size (aligned)
	siz := narg + nret
	siz = (siz + 7) &^ 7

	// ......

	// p bound to current thread
	// init: _p_ = g0.m.p == allp[0]
	_p_ := _g_.m.p.ptr()
	// get an unused g from p local cache; init is empty
	newg := gfget(_p_)
	if newg == nil {
		// allocate a new g and stack
		newg = malg(_StackMin)
		// set g status to _Gdead
		casgstatus(newg, _Gidle, _Gdead)
		// add to allgs
		allgadd(newg) // publishes with Gdead so GC won't scan uninitialized stack
	}
	if newg.stack.hi == 0 {
		throw("newproc1: newg missing stack")
	}

	if readgstatus(newg) != _Gdead {
		throw("newproc1: new g is not Gdead")
	}

	// compute stack frame size and align
	totalSize := 4*sys.RegSize + uintptr(siz) + sys.MinFrameSize
	totalSize += -totalSize & (sys.SpAlign - 1)
	// compute sp
	sp := newg.stack.hi - totalSize
	// args location
	spArg := sp

	// ......

	if narg > 0 {
		// copy args from old stack to new g stack
		memmove(unsafe.Pointer(spArg), unsafe.Pointer(argp), uintptr(narg))

		// ......
	}

	// zero newg.sched
	memclrNoHeapPointers(unsafe.Pointer(&newg.sched), unsafe.Sizeof(newg.sched))
	// set sched fields
	newg.sched.sp = sp
	newg.stktopsp = sp
	// sched.pc is where newg starts execution
	newg.sched.pc = funcPC(goexit) + sys.PCQuantum
	newg.sched.g = guintptr(unsafe.Pointer(newg))
	gostartcallfn(&newg.sched, fn)
	newg.gopc = callerpc
	// set startpc to fn.fn, used for traceback and stack shrink
	// actual start is sched.pc
	newg.startpc = fn.fn
	if _g_.m.curg != nil {
		newg.labels = _g_.m.curg.labels
	}
	if isSystemGoroutine(newg) {
		atomic.Xadd(&sched.ngsys, +1)
	}
	newg.gcscanvalid = false
	// set status to runnable
	casgstatus(newg, _Gdead, _Grunnable)

	if _p_.goidcache == _p_.goidcacheend {
		_p_.goidcache = atomic.Xadd64(&sched.goidgen, _GoidCacheBatch)
		_p_.goidcache -= _GoidCacheBatch - 1
		_p_.goidcacheend = _p_.goidcache + _GoidCacheBatch
	}
	// set goid
	newg.goid = int64(_p_.goidcache)
	_p_.goidcache++
	
	// ........
	
	// put G into _p_ local run queue
	runqput(_p_, newg, true)

	if atomic.Load(&sched.npidle) != 0 && atomic.Load(&sched.nmspinning) == 0 && mainStarted {
		wakep()
	}
	_g_.m.locks--
	if _g_.m.locks == 0 && _g_.preempt {
		_g_.stackguard0 = stackPreempt
	}
	return newg
}
```

The code runs on the g0 stack, so `_g_ := getg()` always returns `_g_ = g0`. Then it finds the bound P (p0).

Next, it tries to get an idle G from p0:

```golang
// get an unused g from p local cache; init is empty
newg := gfget(_p_)
```

If none, it allocates a new G on the heap with a 2KB stack, sets its stack fields, marks it _Gdead, and adds it to allgs. After this, we have a new 2K stack on the heap. The diagram expands:

![created new goroutine](../assets/26.png)

Thus the main goroutine is born.

# References

[Ousen - keyword go] https://github.com/changkun/go-under-the-hood/blob/master/book/zh-cn/part3compile/ch11keyword/go.md

[Ousen - Go scheduler] https://github.com/changkun/go-under-the-hood/blob/master/book/zh-cn/part2runtime/ch06sched/init.md
