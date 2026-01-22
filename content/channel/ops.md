---
weight: 407
title: "Summary of Channel Operations"
slug: /ops
---

Summary of channel operation results:

| Operation | nil channel | closed channel | non-nil, open channel |
|---|---|---|---|
| close | panic | panic | closes normally |
| receive <- ch | blocks | returns zero value of element type | blocks or receives data. Blocks when buffered channel is empty or unbuffered channel has no waiting sender |
| send ch <- | blocks | panic | blocks or sends data. Blocks when unbuffered channel has no waiting receiver or buffered channel is full |

In summary, panic occurs in three cases: sending on a closed channel, closing a nil channel, or closing a channel twice.

Reading from or writing to a nil channel blocks.
