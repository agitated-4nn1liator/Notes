- Generics in C# allow developers to define classes, interfaces, methods, and delegates with type parameters (placeholders for specific types), providing increased code reusability, type safety, and performance. 
- This eliminates the need for writing repetitive code for different data types.

**Type parameters:** These are placeholders, commonly represented by `T` (or `TKey`, `TValue` for multiple parameters), which are specified using angle brackets (e.g., `List<T>`). The actual data type is determined when an instance of the generic type is created.

**Defining Custom Generics**
You can define your own generic classes, interfaces, `structs`, or methods.
*For example*
```C#
using System;

class GenericsExample {
    private class MyList<T> {
        public T? data;
        
        public void DisplayType() {
            Console.WriteLine(typeof(T));
        }
    }
    
    private static void Main() {
        MyList<int> myList = new MyList<int>();
        myList.data = 10;
        myList.DisplayType();
    }
}

// Output
// System.Int32
```
# Constraints on Type Parameters
[Official Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)

You can restrict the types that can be used as type arguments using the where keyword. This ensures that only compatible types are used. Common constraints include:
- `where T : struct`: T must be a value type (e.g., int, bool).
- `where T : class`: T must be a reference type.
- `where T : new()`: T must have a public parameter-less constructor.
- `where T : BaseClass`: T must inherit from a specific base class.
- `where T : IInterface`: T must implement a specific interface.

