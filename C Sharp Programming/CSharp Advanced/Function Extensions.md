- As the name suggests, extension methods are used to extend the functionality of a pre-defined class without needing to modify the class.
- An extension method in C# is a special static method that allows you to add new methods to exisiting types (like built-in classes, `strycts`, or interfaces) without modifying their source code, recompiling, or creating a new derived type.
- They are widely used in LINQ queries, to make code more readable and usable.

**Static Definition, Instance Invocation:** Extension methods are declared as static methods within a static class, but are called as if they are instance methods on the extended type.

**`this` modifier:** The first paarameter of an extension method must be the type the method operates on, preceeded by `this` keyword. This modifier is what tells the compiler it is an extension method.

**No private access:** They cannot access private or protected members of the class they extend, as they are essentially external to the original type.

**Precedence:** If a class has an instance method with the same name and signature as an extension method, the instance method will always take precedence.

**Namesapce Importance:** To use an extension method, you must import the namespace where the extension method's static class is defined using a using directive.
# Creating an Extension Method
The following approach demonstrates how to create an extension method for the built-in string type to count the numbers of words in a string.

Following rules must be followed while defineing extension methods:
- They are defined in a top-level static class. The class must not be a nested class.
- The methods within the class must be static.
- First parameter must use the `this` to specify the type being extended. Any number of parameters may follow.
## 1. Define a ststic class
Create a static class to hold your extension methods. It's common practice to use a descriptive name like StringExtensions.
```C#
namespace MyExtensions
{
    public static class StringExtensions
    {
        // Extension methods will go here
    }
}
```
## 2. Define the extension method
Inside the static class, define a static method. The first parameter uses the this keyword, followed by the type you want to extend (string in this case), and a parameter name.
```C#
namespace MyExtensions
{
    public static class StringExtensions
    {
        public static int WordCount(this string str)
        {
            string[] userString = str.Split(new char[] { ' ', '.', '?' }, StringSplitOptions.RemoveEmptyEntries);
            return userString.Length;
        }
    }
}
```
## 3. Use the extension method
In your main application code, you need to include the namespace of your extension class and then you can call the method as if it were an instance method of the extended type.
```C#
using System;
using MyExtensions; // Import the namespace

class Program
{
    static void Main(string[] args)
    {
        string sentence = "This is a sample sentence.";
        // Call the extension method as if it were an instance method
        int wordCount = sentence.WordCount(); 

        Console.WriteLine($"The sentence has {wordCount} words.");
    }
}
```
