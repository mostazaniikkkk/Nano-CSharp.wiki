# Statements

## Blocks and declarations

A block `{ ... }` is a scope: variables declared in it are not visible
outside. Unlike C#, a nested block may declare a local with the same name as
one outside it (the inner one hides the outer one); C# reports that as an
error, so valid C# code is never affected.

```csharp
int score = 0;
var name = "p1";
const float Gravity = -9.8f;
```

## `if`

```csharp
using System;

class Program
{
    static void Main()
    {
        int hp = 15;
        if (hp <= 0)
            Console.WriteLine("dead");
        else if (hp < 20)
            Console.WriteLine("hurt");
        else
            Console.WriteLine("fine");
    }
}
```

```text
hurt
```

## `switch`

`switch` works on integers, `char`, enums and strings. Each section ends
with `break`, `return`, `throw` or `continue`; several labels can share a
section. A section that does not end with one of those falls through to the
next instead of being a compile error, so be careful with code that is not
valid C#.

```csharp
using System;

enum State { Idle, Walk, Run, Jump }

class Program
{
    static string Describe(State s)
    {
        switch (s)
        {
            case State.Idle:
                return "standing";
            case State.Walk:
            case State.Run:
                return "moving";
            default:
                return "in the air";
        }
    }

    static void Main()
    {
        Console.WriteLine(Describe(State.Run));
        string cmd = "save";
        switch (cmd)
        {
            case "load": Console.WriteLine("loading"); break;
            case "save": Console.WriteLine("saving"); break;
            default: Console.WriteLine("?"); break;
        }
    }
}
```

```text
moving
saving
```

`goto case`, `goto default`, `case` patterns (`case int n:`) and `when`
guards are not supported.

## Loops

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        for (int i = 0; i < 3; i++)
            Console.Write(i);
        Console.WriteLine();

        int n = 0;
        while (n < 3)
            n++;
        do
        {
            n--;
        } while (n > 1);
        Console.WriteLine(n);

        var names = new List<string> { "a", "b", "c" };
        foreach (var s in names)
        {
            if (s == "b") continue;
            Console.Write(s);
        }
        Console.WriteLine();

        for (int i = 0; ; i++)
        {
            if (i * i > 10) break;
            Console.Write(i);
        }
        Console.WriteLine();
    }
}
```

```text
012
1
ac
0123
```

`foreach` works on arrays, strings (bytes, as `char`), and anything with a
`GetEnumerator()` method: every collection of the library, your own
classes implementing `IEnumerable<T>`, and iterator methods (see
[Iterators and Coroutines](Iterators-and-Coroutines)). On arrays and
`List<T>` it compiles to an indexed loop with no enumerator object.

Changing a `List<T>` while a `foreach` walks it is not detected (C# throws
`InvalidOperationException`); iterate over a copy, or use a `for` loop.
`foreach` does not call `Dispose` on the enumerator.

## Jumps

`break`, `continue`, `return` and `throw` work as in C#. `goto` and labels
are not supported.

## `using`

The `using` statement calls `Dispose` at the end of the block, even when an
exception leaves it:

```csharp
using System;

class Section : IDisposable
{
    string name;
    public Section(string name) { this.name = name; Console.WriteLine("begin " + name); }
    public void Dispose() { Console.WriteLine("end " + name); }
}

class Program
{
    static void Main()
    {
        using (var s = new Section("render"))
        {
            Console.WriteLine("drawing");
        }
    }
}
```

```text
begin render
drawing
end render
```

`using` declarations (`using var s = ...;` without a block) are not
supported.

## Exceptions

`try`, `catch`, `finally` and `throw` are described in
[Exceptions](Exceptions).

## Not supported

`lock`, `fixed`, `unsafe`, `checked`, `yield` outside iterators, local
functions, and `goto` are compile errors.
