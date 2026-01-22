---
weight: 705
title: "What Is Work Stealing"
slug: /work-steal
---

The Go scheduler's job is to distribute runnable goroutines evenly across Ms running on Ps.

When a P finds its local run queue (LRQ) empty, it "steals" some goroutines from another P. This is called work stealing, implemented since Go 1.1.

Go scheduler uses the M:N model: at any time, M goroutines (G) are scheduled on N kernel threads (M), which run on at most GOMAXPROCS logical processors (P). Each M must attach to a P. Each P can run only one M at a time. If the M on a P blocks, another M is needed to run the goroutines in that P's LRQ.

![GPM relationship](../assets/12.png)

This diagram is more vivid than the common triangle/circle/rectangle diagram.

Each scheduling round tries to find a runnable goroutine in this order:

```golang
runtime.schedule() {
    // only 1/61 of the time, check the global runnable queue for a G.
    // if not found, check the local queue.
    // if not found,
    //     try to steal from other Ps.
    //     if not, check the global runnable queue.
    //     if not found, poll network.
}
```

Once it finds a goroutine, it runs until it blocks.

If a G finishes on P2, it takes the next G from LRQ. If LRQ is empty and GRQ has no G, P2 randomly selects another P (P1) and steals half of P1's LRQ.

![Work Stealing](../assets/13.png)

This lets more Ps work in parallel, accelerating completion.
