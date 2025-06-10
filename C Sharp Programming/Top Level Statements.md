**Source article:** https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/top-level-statements
* In a console application project, you don't have to include a `Main` method.
* Top-Level Statements allow you to write executable code directly at the root of a file, eliminating the need to wrap the code in a class or a method.
* The compiler generates `Program` class with an entry point method for the application.
* The name of the generated method isn't `Main`, it's an implementation detail that your code can't reference directly.