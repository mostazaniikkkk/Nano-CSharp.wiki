# Types and Values

Nano C# is statically typed: every variable, field, parameter and
expression has a type known at compile time, exactly as in C#.

## Built-in types

| Type | .NET name | Size | Range / notes |
| --- | --- | --- | --- |
| `bool` | `System.Boolean` | | `true`, `false` |
| `byte` | `System.Byte` | 8 bits | 0 to 255 |
| `sbyte` | `System.SByte` | 8 bits | -128 to 127 |
| `short` | `System.Int16` | 16 bits | -32,768 to 32,767 |
| `ushort` | `System.UInt16` | 16 bits | 0 to 65,535 |
| `char` | `System.Char` | 16 bits | a UTF-16 code unit, `'A'`, `'\n'`, `'\u00e9'` |
| `int` | `System.Int32` | 32 bits | -2,147,483,648 to 2,147,483,647 |
| `uint` | `System.UInt32` | 32 bits | 0 to 4,294,967,295 |
| `long` | `System.Int64` | 64 bits | ±9.2 × 10<sup>18</sup> |
| `float` | `System.Single` | 32 bits | IEEE 754 single precision (see [consoles](Consoles-and-PlayStation-2#floating-point)) |
| `double` | `System.Double` | 64 bits | IEEE 754 double precision |
| `string` | `System.String` | reference | immutable UTF-8 text |
| `object` | `System.Object` | reference | the base of every type |

`ulong`, `decimal`, `nint` and `nuint` do not exist. Use `float` for game
math: on consoles of the PlayStation 2 era `long` and `double` are computed
in software (correctly, but around ten times slower), and
`ncsc --warn-64bit` points out every place they are used.

Beyond these there are arrays, and the types you declare:
[classes](Classes) and [interfaces](Interfaces) (reference types),
[structs](Structs) and [enums](Enums) (value types), and
[delegates](Delegates-Lambdas-and-Events).

## Literals

```csharp
int dec = 1_000_000;          // digit separators
int hex = 0xFF;
int bin = 0b1010;
uint u = 4000000000u;
long big = 5_000_000_000L;
float f = 2.5f;               // float literals need the f suffix
double d = 2.5;               // a plain real literal is a double
double e = 1e-3;
char c = 'x';
char tab = '\t';
string s = "line\n";
string path = @"C:\games\save";  // verbatim string: no escapes, "" for a quote
string name = "Ana";
string msg = $"Hello, {name}!";  // interpolated string
bool yes = true;
object nothing = null;
```

As in C#, `float f = 2.5;` is a compile error (a `double` does not convert
implicitly to `float`):

<!-- error: cannot implicitly convert type 'double' to 'float' -->
```csharp
float speed = 6.0;
```

## Variables

```csharp
int lives = 3;
var name = "player";      // the type comes from the initializer: string
const int MaxLives = 5;   // a compile-time constant
int a = 1, b = 2;
```

A local must be assigned before it is read. Fields, array elements and
`default(T)` start at the type's default value: `0`, `false`, `'\0'`,
`null`, or a struct with every field at its default.

```csharp
int zero = default;
string none = default(string);
```

## Conversions

Implicit conversions are the widening ones of C#: from a smaller integer to a
larger one, from any integer to `float` or `double`, from `float` to
`double`, from `char` to `int`, from a class to its base classes and
interfaces, and from any type to `object`.

Everything else needs a cast:

```csharp
using System;

class Program
{
    static void Main()
    {
        double d = 3.99;
        int i = (int)d;               // truncates toward zero
        Console.WriteLine(i);
        Console.WriteLine((int)-3.99f);
        Console.WriteLine((byte)300);  // keeps the low 8 bits
        Console.WriteLine((char)('a' + 1));
        long l = 1L << 40;
        Console.WriteLine((int)l);
    }
}
```

```text
3
-3
44
b
0
```

Integer arithmetic is always unchecked: it wraps around on overflow, as C#
does by default. `checked` is not supported; `unchecked` is accepted and
changes nothing.

```csharp
using System;

class Program
{
    static void Main()
    {
        int x = int.MaxValue;
        x++;
        Console.WriteLine(x);
        Console.WriteLine(7 / 2);
        Console.WriteLine(-7 / 2);
        Console.WriteLine(-7 % 3);
        Console.WriteLine(7 / 2f);
    }
}
```

```text
-2147483648
3
-3
-1
3.5
```

Division of an integer by zero throws `DivideByZeroException`; floating
point division by zero gives an infinity (on hardware that has them).

## Value types and reference types

Value types (the numeric types, `bool`, `char`, enums and structs) are
copied on assignment. Reference types (classes, interfaces, arrays,
strings, delegates) are shared:

```csharp
using System;

struct Point { public int X; }
class Box { public int X; }

class Program
{
    static void Main()
    {
        var p = new Point { X = 1 };
        var q = p;      // a copy
        q.X = 2;
        var a = new Box { X = 1 };
        var b = a;      // the same object
        b.X = 2;
        Console.WriteLine(p.X + " " + a.X);
    }
}
```

```text
1 2
```

## Boxing

A value type converted to `object` is boxed, and unboxed with a cast:

```csharp
using System;

class Program
{
    static void Main()
    {
        object o = 42;
        int n = (int)o;
        Console.WriteLine(n + 1);
        Console.WriteLine(o is int);
        Console.WriteLine(o.Equals(42));
        try
        {
            string s = (string)o;
        }
        catch (InvalidCastException e)
        {
            Console.WriteLine(e.Message);
        }
    }
}
```

```text
43
True
True
Specified cast is not valid.
```

Boxing allocates. Generic code (`List<int>`) never boxes: see
[Generics](Generics). A struct cannot be converted to an interface type
(that would be boxing to an interface); use a generic method constrained to
the interface instead.

Nullable value types (`int?`) are not supported.

## Strings

`string` is an immutable reference type with value equality: `==` compares
the text. Strings are stored as UTF-8, so `Length` and the indexer `s[i]`
count bytes: they agree with C# for ASCII text, and differ for other
characters.

```csharp
using System;

class Program
{
    static void Main()
    {
        string s = "Hello";
        Console.WriteLine(s.Length + " " + s[1] + " " + (s == "Hel" + "lo"));
        Console.WriteLine("héllo".Length);
        foreach (char c in "abc")
            Console.Write((char)(c - 32));
        Console.WriteLine();
    }
}
```

```text
5 e True
6
ABC
```

`+` concatenates a string with anything; `null` becomes the empty string.
See [Strings and Formatting](Strings-and-Formatting) for the methods,
interpolation and number formats.

## Arrays

```csharp
using System;

class Program
{
    static void Main()
    {
        int[] a = new int[3];             // zeroed
        int[] b = { 3, 1, 2 };
        var c = new[] { 1.5f, 2.5f };     // float[]
        string[] names = new string[] { "x", "y" };
        int[][] grid = new int[2][];      // jagged
        grid[0] = new int[] { 1, 2 };
        grid[1] = new int[3];

        Array.Sort(b);
        Console.WriteLine(string.Join(",", b) + " " + c.Length + " " + grid[1].Length);
        Console.WriteLine(a[0] + names[1]);
    }
}
```

```text
1,2,3 2 3
0y
```

Arrays have a fixed `Length`; indexing outside it throws
`IndexOutOfRangeException`. Arrays of structs store the structs inline, so
`points[i].X = 1;` changes the element in place. Multidimensional arrays
(`int[,]`) are not supported: use jagged arrays or a flat array with an
index computation. The `System.Array` class has `Copy`, `Clear`, `Fill`,
`IndexOf`, `Resize`, `Reverse`, `Sort` and `Empty` (see
[Standard Library](Standard-Library#array)).
