# Console App
- **A console app in C# runs in a text-based terminal or command prompt window.** 
- It uses the `System.Console` class for input and output operations like `Console.WriteLine()` and `Console.ReadLine()`.
- **These apps suit command-line tools, scripts, testing, or learning C# fundamentals.**
- These apps are created via `dotnet new console` in .NET CLI or Visual Studio templates.
- Key traits include a simple `Main` method entry point and no graphical UI.
# Top Level Statements
- **Top-level statements** allow executable code directly at the file's root in C# 9 and later, eliminating the need for an explicit `class` or `Main` method.
- **The compiler** automatically generates a `Program` class with a `Main` method to wrap these statements, which execute first and support an implicit `args` parameter for command-line arguments.
- Only one file per project can use them; namespaces and types must follow; they're ideal for simple console apps or scripts to reduce boilerplate.

> For more information on the Top Level Statements, visit the [official doc](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/top-level-statements).
# Hello World Program
From Visual Studio, create a console application that uses `.net` and `C#`.
Select the name of the project and choose whether or not to use top-level statements.
- If left unchecked, the application will have only one top-level file which will be the entry point of the program.
- If checked, it will create a `Program` file with the `Main` method within it.

**With top-level Statements**
```c#
Console.WriteLine("Hello World!");
```

**Without Top-Level Statements**
```C#
namespace ConsoleApp1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello, World!");
        }
    }
}
```
# Code Execution
In C#, code execution happens from left to rite. This can be observed in the function `Console.WriteLine`.

**For example:**
```C#
Console.WriteLine(5 + 6 + "Number"); // Output: 11Number
Console.WriteLine("Number" + 5 + 6); // Output: Number56
```