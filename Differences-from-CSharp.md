# Differences from C#

The goal of Nano C# is that code written for it reads as C#, and that
everyday C# works unchanged. This page lists every known difference in one
place. Most missing features are **compile errors**, so code never silently
means something else; the few behaviour differences are marked as such.

## Not supported (compile errors)

**Types and declarations**

- `decimal`, `ulong`, `nint` / `nuint`, `dynamic`
- nullable value types (`int?`)
- tuples (`(int, string)`), deconstruction, anonymous types, records
- multidimensional arrays (`int[,]`): use jagged arrays (`int[][]`)
- `partial` types, extension methods, local functions, destructors
- default interface methods, static members, events and fields in
  interfaces
- custom event accessors (`add { } remove { }`)
- generic virtual methods, types nested inside generic types
- instance field initializers in structs
- `ref` locals and returns, `out _` discards, pointers and `unsafe` code
- verbatim identifiers (`@class`), top-level statements

**Statements and expressions**

- `async` / `await`, LINQ and query syntax, `lock`, `goto` (including
  `goto case`), `checked`, `using` declarations (`using var x = ...;`)
- `switch` expressions, patterns other than `is T`, `is T x`, `is null` and
  `is not null`, `case` patterns and `when` guards, exception filters
- `throw` expressions (`x ?? throw ...`), the null-conditional indexer
  (`a?[i]`), `?.` on a member of value type (it would need `int?`)
- index initializers (`new Dictionary<K, V> { ["a"] = 1 }`), target-typed
  `new()`, `with` expressions, ranges and indices from the end (`a[1..^1]`)
- `typeof`, `GetType()`, `sizeof`, `stackalloc`, `nameof` of a generic type
- raw string literals (`"""..."""`)
- `using` aliases and `using static`

**Program**

- the entry point used by `ncsc` takes no parameters (no
  `Main(string[] args)`); a host calls any method it wants.

## Behaves differently

**Generics are templates.** Each instantiation is compiled separately
(that is why they cost nothing at run time), a generic body is checked
when it is instantiated, and `where` constraints are accepted but not
enforced. See [Generics](Generics).

**Strings are UTF-8.** `Length` and the indexer count bytes: they agree
with C# for ASCII text only. `char.ToUpper` / `ToLower` and the `char.Is...`
methods handle ASCII (`char.IsLetter` also counts every character above
127 as a letter); `string.ToUpper` / `ToLower` handle every alphabet with
the `unicode` feature, ASCII only without it. All string comparisons are
ordinal.

**Numbers.** Arithmetic is always unchecked (integers wrap; `unchecked` is
accepted). Formatting and parsing use the invariant culture. Fixed-point
formats round the shortest decimal form of the number, half away from zero
(`1.005.ToString("F2")` is `1.01`; .NET prints `1.00`). `double.Parse` is
exact up to 15 significant digits. On consoles, `float` follows the
hardware (the PlayStation 2 has no NaN or infinities and rounds toward
zero) and `double` / `long` are computed in software. See
[Consoles and PlayStation 2](Consoles-and-PlayStation-2#floating-point).

**Memory.** Reference counting plus a cycle collector instead of a tracing
garbage collector: objects are freed as soon as they are unreachable.
There are no finalizers. `GC.Collect()` runs the cycle collector. See
[Memory Management](Memory-Management).

**Structs** cannot be converted to an interface type (that would be boxing
to an interface); generic methods constrained to the interface work and do
not box.

**`ref` and `out`** are passed by copy in, copy out. It only shows if the
callee reads the original variable through another path while it runs.
`in` parameters are accepted and passed by value.

**Static fields** are initialized when the module is loaded, in dependency
order, not on first use of the class.

**`foreach`** does not call `Dispose` on the enumerator, and changing a
collection while iterating over it is not detected (C# throws
`InvalidOperationException`).

**Exceptions.** `StackOverflowException` and `OutOfMemoryException` can be
caught. Stack traces omit small methods that the compiler inlined (compile
with `--no-inline` to keep them). `Exception.ToString()` is
`"Class: message"`, without the inner exception and the trace.

**Attributes** are parsed and ignored, so `[Flags]` does not change how
an enum prints. **Preprocessor lines** (`#if`, `#region`...) are skipped;
there is no conditional compilation.

**Access.** The program and each [library](Libraries) are assemblies, and
`internal` works as in C#. A `protected` nested type can also be named
outside the classes derived from its outer class. `init` accessors behave
like `set`.

**Libraries** (`.nd`) take the place of DLLs, with differences listed in
[Libraries](Libraries#differences-from-net-assemblies): they are linked
when the program is compiled, not loaded at run time, and two assemblies
cannot declare a type with the same full name.

**Library details.** `Random` produces a different sequence from .NET for
the same seed. `Stopwatch.ElapsedTicks` are microseconds and there is no
`Elapsed`. `Dictionary.Keys` and `Values` return new `List`s. `HashSet` has
no set operations. See [Standard Library](Standard-Library#what-is-not-there)
for what is missing.

## Accepted although C# rejects it

Nano C# does not report a few things that C# reports as errors. Valid C#
code is not affected, but code written only for Nano C# might not compile
with C#:

- a `switch` section without `break` falls through to the next one;
- a nested block can declare a local with the name of an outer one;
- an explicit interface implementation can be called on the class itself.

## Implicit imports

`System`, `System.Collections` and `System.Collections.Generic` are
available in every file without `using`.
