---
weight: 209
title: "Can You Delete While Iterating"
slug: /delete-on-range
---

Maps are not thread-safe. Concurrent read and write on the same map is undefined and will panic if detected.

The above refers to multiple goroutines. If you iterate and delete in the same goroutine, there is no concurrent read/write detection, so it is allowed. However, the iteration result may vary: the deleted key may or may not appear, depending on whether deletion happens before or after the iteration reaches that bucket.

In general, you can solve concurrency with a read-write lock `sync.RWMutex`.

Call `RLock()` before reading and `RUnlock()` after. Call `Lock()` before writing and `Unlock()` after.

Also, `sync.Map` is a thread-safe map that you can use.
