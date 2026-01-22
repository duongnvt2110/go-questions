---
weight: 701
title: "Differences Between Goroutines and Threads"
slug: /goroutine-vs-thread
---

When discussing goroutines, a key question is: how are they different from threads?

The reference "How Goroutines Work" suggests three angles: memory usage, creation/destruction, and switching.

- Memory usage

A goroutine starts with a 2 KB stack. If it needs more, it grows automatically. A thread typically uses a 1 MB stack and also requires a guard page to isolate stacks.

For a Go HTTP server, it is easy to create a goroutine per request. For a thread-based server (e.g., Java), one thread per request is too expensive and quickly leads to OOM (OutOfMemoryError).

- Creation and destruction

Creating and destroying threads is expensive because it involves the OS kernel. Thread pools are used to mitigate this. Goroutines are managed by the Go runtime, so creation/destruction is cheap and user-level.

- Switching

Thread switching requires saving many registers:

> 16 general purpose registers, PC (Program Counter), SP (Stack Pointer), segment registers, 16 XMM registers, FP coprocessor state, 16 AVX registers, all MSRs etc.

Goroutine switching only saves three registers: PC, SP, and BP.

Thread switching costs about 1000-1500 ns. At ~12-18 instructions per ns, that is 12,000-18,000 instructions lost.

Goroutine switching is around 200 ns, about 2,400-3,600 instructions.

Therefore, goroutine switching is much cheaper than thread switching.
