---
weight: 308
title: "How Interface Conversion Works"
slug: /convert
---

From the `iface` source, it contains interface type `interfacetype` and concrete type `_type`. Both are members of `itab`, so creating an `itab` requires both interface and concrete types.

> <interface type, concrete type> -> itab

To decide whether a type satisfies an interface, Go matches the method set of the type against the methods required by the interface. If the type's method set contains all interface methods, the type implements the interface.

If a type has m methods and the interface has n methods, a naive check is O(mn). Go sorts method sets by name, so the actual complexity is O(m+n).

Now let's see how one interface converts to another (it must be type-compatible).

Example:

```golang
package main

import "fmt"

type coder interface {
	code()
	run()
}

type runner interface {
	run()
}

type Gopher struct {
	language string
}

func (g Gopher) code() {
	return
}

func (g Gopher) run() {
	return
}

func main() {
	var c coder = Gopher{}

	var r runner
	r = c
	fmt.Println(c, r)
}
```

We define two interfaces, `coder` and `runner`. `Gopher` implements both methods. In main, `c` is a `coder` holding a `Gopher`, then we assign `c` to `r`. This works because `c` includes `run()`.

Disassemble:

```shell
go tool compile -S ./src/main.go
```

The assignment `r = c` calls `runtime.convI2I(SB)`, converting one interface to another. Source:

```golang
func convI2I(inter *interfacetype, i iface) (r iface) {
	tab := i.tab
	if tab == nil {
		return
	}
	if tab.inter == inter {
		r.tab = tab
		r.data = i.data
		return
	}
	r.tab = getitab(inter, tab._type, false)
	r.data = i.data
	return
}
```

This is simple. `inter` is the target interface type, `i` is the source interface with concrete value, `r` is the new interface. An `iface` is just `tab` and `data`, so convI2I just needs to find those.

`tab` is made from `interfacetype` and `_type`. The key line is:

```golang
r.tab = getitab(inter, tab._type, false)
```

So `getitab` is key. Relevant parts:

```golang
func getitab(inter *interfacetype, typ *_type, canfail bool) *itab {
	// ......

    // compute hash
	h := itabhash(inter, typ)

	// look twice - once without lock, once with.
	// common case will be no lock contention.
	var m *itab
	var locked int
	for locked = 0; locked < 2; locked++ {
		if locked != 0 {
			lock(&ifaceLock)
        }
        
        // traverse a hash slot
		for m = (*itab)(atomic.Loadp(unsafe.Pointer(&hash[h]))); m != nil; m = m.link {

            // found existing itab
			if m.inter == inter && m._type == typ {
                // ......
                
				if locked != 0 {
					unlock(&ifaceLock)
				}
				return m
			}
		}
	}

    // not found, create new itab
	m = (*itab)(persistentalloc(unsafe.Sizeof(itab{})+uintptr(len(inter.mhdr)-1)*sys.PtrSize, 0, &memstats.other_sys))
	m.inter = inter
    m._type = typ
    
    // add to global hash
	additab(m, true, canfail)
	unlock(&ifaceLock)
	if m.bad {
		return nil
	}
	return m
}
```

Summary: `getitab` looks up the itab in a global hash table. If found, return it. Otherwise, create a new itab, insert into the hash table, and return it. The double lookup (no lock, then with lock) avoids contention.

Now `additab`:

```golang
// check whether _type satisfies interface and build itab, then add to hash
func additab(m *itab, locked, canfail bool) {
	inter := m.inter
	typ := m._type
	x := typ.uncommon()

	// both inter and typ methods sorted by name
	// so loop is O(ni+nt), not O(ni*nt)
	ni := len(inter.mhdr)
	nt := int(x.mcount)
	xmhdr := (*[1 << 16]method)(add(unsafe.Pointer(x), uintptr(x.moff)))[:nt:nt]
	j := 0
	for k := 0; k < ni; k++ {
		i := &inter.mhdr[k]
		itype := inter.typ.typeOff(i.ityp)
		name := inter.typ.nameOff(i.name)
		iname := name.name()
		ipkg := name.pkgPath()
		if ipkg == "" {
			ipkg = inter.pkgpath.name()
		}
		for ; j < nt; j++ {
			t := &xmhdr[j]
            tname := typ.nameOff(t.name)
            // check method name
			if typ.typeOff(t.mtyp) == itype && tname.name() == iname {
				pkgPath := tname.pkgPath()
				if pkgPath == "" {
					pkgPath = typ.nameOff(x.pkgpath).name()
				}
				if tname.isExported() || pkgPath == ipkg {
					if m != nil {
                        // store method function pointer in itab.fun
						ifn := typ.textOff(t.ifn)
						*(*unsafe.Pointer)(add(unsafe.Pointer(&m.fun[0]), uintptr(k)*sys.PtrSize)) = ifn
					}
					goto nextimethod
				}
			}
		}
        // ......
        
		m.bad = true
		break
	nextimethod:
	}
	if !locked {
		throw("invalid itab locking")
    }

    // compute hash
    h := itabhash(inter, typ)
    // insert into hash chain
	m.link = hash[h]
	m.inhash = true
	atomicstorep(unsafe.Pointer(&hash[h]), unsafe.Pointer(m))
}
```

`additab` checks whether `_type` implements `interfacetype` by matching method sets. There is a nested loop, but because method lists are sorted, it runs in O(ni+nt). It uses a trick: the inner index `j` does not reset, so it scans both lists in order.

Hash calculation is simple:

```golang
func itabhash(inter *interfacetype, typ *_type) uint32 {
	h := inter.typ.hash
	h += 17 * typ.hash
	return h % hashSize
}
```

`hashSize` is 1009.

More generally, when assigning a concrete type to an interface, the compiler calls conv functions:

> 1. concrete -> empty interface: copy _type; allocate memory with mallocgc; copy value; data points to new memory.
> 2. concrete -> non-empty interface: tab is prebuilt by compiler; new iface.tab points to it; allocate memory and copy value; data points to new memory.
> 3. interface -> interface: itab is obtained via getitab. It is created once and then cached in the hash table.

# References
[Interface assignment, reflection] http://wudaijun.com/2018/01/go-interface-implement/

[itab] http://legendtkl.com/2017/07/01/golang-interface-implement/

[Comparison with C++] https://www.jianshu.com/p/b38b1719636e

[itab principle] https://ninokop.github.io/2017/10/29/Go-%E6%96%B9%E6%B3%95%E8%B0%83%E7%94%A8%E4%B8%8E%E6%8E%A5%E5%8F%A3/

[getitab explanation] https://www.twblogs.net/a/5c245d59bd9eee16b3db561d
