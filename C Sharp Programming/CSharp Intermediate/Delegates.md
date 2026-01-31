- Delegates enable methods to be passed as parameters and allows for event-driven programming.
- A delegate is a type that represents references to methods with a specific parameter list and return type. 
- When you instantiate a delegate, you can associate its instance with any method that matches the delegate’s signature. 
- You can invoke the method through the delegate instance.

**Why Use Delegates?**
1. **Type Safety:** Delegates provide a type-safe way to handle method references, ensuring that the method signature matches the delegate signature.
2. **Flexibility:** They allow methods to be passed as parameters, enabling dynamic method invocation and callback mechanisms.
3. **Event Handling:** Delegates are the foundation of event handling in C#.

**Example of a delegate**
```C#
using System;

class DelegateExample {
    private delegate void Attack();
    
    private static void MeleeAttack() {
        Console.WriteLine("Player performs Melee Attack!");
    }
    
    static void Main() {
        Attack attackDelegate = MeleeAttack;
        attackDelegate();
    }
}

// Output
// Player performs Melee Attack!
```

- The return type and the number of parameters of the function being assigned to the delegate must match to that of the delegate.
# Delegate With Multiple Methods
- A delegate can point to multiple methods, known as multicast delegate.

**Example of a multicast delegate:**
```C#
using System;

class MultiCastDelegateExample {
    private delegate void Attack();
    
    private static void MeleeAttack() {
        Console.WriteLine("Player performs Melee Attack!");
    }
    
    private static void RangedAttack() {
        Console.WriteLine("Player performs Ranged Attack!");
    }
    
    static void Main() {
        Attack attackDelegate = MeleeAttack;
        attackDelegate += RangedAttack;
        
        attackDelegate();
    }
}

// Output
// Player performs Melee Attack!
// Player performs Ranged Attack!
```

In the above example,
- The delegate `attackDelegate` is associated with both `MeleeAttack` and `RangedAttack` methods.
- When the delegate is invoked, it calls both methods in the order they were added.
# Built-In Generic Delegates
C# provides bult-in generic delegates so you don't have to create your custom delegates.
## Action
- It represents a method that does not return a value.
- It has different variants which takes in no parameters to upto 16 parameters as generics.
- It is defined in the `System` namespace.

**Syntax:**
```C#
Action<T1, T2, ...> variableName = method_or_lambda;
```

**Example of Action with no parameter:**
```C#
using System;

public class ActionDelegateExample {
    private static void Main() {
        Action greet = () => {
            Console.WriteLine("Hello");
        };
        
        greet();
    }
}
```

**Example of Action with multiple parameters and a named method:**
```C#
using System;

public class ActionDelegateMultiParamExample {
    private static void sum(int n1, int n2) {
        Console.WriteLine(n1 + n2);
    }
    
    private static void Main() {
        Action<int, int> sumAction = sum;
        sumAction(3, 4);
    }
}
```
## `Func`
It is another generic delegate type that represents a method returning a value.

**Syntax**
```C#
Func<T1, T2, ..., TResult> variableName = method_or_lambda;
```

- It is defined in the `System` namespace.
- It can also take 0 to 16 input parameters.
- The last type parameter always represents the return type.

**Usage example**
```C#
using System;

public class FuncDelegateExample {
    private static int sum(int n1, int n2) {
        return n1 + n2;
    }
    
    private static void Main() {
        Func<int, int, int> sumAction = sum;
        int result = sumAction(3, 4);
        Console.WriteLine(result);
    }
}
```
