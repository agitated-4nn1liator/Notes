# Constants
- a constant is a field or local variable whose value is set at compile time and cannot be changed during the program's execution. 
- They are declared using the `const` keyword.
- Once a constant is initialized, its value is fixed for the lifetime of the program.
- The value of a constant must be a constant expression or literal value that can be fully evaluated by the compiler at the time of declaration. 
- You cannot assign a value that is calculated at runtime (e.g., the result of a method call or a variable).
- A constant must be assigned a value when it is declared.
- When declared within a class, constants are implicitly static, meaning they belong to the class rather than an instance of the class, and the static modifier is not allowed in the declaration.
- The const keyword can only be used with built-in integral types (like `int`, `double`, `bool`), `string`, and `enum` types.

**Syntax**
```C#
const DataType ConstantName = value;
```
# `readonly`
- The `readonly` keyword in C# is a modifier that indicates a field, property, or `struct` member can only be assigned a value during its declaration or within a constructor of the same class or `struct`. 
- This guarantees that once the object is constructed, the value cannot be changed during the rest of its lifetime.

**Runtime Constants:** Unlike `const` fields (which are compile-time constants), `readonly` fields are run-time constants, meaning their values can be calculated or fetched at run time (e.g., from a configuration file or the system clock). This also avoids versioning issues across different assemblies.

**Reference Types:**  For a `readonly` field of a reference type, the reference itself must always point to the same memory location/object instance. The internal state of that referenced object can still be modified, provided the object's class allows it.
However, for a `readonly` field of a value type (like an `int` or a `struct`), the value itself is fully immutable after the constructor finishes.
# `const` VS `readonly`

| **Feature** | **`const`** | **`readonly`** |
| -- | -- | -- |
| **Assignment Timing** | Must be assigned at declaration time (compile-time) | Can be assigned at declaration time or in the class constructor (runtime) |
| **Type Support** | Limited to primitive types, `string`, and `enum` | Can be used with any data types, including complex onjects |
| **Static** | Implicitly static, can not use the `static` keyword | Can be static or instance-specific |
| **Storage** | Value is directly embedded into the IL code at compile time | Value is stored in memory and accessed at runtime |
