---
weight: 408
title: "How to Close a Channel Gracefully"
slug: /graceful-close
---

There are a few inconveniences when using channels:

1. Without changing the channel state, you cannot know whether a channel is closed.
2. Closing a closed channel panics. If the closer does not know whether it's already closed, closing is dangerous.
3. Sending on a closed channel panics. If a sender does not know whether the channel is closed, sending is dangerous.

A rough (but flawed) check function:

```golang
func IsClosed(ch <-chan T) bool {
	select {
	case <-ch:
		return true
	default:
	}

	return false
}

func main() {
	c := make(chan T)
	fmt.Println(IsClosed(c)) // false
	close(c)
	fmt.Println(IsClosed(c)) // true
}
```

This has problems. First, IsClosed has side effects: it consumes one value and changes channel state. That's bad.

Second, the result is only valid at that instant. Another goroutine might close the channel right after IsClosed returns false, and then a send would panic. If IsClosed returns true, the channel is indeed closed (channels are not reopened).

A widely cited rule:

> don't close a channel from the receiver side and don't close a channel if the channel has multiple concurrent senders.

This is intuitive: senders decide when they stop sending and can close the channel. But with multiple senders, no single sender can know the others, so they cannot safely close.

But the most fundamental rule is:

> don't close (or send values to) closed channels.

Two not-so-elegant ways to close:

1. Use defer-recover, close or send freely, and recover from panic.
2. Use sync.Once to ensure close happens only once.

So how to close gracefully?

Consider these cases:

1. one sender, one receiver
2. one sender, M receivers
3. N senders, one receiver
4. N senders, M receivers

For cases 1 and 2, there is only one sender, so let it close the channel.

The interesting cases are 3 and 4.

Case 3: N senders, one receiver.
The receiver says "please stop sending" by closing a separate signal channel.

Use an additional signal channel. The receiver closes it; senders listen and stop sending.

```golang
func main() {
	rand.Seed(time.Now().UnixNano())

	const Max = 100000
	const NumSenders = 1000

	dataCh := make(chan int, 100)
	stopCh := make(chan struct{})

	// senders
	for i := 0; i < NumSenders; i++ {
		go func() {
			for {
				select {
				case <- stopCh:
					return
				case dataCh <- rand.Intn(Max):
				}
			}
		}()
	}

	// the receiver
	go func() {
		for value := range dataCh {
			if value == Max-1 {
				fmt.Println("send stop signal to senders.")
				close(stopCh)
				return
			}

			fmt.Println(value)
		}
	}()

	select {
	case <- time.After(time.Hour):
	}
}
```

Here `stopCh` is the signal channel. It has a single closer, so it can be closed safely. When senders receive the signal, they return and stop sending.

Note: this example does not explicitly close dataCh. In Go, if no goroutines reference a channel, it will be garbage collected whether or not it is closed. So in this case, "graceful close" means leaving dataCh unclosed and letting GC reclaim it.

Case 4: N senders, M receivers.
Here any one of them says "let's end the game" by notifying a moderator to close a signal channel.

Unlike case 3, there are M receivers. If a receiver closes stopCh directly, multiple receivers may close it and panic. So we introduce a moderator. Receivers send stop requests to the moderator; the moderator closes stopCh once. Senders can also send stop requests.

```golang
func main() {
	rand.Seed(time.Now().UnixNano())

	const Max = 100000
	const NumReceivers = 10
	const NumSenders = 1000

	dataCh := make(chan int, 100)
	stopCh := make(chan struct{})

	// It must be a buffered channel.
	toStop := make(chan string, 1)

	var stoppedBy string

	// moderator
	go func() {
		stoppedBy = <-toStop
		close(stopCh)
	}()

	// senders
	for i := 0; i < NumSenders; i++ {
		go func(id string) {
			for {
				value := rand.Intn(Max)
				if value == 0 {
					select {
					case toStop <- "sender#" + id:
					default:
					}
					return
				}

				select {
				case <- stopCh:
					return
				case dataCh <- value:
				}
			}
		}(strconv.Itoa(i))
	}

	// receivers
	for i := 0; i < NumReceivers; i++ {
		go func(id string) {
			for {
				select {
				case <- stopCh:
					return
				case value := <-dataCh:
					if value == Max-1 {
						select {
						case toStop <- "receiver#" + id:
						default:
						}
						return
					}

					fmt.Println(value)
				}
			}
		}(strconv.Itoa(i))
	}

	select {
	case <- time.After(time.Hour):
	}

}
```

`toStop` is the moderator channel. It receives stop requests from senders and receivers.

`toStop` is buffered. If it were unbuffered, the first stop request might be lost. Senders/receivers send via select with a default; if the moderator is not ready, the send falls through, losing the request. A buffer of 1 ensures at least one request is captured.

If you make `toStop` capacity `NumReceivers + NumSenders`, you can simplify:

```golang
...
toStop := make(chan string, NumReceivers + NumSenders)
...
			value := rand.Intn(Max)
			if value == 0 {
				toStop <- "sender#" + id
				return
			}
...
				if value == Max-1 {
					toStop <- "receiver#" + id
					return
				}
...
```

With enough buffer, you can send directly without select+default.

Again, dataCh is not explicitly closed, similar to case 3.

These cases cover most real-world patterns. Remember:

> don't close a channel from the receiver side and don't close a channel if the channel has multiple concurrent senders.

And the fundamental rule:

> don't close (or send values to) closed channels.

# References
https://go101.org/article/channel-closing.html
