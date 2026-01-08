**Namespace:** `System.Numerics`
**Inheritance:** `Object` -> `ValueType` -> `Vector3`

- Represents a vector with three single-precision floating-point values.
- In C#, `Vector3` is a structure (value-type) that represents a point or vector in 3D space.
- It is defined by 3 single-precision floating point values: X, Y, and Z.
# Constructors
`public Vector3(ReadOnlySpan<float> values);`
- Constructs a `Vector3` from the given `ReadOnlySpan<T>`.
- The span must contain at least 3 values.
****
`public Vector3(float value);`
- Constructs a `Vector3` object whose 3 element have the same value.
****
`public Vector3(System.Numerics.Vector2 value, float z);`
- Constructs a `Vector3` from the specified [[Vector2]] and a float value.
****
`public Vector3(float x, float y, float z);`
- Creates a vector whose elements have the specified values.
# Fields
| **Name** | **Description**                |
| -------- | ------------------------------ |
| X        | The X component of the vector. |
| Y        | The Y component of the vector. |
| Z        | The Z component of the vector. |
# Properties
| **Name**           | **Description**                                                                                                                                                                         |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AllBitsSet`       | Gets a vector where all bits are set to `1`.                                                                                                                                            |
| `E`                | Gets a vector whose elements are equal to [E](https://learn.microsoft.com/en-us/dotnet/api/system.single.e?view=net-10.0#system-single-e).                                              |
| `Epsilon`          | Gets a vector whose elements are equal to [Epsilon](https://learn.microsoft.com/en-us/dotnet/api/system.single.epsilon?view=net-10.0#system-single-epsilon).                            |
| `Item[Int32]`      | Gets or sets the element at the specified index.                                                                                                                                        |
| `NaN`              | Gets a vector whose elements are equal to [NaN](https://learn.microsoft.com/en-us/dotnet/api/system.single.nan?view=net-10.0#system-single-nan).                                        |
| `NegativeInfinity` | Gets a vector whose elements are equal to [NegativeInfinity](https://learn.microsoft.com/en-us/dotnet/api/system.single.negativeinfinity?view=net-10.0#system-single-negativeinfinity). |
| `NegativeZero`     | Gets a vector whose elements are equal to [NegativeZero](https://learn.microsoft.com/en-us/dotnet/api/system.single.negativezero?view=net-10.0#system-single-negativezero).             |
| `One`              | Gets a vector whose 3 elements are equal to one.                                                                                                                                        |
| `Pi`               | Gets a vector whose elements are equal to [Pi](https://learn.microsoft.com/en-us/dotnet/api/system.single.pi?view=net-10.0#system-single-pi).                                           |
| `PositiveInfinity` | Gets a vector whose elements are equal to [PositiveInfinity](https://learn.microsoft.com/en-us/dotnet/api/system.single.positiveinfinity?view=net-10.0#system-single-positiveinfinity). |
| `Tau`              | Gets a vector whose elements are equal to [Tau](https://learn.microsoft.com/en-us/dotnet/api/system.single.tau?view=net-10.0#system-single-tau).                                        |
| `UnitX`            | Gets the vector (1,0,0).                                                                                                                                                                |
| `UnitY`            | Gets the vector (0,1,0).                                                                                                                                                                |
| `UnitZ`            | Gets the vector (0,0,1).                                                                                                                                                                |
| `Zero`             | Gets a vector whose 3 elements are equal to zero.                                                                                                                                       |
> For a detailed list of all methods visit the official [documentation](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.vector3?view=net-10.0).

