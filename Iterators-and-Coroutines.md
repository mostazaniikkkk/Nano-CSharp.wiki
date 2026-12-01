# Iterators and Coroutines

A method that returns `IEnumerable`, `IEnumerable<T>`, `IEnumerator` or
`IEnumerator<T>` and contains `yield return` is an iterator: calling it
creates a suspended object that runs a little further each time it is
advanced.

## Iterators

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static IEnumerable<int> Range(int start, int count)
    {
        for (int i = 0; i < count; i++)
            yield return start + i;
    }

    static IEnumerable<int> Fibonacci()
    {
        int a = 0, b = 1;
        while (true)
        {
            yield return a;
            int t = a + b;
            a = b;
            b = t;
        }
    }

    static IEnumerable<string> Words(string text)
    {
        foreach (var w in text.Split(' '))
        {
            if (w == "stop") yield break;
            yield return w;
        }
    }

    static void Main()
    {
        foreach (int i in Range(5, 3)) Console.Write(i + " ");
        Console.WriteLine();

        var fib = Fibonacci().GetEnumerator();
        for (int i = 0; i < 8 && fib.MoveNext(); i++) Console.Write(fib.Current + " ");
        Console.WriteLine();

        Console.WriteLine(string.Join("|", new List<string>(Words("go left stop right"))));
    }
}
```

```text
5 6 7 
0 1 1 2 3 5 8 13 
go|left
```

- `yield return x;` produces a value and suspends; `yield break;` ends.
- The iterator can use loops, `try` / `finally`, `foreach` over other
  iterators, locals and parameters; they are kept between steps.
- A class implements `IEnumerable<T>` by writing `GetEnumerator()` as an
  iterator, and then works with `foreach`:

```csharp
using System;
using System.Collections.Generic;

class Inventory : IEnumerable<string>
{
    List<string> items = new List<string> { "sword", "shield" };

    public IEnumerator<string> GetEnumerator()
    {
        foreach (var it in items)
            yield return it.ToUpper();
    }
}

class Program
{
    static void Main()
    {
        foreach (var name in new Inventory())
            Console.WriteLine(name);
    }
}
```

```text
SWORD
SHIELD
```

`IEnumerator<T>` has no `Reset()` (on iterators it would throw in C#).

## Coroutines

Iterators are also coroutines, the way Unity uses them: a method that
returns `IEnumerator` describes a behaviour that spreads over several
frames, and `yield return` hands control back to the engine until the next
step. What is yielded tells the engine when to continue.

<!-- compile-only -->
```csharp
using System;
using System.Collections;

namespace Engine
{
    public class WaitForSeconds
    {
        public float Seconds;
        public WaitForSeconds(float seconds) { Seconds = seconds; }
    }

    public static class Host
    {
        public static extern void StartCoroutine(IEnumerator routine);
        public static extern void Log(string message);
    }
}

namespace Game
{
    using Engine;

    class Door
    {
        public float Height;

        public IEnumerator Open()
        {
            Host.Log("opening");
            while (Height < 2f)
            {
                Height += 0.5f;
                yield return null;                   // continue next frame
            }
            yield return new WaitForSeconds(3f);     // stay open for 3 seconds
            Height = 0f;
            Host.Log("closed");
        }

        public void Use() => Host.StartCoroutine(Open());
    }

    class Program
    {
        static void Main() => new Door().Use();
    }
}
```

The script only describes the coroutine; the host keeps the iterator object
alive and advances it:

1. The native behind `StartCoroutine` pins the iterator (a handle that
   keeps it alive) and adds it to a list.
2. Every frame, the host calls `resume` on each coroutine that is not
   waiting. `resume` runs it until its next `yield` and says whether it
   yielded or finished.
3. After a yield, `push_current` gives the yielded value; the host looks at
   its class (`WaitForSeconds`) and fields to decide when to resume it.
4. When it finishes, the host unpins it.

[Engine Integration](Engine-Integration#coroutines) shows that loop in Rust
and in C, and the example engine (`crates/nanocs/examples/engine.rs`) runs
it.

## Cost

An iterator is one heap object holding its locals; each step is a resume of
that frame, about as cheap as a method call. There is no garbage per step
unless the iterator yields new objects (`yield return null` allocates
nothing; cache `WaitForSeconds` objects in a field if you yield them often).
