# Getting Started

## What you need

- [Rust](https://rustup.rs) (stable). Nothing else: Nano C# has no
  dependencies.
- The Nano C# sources.

The repository holds:

| Path | What |
| --- | --- |
| `crates/nanocs` | The language: compiler (optional feature) and virtual machine |
| `crates/nanocs-ffi` | The C API: `include/nanocs.h`, static and shared library |
| `crates/ncsc` | The command line: compile, run, inspect |
| `crates/nanocs/examples/engine.rs` | A small game engine scripted in Nano C# |
| `ps2/` | Test and benchmark harness for the PlayStation 2 (and the PC) |
| `tools/` | Verification scripts |

## Your first script

Save this as `hello.ncs` (Nano C# source files use the `.ncs` extension):

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        var squares = new List<int>();
        for (int i = 1; i <= 5; i++)
            squares.Add(i * i);
        Console.WriteLine($"squares: {string.Join(", ", squares)}");
    }
}
```

Run it:

```
cargo run -p ncsc -- run hello.ncs
```

```text
squares: 1, 4, 9, 16, 25
```

`ncsc run` compiles the file and calls `Program.Main`. To install the
command line so that you can type `ncsc` directly:

```
cargo install --path crates/ncsc
```

## Compile once, run anywhere

Scripts can be compiled to a module (`.ncb`) that any host loads without the
compiler:

```
ncsc build hello.ncs -o hello.ncb --strip
ncsc exec hello.ncb
```

Modules are the same on every machine (little-endian, no pointers), so you
compile on your PC and ship the bytes with the game. See
[Command Line](Command-Line) for every option.

## When something is wrong

Compile errors name the file and the line:

<!-- error: cannot implicitly convert type 'string' to 'int' -->
```csharp
class Program
{
    static void Main()
    {
        int lives = "three";
    }
}
```

```text
hello.ncs(5): error: cannot implicitly convert type 'string' to 'int'
```

An exception that nothing catches stops the script and reports its class,
its message and where it happened:

```csharp
using System;

class Program
{
    static void Main()
    {
        int[] slots = new int[4];
        slots[4] = 1;
    }
}
```

```text
System.IndexOutOfRangeException: Index was outside the bounds of the array.
   at Program.Main (line 8)
```

## Next steps

- Tour the language, starting with [Program Structure](Program-Structure).
- Read the [Differences from C#](Differences-from-CSharp) so nothing
  surprises you.
- Share code between programs as [libraries](Libraries) (`.nd`).
- Embed it: [Embedding in Rust](Embedding-in-Rust) or [C API](C-API).
- Run the example engine: `cargo run -p nanocs --example engine`.
