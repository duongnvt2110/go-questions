---
weight: 512
title: "What Is Context Used For"
slug: /why
---

Go is commonly used to build backend services. With just a few lines, you can start an HTTP server.

In a Go server, each request typically starts multiple goroutines: some read from a database, some call downstream services, and so on.

![request](../assets/0.png)

These goroutines need to share request data such as login tokens or the maximum allowed processing time (if the response arrives after that, the caller has already timed out). When a request is canceled or takes too long (for example, the user closes the browser or the caller's timeout has expired), all goroutines working for that request should exit quickly, because their work is no longer needed. Once they exit, the system can reclaim resources.

More broadly, a Go server is a "coroutine model": one goroutine per request. At peak traffic, if a downstream service becomes slow and the current system has no timeout control (or timeouts are too large), more and more goroutines will pile up waiting. Goroutines consume resources, so this can lead to a spike in memory usage and even make the service unavailable. In the worst case, it triggers a cascading failure. This is a P0-level incident.

You can avoid this by setting a maximum downstream processing time. For example, if the downstream timeout is 50 ms, and no result arrives within that, you can return a default value or an error to the client (for instance, a default stock number). This timeout is different from the HTTP client's read/write timeouts, and we will not expand here. See the article "Go in Today's Headlines" for a detailed discussion.

The context package exists to solve these problems: sharing values, cancellation signals, deadlines, and timeouts among a group of goroutines.

![request with context](../assets/1.png)

In short: in Go, you cannot directly kill a goroutine. Goroutine shutdown is usually controlled with `channel + select`. But in some scenarios, a request spawns many related goroutines that share data and a common deadline, and should be canceled together. Using `channel + select` becomes cumbersome. Context makes this easy.

One sentence: context solves `exit notification` and `metadata propagation` between goroutines.

[Follow-up 1] Example: how to use context in real projects

Context is easy to use. The standard library provides a function to create the root context:

```golang
func Background() Context
```

`background` is an empty context. It cannot be canceled, has no values, and no timeout.

Given a root context, there are four functions to create child contexts:

```golang
func WithCancel(parent Context) (ctx Context, cancel CancelFunc)
func WithDeadline(parent Context, deadline time.Time) (Context, CancelFunc)
func WithTimeout(parent Context, timeout time.Duration) (Context, CancelFunc)
func WithValue(parent Context, key, val interface{}) Context
```

Context is passed through function calls. Call the cancel function to send a cancellation signal to goroutines, or use Value to retrieve data from context.

The official blog gives guidance for using context:

1. Do not store Contexts inside a struct type; instead, pass a Context explicitly to each function that needs it. The Context should be the first parameter, typically named ctx.
2. Do not pass a nil Context, even if a function permits it. Pass context.TODO if you are unsure about which Context to use.
3. Use context Values only for request-scoped data that transits processes and APIs, not for passing optional parameters to functions.
4. The same Context may be passed to functions running in different goroutines; Contexts are safe for simultaneous use by multiple goroutines.

Translated:

1. Do not store Context inside a struct. Pass Context as the first parameter, usually named ctx.
2. Do not pass a nil context. If you are unsure, use context.TODO.
3. Do not put data that should be function parameters into context. Context should carry shared data such as login sessions or cookies.
4. The same context can be passed to multiple goroutines; it is concurrency-safe.

# Passing shared data

In web services, you often want to connect the entire request processing flow. That typically relies on thread-local data (in Go, think of goroutine-local), but Go has no built-in thread-local concept. So you pass context through function calls.

```golang
package main

import (
	"context"
	"fmt"
)

func main() {
	ctx := context.Background()
	process(ctx)

	ctx = context.WithValue(ctx, "traceId", "qcrao-2019")
	process(ctx)
}

func process(ctx context.Context) {
	traceId, ok := ctx.Value("traceId").(string)
	if ok {
		fmt.Printf("process over. trace_id=%s\n", traceId)
	} else {
		fmt.Printf("process over. no trace_id\n")
	}
}
```

Output:

```shell
process over. no trace_id
process over. trace_id=qcrao-2019
```

The first call uses an empty context, so no traceId is found. The second call uses `WithValue` to attach `traceId`, so it can be retrieved.

In real systems, you might pull a Request-ID from an HTTP request. The following example is more realistic:

```golang
const requestIDKey int = 0

func WithRequestID(next http.Handler) http.Handler {
	return http.HandlerFunc(
		func(rw http.ResponseWriter, req *http.Request) {
			// Extract request-id from header
			reqID := req.Header.Get("X-Request-ID")
			// Create valueCtx. Use a custom type to avoid collisions
			ctx := context.WithValue(
				req.Context(), requestIDKey, reqID)
			
			// Create a new request
			req = req.WithContext(ctx)
			
			// Call the HTTP handler
			next.ServeHTTP(rw, req)
		}
	)
}

// Get request-id
func GetRequestID(ctx context.Context) string {
	ctx.Value(requestIDKey).(string)
}

func Handle(rw http.ResponseWriter, req *http.Request) {
	// Get reqId, then log, etc.
	reqID := GetRequestID(req.Context())
	...
}

func main() {
	handler := WithRequestID(http.HandlerFunc(Handle))
	http.ListenAndServe("/", handler)
}
```

# Canceling goroutines

Imagine this scenario: you open a food delivery order page, and the courier's location updates every second. The app opens a websocket connection (or polling) and the backend starts a goroutine that computes and sends the location once per second. When the user leaves the page, the backend should cancel the process, exit the goroutine, and reclaim resources.

A possible backend implementation:

```golang
func Perform() {
    for {
        calculatePos()
        sendResult()
        time.Sleep(time.Second)
    }
}
```

If you want cancellation without knowing context, you might add a pointer to a bool and check it at the beginning of the loop. This works but is not elegant and becomes painful with many goroutines and nested logic. The elegant way is to use context.

```golang
func Perform(ctx context.Context) {
    for {
        calculatePos()
        sendResult()

        select {
        case <-ctx.Done():
            // canceled, return
            return
        case <-time.After(time.Second):
            // block 1 second
        }
    }
}
```

Main flow could be:

```golang
ctx, cancel := context.WithTimeout(context.Background(), time.Hour)
go Perform(ctx)

// ...
// app returns to previous page, call cancel
cancel()
```

Note a detail: WithTimeout returns a context and a cancel function separately. The context itself has no cancel function. This enforces that only the parent can cancel the child, controlling the direction of cancellation flow.

# Preventing goroutine leaks

In the previous example, the goroutine will eventually return, but it wastes resources. Here is a modified example where not canceling leaks a goroutine, from the reference "Avoiding Goroutine Leaks".

```golang
func gen() <-chan int {
	ch := make(chan int)
	go func() {
		var n int
		for {
			ch <- n
			n++
			time.Sleep(time.Second)
		}
	}()
	return ch
}
```

This goroutine generates infinite integers, but if we only need the first five values, we leak the goroutine:

```golang
func main() {
	for n := range gen() {
		fmt.Println(n)
		if n == 5 {
			break
		}
	}
	// ...
}
```

When n == 5, we break. The goroutine in gen keeps running forever. That is a goroutine leak.

Use context to fix it:

```golang
func gen(ctx context.Context) <-chan int {
	ch := make(chan int)
	go func() {
		var n int
		for {
			select {
			case <-ctx.Done():
				return
			case ch <- n:
				n++
				time.Sleep(time.Second)
			}
		}
	}()
	return ch
}

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel() // avoid forgetting cancel elsewhere; multiple calls are ok

	for n := range gen(ctx) {
		fmt.Println(n)
		if n == 5 {
			cancel()
			break
		}
	}
	// ...
}
```

Add a context and call cancel before breaking. When gen receives the cancellation signal, it exits and resources are reclaimed.
