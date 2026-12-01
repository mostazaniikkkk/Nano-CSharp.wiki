# Structs

A `struct` is a value type: assigning it, passing it or returning it copies
its fields. Structs are where Nano C# is fastest. A struct is never
allocated on its own: a local struct lives in registers, a struct field is
stored inline in its object, and an array of structs stores them one after
another.

```csharp
using System;

public struct Vec2
{
    public float X, Y;

    public Vec2(float x, float y) { X = x; Y = y; }

    public float LengthSquared => X * X + Y * Y;

    public static Vec2 operator +(Vec2 a, Vec2 b) => new Vec2(a.X + b.X, a.Y + b.Y);
    public static Vec2 operator *(Vec2 a, float k) => new Vec2(a.X * k, a.Y * k);

    public override string ToString() => $"({X}, {Y})";
}

class Particle
{
    public Vec2 Position;     // stored inside the object, no extra allocation
    public Vec2 Velocity;
}

class Program
{
    static void Main()
    {
        var p = new Particle { Velocity = new Vec2(1f, 2f) };
        for (int i = 0; i < 3; i++)
            p.Position += p.Velocity * 0.5f;
        p.Position.Y = 0f;    // changes the field in place
        Console.WriteLine(p.Position + " " + p.Velocity.LengthSquared);

        var points = new Vec2[2];
        points[1].X = 7f;     // changes the element in place
        Vec2 copy = points[1];
        copy.X = 99f;         // the array is not affected
        Console.WriteLine(points[1]);
    }
}
```

```text
(1.5, 0) 5
(7, 0)
```

## What a struct can have

Fields (instance and static), constructors, properties, indexers, methods,
operators, conversions, and interfaces it implements. Like C#:

- `new S()` and `default(S)` give a struct with every field at its default
  value; a parameterless constructor you write runs for `new S()` only.
- Constructors with parameters must assign the fields they want set (the
  others stay at their defaults).
- Structs cannot inherit or be inherited from. (There is no
  `System.ValueType` class.)
- `readonly struct` and `readonly` fields are accepted.

Instance field initializers in structs (`public int B = 5;`) are not
supported: assign the field in a constructor.

## Equality

`Equals` and `GetHashCode` compare and hash the fields, unless the struct
overrides them. `==` and `!=` only exist if the struct defines them, as in
C#.

## Structs and interfaces

A struct can implement interfaces, and generic code calls those methods
with no boxing:

```csharp
using System;

interface IDamageable { int Hp { get; } }

struct Crate : IDamageable
{
    public int Hp { get; set; }
}

class Program
{
    static bool IsDestroyed<T>(T thing) where T : IDamageable => thing.Hp <= 0;

    static void Main()
    {
        var c = new Crate { Hp = 0 };
        Console.WriteLine(IsDestroyed(c));
    }
}
```

```text
True
```

Converting a struct to an interface type (`IDamageable d = c;`) is not
supported, because it would mean boxing to an interface. Use a generic
method as above, or make the type a class.

## Structs as engine handles

Because structs are passed in registers, they are the best way to expose
engine objects to scripts: a struct holding a handle, with `extern`
members implemented by the host. Reading `gameObject.Position` then costs
one native call and allocates nothing. See
[Engine Integration](Engine-Integration).

## Size

A struct takes one slot per field (8 bytes for a number, one pointer for a
reference); nested structs are flattened. There is no limit on the size of
a struct, but large structs are copied on every assignment, as in C#: pass
them by `ref` when that matters.
