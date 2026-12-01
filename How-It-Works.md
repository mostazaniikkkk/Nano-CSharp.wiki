# How It Works

An overview of the implementation, for people who want to understand the
performance characteristics or work on Nano C# itself. The code is in
`crates/nanocs/src`.

## Pipeline

```
.ncs source ──lexer──> tokens ──parser──> syntax tree ──compiler──> Module ──to_bytes──> .ncb
                                                                      │
                                                     Vm::load <───────┘ (or from_bytes)
```

| File | Role |
| --- | --- |
| `lexer.rs`, `parser.rs`, `ast.rs` | source to syntax tree |
| `compiler/` | type checking and code generation, in one pass |
| `library.rs` | libraries (`.nd`): packing, the file format, versions |
| `prelude.ncs`, `numerics.ncs` | the standard library, in Nano C# |
| `bytecode.rs` | instructions, the `Module`, its serialization, the disassembler |
| `vm.rs` | the interpreter, reference counting, the cycle collector, the allocator |
| `api.rs` | the host API (stack, calls, fields, pins) |
| `natives.rs` | library functions implemented in Rust |
| `fmath.rs`, `numfmt.rs` | software math, number formatting and parsing |

## The compiler

- **One pass over the syntax tree** checks the types and emits register
  bytecode. Overloads are resolved with a dry run: candidate arguments are
  typed without keeping the code, then the best candidate is emitted.
- **Generics are monomorphized on demand.** Compilation starts from the
  program's own non-generic types; every instantiation they reach
  (`List<int>`, `Max<float>`) is compiled when first used. That is also what
  keeps unused library code out of the module: the library is compiled
  together with every program, but only what is reachable is emitted.
- **Inlining.** Small non-virtual methods (property getters and setters,
  operators of small structs, short helpers) are expanded at the call
  site, up to a size and depth limit. A constructor of a struct that only
  assigns its fields becomes direct register writes.
- **Peepholes.** Moves are retargeted so results land where they are
  needed, and three float operations on consecutive registers (the three
  components of a `Vector3`) become one vector instruction.
- **Closures** get one environment object per scope that has captured
  variables; **iterators** become generator frames that the VM suspends and
  resumes; **`finally`** blocks are copied to every exit path; exception
  handlers are tables of code ranges.
- The compiler also proves which classes can never be part of a reference
  cycle, for the collector (see [Memory Management](Memory-Management)).

## The virtual machine

**Registers.** Each call frame has a window of registers on two stacks:

- a **reference stack**, where every slot owns one reference count;
- a **value stack** of untagged 8-byte slots (an `int`, a `float`, a
  `double`...). The compiler knows what each slot holds, so values carry no
  type tag and no checks.

Structs are flattened into consecutive registers and into object slots: a
`Vector3` is three value registers, never a heap object.

**Instructions** are 32 bits: an 8-bit opcode and three 8-bit operands
(`op | a << 8 | b << 16 | c << 24`), or a 16-bit operand for constants and
jumps; a few take extra words. They are typed: `ADDI` adds ints, `ADDF`
adds floats, `ADDF3` adds two `Vector3`s. Here is what the compiler
produces for a method and a loop (`ncsc dis`):

<!-- skip -->
```csharp
public void Step(float dt) { Position += Velocity * dt; }   // Vector3 fields

public static int Sum(int[] values)
{
    int s = 0;
    foreach (int v in values) s += v;
    return s;
}
```

```
fn 9 Mover.Step  (R 1, V 17)
     0  GETF       1   0   0      ; Position.X, Y, Z and Velocity.X, Y, Z
     1  GETF       2   0   1      ;   to value registers 1..6
     2  GETF       3   0   2
     3  GETF       4   0   3
     4  GETF       5   0   4
     5  GETF       6   0   5
     6  MULF3S     7   4   0      ; Velocity * dt, three components at once
     7  MULF       8   5   0      ;   (the two skipped instructions stay)
     8  MULF       9   6   0
     9  ADDF3     10   1   7      ; Position + ...
    10  ADDF      11   2   8
    11  ADDF      12   3   9
    12  SETF       0   0  10      ; store back
    13  SETF       0   1  11
    14  SETF       0   2  12
    15  RET        0   0   0
fn 10 Mover.Sum  (R 2, V 6)
     0  LDI        0   0   0      ; s = 0
     1  MOVR       1   0   0
     2  LDI        1   0   0      ; i = 0
     3  LEN        2   1   0      ; n = values.Length
     4  JMP        3   0   0      ; -> 8
     5  GETE4      4   1   1      ; v = values[i]
     6  ADDI       0   0   4      ; s += v
     7  ADDIK      1   1   1      ; i++
     8  JLTI       1   2   1  [-5] ; if (i < n) goto 5
    10  RET        0   0   0
```

**Calls** pass arguments in an overlapping window, as Lua does: the caller
evaluates the arguments into the registers right above its own, which
become the first registers of the callee. A frame record is four words
(16 bytes on a 32-bit console). A call is one instruction:

- `CALL` for a known method,
- `CALLV` for a virtual method (an index into the class's table),
- `CALLI` for an interface method (an inline cache at the call site
  remembers the last class and its method),
- `CALLN` for a native, `CALLD` for a delegate.

**Natives** get a `Ctx` that maps argument numbers to registers; there is no
copying of arguments to a separate stack.

**Math** functions (`MathF.Sin`, `Math.Sqrt`...) are one instruction
(`MATH`), and converting an int to a string is one instruction (`ITOS`).

## Memory

Objects have a header with their reference count, their class and flags.
Every store to a reference register or slot adjusts counts; objects are
freed when their count reaches zero, and freeing an object releases what it
references. Objects of classes that are not provably acyclic become
candidates for the cycle collector when a reference to them is dropped
without freeing them; the collector (Bacon and Rajan's synchronous trial
deletion) runs when candidates pile up, with a threshold that adapts to how
productive the last run was. Objects of up to 128 bytes come from
size-class free lists in 4 KB blocks. See [Memory Management](Memory-Management).

## Modules (`.ncb`)

A module holds the string constants, the numeric constants, the functions
(code, frame sizes, parameter and result types, exception handlers, line
numbers unless stripped), the classes (parent, slots, which slots hold
references, virtual table, interface table), array and delegate types, the
names of the natives it needs, and the static initializers to run.

The file starts with `NCSB` and a version number; everything is
little-endian with fixed-size integers, so a module is the same on every
machine. Loading checks its structure (the function, class and method
indices of its tables, frame sizes, exception handlers), but not each
instruction: the check catches corrupt files, not hostile ones. As with Lua
bytecode, load only modules you trust.
