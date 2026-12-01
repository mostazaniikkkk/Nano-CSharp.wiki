# Strings and Formatting

`string` is immutable, compared by value with `==`, and stored as UTF-8.
`Length` and the indexer `s[i]` count bytes, so they match C# for ASCII
text (identifiers, numbers, most game text in English) and differ for other
characters. String literals are stored once in the module and cost nothing
at run time; strings built at run time are heap objects.

## Members

| Member | |
| --- | --- |
| `Length`, `s[i]` | length and byte at an index |
| `string.Empty`, `string.IsNullOrEmpty(s)`, `string.IsNullOrWhiteSpace(s)` | |
| `Substring(start)`, `Substring(start, length)` | |
| `IndexOf(string or char)`, `IndexOf(value, start)`, `LastIndexOf(string or char)` | -1 when not found |
| `Contains(string or char)`, `StartsWith(s)`, `EndsWith(s)` | ordinal |
| `ToUpper()`, `ToLower()` | every alphabet with the `unicode` feature, ASCII only without it |
| `Trim()`, `TrimStart()`, `TrimEnd()` | white space |
| `Replace(string, string)`, `Replace(char, char)` | |
| `Split(char)`, `Split(string)` | empty parts are kept |
| `PadLeft(width)`, `PadLeft(width, char)`, `PadRight(...)` | |
| `Insert(index, s)`, `Remove(start)`, `Remove(start, count)` | |
| `ToCharArray()`, `new string(char[])`, `new string(char, count)` | |
| `string.Concat(...)`, `string.Join(separator, values)` | `Join` takes a `string[]`, any `T[]` or a `List<T>` |
| `string.Format(format, args...)` | composite formatting |
| `CompareTo(s)`, `string.Compare(a, b)`, `string.CompareOrdinal(a, b)` | ordinal (byte) order |
| `Equals(s)`, `GetHashCode()` | |

All comparisons are ordinal: there are no cultures and no
`StringComparison` options.

```csharp
using System;

class Program
{
    static void Main()
    {
        string line = "  name=Ana; level=7  ";
        foreach (var part in line.Trim().Split(';'))
        {
            var kv = part.Trim().Split('=');
            Console.WriteLine(kv[0].ToUpper() + " -> " + kv[1]);
        }
        string s = "Hello, World";
        Console.WriteLine(s.Substring(7) + " " + s.IndexOf("World") + " " + s.Replace("l", "L"));
        Console.WriteLine("7".PadLeft(3, '0') + " " + string.Join("-", new[] { 1, 2, 3 }) + " " + new string('=', 5));
    }
}
```

```text
NAME -> Ana
LEVEL -> 7
World 7 HeLLo, WorLd
007 1-2-3 =====
```

## Concatenation

`+` joins a string with any value, converting it with `ToString()`;
`null` becomes the empty string. Concatenating several values in one
expression (`a + b + c + d`) builds the result once, not one intermediate
string per `+`. In a loop, use a `StringBuilder`.

## Interpolated strings

`$"..."` strings embed expressions between braces, with an optional
alignment and an optional format: `{value,alignment:format}`. A positive
alignment pads on the left (right-aligned), a negative one on the right.
`{{` and `}}` are literal braces.

```csharp
using System;

class Program
{
    static void Main()
    {
        string[] names = { "Ana", "Bartholomew", "Cy" };
        int[] scores = { 1200, 85, 34050 };
        for (int i = 0; i < names.Length; i++)
            Console.WriteLine($"|{names[i],-12}|{scores[i],8:N0}|");
        float t = 3.14159f;
        Console.WriteLine($"{t:F2} {t,8:F3} {{literal}} {0.256:P1}");
    }
}
```

```text
|Ana         |   1,200|
|Bartholomew |      85|
|Cy          |  34,050|
3.14    3.142 {literal} 25.6 %
```

Verbatim strings (`@"C:\path"`, with `""` for a quote) and verbatim
interpolated strings (`$@"..."` or `@$"..."`) are supported; raw string
literals (`"""..."""`) are not.

## `string.Format`

Composite formatting with numbered holes, alignment and formats, as in .NET:

```csharp
using System;

class Program
{
    static void Main()
    {
        Console.WriteLine(string.Format("{0} has {1:F1} hp ({2,5})", "orc", 12.25, "ok"));
        Console.WriteLine("{0}-{0}-{1}", "a", 2);
    }
}
```

```text
orc has 12.3 hp (   ok)
a-a-2
```

## Number formats

`ToString(format)`, interpolation holes and `string.Format` understand the
.NET standard and custom numeric formats, in the invariant culture:

| Format | Meaning | Example | Result |
| --- | --- | --- | --- |
| (none), `G`, `R` | shortest text that reads back as the same number | `0.1f` | `0.1` |
| `F` *n* | fixed point, *n* decimals (default 2) | `3.14159.ToString("F2")` | `3.14` |
| `N` *n* | fixed point with thousands separators | `1234567.891.ToString("N1")` | `1,234,567.9` |
| `P` *n* | percent | `0.256.ToString("P1")` | `25.6 %` |
| `E` *n* | scientific, *n* decimals (default 6) | `12345.678.ToString("E2")` | `1.23E+004` |
| `D` *n* | integer, at least *n* digits | `42.ToString("D5")` | `00042` |
| `X` *n*, `x` *n* | hexadecimal, upper or lower case | `255.ToString("X4")` | `00FF` |
| `0`, `#`, `.`, `,` | custom pattern: `0` a digit always shown, `#` a digit if needed, `,` groups | `1234.5.ToString("#,##0.00")` | `1,234.50` |

Fixed-point formats round the shortest decimal form of the number, half away
from zero. That is the result you expect from reading the number:
`2.5.ToString("F0")` is `3`, and `1.005.ToString("F2")` is `1.01` (where
.NET, which rounds the exact binary value, prints `1.00`).

```csharp
using System;

class Program
{
    static void Main()
    {
        Console.WriteLine(255.ToString("X2") + " " + (-1).ToString("x") + " " + 7.ToString("000"));
        Console.WriteLine(0.5f.ToString("P0") + " " + 1.5.ToString("0.###") + " " + 1e10f + " " + 1e-5f);
    }
}
```

```text
FF ffffffff 007
50 % 1.5 1E+10 1E-05
```

The default format switches to scientific notation as .NET does: from
10<sup>7</sup> for `float`, 10<sup>15</sup> for `double`, and below
10<sup>-4</sup> for both.

## Parsing

`int.Parse`, `long.Parse`, `float.Parse`, `double.Parse` (and the smaller
integer types) read the invariant format, with surrounding white space,
an optional sign, an exponent for real numbers, and `,` as a thousands
separator. Invalid text throws `FormatException`; `TryParse` returns
`false` instead. `double.Parse` is exact for up to 15 significant digits.

## `StringBuilder`

`System.Text.StringBuilder` builds a string in pieces without creating
intermediate strings:

```csharp
using System;
using System.Text;

class Program
{
    static void Main()
    {
        var sb = new StringBuilder();
        for (int i = 0; i < 5; i++)
            sb.Append(i).Append(',');
        sb.Append("end").AppendLine();
        sb.Append(true).Append(' ').Append(1.5f);
        Console.WriteLine(sb.ToString());
        Console.WriteLine(sb.Length);
    }
}
```

```text
0,1,2,3,4,end
True 1.5
22
```

Members: constructors `()`, `(string)` and `(capacity)`, `Append` (for
`string`, `char`, `bool`, every number and `object`), `AppendLine()`,
`AppendLine(string)`, `Clear()`, `Length` and `ToString()`.
