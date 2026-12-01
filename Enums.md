# Enums

An enum is a set of named integer constants. It is a value type with no
cost over a plain `int`.

```csharp
using System;

enum Direction { North, East, South, West }

enum Tile : byte { Empty = 0, Wall = 1, Water = 4, Lava }

[Flags]
enum Layers { None = 0, World = 1, Players = 2, Enemies = 4, All = World | Players | Enemies }

class Program
{
    static Direction TurnRight(Direction d) => (Direction)(((int)d + 1) % 4);

    static void Main()
    {
        var d = TurnRight(Direction.West);
        Console.WriteLine(d + " " + (int)d);
        Console.WriteLine(Tile.Lava + " = " + (int)Tile.Lava);

        Layers mask = Layers.Players | Layers.Enemies;
        Console.WriteLine(mask.HasFlag(Layers.Enemies) + " " + ((mask & Layers.World) != 0));
        Console.WriteLine((int)Layers.All);
        Console.WriteLine($"facing {Direction.South}");
    }
}
```

```text
North 0
Lava = 5
True False
7
facing South
```

## Rules

- Members get the values 0, 1, 2... unless given one; a member without a
  value is the previous one plus 1. Values can be constant expressions
  using other members.
- The underlying type is `int` by default, or any integer type
  (`enum Tile : byte`).
- An enum converts to and from its underlying type only with a cast. The
  literal `0` converts implicitly.
- `==`, `!=`, `<`, `>`, `&`, `|`, `^`, `~` work on enum values, and
  `switch` works on them.
- `ToString()` (and string concatenation, interpolation, `Console.WriteLine`)
  gives the member's name, or the number when no member has that value.
- `HasFlag` tests bits.

## Differences from C#

- `[Flags]` is ignored like every attribute, so a combination of flags
  prints as a number (`6`), not as `Players, Enemies`.
- There is no `Enum.Parse`, `Enum.GetValues` or `Enum.GetNames` (no
  reflection). Write a `switch` or a table when you need them.
