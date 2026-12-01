# Memory Management

Nano C# manages memory for you, like C#, but with a different technique:
**reference counting**, plus a **cycle collector** for the cases reference
counting cannot handle. There is no tracing garbage collector and no
collection pause you did not ask for.

## What gets allocated

| Allocates | Does not allocate |
| --- | --- |
| `new` of a class, arrays, strings built at run time | numbers, `bool`, `char`, enums |
| boxing a value to `object` | structs (`Vector3`, your own): they live in registers and inside objects |
| lambdas that capture variables (an environment object), delegates | calling methods, virtual or not |
| iterator objects | `foreach` over arrays and `List<T>` |
| `List<T>` growing, `Dictionary` growing | string literals (stored once in the module) |

In code that runs every frame, keep allocation for real objects: reuse
lists (`Clear()` keeps their capacity), cache delegates and
`WaitForSeconds` objects in fields, and use structs for small values.

## Reference counting

Every object counts the references to it, and is freed the moment the count
drops to zero: when the last variable holding it is overwritten or its
method returns, when the list holding it is cleared. (A local that goes out
of scope inside a method may keep its object until the register is reused
or the method returns.) Freeing is immediate and
spread evenly over the frame, so there are no spikes.

```csharp
using System;

class Texture : IDisposable
{
    string name;
    public Texture(string name) { this.name = name; }
    public void Dispose() { Console.WriteLine("unload " + name); }
}

class Program
{
    static void Main()
    {
        long before = GC.GetTotalMemory(false);
        for (int i = 0; i < 1000; i++)
        {
            var temp = new int[100];   // the previous array is freed here
        }
        // 1000 arrays were created; only the last one (400 bytes of ints
        // and a 16-byte header) is still alive, until Main returns.
        Console.WriteLine(GC.GetTotalMemory(false) - before);

        using (var t = new Texture("hero.png"))
        {
            // use t
        }
    }
}
```

```text
416
unload hero.png
```

There are no finalizers or destructors: an object that owns something
outside the script (a texture, a sound) should implement `IDisposable`, and
the `using` statement calls `Dispose`.

## Cycles

Reference counting alone never frees objects that point to each other (a
parent that holds its children, each child holding its parent). Nano C#
has a cycle collector for them:

- The compiler proves which classes can never be part of a cycle: it looks
  at the types of every field of every class in the program (and at the
  classes derived from them), and marks a class acyclic when no chain of
  fields can lead from its objects back to an object of the same kind.
  Strings, arrays of numbers and classes whose fields are numbers, strings
  or other acyclic classes are acyclic; a field typed `object`, a delegate
  or an interface that a cyclic class implements is not. Acyclic objects
  are ignored by the collector entirely. In a typical game that is
  most objects. `ncsc info` marks those classes as `acyclic`.
- Objects of the other classes become *candidates* when a reference to
  them is dropped without freeing them. When enough candidates pile up
  (512 by default, adapting to how many turn out to be garbage), the
  collector runs on them, using trial deletion (Bacon and Rajan's
  algorithm): it only looks at the candidates and what they reach, never at
  the whole heap.
- The host can run it when it suits it (between levels, during a loading
  screen) with `Vm::collect` / `nc_collect`, and a script with
  `GC.Collect()`. The host can also turn the automatic runs off
  (`Config::auto_collect`).

```csharp
using System;

class Node
{
    public Node Parent;
    public Node Child;
}

class Program
{
    static void Main()
    {
        long before = GC.GetTotalMemory(false);
        for (int i = 0; i < 100; i++)
        {
            var parent = new Node();
            parent.Child = new Node { Parent = parent };   // a cycle
        }
        GC.Collect();
        Console.WriteLine(GC.GetTotalMemory(false) - before <= 64);
    }
}
```

```text
True
```

To avoid creating work for the collector, break cycles yourself when you
know an object is done (`child.Parent = null;`), or keep back references as
indices or handles instead of object references.

## The heap

- Small objects (up to 128 bytes) come from size-class free lists carved
  out of 4 KB blocks: allocating and freeing them is a few instructions.
  Larger ones go to the allocator.
- The host can give the VM its own allocator (`Config::allocator` in Rust,
  `nc_config.alloc` in C, `lua_Alloc` style) and a limit
  (`Config::heap_limit`): past the limit, allocation throws
  `OutOfMemoryException` in the script instead of failing.
- The heap grows as needed; there is no fixed size to reserve up front.
- `GC.GetTotalMemory(false)` (script) and `Vm::memory_used()` (host) give
  the bytes currently allocated for script objects.

## The stacks

Besides the heap, a VM allocates its stacks once, when it is created: by
default 1024 reference slots (4 KB on a 32-bit console), 2048 value slots
(16 KB) and 200 call frames (3 KB). They are set in `Config` and limit how
deep calls can go; running out throws `StackOverflowException`.

## Closing a VM

`Vm::close()` (or dropping the VM, or `nc_close`) frees everything,
including cycles, and returns the number of objects that were still alive.
It is always 0 unless the VM has a bug, and the tests check it.
