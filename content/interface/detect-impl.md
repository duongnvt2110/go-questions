---
weight: 305
title: "Compiler Automatically Checks Whether a Type Implements an Interface"
slug: /detect-impl
---

You often see code like this in open source libraries:

```golang
var _ io.Writer = (*myWriter)(nil)
```

It looks strange, but it forces the compiler to check whether `*myWriter` implements `io.Writer`.

Example:

```golang
package main

import "io"

type myWriter struct {

}

/*func (w myWriter) Write(p []byte) (n int, err error) {
	return
}*/

func main() {
    // Check whether *myWriter implements io.Writer
    var _ io.Writer = (*myWriter)(nil)

    // Check whether myWriter implements io.Writer
    var _ io.Writer = myWriter{}
}
```

If you comment out `Write`, you get:

```golang
src/main.go:14:6: cannot use (*myWriter)(nil) (type *myWriter) as type io.Writer in assignment:
	*myWriter does not implement io.Writer (missing Write method)
src/main.go:15:6: cannot use myWriter literal (type myWriter) as type io.Writer in assignment:
	myWriter does not implement io.Writer (missing Write method)
```

The error says *myWriter/myWriter does not implement io.Writer (missing Write).

Uncomment `Write` and the program compiles.

These assignments trigger an implicit conversion; the compiler checks that the RHS type implements the LHS interface.

Summary: you can add checks like these to ensure a type implements an interface:

```golang
var _ io.Writer = (*myWriter)(nil)
var _ io.Writer = myWriter{}
```
