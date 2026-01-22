---
weight: 714
title: "What the sysmon background thread does"
slug: /sysmon
---

In `runtime.main()`, before `runtime_init()` runs, the runtime starts a sysmon monitoring thread to run background tasks:

```golang
systemstack(func() {
	// Create the monitoring thread. It is independent of the scheduler
	// and can run without being bound to a P.
	newm(sysmon, nil)
})
```

`sysmon` does not depend on P. It creates a worker thread via `newm`:

```golang
func newm(fn func(), _p_ *p) {
	// Create the m object
	mp := allocm(_p_, fn)
	// Save m
	mp.nextp.set(_p_)
	mp.sigmask = initSigmask
	
	// ……………………
	
	execLock.rlock() // Prevent process clone.
	// Create the OS thread
	newosproc(mp, unsafe.Pointer(mp.g0.stack.hi))
	execLock.runlock()
}
```

It first calls `allocm` to create an m on the heap, then `newosproc` to start a worker thread:

```golang
// src/runtime/os_linux.go
//go:nowritebarrier
func newosproc(mp *m, stk unsafe.Pointer) {
	// ……………………

	ret := clone(cloneFlags, stk, unsafe.Pointer(mp), unsafe.Pointer(mp.g0), unsafe.Pointer(funcPC(mstart)))

	// ……………………
}
```

The core is `clone`, which creates an OS thread. The new thread starts at `mstart`. `clone` is implemented in assembly:

```golang
// int32 clone(int32 flags, void *stk, M *mp, G *gp, void (*fn)(void));
TEXT runtime·clone(SB),NOSPLIT,$0
    // Prepare syscall arguments
    MOVL	flags+0(FP), DI
    MOVQ	stk+8(FP), SI
    MOVQ	$0, DX
	MOVQ	$0, R10

	// Copy mp, gp, fn into registers so the child can see them
	MOVQ	mp+16(FP), R8
	MOVQ	gp+24(FP), R9
	MOVQ	fn+32(FP), R12

    // Syscall clone
	MOVL	$56, AX
	SYSCALL

	// In parent, return.
	CMPQ	AX, $0
	JEQ	3(PC)
	// Parent thread returns
	MOVL	AX, ret+40(FP)
	RET

	// In child, on new stack.
	// In the child thread, set SP to the new stack top
	MOVQ	SI, SP

	// If g or m are nil, skip Go-related setup.
	CMPQ	R8, $0    // m
    JEQ	nog
    CMPQ	R9, $0    // g
	JEQ	nog

	// Initialize m->procid to Linux tid
	// Get thread ID (tid) via gettid syscall
	MOVL	$186, AX	// gettid
	SYSCALL
	// Set m.procid = tid
	MOVQ	AX, m_procid(R8)

	// Set FS to point at m->tls.
	// New thread has no TLS yet; set TLS to bind m with the thread.
	LEAQ	m_tls(R8), DI
	CALL	runtime·settls(SB)

	// In child, set up new stack
	get_tls(CX)
	MOVQ	R8, g_m(R9) // g.m = m
	MOVQ	R9, g(CX) // tls.g = &m.g0
	CALL	runtime·stackcheck(SB)

nog:
	// Call fn
	// Call mstart. It never returns.
	CALL	R12

	// It shouldn't return. If it does, exit that thread.
	MOVL	$111, DI
    MOVL	$60, AX
	SYSCALL
	JMP	-3(PC)	// keep exiting
```

First it prepares arguments for `clone`, passed in registers. The first argument is the thread-creation flags, the second is the new thread's stack; both are passed from `newosproc`.

Then it saves `m`, `g0`, and `fn` into registers to use after the child thread is created. These values are on the parent stack; without saving to registers the child cannot access them.

> These parameters are saved in the parent registers. The kernel clones the parent's registers when creating the child thread, so the child can read them immediately.

Then it calls `clone`, which creates the child thread. Now there are two execution branches, so two returns, similar to `fork`. The return value determines whether we are in the parent or the child.

The parent returns. The child does more setup, such as TLS and `m.procid`.

Finally it calls `mstart`, which calls `mstart1`. Inside `mstart1`:

```golang
// Execute the start function. During initialization, fn == nil
if fn := _g_.m.mstartfn; fn != nil {
	fn()
}
```

Earlier during initialization, `fn` is nil and is skipped. Here, `fn` is the `sysmon` function set in `runtime.main`, so it runs `sysmon`, which is an infinite loop and never returns.

Therefore it never reaches `schedule` in `mstart1`, and does not enter the scheduler loop. This is an M that does not need a P; it runs in the background doing monitoring work.

Next let's see what `sysmon` actually does.

> `sysmon` runs an infinite loop: it sleeps 20us each iteration at first, then (after 1 ms) the sleep doubles until each iteration sleeps 10ms.

> `sysmon` performs netpoll (fd events), retake (preemption), forcegc (time-based forced GC), and heap scavenging (release extra free-list items to reduce memory usage).

For scheduling we care about `retake`:

```golang
func retake(now int64) uint32 {
	n := 0
	// Traverse all Ps
	for i := int32(0); i < gomaxprocs; i++ {
		_p_ := allp[i]
		if _p_ == nil {
			continue
		}
		// sysmon record of syscall and run times for this P
		pd := &_p_.sysmontick
		// P status
		s := _p_.status
		if s == _Psyscall {
			// P is in syscall; check if it should be retaken
			// Retake P from syscall if it's there for more than 1 sysmon tick (at least 20us).
			// _p_.syscalltick counts syscalls, incremented after a syscall completes
			t := int64(_p_.syscalltick)
			if int64(pd.syscalltick) != t {
				// New syscall since last observation, record tick and time
				pd.syscalltick = uint32(t)
				pd.syscallwhen = now
				continue
			}
	
			// Retake if any of these are true:
			// 1) P's run queue has waiting goroutines
			// 2) There is no idle P
			// 3) P has been in syscall for > 10ms
			if runqempty(_p_) && atomic.Load(&sched.nmspinning)+atomic.Load(&sched.npidle) > 0 && pd.syscallwhen+10*1000*1000 > now {
				continue
			}
			
			incidlelocked(-1)
			if atomic.Cas(&_p_.status, s, _Pidle) {
				// ……………………
				n++
				_p_.syscalltick++
				// Find a new M to take over P
				handoffp(_p_)
			}
			incidlelocked(1)
		} else if s == _Prunning {
			// P is running; check whether it has run too long
			// Preempt G if it's running for too long.
			// schedtick increments per schedule
			t := int64(_p_.schedtick)
			if int64(pd.schedtick) != t {
				pd.schedtick = uint32(t)
				pd.schedwhen = now
				continue
			}
			// pd.schedtick == t means no scheduling in (pd.schedwhen ~ now)
			// Same goroutine has been running; check if > 10ms
			if pd.schedwhen+forcePreemptNS > now {
				continue
			}
			// Running > 10ms, request preemption
			preemptone(_p_)
		}
	}
	return uint32(n)
}
```

From the code, `retake` mainly preempts Ps in `_Psyscall` or `_Prunning`.

# Retaking a P in syscall

When P is in `_Psyscall`, the goroutine bound to it is in a syscall. To retake P, it must satisfy several conditions:

1. P's local run queue has goroutines waiting. The goroutine bound to P is in syscall and cannot run others, so we need to take over P.

2. There is no idle P. Both `sched.nmspinning` and `sched.npidle` are 0, meaning there are no idle Ps or spinning Ms; everyone is busy, so we retake this P to help.

3. The P has been in syscall for more than 10ms since sysmon last observed it. This means the syscall is taking too long, so retaking it keeps `retake`'s return value non-zero and keeps sysmon's 20us tick, improving monitoring responsiveness.

Note that the code uses three AND conditions: all must be true for it to continue (i.e., skip preemption). Therefore, to preempt, it only needs one condition to be false. That yields the three cases above.

After deciding to retake, it atomically changes the P state to `_Pidle` and then calls `handoffp`.

```golang
func handoffp(_p_ *p) {
	// If P has local work or there is global work, bind an M
	if !runqempty(_p_) || sched.runqsize != 0 {
		startm(_p_, false)
		return
	}

	// ……………………

	// All other Ps are running goroutines; system is busy, start an M
	if atomic.Load(&sched.nmspinning)+atomic.Load(&sched.npidle) == 0 && atomic.Cas(&sched.nmspinning, 0, 1) { // TODO: fast atomic
		// P has no local work, start a spinning M to find work
		startm(_p_, true)
		return
	}
	lock(&sched.lock)

	// ……………………

	// Global queue has work
	if sched.runqsize != 0 {
		unlock(&sched.lock)
		startm(_p_, false)
		return
	}

	// ……………………

	// No work to do, put P into global idle queue
	pidleput(_p_)
	unlock(&sched.lock)
}
```

`handoffp` checks the situation and calls `startm` to bind a worker thread to the P so work can continue.

If P's local run queue or the global queue has work, it calls `startm(_p_, false)` to bind an M and keep working.

If all other Ps are running goroutines, the system is busy; start an M in spinning mode so that it can quickly find work.

If there is truly no work, put P into the global idle queue.

Next, `startm`:

```golang
// runtime/proc.go
// 
// Call an M to bind to P. If no M exists, create one.
// If P is nil, try to get an idle P. If found, do nothing else.
func startm(_p_ *p, spinning bool) {
	lock(&sched.lock)
	if _p_ == nil {
		// If no P specified, try to get one from the idle list
		_p_ = pidleget()
		if _p_ == nil {
			unlock(&sched.lock)
			if spinning {
				// Restore spinning count if no P found
				if int32(atomic.Xadd(&sched.nmspinning, -1)) < 0 {
					throw("startm: negative nmspinning")
				}
			}
			// No idle P, return
			return
		}
	}

	// Get a sleeping worker thread from the idle-m list
	mp := mget()
	unlock(&sched.lock)
	if mp == nil {
		// No M found
		var fn func()
		if spinning {
			// The caller incremented nmspinning, so set m.spinning in the new M.
			fn = mspinning
		}
		// Create a new worker thread
		newm(fn, _p_)
		return
	}
	if mp.spinning {
		throw("startm: m is spinning")
	}
	if mp.nextp != 0 {
		throw("startm: m has p")
	}
	if spinning && !runqempty(_p_) {
		throw("startm: p has runnable gs")
	}
	// The caller incremented nmspinning, so set m.spinning in the new M.
	mp.spinning = spinning
	// Set the P that M will bind next
	mp.nextp.set(_p_)
	// Wake up M
	notewakeup(&mp.park)
}
```

First handle the case where P is nil: try to fetch one from the global idle-P list. If none is found, return. If `spinning == true`, also restore the global spinning count (`sched.nmspinning`).

After finding P, it tries to get an M from the idle-M list. If none, it calls `newm` to create one. If `spinning == true`, it sets `mstartfn` via `mspinning`:

```golang
func mspinning() {
	// startm's caller incremented nmspinning. Set the new M's spinning.
	getg().m.spinning = true
}
```

After the new M starts, `mstart1` executes `mstartfn` before entering the schedule loop, so the new M becomes spinning.

In the normal case (both P and M found):

```golang
mp.spinning = spinning
// Set the P that M will bind next
mp.nextp.set(_p_)
// Wake up M
notewakeup(&mp.park)
```

Set `nextp`, call `notewakeup` to wake M. Earlier, when an M failed to find work in `findrunnable`, it called `notesleep(&_g_.m.park)` to sleep. Now there is work; we wake it:

```golang
// src/runtime/lock_futex.go
func notewakeup(n *note) {
	// Set n.key = 1. The woken thread checks this value to determine
	// whether it was woken by another thread or spuriously.
	old := atomic.Xchg(key32(&n.key), 1)
	if old != 0 {
		print("notewakeup - double wakeup (", old, ")\n")
		throw("notewakeup - double wakeup")
	}
	futexwakeup(key32(&n.key), 1)
}
```

> `notewakeup` first uses `atomic.Xchg` to set `note.key` to 1, so the woken thread can distinguish a real wakeup from a spurious one.

> If the value is 1, it was woken correctly and can continue; if 0, it was spuriously woken and should sleep again.

It calls `futexwakeup`, which is the counterpart of `futexsleep`:

```golang
func futexwakeup(addr *uint32, cnt uint32) {
	// Call futex to wake the worker thread
	ret := futex(unsafe.Pointer(addr), _FUTEX_WAKE, cnt, nil, nil, 0)
	if ret >= 0 {
		return
	}
	
    // ……………………
    
}
```

`futex` is implemented in assembly and was analyzed earlier. It prepares arguments and performs a syscall to wake the thread.

> After waking, the current worker thread returns from the kernel into `futex` and continues, returning through the call chain.

> The woken worker thread is scheduled by the kernel when appropriate.

# Preempting long-running P

Go's scheduler uses cooperative preemption: it does not forcibly preempt at arbitrary points. For a long-running P (or rather, a long-running goroutine bound to a P), sysmon detects it and sets flags so the goroutine yields CPU for others.

Now we analyze the `_Prunning` case. When sysmon scans each P, it records the scheduler tick count and time in:

```golang
type sysmontick struct {
	schedtick   uint32
	schedwhen   int64
	syscalltick uint32
	syscallwhen int64
}
```

The first two fields record scheduler ticks and time; the latter two record syscall count and time.

On the next scan, it compares the sysmon-recorded tick/time with the P's current values. If they match, the same goroutine has been running the whole time. Then it checks whether it has run too long.

If the run time exceeds 10ms, it calls `preemptone(_p_)` to request preemption:

```golang
func preemptone(_p_ *p) bool {
	mp := _p_.m.ptr()
	if mp == nil || mp == getg().m {
		return false
	}
	// Goroutine to preempt
	gp := mp.curg
	if gp == nil || gp == mp.g0 {
		return false
	}

	// Set preempt flag
	gp.preempt = true

	// Each function call compares SP with g.stackguard0 to check for stack overflow.
	// stackPreempt is a huge value, larger than any stack
	// stackPreempt = 0xfffffade
	gp.stackguard0 = stackPreempt
	return true
}
```

It mainly sets `stackguard0` to a huge value. The check happens in the function prologue in assembly.

A simple example:

```golang
package main

import "fmt"

func main() {
	fmt.Println("hello qcrao.com!")
}
```

Run:

```shell
go tool compile -S main.go
```

Assembly:

```asm
"".main STEXT size=120 args=0x0 locals=0x48
	0x0000 00000 (test26.go:5)	TEXT	"".main(SB), $72-0
    0x0000 00000 (test26.go:5)	MOVQ	(TLS), CX
    0x0009 00009 (test26.go:5)	CMPQ	SP, 16(CX)
    0x000d 00013 (test26.go:5)	JLS	113
    0x000f 00015 (test26.go:5)	SUBQ	$72, SP
	0x0013 00019 (test26.go:5)	MOVQ	BP, 64(SP)
	0x0018 00024 (test26.go:5)	LEAQ	64(SP), BP
    0x001d 00029 (test26.go:5)	FUNCDATA	$0, gclocals·69c1753bd5f81501d95132d08af04464(SB)
    0x001d 00029 (test26.go:5)	FUNCDATA	$1, gclocals·e226d4ae4a7cad8835311c6a4683c14f(SB)
	0x001d 00029 (test26.go:6)	MOVQ	$0, ""..autotmp_0+48(SP)
    0x0026 00038 (test26.go:6)	MOVQ	$0, ""..autotmp_0+56(SP)
	0x002f 00047 (test26.go:6)	LEAQ	type.string(SB), AX
	0x0036 00054 (test26.go:6)	MOVQ	AX, ""..autotmp_0+48(SP)
	0x003b 00059 (test26.go:6)	LEAQ	"".statictmp_0(SB), AX
	0x0042 00066 (test26.go:6)	MOVQ	AX, ""..autotmp_0+56(SP)
	0x0047 00071 (test26.go:6)	LEAQ	""..autotmp_0+48(SP), AX
	0x004c 00076 (test26.go:6)	MOVQ	AX, (SP)
	0x0050 00080 (test26.go:6)	MOVQ	$1, 8(SP)
    0x0059 00089 (test26.go:6)	MOVQ	$1, 16(SP)
	0x0062 00098 (test26.go:6)	PCDATA	$0, $1
	0x0062 00098 (test26.go:6)	CALL	fmt.Println(SB)
	0x0067 00103 (test26.go:7)	MOVQ	64(SP), BP
	0x006c 00108 (test26.go:7)	ADDQ	$72, SP
    0x0070 00112 (test26.go:7)	RET
    0x0071 00113 (test26.go:7)	NOP
    0x0071 00113 (test26.go:5)	PCDATA	$0, $-1
	0x0071 00113 (test26.go:5)	CALL	runtime.morestack_noctxt(SB)
	0x0076 00118 (test26.go:5)	JMP	0
```

When you first see this, you may skip the first few lines because they are hard to read. Now they make sense. If you don't understand something now, it's okay; revisiting it later often makes it clear.

```asm
0x0000 00000 (test26.go:5)	MOVQ	(TLS), CX
```

Moves TLS into CX. `(TLS)` points to the current g, which is the main goroutine.

```asm
0x0009 00009 (test26.go:5)	CMPQ	SP, 16(CX)
```

Compares SP (the current goroutine's stack pointer) with 16(CX). Looking at `g`:

```golang
type g struct {
	// Stack used by goroutine
	stack       stack   // offset known to runtime/cgo
	// Stack guard for growth/shrink checks
	stackguard0 uintptr // offset known to liblink
	// ……………………
}
```

The first field is `stack`:

```golang
type stack struct {
	lo uintptr
	hi uintptr
}
```

This is 16 bytes total. `16(CX)` refers to the 16th byte of the `g` object, skipping the first field, i.e. the `g.stackguard0` field.

If SP is less than `g.stackguard0` (which it will be, since we set it to a huge value), it jumps to line 113.

```asm
0x0071 00113 (test26.go:7)	NOP
0x0071 00113 (test26.go:5)	PCDATA	$0, $-1
0x0071 00113 (test26.go:5)	CALL	runtime.morestack_noctxt(SB)
0x0076 00118 (test26.go:5)	JMP	0
```

This calls `runtime.morestack_noctxt`:

```asm
// src/runtime/asm_amd64.s
TEXT runtime·morestack_noctxt(SB),NOSPLIT,$0
	MOVL	$0, DX
	JMP	runtime·morestack(SB)
```

Which jumps directly to `morestack`:

```asm
TEXT runtime·morestack(SB),NOSPLIT,$0-0
    // Cannot grow scheduler stack (m->g0).
    get_tls(CX)
    // BX = g (g is the main goroutine)
    MOVQ	g(CX), BX
    // BX = g.m
    MOVQ	g_m(BX), BX
    // SI = g.m.g0
    MOVQ	m_g0(BX), SI
    CMPQ	g(CX), SI
    JNE	3(PC)
    CALL	runtime·badmorestackg0(SB)
    INT	$3

	// ……………………

	// Set g->sched to context in f.
	// Save function return address into AX
	MOVQ	0(SP), AX // f's PC
	// Save return address into g.sched.pc
	MOVQ	AX, (g_sched+gobuf_pc)(SI)
	// g.sched.g = g
	MOVQ	SI, (g_sched+gobuf_g)(SI)
	// Address of rsp before morestack_noctxt
	LEAQ	8(SP), AX // f's SP
	// Save main's stack top into g.sched.sp
	MOVQ	AX, (g_sched+gobuf_sp)(SI)
	// Save BP into g.sched.bp
	MOVQ	BP, (g_sched+gobuf_bp)(SI)
	// newstack will fill gobuf.ctxt.

	// Call newstack on m->g0's stack.
	// BX = g.m.g0
	MOVQ	m_g0(BX), BX
	// Save g0 to TLS
	MOVQ	BX, g(CX)
	// Restore g0.SP into SP to switch stacks. Before this instruction,
    // the CPU uses the current g's stack; after it, it uses g0's stack.
	MOVQ	(g_sched+gobuf_sp)(BX), SP
	// Prepare argument
	PUSHQ	DX	// ctxt argument
	// Does not return
	CALL	runtime·newstack(SB)
	MOVQ	$0, 0x1003	// crash if newstack returns
	POPQ	DX	// keep balance check happy
	RET
```

This saves the current goroutine's scheduling state into `g.sched` so it can be restored later.

Finally it saves g0 to TLS, switches to the g0 stack, and calls `newstack`:

```golang
func newstack(ctxt unsafe.Pointer) {
	// thisg = g0
	thisg := getg()
	
	// ……………………

	// gp = main goroutine
	gp := thisg.m.curg
	// Write ctxt to gp.sched. We do this here instead of in
	// morestack so it has the necessary write barrier.
	gp.sched.ctxt = ctxt

	// ……………………

	morebuf := thisg.m.morebuf
	thisg.m.morebuf.pc = 0
	thisg.m.morebuf.lr = 0
	thisg.m.morebuf.sp = 0
	thisg.m.morebuf.g = 0

	// Check if g.stackguard0 is set to the preempt flag
	preempt := atomic.Loaduintptr(&gp.stackguard0) == stackPreempt

	if preempt {
		if thisg.m.locks != 0 || thisg.m.mallocing != 0 || thisg.m.preemptoff != "" || thisg.m.p.ptr().status != _Prunning {
			// Restore stackguard0 to normal, meaning we handled the preempt request
			gp.stackguard0 = gp.stack.lo + _StackGuard
			// Do not preempt; continue running current g
			gogo(&gp.sched) // never return
		}
	}

	// ……………………

	if preempt {
		if gp == thisg.m.g0 {
			throw("runtime: preempt g0")
		}
		if thisg.m.p == 0 && thisg.m.locks == 0 {
			throw("runtime: g is running but p is not")
		}
		// Synchronize with scang.
		casgstatus(gp, _Grunning, _Gwaiting)

		// ……………………

		// Act like goroutine called runtime.Gosched.
		// Switch to running for scheduling
		casgstatus(gp, _Gwaiting, _Grunning)
		// Call gopreempt_m to switch gp out
		gopreempt_m(gp) // never return
	}

	// ……………………
}
```

We skipped parts that are still hard to read. Focus on preemption: when `preempt` is true, it first checks conditions; if it can't preempt (for example, P is not `_Prunning`), it restores `stackguard0` and calls `gogo(&gp.sched)` to continue the current goroutine.

Later, if `preempt` is still true, it calls `gopreempt_m(gp)` to switch gp out.

```golang
func gopreempt_m(gp *g) {
	if trace.enabled {
		traceGoPreempt()
	}
	goschedImpl(gp)
}
```

Which calls `goschedImpl`:

```golang
func goschedImpl(gp *g) {
	status := readgstatus(gp)
	if status&^_Gscan != _Grunning {
		dumpgstatus(gp)
		throw("bad g status")
	}
	// Update gp status
	casgstatus(gp, _Grunning, _Grunnable)
	// Break m-g relationship
	dropg()
	lock(&sched.lock)
	// Put gp into global run queue
	globrunqput(gp)
	unlock(&sched.lock)

	// Enter a new scheduling loop
	schedule()
}
```

It sets gp to `_Grunnable`, puts it into the global run queue, and waits for an M to pick it later. After all, it has been running too long, so others need a chance.

Finally it calls `schedule()` to enter a new scheduling loop, which selects a goroutine to run and never returns.

That answers what the sysmon thread does for scheduling. Summary:

1. Retake P that is stuck in syscalls so other Ms can run goroutines.
2. Preempt long-running goroutines to give others a chance to run.
