---
weight: 802
title: "GC implementation details"
slug: /impl
---

# GC implementation details

## 10. What is the GC process in Go?

In current Go, GC can be divided into five phases (separated by STW boundaries):

| Phase | Description | Mutator state |
| :---: | :--- | :---: |
| SweepTermination | Sweep termination; prepare for concurrent mark, enable write barrier | STW |
| Mark | Mark phase; concurrent with mutator, write barrier enabled | Concurrent |
| MarkTermination | Mark termination; finish marking in this cycle, disable write barrier | STW |
| GCoff | Sweep phase; return memory to heap, write barrier disabled | Concurrent |
| GCoff | Scavenge phase; return excess memory to OS, write barrier disabled | Concurrent |

The functions that trigger each phase are shown here:

![gc-process](../assets/gc-process.png)

## 11. When does GC trigger?

Go has two kinds of GC triggers:

1. **Explicit trigger**: call `runtime.GC`, which blocks until the current GC completes.

2. **Implicit triggers**, two ways:

   - **System monitor**: if no GC has occurred for more than two minutes, force a GC.

   - **Pacing algorithm**: controls the memory growth ratio.

The pacing algorithm is controlled by `GOGC` or `debug.SetGCPercent` (they set the same variable, the heap growth ratio `ρ`). The algorithm is framed as optimization: if `H_m` is the heap size at the end of the last GC (heap marked), and the estimated heap trigger size is `H_T`, the target heap size at end of GC is `H_g` (heap goal), and the actual heap size at end of GC is `H_a` (heap actual), then it tries to minimize:

`min |H_g - H_a| = min |(1+ρ) H_m - H_a|`.

![gc-pacing](../assets/gc-pacing.png)

The pacing algorithm also considers CPU utilization. We should not let GC take too much CPU; ideally GC CPU utilization should not exceed 25% when user code is busy. So we also minimize the utilization gap: if `u_g` is goal utilization and `u_a` is actual utilization, then `min |u_g - u_a|`.

> We omit the detailed mathematical model. See the design docs: Go 1.5 concurrent garbage collector pacing [5] and Separate soft and hard heap size goal [6].

The final formula for `H_T` (since Go 1.10 it adds an upper bound `0.95ρ`; since Go 1.14 it adds a lower bound `0.6`) is:

- For the n-th GC (n > 1), let estimated heap growth be `h_t^(n)`, actual growth be `h_a^(n)`, and `ρ = GOGC/100` (`ρ > 0`). The estimated growth for the next GC is:

$$
 h_t^{(n+1)} = h_t^{(n)} + 0.5 \left[ \frac{H_g^{(n)} - H_a^{(n)}}{H_a^{(n)}} - h_t^{(n)} - \frac{u_a^{(n)}}{u_g^{(n)}} \left( h_a^{(n)} - h_t^{(n)} \right) \right]
$$

- Special cases:
  - `h_t^(1) = 7/8`, `u_a^(1) = 0.25`, `u_g^(1) = 0.3`. For the first GC, if heap < `4ρ` MB, it forces the trigger at `4ρ` MB.
  - If `h_t^(n) < 0.6`, clamp to `0.6`.
  - If `h_t^(n) > 0.95ρ`, clamp to `0.95ρ`.
  - Default `ρ = 1` (GOGC = 100); the first GC is forced at 4MB.

You can verify the first trigger with this program:

```go
package main

import (
	"os"
	"runtime"
	"runtime/trace"
	"sync/atomic"
)

var stop uint64

// Use finalizer on P to detect GC completion
func gcfinished() *int {
	p := 1
	runtime.SetFinalizer(&p, func(_ *int) {
		println("gc finished")
		atomic.StoreUint64(&stop, 1) // stop allocation
	})
	return &p
}

func allocate() {
	// Allocate 0.25MB each time
	_ = make([]byte, int((1<<20)*0.25))
}

func main() {
	f, _ := os.Create("trace.out")
	defer f.Close()
	trace.Start(f)
	defer trace.Stop()

	gcfinished()

	// Stop allocation when GC finishes
	for n := 1; atomic.LoadUint64(&stop) != 1; n++ {
		println("#allocate: ", n)
		allocate()
	}
	println("terminate")
}
```

Verify the first GC trigger:

```
$ go build -o main
$ GODEBUG=gctrace=1 ./main
#allocate:  1
(...)
#allocate:  20
gc finished
... gc 1 @0.001s ... 4->5->1 MB, 5 MB goal, 12 P
... terminate
```

From the line:

```
gc 1 @0.001s ... 4->5->1 MB, 5 MB goal, 12 P
```

We can see:

1. The program terminates after the first GC, as expected.
2. The heap size at GC start is 4MB, as expected.
3. At mark termination, heap is 5MB; allocation count is 20, i.e. 20 * 0.25 = 5MB.

Now change allocation count to 50:

```go
for n := 1; n < 50; n++ {
	println("#allocate: ", n)
	allocate()
}
```

Then enable `gcpacertrace` to verify the second GC trigger:

```
$ go build -o main
$ GODEBUG=gctrace=1,gcpacertrace=1 ./main
#allocate:  1
(...)

pacer: H_m_prev=2236962 h_t=+8.750000e-001 H_T=4194304 h_a=+2.387451e+000 H_a=7577600 h_g=+1.442627e+000 H_g=5464064 u_a=+2.652227e-001 u_g=+3.000000e-001 W_a=152832 goalΔ=+5.676271e-001 actualΔ=+1.512451e+000 u_a/u_g=+8.840755e-001
#allocate:  28
... gc 1 @0.001s ... 4->7->3 MB, 5 MB goal, 12 P
...
#allocate:  37
pacer: H_m_prev=3307736 h_t=+6.000000e-001 H_T=5292377 h_a=+7.949171e-001 H_a=5937112 h_g=+1.000000e+000 H_g=6615472 u_a=+2.658428e-001 u_g=+3.000000e-001 W_a=154240 goalΔ=+4.000000e-001 actualΔ=+1.949171e-001 u_a/u_g=+8.861428e-001
#allocate:  38
... gc 2 @0.002s ... 5->5->0 MB, 6 MB goal, 12 P
```

From this we get:

- Estimated growth `h_t^(1) = 0.875`
- Actual growth `h_a^(1) = 0.2387451`
- Actual heap `H_a^(1) = 7577600`
- Goal heap `H_g^(1) = 5464064`
- Actual CPU `u_a^(1) = 0.2652227`
- Goal CPU `u_g^(1) = 0.3`

Compute the next estimate:

$$
 h_t^{(2)} = h_t^{(1)} + 0.5 \left[ \frac{H_g^{(1)} - H_a^{(1)}}{H_a^{(1)}} - h_t^{(1)} - \frac{u_a^{(1)}}{u_g^{(1)}} \left( h_a^{(1)} - h_t^{(1)} \right) \right]
$$

$$
 = 0.875 + 0.5 \left[ \frac{5464064 - 7577600}{5464064} - 0.875 - \frac{0.2652227}{0.3} (0.2387451 - 0.875) \right]
$$

$$
 \approx 0.52534543909
$$

Since `0.52534543909 < 0.6ρ = 0.6`, the next trigger rate is `h_t^2 = 0.6`, which matches the observed second GC trigger.

## 12. What if allocation is faster than mark/sweep?

In Go, once GC triggers, it enters concurrent mark. Concurrent mark sets a flag and checks it in `mallocgc`. When new allocations happen, fast-allocating goroutines are paused and made to do **mark assist**, slowing allocation and helping marking.

The compiler translates allocations into `mallocgc` calls. The mark assist logic is roughly:

```go
func mallocgc(t typ.Type, size uint64) {
	if enableMarkAssist {
		// do mark assist; user code does not run here
		(...)
	}
	// perform allocation
	(...)
}
```
