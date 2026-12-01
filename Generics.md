# Generics

Classes, structs, interfaces, methods and delegates can be generic, with the
C# syntax and with type argument inference.

```csharp
using System;
using System.Collections.Generic;

class Bullet
{
    public float X;
}

// A pool that reuses objects instead of allocating new ones.
class Pool<T> where T : new()
{
    readonly Stack<T> free = new Stack<T>();
    public static int Created;

    public T Get()
    {
        if (free.Count > 0) return free.Pop();
        Created++;
        return new T();
    }

    public void Return(T item) => free.Push(item);
}

struct Pair<A, B>
{
    public A First;
    public B Second;
    public Pair(A first, B second) { First = first; Second = second; }
}

static class Util
{
    public static T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) >= 0 ? a : b;

    public static List<R> Map<T, R>(List<T> items, Func<T, R> f)
    {
        var result = new List<R>();
        foreach (var x in items) result.Add(f(x));
        return result;
    }
}

class Program
{
    static void Main()
    {
        var pool = new Pool<Bullet>();
        var b = pool.Get();
        pool.Return(b);
        pool.Get();
        Console.WriteLine("created " + Pool<Bullet>.Created);

        var p = new Pair<string, int>("hp", 10);
        Console.WriteLine(p.First + "=" + p.Second);

        Console.WriteLine(Util.Max(3, 9) + " " + Util.Max("pear", "apple") + " " + Util.Max(1.5f, 0.5f));
        var lengths = Util.Map(new List<string> { "a", "abc" }, s => s.Length * 1.5f);
        Console.WriteLine(lengths[1]);
    }
}
```

```text
created 1
hp=10
9 pear 1.5
4.5
```

## How generics are compiled

Generics in Nano C# are **templates**: every combination of type arguments
used by the program is compiled separately (monomorphization), as in C++ or
Rust. The consequences:

- **No run-time cost.** `List<int>` stores plain ints and `Max<float>` is a
  float comparison; nothing is boxed or looked up at run time.
- **Code size grows with the instantiations** you use. A program that uses
  `List<int>`, `List<float>` and `List<Enemy>` has three copies of the
  `List` methods it calls (only the methods it calls).
- **A generic body is checked when it is instantiated.** An error in a
  generic method is reported when some code uses it, with that type
  argument, and an operation is valid if it is valid for the type it is used
  with.
- **`where` constraints are accepted but not enforced.** `where T : new()`
  is not needed for `new T()`, and `where T : IComparable<T>` is not needed
  to call `CompareTo`: what matters is that the actual type has it.
- Static fields are separate per instantiation (`Pool<Bullet>.Created` and
  `Pool<Arrow>.Created` are two fields), as in C#.

## Inference

Type arguments of a method are inferred from the arguments, including from
the return type of a lambda (`Util.Map(list, s => s.Length)` gives
`List<int>`). When inference fails, give them explicitly:
`Util.Max<float>(1, 2.5f)`.

## `default(T)` and comparisons

`default(T)` (or `default`) is the default of the actual type: `0`, `null`,
a zeroed struct. `EqualityComparer<T>` does not exist; to compare two
values of type `T` use `Equals` (`a.Equals(b)`), which works for every type
without boxing.

## Limits

- Generic virtual methods (a virtual or interface method with its own type
  parameters) are not supported. Generic methods in classes, and virtual
  methods of generic classes, are fine.
- Types nested inside generic types are not supported.
- Variance (`in` / `out` on type parameters) is accepted and ignored.
- `typeof(T)` and other reflection do not exist.
