# Program Structure

A Nano C# program is one or more `.ncs` files compiled together. Each file
holds `using` directives and type declarations, optionally inside
namespaces: the same layout as C#.

```csharp
using System;
using System.Collections.Generic;

namespace Game.Combat
{
    public class Weapon
    {
        public string Name;
        public int Damage;

        public Weapon(string name, int damage)
        {
            Name = name;
            Damage = damage;
        }
    }
}

namespace Game
{
    using Game.Combat;

    class Program
    {
        static void Main()
        {
            var arsenal = new List<Weapon> { new Weapon("sword", 7), new Weapon("bow", 4) };
            foreach (var w in arsenal)
                Console.WriteLine(w.Name + ": " + w.Damage);
        }
    }
}
```

```text
sword: 7
bow: 4
```

Run it with `ncsc run game.ncs --entry Game.Program.Main`.

## Files

- All files of a program are compiled together: a type declared in one file
  is visible in every other file, in any order.
- There is no "global" code: statements live in methods, methods live in
  types. Top-level statements are not supported.
- One program becomes one module, and a VM loads one module.

## Namespaces and `using`

- `namespace A.B { ... }` declares types in `A.B`; namespaces can be nested
  and a file can contain several. File-scoped namespaces (`namespace A.B;`)
  are accepted too.
- `using A.B;` makes the types of `A.B` usable by their simple names, in the
  whole file or, written inside a namespace, in that namespace.
- `System`, `System.Collections` and `System.Collections.Generic` are always
  imported, even without `using`. `System.Text`, `System.Numerics` and
  `System.Diagnostics` need a `using` (or the full name:
  `System.Text.StringBuilder`).
- `using` aliases (`using V = System.Numerics.Vector3;`) and `using static`
  are not supported (both are compile errors).

## Comments and directives

```csharp
// A line comment.
/* A block comment. */

/// Documentation comments are ordinary comments.
class Documented { }

#region Preprocessor lines are ignored
#endregion
```

Lines starting with `#` (`#region`, `#if`, `#pragma`...) are skipped
entirely: there is no conditional compilation. Attributes (`[Serializable]`)
are parsed and ignored.

## Where execution starts

Nano C# has no fixed entry point. A host calls the static or instance
methods it wants (see [Embedding in Rust](Embedding-in-Rust)). The command
line calls `Program.Main` by default, which must be a static method with no
parameters returning `void` or `int`.

Before the first call, loading the module runs every static field
initializer and static constructor, in dependency order: a static field is
always initialized before code that reads it runs.

## Naming

Identifiers are as in C#: letters, digits and `_`, case sensitive, and the
C# keywords are reserved. Verbatim identifiers (`@class`) are not supported.
