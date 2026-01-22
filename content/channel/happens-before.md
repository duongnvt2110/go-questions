---
weight: 411
title: "What Happens-Before Relations Exist for Channels"
slug: /happens-before
---

Wikipedia defines happened-before as:

> In computer science, the happened-before relation (denoted: ->) is a relation between the result of two events, such that if one event should happen before another event, the result must reflect that, even if those events are in reality executed out of order (usually to optimize program flow).

In short: if events a and b have a happened-before relation (a -> b), the final result must reflect that relation. Modern compilers and CPUs reorder operations, so happened-before constraints are critical in concurrent code.

According to Hui Yuepan's GopherChina 2019 concurrency talk, the happened-before relations for channel send/receive are:

1. The nth `send` happens-before the nth `receive finished`, for both buffered and unbuffered channels.
2. For a buffered channel of capacity m, the nth `receive` happens-before the (n+m)th `send finished`.
3. For an unbuffered channel, the nth `receive` happens-before the nth `send finished`.
4. `close` happens-before a receiver is notified.

Let's explain each.

1) From the source, send does not necessarily happen-before receive (receive can block first and then be resumed). But for a receive to finish, a send must have happened, so the nth send happens-before the nth receive finished.

2) For buffered channels, when the (n+m)th send occurs, either:
- The nth receive has not happened, so the channel is full and the send blocks. When the nth receive occurs, the sender wakes and then finishes. Therefore the nth receive happens-before the (n+m)th send finished.
- Or the nth receive already occurred, which satisfies the relation.

3) For unbuffered channels, if the nth send blocks, then the nth receive happens before the send finishes. If the send does not block, it means a receiver was already waiting, so receive still happens before send finishes. So the rule holds.

4) From the source, close sets closed = 1, then wakes receivers and copies zero values. So close happens-before receivers are notified.

Reference: The comment section of the blog post "Niaowu Concurrency Programming Share" contains the PPT download link for the Gopher 2019 talk.

Now another example from "Advanced Go Programming" (section 1.5), discussing sequential consistency.

Example:

```golang
var done = make(chan bool)
var msg string

func aGoroutine() {
	msg = "hello, world"
	done <- true
}

func main() {
	go aGoroutine()
	<-done
	println(msg)
}
```

We define a done channel and a message. In main, we start a goroutine and wait for done, then print msg. If we remove `<-done`, msg prints empty because the goroutine may not run before main exits. Go does not wait for other goroutines when main returns.

With `<-done`, main blocks until aGoroutine sends. By then msg has been assigned, so `println(msg)` prints `hello, world`.

This relies on rule 1: the first send happens-before the first receive finishes. So after `<-done` completes, msg has been set.

Using rule 3 for unbuffered channels, we can modify the code:

```golang
var done = make(chan bool)
var msg string

func aGoroutine() {
	msg = "hello, world"
	<-done
}

func main() {
	go aGoroutine()
	done <- true
	println(msg)
}
```

This also prints `hello, world`. For an unbuffered channel, the first receive happens-before the first send finishes. That means before `done <- true` completes, `<-done` has occurred, so msg has been assigned.
