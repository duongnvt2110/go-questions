---
weight: 703
title: "When Goroutine Scheduling Happens"
slug: /when
---

In four situations, goroutines may be scheduled. It does not always happen, but the scheduler has an opportunity to schedule.

| Case | Description |
|---|---|
| using `go` | `go` creates a new goroutine; the scheduler may schedule |
| GC | GC goroutines must run on an M, so scheduling occurs. The scheduler may also run goroutines that don't touch the heap. GC only reclaims heap memory, not stack |
| system call | a goroutine doing a syscall blocks its M, so it is scheduled out and another goroutine is scheduled in |
| synchronization | atomic, mutex, channel operations can block, so the goroutine is scheduled out; when conditions are met (e.g., unlocked), it is scheduled back |
