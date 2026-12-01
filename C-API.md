# C API

`crates/nanocs-ffi` builds Nano C# as a C library (static `.a` / `.lib`
and shared `.so` / `.dll`), with one header: `include/nanocs.h`. It is the
same stack API as [Rust](Embedding-in-Rust), with `nc_` names.

```
cargo build --release -p nanocs-ffi
# target/release/: libnanocs_ffi.a, nanocs_ffi.lib, nanocs_ffi.dll / libnanocs_ffi.so
```

Conventions:

- Functions that can fail return an `int` status: 0 on success. The text of
  the last error (for a script exception: class, message and stack trace)
  is `nc_error(vm)`.
- Stack indices are 1-based from the bottom, or negative from the top.
- Lookups return -1 when nothing is found.
- Strings are UTF-8 and zero-terminated.

## A complete host

<!-- check: c -->
```c
#include <stdio.h>
#include <string.h>
#include "nanocs.h"

static const char *SCRIPT =
    "using System;\n"
    "namespace Game {\n"
    "  public static class Host {\n"
    "    public static extern int Add(int a, int b);\n"
    "    public static extern string Upper(string s);\n"
    "  }\n"
    "  public class Enemy {\n"
    "    public string Name;\n"
    "    public int Hp = 10;\n"
    "    public Enemy(string name) { Name = name; }\n"
    "    public int Hit(int damage) {\n"
    "      if (damage < 0) throw new ArgumentException(\"negative damage\");\n"
    "      Hp = Host.Add(Hp, -damage);\n"
    "      return Hp;\n"
    "    }\n"
    "    public string Describe() => Host.Upper(Name) + \" hp=\" + Hp;\n"
    "    public IEnumerator<int> Patrol() {\n"
    "      for (int i = 0; i < 3; i++) { Console.WriteLine(\"step \" + i); yield return i * 10; }\n"
    "    }\n"
    "  }\n"
    "}\n";

static int host_add(nc_ctx *c) {
    nc_ret_int(c, 0, nc_arg_int(c, 0) + nc_arg_int(c, 1));
    return 0;
}

static int host_upper(nc_ctx *c) {
    char buf[64];
    const char *s = nc_arg_string(c, 0);
    size_t i;
    if (!s) return nc_throw(c, "System.ArgumentNullException", "s");
    for (i = 0; s[i] && i < sizeof buf - 1; i++)
        buf[i] = (char)(s[i] >= 'a' && s[i] <= 'z' ? s[i] - 32 : s[i]);
    buf[i] = 0;
    return nc_ret_string(c, 0, buf);
}

static void print(void *ud, const char *text, size_t len) {
    (void)ud;
    fwrite(text, 1, len, stdout);
}

int main(void) {
    nc_vm *vm = nc_new();
    int enemy, orc, hit, describe, patrol;

    nc_set_print(vm, print, NULL);
    nc_register(vm, "Game.Host.Add", host_add);
    nc_register(vm, "Game.Host.Upper", host_upper);
    /* On a console: nc_load(vm, bytes, len) with a precompiled .ncb. */
    if (nc_load_source(vm, "game.ncs", SCRIPT)) {
        printf("%s\n", nc_error(vm));
        return 1;
    }

    enemy = nc_find_class(vm, "Game.Enemy");
    hit = nc_find_method(vm, enemy, "Hit");
    describe = nc_find_method(vm, enemy, "Describe");
    patrol = nc_find_method(vm, enemy, "Patrol");

    /* var orc = new Enemy("orc"), kept alive by a handle */
    nc_push_string(vm, "orc");
    if (nc_new_object(vm, enemy, 1)) return 1;
    orc = nc_pin(vm, -1);
    nc_pop(vm, 1);

    /* orc.Hit(4) */
    nc_push_pinned(vm, orc);
    nc_push_int(vm, 4);
    if (nc_call(vm, hit) == 0) {
        printf("hp: %d\n", nc_to_int(vm, -1));
        nc_pop(vm, 1);
    }

    /* orc.Describe() */
    nc_push_pinned(vm, orc);
    if (nc_call(vm, describe) == 0) {
        printf("%s\n", nc_to_string(vm, -1));
        nc_pop(vm, 1);
    }

    /* a field */
    nc_push_pinned(vm, orc);
    nc_push_int(vm, 99);
    nc_set_field(vm, -2, "Hp");
    nc_get_field(vm, -1, "Hp");
    printf("hp now: %d\n", nc_to_int(vm, -1));
    nc_pop(vm, 2);

    /* an error */
    nc_push_pinned(vm, orc);
    nc_push_int(vm, -1);
    if (nc_call(vm, hit)) printf("%s\n", nc_error(vm));

    /* a coroutine, advanced by the host */
    nc_push_pinned(vm, orc);
    if (nc_call(vm, patrol) == 0) {
        while (nc_resume(vm, -1) == 1) {
            nc_push_current(vm, -1);
            printf("yielded %d\n", nc_to_int(vm, -1));
            nc_pop(vm, 1);
        }
        nc_pop(vm, 1);
    }

    nc_unpin(vm, orc);
    nc_close(vm);
    return 0;
}
```

```text
hp: 6
ORC hp=6
hp now: 99
System.ArgumentException: negative damage
   at Game.Enemy.Hit (line 12)
step 0
yielded 0
step 1
yielded 10
step 2
yielded 20
```

## Reference

### Life cycle

| Function | |
| --- | --- |
| `nc_vm *nc_new(void)` | a VM with the default configuration |
| `nc_vm *nc_new_ex(const nc_config *cfg)` | with stack sizes, call depth, heap limit and allocator (0 / `NULL` fields take the defaults) |
| `void nc_close(nc_vm *vm)` | frees the VM and everything in it |
| `nc_set_print(vm, fn, ud)` | where `Console.Write` output goes |
| `nc_set_userdata(vm, p)`, `nc_userdata(vm)` | a pointer for the host |
| `const char *nc_error(vm)` | the last error |

```c
typedef struct nc_config {
    size_t stack_refs;    /* reference stack, in slots (0: default, 1024) */
    size_t stack_values;  /* value stack, in 8-byte slots (0: default, 2048) */
    size_t max_frames;    /* maximum call depth (0: default, 200) */
    size_t heap_limit;    /* bytes of script heap, 0: unlimited */
    nc_alloc_fn alloc;    /* NULL: the allocator of the library */
    void *alloc_ud;
} nc_config;

/* lua_Alloc style: new_size == 0 frees, ptr == NULL allocates; 8-byte alignment. */
typedef void *(*nc_alloc_fn)(void *ud, void *ptr, size_t old_size, size_t new_size);
```

### Loading

| Function | |
| --- | --- |
| `nc_register(vm, name, fn)` | the native behind an `extern` method (see [Native Functions](Native-Functions)); before loading |
| `int nc_load(vm, bytes, len)` | loads a `.ncb` module and runs its static initializers; one module per VM |
| `int nc_load_source(vm, file_name, source)` | compiles and loads source text |
| `uint8_t *nc_compile(vm, file_name, source, strip, &len)` | compiles to module bytes (free with `nc_free_bytes`); `NULL` on error |
| `int nc_add_library(vm, bytes, len)` | adds a [library](Libraries) (`.nd` bytes, copied) that the next `nc_load_source`, `nc_compile` and `nc_pack` reference |
| `uint8_t *nc_pack(vm, lib_name, version, file_name, source, &len)` | packs source text as a library (`.nd` bytes, free with `nc_free_bytes`); `NULL` on error |

### Lookup

`nc_find_class(vm, "Ns.Type")`, `nc_find_method(vm, class, "Name")` (also
in base classes; overrides first), `nc_find_function(vm, "Ns.Type.Method")`,
`nc_class_of(vm, idx)`.

### Stack

`nc_top`, `nc_pop`, `nc_push_int` / `_long` / `_float` / `_double` /
`_bool` / `_null` / `_string` / `_copy`, `nc_kind` (returns `NC_INT`,
`NC_LONG`, `NC_FLOAT`, `NC_DOUBLE`, `NC_BOOL`, `NC_NULL`, `NC_STRING`,
`NC_OBJECT`, `NC_ARRAY`, `NC_DELEGATE`, `NC_ITERATOR`, or `NC_NONE`),
`nc_to_int` / `_long` / `_float` / `_double` / `_bool`, `nc_to_string`
(valid until the next `nc_to_string`), `nc_len` (array or string),
`nc_array_get(vm, idx, i)`.

### Objects and calls

| Function | |
| --- | --- |
| `int nc_call(vm, func)` | arguments on top (receiver first) are replaced by the results; structs are passed as their fields |
| `int nc_call_delegate(vm, idx, nargs)` | invokes the delegate at `idx` |
| `int nc_new_object(vm, class, nargs)` | `new`, with the constructor taking the `nargs` values on top |
| `nc_get_field(vm, idx, name)`, `nc_set_field(vm, idx, name)` | push a field / pop a value into it |
| `nc_get_static(vm, class, name)`, `nc_set_static(vm, class, name)` | static fields |
| `int nc_resume(vm, idx)`, `nc_push_current(vm, idx)` | coroutines: 1 yielded, 0 finished, -1 error |
| `int nc_pin(vm, idx)`, `nc_unpin(vm, h)`, `nc_push_pinned(vm, h)` | handles that keep objects alive |
| `nc_collect(vm)`, `nc_memory_used(vm)` | cycle collector, heap statistics |

### Inside a native

| Function | |
| --- | --- |
| `nc_ctx_vm(ctx)`, `nc_arg_count(ctx)` | |
| `nc_arg_int` / `_long` / `_float` / `_double` / `_bool` / `_string` / `_is_null` | argument *i* (strings: `NULL` for `null`, valid during the call) |
| `nc_push_arg(ctx, i)` | pushes an object argument on the stack |
| `nc_ret_int` / `_long` / `_float` / `_double` / `_bool` / `_string(ctx, i, v)` | result *i* (the return value is 0, then `out` parameters) |
| `nc_ret_popped(ctx, i)` | returns the object on top of the stack |
| `return nc_throw(ctx, class_name, message);` | throws (`NULL` class: `InvalidOperationException`) |
| `return nc_rethrow(ctx);` | after a failed `nc_call` inside a native: passes the error on to the script |

## Linking

- **Static** (consoles, single executables): link `libnanocs_ffi.a`
  (`nanocs_ffi.lib` with MSVC). It is a Rust static library, so also link
  the system libraries Rust's standard library needs on that platform;
  `cargo rustc --release -p nanocs-ffi --crate-type staticlib -- --print native-static-libs`
  lists them.
- **Shared**: link `nanocs_ffi.dll` / `libnanocs_ffi.so` and ship it next
  to the program.
- `crates/nanocs-ffi/tests/host.c` is a larger C host (40 checks), run by
  `python tools/test_c_api.py`.

The library includes the compiler. For a console build without it, depend
on `nanocs` with `default-features = false` from your own Rust crate, or
build `nanocs-ffi` with the compiler feature turned off.
