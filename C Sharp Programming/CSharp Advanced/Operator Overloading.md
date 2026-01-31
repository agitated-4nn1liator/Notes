- Operator overloading in C# allows you to redefine the behavior of built-in operators (like +, -, `==`) for user-defined types, such as classes and structs. 
- This makes the code more intuitive and readable, allowing you to use familiar syntax with your custom objects.
# How to Overload an Operator
To overload an operator, you define a special, `public`, and `static` method within the class or `struct`, using the `operator` keyword.

The genral syntax of the method is:
```C#
public static ReturnType operator OperatorSymbol (ParameterType operand1, ...)
{
    // Custom logic
    return result;
}
```

- `public static`: Operator methods must always be `public` and `static`.
- `ReturnType`: The type of value the operation returns. It cannot be void.
- `operator`: A required keyword indicating an operator function.
- `OperatorSymbol`: The specific operator you are overloading (e.g., +, -, !).
- Parameters: Unary operators take one operand, and binary operators take two. At least one operand must be of the user-defined type in which the operator is declared.

**Example**
```C#
using System;

class OperatorOverrideExample {
    private static void Main() {
        ResourceAmount resourceA = new ResourceAmount("Wood", 12);
        ResourceAmount resourceB = new ResourceAmount("Wood", 12);
        
        ResourceAmount sumResource = resourceA + resourceB;
        Console.WriteLine(sumResource.resourceType + ": " + sumResource.amount);
    }
    
    private class ResourceAmount {
        public string resourceType;
        public int amount;
        
        public ResourceAmount(string resourceType, int amount) {
            this.resourceType = resourceType;
            this.amount = amount;
        }
        
        public static ResourceAmount operator +(ResourceAmount resourceA, ResourceAmount resourceB) {
            return new ResourceAmount(
                resourceA.resourceType,
                resourceA.amount + resourceB.amount
            );
        }
    }
}
```
# Key Rules and Limitations
- Not all operators can be overloaded. Non-overloadable operators include `&&,` `||,` `=,` `?:`, `new`, `is`, `as`, and `sizeof`.
- Overloading pairs: Certain operators must be overloaded in pairs to ensure logical consistency. These opeartors include `==` and `!=`, `<` and `>`, and `<=` and `>=`.
- Compound assignment operators (e.g., +=, -=) are automatically overloaded when their corresponding binary operator (+, -) is overloaded.
- Consistency with `Equals()` and `GetHashCode()`: When you overload == and !=, it's a best practice to also override the `Equals()` and `GetHashCode()` methods to ensure consistent value-based comparisons.
- No new operators: You can only redefine existing C# operators; you cannot create new operator symbols.

