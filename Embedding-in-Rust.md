# Embedding in Rust

The `nanocs` crate is the whole language: the compiler (feature
`compiler`, on by default) and the virtual machine. A host creates a `Vm`,
registers its native functions, loads a module and calls into it through a
stack, in the manner of Lua.

```toml
[dependencies]
nanocs = { path = "../nanocs/crates/nanocs" }
```

| Feature | Default | |
| --- | --- | --- |
| `compiler` | on | `nanocs::compile`, `Vm::load_source` and [libraries](Libraries). Leave it out where you only load precompiled modules. |
| `std` | on | Uses the platform's math library and implements `std::error::Error`. Without it the crate is `no_std` + `alloc` and has its own math. |
| `unicode` | on | `string.ToUpper` / `ToLower` for every alphabet (about 15 KB); without it, ASCII only. |

## A complete host

<!-- check: rust -->
```rust
use nanocs::{compile, Config, Ctx, Options, Thrown, Vm};

const SCRIPT: &str = r#"
using System;

namespace Game
{
    public static class Host
    {
        public static extern int Add(int a, int b);
        public static extern void Log(string message);
    }

    public class Enemy
    {
        public string Name;
        public int Hp = 10;
        public static int Alive;

        public Enemy(string name) { Name = name; Alive++; }

        public int Hit(int damage)
        {
            if (damage < 0) throw new ArgumentException("negative damage");
            Hp = Host.Add(Hp, -damage);
            Host.Log(Name + " has " + Hp + " hp");
            return Hp;
        }
    }
}
"#;

// The native behind `public static extern int Add(int a, int b);`.
fn host_add(c: &mut Ctx) -> Result<(), Thrown> {
    let sum = c.arg_int(0) + c.arg_int(1);
    c.ret_int(sum);
    Ok(())
}

fn host_log(c: &mut Ctx) -> Result<(), Thrown> {
    println!("[script] {}", c.arg_str(0));
    Ok(())
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Compile (on the PC; a console loads precompiled bytes instead).
    let out = compile(&[("game.ncs", SCRIPT)], &Options::default())?;

    let mut vm = Vm::new(Config::default());
    vm.register("Game.Host.Add", host_add);
    vm.register("Game.Host.Log", host_log);
    vm.load(out.module)?; // runs the static initializers

    // new Enemy("orc"), kept alive with a handle.
    let enemy = vm.find_class("Game.Enemy").expect("Game.Enemy");
    vm.push_str("orc");
    vm.construct(enemy, 1)?; // stack: [orc]
    let orc = vm.pin(-1);
    vm.pop(1); // stack: []

    // orc.Hit(4)
    let hit = vm.find_method(enemy, "Hit").expect("Enemy.Hit");
    vm.push_pinned(orc); // the receiver comes first
    vm.push_int(4);
    vm.pcall(hit)?; // the arguments are replaced by the result
    println!("Hit returned {}", vm.to_int(-1));
    vm.pop(1);

    // Fields and static fields, by name.
    vm.push_pinned(orc);
    vm.get_field(-1, "Name")?;
    vm.get_field(-2, "Hp")?;
    println!("{} {}", vm.to_string(-2).unwrap(), vm.to_int(-1));
    vm.pop(3);
    vm.get_static(enemy, "Alive")?;
    println!("alive: {}", vm.to_int(-1));
    vm.pop(1);

    // A script exception comes back as an Error.
    vm.push_pinned(orc);
    vm.push_int(-1);
    if let Err(e) = vm.pcall(hit) {
        println!("{}", e);
    }

    vm.unpin(orc);
    println!("objects left: {}", vm.close());
    Ok(())
}
```

```text
[script] orc has 6 hp
Hit returned 6
orc 6
alive: 1
System.ArgumentException: negative damage
   at Game.Enemy.Hit (line 22)
objects left: 0
```

## The steps

1. **Create a VM**: `Vm::new(Config::default())`. A VM is independent of
   every other: one per script context.
2. **Register natives** with `vm.register("Namespace.Type.Method", f)` for
   every `extern` method of the scripts, before loading. See
   [Native Functions](Native-Functions).
3. **Load one module**: `vm.load(module)` (from `compile`),
   `vm.load_bytes(&bytes)` (a `.ncb`), or `vm.load_source(&[(name, text)])`
   (compile and load; `vm.load_source_with(files, &[&lib])` also links
   [libraries](Libraries)). Loading validates the module, checks that every native
   is registered (the error lists the missing ones), and runs the static
   initializers. A VM loads one module.
4. **Call scripts** through the stack, as often as you like.
5. **Close**: `vm.close()` frees everything and returns the number of
   objects still alive (always 0; tests check it). Dropping the VM does the
   same without the count.

## The stack

Values are pushed, calls take their arguments from the top and leave their
results there. An index is 1-based from the bottom, or negative from the
top (-1 is the top).

| Push | Read | |
| --- | --- | --- |
| `push_int`, `push_long`, `push_float`, `push_double`, `push_bool` | `to_int`, `to_long`, `to_float`, `to_double`, `to_bool` | numbers convert between each other when read |
| `push_str`, `push_null` | `to_string(idx) -> Option<String>`, `is_null` | |
| `push_copy(idx)` | `kind(idx) -> ValueKind` | `None`, `Int`, `Long`, `Float`, `Double`, `Bool`, `Null`, `String`, `Object`, `Array`, `Delegate`, `Iterator` |
| `push_pinned(handle)` | `class_of_value(idx)`, `len(idx)`, `array_get(idx, i)` | |
| | `top()`, `pop(n)` | |

## Calling

| Method | |
| --- | --- |
| `find_function("Namespace.Type.Method")` | a static method |
| `find_class("Namespace.Type")`, `find_method(class, "Name")` | a method of a class or of its bases; overrides are found on the most derived class first, so look it up on the object's own class (`class_of_value`) |
| `find_method_sig(class, "Name", "int,float")` | one overload by its parameter types |
| `pcall(func)` | calls with the arguments on top of the stack (the receiver first); they are replaced by the results; an uncaught exception is returned as an `Error` |
| `call(func)` | the same, but an exception stays pending (`Err(Thrown)`): the form natives use, so that the exception goes on to the script that called them |
| `construct(class, nargs)` | `new`: runs the constructor that takes the `nargs` values on top; they are replaced by the object |
| `new_object(class)` | an object with zeroed fields, without running a constructor |
| `pcall_delegate(idx, nargs)`, `call_delegate(idx, nargs)` | invokes the delegate at `idx` |

Arguments are type-checked against the method; a struct argument or
result is passed as its fields, one stack value each (a `Vector3` is three
floats). On an error the arguments are gone and nothing is pushed.

Look methods and classes up once (at load time) and keep the `FuncId` and
`ClassId`: they are plain integers, valid as long as the VM.

## Objects and fields

- `get_field(idx, "Name")` pushes a field of the object at `idx`;
  `set_field(idx, "Name")` pops the top value into it. Struct fields take
  one stack value per component.
- `get_static(class, "Name")`, `set_static(class, "Name")` do the same for
  static fields.
- `class_name(class)`, `class_parent(class)`, `is_subclass(c, base)` and
  `class_fields(class)` describe classes.

## Keeping objects alive: pins

A value on the stack is alive while it is there. To keep an object between
calls (a script attached to a game object, a coroutine, a callback),
**pin** it: `let h = vm.pin(idx)` returns a handle (a `u32`) and keeps the
object alive until `vm.unpin(h)`; `vm.push_pinned(h)` pushes it again.
Never keep raw stack indices between calls.

## Errors

`Error` holds `kind` (the exception class, such as
`System.NullReferenceException`, or `Host` for misuses of the API),
`message`, and `trace`: the frames from the innermost one, as
`(function, line)`. Its `Display` is the format shown above. Lines are
missing if the module was built with `strip`. A compile error is a
`CompileError` with `file`, `line` and `message`.

## Configuration

`Config` fields (all optional through `Config::default()`):

| Field | Default | |
| --- | --- | --- |
| `stack_refs` | 1024 | reference stack, in slots |
| `stack_values` | 2048 | value stack, in 8-byte slots |
| `max_frames` | 200 | maximum call depth |
| `heap_limit` | 0 | bytes of script heap; 0 is unlimited; past it scripts get `OutOfMemoryException` |
| `auto_collect` | true | run the cycle collector when candidates pile up |
| `collect_threshold` | 512 | candidates that trigger it |
| `allocator` | `None` | an `Allocator { realloc, ud }`, `lua_Alloc` style |
| `small_object_pool` | true | serve objects of up to 128 bytes from size-class free lists |

`Options` for the compiler: `warn_64bit` (warnings in `Output::warnings`
for `long` / `double` arithmetic) and `no_inline` (keep every call in stack
traces).

## Other host services

| Method | |
| --- | --- |
| `set_print(f)` | where `Console.Write` goes (default: standard output with `std`, nowhere without) |
| `set_clock(f)` | microseconds, for `Stopwatch` and `Environment.TickCount` (default: the platform clock with `std`, 0 without) |
| `set_userdata(ptr)`, `userdata()` | a pointer for natives (`ctx.host::<T>()`) |
| `collect()` | run the cycle collector now; returns the objects freed |
| `memory_used()`, `object_count()` | heap statistics |
| `resume(idx)`, `push_current(idx)` | drive coroutines (see [Engine Integration](Engine-Integration#coroutines)) |
| `module()` | the loaded module: its classes, functions, natives |

## Threads

A `Vm` is not `Send`: use it from one thread. Several VMs can run on
different threads, each with its own module.
