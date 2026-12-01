# Delegates, Lambdas and Events

## Delegates

A delegate is a typed reference to a method. The library declares the usual
ones, and you can declare your own:

| Delegate | Signature |
| --- | --- |
| `Action`, `Action<T1>` ... `Action<T1, T2, T3, T4>` | no result |
| `Func<TResult>`, `Func<T1, TResult>` ... `Func<T1, T2, T3, T4, TResult>` | a result |
| `Predicate<T>` | `bool (T)` |
| `Comparison<T>` | `int (T, T)` |
| `EventHandler`, `EventHandler<T>` | `void (object sender, T e)` |

```csharp
using System;

delegate float Easing(float t);

class Program
{
    static float Linear(float t) => t;
    static float Square(float t) => t * t;

    static float Tween(float from, float to, float t, Easing ease) => from + (to - from) * ease(t);

    static void Main()
    {
        Easing e = Square;                         // a method group
        Console.WriteLine(Tween(0f, 10f, 0.5f, e));
        Console.WriteLine(Tween(0f, 10f, 0.5f, Linear));
        Console.WriteLine(Tween(0f, 10f, 0.5f, t => 1f - (1f - t) * (1f - t)));   // a lambda

        Func<int, int, int> add = (a, b) => a + b;
        Func<float, float> sqrt = MathF.Sqrt;      // library methods too
        Console.WriteLine(add(2, 3) + " " + sqrt(16f));
    }
}
```

```text
2.5
5
7.5
5 4
```

Delegates are invoked like methods (`f(x)`) or with `Invoke` (`f.Invoke(x)`,
`f?.Invoke(x)`). Invoking a `null` delegate throws
`NullReferenceException`.

## Lambdas and closures

Lambdas have expression bodies (`x => x * 2`) or block bodies
(`(a, b) => { ...; return a + b; }`). Parameter types come from the
delegate type they are converted to, or can be written
(`(int a, int b) => a + b`).

A lambda captures the variables it uses, by reference: it sees later changes
and its own changes are visible outside, as in C#. Each iteration of a loop
gets its own copy of the variables declared inside the loop body.

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static Func<int> Counter()
    {
        int count = 0;
        return () => ++count;
    }

    static void Main()
    {
        var next = Counter();
        next();
        next();
        Console.WriteLine(next());

        var actions = new List<Action>();
        for (int i = 0; i < 3; i++)
        {
            int copy = i;
            actions.Add(() => Console.Write(copy));
        }
        foreach (var a in actions) a();
        Console.WriteLine();
    }
}
```

```text
3
012
```

Captured variables live in a small heap object (one per scope that has
captured variables), so a lambda that captures allocates when it is created.
A lambda that captures nothing, or only `this`, allocates only the delegate.
In code that runs every frame, prefer creating delegates once and keeping
them in fields.

## Multicast delegates

`+` and `-` (and `+=`, `-=`) combine and remove delegates. A combined
delegate calls each of its methods in order; the result is that of the last
one.

```csharp
using System;

class Program
{
    static void Main()
    {
        Action greet = () => Console.Write("hello ");
        Action bye = () => Console.Write("bye ");
        Action both = greet + bye;
        both();
        both -= greet;
        both();
        Console.WriteLine();
    }
}
```

```text
hello bye bye 
```

## Events

An `event` is a delegate field that code outside the class can only
subscribe to (`+=`) and unsubscribe from (`-=`); only the class itself can
raise it.

```csharp
using System;

class DamageArgs : EventArgs
{
    public int Amount;
}

class Health
{
    int hp = 10;
    public event Action Died;
    public event EventHandler<DamageArgs> Damaged;

    public void Hit(int amount)
    {
        hp -= amount;
        Damaged?.Invoke(this, new DamageArgs { Amount = amount });
        if (hp <= 0) Died?.Invoke();
    }
}

class Program
{
    static void Main()
    {
        var h = new Health();
        h.Damaged += (sender, e) => Console.WriteLine("took " + e.Amount);
        h.Died += () => Console.WriteLine("game over");
        h.Hit(4);
        h.Hit(7);
    }
}
```

```text
took 4
took 7
game over
```

Custom `add` / `remove` accessors and events in interfaces are not
supported.

## Delegates and the host

A host can call a delegate it receives (for instance one stored by a
script as a callback) with `call_delegate` / `nc_call_delegate`; see
[Engine Integration](Engine-Integration).
