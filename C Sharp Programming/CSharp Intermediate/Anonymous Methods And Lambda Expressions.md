# Anonymous Methods
- It is a method without a name, defined inline where a delegate instance is expected.
- It allows you to write concise, one-time-use snippets of code without the overhead of defining a separate, named method.

**For example**
```C#
using System;

public class AnonymousMethodExample {
    private delegate void Attack();
    
    private static void Main() {
        Attack attackDelegate = delegate() {
            Console.WriteLine("Perform Melee!");
        };
        
        attackDelegate();
    }
}
```
# Lambda Expressions
- Anonymous methods were introduced in C# 2.0 and used `delegate` keyword.
- Lambda expressions were later introduced in C# 3.0 and are more common practice.
- In lambda expressions, the `=>` operator separates the input parameters from the function body.

**For example**
```C#
using System;

public class AnonymousMethodExample {
    private delegate void Attack();
    
    private static void Main() {
        Attack attackDelegate = () => {
            Console.WriteLine("Perform Melee!");
        };
        
        attackDelegate();
    }
}
```