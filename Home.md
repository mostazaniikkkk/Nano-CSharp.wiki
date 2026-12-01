# Nano C#

Nano C# is a small, fast, embeddable scripting language with the syntax and
the static typing of C#. It goes where Lua and Squirrel usually go (game
engines, consoles, embedded devices) and lets you write game logic like this:

<!-- skip -->
```csharp
using System.Numerics;
using Engine;

public class Player : Behaviour
{
    public float Speed = 4f;
    public event Action<int> Jumped;
    private Vector3 velocity;
    private int jumps;

    public override void Update(float dt)
    {
        Vector3 p = gameObject.Position;
        p.X += Input.Axis() * Speed * dt;
        if (Input.Held(Button.Jump) && p.Y <= 0f)
        {
            velocity.Y = 5f;
            Jumped?.Invoke(++jumps);
        }
        velocity.Y -= 10f * dt;
        gameObject.Position = p + velocity * dt;
    }
}
```

## Why Nano C#

- **It is C#.** Classes, structs, interfaces, enums, generics, properties,
  operators, lambdas, events, iterators and exceptions, with the syntax you
  already know. Everyday C# compiles unchanged; the
  [differences](Differences-from-CSharp) are listed in one place.
- **Errors at compile time.** Types are checked before the game runs. A typo
  is a compile error on your PC, not a crash on the console.
- **Fast.** Registers are untagged and instructions are typed. Value types
  such as `Vector3` live in registers: no allocation, no boxing. Small
  methods are inlined. On a PlayStation 2 it beats the Squirrel VM it was
  built to replace in almost every benchmark, by up to ten times on calls
  and object creation (see [Performance](Performance)).
- **Predictable memory.** Reference counting frees objects the moment they
  are no longer used, with no collector pauses. Reference cycles are freed
  by a cycle collector you can run when it suits you.
- **Easy to embed.** A Lua-style stack API, from Rust or from C. Engine
  objects can be passed to scripts as value-type handles that cost nothing.
- **Portable.** Written in Rust, `no_std`. Compiled modules (`.ncb`) are the
  same on every machine.

## Where to start

| If you want to... | Read |
| --- | --- |
| Run your first script | [Getting Started](Getting-Started) |
| Learn the language | [Program Structure](Program-Structure), then the pages under *Language* in the sidebar |
| Know what is not C# | [Differences from C#](Differences-from-CSharp) |
| Share code between programs | [Libraries (.nd)](Libraries) |
| Look up a library class | [Standard Library](Standard-Library), [Collections](Collections), [System.Numerics](System-Numerics) |
| Put it in your engine | [Embedding in Rust](Embedding-in-Rust) or [C API](C-API), then [Engine Integration](Engine-Integration) |
| Ship on a console | [Consoles and PlayStation 2](Consoles-and-PlayStation-2) |
| Understand the internals | [How It Works](How-It-Works) |

## A taste

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        var scores = new Dictionary<string, int> { { "ana", 30 }, { "bo", 12 } };
        scores["cy"] = 25;

        var names = new List<string>(scores.Keys);
        names.Sort((a, b) => scores[b].CompareTo(scores[a]));

        foreach (var name in names)
            Console.WriteLine($"{name,-4}{scores[name],4}");
    }
}
```

```text
ana   30
cy    25
bo    12
```

## License

Nano C# is dedicated to the public domain under CC0 1.0 Universal: use it,
change it and ship it, in any project, with no conditions and no attribution
required.
