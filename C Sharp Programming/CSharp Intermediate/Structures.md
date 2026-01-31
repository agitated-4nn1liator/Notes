In C#, a `struct` (structure) is a value type used to store a collection of related variables and methods under a single unit.

**Example of a `struct`**
```C#
using System;
class StructExample {
    private struct PersonDetails {
        private string name;
        private int age;
        
        public PersonDetails(string _name, int _age) {
            name = _name;
            age = _age;
        }
        
        public void IntroducePerson() {
            Console.WriteLine($"Name: {name}, Age: {age}");
        }
    }
    
    private static void Main() {
        PersonDetails person1 = new PersonDetails("John Doe", 23);
        person1.IntroducePerson();
    }
}
```
# Characteristics
**Value Type**
- `struct` variables directly contain their data, unlike class variables which contain a reference to the data. 
- When a `struct` is assigned, passed to a method, or returned, the entire value is copied.

**Memory Allocation**
- `struct` instances are typically allocated on the stack (or inline within other objects), which can be more efficient for small, short-lived objects as it reduces pressure on the garbage collector.

**No Inheritance**
- A `struct` cannot inherit from another `struct` or a class, nor can it be a base for a class. 
- All `structs` implicitly inherit from `System.ValueType`, which in turn inherits from `System.Object`.

**Interfaces**
- `struct` can implement one or more interfaces.

**Members**
- `Structs` can contain fields, properties, methods, constructors (parameterized or static, but the default parameter-less constructor is implicit and cannot be replaced in older C# versions; user-defined parameter-less constructors are allowed from C# 10+), indexers, operators, and events.

**Immutability**
- To ensure consistent behavior, especially when copying, `structs` (or their members) are often declared as `readonly` to make their instances immutable.
# When To Use Structures
Use a struct instead of a class when:
- The type logically represents a single value, like a coordinate point, a color, or a key-value pair.
- Instances of the type are small (generally less than 16 bytes) and short-lived.
- The type is used frequently and avoiding heap allocation and garbage collection overhead is critical for performance.
- Immutability is desired, to prevent unintended modifications when copies are made.
# Differences Between Classes And Structures

| **Aspect** | **`struct`** | **Class** |
| -- | -- | -- |
| **Type Semantics** | Value type | Reference type |
| **Memory Allocation** | Stack (inline) | Heap (Garbage collected) |
| **Assignment** | Creates a copy of the value | Creates a reference to the same object |
| **Inheritance** | Cannot inherit from other types (implicitly inherits from `System.ValueType`) | Can inherit from other classes |
| **Polymorphism** | Limited (can implement interfaces) | Fully supported |
| **Nullability** | Can not be null (unless made a `Nullable<T>` type) | Can be assigned a null value |
| **Performance** | Generally faster for small data due to direct access and less overhead | Slightly less efficient due to heap management and indirection |
