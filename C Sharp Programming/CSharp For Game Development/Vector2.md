**Namespace:** `System.Numerics`
**Definition:** `public struct Vector2 : IEquatable<System.Numerics.Vector2>, IFormattable`
**Inheritance:** `Object` -> `ValueType` -> `Vector2`

- Represents a vector with two single-precision floating-point values.
- A `Vector2` is a structure in C# that represents a two-dimensional vector, containing two components - x and y.
- These x and y components can be accessed and modified directly, like `myVector.x = 5`;
- It is commonly used to store 2D positions, directions or any pair of related values, such as coordinates on a screen or velocity in a 2D game.
- Standard mathematical operations can be performed on the vectors using operators like `+`, `-`, `*`, and `/`.
- `Vector2` can also be converted to a `Vector3`, with the z component set to 0.
- Useful methods include `Normalize()` to create a unit vector, `Magnitude` to get the length, and `Distance()` to calculate the distance between two vectors

**Common Vectors:** Unity provides shorthand for commonly used vectors such as:
- `Vector2.zero` - (0, 0)
- `Vector2.one` - (1, 1)
- `Vector2.up` - (0, 1)
- `Vector2.right` - (1, 0)

**Example Usage:**
```csharp
using UnityEngine;

public class Example : MonoBehaviour
{
    void Start()
    {
        Vector2 position = new Vector2(3, 4);
        Debug.Log("Position: " + position); // Output: (3.0, 4.0)

        Vector2 velocity = Vector2.right * 2; // (2, 0)
        position += velocity; // (5, 4)
        Debug.Log("New position: " + position);
    }
}
```
# Constructors
`public Vector2(ReadOnlySpan<float> values);`
Constructs a vector from the given `ReadOnlySpan<T>`. The span must consist at least two elements.
****
`public Vector2(float value);`
Creates a new `Vector2` object whose two elements have the same value.
****
`public Vector2(float x, float y);`
Creates a `Vector2` whose elements have the specified values.

> The documentation for the `Vector2` can be found [here](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.vector2?view=net-10.0).

