---
weight: 704
title: "What Is the M:N Model"
slug: /mn-model
---

Go runtime manages goroutines from creation to destruction. At program start, runtime creates M OS threads (the units that run on CPU). The N goroutines created later run on these M threads. This is the M:N model:

![M:N scheduling](../assets/11.png)

At any moment, a thread runs only one goroutine. When a goroutine blocks (for example, sending on a channel), runtime schedules it out and runs another goroutine. The goal is to keep threads busy and maximize CPU utilization.
