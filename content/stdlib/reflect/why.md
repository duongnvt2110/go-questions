---
weight: 522
title: "When You Need Reflection"
slug: /why
---

Common scenarios for reflection:

1. You cannot determine which function to call via an interface, and must decide based on runtime input.
2. You cannot determine the parameter types at compile time and must handle arbitrary objects at runtime.

[Follow-up 1] Why is reflection not recommended?

1. Reflection-heavy code is often hard to read. Readability is an important metric in software engineering.
2. Go is statically typed, and the compiler can catch type errors early. Reflection code bypasses that, so errors may surface only at runtime and often as panics.
3. Reflection has a significant performance cost, often 1-2 orders of magnitude slower than normal code. Avoid it in performance-critical paths.
