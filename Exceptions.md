# Exceptions

Errors are exceptions, as in C#: thrown with `throw`, caught with
`try` / `catch`, with cleanup in `finally`. Run-time errors of the VM are
exceptions too, so a script can recover from them.

```csharp
using System;

class SaveError : Exception
{
    public int Slot;
    public SaveError(string message, int slot) : base(message) { Slot = slot; }
}

class Program
{
    static void Save(int slot)
    {
        if (slot < 0 || slot > 2)
            throw new ArgumentOutOfRangeException("slot");
        if (slot == 2)
            throw new SaveError("memory card full", slot);
        Console.WriteLine("saved " + slot);
    }

    static void Main()
    {
        for (int slot = 1; slot <= 3; slot++)
        {
            try
            {
                Save(slot);
            }
            catch (SaveError e)
            {
                Console.WriteLine("slot " + e.Slot + ": " + e.Message);
            }
            catch (ArgumentException e)
            {
                Console.WriteLine(e.Message);
            }
            finally
            {
                Console.WriteLine("done " + slot);
            }
        }
    }
}
```

```text
saved 1
done 1
slot 2: memory card full
done 2
Specified argument was out of the range of valid values. (Parameter 'slot')
done 3
```

## The rules

- `catch (T e)` catches `T` and the classes derived from it; the first
  matching clause wins. `catch (T)` catches without a variable, and `catch`
  alone catches everything.
- `throw;` inside a `catch` rethrows the exception being handled.
- `finally` always runs: when the block ends normally, on `return`,
  `break` or `continue`, and when an exception passes through.
- Exceptions must derive from `System.Exception`. Give your own exception
  classes a constructor that calls `base(message)`.
- `e.Message`, `e.InnerException` and `e.StackTrace` are available;
  `e.ToString()` is `"Class: message"`.
- An exception that nothing catches ends the call the host made, and the
  host receives it as an error with the class, the message and the stack
  trace (see [Embedding in Rust](Embedding-in-Rust#errors)).

Exception filters (`catch (E e) when (...)`) are not supported.

## Exceptions thrown by the VM

| Exception | When |
| --- | --- |
| `NullReferenceException` | using a member of `null`, calling a `null` delegate |
| `IndexOutOfRangeException` | an array or string index outside `0 .. Length - 1` |
| `ArgumentOutOfRangeException` | a bad index or count given to a library method (`List<T>`, `Substring`...) |
| `InvalidCastException` | a cast to a type the object does not have, unboxing to the wrong type |
| `DivideByZeroException` | integer division or remainder by zero |
| `StackOverflowException` | the call depth reaches `Config::max_frames` (200 by default) or the stacks are full |
| `OutOfMemoryException` | the heap limit set by the host is reached, or the allocator fails |
| `KeyNotFoundException` | reading a missing key of a `Dictionary` |
| `InvalidOperationException` | `Pop` / `Dequeue` / `Peek` of an empty `Stack` / `Queue` |
| `FormatException` | `int.Parse` and the others on text that is not a number |

Unlike .NET, `StackOverflowException` and `OutOfMemoryException` can be
caught: running out of stack in a script must not take the game down.

```csharp
using System;

class Program
{
    static int Depth(int n) => Depth(n + 1) + 1;

    static void Main()
    {
        try
        {
            Depth(0);
        }
        catch (StackOverflowException)
        {
            Console.WriteLine("too deep, recovered");
        }
        int[] a = null;
        try
        {
            Console.WriteLine(a.Length);
        }
        catch (NullReferenceException e)
        {
            Console.WriteLine(e.Message);
        }
    }
}
```

```text
too deep, recovered
Object reference not set to an instance of an object.
```

## Library exception classes

`Exception`, `ArgumentException`, `ArgumentNullException`,
`ArgumentOutOfRangeException`, `ArithmeticException`,
`DivideByZeroException`, `OverflowException`, `FormatException`,
`IndexOutOfRangeException`, `InvalidCastException`,
`InvalidOperationException`, `KeyNotFoundException`,
`NotImplementedException`, `NotSupportedException`,
`NullReferenceException`, `OutOfMemoryException`,
`StackOverflowException`. Their default messages are those of .NET.

## Natives

A native function throws a script exception with `ctx.throw(message)`
(an `InvalidOperationException`) or `ctx.throw_class(class, message)`, and
the script can catch it like any other. See [Native Functions](Native-Functions).

## Cost

`try` costs nothing until something is thrown: handlers are found from a
table when an exception is raised. Throwing walks the frames to find a
handler and builds the stack trace, so do not use exceptions for ordinary
control flow in code that runs every frame.

Small methods are inlined by the compiler, and an inlined method has no
frame of its own in a stack trace: the line shown is that of the call. Use
`ncsc --no-inline` (or `Options::no_inline`) while debugging if you need
every frame.
