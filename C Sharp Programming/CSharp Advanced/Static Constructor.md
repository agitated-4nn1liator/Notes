- no parameters, no overloading, no access modifier
- runs automatically once
- thread safe

A static constructor in C# is a special, parameter-less method used to initialize a class's static data or to perform a specific action that needs to occur only once, during the lifetime of the application domain.

**Initialization:** Its primary purpose is to initialize static fields or perform one-time operations, such as writing log entries to a file or calling the `LoadLibrary` method for unmanaged code wrappers.

**Invocation:** It is called automatically by the Common Language Runtime (CLR). You cannot call a static constructor directly in your code.

**Timing:** It is invoked at most once per application domain, and the exact timing is implementation-dependent, but it is guaranteed to run before the first instance of the class is created or any static members (including static methods or properties) of the class are referenced.

**Declaration:** It is declared using the `static` keyword and has the same name as the class.
- It does not take any access modifier.
- It can not have any parameters.
- A class can have only one static constructor.

**Example of a static constructor**
```C#
using System;

class StaticConstructorExample {
    private static void Main() {
        DemoClass demoClass = new DemoClass();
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
// Static constructor called!
// Static variable initialized with value: 10
```
