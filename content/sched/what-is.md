---
weight: 702
title: "What Is the Go Scheduler"
slug: /what-is
---

# What is the scheduler
Go program execution has two layers: the Go program and the runtime. They interact via function calls for memory management, channel communication, goroutine creation, etc. System calls made by the user program are intercepted by the runtime to assist scheduling and GC.

A full view:

![runtime overall](../assets/5.png)

# Why do we need a scheduler
The Go scheduler is one of the most important parts of the runtime. The runtime maintains all goroutines and schedules them. Goroutines and threads are independent, but goroutines must run on threads.

Program efficiency depends on scheduler behavior.

# Scheduler internals
From the OS perspective, programs are multi-threaded. Scheduling goroutines onto threads is a runtime concept above the OS.

Three core structures implement goroutine scheduling: G, M, P.

`g` represents a goroutine. It contains stack-related fields, current state, and the current instruction address (PC).

`m` represents an OS thread. It includes fields such as the currently running goroutine.

`p` represents a virtual processor. It maintains a queue of runnable goroutines. An `m` must acquire a `p` to run a `g`.

There is also a global structure `sched` that oversees everything.

At startup, the runtime creates some Gs (GC G, scheduling G, user G), and creates an M to start running them. Over time, more Gs and Ms are created.

Early Go versions did not have P. M had to fetch runnable Gs from a global queue, requiring a global lock, which became a bottleneck under high concurrency. Dmitry Vyukov introduced P: each P maintains its own runnable G queue, avoiding the global lock.

Go scheduler goal:

> For scheduling goroutines onto kernel threads.

![Go scheduler goals](../assets/6.png)

Core ideas:

1. reuse threads
2. limit the number of simultaneously running (non-blocked) threads to N, where N is the CPU core count
3. thread-local runqueues, with work stealing; when a thread blocks, its runqueue can be handed to another thread

Why do we need P? Why not attach runqueues to M?

> You might wonder now, why have contexts at all? Can't we just put the runqueues on the threads and get rid of contexts? Not really. The reason we have contexts is so that we can hand them off to other threads if the running thread needs to block for some reason.

> An example of when we need to block, is when we call into a syscall. Since a thread cannot both be executing code and be blocked on a syscall, we need to hand off the context so it can keep scheduling.

Translation: when a thread blocks, its P and runqueue can be handed to another thread.

The Go scheduler starts a background thread sysmon, which detects goroutines running too long (over 10 ms) and moves them to the global runqueue. This global queue has lower priority as a penalty.

![Go scheduler limitations](../assets/7.png)

## Overview
When discussing the scheduler, people often mention the GPM model. Let's go through it.

Here is my Mac hardware info: 2 cores.

![mac hardware info](../assets/8.png)

With hyperthreading, 1 core appears as 2. So this program prints 4:

```golang
func main() {
	// NumCPU returns the number of logical CPUs available
	fmt.Println(runtime.NumCPU())
}
```

NumCPU returns logical cores, not physical, so the result is 4.

After a Go program starts, it creates one P per logical core; it also creates one M per P. These threads are scheduled by the OS scheduler.

So on my machine, the program starts with 4 system threads, each paired with a P.

At initialization, Go creates one G (initial goroutine). A G runs on an M; M is scheduled on CPU cores, and G is scheduled on M.

Beyond G, P, M there are two important queues: the global runnable queue (GRQ) and the local runnable queue (LRQ). LRQ stores runnable goroutines for a specific P. GRQ stores runnable goroutines not yet assigned to a specific P.

![GPM global review](../assets/9.png)

The Go scheduler is part of the runtime, embedded in the Go program. It runs in user space above the kernel. Unlike the OS scheduler (preemptive), the Go scheduler is cooperative.

> Being a cooperating scheduler means the scheduler needs well-defined user space events that happen at safe points in the code to make scheduling decisions.

In cooperative scheduling, users define yield points (e.g., Python's yield). But in Go, scheduling is done by the runtime, not users. So we still treat Go scheduling as preemptive from the user's perspective, because you cannot predict when it will run.

Like threads, goroutines have three simplified states:

| State | Meaning |
|---|---|
| Waiting | Waiting for something: network, disk, OS API, or sync primitives (atomic, mutex) |
| Runnable | Ready to run once it gets an M |
| Executing | Running on an M |

This global GPM diagram is common. Keep it in mind and revisit after reading the series:

![goroutine workflow](../assets/10.png)
