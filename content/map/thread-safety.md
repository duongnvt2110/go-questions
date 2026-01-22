---
weight: 212
title: "Is Map Thread-Safe"
slug: /thread-safety
---

Maps are not thread-safe.

During lookup, assignment, iteration, and deletion, Go checks a write flag. If it finds the write flag set (1), it panics. The assign and delete functions set the write flag before performing updates.

Check write flag:

```golang
if h.flags&hashWriting == 0 {
		throw("concurrent map writes")
	}
```

Set write flag:

```golang
h.flags |= hashWriting
```
