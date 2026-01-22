---
weight: 712
title: "How the schedule loop runs"
slug: /schedule-loop
---

In the previous section we finished the exit paths for the main goroutine and ordinary goroutines. When the main goroutine exits, it calls `exit(0)` to terminate the process. When an ordinary goroutine exits, it goes through several calls and eventually switches back to the g0 stack and runs `schedule`.

From the earlier articles we know that an ordinary goroutine (gp) is selected in `schedule` and then gets a chance to run. Now after gp finishes, it enters `schedule` again, forming a loop. This loop is long, so it is worth reorganizing.

![Scheduling loop](../assets/3.png)

As shown, `rt0_go` is responsible for all initialization during Go program startup. Before calling `mstart`, many initialization steps run, and the stack has already switched to g0. The different color blocks indicate different stacks.

Next it calls `gogo` to switch from the g0 stack to a user goroutine stack, including the main goroutine and ordinary goroutines.

Then it executes the main function or a user-defined goroutine task.

After that, the main goroutine directly calls `exit(0)` and exits. Ordinary goroutines call `goexit -> goexit1 -> mcall` to perform cleanup, then switch to the g0 stack, run `goexit0`, put the goroutine into the cache pool, and finally call `schedule` to start a new round of scheduling.

```
schedule() -> execute() -> gogo() -> goroutine task -> goexit() -> goexit1() -> mcall() -> goexit0() -> schedule()
```

> You can see that a scheduling round starts at `schedule` and, after a series of steps, calls `schedule` again. The path from one `schedule` call to the next is a scheduling loop.
>
> This refers to the scheduling loop of a single worker thread. A Go program has multiple worker threads, and each runs its own scheduling loop.
>
> From the code analysis earlier, every function call in the loop above never returns. Although `goroutine task -> goexit() -> goexit1() -> mcall()` runs on the g2 stack, the remaining functions run on the g0 stack.
>
> This raises a question: in a complex program the scheduler may loop countless times. That is, there can be countless function calls that never return. Each call consumes stack space. Wouldn't g0's stack eventually overflow? It doesn't, and the key is that every time `mcall` switches to g0 it switches to the fixed location pointed to by `g0.sched.sp`. Since the functions from `schedule` onward never return, it is safe to reuse the same stack memory from the previous scheduling round.

Let me explain further: the stack grows when calling a function and shrinks when the function returns; this is the movement of the SP pointer. These functions never return, so the caller never needs their return values. It is similar to tail recursion.

Because g0 never changes, its saved SP can be reused. Each scheduling loop overwrites the previous loop's stack data. Perfect.

# References

ABO Zhang: Non-main goroutine exit and the scheduling loop
https://mp.weixin.qq.com/s/XttP9q7-PO7VXhskaBzGqA
