---
weight: 409
title: "What Is the Essence of Sending and Receiving on Channels"
slug: /principal
---

What is the essence of sending and receiving on channels?

> All transfer of value on the go channels happens with the copy of value.

Channel send/receive is essentially copying values, whether from sender stack to channel buffer, from buffer to receiver stack, or directly from sender to receiver.

Example:

```
type user struct {
	name string
	age int8
}

var u = user{name: "Ankur", age: 25}
var g = &u

func modifyUser(pu *user) {
	fmt.Println("modifyUser Received Vaule", pu)
	pu.name = "Anand"
}

func printUser(u <-chan *user) {
	time.Sleep(2 * time.Second)
	fmt.Println("printUser goRoutine called", <-u)
}

func main() {
	c := make(chan *user, 5)
	c <- g
	fmt.Println(g)
	// modify g
	g = &user{name: "Ankur Anand", age: 100}
	go printUser(c)
	go modifyUser(g)
	time.Sleep(5 * time.Second)
	fmt.Println(g)
}
```

Output:

```shell
&{Ankur 25}
modifyUser Received Vaule &{Ankur Anand 100}
printUser goRoutine called &{Ankur 25}
&{Anand 100}
```

This is a good example of "share memory by communicating".

![output](../assets/12.png)

We first build a struct u at address 0x56420. Then `&u` is assigned to pointer `g`. The address of `g` is 0x565bb0, and its value is a pointer to u.

In main, we send `g` into channel `c`. Because the transfer is a copy of the value, the channel buffer receives `0x56420`, the value of pointer `g` (not the data it points to). So the received element prints `&{Ankur 25}`. This means we did not send the pointer itself, only its value.

Emphasize again:

> Remember all transfer of value on the go channels happens with the copy of value.

# References
[Deep dive into channel internals] https://codeburst.io/diving-deep-into-the-golang-channels-549fd4ed21a8
