---
weight: 521
title: "What Is Reflection"
slug: /what
---

Wikipedia defines reflection as:

> In computer science, reflection is the ability of a program to examine, inspect, and modify its own structure and behavior at runtime. Metaphorically, reflection is when a program can "observe" and modify its own behavior while running.

Does that mean without reflection you cannot access, inspect, or modify a program's state and behavior at runtime?

To answer this, we must understand what it means to access, inspect, and modify its own state and behavior. The essence is: the program can discover the type information and memory layout of an object at runtime. Can you do this without reflection? In principle yes, using assembly and dealing with low-level details directly. But in high-level languages, you generally cannot. You need reflection.

Reflection models differ across languages; some languages do not support reflection. "The Go Programming Language" defines reflection as:

> Go provides a mechanism to update variables and inspect their values at runtime, and to call their methods, without knowing their concrete types at compile time. This is called reflection.
