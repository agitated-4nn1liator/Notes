The default operator in C# is used to obtain the default value for any given type at compile-time.
# Usage
The `default` operator can be used in two main forms:

- `default(T)`
This syntax explicitly requires the type name as an argument. It works in all versions of C#.
```C#
int intDefault = default(int);         // intDefault is 0
string stringDefault = default(string); // stringDefault is null
```

- `default` literal
Starting with C# 7.1, you can use just the default keyword when the compiler can infer the type from the context (e.g., during variable assignment, in a return statement, or as a default parameter value).
```C#
int intDefault = default;          // Compiler infers type as int
string stringDefault = default;    // Compiler infers type as string
```
# Default Values By Type
The value returned by the default operator depends on whether the type is a value type or a reference type:

- Reference types (like classes, delegates, and arrays) default to null.
- Value types (like `int`, `bool`, `char`, `struct`, and `enum`) default to an all-zeroes value.
- `int`, `float`, `double`, `decimal`, etc., default to 0 or 0.0.
- `bool` defaults to false.
- `char` defaults to `'\0'` (the null character).
- `enum` types default to the value produced by the expression `(E)0`.
- `struct` types have all their fields set to their respective default values (value type fields to zero/false/etc., and reference type fields to null).
- Nullable value types (e.g., `int?`) default to an instance where the `HasValue` property is `false`, also known as their null value.

**Example Usage**
```C#
using System;

class DefaultOperatorExample {
    private static void Main() {
        Box<int> intBox = new Box<int>();
        Box<bool> boolBox = new Box<bool>();
        Box<Player> playerBox = new Box<Player>();
        
        Console.WriteLine(intBox.GetDefault());
        Console.WriteLine(boolBox.GetDefault());
        
        if(playerBox.GetDefault() == null) {
            Console.WriteLine("null");
        }
    }
    
    private class Box<T> {
        public T GetDefault() {
            return default(T);
        }
    }
    
    private class Player {
        
    }
}
```
