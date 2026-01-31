- Null-coalescing operator (`??`) is a binary operator that provides a concise way to handle potential null values. 
- It returns the value of its left-hand operand if the operand is not null; otherwise, it evaluates and returns the right-hand operand.
- The ?? operator simplifies code that would otherwise require an explicit if-else statement to check for null.

**Without `??`:**
```C#
string name = null;
string displayName;

if (name != null)
{
    displayName = name;
}
else
{
    displayName = "Guest";
}
Console.WriteLine(displayName); // Output: Guest
```

**Using `??`:**
```C#
string name = null;
string displayName = name ?? "Guest";

Console.WriteLine(displayName); // Output: Guest
```

> The right-hand operand is only evaluated if the left-hand operand is null, which is useful if the right-hand operand involves an expensive operation.

**Works with Reference and Nullable Value Types:** The operator can be used with both reference types (like string or classes) and nullable value types (like `int?` or `bool?`).

**Chaining:** You can chain multiple `??` operators to provide a series of fallback values. The expression will return the first non-null value encountered from left to right.
```C#
string result = possiblyNullString ?? fallbackString ?? "DefaultValue";
// If both possiblyNullString and fallbackString are null, the expression will evaluate to DefaultValue.
```

**Combination with Null-Conditional Operator:** The `??` operator is frequently used with the null-conditional operator (`?.` or `?[]`) to safely access members of a potentially null object and provide a default if the entire chain is null.
```C#
string city = person?.Address?.City ?? "Unknown";
```
# Null-Coalescing Assingment Operator
Introduced in C# 8.0, the null-coalescing assignment operator (`??=`) assigns the value of its right-hand operand to its left-hand operand only if the left-hand operand evaluates to null. 

**Without `??=`:**
```C#
if (name is null)
{
    name = "DefaultName";
}
```

**Using `??=`:**
```C#
string name = null;
name ??= "DefaultName"; // name becomes "DefaultName"

string name2 = "John";
name2 ??= "DefaultName"; // name2 remains "John"
```
