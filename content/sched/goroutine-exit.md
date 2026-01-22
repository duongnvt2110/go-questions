---
weight: 711
title: "How goroutines exit"
slug: /goroutine-exit
---

In the previous article we saw the scheduler put the main goroutine on stage, pave the road for it, and start executing `runtime.main`. In this article we explore the full lifecycle from execution to exit for the main goroutine and for ordinary goroutines.

```golang
// The main goroutine.
func main() {
    // g = main goroutine, no longer g0
    g := getg()

    // ……………………

    if sys.PtrSize == 8 {
        maxstacksize = 1000000000
    } else {
        maxstacksize = 250000000
    }

    // Allow newproc to start new Ms.
    mainStarted = true

    systemstack(func() {
        // Create the monitoring thread. It is independent of the scheduler
        // and can run without being bound to a P.
        newm(sysmon, nil)
    })

    lockOSThread()

    if g.m != &m0 {
        throw("runtime.main not on m0")
    }

    // Call runtime package init functions (implemented by the compiler).
    runtime_init() // must be before defer
    if nanotime() == 0 {
        throw("nanotime returning zero")
    }

    // Defer unlock so that runtime.Goexit during init does the unlock too.
    needUnlock := true
    defer func() {
        if needUnlock {
            unlockOSThread()
        }
    }()

    // Record when the world started. Must be after runtime_init
    // because nanotime on some platforms depends on startNano.
    runtimeInitTime = nanotime()

    // Enable the garbage collector.
    gcenable()

    main_init_done = make(chan bool)
    
    // ……………………

    // Initialize the main package, recursively initializing imported packages.
    fn := main_init
    fn()
    close(main_init_done)

    needUnlock = false
    unlockOSThread()

    // ……………………
    
    // Call main.main.
    fn = main_main
    fn()
    if raceenabled {
        racefini()
    }

    // ……………………

    // Enter a system call to exit the process. The main goroutine does not return;
    // it exits via a system call.
    exit(0)
    // Protective code: if exit unexpectedly returns, crash the process.
    for {
        var x *int32
        *x = 0
    }
}
```

The execution flow of `main` is shown below:

![runtime.main startup flow](../assets/2.png)

From the diagram we can see that once the main goroutine finishes, it directly calls `exit(0)`, which terminates the whole process. That is quite blunt.

But the main goroutine represents the user's `main` function. Once it finishes, the user's task is done, so exiting is fine. Even if other goroutines have not finished, the process still exits.

```golang
package main

import "fmt"

func main() {
	 go func() {fmt.Println("hello qcrao.com")}()
}
```

In this example, when the main goroutine exits, the function launched with `go` does not get a chance to run, so the print does not happen. Therefore, the main goroutine does not wait for other goroutines to finish before it exits. Knowing this sometimes explains behavior like the example above.

You might ask: when we created a new goroutine, didn't we do a bit of "sleight of hand" and set it up to jump to `runtime.goexit` on return? Why not use it here?

Recall the two assembly lines that jump to the `main` function in the previous article:

```asm
// Move sched.pc into BX
MOVQ	gobuf_pc(BX), BX
// JMP puts the address in BX into the CPU IP register, so execution continues there
JMP	BX
```

This uses a jump rather than a `CALL`, and `runtime.main` indeed has no `RET`. So after the main goroutine finishes, it calls `exit(0)` and terminates the whole process.

So does the earlier "sleight of hand" still matter? Yes. It applies to non-main goroutines.

The reference material "ABO Zhang: Non-main goroutine exit" uses a debugger to verify the exit of non-main goroutines. If you are interested, you can follow it yourself.

Now let's explore the exit flow of a non-main goroutine (we will call it `gp` below).

After `gp` finishes, the `RET` instruction pops the `goexit` function address (actually `funcPC(goexit)+1`), and the CPU jumps to the second instruction of `goexit`:

```golang
// src/runtime/asm_amd64.s

// The top-most function running on a goroutine
// returns to goexit+PCQuantum.
TEXT runtime·goexit(SB),NOSPLIT,$0-0
	BYTE	$0x90	// NOP
	CALL	runtime·goexit1(SB)	// does not return
	// traceback from goexit1 must hit code range of goexit
	BYTE	$0x90	// NOP
```

This directly calls `runtime·goexit1`:

```golang
// src/runtime/proc.go
// Finishes execution of the current goroutine.
func goexit1() {
    // …………………… 
	mcall(goexit0)
}
```

Which calls `mcall`:

```golang
// Switch to the g0 stack and run fn(g).
// Fn must not return.
TEXT runtime·mcall(SB), NOSPLIT, $0-8
    // Move the argument into DI. It is a pointer to a funcval.
    // In this case fn.fn is the address of goexit0.
    MOVQ    fn+0(FP), DI
    
    get_tls(CX)
    // AX = g
    MOVQ    g(CX), AX   // save state in g->sched
    // Put the mcall return address into BX
    MOVQ    0(SP), BX   // caller's PC
    // g.sched.pc = BX, save g's PC
    MOVQ    BX, (g_sched+gobuf_pc)(AX)
    LEAQ    fn+0(FP), BX    // caller's SP
    // Save g's SP
    MOVQ    BX, (g_sched+gobuf_sp)(AX)
    MOVQ    AX, (g_sched+gobuf_g)(AX)
    MOVQ    BP, (g_sched+gobuf_bp)(AX)

    // switch to m->g0 & its stack, call fn
    MOVQ    g(CX), BX
    MOVQ    g_m(BX), BX
    // SI = g0
    MOVQ    m_g0(BX), SI
    CMPQ    SI, AX  // if g == m->g0 call badmcall
    JNE 3(PC)
    MOVQ    $runtime·badmcall(SB), AX
    JMP AX
    // Set g0 in thread-local storage
    MOVQ    SI, g(CX)   // g = m->g0
    // Switch from g's stack to g0's stack
    MOVQ    (g_sched+gobuf_sp)(SI), SP  // sp = m->g0->sched.sp
    // AX = g, push argument
    PUSHQ   AX
    MOVQ    DI, DX
    // DI is a pointer to a funcval. Its first field is the goexit0 address.
    // Load the first field into DI.
    MOVQ    0(DI), DI
    // Call goexit0(g)
    CALL    DI
    POPQ    AX
    MOVQ    $runtime·badmcall2(SB), AX
    JMP AX
    RET
```

The function parameter type is:

```golang
type funcval struct {
	fn uintptr
	// variable-size, fn-specific data here
}
```

The `fn` field is the address of `goexit0`.

L5 stores the function argument into DI; here `fn.fn` is the address of `goexit0`.

L7 stores TLS into CX; L9 stores the goroutine currently running on the thread (a non-main goroutine, `gp`) into AX; L11 stores the caller's stack top (the return address after `mcall` completes) into BX.

L13 saves the return address into `gp`'s `g.sched.pc`; L14 saves `gp`'s stack top (SP) into BX; L16 saves SP into `gp`'s `g.sched.sp`; L17 saves `g` into `gp`'s `g.sched.g`; L18 saves BP into `gp`'s `g.sched.bp`. This block saves `gp`'s scheduling state.

L21 saves the current `g` into BX; L22 loads `g.m` into BX; L23 loads `g.m.g0` into SI. `g.m.g0` is the g0 of the current worker thread.

Now SI = g0 and AX = gp. L25 checks whether gp is g0. If gp == g0, that's an error and it calls `runtime·badmcall`. Normally, the PC advances by 3, skipping the next two instructions and reaching L30.

L30 sets g0 in thread-local storage; L32 loads g0.SP into the CPU SP register, which means we switch from the gp stack to the g0 stack.

L34 pushes gp as an argument to build the call to `goexit0`. L35 moves DI into DX; DI is a pointer to a funcval, whose first field is the address of `goexit0`. L36 loads that first field into DI.

L40 calls `goexit0`. This runs on the g0 stack, and its argument is gp.

At this point `goexit0` runs, and it never returns. So if the `CALL` were to return, `runtime.badmcall2` would be invoked to handle the unexpected case.

Now let's continue with `goexit0`:

```golang
// goexit continuation on g0.
// Runs on g0.
func goexit0(gp *g) {
	// g0
	_g_ := getg()

	casgstatus(gp, _Grunning, _Gdead)
	if isSystemGoroutine(gp) {
		atomic.Xadd(&sched.ngsys, -1)
	}

	// Clear some fields on gp
	gp.m = nil
	gp.lockedm = nil
	_g_.m.lockedg = nil
	gp.paniconfault = false
	gp._defer = nil // should be true already but just in case.
	gp._panic = nil // non-nil for Goexit during panic. points at stack-allocated data.
	gp.writebuf = nil
	gp.waitreason = ""
	gp.param = nil
	gp.labels = nil
	gp.timer = nil

	// Note that gp's stack scan is now "valid" because it has no
	// stack.
	gp.gcscanvalid = true
	// Break the relationship between g and m
	dropg()

	if _g_.m.locked&^_LockExternal != 0 {
		print("invalid m->locked = ", _g_.m.locked, "\n")
		throw("internal lockOSThread error")
	}
	_g_.m.locked = 0
	// Put g into the free queue for reuse
	gfput(_g_.m.p.ptr(), gp)
	schedule()
}
```

It mainly completes the final cleanup work:

> 1. Change g's state from `_Grunning` to `_Gdead`.
>
> 2. Clear some fields on g.
>
> 3. Call `dropg` to break the relationship between g and m, i.e. set `g->m = nil` and `m->currg = nil`.
>
> 4. Put g into the p's `freeg` queue for reuse, so a future goroutine can be created without allocating new memory. `freeg` is a goroutine object pool.
>
> 5. Call `schedule` again to start the next scheduling round.

At this point gp has completed its mission and enters the goroutine cache pool, waiting to be reused when a new task arrives.

Meanwhile the worker thread calls `schedule` again for the next round of scheduling. The whole process forms a loop.

To summarize, the exit paths for the main goroutine and for ordinary goroutines are:

For the main goroutine, after it finishes all user-defined `main` code, it calls `exit(0)` and terminates the entire process.

For ordinary goroutines, the exit path is longer. It jumps to the second instruction of the pre-set `goexit` function, calls `runtime.goexit1`, then calls `mcall(goexit0)`. `mcall` switches to the g0 stack and runs `goexit0`, which clears some goroutine fields, puts it into the goroutine cache pool, and then enters the `schedule` loop. Only then has the goroutine completed its mission.

# References

ABO Zhang: Non-main goroutine exit and the scheduling loop
https://mp.weixin.qq.com/s/XttP9q7-PO7VXhskaBzGqA
