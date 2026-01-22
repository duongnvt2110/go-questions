---
weight: 604
title: "Detailed Explanation of Go Compilation Commands"
slug: /cmd
---

Run in terminal:

```shell
go
```

You will see the list of Go commands:

![go commands](../assets/12.png)

The main compilation-related commands are:

```shell
go build
go install
go run
```

# go build
`go build` compiles the specified packages and their dependencies. It looks for source under `$GOPATH/src/package`. It can also compile specific source files, and multiple files at once.

Run `go help build`:

```shell
usage: go build [-o output] [-i] [build flags] [packages]
```

`-o` can only be used when building a single package; it specifies the output binary name.

`-i` installs compiled dependencies (producing `.a` static libraries) into the workspace's pkg directory, mirroring the source layout.

Build flags are shared by `build, clean, get, install, list, run, test`:

| Flag | Meaning |
|---|---|
| -a | force rebuild of all packages including stdlib, rewriting `.a` files under /usr/local/go |
| -n | print commands without executing |
| -p n | number of parallel builds (default CPU cores) |
| -race | detect and report data races |
| -v | print package names during build |
| -x | print and execute commands |
| -work | print temp work directory (normally deleted after build) |

Go source files fall into three types:

> Command source: program entry, contains `func main()` and `package main`.

> Library source: functions, interfaces, utilities.

> Test source: files ending in `_test.go` for tests/benchmarks.

`go build` ignores `*_test.go` files.

Let's demonstrate with a simple example. Using GoLand, create a `hello-world` project (to show custom packages). Structure:

![example structure](../assets/13.png)

The project has bin, pkg, src. In src, main.go defines main (command source). There is a util directory with util.go providing a function to get local IP (library source).

In main.go we import fmt and util. Import paths are relative to `$GOROOT/src` or `$GOPATH/src`. For example, fmt is `/usr/local/go/src/fmt`, and util might be `/Users/qcrao/hello-world/src/util` if GOPATH is `/Users/qcrao/hello-world`.

From src, run `go build`. It creates an executable named `src` in the same directory. Running `./src` outputs:

```shell
hello world!
Local IP: 192.168.1.3
```

You can specify the binary name:

```shell
go build -o bin/hello
```

This creates `bin/hello` with the same output.

You can build util separately:

```shell
go build util
```

The compiler searches $GOPATH/src for the util package. You can also `go build` inside `./src/util`.

Note: building only library source does not produce a `.a` file because:

> go build compiles library-only packages for checking but does not produce output files.

To show the full build process, from the project root:

```shell
go build -v -x -work -o bin/hello src/main.go
```

`-v` prints package names, `-x` prints commands, `-work` prints the temporary directory and keeps it.

Result:

![build process](../assets/14.png)

The output shows two packages: util and command-line-arguments. The latter is a virtual package created when the [packages] argument is a `.go` file.

The red boxes show compile and link: it compiles util and main.go into `.a` files, then links them into an executable and moves it to bin/hello.

The work directory looks like:

![temp work dir](../assets/15.png)

It mirrors the hello-world structure. command-line-arguments is the virtual package for main.go. The final executable is moved to bin, so exe/ is empty.

Overall, `go build` recursively finds dependencies of main.go and their dependencies until the leaves. If it finds cycles, it exits with an error.

These dependencies form a tree (root at main.go). The compiler builds from leaves upward.

From Hao Lin's Go command tutorial:

> If package A depends on package B, then B is a dependency of A, and A is a triggering package of B.

> On a machine with multiple logical CPUs, compilation order may vary, but it always respects: dependency package -> current package -> triggering package.

Recommended browser plugin: Octotree. It shows GitHub repo structure in the browser.

![github plugin](../assets/16.png)

You may notice the pkg directory hasn't been discussed yet.

The pkg directory stores compiled library files (`.a`). During `go build`, these `.a` files are placed in the temp directory and deleted after, so pkg remains unused.

If you add `-i`, the `.a` files are installed into pkg.

From project root:

```shell
go build -i src/main.go
```

Then pkg contains util.a:

![pkg](../assets/17.png)

`darwin_amd64` denotes:

> GOOS and GOARCH. These are set by the system.

> GOOS is the OS, GOARCH is the architecture.

> On macOS, the directory is darwin_amd64.

With util.a present, subsequent builds skip recompiling util.go, speeding builds.

The root also contains an executable named `main` (from main.go file name).

The hello-world code is in the `Go-Questions` repo (from QCRAQ). See reference "Go-Questions hello-world".

# go install
`go install` compiles and installs packages and dependencies. Compared with `go build`, it adds the install step.

Using the same project, delete pkg and run:

```shell
go install src/main.go

or

go install util
```

Both create pkg and util.a. When installing a command package, it also creates an executable in GOBIN.

So `go install` puts library `.a` files into pkg, and command binaries into GOBIN.

If GOPATH has multiple entries, there can be issues. See Hao Lin's Go command tutorial for details.

# go run
`go run` compiles and runs command source files.

From the project root:

```shell
go run -x -work src/main.go
```

`-x` prints commands, `-work` shows temp directory:

![go run process](../assets/18.png)

It compiles, links, then executes. The first line shows the temp directory; the executable is placed there:

![go run result](../assets/19.png)

`main` is the final executable.
