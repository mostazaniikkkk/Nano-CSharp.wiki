# Classes

Classes are reference types with single inheritance, as in C#.

```csharp
using System;

public class Enemy
{
    // Fields
    public string Name;
    public int Hp = 10;
    private float speed;
    public static int Alive;
    public const int MaxHp = 99;
    public readonly int Id;

    static int nextId = 1;

    // Constructors
    public Enemy(string name) : this(name, 1f) { }

    public Enemy(string name, float speed)
    {
        Name = name;
        this.speed = speed;
        Id = nextId++;
        Alive++;
    }

    // Properties
    public float Speed
    {
        get { return speed; }
        set { speed = value < 0f ? 0f : value; }
    }
    public bool IsDead => Hp <= 0;
    public int Kills { get; private set; }

    // Methods
    public void Hit(int damage)
    {
        Hp -= damage;
        if (IsDead) Alive--;
    }

    public override string ToString() => $"{Name}#{Id} hp={Hp}";
}

class Program
{
    static void Main()
    {
        var orc = new Enemy("orc");
        var elf = new Enemy("elf", 2.5f) { Hp = 4 };
        elf.Speed = -1f;
        orc.Hit(3);
        elf.Hit(5);
        Console.WriteLine(orc + " / " + elf + " speed " + elf.Speed);
        Console.WriteLine("alive: " + Enemy.Alive + ", max " + Enemy.MaxHp);
    }
}
```

```text
orc#1 hp=7 / elf#2 hp=-1 speed 0
alive: 1, max 99
```

## Members

| Member | Notes |
| --- | --- |
| Fields | With initializers; `static`, `readonly`, `const`. |
| Constructors | Overloads, `: this(...)`, `: base(...)`. Without any constructor a class gets a public parameterless one. |
| Static constructors | `static Name() { ... }` runs when the module is loaded, after the static field initializers. |
| Properties | Automatic (`{ get; set; }`, `{ get; }`, `{ get; init; }`, with an initializer), with bodies, expression-bodied (`=> expr`), with their own accessor access (`private set`). |
| Indexers | `public T this[int i] { get ...; set ...; }`, also with several parameters. |
| Methods | Overloads, `ref` / `out` / optional / named / `params` parameters, expression bodies. |
| Operators | `operator +` and the others, `implicit` / `explicit` conversions (see below). |
| Events | `public event Action<int> Died;` (see [Delegates, Lambdas and Events](Delegates-Lambdas-and-Events)). |
| Nested types | Classes, structs, enums and interfaces declared inside a class. |

Destructors (finalizers) do not exist: implement `IDisposable` when an
object must release something.

## Access

`public`, `private`, `protected` and `internal` are enforced, as in C#.
Members and nested types are `private` unless stated otherwise. `internal`
means "this assembly": the program, or one [library](Libraries). A top-level type
without `public` is internal, so the types a library does not mark `public`
stay inside it. `protected internal` is "protected, or the same assembly";
`private protected` is "protected, and the same assembly".

<!-- error: is inaccessible due to its protection level -->
```csharp
class Vault
{
    int gold = 100;
}

class Thief
{
    int Steal(Vault v) => v.gold;
}
```

## Inheritance

```csharp
using System;

abstract class Shape
{
    public string Name;
    protected Shape(string name) { Name = name; }
    public abstract float Area();
    public virtual string Describe() => Name + " of area " + Area();
}

class Rect : Shape
{
    protected float w, h;
    public Rect(float w, float h) : base("rect") { this.w = w; this.h = h; }
    public override float Area() => w * h;
}

sealed class Square : Rect
{
    public Square(float side) : base(side, side) { Name = "square"; }
    public override string Describe() => "a " + base.Describe();
}

class Program
{
    static void Main()
    {
        Shape[] shapes = { new Rect(2f, 3f), new Square(2f) };
        foreach (var s in shapes)
            Console.WriteLine(s.Describe());
    }
}
```

```text
rect of area 6
a square of area 4
```

- `virtual`, `override`, `abstract` and `sealed` work on methods,
  properties and indexers.
- `base.Member` calls the implementation of the base class.
- `new` on a member hides the inherited one (the call depends on the static
  type, as in C#).
- An abstract class cannot be instantiated; a sealed class cannot be
  derived from.
- Every class derives from `object` and can override `ToString`, `Equals`
  and `GetHashCode`.

A class can derive from a generic class (`class Inventory : List<Item>`)
and implement any number of [interfaces](Interfaces).

## Static classes

A `static class` holds only static members and cannot be instantiated. It is
the natural place for helpers and global state:

```csharp
public static class Score
{
    public static int Points;
    public static int Best { get; private set; }

    public static void Add(int n)
    {
        Points += n;
        if (Points > Best) Best = Points;
    }
}
```

Static fields are initialized when the module is loaded (not on first use,
as in C#), in an order that respects the dependencies between them.

## Parameters

```csharp
using System;

class Program
{
    static void Swap(ref int a, ref int b) { int t = a; a = b; b = t; }

    static bool TryDivide(int a, int b, out int result)
    {
        if (b == 0) { result = 0; return false; }
        result = a / b;
        return true;
    }

    static int Sum(params int[] values)
    {
        int s = 0;
        foreach (var v in values) s += v;
        return s;
    }

    static string Pad(string s, int width = 6, char fill = '.') => s.PadLeft(width, fill);

    static void Main()
    {
        int x = 1, y = 2;
        Swap(ref x, ref y);
        Console.WriteLine(x + " " + y);
        if (TryDivide(7, 2, out var q))
            Console.WriteLine(q);
        Console.WriteLine(Sum() + Sum(1, 2, 3) + Sum(new[] { 10 }));
        Console.WriteLine(Pad("ab") + " " + Pad("ab", fill: '-'));
    }
}
```

```text
2 1
3
16
....ab ----ab
```

`ref` and `out` arguments are passed by copy in, copy out: the callee works
on its own copy and the value is written back when it returns. The
difference with C# is only visible if the callee reads the original
variable through another path while it runs (for instance a field passed by
`ref`). The `out _` discard, `in` parameters, `ref` locals and `ref`
returns are not supported.

## Operator overloading and conversions

```csharp
using System;

struct Money
{
    public int Cents;
    public Money(int cents) { Cents = cents; }

    public static Money operator +(Money a, Money b) => new Money(a.Cents + b.Cents);
    public static Money operator *(Money a, int k) => new Money(a.Cents * k);
    public static bool operator ==(Money a, Money b) => a.Cents == b.Cents;
    public static bool operator !=(Money a, Money b) => a.Cents != b.Cents;
    public static bool operator <(Money a, Money b) => a.Cents < b.Cents;
    public static bool operator >(Money a, Money b) => a.Cents > b.Cents;
    public static implicit operator Money(int cents) => new Money(cents);
    public static explicit operator float(Money m) => m.Cents / 100f;

    public override string ToString() => "$" + (float)this;
}

class Program
{
    static void Main()
    {
        Money price = 250;
        Money total = price * 3 + 25;
        Console.WriteLine(total + " " + (total > price) + " " + (price == 250));
    }
}
```

```text
$7.75 True True
```

Overloadable: unary `+ - ! ~ ++ --`, binary `+ - * / % & | ^ << >>`,
comparisons `== != < > <= >=`, and `implicit` / `explicit` conversions.
Compound assignments (`+=`) use the binary operator. Operators on small
structs are inlined, so `a + b` on two vectors costs no call.

## Object initializers

<!-- skip -->
```csharp
var e = new Enemy("bat") { Hp = 3, Speed = 4f };
```

The constructor runs first, then the assignments in order.

## Partial classes and other omissions

`partial` types, `extension` methods, local functions, records, primary
constructors, `required` members and `init`-only enforcement after
construction (an `init` accessor behaves like `set`) are not supported. See
[Differences from C#](Differences-from-CSharp).
