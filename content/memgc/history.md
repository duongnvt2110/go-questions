---
weight: 804
title: "History and evolution"
slug: /history
---

# History and evolution of GC

## 16. What GC improvements have Go versions introduced?

- Go 1: serial tri-color mark-sweep
- Go 1.3: parallel sweep; mark required STW; pauses were hundreds of ms
- Go 1.5: concurrent mark-sweep; pauses below 100ms
- Go 1.6: used bitmap to record reclaimed memory, greatly reduced GC memory usage; pauses under 10ms
- Go 1.7: pauses under 2ms
- Go 1.8: hybrid write barrier; pauses around 0.5ms
- Go 1.9: removed stack re-scan entirely
- Go 1.12: merged two Mark Termination phases, but introduced a severe GC bug (see question 20)
- Go 1.13: started improving memory return to OS; proposed a new scavenger
- Go 1.14: replaced short-lived scavenger; introduced a new page allocator; improved allocation throughput and scalability; introduced async preemption to solve long STW caused by tight loops

The evolution can be summarized visually:

![](assets/gc1.png)

In early Go, Mark-Sweep was not parallelized. When GC ran, all code had to STW. By Go 1.3, the sweep phase was parallelized, leaving only the mark phase in STW.

This is natural: inconsistency due to parallelism happens in the mark phase, and early GC had no mechanism to ensure consistency, so it had to STW in mark. Early scavengers used a dedicated thread to periodically return memory to the OS.

![](assets/gc2.png)

By Go 1.5, the team invested heavily in write barriers to preserve correctness, reducing STW significantly. By 1.8, the hybrid barrier eliminated stack re-scan, further reducing STW.

From this point, the scavenger was no longer a separate thread; it was merged into the system monitor thread and periodically returned memory to the OS. However, in extreme cases memory spikes could still lead to OOM because memory return lagged behind sudden allocation bursts.

![](assets/gc3.png)

By Go 1.13, periodic memory return was improved by converting scavenger into a schedulable goroutine running concurrently with user code. By Go 1.14, the return-to-OS latency was further reduced.

## 17. What other GC designs were considered and why were they not adopted?

### Concurrent stack rescan

As discussed earlier, when gray mutators are allowed, a rescan is needed for correctness. One performance idea was to rescan concurrently. This proposal [11] was not implemented because it was significantly more complex than adopting the hybrid barrier, and the hybrid barrier eliminated the need for rescan.

### ROC

ROC stands for Request-Oriented Collector [12], a rephrased generational GC. It proposes the **Request Hypothesis**: objects associated with a full request or a sleeping goroutine are more likely to die. While intuitive, the implementation requires ensuring goroutine-private pointers are not written into shared objects, so write barriers must always be enabled. This causes expensive barriers and cache misses, which is why ROC was not adopted.

### Traditional generational GC

After ROC underperformed, Go tried a traditional generational GC [13]. It also concluded that the generational hypothesis did not fit Go’s stack model: many young objects die on the stack before reaching the heap, so scanning stacks for generational GC brought little benefit. Thus it was not adopted.

## 18. Which languages provide GC and which do not? Pros and cons of GC vs No GC?

In principle, any language can implement GC. Languages that ship with GC include:

- Python
- JavaScript
- Java
- Objective‑C
- Swift

Languages that are not GC-oriented and rely on manual memory management (but can implement GC) include:

- C
- C++

Some languages use compiler-inserted cleanup at compile time:

- Rust

GC frees programmers from manual memory management and prevents many runtime errors that occur with manual memory handling:

1. Freeing memory that still has live pointers (dangling pointers).
2. Double-freeing the same memory block causing corruption.

GC also has downsides, which No-GC languages avoid:

1. No extra runtime overhead.
2. Precise manual memory control for maximum performance.

## 19. How does Go’s GC compare with Java and V8 JavaScript GC?

Both Java and JavaScript (V8) use generational GC. The core assumption is the **generational hypothesis**: objects are grouped by lifetime, and each collection focuses on part of the heap.

### V8 GC

V8 splits memory into young and old generations:

1. **Young generation**: collected by a minor GC using copying. The heap is split into From and To spaces; live objects are copied from From to To, then the roles swap.
2. **Old generation**: collected by the major GC, which is mark-sweep plus compaction (mark-compact).

### Java GC

Java’s GC (G1) divides the heap into young, old, and permanent generations. It has four collection cycles:

1. Young-only collection
2. Old-only collection
3. Mixed collection (young + old)
4. Full GC (entire heap)

G1 predicts pause times and tunes its strategy to meet user-configured goals (e.g. `-XX:MaxGCPauseMillis`). The cost increases across cycles; well-optimized programs can avoid full GC.

### Performance comparison

Comparing Go, Java, and V8 GC is not straightforward. GC design is a set of trade-offs and depends on the language’s design and allocation patterns.

Generally, all three require STW and are already at a level where pauses are almost imperceptible (Go GC author Austin claims STW < 100 microseconds [14]). As STW shrinks, CPU usage increases, which is why programmers should reduce allocations and avoid unnecessary GC pressure.

## 20. What problems remain in Go GC?

Even though STW is claimed to be ~100 microseconds, this is a trade-off. Some of the original STW cost shifts to points where user code stalls. The scheduler also affects GC behavior.

Current issues include:

### 1. Mark Assist stalls are too long

```go
package main

import (
	"fmt"
	"os"
	"runtime"
	"runtime/trace"
	"time"
)

const (
	windowSize = 200000
	msgCount   = 1000000
)

var (
	best    time.Duration = time.Second
	bestAt  time.Time
	worst   time.Duration
	worstAt time.Time

	start = time.Now()
)

func main() {
	f, _ := os.Create("trace.out")
	defer f.Close()
	trace.Start(f)
	defer trace.Stop()

	for i := 0; i < 5; i++ {
		measure()
		worst = 0
		best = time.Second
		runtime.GC()
	}
}

func measure() {
	var c channel
	for i := 0; i < msgCount; i++ {
		c.sendMsg(i)
	}
	fmt.Printf("Best send delay %v at %v, worst send delay: %v at %v. Wall clock: %v \n", best, bestAt.Sub(start), worst, worstAt.Sub(start), time.Since(start))
}

type channel [windowSize][]byte

func (c *channel) sendMsg(id int) {
	start := time.Now()

	// simulate send
	(*c)[id%windowSize] = newMsg(id)

	end := time.Now()
	elapsed := end.Sub(start)
	if elapsed > worst {
		worst = elapsed
		worstAt = end
	}
	if elapsed < best {
		best = elapsed
		bestAt = end
	}
}

func newMsg(n int) []byte {
	m := make([]byte, 1024)
	for i := range m {
		m[i] = byte(n)
	}
	return m
}
```

Running it produces results like:

```
$ go run main.go

Best send delay 330ns at 773.037956ms, worst send delay: 7.127915ms at 579.835487ms. Wall clock: 831.066632ms 
...
```

![](../assets/gc-mark-assist.png)

The worst delay reaches ~7.12ms around 578ms. `go tool trace` shows Mark Assist runs for ~7.127915ms, which explains the delay.

### 2. Sweep stalls are too long

Using the same example, observe the Sweep phase after Mark Assist. The impact on user code can be ~30ms. The call stack shows Sweep happens during allocation:

![](../assets/gc-mark-sweep.png)

### 3. GC cycles forced to rerun due to correctness bugs

This is hard to reproduce, but a known issue. The Go team reports it happens once in 1334 builds [15], i.e. probability ~0.0007496. If it happens, GC is rerun.

### 4. Too many goroutines increase GC CPU

You can reproduce with this benchmark:

```go
func BenchmarkGCLargeGs(b *testing.B) {
	wg := sync.WaitGroup{}

	for ng := 100; ng <= 1000000; ng *= 10 {
		b.Run(fmt.Sprintf("#g-%d", ng), func(b *testing.B) {
			// Create many goroutines that sleep, preventing reuse and creating new g's
			wg.Add(ng)
			for i := 0; i < ng; i++ {
				go func() {
					time.Sleep(100 * time.Millisecond)
					wg.Done()
				}()
			}
			wg.Wait()

			// Run a GC to normalize heap
			runtime.GC()

			// Time b.N GC runs
			b.ResetTimer()
			for i := 0; i < b.N; i++ {
				runtime.GC()
			}
		})

	}
}
```

Results:

```shell
$ go test -bench=BenchmarkGCLargeGs -run=^$ -count=5 -v . | tee 4.txt
$ benchstat 4.txt
name                     time/op
GCLargeGs/#g-100-12       192µs ± 5%
GCLargeGs/#g-1000-12      331µs ± 1%
GCLargeGs/#g-10000-12    1.22ms ± 1%
GCLargeGs/#g-100000-12   10.9ms ± 3%
GCLargeGs/#g-1000000-12  32.5ms ± 4%
```

This often occurs after traffic spikes: many goroutines are sleeping, so runtime keeps creating new ones. Old goroutines are not destroyed or reused, so GC must scan more stacks and takes longer. A goroutine pool can limit creation.
