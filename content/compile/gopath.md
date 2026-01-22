---
weight: 602
title: "What Are GOROOT and GOPATH Used For"
slug: /gopath
---

GOROOT is the Go installation path. On macOS or Unix it is typically `/usr/local/go`. The contents include:

![/usr/local/go](../assets/1.png)

The bin directory:

![bin](../assets/2.png)

The pkg directory:

![pkg](../assets/3.png)

The Go tool directory includes the compiler `compile` and the linker `link`:

![pkg/tool](../assets/4.png)

GOPATH provides a workspace path where `.go` source code can be found. It can contain multiple directories. Go requires GOPATH to have three folders:

```shell
src
pkg
bin
```

`src` stores source files, `pkg` stores compiled libraries (suffix `.a`), and `bin` stores executables.
