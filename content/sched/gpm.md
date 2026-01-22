---
weight: 706
title: "What Is GPM"
slug: /gpm
---

G, P, M are the three core components of the Go scheduler. They work together so the scheduler runs efficiently. This is one key reason Go supports high concurrency. Let's understand the GPM model.

First, G (goroutine). It stores goroutine state and some CPU registers (e.g., IP) so the CPU knows where to resume.

> When a goroutine is moved off the CPU, the scheduler saves register values into fields of the g object.

> When a goroutine is scheduled to run, the scheduler restores those saved register values into CPU registers.

This series uses Go 1.9.2. Source of g:

```golang
type g struct {

	// goroutine stack
	stack       stack   // offset known to runtime/cgo
	// stack guard for growth/shrink, preemption flags
	stackguard0 uintptr // offset known to liblink
	stackguard1 uintptr // offset known to liblink

	_panic         *_panic // innermost panic - offset known to liblink
	_defer         *_defer // innermost defer
	// current m bound to g
	m              *m      // current m; offset known to arm liblink
	// goroutine scheduling context
	sched          gobuf
	syscallsp      uintptr        // if status==Gsyscall, syscallsp = sched.sp to use during gc
	syscallpc      uintptr        // if status==Gsyscall, syscallpc = sched.pc to use during gc
	stktopsp       uintptr        // expected sp at top of stack, to check in traceback
	// parameter passed on wakeup
	param          unsafe.Pointer // passed parameter on wakeup
	atomicstatus   uint32
	stackLock      uint32 // sigprof/scang lock; TODO: fold in to atomicstatus
	goid           int64
	// approximate time when g becomes blocked
	waitsince      int64  // approx time when the g become blocked
	// reason for blocking
	waitreason     string // if status==Gwaiting
	// next g in global queue
	schedlink      guintptr
	// preemption flag
	preempt        bool     // preemption signal, duplicates stackguard0 = stackpreempt
	paniconfault   bool     // panic (instead of crash) on unexpected fault address
	preemptscan    bool     // preempted g does scan for gc
	gcscandone     bool     // g has scanned stack; protected by _Gscan bit in status
	gcscanvalid    bool     // false at start of gc cycle, true if G has not run since last scan; TODO: remove?
	throwsplit     bool     // must not split stack
	raceignore     int8     // ignore race detection events
	sysblocktraced bool     // StartTrace has emitted EvGoInSyscall about this goroutine
	// cputicks after syscall returns, for tracing
	sysexitticks   int64    // cputicks when syscall has returned (for tracing)
	traceseq       uint64   // trace event sequencer
	tracelastp     puintptr // last P emitted an event for this goroutine
	// if LockOsThread called, g binds to an m
	lockedm        *m
	sig            uint32
	writebuf       []byte
	sigcode0       uintptr
	sigcode1       uintptr
	sigpc          uintptr
	// pc of go statement that created this goroutine
	gopc           uintptr // pc of go statement that created this goroutine
	// pc of goroutine function
	startpc        uintptr // pc of goroutine function
	racectx        uintptr
	waiting        *sudog         // sudog structures this g is waiting on (that have a valid elem ptr); in lock order
	cgoCtxt        []uintptr      // cgo traceback context
	labels         unsafe.Pointer // profiler labels
	// cached timer for time.Sleep
	timer          *timer         // cached timer for time.Sleep

	gcAssistBytes int64
}
```

Important fields are annotated; others are less relevant or not yet understood.

`g` references two simple structs. `stack` describes the goroutine stack:

```golang
// stack range: [lo, hi)
type stack struct {
    // stack top, low address
	lo uintptr
	// stack bottom, high address
	hi uintptr
}
```

A goroutine needs more than stack: PC, SP, etc. `gobuf` stores them:

```golang
type gobuf struct {
	// rsp register
	sp   uintptr
	// rip register
	pc   uintptr
	// goroutine pointer
	g    guintptr
	ctxt unsafe.Pointer // must be pointer for gc scan
	// syscall return value
	ret  sys.Uintreg
	lr   uintptr
	bp   uintptr // for GOEXPERIMENT=framepointer
}
```

Now M (machine). It represents an OS thread. G must run on M, M is the worker. The m struct stores M's stack info, current G, bound P, etc.

When M has no work, before sleeping it spins: checks global queue, network poller, tries GC tasks, or steals work.

m source:

```golang
// m represents a worker thread
// holds its own stack info
type m struct {
	// stack used by the OS thread (for scheduler code)
	// user goroutine code uses the goroutine stack, so switching occurs
	g0      *g     // goroutine with scheduling stack/
	morebuf gobuf  // gobuf arg to morestack
	divmod  uint32 // div/mod denominator for arm - known to liblink

	// Fields not known to debuggers.
	procid        uint64     // for debuggers, but offset not hard-coded
	gsignal       *g         // signal-handling g
	sigmask       sigset     // storage for saved signal mask
	// thread-local storage for binding m to thread
	tls           [6]uintptr // thread-local storage (for x86 extern register)
	mstartfn      func()
	// current running goroutine
	curg          *g       // current running goroutine
	caughtsig     guintptr // goroutine running during fatal signal
	// p bound to this m
	p             puintptr // attached p for executing go code (nil if not executing go code)
	nextp         puintptr
	id            int32
	mallocing     int32
	throwing      int32
	// if non-empty, keep curg on this m
	preemptoff    string // if != "", keep curg running on this m
	locks         int32
	softfloat     int32
	dying         int32
	profilehz     int32
	helpgc        int32
	// true when m is spinning and stealing work
	spinning      bool // m is out of work and is actively looking for work
	// m is blocked on a note
	blocked       bool // m is blocked on a note
	// m is executing write barrier
	inwb          bool // m is executing a write barrier
	newSigstack   bool // minit on C thread called sigaltstack
	printlock     int8
	// executing cgo call
	incgo         bool // m is executing a cgo call
	fastrand      uint32
	// total cgo calls
	ncgocall      uint64      // number of cgo calls in total
	ncgo          int32       // number of cgo calls currently in progress
	cgoCallersUse uint32      // if non-zero, cgoCallers in use temporarily
	cgoCallers    *cgoCallers // cgo traceback if crashing in cgo call
	// when no goroutine to run, m sleeps on park; others wake it
	park          note
	// list of all m
	alllink       *m // on allm
	schedlink     muintptr
	mcache        *mcache
	lockedg       *g
	createstack   [32]uintptr // stack that created this thread.
	freglo        [16]uint32  // d[i] lsb and f[i]
	freghi        [16]uint32  // d[i] msb and f[i+16]
	fflag         uint32      // floating point compare flags
	locked        uint32      // tracking for lockosthread
	// next m waiting on lock
	nextwaitm     uintptr     // next m waiting for lock
	needextram    bool
	traceback     uint8
	waitunlockf   unsafe.Pointer // todo go func(*g, unsafe.pointer) bool
	waitlock      unsafe.Pointer
	waittraceev   byte
	waittraceskip int
	startingtrace bool
	syscalltick   uint32
	// thread id
	thread        uintptr // thread handle

	// these are here because they are too large to be on the stack
	// of low-level NOSPLIT functions.
	libcall   libcall
	libcallpc uintptr // for cpu profiler
	libcallsp uintptr
	libcallg  guintptr
	syscall   libcall // stores syscall parameters on windows

	mOS
}
```

Now P (processor). It provides execution context for M, holding resources such as local runnable queue and memory cache.

An M can run goroutines only when bound to a P. If M blocks, its P can be handed to another M.

```golang
// p holds resources required by Go runtime
type p struct {
	lock mutex

	// index in allp
	id          int32
	status      uint32 // one of pidle/prunning/...
	link        puintptr
	// incremented each schedule
	schedtick   uint32
	// incremented each syscall
	syscalltick uint32
	// used by sysmon to record syscall/run time
	sysmontick  sysmontick // last tick observed by sysmon
	// bound m; nil if idle
	m           muintptr   // back-link to associated m (nil if idle)
	mcache      *mcache
	racectx     uintptr

	deferpool    [5][]*_defer // pool of defer structs
	deferpoolbuf [5][32]*_defer

	// cache of goroutine ids
	goidcache    uint64
	goidcacheend uint64

	// local runnable queue, no lock needed
	runqhead uint32
	runqtail uint32
	// circular queue
	runq     [256]guintptr
	
	// runnext is a runnable G with higher priority
	runnext guintptr

	// available Gs (status == Gdead)
	gfree    *g
	gfreecnt int32

	sudogcache []*sudog
	sudogbuf   [128]*sudog

	tracebuf traceBufPtr
	traceSwept, traceReclaimed uintptr

	palloc persistentAlloc // per-P to avoid mutex

	// Per-P GC state
	gcAssistTime     int64 // Nanoseconds in assistAlloc
	gcBgMarkWorker   guintptr
	gcMarkWorkerMode gcMarkWorkerMode
	runSafePointFn uint32 // if 1, run sched.safePointFn at next safe point

	pad [sys.CacheLineSize]byte
}
```

GPM work together: G runs on M, M relies on P resources, P holds runnable Gs. They interdepend.

Relationship diagram:

![Cao Da notes GPM relationship](../assets/14.png)

M pulls runnable Gs from its bound P's local queue, from the network poller, and steals from other Ps.

Finally, a macro summary of GPM states.

G state transitions:

![G state transitions](../assets/15.png)

(Note: GC states omitted.)

P state transitions:

![P state transitions](../assets/16.png)

> Typically (without changing P count at runtime), P transitions among four states. At init, all Ps are in `_Pgcstop`. After `runtime.procresize`, they go to `_Pidle`.

> When an M needs to run, it calls `runtime.acquirep` to set P to `Prunning`, and `runtime.releasep` to release it.

> When a G enters a syscall, P becomes `_Psyscall`. If sysmon retakes it (`runtime.retake`), it becomes `_Pidle`.

> During GC, P becomes `_Pgcstop`, and after `runtime.startTheWorld` it becomes `_Prunning`.

M state transitions:

![M state transitions](../assets/17.png)

M has two states: spinning and non-spinning. When spinning, it actively looks for work; if none, it stops spinning and sleeps. When work arrives, another thread wakes it and it spins again.
