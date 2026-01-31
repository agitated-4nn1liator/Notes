# `typeof` Operator
The `typeof` keyword is a C# operator used to obtain the `System.Type` object for a specified type at compile time.

**Compile-time operation:** The type to be queried must be known at compile time. You cannot use `typeof` on a variable (which holds an object instance created at runtime).

**Operand is a type name:** The argument provided to `typeof` is always the name of a type (e.g., `int`, `string`, `MyClass`) or a generic type parameter (e.g., `T` in a generic method), not a variable or an expression.

**Return type:** It returns an instance of the `System.Type` class, which contains metadata of that type.
## `typeof`, `GetType()`, And `is`

| **Feature** | `typeof` | `GetType()` | `is` |
| -- | -- | -- | -- |
| **Usage** | Used with a type name (e.g., `typeof(int)`) | Called on an object instance (e.g., `myObject.GetType()`) | Used to check if an object is compatible with a type (e.g., `myObject is int`) |
| **Timing** | Compile time | Rntime, gets the actual runtime type | Runtime, checks for compatibility, including inheritance |
| **Result** | Returns a `System.Type` object | Returns a `System.Type` object | Returns a `bool` |
## When to use `typeof`
- **Getting type metadata:** When you need the System.Type object for a type name known during development, often used in reflection.
- **Generic type constraints:** When you are working with generic types and need to reference a type parameter (e.g., typeof(T)).

**Usage example**
```C#
using System;

class TypeOfExample {
    private static void Main() {
        Console.WriteLine(typeof(DemoClass));
    }
    
    private class DemoClass {
        public static int val;
        
        static DemoClass() {
            val = 10;
            Console.WriteLine("Static constructor called!");
            Console.WriteLine("Static variable initialized with value: " + val);
        }
    }
}

// Output
// TypeOfExample+DemoClass
```
# `nameof` Operator
- The nameof operator in C# is a compile-time feature that returns the name of a variable, type, or member as a string constant.
- As a good coding practice, we should avoid using hardcoded string as much as possible and `nameof` operator provides that functionality.

**Compile-time Evaluation:** The `nameof` expression is evaluated at compile time and has no performance impact at run time. The resulting Intermediate Language (IL) code contains the actual string literal.

**Refactoring Support:** When you refactor (rename) a symbol (like a variable, class, or property), the `nameof` reference is automatically updated by the compiler and modern IDEs. This prevents bugs that can occur with outdated hardcoded strings.

**Type Safety:** The compiler checks that the symbol passed to `nameof` exists and is within scope. A misspelling or reference to a non-existent symbol will cause a compile-time error.

**Example**
```C#
using System;

class NameOfExample {
    private static void Main() {
        Console.WriteLine(nameof(Player));
        Console.WriteLine(nameof(Player.speed));
        Console.WriteLine(nameof(Player.IsGrounded));
    }
    
    private class Player {
        public int speed;
        
        public void IsGrounded() {
            
        }
    }
}

// Output
// Player
// speed
// IsGrounded
```
## Use Cases
### Exception Handling
It is very useful when throwing exceptions like `ArgumentNullException` to specify which parameter caused the error.

**For example**
```C#
public void SetName(string name)
{
    if (string.IsNullOrEmpty(name))
    {
        // Using nameof ensures "name" is always correct, even if the parameter name changes
        throw new ArgumentNullException(nameof(name)); 
    }
    // ...
}
```
### Logging And Debugging
It helps in creating more informative log messages by dynamically including the names of variables or properties.

**For example**
```C#
var userCount = 10;
Logger.Log($"The count for {nameof(userCount)} is {userCount}.");
```

**Reflection and Data Binding**
When working with reflection or data binding libraries that require string names of properties, nameof provides a safe and maintainable way to get those names.
# `sizeof` Operator
- The sizeof operator in C# is used to obtain the size, in bytes, of a value type. 
- It is a compile-time operator, meaning the size must be known when the program is compiled.
## Usage
- **For most primitive types:** `sizeof` can be used directly without any special context.
- **For other unmanaged type(like custim structs):** It can only be used within an `unsafe` code block or with the `System.Runtime.CompilerServices.Unsafe.SizeOf<T>()` method.
- **For reference types(classes, string, etc.):** The sizeof operator cannot be used directly as their memory size can change at runtime and depends on the Common Language Runtime (CLR) memory management. For interoperability purposes with unmanaged memory, you can use `System.Runtime.InteropServices.Marshal.SizeOf`.
