---
weight: 710
title: "How the schedule Loop Starts"
slug: /sched-loop-boot
---

In the previous section we created a new goroutine, set its sched sp/pc, and added it to p0's local run queue. Now it waits to be scheduled.

We are still in `runtime·rt0_go`. After `runtime·newproc(SB)`, two POPs remove the arguments. The last function call is:

```golang
// start this M
// main thread enters schedule loop to run the new goroutine
CALL	runtime·mstart(SB)
```

This is the core: the scheduler starts running.

`mstart` sets stackguard0/1 and calls `mstart1()`:

```golang
func mstart1() {
    // during startup _g_ = m0.g0
    _g_ := getg()

    if _g_ != _g_.m.g0 {
        throw("bad runtime·mstart")
    }

    // Record top of stack for use by mcall.
    // Once we call schedule we're never coming back,
    // so other calls can reuse this stack space.
    //
    // once schedule() is called, never returns
    // so the stack frame can be reused
    gosave(&_g_.m.g0.sched)
    _g_.m.g0.sched.pc = ^uintptr(0) // make sure it is never used
    asminit()
    minit()

    // ......

    // execute startup function; during init fn == nil
    if fn := _g_.m.mstartfn; fn != nil {
        fn()
    }

    if _g_.m.helpgc != 0 {
        _g_.m.helpgc = 0
        stopm()
    } else if _g_.m != &m0 {
        acquirep(_g_.m.nextp.ptr())
        _g_.m.nextp = 0
    }
    
    // enter schedule loop, never returns
    schedule()
}
```

`gosave` saves scheduling info to `g0.sched`:

```golang
// void gosave(Gobuf*)
// save state in Gobuf; setjmp
TEXT runtime·gosave(SB), NOSPLIT, $0-8
    // AX = gobuf
    MOVQ    buf+0(FP), AX       // gobuf
    // BX = caller's SP
    LEAQ    buf+0(FP), BX       // caller's SP
    // save caller's SP
    MOVQ    BX, gobuf_sp(AX)
    MOVQ    0(SP), BX       // caller's PC
    // save caller's PC
    MOVQ    BX, gobuf_pc(AX)
    MOVQ    $0, gobuf_ret(AX)
    MOVQ    BP, gobuf_bp(AX)
    // Assert ctxt is zero. See func save.
    MOVQ    gobuf_ctxt(AX), BX
    TESTQ   BX, BX
    JZ  2(PC)
    CALL    runtime·badctxt(SB)
    // get tls
    get_tls(CX)
    // BX = g
    MOVQ    g(CX), BX
    // save g
    MOVQ    BX, gobuf_g(AX)
    RET
```

This sets g0.sched.sp and g0.sched.pc. The former points to mstart1's stack frame; the latter points to the instruction after gosave returns.

![after gosave](../assets/0.png)

The diagram shows sched.pc not pointing directly to return, hence the dashed line.

Next, schedule() begins (never returns):

```golang
// one scheduling cycle: find runnable goroutine and run it
// never returns
func schedule() {
    // _g_ = g0 for each M; init is m0.g0
    _g_ := getg()

    // ......

top:
    // ......

    var gp *g
    var inheritTime bool

    // ......

    if gp == nil {
        // Check global queue occasionally for fairness.
        // Otherwise two goroutines can occupy local runqueue
        // by constantly respawning each other.
        // every 61 schedule calls, check global runq
        if _g_.m.p.ptr().schedtick%61 == 0 && sched.runqsize > 0 {
            lock(&sched.lock)
            // get at most 1 from global runq
            gp = globrunqget(_g_.m.p.ptr(), 1)
            unlock(&sched.lock)
        }
    }

    // get from P local queue
    if gp == nil {
        gp, inheritTime = runqget(_g_.m.p.ptr())
        if gp != nil && _g_.m.spinning {
            throw("schedule: spinning with local work")
        }
    }
    
    if gp == nil {
        // if local and global queues empty, try stealing
        // if still none, sleep until runnable appears
        gp, inheritTime = findrunnable() // blocks until work is available
    }

    // if this M was spinning, reset
    if _g_.m.spinning {
        resetspinning()
    }

    if gp.lockedm != nil {
        // hand off P to locked M, then wait for new P
        startlockedm(gp)
        goto top
    }

    // execute goroutine
    // currently running runtime on g0 stack
    // execute switches to gp's stack
    execute(gp, inheritTime)
}
```

The scheduler first tries the local queue, checks the global queue every 61 ticks for fairness (globrunqget), and if still none, tries to steal (findrunnable).

Once it finds a goroutine, it calls `execute(gp, inheritTime)` to switch to that goroutine. Scheduling counters update here:

```golang
// schedule gp on current M
// if inheritTime true, gp uses current time slice
// else start a new time slice
//
//go:yeswritebarrierrec
func execute(gp *g, inheritTime bool) {
    // g0
    _g_ := getg()

    // set gp to running
    casgstatus(gp, _Grunnable, _Grunning)
    gp.waitsince = 0
    gp.preempt = false
    gp.stackguard0 = gp.stack.lo + _StackGuard
    if !inheritTime {
        // increment scheduler tick
        _g_.m.p.ptr().schedtick++
    }

    // bind gp and m
    _g_.m.curg = gp
    gp.m = _g_.m

    // ......

    // gogo performs the real switch from g0 to gp
    // CPU ownership and stack switching
    // execution flow switch is essentially switching CPU registers and call stack
    // high-level languages cannot precisely control CPU registers
    // so assembly is required
    gogo(&gp.sched)
}
```

It sets gp to `_Grunning`, binds gp and m, and finally calls `gogo` to switch from g0 to gp. `gogo` is written in assembly because it switches execution flows.

From `gogo` (with `&gp.sched`):

```golang
TEXT runtime·gogo(SB), NOSPLIT, $16-8
    // 0(FP) is first arg: buf = &gp.sched
    MOVQ    buf+0(FP), BX       // gobuf

    // ......
    
    MOVQ    buf+0(FP), BX

nilctxt:
    // DX = gp.sched.g
    MOVQ    gobuf_g(BX), DX
    MOVQ    0(DX), CX       // make sure g != nil
    get_tls(CX)
    // store g into tls[0]
    // before this, tls held g0
    MOVQ    DX, g(CX)
    // set SP to sched.sp (stack switch)
    MOVQ    gobuf_sp(BX), SP
    // restore registers
    MOVQ    gobuf_ret(BX), AX
    MOVQ    gobuf_ctxt(BX), DX
    MOVQ    gobuf_bp(BX), BP
    // clear sched fields to help GC
    MOVQ    $0, gobuf_sp(BX)
    MOVQ    $0, gobuf_ret(BX)
    MOVQ    $0, gobuf_ctxt(BX)
    MOVQ    $0, gobuf_bp(BX)
    // load sched.pc into BX
    MOVQ    gobuf_pc(BX), BX
    // jump to BX (pc)
    JMP BX
```

The core is:

```golang
MOVQ    gobuf_g(BX), DX
get_tls(CX)
MOVQ    DX, g(CX)
```

The first line puts gp.sched.g into DX. `get_tls` gets TLS into CX, then stores gp into tls[0]. Next time `get_tls` is called, it returns gp rather than g0. This completes the switch from g0 stack to gp.

Then it restores registers from gp.sched, sets SP and PC, and jumps to the new PC. From earlier, this is `runtime.main`.

Thus the scheduler makes the historic switch from g0 to gp, and starts executing `runtime.main`.

Flow summary:

![from g0 to gp](../assets/1.png)

# References
[Ousen - scheduling loop] https://github.com/changkun/go-under-the-hood/blob/master/book/zh-cn/part2runtime/ch06sched/exec.md

[Go core programming tech - scheduler series] https://mp.weixin.qq.com/s/8eJm5hjwKXya85VnT4y8Cw

[Cao Da - Go plan9 asm] https://github.com/cch123/asmshare/blob/master/layout.md

[Go advanced programming] https://chai2010.cn/advanced-go-programming-book/ch3-asm/readme.html
