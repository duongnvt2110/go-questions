---
weight: 310
title: "How Go Interfaces Differ from C++ Interfaces"
slug: /compare-to-cpp
---

An interface defines a contract: it describes behavior and capabilities without implementation.

In C++, interfaces are implemented with abstract classes. If a class has at least one pure virtual function, it is abstract. A pure virtual function uses `= 0` in its declaration. For example:

```C++
class Shape
{
   public:
      // pure virtual function
      virtual double getArea() = 0;
   private:
      string name;      // name
};
```

The purpose of an abstract class is to provide a base class for inheritance. It cannot be instantiated; it can only be used as an interface.

A derived class must explicitly declare that it inherits from the base class and must implement all pure virtual functions.

C++ interfaces are "intrusive"; Go uses a "non-intrusive" approach. Go does not require explicit declaration: if a type implements the methods, the compiler recognizes it.

This difference in definition leads to different implementations. C++ uses vtables to dispatch from base class to derived class. Go uses the `fun` field in `itab` to call concrete methods through an interface. C++ vtables are generated at compile time; Go's `itab.fun` is generated at runtime. The reason is that Go types can accidentally implement many interfaces, so it does not generate an `itab` for every interface a type might match. This is a side effect of non-intrusive interfaces. In C++, this does not happen because inheritance must be explicit.

# References
[Comparison with C++] https://www.jianshu.com/p/b38b1719636e
