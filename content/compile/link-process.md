---
weight: 603
title: "Overview of Go Compilation and Linking"
slug: /link-process
---

Let's start with a "Hello World" example:

```golang
package main

import "fmt"

func main() {
	fmt.Println("hello world")
}
```

When you type this code, the saved `hello.go` file on disk is a sequence of bytes, each byte representing a character.

Open hello.go in vim and run:

```shell
:%!xxd
```

Then you can view the file in hex:

![hex .go](../assets/5.png)

The left column is addresses, the middle column is ASCII characters, and the right column is the code. Run `man ascii`:

![ASCII](../assets/6.png)

The middle and right columns correspond one-to-one. The hello.go file is ASCII text, a `text file`. Other files are `binary files`.

At a deeper level, all data in a computer is a sequence of bits. The same byte sequence can represent an integer, float, string, or machine instruction depending on context.

For hello.go, we treat 8 bits (1 byte) as a character (assuming ASCII), and interpret it as Go source code.

Go programs cannot run directly. Each Go statement must be translated into machine instructions, bundled, and stored as a binary executable.

The transformation from source to executable:

![compile](../assets/7.png)

This is done by the Go compilation system. You probably know GCC (GNU Compiler Collection), which supports C, C++, Java, Python, Objective-C, Ada, Fortran, Pascal, and can generate machine code for many architectures.

An executable runs on the machine: it initializes, enters main, runs user code, exits main, then does cleanup.

In the next articles we'll explore compilation and runtime.

Go compiler source is in `src/cmd/compile`, linker source in `src/cmd/link`.

# Compilation process
I like using an IDE like GoLand. Clicking "Run" hides the compile and link steps. We typically call the combined compile+link process a build.

Compilation does lexical analysis, parsing, semantic analysis, optimization, and then generates assembly (.s). The assembler translates assembly into machine instructions. This is mostly one-to-one and does not involve further parsing or optimization.

A compiler translates high-level language into machine code. The compilation pipeline usually includes: scanning, parsing, semantic analysis, source-level optimization, code generation, and target optimization. Diagram from "The Self‑Cultivation of a Programmer":

![compile overview](../assets/8.png)

# Lexical analysis
From the earlier example, the Go source is a bunch of bits. We can read it because GoLand encodes it as ASCII (actually UTF-8). By grouping 8 bits into bytes, we map to ASCII characters.

Lexical analysis is the process of converting a sequence of characters into tokens. Input is the raw source file; output is meaningful tokens such as keywords and literals.

Wikipedia definition:

> Lexical analysis is the process of converting a sequence of characters into a sequence of tokens. The program that performs lexical analysis is called a lexer (scanner). It is usually implemented as a function called by the parser.

The `.go` file is fed to the scanner. The scanner uses a finite-state-machine-like algorithm to split the code into tokens.

Tokens include keywords, identifiers, literals (numbers, strings), and special symbols (e.g., +, =).

Example:

```golang
slice[i] = i * (2 + 6)
```

There are 16 non-space characters. After scanning:

| Token | Type |
|---|---|
| slice | identifier |
| [ | left bracket |
| i | identifier |
| ] | right bracket |
| = | assignment |
| i | identifier |
| * | multiply |
| ( | left paren |
| 2 | number |
| + | plus |
| 6 | number |
| ) | right paren |

This example is from "The Self‑Cultivation of a Programmer".

In Go 1.9.2, the scanner tokens are defined in:

```shell
src/cmd/compile/internal/syntax/token.go
```

Example:

```golang
var tokstrings = [...]string{
	// source control
	_EOF: "EOF",

	// names and literals
	_Name:    "name",
	_Literal: "literal",

	// operators and operations
	_Operator: "op",
	_AssignOp: "op=",
	_IncOp:    "opop",
	_Assign:   "=",
	_Define:   ":=",
	_Arrow:    "<-",
	_Star:     "*",

	// delimitors
	_Lparen:    "(",
	_Lbrack:    "[",
	_Lbrace:    "{",
	_Rparen:    ")",
	_Rbrack:    "]",
	_Rbrace:    "}",
	_Comma:     ",",
	_Semi:      ";",
	_Colon:     ":",
	_Dot:       ".",
	_DotDotDot: "...",

	// keywords
	_Break:       "break",
	_Case:        "case",
	_Chan:        "chan",
	_Const:       "const",
	_Continue:    "continue",
	_Default:     "default",
	_Defer:       "defer",
	_Else:        "else",
	_Fallthrough: "fallthrough",
	_For:         "for",
	_Func:        "func",
	_Go:          "go",
	_Goto:        "goto",
	_If:          "if",
	_Import:      "import",
	_Interface:   "interface",
	_Map:         "map",
	_Package:     "package",
	_Range:       "range",
	_Return:      "return",
	_Select:      "select",
	_Struct:      "struct",
	_Switch:      "switch",
	_Type:        "type",
	_Var:         "var",
}
```

The scanner is in:

```shell
src/cmd/compile/internal/syntax/scanner.go
```

The key function is `next`, which reads characters (not bytes; Go uses Unicode) until it forms a token:

```golang
func (s *scanner) next() {
// ......

redo:
	// skip white space
	c := s.getr()
	for c == ' ' || c == '\t' || c == '\n' && !nlsemi || c == '\r' {
		c = s.getr()
	}

	// token start
	s.line, s.col = s.source.line0, s.source.col0

	if isLetter(c) || c >= utf8.RuneSelf && s.isIdentRune(c, true) {
		s.ident()
		return
	}

	switch c {
    // ......

	case '\n':
		s.lit = "newline"
		s.tok = _Semi

	case '0', '1', '2', '3', '4', '5', '6', '7', '8', '9':
		s.number(c)
		
	// ......
	
   default:
		s.tok = 0
		s.error(fmt.Sprintf("invalid character %#U", c))
		goto redo
	return

assignop:
	if c == '=' {
		s.tok = _AssignOp
		return
	}
	s.ungetr()
	s.tok = _Operator
}
```

The logic reads the next character, skips whitespace, then uses a big switch to parse tokens and record line/column. That completes one token.

> The scanner only provides next; lexical analysis is lazy and only happens when the parser requests the next token.

# Syntax analysis
The token sequence is processed into a syntax tree (AST) of expressions.

For example, `slice[i] = i * (2 + 6)` yields:

![syntax tree](../assets/9.png)

The statement is an assignment expression. The left subtree is an array expression; the right subtree is a multiply expression. The multiply expression contains a symbol expression and an add expression; the add expression contains two numbers. Symbols and numbers are leaf nodes.

Syntax analysis catches form errors like missing parentheses or missing operands for `+`.

> Syntax analysis uses a grammar to analyze a token sequence and determine its structure.

# Semantic analysis
After syntax analysis, we still don't know meaning. For example, multiplying two pointers is invalid but syntax analysis won't detect it. Semantic analysis does this.

Compile-time checks are static semantics: type compatibility and conversion. For example, assigning a float to a pointer is a compile error. Runtime errors like divide by zero cannot be detected at compile time.

After semantic analysis, each node is annotated with a type:

![after semantic analysis](../assets/10.png)

The Go compiler checks constants, types, function declarations, assignments, and map key types. Type checking functions are often huge switch/case blocks.

> Type checking is the second phase after lexing/parsing. It traverses the AST to validate types and find errors.

> It may also rewrite the AST to remove dead code and optimize, and to rewrite builtins like make/new. For example, make for slices becomes OMAKESLICE after checking len <= cap.

# Intermediate code generation
Compilation has frontend and backend. The frontend produces platform-independent intermediate code; the backend generates machine code for specific architectures.

Lexing/parsing/semantic analysis are frontend; the next stages are backend.

There are many optimizations. At this stage, we do source-level optimization and convert the AST to intermediate code.

Common intermediate forms: three-address code, P-code. Three-address code looks like:

```shell
x = y op z
```

For example:

```shell
t1 = 2 + 6
t2 = i * t1
slice[i] = t2
```

Since 2+6 is constant, t1 can be optimized away, and t2 can be simplified:

```shell
t1 = i * 8
slice[i] = t1
```

Go uses SSA (Static Single Assignment) as its intermediate representation. Each name is assigned once.

At this stage, the compiler sets architecture-specific parameters like pointer size and register list, which are shared by intermediate code generation and machine code generation.

Before SSA, some AST nodes are rewritten. From "Faith‑Oriented Programming" (compiler theory blog):

![builtin mapping](../assets/11.png)

For example, map access m[i] is rewritten to mapaccess or mapassign.

> Go programs call runtime functions at runtime. Builtins and keywords are implemented jointly by compiler and runtime.

> Intermediate generation converts AST to SSA, and during this process, builtin nodes are rewritten again. The updated AST is processed through multiple passes to produce SSA.

# Target code generation and optimization
Different machines have different word sizes and registers, so machine code differs by architecture.

The final step generates machine code for the target CPU. The optimizer uses better instructions where possible, e.g., shift instead of multiply.

This is deep; application developers only need a basic understanding.

# Linking
Compilation is per file. Files reference global variables and functions defined elsewhere, whose addresses are resolved during linking.

Linking combines object files into an executable. The final binary has segments (data, code, BSS, etc.) loaded into memory at runtime. Segments have different read/write/execute permissions, protecting the program.

For more detail, see "The Self‑Cultivation of a Programmer" and "Computer Systems: A Programmer's Perspective".
