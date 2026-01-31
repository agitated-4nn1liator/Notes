- C# preprocessor directives are commands that start with a hash symbol (#) and provide instructions to the compiler during the compilation process, rather than being executable code themselves. 
- They are used for conditional compilation, controlling warnings and errors, organizing code, and modifying line information for debugging.
- Unlike in C or C++, C# directives are processed as part of lexical analysis and cannot be used to create macros.

**Key Preprocessor Directives in C#**

| **Directive** | **Description** |
| -- | -- |
| `#define` | Defines a symbol, which can then be tested with `#if` directives. Cannot be used to assign values to constants like in C/C++ |
| `#undef` | Undefines (removes) a previously defined symbol |
| `#if` | Checks if a symbol or a combination of symbol exists using the bitwise AND, or OR operator |
| `#elif` | Used with the `#if` to check mulitple conditions sequentially |
| `#else` | Specifies a block of code to compile if none of the preceding `#if` or `#elif` conditions are met |
| `#endif` | Marks the end of the conditional compilation block defined by the `#if` |
| `#warning` | Generates a user defined compiler warning message |
| `#error` | Generates a user defined compiler error message and stops the compilation process |
| `#line` | Modifies the compiler's line number and filename information reported in errors and warnings, useful for source generators or other tools that modify the source file |
| `#region` | Allows you to specify a block of code that can be expanded or collapsed in code, purely for organization |
| `#endregion` | Marks the end of a `#region` block |
| `#pragma` | Gives the compiler special instructions, most commonly `#pragma warning` to disable or restore specific warnings, or `#pragma checksum` to generate checksums for debugging `ASP.NET` pages |
| `#nullable` | Controls the nullable annotations and warning context, for managing nullable reference types |

**Example Usage**
```C#
#define DEBUG
using System;

class Program
{
    static void Main(string[] args)
    {
        #if DEBUG
            Console.WriteLine("Debug version: Extra logging enabled."); // This line is compiled in Debug configuration
        #else
            Console.WriteLine("Release version: Optimized code."); // This line is compiled in Release configuration
        #endif
    }
}
```
