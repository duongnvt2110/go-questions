---
weight: 801
title: "Understanding garbage collection"
slug: /principal
---

# Understanding GC

## 1. What is GC and what does it do?

`GC`, short for `Garbage Collection`, is an automatic memory management mechanism.

When the program no longer needs memory previously requested from the OS, GC actively reclaims it so other code can reuse it, or returns it to the OS. This automatic reclamation of memory resources is garbage collection. The component that performs it is the garbage collector.

GC is a perfect example of “Simplicity is Complicated.” On one hand, developers benefit from GC and no longer need to manually allocate and free memory; GC automatically releases leftover memory at runtime. On the other hand, GC is almost invisible to developers and only shows up when special optimization is needed, via APIs that control when GC runs and how much overhead it incurs.

Typically, GC execution is divided into two semi-independent components:

- **Mutator**: essentially user code. From the collector’s perspective, user code only mutates the object graph (the directed graph of object references).
- **Collector**: the GC code responsible for reclaiming memory.

## 2. What are root objects?

Root objects (root set) are the first objects examined by the collector during marking. They include:

1. Global variables: variables that exist for the lifetime of the program.
2. Execution stacks: each goroutine has its own stack, containing stack variables and pointers to heap blocks.
3. Registers: register values may be pointers that reference heap blocks allocated by the mutator.

## 3. What GC implementations are common? Which one does Go use?

All GC algorithms can be categorized as a mix of **tracing** and **reference counting**.

- **Tracing GC**
  - Starting from roots, it traverses the object graph to find all reachable objects, and reclaims the rest. Go, Java, and V8’s JS engine are tracing GCs.
- **Reference counting GC**
  - Each object keeps a reference count; when it reaches zero, the object is reclaimed. This has many drawbacks and is rarely used for high performance. Python and Objective‑C rely on reference counting.

Common GC approaches include:

- **Tracing**, with multiple variants:
  - Mark-sweep: mark live objects from roots, then sweep dead objects.
  - Mark-compact: compact live objects to reduce fragmentation.
  - Incremental: do marking/sweeping in small slices to reduce pauses.
  - Incremental compaction: incremental + compaction.
  - Generational: divide objects by age (young/old/permanent) and collect based on the generational hypothesis.
- **Reference counting**: reclaim when counts drop to zero.

For Go, the current GC is **non-generational**, **non-compacting**, and **concurrent** tri-color mark-sweep. Reasons include:

1. Compaction solves fragmentation and enables linear allocators, but Go’s allocator is based on tcmalloc and has little fragmentation. Linear allocators also do not scale well in multithreaded scenarios. Compaction brings little benefit in Go.
2. Generational GC relies on the generational hypothesis (young objects die quickly). Go’s compiler uses **escape analysis** to keep many short-lived objects on stacks (which are reclaimed when goroutines exit). Only long-lived objects end up on the heap, so generational GC provides less benefit. Moreover, Go’s GC is concurrent; pause time is not strongly tied to object age. The Go team focuses more on making GC concurrent with user code (using appropriate CPU) than on further reducing pause time alone.

## 4. What is the tri-color marking algorithm?

Understanding tri-color marking depends on two concepts: the **tri-color abstraction** and **wavefront advancement**. The tri-color abstraction is a logical model for tracing collectors; it lets us reason about correctness of mark-sweep. When we talk about tri-color marking, we typically mean mark-sweep GC.

From the collector’s view, objects are divided into three colors:

- **White objects (possibly dead)**: not yet visited. At the start all objects are white; at the end, unreachable objects are white.
- **Gray objects (wavefront)**: visited but not fully scanned; they may point to white objects.
- **Black objects (definitely live)**: visited and fully scanned; black objects do not point to white objects.

The invariant forms a **wavefront** that separates black and white objects. Gray objects are the wavefront. At GC start, everything is white. As marking proceeds, gray objects appear and the wavefront expands. When an object’s children are fully scanned, it becomes black. When the heap is fully traversed, only black and white remain: black are reachable (live), white are unreachable (dead).

![Tri-color marking overview](../assets/gc-blueprint.png)

## 5. What is STW?

`STW` can mean `Stop the World` or `Start the World`. Usually it refers to the time interval between Stop and Start — a period when the world is paused. STW is sometimes unavoidable in GC to ensure correctness and prevent unbounded memory growth.

During STW, user code is paused or slowed. The longer the STW, the larger the latency impact. Early Go GC implementations had STW pauses of hundreds of milliseconds, which was disastrous for latency-sensitive apps. Consider:

```go
package main

import (
	"runtime"
	"time"
)

func main() {
	go func() {
		for {
		}
	}()

	time.Sleep(time.Millisecond)
	runtime.GC()
	println("OK")
}
```

Before Go 1.14, this program would never print `OK`. The culprit is STW: GC needs to stop all user goroutines, but the goroutine running `for {}` could never be interrupted, so GC could not enter STW.

Today STW is optimized to sub-millisecond, but the core issue is still the same: if a goroutine cannot be stopped, GC cannot enter STW. Since Go 1.14, goroutines can be asynchronously preempted, so STW entry is not blocked forever by a single goroutine.

## 6. How to observe Go GC?

We use this program and then show four observation methods:

```go
package main

func allocate() {
	_ = make([]byte, 1<<20)
}

func main() {
	for n := 1; n < 100000; n++ {
		allocate()
	}
}
```

### Method 1: `GODEBUG=gctrace=1`

Run:

```
$ go build -o main
$ GODEBUG=gctrace=1 ./main

... (output)
```

You will see two types of lines:

```
gc 1 @0.000s 2%: 0.009+0.23+0.004 ms clock, 0.11+0.083/0.019/0.14+0.049 ms cpu, 4->6->2 MB, 5 MB goal, 12 P
...
```

And:

```
scvg: 8 KB released
scvg: inuse: 3, idle: 60, sys: 63, released: 57, consumed: 6 (MB)
...
```

For GC cycles triggered by user allocation:

```
gc 2 @0.001s 2%: 0.018+1.1+0.029 ms clock, 0.22+0.047/0.074/0.048+0.34 ms cpu, 4->7->3 MB, 5 MB goal, 12 P
```

Field meanings:

| Field | Meaning |
| :---- | :------ |
| gc 2 | The second GC cycle |
| 0.001 | 0.001 seconds since program start |
| 2% | CPU utilization in this GC cycle |
| 0.018 | STW time at mark start (wall clock) |
| 1.1 | Concurrent mark time (wall clock) |
| 0.029 | STW time at mark termination (wall clock) |
| 0.22 | STW time at mark start (cpu time) |
| 0.047 | Mark assist time (cpu time) |
| 0.074 | Concurrent mark time (cpu time) |
| 0.048 | GC idle time during mark (cpu time) |
| 0.34 | STW time at mark termination (cpu time) |
| 4 | Heap size at mark start (MB) |
| 7 | Heap size at mark end (MB) |
| 3 | Live object size at mark end (MB) |
| 5 | Predicted heap size at mark end (MB) |
| 12 | Number of P |

> wall clock is real elapsed time; cpu time is CPU time used by this process.
>
> - wall clock < cpu time: good multi-core utilization
> - wall clock ≈ cpu time: little parallelism
> - wall clock > cpu time: weak multi-core advantage

For memory reclaimed back to the OS:

```
scvg: 8 KB released
scvg: inuse: 3, idle: 60, sys: 63, released: 57, consumed: 6 (MB)
```

Meanings:

| Field | Meaning |
| :------------ | :----------------------------------------------------------- |
| 8 KB released | Returned 8 KB to the OS |
| 3 | Total in-use memory by user code (MB) |
| 60 | Idle and pending-to-return memory (MB) |
| 63 | Memory reserved from OS (MB) |
| 57 | Memory returned to OS (or not yet committed) (MB) |
| 6 | Memory committed from OS (MB) |

### Method 2: `go tool trace`

`go tool trace` visualizes collected trace data. Use the trace API:

```go
package main

func main() {
	f, _ := os.Create("trace.out")
	defer f.Close()
	trace.Start(f)
	defer trace.Stop()
	(...)
}
```

Then launch the UI:

```
$ go tool trace trace.out
2019/12/30 15:50:33 Parsing trace...
2019/12/30 15:50:38 Splitting trace...
2019/12/30 15:50:45 Opening browser. Trace viewer is listening on http://127.0.0.1:51839
```

![trace](../assets/gc-trace.png)

Select the first link for the timeline:

![](assets/gc-trace2.png)

Help menu (top-right question mark):

- `w`/`s` to zoom
- `a`/`d` to pan
- Hold `Shift` to select multiple events

### Method 3: `debug.ReadGCStats`

You can monitor GC stats in code, e.g. once per second:

```go
func printGCStats() {
	t := time.NewTicker(time.Second)
	s := debug.GCStats{}
	for {
		select {
		case <-t.C:
			debug.ReadGCStats(&s)
			fmt.Printf("gc %d last@%v, PauseTotal %v\n", s.NumGC, s.LastGC, s.PauseTotal)
		}
	}
}
func main() {
	go printGCStats()
	(...)
}
```

Output:

```go
$ go run main.go

gc 4954 last@2019-12-30 15:19:37.505575 +0100 CET, PauseTotal 29.901171ms
...
```

### Method 4: `runtime.ReadMemStats`

You can also monitor runtime memory stats directly:

```go
func printMemStats() {
	t := time.NewTicker(time.Second)
	s := runtime.MemStats{}

	for {
		select {
		case <-t.C:
			runtime.ReadMemStats(&s)
			fmt.Printf("gc %d last@%v, next_heap_size@%vMB\n", s.NumGC, time.Unix(int64(time.Duration(s.LastGC).Seconds()), 0), s.NextGC/(1<<20))
		}
	}
}
func main() {
	go printMemStats()
	(...)
}
```

Output:

```go
$ go run main.go

gc 4887 last@2019-12-30 15:44:56 +0100 CET, next_heap_size@4MB
...
```

The last two methods provide many metrics; see `debug.GCStats` [2] and `runtime.MemStats` [3] for details.

## 7. With GC, why can memory leaks still happen?

In GC languages, a “memory leak” usually means memory that should be freed quickly remains attached to long-lived objects or has its lifetime unexpectedly extended, so it is not reclaimed when expected.

In Go, besides long-lived objects, goroutines can also leak.

### Form 1: Memory that should be freed remains referenced by roots

If a global object accidentally holds onto a variable and you forget to release it, that memory is never freed. For example:

```go
var cache = map[interface{}]interface{}{}

func keepalloc() {
	for i := 0; i < 10000; i++ {
		m := make([]byte, 1<<10)
		cache[i] = m
	}
}
```

### Form 2: Goroutine leak

Goroutines are lightweight logical threads that must maintain execution context, which consumes memory. In Go, goroutine stacks are not freed while the goroutine exists. If a program keeps creating goroutines and never ends them (or reuses their memory), it causes leaks:

```go
func keepalloc2() {
	for i := 0; i < 100000; i++ {
		go func() {
			select {}
		}()
	}
}
```

### Verification

Call both functions like:

```go
func main() {
	keepalloc()
	keepalloc2()
	// ...
}
```

Run:

```go
$ go run main.go
```

You will see `trace.out`. Use `go tool trace trace.out`:

![](../assets/gc-trace3.png)

The heap keeps growing and no memory is reclaimed, indicating a leak.

Note: goroutine leaks can be caused by channel leaks. Channels connect goroutines; if a goroutine sends on an unbuffered channel with no receiver, it blocks forever and the goroutine (and stack) cannot be reclaimed:

```go
func keepalloc3() {
	ch := make(chan int)
	go func() {
		ch <- 1 // no receiver, goroutine blocks forever
	}()
}
```

## 8. What is hard about concurrent mark-sweep?

If user code does not mutate the object graph concurrently, GC can finish normally. The core problem in concurrent GC is that user code updates the graph during collection, so the mutator and collector can disagree about the graph’s structure. A fixed wavefront is no longer appropriate.

Consider this write example:

| Step | Collector | Mutator | Note |
|------|----------|---------|------|
| 1 | shade(A, gray) | | Collector: color root child A gray |
| 2 | shade(C, black) | | Collector: after all children gray, color C black |
| 3 | | C.ref3 = C.ref2.ref1 | Mutator: change C's child pointer |
| 4 | | A.ref1 = nil | Mutator: remove A's child pointer |
| 5 | shade(A.ref1, gray) | | Collector: A.ref1 is nil, nothing happens |
| 6 | shade(A, black) | | Collector: A is black and not re-scanned; B never marked and is wrongly collected |

Summarizing:

- Initial state: black object C points to gray A, A points to white B.
- `C.ref3 = C.ref2.ref1`: mutator makes black C point to white B.
- `A.ref1 = nil`: mutator removes A's reference to B.
- Final state: B is never marked black (collector does not rescan black objects), so it is incorrectly reclaimed.

Thus the root issue is ensuring correctness when marking and sweeping concurrently.

## 9. What are write barriers and hybrid write barriers? How are they implemented?

To understand write barriers you must understand tricolor invariants and mutator colors. A concurrent GC must ensure: **no live objects are lost, and no dead objects are reclaimed incorrectly**.

Two conditions together break correctness:

- **Condition 1**: mutator makes a black object point to a white object.
- **Condition 2**: mutator breaks the only unvisited path from a gray object to a white object.

Avoiding either condition preserves correctness:

- If condition 1 is avoided, all white objects are reachable from gray objects.
- If condition 2 is avoided, even if a black object points to white, there still exists an unvisited path from gray to white.

We can weaken the wavefront invariant accordingly:

- **Strong tricolor invariant**: both conditions are avoided.
- **Weak tricolor invariant**: condition 1 may be violated; condition 2 is preserved.

If condition 2 is also violated, correctness fails unless extra operations are added.

To ensure correct concurrent pointer updates, the mutator must use write barriers. Go’s write barriers are mutator write barriers: they are synchronization mechanisms that “notify” the collector during pointer writes to preserve the weak tricolor invariant.

Two classic barriers:

### Dijkstra insertion barrier

Gray mutator; avoids condition 1:

```go
// Dijkstra insertion barrier (gray mutator)
shade(ptr)
*slot = ptr
```

It shades `ptr` before assignment so a black object cannot point to a white object.

Pros: concurrent marking can start immediately.

Cons:

1. Conservative: some garbage may survive to the next cycle.
2. Every pointer write adds overhead. To avoid excessive overhead, Go does not insert barriers for all stack writes; instead, it shades the stack when stack writes occur, creating gray mutators and requiring re-scan at mark termination.

### Yuasa deletion barrier

Black mutator; avoids condition 2:

```go
// Yuasa deletion barrier (black mutator)
shade(*slot)
*slot = ptr
```

It shades the old pointer value to preserve a gray-to-white path.

Pros: no re-scan at mark termination; white objects can be reclaimed precisely.

Cons: it intercepts writes and can move the wavefront backward, causing redundant scanning.

### Hybrid write barrier

In Go 1.8, to simplify the GC process and reduce mark termination re-scan, Go combined Dijkstra and Yuasa into a hybrid barrier. The original idea: **shade the overwritten object and, if the stack is not fully scanned, also shade the new pointer**.

The final implementation did not fully implement the original proposal, so current pseudocode is:

```go
// Hybrid write barrier
shade(*slot)
if !stackScanDone {
	shade(ptr)
}
*slot = ptr
```

If both sides are shaded unconditionally, it combines both advantages but doubles the coloring cost and increases compiler-inserted code, thus increasing binary size. To optimize write barrier performance, Go 1.10 introduced **batch write barriers**: pointers to be shaded are buffered and shaded in batches.
