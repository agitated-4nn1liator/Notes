- In C#, properties are class members that provide a flexible and controlled way to access and modify the values of private data fields and methods.
- Properties allow you to declare fields as private, preventing direct external access, and then provide public properties to control how those fields are read or written.

**Accessors:** Properties are defined using special methods called accessors.
- The get accessor returns the property value (read operation).
- The set accessor assigns a new value to the underlying field (write operation), using an implicit value parameter.
- The `init` accessor, introduced in later C# versions, is a type of set accessor that can only be used during object initialization or in a constructor, making the property immutable after the object is created.

**Example of Auto Implemented Property**
```C#
using System;

public class AutoImplementedPropertyExample
{
    private static int age; // private backing field
    
    public static int Age { // public property
        get { return age; }
        private set {
            if(value >= 0 && value <= 120) {
                age = value;
            } else {
                Console.WriteLine("Invalid Age");
            }
        }
    }
    
    public static void Main(string[] args)
    {
        Age = 129;
        Console.WriteLine(age);
    }
}

// Output:
// Invalid Age
// 0
```

In a C# property's `set` accessor, the `value` keyword is an implicitly declared, local variable that represents the data being assigned to the property.

> [!Opinion]
> Using Auto-implemented property is a bit confusing since it seems like a method but acts like a property. It can also be achieved normally without using the get and set accessors. 
> However, this trick is useful for implementing the Singleton Pattern.
# Auto Implemented Properties
- Auto-implemented properties simplify code by reducing the need for explicit backing fields while still providing encapsulation.
- Backing field is a private variable that stores the value of a property in a class. 
- Auto-implemented properties are typically used when you need to add custom logic in the property’s get or set methods.

An auto-implemented property is a shorthand way of declaring properties in a class without manually defining a private field to store data. The compiler automatically creates a hidden backing field for the property behind the scenes.

To define an auto-implemented property, we can follow the below syntax:
```C#
public class Person
{
    public string Name { get; set; }
}
```

- The compiler implicitly creates a private field to store the value.
- The {get; set;} syntax tells C# to generate the getter and setter methods automatically.

The above code is equivalent to the following code:
```C#
public class Person
{
    private string _name; // Explicit backing field

    public string Name
    {
        get { return _name; }
        set { _name = value; }
    }
}
```
## Types of Auto-Implemented Properties
1. **Read-Write Properties:** A typical read-write auto-implemented property has both `get` and `set`.
2. **Read-Only Properties:** If you only want a property to be readable (not changeable after initialization), you can define a read-only property using only `get`.
3. **Write-Only Properties:** Although rare, you can have a write-only property by only using `set`.
