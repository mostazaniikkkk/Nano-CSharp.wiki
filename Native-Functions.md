# Native Functions

Scripts call the host through `extern` methods: a method, property or
indexer accessor declared with `extern` and no body. The host provides the
body as a native function, registered by name before the module is loaded.

```csharp
namespace Game
{
    public static class Audio
    {
        public static extern void Play(string sound, float volume);
        public static extern bool IsPlaying(string sound);
    }

    public struct Sprite
    {
        public int Handle;
        public extern float Alpha { get; set; }   // get_Alpha / set_Alpha
        public extern void Show();
    }
}
```

## Names

A native is registered under the full name of its method:
`Namespace.Type.Method`. Property accessors are `get_Name` and
`set_Name`, indexers `get_Item` and `set_Item`, and nested types use dots
(`Game.World.Tile.Get`). When a type has several `extern` overloads with the
same name, add the parameter types to choose one:
`Game.Input.Pressed(int)`, `Game.Input.Pressed(string)`.

Loading a module fails, with the list of the missing names, if any
`extern` method declared by the program has no native registered (the
library's own natives are built in). `ncsc info` lists the natives a module
needs, with their parameter types:

```
$ ncsc info game.ncs
  ...
  native Game.World.Tile.Get(int)
  native Game.World.get_Item(int)
  native Game.World.set_Item(int,int)
  native Game.World.Pressed(int)
  native Game.World.Pressed(string)
```

## Arguments

Inside a native, arguments are numbered from 0, in declaration order, with
the receiver first for instance methods:

- a number, `bool`, `char` or enum is one argument, read with `arg_int`,
  `arg_long`, `arg_float`, `arg_double`, `arg_bool`;
- a string is one argument, read with `arg_str` (empty for `null`;
  `arg_is_null` tells them apart);
- an object, array or delegate is one argument; `push_arg(i)` pushes it on
  the stack, where the whole API can use it;
- **a struct counts as one argument per field**, flattened in order. For an
  instance method of a struct, the receiver's fields come first.

So for `public extern void Move(Vector3 delta)` in
`struct GameObject { int Index; int Gen; ... }`, the arguments are
`Index` (0), `Gen` (1), `delta.X` (2), `delta.Y` (3), `delta.Z` (4).

## Results

Results are numbered the same way: the return value first (one slot per
field for a struct), then each `out` parameter. `ret_int(v)` is
`ret_int_at(0, v)`; there are `ret_long`, `ret_float`, `ret_double`,
`ret_bool`, `ret_str` and their `_at` forms. To return an object, push it
on the stack and call `ret_popped_at(i)`.

## Errors

A native throws a script exception by returning `Err(c.throw(message))`
(an `InvalidOperationException`) or
`Err(c.throw_class("System.ArgumentException", message))` (any class
derived from `System.Exception`). The script can catch it; if it does not,
the host gets it from `pcall` with the stack trace of the script.

## Calling back into the script

A native can use the whole API through `c.vm`: call a delegate it received,
call a method, create objects. Use `call` / `call_delegate` (not the `p`
forms): if the script throws, `?` passes the exception on to the script
that called the native.

## A worked example

<!-- check: rust -->
```rust
use nanocs::{Config, Ctx, Thrown, Vm};

const SCRIPT: &str = r#"
using System;
using System.Numerics;

namespace Game
{
    public struct Body
    {
        public int Id;
        public extern Vector3 Position { get; set; }
        public static extern bool TryFind(string name, out Body body);
        public static extern int Count(Func<int, bool> filter);
    }

    public static class Test
    {
        public static void Run()
        {
            if (Body.TryFind("crate", out Body b))
            {
                b.Position += new Vector3(1f, 0f, 0f);
                Console.WriteLine("crate at " + b.Position);
            }
            Console.WriteLine(Body.TryFind("ghost", out Body g));
            Console.WriteLine(Body.Count(id => id > 0));
            try
            {
                Body.Count(id => Fails(id));
            }
            catch (InvalidOperationException e)
            {
                Console.WriteLine("caught: " + e.Message);
            }
            try
            {
                var ghost = new Body { Id = 9 };
                ghost.Position = Vector3.Zero;
            }
            catch (ArgumentException e)
            {
                Console.WriteLine("caught: " + e.Message);
            }
        }

        static bool Fails(int id)
        {
            if (id == 2) throw new InvalidOperationException("filter failed on " + id);
            return true;
        }
    }
}
"#;

struct World {
    names: Vec<&'static str>,
    positions: Vec<[f32; 3]>,
}

fn world<'a>(c: &'a mut Ctx) -> &'a mut World {
    unsafe { c.host::<World>() }
}

// bool TryFind(string name, out Body body): results are the bool, then the out struct.
fn body_try_find(c: &mut Ctx) -> Result<(), Thrown> {
    let name = c.arg_str(0).to_string();
    let found = world(c).names.iter().position(|n| *n == name);
    c.ret_bool_at(0, found.is_some());
    c.ret_int_at(1, found.map(|i| i as i32).unwrap_or(-1));
    Ok(())
}

// Vector3 get_Position(): the receiver is the struct's field (Id), the result three floats.
fn body_get_position(c: &mut Ctx) -> Result<(), Thrown> {
    let id = c.arg_int(0) as usize;
    let Some(p) = world(c).positions.get(id).copied() else {
        return Err(c.throw_class("System.ArgumentException", "no such body"));
    };
    c.ret_float_at(0, p[0]);
    c.ret_float_at(1, p[1]);
    c.ret_float_at(2, p[2]);
    Ok(())
}

// void set_Position(Vector3 value): Id, then the three floats of the value.
fn body_set_position(c: &mut Ctx) -> Result<(), Thrown> {
    let id = c.arg_int(0) as usize;
    let p = [c.arg_float(1), c.arg_float(2), c.arg_float(3)];
    match world(c).positions.get_mut(id) {
        Some(slot) => *slot = p,
        None => return Err(c.throw_class("System.ArgumentException", "no such body")),
    }
    Ok(())
}

// int Count(Func<int, bool> filter): calls the delegate for every body.
fn body_count(c: &mut Ctx) -> Result<(), Thrown> {
    let n = world(c).names.len();
    let mut count = 0;
    c.push_arg(0); // the delegate
    for id in 0..n {
        c.vm.push_int(id as i32);
        c.vm.call_delegate(-2, 1)?; // a script exception goes back to the script
        if c.vm.to_bool(-1) {
            count += 1;
        }
        c.vm.pop(1);
    }
    c.vm.pop(1);
    c.ret_int(count);
    Ok(())
}

fn main() {
    let mut w = World { names: vec!["floor", "crate", "lamp"], positions: vec![[0.0; 3]; 3] };
    let mut vm = Vm::new(Config::default());
    vm.set_userdata(&mut w as *mut World as *mut u8);
    vm.register("Game.Body.TryFind", body_try_find);
    vm.register("Game.Body.get_Position", body_get_position);
    vm.register("Game.Body.set_Position", body_set_position);
    vm.register("Game.Body.Count", body_count);
    vm.load_source(&[("game.ncs", SCRIPT)]).unwrap_or_else(|e| panic!("{}", e));
    let run = vm.find_function("Game.Test.Run").unwrap();
    if let Err(e) = vm.pcall(run) {
        println!("{}", e);
    }
    drop(vm);
    println!("host sees the crate at {:?}", w.positions[1]);
}
```

```text
crate at <1, 0, 0>
False
2
caught: filter failed on 2
caught: no such body
host sees the crate at [1.0, 0.0, 0.0]
```

## Host data

`vm.set_userdata(ptr)` stores one pointer that every native gets back with
`unsafe { c.host::<T>() }`; keep the pointed-to value alive and do not
alias it while the VM runs. `vm.register_with_data(name, f, word)` gives a
native its own `usize` (`c.data`), to share one function between several
names.

## In C

The same rules hold in the C API: `nc_arg_*`, `nc_ret_*` with the result
index, `nc_push_arg`, `nc_ret_popped`, `return nc_throw(ctx, class, msg)`,
and `return nc_rethrow(ctx)` after a failed `nc_call` inside a native. See
[C API](C-API).
