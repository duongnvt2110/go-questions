---
weight: 511
title: "What Is Context"
slug: /what
---

Go 1.7 introduced context into the standard library. It means the "context" of a goroutine, including its running state, environment, and related information.

Context is mainly used to pass information between goroutines, including cancellation signals, timeouts, deadlines, and key-value data.

Since the context package was introduced, many standard library APIs added a context parameter, such as database/sql. Context has almost become the standard way to control concurrency and timeouts.

> Values of type context.Context can coordinate cancellation among code running in multiple goroutines, and can store key-value pairs. Most importantly, it is concurrency-safe.

> APIs that cooperate with it can be canceled externally, for example canceling an HTTP request.
