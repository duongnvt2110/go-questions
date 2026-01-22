---
weight: 401
title: "What Is CSP"
slug: /csp
---

> Do not communicate by sharing memory; instead, share memory by communicating.

This is Go's concurrency philosophy. It relies on the CSP model and is implemented with channels.

CSP is often considered the key reason Go is successful at concurrency. CSP stands for "Communicating Sequential Processes", a paper published by Tony Hoare in 1978 in ACM. The paper argued that programming languages should emphasize input/output primitives, especially for concurrent programming.

At the time, people were focused on modular programming and whether to use goto. Object-oriented ideas were rising, and few cared about concurrency.

In the paper, CSP is also a custom programming language. The author defined input and output statements for communication between processes. Processes are input-driven and produce output for other processes to consume. A process can be a process, thread, or even a code block. The input command is `!` (write to a process), and the output command is `?` (read from a process). Go's channel design borrows from this.

Hoare also proposed a `->` command: if the statement on the left returns false, the statement on the right does not execute.

With these input/output commands, Hoare showed that if a language treats inter-process communication as first-class, concurrent programming becomes simpler.

Go is the first language to adopt and popularize CSP ideas. Although memory synchronization ("memory access synchronization" in the original) is useful in some cases and Go provides the sync package for it, it is easy to make mistakes in large programs.

Go embeds CSP ideas into the core of the language, so concurrency becomes a unique advantage and easy to understand.

Most languages model concurrency with threads and memory synchronization. Go uses goroutines and channels instead. Goroutines are like threads, and channels are like mutexes (used for memory synchronization).

Goroutines free programmers to think about business logic, without worrying about thread libraries, overhead, or scheduling. Goroutines handle those for you.

Channels also compose naturally. You can feed channels from different subsystems into a single channel. Channels can work with select, cancel, and timeout. Mutexes do not provide these features.

Go's concurrency principle is excellent and simple: use channels as much as possible; treat goroutines as free resources.
