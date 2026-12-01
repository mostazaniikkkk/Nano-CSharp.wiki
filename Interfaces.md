# Interfaces

An interface declares methods, properties and indexers that classes (and
structs) implement.

```csharp
using System;
using System.Collections.Generic;

interface IUpdatable
{
    void Update(float dt);
}

interface IDrawable
{
    int Layer { get; }
    void Draw();
}

class Sprite : IUpdatable, IDrawable
{
    float t;
    public int Layer => 1;
    public void Update(float dt) { t += dt; }
    public void Draw() { Console.WriteLine("sprite at t=" + t); }
}

class Text : IDrawable
{
    public int Layer => 2;
    public void Draw() { Console.WriteLine("text"); }
}

class Program
{
    static void Main()
    {
        var sprite = new Sprite();
        var all = new List<IDrawable> { new Text(), sprite };
        IUpdatable u = sprite;
        u.Update(0.5f);
        all.Sort((a, b) => a.Layer.CompareTo(b.Layer));
        foreach (var d in all)
            d.Draw();
        Console.WriteLine(all[0] is IUpdatable);
    }
}
```

```text
sprite at t=0.5
text
True
```

## Rules

- A class has at most one base class and any number of interfaces; the base
  class comes first in the list (`class Duck : Animal, IFly, ISwim`).
- Interfaces can extend other interfaces (`interface IActor : IUpdatable`).
- A class implements a member with a public member of the same signature,
  or explicitly (`void IUpdatable.Update(float dt) { ... }`). Unlike C#, an
  explicit implementation can also be called directly on the class.
- Interfaces can be generic (`IComparable<T>`, `IEnumerable<T>`, your own
  `IRepository<T>`).
- `is`, `as` and casts work with interface types.

Default interface methods (members with a body), events, fields and
static members in interfaces are not supported; they are compile errors.
For an event-like contract, declare `AddListener` / `RemoveListener`
methods, or put the event on a base class.

## Interfaces and structs

A struct can implement interfaces, and is used through them in generic code
(`where T : IShape`), without boxing. A struct value cannot be converted to
an interface type: see [Structs](Structs#structs-and-interfaces).

## Cost

A call through an interface uses a small inline cache at the call site: when
a call site always sees the same class, as is usual, it costs about the same
as a virtual call. See [Performance](Performance).

## Library interfaces

| Interface | Used by |
| --- | --- |
| `IDisposable` | the `using` statement |
| `IEnumerable`, `IEnumerable<T>`, `IEnumerator`, `IEnumerator<T>` | `foreach`, [iterators](Iterators-and-Coroutines) |
| `IComparable<T>` | `List<T>.Sort()`, `Array.Sort` without a comparison |
| `IEquatable<T>` | equality in collections |
