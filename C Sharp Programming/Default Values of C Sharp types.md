The following table shows the default values of C# types:

| **Type**                                 | **Default Value**                                                                                                                                                         |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Any reference type                       | `null`                                                                                                                                                                    |
| Any built-in integral numeric type       | 0                                                                                                                                                                         |
| Any built-in floating-point numeric type | 0                                                                                                                                                                         |
| bool                                     | false                                                                                                                                                                     |
| char                                     | `\0` U+0000                                                                                                                                                               |
| enum                                     | The value produced by the expression E(0), where "E" is the `enum` identifier.                                                                                            |
| struct                                   | The value produced by setting all value type fields to their default values and all reference type fields to `null`.                                                      |
| Any [[Nullable Types]]                   | An instance for which the `HasValue` property is `false` and `Value` property is undefined. The default value is also known as the `null` value of a nullable value type. |
# Default Value Expressions
Use the default operator to produce the default value of a type.
**For example:**
```C#
int demoVar = default(int);

Console.WriteLine(demoVar);
```
The output of the above code will be:
```Shell
0
```
Alternatively, you can also use the default literal to initialize a variable with the default value of its type.
**For example:**
```C#
int demoVar = default;

Console.WriteLine(demoVar);
```
The output of the above code will be:
```Shell
0
```
