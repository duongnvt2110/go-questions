---
weight: 513
title: "How context.Value Lookup Works"
slug: /find-value
---

```golang
type valueCtx struct {
	Context
	key, val interface{}
}
```

It implements two methods:

```golang
func (c *valueCtx) String() string {
	return fmt.Sprintf("%v.WithValue(%#v, %#v)", c.Context, c.key, c.val)
}

func (c *valueCtx) Value(key interface{}) interface{} {
	if c.key == key {
		return c.val
	}
	return c.Context.Value(key)
}
```

Because it embeds Context anonymously, it only defines two methods and inherits the rest from the parent context. It is still a Context, which is a Go feature.

Creation function:

```golang
func WithValue(parent Context, key, val interface{}) Context {
	if key == nil {
		panic("nil key")
	}
	if !reflect.TypeOf(key).Comparable() {
		panic("key is not comparable")
	}
	return &valueCtx{parent, key, val}
}
```

The key must be comparable, because it will be compared when retrieving values.

By passing context through layers, you form a tree like this:

![valueCtx](../assets/2.png)

It is like a linked list but reversed: each Context points to its parent, whereas a list points to the next node. With `WithValue`, you can build a chain of valueCtx nodes to store shared values across goroutines.

Value lookup is recursive:

```golang
func (c *valueCtx) Value(key interface{}) interface{} {
	if c.key == key {
		return c.val
	}
	return c.Context.Value(key)
}
```

It walks up the chain, comparing keys. If it finds a match, it returns the value. Otherwise it continues to the root (usually emptyCtx) and returns nil. So you should check for nil when calling Value.

Because lookup goes upward, a parent cannot access values stored in a child, but a child can access values in its parent.

Creating a context with WithValue is like creating a linked-list node. Two nodes can have the same key, but they are different contexts. Lookup finds the nearest match up the chain (the closest parent). So the structure is effectively a low-efficiency linked list.

If you've taken over a project, you've likely seen this: a request goes through many functions and goroutines, and different places store different k-v pairs in context. Later, someone reads from context.

You don't know who stored what, or whether values were "overwritten" (actually shadowed by nearer nodes). This is why `context.Value` is controversial. Many people advise against passing values through context unless necessary.
