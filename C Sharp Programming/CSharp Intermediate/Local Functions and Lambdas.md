# Local Functions
- They are methods declared inside the body of another method, constructor, property accessor, or other local functions.
- A local function can only be called from within its containing member. This makes the intent clear that the function is a helper method for the enclosing logic and not a general-purpose class method.
- Non-static local functions have access to the local variables and parameters of their containing method (known as capturing the environment).
- Local functions cannot have access modifiers (e.g., public, private, protected) because they are, by definition, private to their containing scope.
- The C# compiler can sometimes optimize local functions to avoid the memory allocations required for lambda expressions, especially if the local function is not converted to a delegate.

**For example**
```C#
using System;

public class LocalMethodExample {
    private static void Main() {
        int health = 100;
        
        TakeDamage();
        
        void TakeDamage() {
            Console.WriteLine("Took Meele damage!");
            health -= 10;
            Console.WriteLine("Current health: " + health);
        }
    }
}

// Output:
// Took Meele damage!
// Current health: 90
```
# Local Functions Vs Lambdas

| **Aspect** | **Local Functions** | **Lambda Expressions** |
| -- | -- | -- |
| **Syntax and Identity** | Named and method-like syntax | Anonymous, expression or block |
| **Invokation** | Can be called directly like a method, no delegate required | Must have a delegate type target |
| **Allocations** | They are allocated space only once throughout the lifecycle of the program | They are allocated space every time the outer class or method is loaded |
| **Scope** | Can be called before declaration as the space is allocated at compile time | Can not be called before declaration, runtime allocation |
**Parameters and Features**

| **Feature**                         | **Local Function** | **Lambdas**                                            |
| ----------------------------------- | ------------------ | ------------------------------------------------------ |
| **`ref/out/in` parameters**         | Supported          | Not supported                                          |
| **`Optional` and `params` parameter | Supported          | Not supported                                          |
| **Generics with constraints**       | Fully supported    | Can't declare type parameters                          |
| **Attributes on parameters/return** | Supported          | Very limited                                           |
| **Recursion**                       | Natural            | Awkward, need to capture a delegate pointing to itself |
| **Overloads**                       | Possible           | Not applicable, no name                                |

**When to use which**
Prefer a local function when:
- You only call it from the defining method (helper logic).
- You want zero allocations and direct invocation.
- You need `ref/out/in`, optional parameters, generics, or attributes.
- You want clear recursion or multiple overloads.

Prefer a `Lambda` when:
- You need to pass behavior as a value (events, callbacks, LINQ).
- You need an expression tree (e.g., EF Core queries).
- You want inline, concise functional style.

