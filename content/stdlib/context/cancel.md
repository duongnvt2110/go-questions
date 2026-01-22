---
weight: 514
title: "How Context Is Canceled"
slug: /cancel
---

The context package is short. `context.go` is under 500 lines, with many comments, so the core code is about 200 lines. It's a great codebase to study.

First, an overview table:

![structure](../assets/3.png)

| Type | Name | Purpose |
|---|---|---|
| Context | interface | Defines the 4 Context methods |
| emptyCtx | struct | Empty context implementation |
| CancelFunc | func | Cancel function |
| canceler | interface | Cancelable context interface |
| cancelCtx | struct | Cancelable context |
| timerCtx | struct | Canceled on timeout |
| valueCtx | struct | Stores key-value pairs |
| Background | func | Returns empty context, used as root |
| TODO | func | Returns empty context for placeholders |
| WithCancel | func | Creates cancelable context |
| newCancelCtx | func | Creates cancelCtx |
| propagateCancel | func | Propagates cancellation to children |
| parentCancelCtx | func | Finds first cancelable parent |
| removeChild | func | Removes child from parent |
| init | func | Package init |
| WithDeadline | func | Creates deadline context |
| WithTimeout | func | Creates timeout context |
| WithValue | func | Creates value context |

This table lists all functions, interfaces, and structs. Review it after reading.

Class diagram:

![classes](../assets/4.png)

# Interfaces
## Context
Source:

```golang
type Context interface {
	// returns a closed channel when context is canceled or deadline exceeded
	Done() <-chan struct{}

	// returns reason for cancellation after Done closes
	Err() error

	// deadline and whether it is set
	Deadline() (deadline time.Time, ok bool)

	// value for key
	Value(key interface{}) interface{}
}
```

Context defines 4 methods. They are all idempotent: calling them repeatedly returns the same result.

`Done()` returns a channel that signals cancellation. When it closes, the context is canceled. It is receive-only. Reading from a closed channel yields zero value, and no values are ever sent into it. Thus a goroutine blocks until Done closes, then can clean up and exit.

`Err()` returns the cancellation reason, such as canceled or deadline exceeded.

`Deadline()` returns the deadline. Callers can decide whether to proceed, or use it to set I/O timeouts.

`Value()` returns a stored value.

## canceler
Another interface:

```golang
type canceler interface {
	cancel(removeFromParent bool, err error)
	Done() <-chan struct{}
}
```

A Context that implements these methods is cancelable. In source, `*cancelCtx` and `*timerCtx` implement canceler.

Why Context is designed this way:

- Cancellation is advisory, not forced.

Caller should not force callee to stop; it only sends a cancel signal. The callee decides whether and when to return, so Context does not expose cancel() directly.

- Cancellation should propagate.

When canceling one function, related functions should also cancel. `Done()` returns a channel; all related goroutines listen. When it closes, all receivers are notified.

# Structs
## emptyCtx
An implementation of Context:

```golang
type emptyCtx int

func (*emptyCtx) Deadline() (deadline time.Time, ok bool) {
	return
}

func (*emptyCtx) Done() <-chan struct{} {
	return nil
}

func (*emptyCtx) Err() error {
	return nil
}

func (*emptyCtx) Value(key interface{}) interface{} {
	return nil
}
```

All methods are trivial. This is an empty context: never canceled, no values, no deadline.

It is wrapped as:

```golang
var (
	background = new(emptyCtx)
	todo       = new(emptyCtx)
)
```

Exported via:

```golang
func Background() Context {
	return background
}

func TODO() Context {
	return todo
}
```

`Background` is used as the root in main. `TODO` is used when you don't yet know which context to pass, often during refactors.

## cancelCtx
A key context type:

```golang
type cancelCtx struct {
	Context

	// protects fields below
	mu       sync.Mutex
	done     chan struct{}
	children map[canceler]struct{}
	err      error
}
```

It embeds Context, so it is itself a Context. It is cancelable and implements canceler.

`Done()`:

```golang
func (c *cancelCtx) Done() <-chan struct{} {
	c.mu.Lock()
	if c.done == nil {
		c.done = make(chan struct{})
	}
	d := c.done
	c.mu.Unlock()
	return d
}
```

`done` is lazily created. It is receive-only and never written to. A goroutine blocks until it closes, then receives a zero value. Typically used with select.

`Err()` and `String()` are trivial.

Now `cancel()`:

```golang
func (c *cancelCtx) cancel(removeFromParent bool, err error) {
    // err must be provided
	if err == nil {
		panic("context: internal error: missing cancel error")
	}
	c.mu.Lock()
	if c.err != nil {
		c.mu.Unlock()
		return // already canceled
	}
	// set err
	c.err = err
	// close channel
	if c.done == nil {
		c.done = closedchan
	} else {
		close(c.done)
	}
	
	// cancel children
	for child := range c.children {
		child.cancel(false, err)
	}
	// clear children
	c.children = nil
	c.mu.Unlock()

	if removeFromParent {
		// remove from parent
		removeChild(c.Context, c)
	}
}
```

Overall, cancel closes c.done, recursively cancels children, and removes itself from parent. This propagates cancellation to children. Goroutines observe cancellation when their `case <-c.done` is selected.

Creating a cancelable context:

```golang
func WithCancel(parent Context) (ctx Context, cancel CancelFunc) {
	c := newCancelCtx(parent)
	propagateCancel(parent, &c)
	return &c, func() { c.cancel(true, Canceled) }
}

func newCancelCtx(parent Context) cancelCtx {
	return cancelCtx{Context: parent}
}
```

`WithCancel` returns a new context and a CancelFunc. When CancelFunc is called, or parent is canceled, the child's done closes.

Note: CancelFunc passes removeFromParent=true, and the error is:

```golang
var Canceled = errors.New("context canceled")
```

Child cancellation calls use removeFromParent=false.

Two questions: 1) when is true passed? 2) why sometimes true, sometimes false?

When removeFromParent=true, the current context is removed from its parent:

```golang
func removeChild(parent Context, child canceler) {
	p, ok := parentCancelCtx(parent)
	if !ok {
		return
	}
	p.mu.Lock()
	if p.children != nil {
		delete(p.children, child)
	}
	p.mu.Unlock()
}
```

The key line:

```golang
delete(p.children, child)
```

True is passed when you call the CancelFunc returned by WithCancel. It removes the child from the parent so canceling one child doesn't affect siblings.

Inside cancel(), we already clear `c.children = nil`, so we do not need to remove each child from itself. Also, if we called child.cancel with removeFromParent=true while iterating, we'd mutate the map during iteration.

![context cancel](../assets/5.png)

In the diagram, canceling the marked context removes it from its parent. All contexts in the dashed circle are canceled, and their parent-child links are cleared.

Now `propagateCancel()`:

```golang
func propagateCancel(parent Context, child canceler) {
	// parent is empty context
	if parent.Done() == nil {
		return // parent is never canceled
	}
	// find cancelable parent
	if p, ok := parentCancelCtx(parent); ok {
		p.mu.Lock()
		if p.err != nil {
			// parent already canceled -> cancel child
			child.cancel(false, p.err)
		} else {
			// parent not canceled
			if p.children == nil {
				p.children = make(map[canceler]struct{})
			}
			// attach to parent
			p.children[child] = struct{}{}
		}
		p.mu.Unlock()
	} else {
		// no cancelable parent, start goroutine to monitor
		go func() {
			select {
			case <-parent.Done():
				child.cancel(false, parent.Err())
			case <-child.Done():
			}
		}()
	}
}
```

This finds a cancelable parent and attaches the child. Then parent cancellation can propagate to children.

Why the else case? The parent might not be recognized as cancelable.

Check `parentCancelCtx`:

```golang
func parentCancelCtx(parent Context) (*cancelCtx, bool) {
	for {
		switch c := parent.(type) {
		case *cancelCtx:
			return c, true
		case *timerCtx:
			return &c.cancelCtx, true
		case *valueCtx:
			parent = c.Context
		default:
			return nil, false
		}
	}
}
```

It only recognizes *cancelCtx, *timerCtx, *valueCtx. If you embed Context into your own struct, it won't match. Then the else path starts a goroutine to monitor cancellation.

Example (modified context code) to verify:

```golang
type MyContext struct {
    // Context is copied, so no context. prefix needed
	Context
}

func main() {
	childCancel := true

	parentCtx, parentFunc := WithCancel(Background())
	mctx := MyContext{parentCtx}

	childCtx, childFun := WithCancel(mctx)

	if childCancel {
		childFun()
	} else {
		parentFunc()
	}

	fmt.Println(parentCtx)
	fmt.Println(mctx)
	fmt.Println(childCtx)

    // prevent main exit before goroutine prints
	time.Sleep(10 * time.Second)
}
```

The print results:

```shell
context.Background.WithCancel
{context.Background.WithCancel}
{context.Background.WithCancel}.WithCancel
```

`mctx` is a custom struct, so parentCancelCtx cannot see it. The else goroutine monitors cancellation, which is wasteful.

Also, both cases in the select are necessary:

```golang
select {
	case <-parent.Done():
		child.cancel(false, parent.Err())
	case <-child.Done():
}
```

The first case propagates parent cancellation to child. The second case lets the goroutine exit if the child cancels itself; otherwise, it could leak if parent never cancels.

## timerCtx
`timerCtx` is based on cancelCtx but adds a time.Timer and a deadline. The timer cancels the context when the deadline is reached.
