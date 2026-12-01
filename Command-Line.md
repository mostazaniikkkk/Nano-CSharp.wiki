# Command Line

`ncsc` compiles, runs and inspects Nano C# programs.

```
ncsc run   a.ncs b.ncs ...            compile and run
ncsc build a.ncs b.ncs -o game.ncb    compile to a module
ncsc exec  game.ncb                   run a compiled module
ncsc dis   a.ncs                      print the bytecode
ncsc info  game.ncb                   print what a module contains (also takes .ncs and .nd files)
ncsc pack  a.ncs b.ncs --name Geo --version 1.2.0    pack a library (Geo.nd)
```

Every command takes any number of source files; they are compiled together
as one program. `-r Lib.nd` references a [library](Libraries).

## Options

| Option | Commands | Effect |
| --- | --- | --- |
| `-o <file>` | `build`, `pack` | Where to write the module (default `out.ncb`) or the library (default `<name>.nd`). |
| `-r <lib.nd>` | all that compile, `pack` | Reference a library. Repeat it for each library, including the ones your libraries reference. |
| `--name <Name>` | `pack` | The library's name: identifiers separated by dots, like `Game.Engine`. |
| `--version <x.y.z>` | `pack` | The library's version. |
| `--strip` | `build` | Leave out line numbers: a smaller module, but stack traces have no lines. |
| `--entry <Type.Method>` | `run`, `exec` | The static method to call (default `Program.Main`). Use the full name, with the namespace. |
| `--warn-64bit` | all that compile | Report every use of `long` and `double` arithmetic in your code (it is done in software on consoles without a 64-bit FPU). |
| `--no-inline` | all that compile | Do not expand small methods in place. The code is slower, but every call appears in stack traces. |

## The entry point

The entry point is a static method with no parameters. It can return
`void` or `int`; an `int` becomes the exit code of `ncsc`.

```csharp
using System;

class Program
{
    static int Main()
    {
        Console.WriteLine("checking...");
        return 0;
    }
}
```

```text
checking...
```

`Main(string[] args)` is not accepted: there is no command line on a
console, and a host calls whatever methods it wants anyway.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Success (or the `int` returned by the entry point) |
| 1 | A compile error, a load error or an uncaught exception (printed on stderr) |
| 2 | Wrong usage |

When the program ends, `ncsc` closes the VM and warns if some objects were
never freed (which means a bug in the VM: please report it).

## Inspecting a module

`ncsc info` shows the size of a module and what it contains: each class
(with the number of slots and whether the compiler proved it can never be
part of a reference cycle) and each native function the host must provide.

```
$ ncsc build game.ncs -o game.ncb
game.ncb: 4479 bytes, 17 functions, 22 classes
$ ncsc info game.ncb
functions: 17 (392 bytes of code)
classes:   22
strings:   5
natives:   3
module:    4479 bytes (4327 stripped)
  class System.Object (0 slots, acyclic)
  ...
```

`ncsc dis` prints the bytecode of every function, one instruction per line;
see [How It Works](How-It-Works).
