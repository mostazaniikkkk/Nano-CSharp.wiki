# Standard Library

The library is a small subset of .NET's, with the same names and the same
behaviour, chosen for games and embedded scripting. It is written in Nano C#
itself (`crates/nanocs/src/prelude.ncs` and `numerics.ncs`), with a few
methods implemented natively, and it is compiled together with every
program: **only what a program uses ends up in its module**.

| Namespace | Contents | Page |
| --- | --- | --- |
| `System` | `Object`, `String`, the numeric types, `Math`, `MathF`, `Console`, `Random`, `Array`, `Environment`, `GC`, delegates, exceptions | this page, [Strings and Formatting](Strings-and-Formatting) |
| `System.Collections.Generic` | `List<T>`, `Dictionary<TKey, TValue>`, `HashSet<T>`, `Queue<T>`, `Stack<T>`, `KeyValuePair` | [Collections](Collections) |
| `System.Collections` | `IEnumerable`, `IEnumerator` | [Iterators](Iterators-and-Coroutines) |
| `System.Text` | `StringBuilder` | [Strings and Formatting](Strings-and-Formatting#stringbuilder) |
| `System.Numerics` | `Vector2`, `Vector3`, `Vector4`, `Quaternion`, `Matrix4x4` | [System.Numerics](System-Numerics) |
| `System.Diagnostics` | `Stopwatch`, `Debug` | this page |

`System`, `System.Collections` and `System.Collections.Generic` are
imported in every file.

## `Object`

Every type derives from `object`, which has `ToString()` (the class name
by default), `Equals(object)` (reference equality by default),
`GetHashCode()`, and the static `Equals(a, b)` and `ReferenceEquals(a, b)`.
`GetType()` does not exist (there is no reflection); use `is` and `as`.

## Numeric types

Each numeric type has the members you would use from C#:

| Member | Types |
| --- | --- |
| `MinValue`, `MaxValue` | all |
| `ToString()`, `ToString(format)` | all (see [number formats](Strings-and-Formatting#number-formats)) |
| `Parse(string)` | all |
| `TryParse(string, out T)` | `int`, `long`, `float`, `double`, `bool` |
| `CompareTo`, `Equals`, `GetHashCode` | all |
| `Epsilon`, `NaN`, `PositiveInfinity`, `NegativeInfinity`, `IsNaN`, `IsInfinity` | `float`, `double` |

`char` has `IsDigit`, `IsLetter`, `IsLetterOrDigit`, `IsWhiteSpace`,
`IsUpper`, `IsLower`, `IsPunctuation`, `ToUpper` and `ToLower`, for ASCII
characters (`IsLetter` also counts every character above 127 as a
letter). `bool` has `Parse` and `TryParse` (`"true"` / `"false"`, any
case).

```csharp
using System;

class Program
{
    static void Main()
    {
        Console.WriteLine(int.Parse("-12") + long.Parse("5000000000"));
        Console.WriteLine(float.Parse("0.5") + double.Parse("1e3"));
        if (int.TryParse("42x", out int n))
            Console.WriteLine(n);
        else
            Console.WriteLine("not a number: " + n);
        Console.WriteLine(int.MaxValue + " " + byte.MaxValue + " " + float.MaxValue);
        Console.WriteLine(char.IsDigit('7') + " " + char.ToUpper('q'));
    }
}
```

```text
4999999988
1000.5
not a number: 0
2147483647 255 3.4028235E+38
True Q
```

## `Math` and `MathF`

`Math` works on `double` (and has `int`, `long` and `float` overloads of
`Abs`, `Min`, `Max`, `Clamp` and `Sign`); `MathF` works on `float`. Use
`MathF` in game code: on consoles `double` math is done in software.

| | |
| --- | --- |
| Constants | `PI`, `E`, `Tau` |
| Basic | `Abs`, `Min`, `Max`, `Clamp`, `Sign` |
| Powers | `Sqrt`, `Pow`, `Exp`, `Log` (also with a base), `Log10`, `Log2` |
| Trigonometry | `Sin`, `Cos`, `Tan`, `Asin`, `Acos`, `Atan`, `Atan2` |
| Rounding | `Floor`, `Ceiling`, `Truncate`, `Round` (to even, like .NET), `Round(x, digits)` |

```csharp
using System;

class Program
{
    static void Main()
    {
        Console.WriteLine(Math.Round(2.5) + " " + Math.Round(3.5) + " " + Math.Round(1.2345, 2));
        Console.WriteLine(MathF.Sqrt(2f) + " " + MathF.Floor(-1.5f) + " " + Math.Clamp(15, 0, 10));
        float angle = MathF.Atan2(1f, 1f) * 180f / MathF.PI;
        Console.WriteLine(angle);
    }
}
```

```text
2 4 1.23
1.4142135 -2 10
45
```

Where the host has a math library (`std`), the functions use it. On a
console without one, Nano C# has its own implementations: `MathF.Sin` and
`MathF.Cos` use a fast single-precision approximation tuned for games, the
rest are full-precision software routines. The common math functions are
VM instructions, not calls.

## `Console`

`Console.Write` and `Console.WriteLine` take any value (and a format string
with arguments: `Console.WriteLine("{0} of {1}", a, b)`). The text goes to
wherever the host sends it (`Vm::set_print`; standard output by default
where there is one). There is no input.

## `Random`

`new Random()` (seeded from the clock) or `new Random(seed)`, with
`Next()`, `Next(max)`, `Next(min, max)`, `NextSingle()` and `NextDouble()`.
It is a xorshift generator: fast and good enough for games, not the same
sequence as .NET's for the same seed, and not for cryptography.

## `Array`

| Method | |
| --- | --- |
| `Array.Copy(src, dst, length)`, `Array.Copy(src, srcIndex, dst, dstIndex, length)` | copies elements (overlapping ranges are fine) |
| `Array.Clear(a)`, `Array.Clear(a, index, length)` | sets elements to their default |
| `Array.Fill(a, value)` | sets every element |
| `Array.IndexOf(a, value)` | first index of a value, or -1 |
| `Array.Resize(ref a, size)` | a new array with the old elements |
| `Array.Reverse(a)` | reverses in place |
| `Array.Sort(a)`, `Array.Sort(a, comparison)` | sorts in place (quicksort, not stable) |
| `Array.Empty<T>()` | an empty array |

Arrays themselves have `Length`.

## `Environment`, `GC`, `Stopwatch`, `Debug`

| Member | |
| --- | --- |
| `Environment.TickCount` | milliseconds from the host's clock |
| `Environment.NewLine` | `"\n"` |
| `GC.Collect()` | runs the cycle collector now (see [Memory Management](Memory-Management)) |
| `GC.GetTotalMemory(false)` | bytes allocated for script objects |
| `Stopwatch.StartNew()`, `Start`, `Stop`, `Reset`, `Restart`, `IsRunning` | as in .NET |
| `Stopwatch.ElapsedMilliseconds`, `ElapsedTicks` | ticks are microseconds; there is no `Elapsed` `TimeSpan` |
| `Debug.Assert(condition)`, `Debug.Assert(condition, message)` | throws `InvalidOperationException` when false |
| `Debug.Log(message)` | writes a line, like `Console.WriteLine` |

The clock comes from the host (`Vm::set_clock`). Without one it counts from
the first time it is read, using the platform's clock where there is one
(the `std` feature), and stays at 0 where there is none.

## Delegates, events and exceptions

`Action`, `Func`, `Predicate`, `Comparison`, `EventHandler`,
`EventArgs`, `IDisposable`, `IComparable<T>` and `IEquatable<T>` are in
`System`, as in .NET; see [Delegates, Lambdas and
Events](Delegates-Lambdas-and-Events) and [Exceptions](Exceptions) for the
exception classes.

## What is not there

No file system, threads, tasks, reflection, LINQ (`System.Linq`),
`DateTime`, `TimeSpan`, `Guid`, `BitConverter`, `Encoding`, `Convert`,
`Tuple`, regular expressions, globalization (formatting is the invariant
culture) or `Span<T>`. A host adds what its games need as native functions
(see [Native Functions](Native-Functions)).
