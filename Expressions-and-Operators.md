# Expressions and Operators

The operators, their precedence and their meaning are those of C#.

| Category (highest first) | Operators |
| --- | --- |
| Primary | `x.y` `x?.y` `f(x)` `a[i]` `x++` `x--` `new` `default` `nameof` |
| Unary | `+x` `-x` `!x` `~x` `++x` `--x` `(T)x` |
| Multiplicative | `*` `/` `%` |
| Additive | `+` `-` |
| Shift | `<<` `>>` |
| Relational and type testing | `<` `>` `<=` `>=` `is` `as` |
| Equality | `==` `!=` |
| Logical and bitwise | `&` then `^` then `\|` |
| Conditional | `&&` then `\|\|` |
| Null coalescing | `??` |
| Conditional | `c ? a : b` |
| Assignment and lambda | `=` `+=` `-=` `*=` `/=` `%=` `&=` `\|=` `^=` `<<=` `>>=` `??=` `=>` |

`&&`, `||`, `??` and `?:` evaluate their right side only when needed.

## Arithmetic

```csharp
using System;

class Program
{
    static void Main()
    {
        int a = 7, b = 2;
        Console.WriteLine(a / b + " " + a % b + " " + (a << 3) + " " + (-16 >> 2));
        Console.WriteLine((a & 3) + " " + (a | 8) + " " + (a ^ 1) + " " + ~a);
        int i = 5;
        Console.WriteLine(i++ + " " + ++i);
        i += 10; i -= 3; i *= 2; i /= 3;
        Console.WriteLine(i);
    }
}
```

```text
3 1 56 -4
3 15 6 -8
5 7
9
```

The usual C# promotions apply: `byte + byte` is an `int`, `int + float` is a
`float`, `float + double` is a `double`. Compound assignments convert back
(`byte b = 250; b += 10;` gives 4).

## Comparison and equality

- Numbers, `bool`, `char` and enums compare by value.
- `string` `==` compares the text.
- Classes compare by reference, unless the class defines `operator ==`.
- Structs have no `==` unless they define it; `Equals` compares them field
  by field.

## Null handling

```csharp
using System;

class Enemy
{
    public string Name;
    public Enemy Target;
}

class Program
{
    static void Main()
    {
        Enemy e = new Enemy { Name = "orc" };
        Console.WriteLine(e.Target?.Name ?? "no target");
        e.Target ??= new Enemy { Name = "elf" };
        Console.WriteLine(e.Target?.Name);
        string s = null;
        Console.WriteLine(s?.ToUpper() ?? "empty");
        Console.WriteLine(s is null);
    }
}
```

```text
no target
elf
empty
True
```

`?.` works on fields, properties and methods whose type is a reference
type. Since there are no nullable value types, `s?.Length` (an `int`) is a
compile error: write `s == null ? -1 : s.Length`. The null-conditional
indexer (`list?[0]`) and `throw` expressions (`x ?? throw new ...`) are not
supported.

## Type testing and casts

```csharp
using System;

class Shape { }
class Circle : Shape { public float R = 2f; }

class Program
{
    static void Main()
    {
        Shape s = new Circle();
        if (s is Circle c)
            Console.WriteLine("circle " + c.R);
        Console.WriteLine(s is Circle ? "yes" : "no");
        Circle maybe = s as Circle;            // null when it is not one
        Console.WriteLine(maybe != null);
        object o = "text";
        Console.WriteLine(o is string str && str.Length == 4);
        Console.WriteLine(o is not null);
        Circle forced = (Circle)s;             // throws InvalidCastException if it is not one
        Console.WriteLine(forced.R);
    }
}
```

```text
circle 2
yes
True
True
True
2
```

A pattern variable (`is Circle c`) is in scope wherever C# puts it: in the
`if` body, the rest of an `&&` chain, the branches of `?:`, and a `while`
body. The patterns available are `is T`, `is T x`, `is null` and
`is not null`; other patterns (property, relational, `switch` expressions)
are not supported.

## Object creation

```csharp
using System;
using System.Collections.Generic;

class Item
{
    public string Name;
    public int Count { get; set; }
}

class Program
{
    static void Main()
    {
        var sword = new Item { Name = "sword", Count = 1 };     // object initializer
        var bag = new List<Item> { sword, new Item { Name = "potion", Count = 3 } };
        var prices = new Dictionary<string, int> { { "sword", 10 }, { "potion", 2 } };
        int total = 0;
        foreach (var it in bag)
            total += prices[it.Name] * it.Count;
        Console.WriteLine(total);
    }
}
```

```text
16
```

Collection initializers call `Add` (with one argument, or several inside
`{ }`). The index initializer form (`new Dictionary<K, V> { ["a"] = 1 }`)
and target-typed `new()` are not supported.

## Other expressions

- `default` and `default(T)`: the default value of a type.
- `nameof(x)`: the name of a variable, member or type, as a string.
- `$"..."`: interpolated strings, with alignment and format specifiers
  (`$"{score,6:N0}"`); see [Strings and Formatting](Strings-and-Formatting).
- Lambdas `x => x * 2` and method groups (`list.ForEach(Print)`); see
  [Delegates, Lambdas and Events](Delegates-Lambdas-and-Events).
- `typeof`, `sizeof`, `stackalloc`, `await`, LINQ query expressions,
  `switch` expressions, `with` expressions, ranges (`a[1..3]`), indices from
  the end (`a[^1]`) and tuples are not supported.
