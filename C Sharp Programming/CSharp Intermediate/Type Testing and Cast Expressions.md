- C# provides operators to perform type checking and type conversions.
- These operators include - `is`, `as`, and `typeof`.
# The `is` Operator
- The `is` operator checks if the run-time type of an expression result is compatible wit a given type.
- It also tests an expression result against a pattern.
- It is used to test whether a value matches a type or pattern at runtime.

```C#
E is T
```
- `E` is an expression that returns a value and `T` is the name of a type or a type parameter.
- `E` can't be an anonymous method or a lambda expression.

**For example**
```C#
using System;
public interface IAttackable {
    void TakeDamage();
}

class IsExample {
    public class Player : IAttackable {
        public void TakeDamage() {
            Console.WriteLine("Player took damage!");
        }
    }
    
    public class Enemy : IAttackable {
        public void TakeDamage() {
            Console.WriteLine("Enemy took damage!");
        }
    }
    
    static void Main() {
        IAttackable attackable = new Player();
        Console.WriteLine(attackable is Player);
        Console.WriteLine(attackable is IAttackable);
    }
}

// Output
// true
// true
```

> The `is` keyword works with both inheritance, `Derived` is `Base` , and interfaces `attackable` is `IAttackable`.
# The `as` Operator
- The `as` operator is used to explicitly convert the result of an expression to a given reference or nullable value type.
- If the conversion is not possible, the `as` operator returns `null`.
- Unlike the cast expression, the `as` operator never throws an exception.

The expression is of the form:
```C#
E as T
```
- `E` is an expression that returns a value and `T` is the name of a type or a parameter.

**For example**
```C#
using System;
class AsExample {
    static void Main() {
        object s1 = 123;
        string s2 = s1 as string;
        if(s2 == null) {
            Console.WriteLine("null");
        }
    }
}

// Output
// null
```
# Difference Between `is` And `as`

| **Feature** | **`is` operator** | **`as` operator** |
| -- | -- | -- |
| **Purpose** | Checks if an object's run-time type is compatible with a given type. | Attempts to convert an object to a compatible referenece or nullable type. |
| **Return type** | A `bool` value (`true` or `false`) | The object of the target type if successful, or `null` if the conversion fails. |
| **Exceptions** | Never throws an exception | Never throws an exception; returns `null` on failure. |
| **Type usage** | Used for reference, boxing, and unboxing conversions. | Used for nullable, reference, and boxing conversions. |
# Cast Expression
- A cast expression is of the form `(T)E`.
- It explicilty converts the result of expression `E` to type `T`.
- If no explicit conversion exists from type `E` to type `T`, the compiler issues an error.
- At runtime, an explicit conversion might not succees and the cast expression might throw an exception.

*For example:**
```C#
using System;
using System.Collections.Generic;

class CastExpressionExample {
    static void Main() {
        double x = 1234.7;
        int a = (int)x;
        Console.WriteLine(a);   // output: 1234
        
        int[] ints = {10, 20, 30};
        IEnumerable<int> numbers = ints;
        IList<int> list = (IList<int>)numbers;
        Console.WriteLine(list.Count);  // output: 3
        Console.WriteLine(list[1]);  // output: 20
    }
}

// Output
// 1234
// 3
// 20
```
# The `typeof` Operator
- The `typeof` operator gets the `System.Type` instance for a type.
- The argument to the `typeof` operator must be the name of a type or a type parameter, as the following example shows:

```C#
using System;
using System.Collections.Generic;

class TypeOfExample {
    private static void PrintType<T>() => Console.WriteLine(typeof(T));
    static void Main() {
        Console.WriteLine(typeof(List<string>));
        PrintType<int>();
        PrintType<System.Int32>();
        PrintType<Dictionary<int, char>>();

    // Output:
    // System.Collections.Generic.List`1[System.String]
    // System.Int32
    // System.Int32
    // System.Collections.Generic.Dictionary`2[System.Int32,System.Char]
    }
}
```
