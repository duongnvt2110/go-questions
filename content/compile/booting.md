---
weight: 605
title: "How the Go Program Startup Works"
slug: /booting
---

Let's start with "Hello World":

```golang
package main

import "fmt"

func main() {
	fmt.Println("hello world")
}
```

From the project root:

```shell
go build -gcflags "-N -l" -o hello src/main.go
```

`-gcflags "-N -l"` disables optimizations and inlining so breakpoints match code locations.

This produces the executable `hello`. Run:

```shell
[qcrao@qcrao hello-world]$ gdb hello
```

Enter gdb, run `info files` to see the ELF header and segments:

![gdb info](../assets/20.png)

The entry address is 0x450e20.

```shell
(gdb) b *0x450e20
Breakpoint 1 at 0x450e20: file /usr/local/go/src/runtime/rt0_linux_amd64.s, line 8.
```

This is the Go program entry. On Linux, the entry file is `src/runtime/rt0_linux_amd64.s`. runtime has entry files for different OS/arch combinations. The code:

```asm
TEXT _rt0_amd64_linux(SB),NOSPLIT,$-8
	LEAQ	8(SP), SI // argv
	MOVQ	0(SP), DI // argc
	MOVQ	$main(SB), AX
	JMP	AX
```

This loads argc/argv into registers. `LEAQ` computes the address and puts it into a register, so argv's address goes into SI. Then it jumps to:

```golang
TEXT main(SB),NOSPLIT,$-8
	MOVQ	$runtime·rt0_go(SB), AX
	JMP	AX
```

Then it jumps to `runtime·rt0_go(SB)` in `/usr/local/go/src/runtime/asm_amd64.s`:

```ams
TEXT runtime·rt0_go(SB),NOSPLIT,$0
    // omit CPU feature checks
    // ...

    // key calls
    // initialize absolute path of executable
    CALL	runtime·args(SB)
    // initialize CPU count and page size
	CALL	runtime·osinit(SB)
	// initialize args, env, gc, stack, memory, P instances, hash, etc.
	CALL	runtime·schedinit(SB)

	// function to run on main goroutine
	MOVQ	$runtime·mainPC(SB), AX		// entry
	PUSHQ	AX
	PUSHQ	$0			// arg size
	
	// create a new goroutine bound to runtime.main, enqueue on P
	CALL	runtime·newproc(SB)
	POPQ	AX
	POPQ	AX

    // start M, begin scheduling
	CALL	runtime·mstart(SB)

	MOVL	$0xf1, 0xf1  // crash
	RET

	
DATA	runtime·mainPC+0(SB)/8,$runtime·main(SB)
GLOBL	runtime·mainPC(SB),RODATA,$8	
```

A referenced article "Exploring the Go program startup process" summarizes:

> 1. Check CPU and set flags.
> 2. Initialize TLS.
> 3. runtime.args, runtime.osinit, runtime.schedinit initialize variables and scheduler.
> 4. runtime.newproc creates a goroutine for user main.
> 5. runtime.mstart starts goroutine scheduling.

A diagram of Go bootstrap:

![golang bootstrap](../assets/21.png)

In main, important operations include: starting a thread to run sysmon (periodic GC and preemption), starting GC, running init functions, etc.

That covers startup. Now exit:

> After main returns, the runtime calls exit(0) to exit the process. If exit(0) doesn't terminate, main will repeatedly access an illegal address:

```golang
exit(0)
for {
	var x *int32
	*x = 0
}
```

> Normally, an illegal memory access kills the process. This ensures exit.

The exit discussion is from the "golang runtime reading" group. Their GitHub is in the references.

Go program startup also involves fork, loading the executable, and control transfer. See "The Self‑Cultivation of a Programmer" and "Computer Systems: A Programmer's Perspective" for deeper coverage.
