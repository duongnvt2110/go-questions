---
weight: 412
title: "What Are the Applications of Channels"
slug: /application
---

Channels combined with goroutines are Go's concurrency powerhouse. With select, cancel, timer, etc., they can implement many features. Here are common applications.

# Stop signals
The "How to close a channel gracefully" section covers this in detail.

Channels are often used for stop signals: close a channel or send a value so receivers know to stop or change behavior.

# Task scheduling
Combined with timers, there are two typical uses: timeout control and periodic tasks.

If an operation should not take too long, use a timer:

```golang
select {
	case <-time.After(100 * time.Millisecond):
	case <-s.stopc:
		return false
}
```

After 100 ms, if s.stopc has not received a value or been closed, return. This pattern appears in etcd and elsewhere.

Periodic tasks are also easy:

```golang
func worker() {
	ticker := time.Tick(1 * time.Second)
	for {
		select {
		case <- ticker:
			// periodic task
			fmt.Println("execute 1s task")
		}
	}
}
```

Every second, the task runs.

# Decoupling producers and consumers

At startup, create a worker pool. Each worker loops and consumes tasks from a channel:

```golang
func main() {
	taskCh := make(chan int, 100)
	go worker(taskCh)

    // feed tasks
	for i := 0; i < 10; i++ {
		taskCh <- i
	}

    // wait 1 hour
	select {
	case <-time.After(time.Hour):
	}
}

func worker(taskCh <-chan int) {
	const N = 5
	// start 5 workers
	for i := 0; i < N; i++ {
		go func(id int) {
			for {
				task := <- taskCh
				fmt.Printf("finish task: %d by worker %d\n", task, id)
				time.Sleep(time.Second)
			}
		}(i)
	}
}
```

Five workers continuously read from the task queue. The producer simply sends tasks, decoupling production and consumption.

Output:

```shell
finish task: 1 by worker 4
finish task: 2 by worker 2
finish task: 4 by worker 3
finish task: 3 by worker 1
finish task: 0 by worker 0
finish task: 6 by worker 0
finish task: 8 by worker 3
finish task: 9 by worker 1
finish task: 7 by worker 4
finish task: 5 by worker 2
```

# Controlling concurrency

Sometimes you need to run hundreds of tasks on a schedule, but cannot exceed a concurrency limit (e.g., third-party rate limits). You can use a channel as a semaphore.

Example from "Advanced Go Programming":

```golang
var limit = make(chan int, 3)

func main() {
    // ...
    for _, w := range work {
        go func() {
            limit <- 1
            w()
            <-limit
        }()
    }
    // ...
}
```

Create a buffered channel of capacity 3. Each task acquires a "permit" by sending to limit, runs w(), then returns the permit by receiving. This limits concurrent goroutines to 3.

Note that `limit <- 1` is inside the goroutine, not outside. Otherwise you limit the outer goroutine count and may block the loop.

Also, if w() panics, the permit may not be returned, so use defer to ensure it is returned.

# References

[Channel applications] https://www.s0nnet.com/archives/go-channels-practice

[Application examples] https://zhuyasen.com/post/go_queue.html

[Channel compendium] https://tonybai.com/2014/09/29/a-channel-compendium-for-golang/

[Go Advanced Concurrent Programming] https://chai2010.cn/advanced-go-programming-book/
