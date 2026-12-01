# Contributing

## Layout

| Path | What |
| --- | --- |
| `crates/nanocs/src` | the language (see [How It Works](How-It-Works)) |
| `crates/nanocs/tests` | language and host API tests |
| `crates/nanocs/examples` | the example engine |
| `crates/nanocs-ffi` | the C API, its header and its C test |
| `crates/ncsc` | the command line |
| `ps2/` | the PlayStation 2 harness: test programs and benchmarks, also runnable on the PC |
| `tools/` | verification scripts |
| `wiki/` | this documentation |

## Tests

```
cargo test --workspace            # the language, the host API, the C API from Rust
python tools/test_c_api.py        # builds the library and runs the C host (needs a C compiler)
python tools/check_wiki.py        # compiles and runs every code sample of the wiki
python tools/verify_ps2.py        # PC and PlayStation 2 must print exactly the same
python tools/measure_ps2_size.py  # how much code the VM adds on the console
```

- The language tests (`crates/nanocs/tests/lang_*.rs`) are Nano C# programs
  with their expected output. Every test also checks that closing the VM
  leaves no object alive.
- `tools/gen_ps2_programs.py` extracts those programs into
  `ps2/programs/`, so that `verify_ps2.py` runs the same tests on the
  console. Regenerate them after adding tests.
- `tools/check_wiki.py` checks the wiki: every `csharp` block is compiled
  (and run, when it has a `Main`; a `text` block right after it is its
  expected output), every block marked `<!-- check: rust -->` or
  `<!-- check: c -->` is built and run against the library. Mark a block
  `<!-- skip -->` only when it cannot stand alone, and
  `<!-- error: message -->` when it shows a compile error. A block marked
  `<!-- library: Name 1.0.0 -->` is packed as a library, and the blocks
  after it on the same page are compiled with it.
- `verify_ps2.py` needs [PS2Rust](https://github.com/mostazaniikkkk/PS2Rust)'s
  `cargo ps2` and PCSX2 (`--emulator` or the `PCSX2_EXE` environment
  variable).

## Guidelines

- **C# first.** A feature either works as in C#, or is a compile error with
  a clear message, or is listed in [Differences from C#](Differences-from-CSharp).
  Accepting C# syntax and silently doing something else is a bug.
- **Small and fast.** The VM must stay small enough for a PlayStation 2
  and fast on it: measure (`verify_ps2.py`, `measure_ps2_size.py`) before
  and after a change to the VM.
- **`no_std`.** The VM crate builds without `std`; only the `std` feature
  may use it.
- **English** everywhere: code, messages, documentation.
- New library code goes in `prelude.ncs` / `numerics.ncs` when it can be
  written in Nano C#, and in `natives.rs` when it must be native.

## Publishing the wiki

These pages are plain Markdown in the format of a GitHub wiki (`Home.md`,
`_Sidebar.md`, links by page name). To publish them, create the wiki on
GitHub (one page from the web interface creates its repository), then:

```
git clone https://github.com/<owner>/<repo>.wiki.git
cp wiki/*.md <repo>.wiki/
cd <repo>.wiki && git add . && git commit -m "Documentation" && git push
```
