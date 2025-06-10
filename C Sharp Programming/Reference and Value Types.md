# Value types
* They directly store the data in the memory.
* They are allocated on the stack and are passed by value.
* While passing the value of a value type variable to another method or assigning it to another variable, a copy of the value is created.
* Modifying the copy doesn't affect the original value.

**Example of value types in C# include:**
* Primitive types (`int`, `double`, `char`, `bool`)
* Enumerations (`enum`)
* Structs
* [[Nullable Types]]
# Reference Types
* They store a reference(pointer) to the actual data in the memory.
* They are allocated on the heap and passed by reference.
* When a reference type is assigned to another variable or passed to a method, both variables point to the same location in the memory.
* Modifying the object through one variable affects the other variable as well.

**Examples of reference types in C# include:**
* Classes
* Interfaces
* Delegates
* Arrays
* Strings

