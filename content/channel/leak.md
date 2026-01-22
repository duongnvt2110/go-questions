---
weight: 410
title: "When Can Channels Cause Resource Leaks"
slug: /leak
---

Channels can cause goroutine leaks.

The leak happens when a goroutine blocks on send or receive, and the channel stays full or empty forever. The garbage collector does not reclaim such blocked goroutines, so they remain stuck in wait queues.

On the other hand, if a channel is no longer referenced by any goroutine, GC will reclaim it and there will be no memory leak.
