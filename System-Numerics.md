# System.Numerics

`using System.Numerics;` gives the vector, quaternion and matrix types of
.NET, with the same names, fields, operators and methods. They are structs
of `float`s, so they live in registers and cost no allocation. Their small
operators are inlined, and a three-component operation (`a + b` on two
`Vector3`, `v * k`) compiles to a single VM instruction.

```csharp
using System;
using System.Numerics;

class Program
{
    static void Main()
    {
        var position = new Vector3(0f, 1f, 0f);
        var velocity = new Vector3(2f, 0f, 1f);
        float dt = 0.5f;
        position += velocity * dt;
        Console.WriteLine(position + " length " + position.Length());

        var forward = Vector3.Normalize(new Vector3(3f, 0f, 4f));
        Console.WriteLine(forward + " " + Vector3.Dot(forward, Vector3.UnitZ));
        Console.WriteLine(Vector3.Cross(Vector3.UnitX, Vector3.UnitY));
        Console.WriteLine(Vector3.Lerp(Vector3.Zero, new Vector3(10f), 0.25f));
        Console.WriteLine(Vector2.Distance(new Vector2(0f, 0f), new Vector2(3f, 4f)));
    }
}
```

```text
<1, 1, 0.5> length 1.5
<0.6, 0, 0.8> 0.8
<0, 0, 1>
<2.5, 2.5, 2.5>
5
```

## `Vector2`, `Vector3`, `Vector4`

| | |
| --- | --- |
| Fields | `X`, `Y` (`Z`, `W`) |
| Constructors | `(float value)` (all components), `(x, y[, z[, w]])`, `Vector3(Vector2, z)`, `Vector4(Vector3, w)` |
| Constants | `Zero`, `One`, `UnitX`, `UnitY` (`UnitZ`, `UnitW`) |
| Operators | `+`, `-`, `*` and `/` (component-wise, and with a `float`), unary `-`, `==`, `!=` |
| Instance | `Length()`, `LengthSquared()`, `Equals`, `GetHashCode`, `ToString()` (`<x, y, z>`) |
| Static | `Dot`, `Distance`, `DistanceSquared`, `Normalize`, `Lerp`, `Min`, `Max`, `Clamp`, `Abs`, `Negate`, `Add`, `Subtract`, `Multiply`, `Reflect` (`Vector2`, `Vector3`) |
| `Vector3` only | `Cross`, `Transform(v, Matrix4x4)`, `TransformNormal(v, Matrix4x4)`, `Transform(v, Quaternion)` |
| `Vector4` only | `Transform(v, Matrix4x4)` |

Fields are mutable, as in .NET: `v.Y = 0f;` changes a local vector, and
`obj.Position.Y = 0f;` changes the field of an object in place.

## `Quaternion`

Fields `X`, `Y`, `Z`, `W`; `Identity`, `IsIdentity`, `Length()`,
`LengthSquared()`; static `CreateFromAxisAngle`, `CreateFromYawPitchRoll`,
`Normalize`, `Conjugate`, `Inverse`, `Dot`, `Multiply`, `Lerp`, `Slerp`;
operators `*` (composition, and with a `float`), `+`, unary `-`, `==`, `!=`.

```csharp
using System;
using System.Numerics;

class Program
{
    static void Main()
    {
        var turn = Quaternion.CreateFromAxisAngle(Vector3.UnitY, MathF.PI / 2f);
        Vector3 v = Vector3.Transform(Vector3.UnitX, turn);
        Console.WriteLine(MathF.Round(v.X, 3) + " " + MathF.Round(v.Z, 3));
        var half = Quaternion.Slerp(Quaternion.Identity, turn, 0.5f);
        Console.WriteLine(MathF.Round(half.Y, 4) + " " + MathF.Round(half.W, 4));
    }
}
```

```text
0 -1
0.3827 0.9239
```

## `Matrix4x4`

Fields `M11` ... `M44` (row-major, row vectors, as in .NET); `Identity`,
`IsIdentity`, `Translation`; static `CreateTranslation`, `CreateScale`,
`CreateRotationX`, `CreateRotationY`, `CreateRotationZ`,
`CreateFromQuaternion`, `CreatePerspectiveFieldOfView`,
`CreateOrthographic`, `CreateLookAt`, `Transpose`, `Multiply`, `Invert`;
`GetDeterminant()`; operators `*`, `==`, `!=`.

```csharp
using System;
using System.Numerics;

class Program
{
    static void Main()
    {
        Matrix4x4 world = Matrix4x4.CreateScale(2f) * Matrix4x4.CreateTranslation(1f, 0f, 0f);
        Console.WriteLine(Vector3.Transform(new Vector3(1f, 1f, 1f), world));
        if (Matrix4x4.Invert(world, out Matrix4x4 inverse))
            Console.WriteLine(Vector3.Transform(new Vector3(3f, 2f, 2f), inverse));
        Console.WriteLine(world.Translation + " " + world.GetDeterminant());
    }
}
```

```text
<3, 2, 2>
<1, 1, 1>
<1, 0, 0> 8
```

A `Matrix4x4` is 16 floats: passing it by value copies 16 values, so pass
it by `ref` in code that runs often.

## Using them with the host

Because these are structs, a native function receives a `Vector3` argument
as three `float` arguments and returns one as three results (see
[Native Functions](Native-Functions#arguments)). The example engine exposes
`GameObject.Position` as an `extern` property of type `Vector3`.
