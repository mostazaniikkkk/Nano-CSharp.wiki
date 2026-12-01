# Performance

## Benchmark on the PlayStation 2

Measured in PCSX2 1.7.4 with `python tools/verify_ps2.py --squirrel`:
nanoseconds per operation, with the cost of the loop subtracted. The
comparison is the Squirrel implementation of the RustyDesert engine (a
register VM written in Rust, built for the same console), running the
equivalent script. Smaller is better.

| Operation | Nano C# | Squirrel |
| --- | ---: | ---: |
| empty loop, per iteration | 250 | 407 |
| add two local floats | 126 | 261 |
| add two local vectors | 167 | 311 |
| vector * float | 324 | 307 |
| read a vector component | 119 | 281 |
| write a vector component | 126 | 697 |
| read a field of an object | 140 | 363 |
| read an array element | 259 | 400 |
| read a field through `this` | 266 | 626 |
| read a static / global | 252 | 629 |
| call a (small) method | 266 | 2657 |
| call a virtual method | 1098 | 2657 |
| call through an interface | 1055 | - |
| call a static function | 225 | 2560 |
| `sin` | 864 | 2175 |
| call a lambda | 1240 | 2298 |
| create a vector | 379 | 1823 |
| create an object / table | 1548 | 8890 |
| concatenate a string and a number | 3745 | 6326 |
| append to a list / array | 1629 | 3380 |
| `List<int>` indexer | 994 | - |
| `Dictionary<int,int>` lookup | 4548 | - |

The PlayStation 2's Emotion Engine runs at 294 MHz, so 250 ns is about 74
cycles; a 60 Hz frame is 16.7 ms.

## Why it is fast

- **Static types**: registers are untagged and instructions are typed, so
  `a + b` on floats is one instruction with no type checks.
- **Value types in registers**: vectors and your own structs are never
  allocated, and their operators are inlined.
- **Inlining**: property accessors and small methods cost nothing (the
  "call a small method" row is an inlined call).
- **Cheap calls**: arguments are passed in an overlapping register window,
  frames are 16 bytes, and method tables are resolved at compile time.
- **Reference counting with a compile-time acyclic analysis**: most objects
  never involve the cycle collector, and freeing is immediate.
- **Small object pool**: allocations of up to 128 bytes take a few
  instructions.

## Writing fast scripts

1. Use `float`, `int` and `MathF`. On consoles, `double` and `long` are
   emulated; `ncsc --warn-64bit` finds them.
2. Use structs for small values (positions, colors, handles) and the
   `System.Numerics` types for vectors.
3. Do not allocate in code that runs every frame: reuse lists with
   `Clear()`, create delegates once, avoid string concatenation for text that
   does not change, use `StringBuilder` for text that does.
4. Prefer non-virtual methods in hot paths; a virtual or interface call
   costs about four times a direct one, and it cannot be inlined.
5. Index `List<T>` and arrays with `for`, or use `foreach` on them (it
   compiles to the same loop). `foreach` on other collections creates an
   enumerator.
6. Prefer integer and enum keys for dictionaries in hot paths.
7. Expose engine data as handle structs with `extern` members (see
   [Engine Integration](Engine-Integration)), and pass per-frame values in
   static fields or arguments.

## Size

See [Consoles and PlayStation 2](Consoles-and-PlayStation-2#memory) for the
code size of the VM and the memory it uses.
