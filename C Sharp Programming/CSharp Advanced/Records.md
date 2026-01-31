- In C#, a record is a special kind of class or `struct` (introduced in C# 9.0) designed primarily for working with immutable, data-centric models. 
- They offer concise syntax and built-in functionality that is typically manually coded in traditional classes, such as value-based equality, formatted string representation, and non-destructive mutation.
- Internally, records behave as `structs`, meaning they are value types.

**Concise Declaration:** A record with properties can be defined in a single line. The compiler automatically generates public `init`-only properties (meaning they can only be set during object initialization), a primary constructor, and a Deconstruct method from these positional parameters.
```C#
public record Person(string FirstName, string LastName, int Age);
```

**Value-based Equality:** Unlike classes, which use reference equality by default, records use value equality. Two record instances are equal if their types match and all property values are the same.
```C#
var person1 = new Person("Bill", "Gates", 65);
var person2 = new Person("Bill", "Gates", 65);
Console.WriteLine(person1 == person2); // Output: True
```

**Immutability by Default:** Properties in positional records are `init`-only, ensuring the object's state cannot be changed after creation, which helps in writing thread-safe code.

**Non-Destructive Mutation with `with` Expressions:** To "modify" a record, you use the with expression to create a new instance that is a copy of the original, but with specified properties updated. The original record remains unchanged.
```C#
var modifiedPerson = person1 with { Age = 66 };
```

> Note that we can modify the record declaration to make the record mutable.

**Built-In Formatting:** The ToString() method is automatically overridden to output the record's type name and the names and values of all public properties, which is highly useful for debugging and logging.
```C#
Console.WriteLine(modifiedPerson);
// Output: Person { FirstName = Bill, LastName = Gates, Age = 66 }
```

**Example Usage**
```C#
using System;

class RecordsExample {
    private static void Main() {
        Player player = new Player(20);
        Console.WriteLine(player.speed);
    }
    
    private record Player (int speed);

    // The above code is equivalent to the following:

    // private class Player {
    //     public int speed { get; init; }
    //     public Player(int speed) => this.speed = speed;
    }
}
```
