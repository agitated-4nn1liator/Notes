* Nullable types in C# allow value types to represent an additional state `null`.
* It was introduced to enable value types, which normally can not hold a null value, to accommodate the concept of "no value".
* A nullable type can hold all the values of its underlying type, with an additional "null value".
**For example:**
`Nullable<int>` can hold any integer value from "-2,147,483,648" to "2,147,483,647", or it can be null.

**Usage Context:**
* Nullable types are useful in scenarios where a value may be absent, such as database fields that can be null.
* They provide a way to handle optional data without resorting to the sentinel values like -1, or 0.
# Declaring Nullable types
1. **Using the `Nullable<T>` structure:**
```C#
Nullable<int> demoNullableInt = null;
```
2. **Using the shorthand syntax with the `?` operator:**
```C#
int? demoNullableInt = null;
```
# Properties of Nullable types
* `HasValue`: It return "true" if the nullable variable has been assigned a value; otherwise, it returns "false".
* `Value`: It retrieves the actual value of the nullable type.
> [!Note]
> If the variable is `null` attempting to access this property will throw an `InvalidOperationException`.

**For Example:**
```C#
int? demoVar = null;

if(demoVar.HasValue)
{
    Console.WriteLine("HasValue");
}

else
{
    Console.WriteLine("NoValue");
}

Console.WriteLine(demoVar.Value);
```
The output of the above code will be:
```shell
NoValue
```
This is because the variable `demoVar` is null. However, trying to access the variable will throw an exception.
# Methods of Nullable Types
* `GetValueOrDefault()`: It returns the assigned value if the variable is not null, otherwise, it returns the default value for that type.
**For example:**
```C#
int? demoVar = null;

Console.WriteLine(demoVar.GetValueOrDefault());
```
The output of the above code will be:
```Shell
0
```
> 0 is the default value of integer type.

# Null-Coalescing Operator
The null-coalescing operator (`??`) can be used to provide a default value if a nullable type is "null".
**For example:**
```C#
int? demoVar = null;

int result = demoVar ?? 10;

Console.WriteLine(result);  
```
The output of the above code will be:
```Shell
10
```
