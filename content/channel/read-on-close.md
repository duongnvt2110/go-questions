---
weight: 406
title: "Can You Still Read from a Closed Channel"
slug: /read-on-close
---

When reading from a buffered channel, you can still receive valid values after it is closed. Only when ok is false is the value invalid.

```golang
func main() {
	ch := make(chan int, 5)
	ch <- 18
	close(ch)
	x, ok := <-ch
	if ok {
		fmt.Println("received: ", x)
	}

	x, ok = <-ch
	if !ok {
		fmt.Println("channel closed, data invalid.")
	}
}
```

Output:

```golang
received:  18
channel closed, data invalid.
```

We create a buffered channel, send one element, then close it. The first receive still gets the value. The second receive returns ok=false, meaning the channel is closed and empty.

See the "How receiving from a channel works" section for details.
