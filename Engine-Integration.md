# Engine Integration

This page shows the patterns a game engine uses to expose itself to Nano C#
scripts. All of them come from the example engine,
`crates/nanocs/examples/engine.rs` with its script
`crates/nanocs/examples/scripts/game.ncs` (run it with
`cargo run -p nanocs --example engine`).

## Engine objects as handles

Engine objects (entities, sprites, sounds) live in the engine. Expose each
kind to scripts as a **struct holding a handle**, with `extern` members:

<!-- compile-only -->
```csharp
using System.Numerics;

namespace Engine
{
    public struct GameObject
    {
        public int Index;
        public int Gen;     // generation: detects handles to destroyed objects

        public extern string Name { get; }
        public extern Vector3 Position { get; set; }
        public extern bool IsValid { get; }
        public extern void Destroy();
        public static extern GameObject Create(string name);
    }

    class Program { static void Main() { } }
}
```

Why a struct:

- It is passed in registers: `gameObject.Position` is one native call that
  receives two ints and returns three floats. **Nothing is allocated**, and
  the script holds no pointer into the engine.
- The engine can destroy an object at any time. A stale handle is detected
  by its generation, and the native throws an exception the script can
  avoid with `IsValid`:

```rust
fn object<'a>(c: &'a mut Ctx) -> Result<&'a mut Object, Thrown> {
    let (index, gen) = (c.arg_int(0) as usize, c.arg_int(1));
    let alive = world(c).objects.get(index).map(|o| o.alive && o.gen == gen).unwrap_or(false);
    if !alive {
        return Err(c.throw("the game object was destroyed (check IsValid)"));
    }
    Ok(&mut world(c).objects[index])
}

fn go_get_position(c: &mut Ctx) -> Result<(), Thrown> {
    let p = object(c)?.position;
    c.ret_float_at(0, p[0]);
    c.ret_float_at(1, p[1]);
    c.ret_float_at(2, p[2]);
    Ok(())
}
```

`world(c)` returns the engine state given to the VM with
`vm.set_userdata` (see [Native Functions](Native-Functions#host-data)).

## Behaviours

Game logic is written as classes derived from an engine base class, with
virtual methods the engine calls:

<!-- skip -->
```csharp
public class Behaviour
{
    public GameObject gameObject;
    public bool enabled = true;
    public virtual void Start() { }
    public virtual void Update(float dt) { }
    public extern void StartCoroutine(IEnumerator routine);
}

public class Spinner : Behaviour
{
    public float Radius = 1f;
    float angle;

    public override void Update(float dt)
    {
        angle += MathF.PI * dt;
        gameObject.Position = new Vector3(MathF.Cos(angle), 0f, MathF.Sin(angle)) * Radius;
    }
}
```

The engine keeps each script instance pinned, and looks its methods up
**once**, on the object's own class (so the override is found), then calls
them every frame:

```rust
struct Script { handle: u32, start: FuncId, update: FuncId }

// When the script is created (here: from a List<Behaviour> the level built).
let class = vm.class_of_value(-1).unwrap();
scripts.push(Script {
    handle: vm.pin(-1),
    start: vm.find_method(class, "Start").unwrap(),
    update: vm.find_method(class, "Update").unwrap(),
});

// Every frame.
for s in &scripts {
    vm.push_pinned(s.handle);   // the receiver
    vm.push_float(dt);
    if let Err(e) = vm.pcall(s.update) {
        log_error(&e);          // one broken script does not stop the others
    }
}
```

Calling the resolved `FuncId` directly skips the virtual dispatch; it is
the cheapest way to call into a script.

Scripts can also be created by the engine: `vm.construct(class, nargs)`,
then push the fields of the handle in order and pop them into the struct
field with the object's index (for a two-int handle, the object is at -3):

```rust
vm.construct(spinner_class, 0)?;   // [spinner]
vm.push_int(index);
vm.push_int(gen);                   // [spinner, index, gen]
vm.set_field(-3, "gameObject")?;    // [spinner]
let handle = vm.pin(-1);
```

## Shared state

Static fields are the cheapest way to pass per-frame data to every script:

<!-- skip -->
```csharp
public static class Time
{
    public static float Delta;
    public static int Frame;
}
```

```rust
let time = vm.find_class("Engine.Time").unwrap();
vm.push_float(dt);
vm.set_static(time, "Delta").unwrap();
vm.push_int(frame);
vm.set_static(time, "Frame").unwrap();
```

For data that is read rarely, or that lives in the engine anyway, use
`extern static` properties instead (`public static extern float Delta { get; }`).

## Events and callbacks

Scripts subscribe to each other's events with ordinary C# (`+=`). For
events raised by the engine, the simplest way is a script method the engine
calls (`OnCollision(GameObject other)`, looked up like `Update`). When a
script hands the engine a callback, the native pins the delegate, and the
engine invokes it later:

```rust
// public static extern void OnKey(int key, Action callback);
fn on_key(c: &mut Ctx) -> Result<(), Thrown> {
    let key = c.arg_int(0);
    c.push_arg(1);
    let handle = c.vm.pin(-1);
    c.vm.pop(1);
    world(c).key_callbacks.push((key, handle));
    Ok(())
}

// When the key is pressed:
vm.push_pinned(handle);
if let Err(e) = vm.pcall_delegate(-1, 0) { log_error(&e); }
vm.pop(1); // the delegate stays on the stack after the call
```

Unpin the delegate when it is no longer needed.

## Coroutines

A coroutine is a script method returning `IEnumerator` (see
[Iterators and Coroutines](Iterators-and-Coroutines)). The native behind
`StartCoroutine` pins the iterator; every frame the engine resumes the
coroutines that are not waiting, and looks at what they yielded:

```rust
fn start_coroutine(c: &mut Ctx) -> Result<(), Thrown> {
    c.push_arg(1);                       // arg 0 is `this`, arg 1 the IEnumerator
    let handle = c.vm.pin(-1);
    c.vm.pop(1);
    world(c).coroutines.push(Coroutine { handle, wait: 0.0 });
    Ok(())
}

// Every frame:
let mut i = 0;
while i < world.coroutines.len() {
    if world.coroutines[i].wait > 0.0 {
        world.coroutines[i].wait -= dt;
        i += 1;
        continue;
    }
    let handle = world.coroutines[i].handle;
    vm.push_pinned(handle);
    let alive = vm.resume(-1).unwrap_or(false);   // run until the next yield
    if alive {
        vm.push_current(-1).unwrap();               // what it yielded
        if vm.kind(-1) == ValueKind::Object && vm.class_of_value(-1) == Some(wait_class) {
            vm.get_field(-1, "Seconds").unwrap();
            world.coroutines[i].wait = vm.to_float(-1);
            vm.pop(1);
        }
        vm.pop(2);
        i += 1;
    } else {
        vm.pop(1);
        vm.unpin(handle);
        world.coroutines.remove(i);
    }
}
```

`resume` works on any `IEnumerator`. A non-generic `IEnumerator` that
yields a number yields it boxed: read the box's `Value` field, or declare
the coroutine as `IEnumerator<int>` (or `<float>`) so that `push_current`
gives the number itself.

## Errors

Use `pcall` at every entry point of the engine (`Start`, `Update`, event
handlers): a script exception becomes an `Error` with the class, message
and stack trace, and the engine decides what to do (log it, disable the
script, show it on screen in a debug build). The VM stays usable after an
error.

## Loading and reloading

A VM loads one module. To load a different set of scripts (another level,
a mod), create a new VM: there is no unloading and no hot reload. Creating a
VM is cheap; the module's static initializers run when it is loaded.

## Performance checklist

- Expose engine objects as handle structs, not classes.
- Resolve classes, methods and static-field owners once, at load time.
- Pass per-frame values through static fields or arguments, not through
  calls back into the engine for each value.
- Keep allocation out of `Update`: reuse lists, cache delegates and yield
  `null` or cached objects from coroutines.
- Call `vm.collect()` at a convenient time (a loading screen), and turn
  `Config::auto_collect` off if you want full control over when the cycle
  collector runs.
