# Libraries (.nd)

A library is reusable code with a name and a version, packed in one `.nd`
file ("Nano DLL"). It plays the part of a C# class library: an engine can
ship its script API as `Engine.nd`, a team can share `Physics.nd` between
games, and a program references the ones it needs.

A `.nd` file is the same on every platform. It is used when a program is
compiled: the program's module (`.ncb`) contains everything it needs from
its libraries, so a console only ever loads that module, and the VM does not
know libraries exist.

## Packing a library

A library is ordinary Nano C#. What it marks `public` is its interface; the
rest stays inside it.

<!-- library: Geo 1.2.0 -->
```csharp
using System;

namespace Geo
{
    public struct Vec2
    {
        public float X, Y;

        public Vec2(float x, float y) { X = x; Y = y; }

        public float Length => MathF.Sqrt(X * X + Y * Y);

        public static Vec2 operator +(Vec2 a, Vec2 b) => new Vec2(a.X + b.X, a.Y + b.Y);
        public static Vec2 operator *(Vec2 a, float k) => new Vec2(a.X * k, a.Y * k);

        public override string ToString() => $"({X}, {Y})";
    }

    public static class Shapes
    {
        public static int Created { get; internal set; }

        public static Vec2[] Square(float side)
        {
            Created++;
            return Corners.Of(side);
        }
    }

    // No `public`: internal to the library.
    static class Corners
    {
        internal static Vec2[] Of(float s) => new[] { new Vec2(0, 0), new Vec2(s, 0), new Vec2(s, s), new Vec2(0, s) };
    }
}
```

`ncsc pack` compiles the files (so a library with an error is never packed)
and writes the library:

```
$ ncsc pack geo.ncs --name Geo --version 1.2.0
Geo.nd: Geo 1.2.0, 922 bytes, 1 file(s), 0 native(s)
$ ncsc info Geo.nd
library:   Geo 1.2.0
  file geo.ncs (881 bytes)
```

A name is made of identifiers separated by dots (`Geo`, `Game.Engine`).
`-o` chooses another file name; the library's name is the one given with
`--name`.

## Using a library

Reference it with `-r` and use its namespaces as usual:

```csharp
using System;
using Geo;

class Program
{
    static void Main()
    {
        var v = new Vec2(3, 4);
        Console.WriteLine($"{v} has length {v.Length}");
        foreach (var corner in Shapes.Square(2))
            Console.Write(corner + " ");
        Console.WriteLine();
        Console.WriteLine($"squares made: {Shapes.Created}");
    }
}
```

```text
(3, 4) has length 5
(0, 0) (2, 0) (2, 2) (0, 2) 
squares made: 1
```

```
$ ncsc run game.ncs -r Geo.nd
$ ncsc build game.ncs -r Geo.nd -o game.ncb
```

`game.ncb` runs on its own: `ncsc exec game.ncb`, or `vm.load_bytes` on a
console, with no `.nd` beside it.

## What a program can use

The program sees the `public` types of every library it references, and
their `public` and `protected` members, as in C#. Everything else is
internal to the library:

<!-- error: 'Geo.Corners' is inaccessible due to its protection level (it is internal to Geo 1.2.0) -->
```csharp
var corners = Geo.Corners.Of(1);
```

<!-- error: the set accessor of 'Geo.Shapes.Created' is inaccessible -->
```csharp
Geo.Shapes.Created = 10;
```

| Declared in a library as | Usable from a program |
| --- | --- |
| `public` | yes |
| `protected` | in classes derived from the library's class |
| `protected internal` | in derived classes |
| `internal`, `private protected`, `private` | no |
| a type with no modifier | no (top-level types are internal, nested ones private) |

Inside the program, and inside each library, `internal` means "this
assembly" and everything works as before.

## Versions

A version is `major.minor.patch`. A library records the version of every
library it was built against, and a program can use a library built against
`Geo 1.2.0` with Geo 1.2.0, 1.2.5 or 1.4.0, but not with 1.1.0 (it may lack
something) or 2.0.0 (a new major version is free to break things). Raise the
major version when you remove or change something public, the minor one when
you add something, and the patch one for fixes.

## Libraries that use libraries

A library references other libraries with `-r` when it is packed. A program
must then reference all of them: the libraries it uses, and the ones those
use.

<!-- library: Physics 1.0.0 -->
```csharp
using Geo;

namespace Physics
{
    public class Body
    {
        public Vec2 Position, Velocity;

        public void Step(float dt) => Position = Position + Velocity * dt;
    }
}
```

```
$ ncsc pack physics.ncs --name Physics --version 1.0.0 -r Geo.nd
$ ncsc run game.ncs -r Physics.nd -r Geo.nd
```

```csharp
using System;
using Geo;
using Physics;

class Program
{
    static void Main()
    {
        var ball = new Body { Velocity = new Vec2(2, 1) };
        for (int i = 0; i < 4; i++)
            ball.Step(0.5f);
        Console.WriteLine(ball.Position);
    }
}
```

```text
(4, 2)
```

The mistakes are reported before anything runs:

```
Physics.nd: error: 'Physics' 1.0.0 needs the library 'Geo' 1.2.0: reference it too
Physics.nd: error: 'Physics' 1.0.0 needs 'Geo' 1.2.0 or a later 1.x version, but 'Geo' 1.1.0 was given
Geo.nd: error: the library 'Geo' is referenced twice (1.2.0 and 1.3.0)
```

A library sees only its own code and the libraries it references: the
program's types, and those of libraries it was not built against, do not
exist for it.

## Natives in libraries

A library can declare `extern` methods, typically an engine's API:

<!-- library: Engine 1.0.0 -->
```csharp
namespace Engine
{
    public enum Button { Jump, Fire }

    public static class Audio
    {
        public static extern void Play(string sound, float volume);
    }

    public static class Input
    {
        public static extern bool Held(Button b);
    }
}
```

The manifest lists them, and `ncsc info` shows them:

```
$ ncsc pack engine.ncs --name Engine --version 1.0.0
Engine.nd: Engine 1.0.0, 381 bytes, 1 file(s), 2 native(s)
$ ncsc info Engine.nd
library:   Engine 1.0.0
  file engine.ncs (263 bytes)
  native Engine.Audio.Play(string,float)
  native Engine.Input.Held(Engine.Button)
```

The host registers natives as for any other program (see
[Native Functions](Native-Functions)). Only the ones the program actually
uses end up in its module, so `ncsc info game.ncb` lists what that program
needs.

## Only what is used is compiled in

Library code is compiled on demand, like the standard library: a class or
method the program never reaches costs nothing in the module. A large
engine library therefore adds only what each game uses. (The program's own
code is always compiled whole, because the host may call any of it.)

## From Rust

`Library::pack` does what `ncsc pack` does, `Library::to_bytes` and
`Library::from_bytes` read and write `.nd` files, and
`Vm::load_source_with` (or `nanocs::library::compile`) compiles a program
with its libraries:

<!-- check: rust -->
```rust
use nanocs::{Config, Library, Options, Version, Vm};

fn main() {
    let source = r#"
        namespace Greet
        {
            public static class Greeter
            {
                public static string Hello(string name) => $"Hello, {name}!";
            }
        }"#;
    let (lib, _warnings) = Library::pack("Greet", Version::new(1, 0, 0), &[("greet.ncs", source)], &[], &Options::default()).unwrap();
    let bytes = lib.to_bytes(); // the contents of Greet.nd

    let lib = Library::from_bytes(&bytes).unwrap();
    let game = "class Program { static void Main() { System.Console.WriteLine(Greet.Greeter.Hello(\"world\")); } }";
    let mut vm = Vm::new(Config::default());
    vm.load_source_with(&[("game.ncs", game)], &[&lib]).unwrap();
    let main = vm.find_function("Program.Main").unwrap();
    vm.pcall(main).unwrap();
    println!("{} {} has {} file(s)", lib.name, lib.version, lib.files.len());
}
```

```text
Hello, world!
Greet 1.0.0 has 1 file(s)
```

## From C

```c
size_t len;
uint8_t *nd = nc_pack(vm, "Greet", "1.0.0", "greet.ncs", source, &len);
/* ... save it, or hand it to another VM: */
nc_add_library(other_vm, nd, len);          /* copied; free yours */
nc_free_bytes(nd, len);
nc_load_source(other_vm, "game.ncs", game); /* compiled with Greet */
```

`nc_add_library` applies to the later `nc_load_source`, `nc_compile` and
`nc_pack` calls on that VM. See [C API](C-API).

## The file format

Little endian; `str` is a `u32` byte count followed by UTF-8 text.

| Field | |
| --- | --- |
| `"NDLL"`, `u16` format (1), `u8` content (0: source) | header |
| `str` name, `u16` major, minor, patch | the library |
| `u16` count, then `str` name and `u16` major, minor, patch each | the libraries it was built against |
| `u16` count, then `str` each | the natives it declares |
| `u16` count, then `str` file name and `str` text each | the code |

The code is kept as source, checked when it was packed. That keeps every
optimization of the compiler, which sees the program and its libraries as a
whole, and the content field leaves room for precompiled libraries later.

## Differences from .NET assemblies

- A library is linked when the program is compiled, not loaded at run time:
  there is no `Assembly.Load`, and the program is still one module.
- Anyone can read the code inside a `.nd`; it is not compiled to bytecode.
- Two assemblies cannot declare a type with the same full name; the error
  names the library that declared it first.
- Versions follow the rule above (same major version, same or later minor
  and patch), with no binding redirects or strong names.
- There is no `InternalsVisibleTo` (attributes are ignored).
