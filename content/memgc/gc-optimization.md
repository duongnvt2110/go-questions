---
weight: 803
title: "GC optimization"
slug: /gc-optimization
---

# GC optimization

## 13. What metrics does GC care about?

Go’s GC is designed to trigger proportionally, do most work concurrently with the mutator, be non-generational, non-moving, and proactively return memory to the OS. The key performance metrics that affect the mutator are:

- **CPU utilization**: how much GC slows the program, often expressed as GC CPU time over total CPU time.
- **GC pause time**: how long GC pauses the world. In Go this includes STW and Mark Assist.
- **GC pause frequency**: how often pauses occur (STW and Mark Assist).
- **GC scalability**: how GC performs as heap size grows (not all programs care).

## 14. How to tune Go GC?

Go’s GC is designed to be very simple. Compared with Java GC’s many parameters, Go exposes only one main tuning knob: `GOGC`. In practice, GC tuning means reducing allocation pressure (code-level optimization) and minimizing GC CPU usage (adjusting `GOGC`).

GC tuning is scenario-specific. Only latency-sensitive programs or programs where GC is a true bottleneck need tuning. In most real-world cases this is rare. There is still room for improvement and some GC issues remain open.

In general, you can address:

1. **Latency-sensitive**: long GC pauses or delays caused by GC.
2. **Resource-sensitive**: heavy allocations increase GC work and reduce mutator CPU utilization.

The core ideas of GC tuning are: reduce allocation rate, allocate less, and reuse memory. In other words: **control, reduce, reuse**.

We illustrate with three examples.

### Example 1: Rationalize allocation rate and improve mutator CPU utilization

Here `concat` builds variable-length strings. For speed, it creates 800 goroutines in nested loops. Another goroutine repeatedly triggers GC and prints average GC time:

```go
package main

import (
	"fmt"
	"runtime"
	"runtime/debug"
	"time"
)

func concat() string {
	var str string
	for i := 0; i < 8000; i++ {
		str += "hello world"
	}
	return str
}

func main() {
	debug.SetGCPercent(100)
	t0 := time.Now()
	go func() {
		for {
			runtime.GC()
			fmt.Printf("avg gc cost: %d ms\n", time.Since(t0).Nanoseconds()/1e6)
			t0 = time.Now()
		}
	}()

	for i := 0; i < 20; i++ {
		for j := 0; j < 40; j++ {
			go func() { _ = concat() }()
		}
	}
	select {}
}
```

Output:

```
avg gc cost: 2 ms
```

Average GC time is ~2ms. Looking at trace, only one GC ran and Sweep STW took >1ms. Mutator CPU utilization is below 40%.

The main problem is too many goroutines. If we slow down creation and create them in batches:

```go
for i := 0; i < 20; i++ {
	for j := 0; j < 40; j++ {
		go func() { _ = concat() }()
	}
	time.Sleep(time.Millisecond)
}
```

Now:

```
avg gc cost: 0.3 ms
```

Average GC time drops to 0.3ms; mutator CPU usage increases to ~60%. There is still room to optimize: instead of waiting for all goroutines to finish, you can use a goroutine pool and start a new goroutine when one completes.

### Example 2: Reduce and reuse memory

We use a simple web server to demonstrate reuse. Every `/example2` request allocates memory and does work.

```go
package main

import (
	"log"
	"net/http"
	"runtime"
	"time"
)

func example2Handler(w http.ResponseWriter, r *http.Request) {
	buf := newBuf(1024)
	// simulate work
	for i := 0; i < 1000; i++ {
		buf[i%len(buf)]++
	}
	w.Write(buf)
}

func newBuf(size int) []byte {
	return make([]byte, size)
}

func main() {
	http.HandleFunc("/example2", example2Handler)
	// pprof server on 6060
	go func() { log.Fatal(http.ListenAndServe("localhost:6060", nil)) }()
	log.Fatal(http.ListenAndServe("localhost:8080", nil))
}
```

For performance analysis, we run a pprof server on port 6060.

Start the server:

```
$ go run main.go
```

Use trace to examine GC under load:

```
$ curl "http://localhost:6060/debug/pprof/trace?seconds=20" > trace.out
$ go tool trace trace.out
```

Then stress with `ab`:

```
$ ab -n 500 -c 100 http://localhost:8080/example2
```

The trace shows GC is repeatedly triggered; allocations are heavy. `go tool pprof` shows `newBuf` is the hot allocator.

Now use `sync.Pool` to reuse buffers:

```go
var bufPool = sync.Pool{
	New: func() interface{} { return make([]byte, 1024) },
}

func example2Handler(w http.ResponseWriter, r *http.Request) {
	buf := bufPool.Get().([]byte)
	defer bufPool.Put(buf)
	// simulate work
	for i := 0; i < 1000; i++ {
		buf[i%len(buf)]++
	}
	w.Write(buf)
}
```

`ab` output:

```
Requests per second: 1171.32
```

Throughput nearly doubles (from ~506 to ~1171). Trace shows GC is no longer frequently triggered and CPU utilization improves.

`sync.Pool` is a classic memory reuse example. Another common trick is to preallocate a buffer for concatenation rather than using `+`, which reallocates and copies as strings grow.

### Example 3: Adjust GOGC

Because pacing controls GC triggers, if you are under heavy request load, you can increase `GOGC` to delay GC and reduce frequency, improving CPU utilization.

Set `GOGC=1000` and run the unoptimized example from above (without pooling):

```
$ GOGC=1000 go run main.go
$ ab -n 500 -c 100 http://localhost:8080/example2
```

The results improve somewhat (`Requests per second` from 506.63 to 541.61), and GC frequency drops.

In practice, this can help in emergencies: increase `GOGC` and add memory to survive peak traffic. But it does not solve root causes. If `GOGC` is too large, GC will be too delayed and cleanup will take longer; for real-time programs this can be disastrous. The better approach is to find allocation hotspots and optimize code.

### Summary

From the three examples:

1. Control allocation rate and goroutine count to improve mutator CPU utilization.
2. Reduce and reuse memory (`sync.Pool`, preallocation) to cut allocations.
3. Increase `GOGC` when necessary to reduce GC frequency.

These cover the core ideas of GC tuning. Always remember: **premature optimization is the root of all evil**.

## 15. What GC-related APIs exist in Go?

Go exposes only a few GC-related APIs:

- `runtime.GC`: manually trigger GC.
- `runtime.ReadMemStats`: read memory stats (includes GC stats).
- `debug.FreeOSMemory`: return memory to OS.
- `debug.ReadGCStats`: read GC stats.
- `debug.SetGCPercent`: set GOGC pacing.
- `debug.SetMaxHeap` (not yet released [10]): set a hard heap limit.
