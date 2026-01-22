---
weight: 707
title: "Scheduler initialization process"
slug: /init
---

In the previous section we covered the GPM structures. In this section we study the Go scheduler structure and the whole initialization process of the scheduler.

In the source code, the scheduler struct is `schedt`, which stores scheduler state and the global runnable G queue. The code is:

```golang
// Scheduler state.
type schedt struct {
	// accessed atomically. keep at top to ensure alignment on 32-bit systems.
	// Must be accessed atomically.
	// Keep at the top to ensure alignment on 32-bit systems.
	goidgen  uint64
	lastpoll uint64

	lock mutex

	// List of idle worker threads
	midle        muintptr // idle m's waiting for work
	// Number of idle worker threads
	nmidle       int32    // number of idle m's waiting for work
	// Number of idle, locked m's
	nmidlelocked int32    // number of locked m's waiting for work
	// Number of created worker threads
	mcount       int32    // number of m's that have been created
	// Maximum number of worker threads allowed
	maxmcount    int32    // maximum number of m's allowed (or die)

	// Number of system goroutines, updated atomically
	ngsys uint32 // number of system goroutines; updated atomically

	// List of idle p objects
	pidle      puintptr // idle p's
	// Number of idle p objects
	npidle     uint32
	nmspinning uint32 // See "Worker thread parking/unparking" comment in proc.go.

	// Global runnable queue.
	// Global runnable G queue
	runqhead guintptr // head
	runqtail guintptr // tail
	runqsize int32 // size

	// Global cache of dead G's.
	// Global cache of dead Gs
	// Exited goroutines cached
	// Avoid allocating every time a goroutine is created
	gflock       mutex
	gfreeStack   *g
	gfreeNoStack *g
	// Number of free g's
	ngfree       int32

	// Central cache of sudog structs.
	// Central cache of sudog structs
	sudoglock  mutex
	sudogcache *sudog

	// Central pool of available defer structs of different sizes.
	// Central pool of defer structs of different sizes
	deferlock mutex
	deferpool [5]*_defer

	gcwaiting  uint32 // gc is waiting to run
	stopwait   int32
	stopnote   note
	sysmonwait uint32
	sysmonnote note

	// safepointFn should be called on each P at the next GC
	// safepoint if p.runSafePointFn is set.
	safePointFn   func(*p)
	safePointWait int32
	safePointNote note

	profilehz int32 // cpu profiling rate

	// Last time gomaxprocs was changed, in ns
	procresizetime int64 // nanotime() of last change to gomaxprocs
	totaltime      int64 // ∫gomaxprocs dt up to procresizetime
}
```

During program execution, there is only one `schedt` instance, and it maintains all scheduler information.

In `proc.go` and `runtime2.go` there are some important global variables:

```golang
// Total g count
allglen     uintptr

// All g's
allgs    []*g

// All m's
allm        *m

// All p's, _MaxGomaxprocs = 1024
allp        [_MaxGomaxprocs + 1]*p

// Max p, defaults to ncpu
gomaxprocs  int32

// Obtained at startup via osinit
ncpu        int32

// Scheduler state
sched       schedt

// The process main thread
m0           m

// g0 for m0, i.e. m0.g0 = &g0
g0           g
```

> During program initialization, these globals are set to zero values: pointers are nil, slices are nil, ints are 0, and struct fields are their type's zero value.

> Therefore, at program start `allgs`, `allm`, and `allp` contain no g, m, or p.

Not only Go programs: when the OS loads an executable, it usually goes through these phases:

> 1. Read the executable from disk and load it into memory.
> 2. Create the process and the main thread.
> 3. Allocate stack space for the main thread.
> 4. Copy command-line arguments onto the main thread's stack.
> 5. Put the main thread into the OS run queue to be scheduled.

This description is from the “Go core programming techniques” scheduling series.

Let’s review Go program initialization using a `Hello World` example:

```golang
package main

import "fmt"

func main() {
	fmt.Println("hello world")
}
```

Run in the project root:

```shell
go build -gcflags "-N -l" -o hello src/main.go
```

`-gcflags "-N -l"` disables compiler optimizations and inlining so breakpoints match source locations.

You will get an executable `hello`. Run:

```shell
[qcrao@qcrao hello-world]$ gdb hello
```

In gdb, run `info files` to see the executable headers and segments:

![gdb info](../assets/18.png)

You also get the entry address: 0x450e20.

```shell
(gdb) b *0x450e20
Breakpoint 1 at 0x450e20: file /usr/local/go/src/runtime/rt0_linux_amd64.s, line 8.
```

This is the Go entry address. I ran on Linux, so the entry file is `src/runtime/rt0_linux_amd64.s`. The runtime directory has entry files for many OS/arch pairs. The code is:

```asm
TEXT _rt0_amd64_linux(SB),NOSPLIT,$-8
	LEAQ	8(SP), SI // argv
	MOVQ	0(SP), DI // argc
	MOVQ	$main(SB), AX
	JMP	AX
```

This loads `argc` and `argv` from memory into registers. `LEAQ` computes the memory address; it puts the argv address into SI. Finally it jumps to:

```asm
TEXT main(SB),NOSPLIT,$-8
    MOVQ	$runtime·rt0_go(SB), AX
	JMP	AX
```

Then it jumps to `runtime·rt0_go(SB)` to do all Go startup initialization. This is in `/usr/local/go/src/runtime/asm_amd64.s`:

```asm
TEXT runtime·rt0_go(SB),NOSPLIT,$0
    // copy arguments forward on an even stack
    MOVQ    DI, AX      // argc
    MOVQ    SI, BX      // argv
    SUBQ    $(4*8+7), SP        // 2args 2auto
    // Align SP to 16 bytes
    ANDQ    $~15, SP
    // argc at SP+16
    MOVQ    AX, 16(SP)
    // argv at SP+24
    MOVQ    BX, 24(SP)
    
    // create istack out of the given (operating system) stack.
    // _cgo_init may update stackguard.
    // Allocate stack for g0

    // Put g0 address into DI
    MOVQ    $runtime·g0(SB), DI
    // BX = SP - 64*1024 + 104
    LEAQ    (-64*1024+104)(SP), BX
    // g0.stackguard0 = SP - 64*1024 + 104
    MOVQ    BX, g_stackguard0(DI)
    // g0.stackguard1 = SP - 64*1024 + 104
    MOVQ    BX, g_stackguard1(DI)
    // g0.stack.lo = SP - 64*1024 + 104
    MOVQ    BX, (g_stack+stack_lo)(DI)
    // g0.stack.hi = SP
    MOVQ    SP, (g_stack+stack_hi)(DI)

    // ……………………
    // many CPU capability checks omitted
    // ……………………

    // Initialize m TLS
    // DI = &m0.tls
    LEAQ    runtime·m0+m_tls(SB), DI
    // Call settls to set TLS; DI is the argument
    // After this, m.tls can be found via the fs segment register
    CALL    runtime·settls(SB)

    // store through it, to make sure it works
    // Get fs base into BX (m0.tls[1]); get_tls is compiler-generated
    get_tls(BX)
    MOVQ    $0x123, g(BX)
    MOVQ    runtime·m0+m_tls(SB), AX
    CMPQ    AX, $0x123
    JEQ 2(PC)
```

After this code runs, the Go program can start. This is core initialization. In this section we only got to line 80, which is the scheduler init function:

```
CALL runtime·schedinit(SB)
```

After `schedinit` returns, all scheduler parameters are initialized; everything is in place. Next we explain the assembly above in detail.

# Align SP

The first part aligns SP to a 16-byte boundary:

```asm
// Align the stack pointer to a 16-byte boundary
ANDQ    $~15, SP
```

First SP is decremented by 39 bytes and then ANDed. The low four bits of `15` are all 1 (`1111`), so `~15` has low bits 0. ANDing zeros the low 4 bits of SP so it becomes 16-byte aligned.

Why? A diagram makes it clear, but first note: in `_rt0_amd64_linux`, DI holds argc (8 bytes) and SI holds argv (8 bytes).

![SP alignment](../assets/19.png)
![SP alignment](../assets/20.png)

The arrows mark 16-byte boundaries. Step 1 moves SP down 39 bytes; step 2 ANDs with `~15`.

There are two cases, hence the extra 7 bytes in step 1. In the first diagram, SP decreases by 1 after the AND; in the second it decreases by 9. Both end up aligned to 16 bytes.

Both diagrams show a 16-byte gap between SP and argc. We will use it later.

Why align to 16 bytes? Because SSE instructions require 16-byte alignment for memory addresses.

# Initialize g0 stack

Next, g0's stack is initialized. g0 provides the runtime stack for executing runtime code.

```asm
// Put g0 address into DI
MOVQ    $runtime·g0(SB), DI
// BX = SP - 64*1024 + 104
LEAQ    (-64*1024+104)(SP), BX
// g0.stackguard0 = SP - 64*1024 + 104
MOVQ    BX, g_stackguard0(DI)
// g0.stackguard1 = SP - 64*1024 + 104
MOVQ    BX, g_stackguard1(DI)
// g0.stack.lo = SP - 64*1024 + 104
MOVQ    BX, (g_stack+stack_lo)(DI)
// g0.stack.hi = SP
MOVQ    SP, (g_stack+stack_hi)(DI)
```

L2 stores the g0 address in DI; L4 moves SP down by (64K-104) bytes and stores it in BX; L6 sets g0.stackguard0; L8 sets g0.stackguard1; L10 sets g0.stack.lo; L12 sets g0.stack.hi.

After this, g0 stack looks like:

![g0 stack](../assets/21.png)

# Bind the main thread to m0

Skipping CPU checks, we reach the part that binds the main thread to m0:

```asm
// Initialize m TLS
// DI = &m0.tls
LEAQ    runtime·m0+m_tls(SB), DI
// Call settls to set TLS
CALL    runtime·settls(SB)

// Get fs base into BX (m0.tls[1])
get_tls(BX)
```

m0 is a global variable, and it must be bound to a worker thread to run. The runtime starts multiple worker threads, each bound to its own m. But the code must use `m0` consistently. This requires TLS (Thread Local Storage).

In general, global variables are visible to all threads; static variables inside functions are also shared. To have thread-private globals, we use TLS.

If a variable should be visible inside a thread across function calls but not visible to other threads (thread-local static memory), TLS provides that.

Continuing: L3 stores `m0.tls` into DI and calls `settls`. TLS is an array in `m`.

`runtime·settls(SB)` is in `src/runtime/sys_linux_amd64.s`. It uses a syscall to set the fs base to `m.tls[1]`. The fs base can be accessed via the CPU fs register.

> Each thread has its own CPU registers. When the OS switches threads, it saves and restores registers, so each thread can access its own fs.

Thus the worker thread can find `m.tls` via the fs register.

For a detailed analysis of `settls`, see ABO Zhang's tutorial #12.

After setting TLS, the code verifies it works. If not, it crashes.

```asm
// get TLS into BX
get_tls(BX)
MOVQ    $0x123, g(BX)
MOVQ    runtime·m0+m_tls(SB), AX
CMPQ    AX, $0x123
JEQ 2(PC)
```

L1 gets TLS; L2 stores `0x123` into `m.tls[0]`; L3 loads `m.tls[0]` into AX; L4 compares them. If not equal, it crashes.

Continue:

```asm
// Get fs base into BX
get_tls(BX)
// Store g0 address into CX, CX = &g0
MOVQ    $runtime·g0(SB), CX
// Store g0 address into TLS, i.e. m0.tls[0] = &g0
MOVQ    CX, g(BX)
// Store m0 address into AX, AX = &m0
MOVQ    $runtime·m0(SB), AX
```

L3 stores `m.tls` into BX; L5 stores g0 into CX; L7 stores CX (g0) into `m.tls[0]`; L9 stores m0 into AX; L13 stores g0 into m0.g0; L16 stores m0 into g0.m. In other words:

- m.tls[0] -> g0
- g0.m -> m0
- m0.g0 -> g0

This links the main thread, m0, and g0. From TLS you can find g0, from g0 you can find m0, and from m0 you can find g0. The main thread is now associated with m0 and g0.

> This also shows that TLS stores a pointer to g, not a pointer to m.

> Currently it points to g0, meaning we are running on the g0 stack.

So the diagram now includes m0:

![Main thread binds to m0 and g0](../assets/22.png)

# Initialize m0

Continuing:

```asm
// Initialize system core count
CALL runtime·osinit(SB)
// Scheduler initialization
CALL runtime·schedinit(SB)
```

L1-L2 move 16(SP) to 0(SP), i.e. move argc to stack top. L3-L4 store argv at 8(SP), then call `runtime·args` to process arguments.

Then it calls `osinit` to initialize `ncpu`, and `schedinit`, which is our focus.

# schedinit

`schedinit` is in `src/runtime/proc.go`:

```golang
// The bootstrap sequence is:
//
//  call osinit
//  call schedinit
//  make & queue new G
//  call runtime·mstart
//
// The new G calls runtime·main.
func schedinit() {
	// ……………………

	// Max number of system threads.
	// scheduler maxmcount = 10000
	mcount = 0
	maxmcount = 10000

	// Initialize allp
	// Use gomaxprocs
	procs := int(gomaxprocs)
	if n, ok := atoi32(gogetenv("GOMAXPROCS")); ok && n > 0 {
		procs = int(n)
	}
	if procresize(procs) != procs {
		throw("procresize failed")
	}

	// ……………………
}
```

It initializes some scheduler parameters and sets the max thread count. It reads `GOMAXPROCS` (default is number of CPUs) and then calls `procresize` to initialize all P structures.

We will look at `procresize` later; for now continue in `rt0_go`.

After `schedinit` completes, it creates the main goroutine and starts the scheduler loop:

```asm
// newproc's second argument: the function for the new goroutine
MOVQ    $runtime·mainPC(SB), AX
PUSHQ   AX
// newproc's first argument: arg size of runtime.main (0)
PUSHQ   $0
// Create main goroutine
CALL    runtime·newproc(SB)
POPQ    AX
POPQ    AX

// Start scheduling loop to run the new goroutine
CALL    runtime·mstart(SB)

// It never returns; if it does, crash
MOVQ    $0, AX
MOVQ    AX, 0
RET
```

This completes startup. From here the Go program runs.

We will now explain the rest of `rt0_go` in detail.

# Adjust SP

We already covered the 16-byte alignment, and the reason for the extra 16-byte gap between SP and argc.

# Initialize g0

We covered g0 initialization. g0 uses the current OS thread stack and provides runtime stack space.

# Initialize TLS and bind m0/g0

We covered how `settls` sets TLS, how the runtime verifies it, and how g0/m0 are linked.

# Initialize system info and scheduler

After this, it calls:

- `args` to process argv
- `osinit` to set `ncpu`
- `schedinit` to initialize the scheduler

# Create main goroutine and enter schedule

Finally it calls `newproc` to create the main goroutine and then `mstart` to start the scheduling loop.

At this point the scheduler is fully initialized and the program starts running user code.

# Focus on schedinit

Now let's focus on `schedinit`:

```golang
// src/runtime/proc.go

// The bootstrap sequence is:
//
//\tcall osinit
//\tcall schedinit
//\tmake & queue new G
//\tcall runtime·mstart
//
// The new G calls runtime·main.
func schedinit() {
\t// getg is implemented by the compiler
\t// get_tls(CX)
\t// MOVQ g(CX), BX; BX now holds the current g pointer
\t_g_ := getg()
\tif raceenabled {
\t\t_g_.racectx, raceprocctx0 = raceinit()
\t}

\t// At most 10000 worker threads
\tsched.maxmcount = 10000

\ttracebackinit()
\tmoduledataverify()

\t// Initialize stack reuse list
\tstackinit()
\tmallocinit()

\t// Initialize m0
\tmcommoninit(_g_.m)
\talginit()       // maps must not be used before this call
\tmodulesinit()   // provides activeModules
\ttypelinksinit() // uses maps, activeModules
\titabsinit()     // uses activeModules

\tmsigsave(_g_.m)
\tinitSigmask = _g_.m.sigmask

\tgoargs()
\tgoenvs()
\tparsedebugvars()
\tgcinit()

\tsched.lastpoll = uint64(nanotime())

\t// Initialize number of Ps
\t// Create and initialize as many p's as cores
\tprocs := ncpu
\tif n, ok := atoi32(gogetenv(\"GOMAXPROCS\")); ok && n > 0 {
\t\tprocs = n
\t}
\tif procs > _MaxGomaxprocs {
\t\tprocs = _MaxGomaxprocs
\t}

\t// Initialize all Ps; should return no runnable P at bootstrap
\tif procresize(procs) != nil {
\t\tthrow(\"unknown runnable goroutine during bootstrap\")
\t}

\t// ……………………
}
```

The comment at the top helpfully restates the Go bootstrap sequence:

1. call osinit: initialize CPU core count.\n
2. call schedinit: initialize the scheduler.\n
3. make & queue new G: create a new goroutine.\n
4. call runtime·mstart: start scheduling.\n
5. The new G calls runtime·main: run runtime.main on the new goroutine.\n

First it calls `getg()` to fetch the current `g`. `getg()` is declared in `src/runtime/stubs.go` and implemented by the compiler.

```golang
// getg returns the pointer to the current g.
// The compiler rewrites calls to this function into instructions
// that fetch the g directly (from TLS or from the dedicated register).
func getg() *g
```

As the comment says, `getg` returns the current goroutine pointer by reading TLS[0]. The compiler inserts instructions like:

```golang
get_tls(CX)
MOVQ g(CX), BX // BX holds the current g pointer
```

Next:

```golang
sched.maxmcount = 10000
```

It limits worker threads to 10000.

Then it calls a series of init functions (we skip details) and focuses on initializing m0:

```golang
// Initialize m
func mcommoninit(mp *m) {
\t// During init, _g_ = g0
\t_g_ := getg()

\t// g0 stack won't make sense for user (and is not necessary unwindable).
\tif _g_ != _g_.m.g0 {
\t\tcallers(1, mp.createstack[:])
\t}

\t// Init random
\tmp.fastrand = 0x49f6428a + uint32(mp.id) + uint32(cputicks())
\tif mp.fastrand == 0 {
\t\tmp.fastrand = 0x49f6428a
\t}

\tlock(&sched.lock)
\t// Set m id
\tmp.id = sched.mcount
\tsched.mcount++
\t// Check if thread count exceeds max (10000)
\tcheckmcount()
\t
\t// ……………… gsignal init omitted

\t// Add to allm so garbage collector doesn't free g->m
\t// when it is just in a register or thread-local storage.
\tmp.alllink = allm

\tatomicstorep(unsafe.Pointer(&allm), unsafe.Pointer(mp))
\tunlock(&sched.lock)

\t// ………………
}
```

Because `sched` is global, multiple threads can touch it; the code uses a lock around updates.

```golang
mp.id = sched.mcount
sched.mcount++
checkmcount()
```

m0 gets id 0, and later m's increment. `checkmcount()` enforces the 10000 limit.

```golang
mp.alllink = allm
atomicstorep(unsafe.Pointer(&allm), unsafe.Pointer(mp))
```

This links m into the global `allm` list. The result is a circular list: new m's link to the previous `allm`, and `allm` points to the new m.

![m.alllink forms a list](../assets/23.png)

After this, m0 init is done and it unlocks.

# Initialize allp

Skipping other init code, we see:

```golang
procs := ncpu
if n, ok := atoi32(gogetenv(\"GOMAXPROCS\")); ok && n > 0 {
\tprocs = n
}
if procs > _MaxGomaxprocs {
\tprocs = _MaxGomaxprocs
}
```

`procs` determines how many P's to create. `ncpu` already holds the core count, so it works without setting GOMAXPROCS. The max is capped at 1024.

Now the key function:

```golang
// src/runtime/proc.go

func procresize(nprocs int32) *p {
\told := gomaxprocs
\tif old < 0 || old > _MaxGomaxprocs || nprocs <= 0 || nprocs > _MaxGomaxprocs {
\t\tthrow(\"procresize: invalid arg\")
\t}
\t
\t// ……………………

\t// update statistics
\t// Update stats
\tnow := nanotime()
\tif sched.procresizetime != 0 {
\t\tsched.totaltime += int64(old) * (now - sched.procresizetime)
\t}
\tsched.procresizetime = now

\t// Initialize all Ps
\tfor i := int32(0); i < nprocs; i++ {
\t\tpp := allp[i]
\t\tif pp == nil {
\t\t\t// Allocate new object
\t\t\tpp = new(p)
\t\t\tpp.id = i
\t\t\t// Initial state is _Pgcstop
\t\t\tpp.status = _Pgcstop
\t\t\tpp.sudogcache = pp.sudogbuf[:0]
\t\t\tfor i := range pp.deferpool {
\t\t\t\tpp.deferpool[i] = pp.deferpoolbuf[i][:0]
\t\t\t}
\t\t\t// Store pp into allp
\t\t\tatomicstorep(unsafe.Pointer(&allp[i]), unsafe.Pointer(pp))
\t\t}

\t\t// ……………………

\t}

\t// Release extra Ps if procs decreased
\t// ……………………

\t// Get current g; during init _g_ = g0
\t_g_ := getg()
\tif _g_.m.p != 0 && _g_.m.p.ptr().id < nprocs {
\t\t// continue to use the current P
\t\t_g_.m.p.ptr().status = _Prunning
\t} else {
\t\t// init path

\t\t// ……………………

\t\t_g_.m.p = 0
\t\t_g_.m.mcache = nil
\t\t// Get p0
\t\tp := allp[0]
\t\tp.m = 0
\t\tp.status = _Pidle
\t\t// Bind p0 and m0
\t\tacquirep(p)
\t\tif trace.enabled {
\t\t\ttraceGoStart()
\t\t}
\t}
\tvar runnablePs *p
\t// Put all idle Ps into the idle list
\tfor i := nprocs - 1; i >= 0; i-- {
\t\tp := allp[i]
\t\t// allp[0] is bound to m0, so skip it
\t\tif _g_.m.p.ptr() == p {
\t\t\tcontinue
\t\t}

\t\t// Mark idle
\t\tp.status = _Pidle
\t\t// No Gs in local run queue
\t\tif runqempty(p) {
\t\t\t// Put into global idle list
\t\t\tpidleput(p)
\t\t} else {
\t\t\tp.m.set(mget())
\t\t\tp.link.set(runnablePs)
\t\t\trunnablePs = p
\t\t}
\t}
\tstealOrder.reset(uint32(nprocs))
\tvar int32p *int32 = &gomaxprocs // make compiler check that gomaxprocs is an int32
\tatomic.Store((*uint32)(unsafe.Pointer(int32p)), uint32(nprocs))
\t// Return list of Ps that have local work
\treturn runnablePs
}

```

This function runs both at init and when `procs` changes. We omit non-init code for clarity.\n
It allocates `nprocs` Ps on the heap and sets their status to `_Pgcstop`. `allp` then holds all Ps.\n
Then it calls `acquirep` to bind p0 and m0:\n
\n
```golang\n+func acquirep(_p_ *p) {\n+\t// Do the part that isn't allowed to have write barriers.\n+\tacquirep1(_p_)\n+\n+\t// have p; write barriers now allowed\n+\t_g_ := getg()\n+\t_g_.m.mcache = _p_.mcache\n+\n+\t// ……………………\n+}\n+```\n+\n+`acquirep1` does the actual binding:\n+\n+```golang\n+func acquirep1(_p_ *p) {\n+\t_g_ := getg()\n+\n+\t// ……………………\n+\n+\t_g_.m.p.set(_p_)\n+\t_p_.m.set(_g_.m)\n+\t_p_.status = _Prunning\n+}\n+```\n+\n+After this:\n+\n+```golang\n+g0.m.p = p0\n+p0.m = m0\n+```\n+\n+And p0 becomes `_Prunning`.\n+\n+Then a loop builds a list of non-idle Ps (those with local runnable Gs) and returns it to the caller to schedule.\n+\n+`runqempty` checks whether a P has runnable Gs in its local queue:\n+\n+```golang\n+// src/runtime/proc.go\n+\n+// Return true if _p_'s local run queue has no runnable G.\n+func runqempty(_p_ *p) bool {\n+\t// There are races here; not enough to check runqhead==runqtail and runnext==nil\n+\tfor {\n+\t\thead := atomic.Load(&_p_.runqhead)\n+\t\ttail := atomic.Load(&_p_.runqtail)\n+\t\trunnext := atomic.Loaduintptr((*uintptr)(unsafe.Pointer(&_p_.runnext)))\n+\t\tif tail == atomic.Load(&_p_.runqtail) {\n+\t\t\treturn head == tail && runnext == 0\n+\t\t}\n+\t}\n+}\n+```\n+\n+You cannot simply test `head==tail` and `runnext==nil` because of races: while comparing `head==tail`, a G might be in `runnext`, then moved into the runq (or stolen) before the next check. So `runqempty` loads `head`, `tail`, and `runnext` atomically and rechecks `tail` to ensure they are observed consistently.\n+\n+Sometimes `runnext` points to a G that was awakened by the current G; it has higher priority, so it is tracked separately.\n+\n+At the end, it initializes a random order for work stealing:\n+\n+```golang\n+stealOrder.reset(uint32(nprocs))\n+```\n+\n+Later, Ms use `stealOrder` to visit Ps in a pseudo-random order while stealing work.\n+\n+At this point `procresize` is done, and scheduler initialization is complete.\n+\n+Quoting the summary from ABO Zhang's article (concise and excellent):\n+\n+> 1. Use make([]*p, nprocs) to initialize global `allp`, i.e. `allp = make([]*p, nprocs)`.\n+\n+> 2. Create and initialize `nprocs` p objects and store them into `allp`.\n+\n+> 3. Bind m0 and allp[0], i.e. `m0.p = allp[0]`, `allp[0].m = m0`.\n+\n+> 4. Put all Ps except allp[0] into scheduler's global idle P list.\n+\n+Note: the last step puts all idle Ps into the scheduler's global idle list; for non-idle Ps (local queue has Gs), it returns a list to the caller.\n+\n+Finally we add allp and allm to the diagram:\n+\n+![g0-p0-m0](../assets/24.png)\n+\n+# References\n+\n+ABO Zhang: goroutine scheduler initialization\n+https://mp.weixin.qq.com/s/W9D4Sl-6jYfcpczzdPfByQ\n*** End Patch"}}
