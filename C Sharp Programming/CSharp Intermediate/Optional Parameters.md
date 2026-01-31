- In C#, you can define optional parameters by assigning a default value to the parameter in the method declaration. 
- When the method is called, if an argument is omitted for an optional parameter, the compiler automatically uses its default value.
- Optional parameters can be used in methods, constructors, indexers, and delegates.

**Default Value Assignment**
- Each optional parameter must be assigned a constant default value as part of its definition. 
- This value must be a compile-time constant (e.g., a number, a string literal like "", null, an `enum` value, or default(`ValType`) for a value type).
- We can not create new objects while assigning values to optional parameters.

**Parameter Order**
All optional parameters must appear at the end of the parameter list, after all required (non-optional) parameters.

**Example Usage**
```C#
using System;
class OptionalParameterExample {
    private static void Greet(string name = "demoName", int age = 23) {
        Console.WriteLine($"My name is {name} and my age is {age}.");
    }
    private static void Main() {
        Greet("John Doe");
    }
}

// Output
// My name is John Doe and my age is 23.
```

**Calling a method with default parameters**
There are several ways you can call a method containing optional parameters.

By providing all arguments
```C#
Greet("John Doe", 27);
```

Omitting optional arguments (using defaults)
```C#
Greet();
```

Using named arguments to explicitly skip some optional parameters
You can use named arguments to provide a value for a later optional parameter while letting earlier optional ones use their defaults.
```C#
Greet(age:29);
```
