# Collections

`System.Collections.Generic` (imported in every file) has the collections
games use most. They are generic, so a `List<int>` stores plain ints and a
`List<Vector3>` stores the vectors inline: no boxing, no per-element
objects. They behave like .NET's, including their enumeration order and
exception messages.

## `List<T>`

A growable array.

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        var hp = new List<int> { 30, 5, 12 };
        hp.Add(8);
        hp.Insert(0, 50);
        hp.Remove(5);
        hp.Sort();
        Console.WriteLine(string.Join(",", hp) + " count=" + hp.Count);

        Console.WriteLine(hp.Find(x => x > 10) + " " + hp.FindIndex(x => x > 10) + " " + hp.Exists(x => x > 40));
        int removed = hp.RemoveAll(x => x < 10);
        var labels = hp.ConvertAll(x => "hp" + x);
        Console.WriteLine(removed + " " + string.Join(" ", labels));

        for (int i = 0; i < hp.Count; i++)
            hp[i] *= 2;
        Console.WriteLine(hp[0] + " " + hp.IndexOf(100) + " " + hp.Contains(7));
    }
}
```

```text
8,12,30,50 count=4
12 1 True
1 hp12 hp30 hp50
24 2 False
```

| Member | |
| --- | --- |
| `new List<T>()`, `(capacity)`, `(T[] items)`, `(IEnumerable<T> items)` | |
| `Count`, `Capacity`, `this[int]` | an index outside `0 .. Count - 1` throws `ArgumentOutOfRangeException` |
| `Add`, `AddRange(T[] or IEnumerable<T>)`, `Insert(index, item)` | |
| `Remove(item)`, `RemoveAt(index)`, `RemoveRange(index, count)`, `RemoveAll(match)`, `Clear()` | `Clear` keeps the capacity |
| `Contains`, `IndexOf`, `Find`, `FindIndex`, `FindAll`, `Exists` | |
| `Sort()`, `Sort(Comparison<T>)`, `Reverse()` | `Sort()` uses `CompareTo`; quicksort with insertion sort for small ranges, not stable |
| `ForEach(action)`, `ConvertAll(converter)`, `ToArray()` | |
| `GetEnumerator()` | `foreach` over a list compiles to an indexed loop |

## `Dictionary<TKey, TValue>`

A hash table. Enumeration gives `KeyValuePair<TKey, TValue>` values, in
insertion order as long as nothing is removed (the same order as .NET).

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        var stock = new Dictionary<string, int>
        {
            { "potion", 3 },
            { "arrow", 40 },
        };
        stock["bomb"] = 2;
        stock["potion"] += 1;

        if (stock.TryGetValue("arrow", out int arrows))
            Console.WriteLine("arrows: " + arrows);
        Console.WriteLine(stock.ContainsKey("sword") + " " + stock.Count);

        foreach (var kv in stock)
            Console.WriteLine(kv.Key + " = " + kv.Value);

        stock.Remove("arrow");
        Console.WriteLine(string.Join(",", stock.Keys));
        try
        {
            Console.WriteLine(stock["sword"]);
        }
        catch (KeyNotFoundException e)
        {
            Console.WriteLine(e.Message);
        }
    }
}
```

```text
arrows: 40
False 3
potion = 4
arrow = 40
bomb = 2
potion,bomb
The given key was not present in the dictionary.
```

| Member | |
| --- | --- |
| `new Dictionary<K, V>()`, `(capacity)` | |
| `Count`, `this[key]` | reading a missing key throws `KeyNotFoundException`; writing adds or replaces |
| `Add(key, value)` | throws `ArgumentException` if the key exists |
| `TryGetValue(key, out value)`, `ContainsKey(key)` | |
| `Remove(key)`, `Clear()` | |
| `Keys`, `Values` | a new `List<K>` / `List<V>` each time they are read |

Keys are compared with `Equals` and hashed with `GetHashCode`: numbers,
strings and enums by value, classes by reference unless they override them,
structs field by field. Override both in a class used as a key.

## `HashSet<T>`

`Add(item)` (returns `false` if already present), `Contains`, `Remove`,
`Clear`, `Count`, and enumeration. Set operations (`UnionWith`,
`IntersectWith`...) are not provided.

## `Stack<T>` and `Queue<T>`

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        var undo = new Stack<string>();
        undo.Push("move");
        undo.Push("jump");
        Console.WriteLine(undo.Pop() + " " + undo.Peek() + " " + undo.Count);

        var events = new Queue<int>();
        events.Enqueue(1);
        events.Enqueue(2);
        events.Enqueue(3);
        Console.WriteLine(events.Dequeue() + " " + events.Peek() + " " + events.Count);
        foreach (var e in events) Console.Write(e);
        Console.WriteLine();
    }
}
```

```text
jump move 1
1 2 2
23
```

`Push`, `Pop`, `Peek` / `Enqueue`, `Dequeue`, `Peek`, plus `Count`, `Clear`
and enumeration (a stack from the top, a queue from the front). `Pop`,
`Dequeue` and `Peek` on an empty collection throw
`InvalidOperationException`.

## `KeyValuePair<TKey, TValue>`

A struct with `Key` and `Value` fields and a `(key, value)` constructor.
Deconstruction (`var (k, v) = pair`) is not supported.

## Performance notes

- A `List<T>` grows by doubling; give the capacity up front
  (`new List<Enemy>(64)`) when you know it, and reuse lists with `Clear()`
  instead of creating new ones every frame.
- A `Dictionary` lookup hashes the key and compares it: integer and enum
  keys are fastest, string keys hash the whole string.
- Modifying a collection while a `foreach` walks it is not detected (C#
  throws); it can skip or repeat elements. Collect the changes and apply them
  after the loop.
- There is no LINQ. Use the methods above (`Find`, `FindAll`, `ConvertAll`,
  `Sort` with a lambda) or plain loops.
