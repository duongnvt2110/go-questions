---
weight: 715
title: "A scheduler-related trap"
slug: /sched-trap
---

> Note: This trap was resolved in Go 1.14 by implementing signal-based forced preemption.

Because Go uses cooperative scheduling, it does not behave like OS threads where the CPU interrupts a task after its time slice ends and forces it off the CPU. For goroutines that run too long, the Go scheduler has a background thread that monitors them. Once it finds a goroutine has been running for more than 10 ms, it sets a "preemption" flag for that goroutine and the scheduler handles it later. However, the flag can only be set at function prologues, so there is no chance to set it if there are no function calls.

> Golang implements a co-operative partially preemptive scheduler.

So in some extreme cases you can fall into a trap. The following example comes from the reference material "scheduler trap".

```golang
func main() {
    var x int
    threads := runtime.GOMAXPROCS(0)
    for i := 0; i < threads; i++ {
        go func() {
            for { x++ }
        }()
    }
    time.Sleep(time.Second)
    fmt.Println("x =", x)
}
```

The result: it never breaks out of the infinite loops, so the final print statement never executes.

Why? The example starts as many goroutines as there are CPU cores, and each goroutine runs an infinite loop.

After creating those goroutines, the main function calls `time.Sleep(time.Second)`. The Go scheduler sees this and seizes the scheduling opportunity, so the main goroutine gets parked. The previously created `threads` goroutines each take one slot, filling all Ms and Ps.

Inside those goroutines there are no calls to things like `channel` operations or `time.Sleep` that would trigger the scheduler. Now we're stuck: the infinite loops run forever.

One fix is to reduce `threads` by 1:

```golang
func main() {
    var x int
    threads := runtime.GOMAXPROCS(0) - 1
    for i := 0; i < threads; i++ {
        go func() {
            for { x++ }
        }()
    }
    time.Sleep(time.Second)
    fmt.Println("x =", x)
}
```

Result:

```shell
x = 0
```

This is easy to understand: after sleeping for one second, the main goroutine is woken up, scheduled onto an M, prints a line, and exits. When the main goroutine exits, all other goroutines must exit too.

As for why the printed `x` is 0, the earlier article "Cao Da Talks About Memory Reordering" explains it. We won't dig further here.

Another solution is to add a `time.Sleep` inside the loop:

```golang
go func() {
    time.Sleep(time.Second)
    for { x++ }
}()
```

This also gives the main goroutine a chance to be scheduled.
