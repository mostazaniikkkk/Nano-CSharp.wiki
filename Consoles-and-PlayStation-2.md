# Consoles and PlayStation 2

Nano C# is designed to run on small machines: consoles of the PlayStation 2,
GameCube and Xbox generation, and embedded devices. It is developed and
tested on PCs and on the PlayStation 2 (the weakest of those consoles), in
PCSX2, through [PS2Rust](https://github.com/mostazaniikkkk/PS2Rust).

## The build

Compile the scripts on the development machine and ship bytecode; the
console only needs the VM:

```toml
# Cargo.toml of the game
[dependencies]
nanocs = { path = "...", default-features = false }   # VM only: no compiler, no_std

[build-dependencies]
nanocs = { path = "..." }                               # the compiler, for build.rs

# The VM built for size: on the PlayStation 2 it runs as fast as at
# opt-level 3 and is 130 KB smaller.
[profile.release.package.nanocs]
opt-level = "s"
```

```rust
// build.rs: every script compiled to bytes embedded in the executable
fn main() {
    let src = std::fs::read_to_string("scripts/game.ncs").unwrap();
    let out = nanocs::compile(&[("game.ncs", src.as_str())], &nanocs::Options::default())
        .unwrap_or_else(|e| panic!("{}", e));          // compile errors fail the build
    let path = format!("{}/game.ncb", std::env::var("OUT_DIR").unwrap());
    std::fs::write(&path, out.module.to_bytes(true)).unwrap();
    println!("cargo:rerun-if-changed=scripts/game.ncs");
}
```

```rust
// The game
static GAME: &[u8] = include_bytes!(concat!(env!("OUT_DIR"), "/game.ncb"));

let mut vm = Vm::new(config);
register_natives(&mut vm);
vm.load_bytes(GAME)?;
```

`ps2/build.rs` in the repository does exactly this for the test programs.
Modules are little-endian and contain no pointers, so the same bytes work on
every machine, big-endian ones included.

## Features for small targets

| Feature | Off on a console because |
| --- | --- |
| `compiler` | scripts are compiled at build time |
| `std` | there may be no standard library; without it Nano C# is `no_std` + `alloc` and has its own math routines |
| `unicode` | the case tables of `string.ToUpper` / `ToLower` cost about 15 KB; without it they convert ASCII only |

The VM needs a global allocator (`alloc`). It can instead use one given in
`Config::allocator` (a `realloc`-style function, `lua_Alloc` style), for
instance to put the script heap in its own memory region.

## Memory

- **Code**: the VM adds about **215 KB** to a PlayStation 2 executable
  (with `opt-level = "s"`, without the compiler); see the breakdown below.
- **Stacks**: allocated once when the VM is created. The defaults are 4 KB
  of reference stack, 16 KB of value stack and 3 KB of call frames on a
  32-bit console; set `stack_refs`, `stack_values` and `max_frames` in
  `Config` to fit your scripts (running out throws `StackOverflowException`,
  which the script can catch).
- **Heap**: grows as needed. `Config::heap_limit` caps it: past the limit,
  allocations throw `OutOfMemoryException` instead of exhausting the
  console's memory. Small objects come from 4 KB blocks of size classes.
- **Modules**: a small program that uses `List<int>` compiles to 5.5 KB;
  only the library code a program uses is included. `strip` (the `true` in
  `to_bytes(true)`) leaves out line numbers.

Measured size of what the VM adds to the executable (`python
tools/measure_ps2_size.py`, PlayStation 2, `opt-level = "s"`): the harness
executable with the VM and one small program, against one that only prints.

| Part | KB |
| --- | ---: |
| Interpreter and memory manager | 51 |
| Module loader and host API | 29 |
| Library natives | 24 |
| Software `double` math | 14 |
| Number formatting and parsing | 12 |
| Other Nano C# code | 4 |
| Rust `core` and `alloc` (number printing and parsing, formatting, strings) | 47 |
| Software 64-bit and float arithmetic (`compiler_builtins`) | 11 |
| Other runtime code and constants without a symbol | 23 |
| The test harness that drives the VM (not part of the VM) | 10 |
| **Total** | **225** |

So the VM itself is about 215 KB, 135 KB of it Nano C#'s own code.

Measured the same way, the total is 355 KB at `opt-level = 3` (and no
faster on the PlayStation 2), and 214 KB at `"z"` (but 25% slower).

## Floating point

Nano C# keeps C#'s numeric types and rules on every machine: `float` is
32-bit, `double` is 64-bit, `long` is 64-bit, and `6.0` is a `double`. What
the hardware does underneath differs:

- **`float`** runs on the console's FPU. The PlayStation 2's FPU is not
  IEEE 754: it has **no NaN and no infinities** (it clamps to the largest
  value), and it **rounds toward zero**, so the last bit of a result can
  differ from a PC. `1f / 0f` does not give `Infinity` there. Write game
  code that does not depend on the last bit or on special values; the
  tests of Nano C# compare PC and PS2 output line by line, so their own
  float output avoids those cases.
- **`double` and `long`** have no hardware support on the PlayStation 2 (and
  `double` none on several consoles of the time): they are computed in
  software, correctly (IEEE 754 for `double`), and about ten times slower.
  Compile with `ncsc --warn-64bit` or `Options::warn_64bit` to get a warning
  for every use in your code.
- The math library (`MathF.Sin`...) is implemented in Nano C# itself where
  there is no `std`, with a fast single-precision path for `Sin` / `Cos`.

## Performance on the PlayStation 2

Times per operation are on the [Performance](Performance) page. In short: a
float addition takes about 125 ns, a method call 270 ns, creating an object
1.5 µs. A script that runs a few thousand operations per frame costs a
millisecond or two of the 16.7 ms of a 60 Hz frame.

## Verifying on the console

The repository runs every test program on the PC and in PCSX2 and checks
that both print exactly the same:

```
python tools/verify_ps2.py --emulator "path/to/pcsx2-qt.exe"
python tools/measure_ps2_size.py
```

`verify_ps2.py` builds `ps2/` for both machines, runs it on the console
through PS2Rust's `cargo ps2`, compares the output of 69 programs line by
line (including a leak check after each) and prints the benchmark.
`--squirrel` adds the timings of the Squirrel VM of the RustyDesert engine
for comparison.
