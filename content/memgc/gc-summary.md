---
weight: 805
title: "Summary"
slug: /gc-summary
---

# Summary

GC is a complex systems problem. The twenty questions discussed so far provide a relatively comprehensive view of Go's GC, but they are still only a small subset of a much larger topic. There are many more details and research results that cannot be covered fully in limited space.

Since Go's birth, the Go team has continuously experimented with and optimized GC performance, but many open problems remain. We can look forward to future improvements in GC.

# Key references for further reading

- [1] Dijkstra et al. On-The-Fly Garbage Collection: An Exercise in Cooperation. 1978.
- [2] Steele. Multiprocessor Garbage Collection. 1975.
- [3] Dijkstra et al. On the Design of a System for Faster and Safer Garbage Collection. 1978.
- [4] O'Keefe and Tenenbaum. Garbage Collection in a Weighted Reference Counting System. 1987.
- [5] Go 1.5 Concurrent Garbage Collector Pacing. 2015. https://golang.org/s/go15gcpacing
- [6] Separate Soft and Hard Heap Size Goal. 2018. https://golang.org/s/issue/27386
- [7] https://tip.golang.org/pkg/net/http/pprof/
- [8] https://tip.golang.org/pkg/runtime/pprof/
- [9] https://tip.golang.org/pkg/runtime/trace/
- [10] https://github.com/golang/go/issues/23044
- [11] https://blog.golang.org/go15gc
- [12] https://tip.golang.org/doc/gc-guide
- [13] https://golang.org/s/go14gctrace
- [14] https://tip.golang.org/doc/gc-guide#GOGC
- [15] https://tip.golang.org/doc/gc-guide#GODEBUG
- [16] https://tip.golang.org/doc/gc-guide#MemStats
- [17] https://tip.golang.org/doc/gc-guide#GODEBUG_trace
- [18] https://tip.golang.org/doc/gc-guide#GCTrace

# Other references

- [19] Jianyu: Observe GC with GODEBUG. Sep, 2019. https://segmentfault.com/a/1190000020255157
- [20] Jianyu: Go Power Tool - Trace Analysis. Last access: Jan, 2020. https://eddycjy.gitbook.io/golang/di-9-ke-gong-ju/go-tool-trace
