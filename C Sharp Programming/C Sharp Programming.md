**Source Article:** https://www.guru99.com/c-sharp-tutorial.html
# Fundamentals
* An object-oriented programming language developed by Microsoft.
* It runs on .NET Framework.
* It is a general purpose high-level programming language which supports multiple [[Programming Paradigms]].
* It is approved as a standard by ECMA(European Computer Manufacturers Association) and ISO(International Organization for Standardization.
* It is designed for CLI([[Common Language Infrastructure]]).
* It has a huge community support. You can refer to Stack Overflow, `Github`, etc.
* It is used to develop web apps, desktop apps, mobile apps, games and much more.
* It is intended for use in developing software components suitable for deployment in distributed environments.
## Features of C-sharp
* Simple
* Fast Speed
* Object-oriented
* Type Safe
* Modern Programming Language
* Rich Library
* Scalable
* Interoperability, providing a way to preserve and take advantage of existing investments in unmanaged code.
# Version History
* C# was first introduced with .NET Framework 1.0 in 2002 and evolved much since then.
* Each new version of C# has built on the previous version.
* It added new features and improvements to the language.
* Developers can choose the version of C# to use based on the requirements of their application and the features they need.

| **Version** | **Date** | **.NET**               | **Visual Studio** |
| ----------- | -------- | ---------------------- | ----------------- |
| C# 1.0      | Jan 2002 | .NET Framework 1.0     | VS .NET 2002      |
| C# 2.0      | Nov 2005 | .NET Framework 2.0     | VS 2005           |
| C# 3.0      | Nov 2007 | .NET Framework 3.0/3.5 | VS 2008           |
| C# 4.0      | Apr 2010 | .NET Framework 4.0     | VS 2008           |
| C# 5.0      | Aug 2012 | .NET Framework 4.5     | VS 2012/2013      |
| C# 6.0      | Jul 2015 | .NET Framework 4.6     | VS 2013/2015      |
| C# 7.0      | Nov 2017 | .NET Core 2.0          | VS 2017           |
| C# 8.0      | Sep 2019 | .NET Core 3.0          | VS 2019           |
| C# 9.0      | Nov 2020 | .NET 5.0               | VS 2019           |
| C# 10.0     | Nov 2021 | .NET 6.0               | VS 2022           |
| C# 11.0     | Nov 2022 | .NET 7                 | VS 2022           |
# C# Code Execution
![[C Sharp Code Execution.png | center | 700]]
The core syntax of the C# language is similar to that of other C-style languages such as C, C++ and JAVA.
* Semicolons (;) are used to denote the end of a statement.
* Curly brackets, {}, are used to group statements. Statements are commonly grouped into methods, methods into classes and classes into namespaces.
* Variables are assigned using an equals sign(=), but compared using two equals sign(`==`).
* Square brackets ,`[]`, are used with arrays, both to declare them and to get a value at a given index in one of them.
# Variables
Variables are identifiers associated with values. They are declared by writing the variable's type and name, and are optionally initialized in the same statement.
* A variable is a named storage location in computer memory that holds a value.
* Variables are used to store and manipulate data in a program.
* In C#, al the variables must be declared before they can be used.
* It is the basic unit of storage in a program.
* The value stored in the variable can be changed during the execution of the program.
* Syntax: `<dataType> <variableName> = <value>`
### Types of variables
![[types of variables.png | center | 600]]
1. **Local Variables:** declared within a block.
2. **Instance or non-static variables:** declared in a class and unique to the object.
3. **Static or class variables:** declared within a class and is common to all the instances of the class.
4. **Constant variables:** can not be changed throughout the program's execution.
5. **Read Only variables:** values can only be assigned once, either at declaration or in a constructor and can not be changed afterwards.
# Data Types
* Data types specify the type of data that a valid C# variable can hold.
* C# is a strongly and statically typed language. (See [[Type Systems]]).
* It means we must declare the type of a variable that indicates the kind of values the variable is going to store, such as integer, float, decimal, text, etc.

**For example;**
```C#
string stringVar = "Hello World";
int intVar = 100;
float floatVar = 10.2f;
char charVar = 'A';
bool boolVar = true;
```

C# has a unified type system. This unified type system is called Common Type System(CTS). 
* A unified type system implies that all types, including primitives such as integers, are subclasses of `System.Object` class.
* For example, every type inherits a `ToString()` method.
* CTS separates data types into two categories:
	* Reference types: They store a reference (memory address) to the actual data, which is stored elsewhere in the memory.
		* When a reference type variable is assigned to another variable, both refer to the same memory address.
		* They are stored on the heap.
		* Includes classes, interfaces, delegates, strings, and arrays.
		* Changing the data through one variable affects the other.
	* Value types: They contain the data values within their own memory space. When the value type is assigned to another variable or passed as a method parameter, a copy of the value is created. 
		* They are stored on the stack.
		* Includes built-int types like int, bool, char, double, etc.
		* Changing the value in one variable does not affect the other.

![[C Sharp datatypes.png | center | 700]]
### Float and Double in `C#`
You need to use the `f` suffix when assigning a value to a float variable in C#.
It is to explicitly specify that the value should be treated as a `float` data type, rather than `double` data type.
1. **Default Numeric Literal Type:** In C#, numeric literals without a suffix are treated as `double` by default. **For example,** 1.0 is interpreted as a `double`.
2. **Implicit Conversion:** C# allows for implicit conversion from `double` to `float`, but not the other way around. This is because `float` has less precision that `double`.
3. **Potential Data Loss:** If you assign a `double` variable to the `float` variable without the `f` suffix, you may lose precision due to implicit conversion.
4. **Explicit type specification:** Adding the `f` suffix explicitly tells the compiler to treat the literal as `float` literal, avoiding any data loss from the implicit conversion.

Using the `f` suffix is a way to be explicit about the data you want to use, and to ensure that no precision is lost when assigning a value tot he `float` variable.
**Demonstration:**
```C#
float f1 = 1.0f;  //Explicitly a float
float f2 = 1.0;   // Implicitly converted from double, potential data loss
double d = 1.0;  // Explicitly a double
```
### `var` keyword
* The `var` keyword is used to declare an implicit type variable.
* The type of the variable is inferred from the value assigned to it.

**For example:**
```C#
var a = 637; // type is int 
var b = -9721087085262; // type is long 
var c = 120.23f; // type is float 
var d = 150.23m; // type is decimal 
var e = 'G'; // type is char 
var f = "Geeks"; // type is string
```
**Another Example:**
```C#
var demoVariable = 5;
Console.WriteLine(demoVariable);

demoVariable = 'D';
Console.WriteLine(demoVariable);  
```
The output of the above code will be:
```Shell
5
68
```
The type of the `demoVariable` will be `int`. And after we assign the character `D` to the variable, it is implicitly converted from `char` to `int` and hence the output is `68`.

## Raw String Literals
* Raw string literals are a new feature introduced in C# 11.
* It provides a more convenient way to write strings containing special characters, multiple lines, or structured text formats like JSON, XML, or regular expressions.

**Syntax:**
* Raw string literals start and end with at least three double quote characters (""").
* The string can contain any character including newlines, quotes, backslashes, and braces, without needing to escape them.

**Single-line vs multi-line:**
* Single line raw string literals require their opening and closing quotes on the same line.
* Multi-line string literals need the opening and closing quotes on their own lines.

**Indentation:**
* In multi-line raw string literals, any white space from the left of the closing quotes is removed from all lines of the string.
* Whitespace following the opening quote is ignored.

**Embedding quotes:**
* To embed triple quotes (""") within the raw string, you can use four quotes("""") to start and end the sequence.

**Interpolation:**
* Raw string literals support string interpolation using the `$$` prefix.
* The number of `$` symbols determines how many consecutive '{' and '}' braces are required to denote an interpolation.

**For example:**
```C#
string name = "demoName";
int age = 10;
string address = "demoAddress";

string json = $$"""
name = {{name}},
age = {{age}}, 
address = {{address}}
""";

Console.WriteLine(json);
```
The output of the above code is:
```Shell
name = demoName,
age = 10,
address = demoAddress
```
>[!Note]
>In this case, since we used two `$` symbols to denote the string interpolation, we needed two consecutive "{{ }}" braces to indicate the interpolating expression.
# Hello World Program
Create a new console application using DOTNET in Visual Studio IDE. 
A new folder will be generated with the project and solution file in it.
The basic console app comes with the basic `Hello woeld` program. 

**Dependencies:**
If the project was created in Visual Studio, the solution explorer will have a section called Dependencies that contains Analyzers and Frameworks.
In the frameworks section you can keep adding multiple packages from the NuGet package manager.

**Main method:**
In the earlier versions of the .NET, the `Program.cs` file had a `Main()` method but it was redacted from the .NET 6.0 and .NET 7.0, and the later versions.
Now, we directly write the statements in the `Program.cs` file without the `Main()` method.
# Expressions in C Sharp
* Typically, an expression produces a result and can be included in another expression.
> A void method call is an example of an expression that doesn't produce a result.
> It can be used only as a statement, **for example:**

```C#
Console.WriteLine("Hello, world!");
```
## Interpolated String Expressions
**Interpolated String Expressions** allow you to embed expressions and variables directly within a string, making it easier to format and manipulate string output.

**Syntax:**
The interpolated string expression starts with a `$` symbol followed by a string literal that can contain expressions enclosed in '{}' braces.

**For example:**
```C#
string demoString = "demoString";
int demoValue = 0;

Console.WriteLine($"This is a {demoString} with value {demoValue}");
```
The output of the above code will be:
```Sehll
This is a demoString with value 0
```

**Embedding Expressions:**
* You can embed any valid C# expression within '{}' braces of an interpolated string.
* the expression will be evaluated and its result will be converted to a string and inserted into the final output string.

### Structure of an interpolated string
`{<interpolationExpression>[,<alignment>][:<formatString>]}`

>[!Note]
>Elements in square brackets are optional.

* `interpolationExpression`: The expression that produces a result to be formatted. When the expression is null, the output is the empty string(`String.Empty`).
* `alignment`: It is a constant expression whose value determines the minimum number of characters in the string representation of the expression result.
	* If positive, the string representation is right-aligned.
	* If negative, the expression is left-aligned.
* `formatString`: It is a format string that is supported by the type of the expression result.

**Interpolated raw string literals:**
* After C# 11, raw string literal interpolation can be used. 
* It allows embedding expressions within a verbatim string literal that preserves newlines and other whitespaces.
* These are denoted by using multiple `$` symbols, such as `$$"""{expression}"""`.
## Lambda Expressions
* They allow you to create anonymous functions.
* Anonymous functions are a type of function that do not have a name.
* It is used when the user wants create an inline method and also wants to pass parameters in the anonymous method like other methods.
* They provide a lightweight syntax for creating small, reusable functions that can be passed as arguments to other methods or stored variables.
* It is achieved by using lambda declaration operator(=>).

**Syntax:**
```C#
(input-parameters) => expression
```
or for more complex expressions;
```C#
(input-parameters) =>
{
	//multiple statements
	return result;
}
```
### Types of lambda expressions
**Expression Lambdas:**
* They contain a single expression on the right side of the lambda declaration operator(=>).
* The expression is evaluated and the result is returned.
**For Example:**
```C#
var squaredNum = (int x) => x * x;
Console.Write(squaredNum(5));
```
The output of the above code will be:
```Shell
25
```

**Statement Lambdas:**
* It has a statement block as the lambda body.
* It can contain multiple statement.
**For example:**
```C#
var squaredNum = (int x) =>
{
    Console.WriteLine("Number: " + x);
    return x * x;
};
Console.WriteLine("Squared Number: " +  squaredNum(5));
```
You can use the lambda expressions to return values as demonstrated in the above example.
The output of the above code will be:
```Shell
Number: 5
Squared Number: 25
```
### Conversion to Delegates
* Lambda expressions can be converted to delegate types.
* The types of the input parameters and return value define the delegate types to which a lambda expression can be converted.

1. If a lambda expression **doesn't return a value**, it can be can be converted to one of the `Action` delegate types.
2. If a lambda expression **returns a value**, it can be converted to one of the `Func` delegate types.
### Benefits of lambda expressions
* **Conciseness:** Lambda expressions provide a more concise syntax for defining methods compared to traditional method declaration.
* **Inline Definition:** Lambda expressions can be defined inline where they are used, making the code more readable and maintainable.
* **Anonymous Functions:** Lambda expressions allow you to define anonymous functions without the need for a separate method declaration.
* **Delegates and expression trees:** Lambda expressions can be used to create delegates and expression trees, enabling powerful and flexible code constructs.
## Query Expressions
* They provide a declarative syntax for querying and transforming data using LINQ(Language Integrated Query) syntax.
* They allow you to write queries that resemble SQL or XQuery, making the code more readable and maintainable.

**Syntax:**
Query expressions consist of a set of clauses written in a syntax similar to SQL or XQuery. The clause are as follows:

| **Clause** | **Description**                                                                                                          |
| ---------- | ------------------------------------------------------------------------------------------------------------------------ |
| from       | Specifies a data source and a range variable (similar to an iteration variable).                                         |
| where      | Filters source element based on one or more Boolean expressions separated by logical AND or OR operators ( && or \|\| ). |
| select     | Specifies the type and shape that the elements in the returned sequence will have when the query is executed.            |
| group      | Groups query results according to a specified value.                                                                     |
| into       | Provides an identifier that can serve as a reference to the results of a join, group or select clause.                   |
| orderby    | Sorts query results in ascending or descending order based on the default comparer for the element type.                 |
| join       | Joins two data sources based on an equality comparison between two specified matching criteria.                          |
| let        | Introduces a range variable to store subexpression results in a query expression.                                        |
| in         | Contextual keyword in `join` clause.                                                                                     |
| on         | Contextual keyword in `join` clause.                                                                                     |
| equals     | Contextual keyword in `join` clause.                                                                                     |
| by         | Contextual keyword in `group` clause.                                                                                    |
| ascending  | Contextual keyword in `orderby` clause.                                                                                  |
| descending | Contextual keyword in `orderby` clause.                                                                                  |
* A query expression must start with a `from` clause and end with a `select` or `group` clause.
* Between these clauses, optional clauses can be used to perform query operations.
* To store the query, we must use `IEnumerable` type variable.
* It provides a `IEnumerator.MoveNext()` method to iterate elements.
* We can iterate elements from the `IEnumerable` sequence by using two ways:
	* `IEnumerator.MoveNext()` method.
	* `foreach` loop.
* We must use `System.Linq` namespace to execute query expressions.
### Query Variables
* Query expressions are stored in query variables.
* They are of an `enuberable` type that produces a sequence of elements when iterated over.
* Query variables can be explicitly or implicitly typed using the `var` keyword.
### Execution
* Query expressions are not executed until you iterate over the query variable using a `foreach` statement or a direct call to its `IEnumerator.MoveNext()` method.
* This allows for the deferred execution and lazy evaluation of the query.
### Comparison with method syntax
* Query expressions can be translated into method syntax using standard query operators like `Where()`, `OrderBy()`, `Select()`, etc.
* However, query syntax provides a more readable and intuitive way to express queries, especially for developers already familiar with SQL.
### Grouping and Aggregation
* Query expressions can be used to group related items and perform aggregations.
* The `group` clause groups the data based on a key, and the resulting groups can be further queried using the `into` keyword.
### Subqueries
* A query clause can contain another query expression, known as a subquery.
* Subqueries start with their own `from` clause and can be used to perform additional operations on the grouped data.
# Operators in `C#` 
* Operators are symbols that are used to perform operations on operands.
* Operands may be variables and/or constants.
* Operators are used to manipulate variables and values in a program.
* C# supports a number of operators that are classified based on the the type of operations they perform.
## Types of operators
### Unary operators
* They require only one operand.
* **For example;** `++` and `--`.
### Binary operators
* They require two operands.
* Typically, you can overload these operators, that is, specify the operator behavior for operands of the user-defined type.

Binary operators include:
1. **Arithmetic operators:** `+`, `-`, `*`, `/`, `%`.
	* They are used to perform arithmetic operations with numeric operands.
2. **Relational operators:** `<`, `<=`, `>`, `>=`, `==`, `!=`.
	* They are used to compare numeric operands.
3. **Logical operators:** `&&`, `||`, `!`.
	* They are used to perform logical operation with `boolean` operands.
4. **Bitwise operators:** `&`, `|`, `<<`, `>>`, `^`.
	* They perform bitwise or shift operations on the operands of integral types.
5. **Assignment operators:** `=`, `+=`, `-=`, `*=`, `%=`.
	* They are used to check for the equality within their operands.
### Ternary operator
* It is the conditional operator.
* `?:`
## Operator Precedence
* Operator precedence and associativity determine the order in which the operations in an expression are performed.
* You can use parentheses, (), to change the order of evaluation imposed by operator precedence and associativity.
* In an expression with multiple operators, the operators with higher precedence are evaluated before the operator with lower precedence.

The following table lists the C# operators starting with the highest precedence to the lowest.
> The operators within the same row have the same precedence.

| **Operators**                                                                                                                                                                                            | **Category or Name**                         |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| Member access operator(.), invocation operation `()`, Index operator `[]`, Post-Increment and post-decrement operators, `new`, `typeof`, `default`, `nameof`, `delegate`, `sizeof`, `stackalloc`, `x->y` | Primary                                      |
| `+x`, `-x`, `!x`, `++x`, `--x`, `^x`, `await`, `&x`, `true`, `false`                                                                                                                                     | Unary operator                               |
| `x..y`                                                                                                                                                                                                   | Range operator                               |
| `switch`, `with`                                                                                                                                                                                         | switch and with expressions                  |
| `x*y`, `x/y`, `x%y`                                                                                                                                                                                      | Multiplicative                               |
| `x+y`, `x-y`                                                                                                                                                                                             | Additive                                     |
| `<<`, `>>`, `>>>`                                                                                                                                                                                        | Shift opeartors                              |
| `<`, `>`, `<=`, `>=`, `is`, `as`                                                                                                                                                                         | Relational and type testing                  |
| `==`, `!=`                                                                                                                                                                                               | Equality                                     |
| `&`                                                                                                                                                                                                      | Booloean logical AND and Bitwise Logical AND |
| `^`                                                                                                                                                                                                      | Boolean logical XOR and Bitwise logical XOR  |
| \|                                                                                                                                                                                                       | Booloean logical OR and Bitwise logical OR   |
| `&&`                                                                                                                                                                                                     | Conditional AND                              |
| \|\|                                                                                                                                                                                                     | Conditional OR                               |
| `x??y`                                                                                                                                                                                                   | Null-coalescing operator                     |
| `c?t:f`                                                                                                                                                                                                  | Conditional operator                         |
| `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, \|=, `^=`, `<<=`, `>>=`, `>>>=`, `=>`                                                                                                                           | Assignment and Lambda declarations           |
### Null-Coalescing Operator
* The null-coalescing operator (`??`) will return the left hand side when not null.
* If it is null, it will return the right hand side.

**For example,**
```C#
object foo = null;
object bar = new object();

var c = bar ?? foo;

Console.WriteLine(c);
```
In the above scenario, `c` will be `bar` as `foo` is null.
```bash
System.Object
```
* The `??` operator can be chained removing the need of `if` checks.

**For example,**
```C#
var config = RetrieveConfigOnMachine() ??
			RetrieveConfigFromService() ??
			new DefaultConfiguration();
```
In the above scenario `config` will be the first non-null returned.
## Operator Associativity
When operators have the same precedence, associativity of the operators determines the order in which the operations are performed.
* **Left-associative operators** are evaluated in order from left to right.
Except for the assignment operators and the null-coalescing operator, all binary operators are left-associative.
**For example,** `a+b-c` will be evaluated as `(a+b)-c`.
* **Right-associative operators** are evaluated in order from right to left. 
The assignment operators, the null-coalescing operators, lambdas and the conditional operators are right associative.
**For example,** `x=y=z` will be evaluated as `x=(y=z)`.
# Conditional Statements
* Conditional statements are based on certain conditions and generate decisions accordingly.
* These statements are a bunch of codes that can be executed by "decision statements".
* These conditions have some specific "boolean expressions".
* The boolean expression of these statements generates "Boolean Value" which could be either true of false.
## Types of Conditional Statements
![[types of conditional statements.png | center | 700]]
1. **If Statement:**
```C#
bool isAuthenticated = true;
if(isAuthenticated)
{
	Console.WriteLine("Logged In.");
}
```
The above code will output "Logged In." as the condition in the if-statement was fulfilled.

2. **If-else statement:**
```C#
bool isAuthenticated = false;
if(isAuthenticated)
{
	Console.WriteLine("Logged In.");
}
else
{
	Console.WriteLine("Log In Failed.");
}
```
The above code will output "Log In Failed." as the condition in the if-statement was not fulfilled.

3. **If-else if or ladder if-statement:**
```C#
int temp = 50;
if(temp < 20)
{
	Console.WriteLine("Very Cold.");
}
else if(temp >= 20 && temp <=50)
{
	Console.WriteLine("Moderate.");
}
else
{
	Console.WriteLine("Very Hot.");
}
```
The above code will output "Moderate." as the condition in the else-if statement was fulfilled instead of the first if-statement.
>[!Note]
>You can write any number of else-if conditions in the if-else-if ladder.

4. **Switch:**
```C#
string accessPriv = "admin";
switch(accessPriv)
{
	case "admin":
	{
		Console.WriteLine("Modification access.");
		break;
	}
	case "user":
	{
		Console.WriteLine("Viewing Access.");
		break;
	}
	default:
	{
		Console.WriteLine("Not a valid user.");
		break;
	}
}
```
The above code will output "Modification Access." as the first case is true.
# Loops
* Loops are used to execute a block of code repeatedly until a certain condition is met.
* Used to repeat a block of statements for certain times.
* A loop statement continues its execution until the specified expression evaluates to false.
![[loop statement.png | center | 400]]
# Types of loops
![[types of loops.png | center | 600]]
### For Loop
* Used when the number of iterations are already known.
**For example:**
```C#
string[] names = new string[5] { "Demo1", "Demo2", "Demo3", "Demo4", "Demo5" };

for (int i=0; i<names.Length; i++)
{
    Console.WriteLine(names[i]);
}
```
The output will be:
```Shell
Demo1
Demo2
Demo3
Demo4
Demo5
```
### While Loop
* Used when number of iterations are known.
**For Example:**
```C#
string[] names = new string[5] { "Demo1", "Demo2", "Demo3", "Demo4", "Demo5" };

int i = 0;

while(i<names.Length)
{
    Console.WriteLine(names[i]);
    i++;
}
```
The output of the above code will be:
```Shell
Demo1
Demo2
Demo3
Demo4
Demo5
```
### Do-While Loop
* The condition is not checked for the first iteration of the loop, instead, the condition is checked after the loop has executed once.
* Used when the number of iterations are uncertain as it will execute the statements at least once.
```C#
int i = 0;
do 
{
	Console.WriteLine(i);
	i++;
} while(i > 5);
```
The output of the above code will be:
```o/p
0
```
## For Each Loop
* Used to iterate over the elements in an array or a collection.
* The foreach loop automatically assigns each element of the array or the collection to the local variable created for the foreach block, and then the code block inside the foreach block gets executed.
* foreach loops can be used with any type that implements `IEnumerable` or `IEnumerable<T>` interface, including arrays, lists, and other collection types.
* It handles the iteration automatically, so you don't have to worry about out of bound errors or other common issues that can arise with manual indexing.
* They are not suitable for modifying the collection being iterated over as they don't provide access to the index of the current element.
* They can only iterate in forward direction, from the first element to the last.
* They can not be used to iterate the collection in the reverse order.

**Syntax for the foreach loop is:**
```C#
foreach(datatype variableName in collectionName)
{
	//code block to be executed for each element
}
```
* `datatype` is the type of each element in the collection, such as `int`, `string`, etc.
* `variableName` is the name you want to give to the current element being iterated over.
* `in` is the keyword that connects the variable to the collection.
* `collectionName` is the array or collection you want to iterate over.
**For example:**
```C#
string[] names = new string[5] { "Demo1", "Demo2", "Demo3", "Demo4", "Demo5" };

foreach(string name in names)
{
    Console.WriteLine(name);
}
```
The output of the above code will be:
```Shell
Demo1
Demo2
Demo3
Demo4
Demo5
```
>[!Note]
>* `foreach` loop is used on enumerator type only.
>* `foreach` is read only loop.
# Jump Statements
* Jump statements are keywords that allow you to control the flow of execution in a program.
* These are used to transfer program control from one point to another point in the program.

There are five keywords in the jump statement:
## `break`
* breaks or terminates the loop or the statement in which it is present.
**For example:**
```C#
for(int i=0; i<10; i++)
{
    if(i == 5)
    {
        break;
    }
    else
    {
        Console.WriteLine(i);
    }
}
```
The output of the above code will be:
```Shell
0
1
2
3
4
```
## `continue`
* skips over the current execution or iteration of the loop to the next iteration.
**For example:**
```C#
for(int i=0; i<10; i++)
{
    if(i == 5)
    {
        continue;
    }
    else
    {
        Console.WriteLine(i);
    }
}
```
The output of the above code will be:
```Shell
0
1
2
3
4
6
7
8
9
```
## `goto`
* transfers control to a labeled statement in the same method.
**For example:**
```C#
string userType = "admin";

switch(userType)
{
    case "admin":
        {
            Console.WriteLine("You have full access.");
            goto case "user";
        }

    case "subadmin":
        {
            Console.WriteLine("You can create or delete courses.");
            break;
        }

    case "user":
        {
            Console.WriteLine("You can access the courses.");
            break;
        }

    default:
        {
            Console.WriteLine("Trial User");
            break;
        }
}
```
The output of the above code will be:
```Shell
You have full access.
You can access the courses.
```
## `return`
* terminates the execution of the current method and returns the control to the calling method.
**For example:**
```C#
void demoFunction()
{
    Console.WriteLine("The control is inside of the demoFunction.");
    return;
}

demoFunction();
Console.WriteLine("The control is passed back to the main function.");
```
The output of the above code will be:
```Shell
The control is inside of the demoFunction.
The control is passed back to the main function.
```
## `throw` 
* used to throw an exception. It creates an object of any valid exception class and throws the exception to be handled.
**For example:**
```C#
int i = 10;

try
{
    if(i > 5)
    {
        throw new Exception("NUmber greater than 5");
    }
}
catch(Exception ex)
{
    Console.WriteLine("An unexpected error has occured");
    Console.WriteLine(ex.Message);
}
```
The output of the above code will be;
```Shell
An unexpected error has occured
Number greater than 5
```
# [[Arrays in C Sharp]]
* A collection of elements of same data type that are stored in contiguous memory locations.
* Each element in an array is identified by its index or position within the array, starting from 0.
* Arrays are declared using the square brackets "[]" after the type name, followed by the array name.
* An array type is a reference type that refers to a space containing one or more elements of a certain type.
* All array types derive from a common base class, `System.Array`.
* Arrays are zero-indexed: an array of 'n' elements is indexed from 0 to (n-1).
* Array elements can be of any type, including an array type.
* Array types are reference types derived from the abstract base type `Array`.
* All arrays implement `IList` and `IEnumerable`.
* **For example,** to declare and initialize an array named `myArray` that holds 5 integers, you can use the following code:
```C#
int[] myArray = new int[5];
```
> An array in C# is what would be called a dynamic array in C++.

**Advantages of arrays:**
1. **Code optimization:** Using arrays helps in code optimization by writing less code. Rather than declaring multiple variables, we declare one variable with specific size.
2. **Random Access**: We can randomly access the data of the array by using the index assigned to the data.
3. **Easy to traverse data:** Using the indices and iteration, we can easily traverse an array.
4. **Easy to manipulate data.**
5. **Easy to sort the data:** Arrays is one of the class in `C#` that helps in arranging the data and sorting the data of the array.
## Types of Arrays
### Single-dimensional array
* It is the simplest type of array that contains only one row for storing homogeneous data.
* It has single set of square brackets "[]".
* All items in a single dimensional array are stored in a row starting from 0 to the (`sizeOfArray - 1`).
* **For example;**

```C#
int[] age;
age = new int[5];
```
![[1dArray.png | center]]
> [!Note]
> * If you do not initialize the array at the time of declaration, the array members are automatically initialized to the default initial value for the array type.
### Multi-dimensional array
* This array contains more than one row to store the data in it.
* It is also known as rectangular array because it has the same length of each row.
* It is also considered a matrix array, as it consists of rows and columns.
* It can be two-dimensional or three-dimensional or more.
* Contains more than one comma (,) within single rectangular brackets depending on the number of dimensions the array has.
**For example,** to declare an 2-d array of 3 rows and 2 columns;
```C#
int[,] myArray;
myArray = new int[3, 2];

int i, j;

for(i=0; i<3; i++)
{
    for(j=0; j<2; j++)
    {
        myArray[i, j] = j;
    }
}

for(i=0; i<3; i++)
{
    for(j=0; j<2; j++)
    {
        Console.Write(myArray[i, j] + " ");
    }
    Console.WriteLine();
}
```
The output of the above code will be:
```Shell
0 1
0 1
0 1
```
![[2dArray.png | center]]
### Jagged array
* A jagged array is an array of arrays, where each sub-array can have a different length.
* Each member array of the jagged array has a default value of null.
* Jagged arrays are useful when you need to store a collection of arrays of different sizes.

**For example,** to declare and initialize a jagged array named `myArray` that contains 3 subarrays of integers with different lengths;
```C#
int[][] myArray = new int[3][];
myArray[0] = new int[2] {1, 2};
myArray[1] = new int[3] {3, 4, 5};
myArray[2] = new int[4] {6, 7, 8, 9};
```
![[C Sharp Programming/CSharp_Programming_Assests/jaggedArray.png| center | 200]]
## Manipulating Arrays
### Initializing 1D Arrays
To initialize an array and assign the elements at the same time, use the following syntax:
```C#
int[] myArray = new int[5] {1,2,3,4,5};
```
### Initializing 2D Arrays
To initialize a 2D array at the time of declaration, use the following syntax:
```C#
int[,] multiArr = new int[3,4] 
	{{1,2,3,4},{1,2,3,4},{1,2,3,4}}
```
**Explanation:** Since the 2D array has 3 rows and 4 columns, while initializing, we used 3 set of values each containing four elements.
>[!Note]
>To access the elements of the 2D array, use for loop instead of the foreach loop.
### Accessing the elements in an array
To access each elements of the 1D array in linear way, use for each loop.
**For example;**
```C#
int[] myArray = new int[5];
myArray[0] = 1;
myArray[1] = 2;
myArray[2] = 3;
myArray[3] = 4;
myArray[4] = 5;

foreach(int demoVar in myArray)
{
    Console.WriteLine(demoVar);
}
```
The output of the above code will be:
```bash
1
2
3
4
5
```
## Array of object type
If you want the array to store elements of any type, you can specify `object` as its type.
In the unified type system of C#, all types, pre-defined and user defined, reference types and value types, inherit directly or indirectly from `Object` class.
**For example;**
```C#
object[] flexibleArray = new object[5];
flexibleArray[0] = 10;
flexibleArray[1] = 'A';
flexibleArray[2] = "Hello";

foreach(var objectItem in  flexibleArray)
{
    Console.WriteLine(objectItem);
}
```
The output of the above code will be:
```bash
10
A
Hello
```
# Strings
* String is an object of `System.String` class that represents sequence of characters.
* **For example,** "hello" is a string containing a sequence of characters 'h', 'e', 'l', 'l', and 'o'.
* We can perform many operations on strings such as concatenation, comparison, getting substring, search, trim, replacement, etc.
* In C#, string is a keyword which is an alias for `System.String` class.
* That is why string and String are equivalent. We are free to use any naming convention.

**For example;**
```C#
string s1 = "hello"; //creating string using string keyword
String s2 = "welcome"; //creating string using String class
```
* There is no null terminating character at the end of the C# string, therefore a C# string can contain any number of embedded null characters ("\0").
* The Length property of the string represents the number of `char` objects it contains, not the number of Unicode characters.
## string Vs. `System.String`
* In C#, the `string` keyword is an alias for `String`; therefore, `String` and `string` are equivalent.
* It is recommended to use `string` as it works even without `using System;`.
## Types of Strings
In C#, there are 2 types of string: immutable and mutable.
### Immutable String
* They can't be modified.
* Strings declared from `System.String` class are immutable.
* We are creating a new memory every time instead of working on the existing memory.
* Whenever the string is modified, it creates a new object which refers to the modified string and the older one becomes dereferenced.
### Mutable String
* They can be modified.
* Strings created from String Builder class are mutable.
* This keeps the record of a single instance and new instances are not created every time the string is changed.
* Hence, it does not reduce the performance of the program.
## String methods
`System.String` class supports the following methods:

| **Functions**                | **Description**                                                                                                        |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `Clone()`                    | Returns the reference to the instance of the string.                                                                   |
| `Compare(String, String)`    | Compares two specified String objects and returns an integer that indicates their relative position in the sort order. |
| `CompareTo()`                | Compares two strings and returns integer value as output.                                                              |
| `Concat()`                   | Concatenates the strings passed as arguments to `string.Concat()`.                                                     |
| `Contains()`                 | Checks whether specified character exists or not in the string value.                                                  |
| `Copy(String)`               | Create a new instance of string with the same value as a specified string.                                             |
| `EndsWith()`                 | Checks if the string ends with the given string.                                                                       |
| `Equals()`                   | Compares two strings and returns boolean value as output.                                                              |
| `IndexOf()`                  | Returns the index position of first ocurrence of specified character.                                                  |
| `Insert()`                   | Inserts a string or a character in the string at the specified position.                                               |
| `IsNullOrEmpty(String)`      | Used to indicate whether the specified string is null or an empty string.                                              |
| `IsNullOrWhiteSpace(String)` | Used to indicate whether the specified string is null, empty, or consists only of white-space characters.              |
| `Length()`                   | Returns the length of the string.                                                                                      |
| `ToUpper()`                  | Converts the string to uppercase.                                                                                      |
| `ToLower()`                  | Converts the string to lower case.                                                                                     |
## Concatenating Strings
1. **Using '+' operator:** This is the simplest way to concatenate strings and works well for concatenating a small number of strings.
**For example;**
```C#
string str1 = "Hello ";
string str2 = "World";

Console.WriteLine(str1 + str2);
```
The output of the above code will be:
```bash
Hello World
```
2. **Using `string.Concat()`:** This method can concatenate multiple strings together.
**For example;**
```C#
string str1 = "Hello ";
string str2 = "World ";
string str3 = "Program";

Console.WriteLine(string.Concat(str1, str2, str3));
```
The output of the above code will be:
```Shell
Hello World Program
```
3. **Using String Interpolation:** This method was introduced in C# 6.0. It allows you to embed expressions within string literals.
**For example;**
```C#
string str1 = "Hello ";
string str2 = "World ";
string str3 = $"{str1}{str2}!";

Console.WriteLine(str3);
```
The output of the above code will be:
```bash
Hello World !
```
4. **Using `STringBuilder`:** For scenarios when you have to concatenate strings in a loop or when dealing with a large number of strings, '`StringBuilder`' is more efficient. It reduces the **overhead of creating multiple string instances**.
**For example;**
```C#
string str1 = "Hello ";
string str2 = "World";

var sb = new System.Text.StringBuilder();
sb.Append(str1);
sb.Append(str2);
sb.Append("!");

Console.WriteLine(sb.ToString());
```
The output of the above code will be:
```bash
Hello World!
```
#### `ToString()` method in `StringBuilder`
The `ToString()` method in `StrinBuilder` is essential for converting the mutable character sequence contained in a 'StringBuilder' instance into an immutable 'String' object.
1. **Immutable nature of Strings:** 
	* In C#, strings are immutable.
	* This means once created, their contents can't be changed.
	* 'StringBuilder' is designed for scenarios where you need to modify the strings frequently.
	* To use the contents of the 'StringBuilder' as a standard string, the 'StringBuilder' object must be converted to string.
	* This is achieved by using `ToString()` method.
2. **Method Parameter Requirements:** 
	* Many methods, especially those that expect a string input, require a 'String' type.
	* The `ToString()` method allows you to convert the 'StringBuilder' object to a 'String' so that it can be passed to these methods or displayed in user interfaces.
**For example;**
```C#
StringBuilder sb = new StringBuilder(); 
sb.Append("Hello, "); 
sb.Append("World!"); 
string result = sb.ToString(); // Convert to string 
Console.WriteLine(result); // Output: Hello, World!
```
>[!Note]
>When 'StringBuilder' is passed directly to methods like `Console.WriteLine()`, the `ToString()` method is called implicitly.
>However, when there is a need to store the result or pass it to a method that strictly requires a `String`, `ToString()` method must be explicitly called.
# Object Oriented Programming
* OOPs stand for Object Oriented Programming(OOP) concept.
* C# is an object oriented programming language.
* Object oriented programming provides a clear modular structures of programs.
* This makes it easy to maintain the existing code.
* Codes can be reused without any redundancy.
* The main aim of OOP is to bind together the data and the functions that operate on them so that no other part of the code can access this data except that function.
![[object oriented concepts.png | center | 500]]
1. **Classes:** A class defines the method and property that resembles a real world entity.
2. **Objects:** Instances of the classes that helps to access the members of the class. They hold data for property fields and can interact with other objects.
3. **Encapsulation:** It refers to the bundling or grouping up of the data.
4. **Abstraction:** It focuses on representing essential features without including the background details or implementation by utilizing the access modifiers inside the class. In C#, there are several access modifiers: public, protected, private, internal and protected internal.
5. **Inheritance:** It helps in reusability of the existing data in which a class can make use of the properties and methods of another class from which it is derived.
6. **Polymorphism:** It enables objects to take on multiple forms and exhibit different behaviors based on their specific class type. The methods remain same, however, the functionality of these methods change.
## Classes
* A class is a blueprint or a template for creating objects.
* It defines the property and the behavior of the object.
* A class can have fields, properties, method and events.
* In object creation, class gets its own set of data and behavior based on properties and methods defined in the class.
**Syntax**:
```C#
<AccessSpecifier> class <className>
{
	//Member variables (properties)
	//Member functions (methods)
}
```
**For example:**
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    internal class demoClass
    {
	    //Member variable
        public int demoVar;

		//Consstructor
        public demoClass(int demoVar)
        {
            this.demoVar = demoVar;
        }

		//Member Function
        public void displayFunc()
        {
            Console.WriteLine(demoVar);
        }
    }
}
```
### Access Modifiers
* Access modifiers or specifiers are the keywords.
* They are used to specify accessibility or scope of variables and functions.
* They are keywords used to modify declarations of types and type members.
* The access modifiers, or inheritance modifiers, set the availability of classes, methods and other members.
#### `public`
* Access is not restricted.
* A public member can be accessed from anywhere, both inside and outside of the class.
#### `private`
* Access is limited to the containing type(class, struct, or interface).
* A private member is accessible only within the class in which it is defined.
#### `protected`
* Access is limited to containing class and the types derived from the containing class.
* A protected member is accessible within the class in which it is defined, and by any derived class.
#### `internal`
* Access is limited to the current assembly.
* An internal member can be accessible from any code int he same assembly.
#### `protected internal`
* Access is limited to the current assembly or types derived from the containing class.
* A protected internal member is accessible from any code in the same assemble or from within types that derive from the containing class
#### `private protected`
* Access is limited to the containing class or types derived from the containing class within the current assembly.
> `protected` members are accessible within the same class and any derived class in same or a different assembly.
> `private protected` members are accessible within the same class and the derived class within the the same assembly.
#### `file`
* The declared type is only visible in the current source file.
* File scoped types are generally used for source generators.
* Types declared with file modifier are also known as file-local types.
### Default Access Modifiers
In C#, the default access modifier depends on the context in which a type or member is declared.
**Top-Level Classes and Interfaces**:
* The default access modifier is `internal`.
* This means that if no access modifier is specified, the class or interface is accessible within the same assembly.
**Class Members(fields, methods, properties, etc.)**:
* The default access modifier is `private`.
* This restricts access to the member only within the containing class.
**Structs**:
* Similar to classes, the default access modifier for structs is `internal` for the `struct` itself and `private` for its members.
**Nested types:**
* For nested classes or `structs`, the default access modifier is `private`.
**[[Interfaces]]:**
* Members of an interface are always `public` by default.
* You can not specify any other access modifiers for them.
## Objects
* An object is a dynamically created instance of the class.
* It is created at runtime so it can also be called a runtime entity.
* All the members of the class can be accessed using the object.
* The object definition starts with the class name followed by the object name.
* The `new` operator is used to create the object.
* In C#, objects are either references or values(see [[Reference and Value Types]]). No further syntactical distinction is made between those in the code.
**Syntax:**
```C#
<className> <objectName> = new <className>();
```
**For example:**
```C#
using demoApp;

demoClass demoObj = new demoClass(5);
```
## Encapsulation
* Encapsulation is defined as the wrapping up of data under a single unit.
* It is the mechanism that binds together code and the data it manipulates.
* In a different way, encapsulation is a protective shield that prevents the data from being accessed by the code outside the shield.
* In encapsulation, data in a class is hidden from other classes, so it is also known as data--hiding.
* Encapsulation can be achieved by declaring all the variables in the class as private, that is by default.
* If you want to access the data members and member functions from outside the class definition, you need to abstract the data members and the member functions using different access modifiers.
## Abstraction
* Data abstractions is the property by virtue of which only essential details are exhibited to the user.
* Abstraction can be achieved with either abstract classes or interfaces.
The abstract keyword is used for classes and methods:
* **Abstract class:** It is a restricted class that can not be used to create objects(to access it, it must be inherited from another class).
* **Abstract method:** It can only be used in an abstract class, and does not have a body. The body is provided by the derived class (inherited from).
## Constructors
* A constructor is a special method that is used to initialize an object of a class.
* It is similar to a method that is invoked when an object of the class is created.
* However, unlike methods, a constructor has the same name as that of the class and does not have a return type.
* Whenever an instance of a class or a struct is created, its constructor is called.
* A class or struct may have multiple constructors that take different arguments.

There are several actions that are a part of initializing a new instance. Those actions take place in the following order:
* Instance fields are set to 0. This is typically done by the runtime.
* Field initializers run. The field initializers in the most derived type run.
* Base type field initializers run. Field initializers starting with the direct base through each base type to `System.Object`.
* Base instance constructors run. Any instance constructors starting with the `Object.Object` through each base class to the direct base class.
* The instance constructor runs. The instance constructor for the type runs.
* Object initializers run. If the expression includes any object initializers, those run after the instance constructor runs. Object initializers run in the textual order.
> If the static constructor hasn't run, the static constructor runs before any of the instance constructor actions take place.

### Static Constructor
* A static constructor is used to initialize any static data, or to perform a particular action that needs to be performed only once.
* It is called automatically before the first instance is created or any static members are referenced.
* A static constructor will be called at most once.

**Example of a static constructor:**
```C#
class demoClass
{
	//static variable that must be initialized at the runtime
	static readonly int demoVar;

	//Static constructor
	static demoClass()
	{
		demoVar = 10;
	}
}
```

#### Properties of Static Constructors
* A static constructor doesn't take access modifier or have parameters.
* Any class or struct can have only one static constructor.
* They can not be inherited or overloaded.
* It can be called directly and only meant to be called by Common Language Runtime (CLR). It is invoked automatically.
* The user has no control on when the static constructor is executed in the program.
* It initializes the class before the first instance is created or any static members declared in the class(not its base classes) are referenced.
* It runs before an instance constructor.
* If you don't provide a static constructor to initialize static fields, all static fields are initialized to their default values as mentioned in [[Default Values of C Sharp types]].
* If a static constructor throws an exception, the runtime doesn't invoke it a second time, and the type will remain uninitialized for the lifetime of the application domain.
* Most commonly a `TypeInitializationException` exception is thrown when a static constructor is unable to instantiate a type.
* A fields declared as `static readonly` may only be assigned as part of its declaration or in a static constructor.
* When an explicit static constructor isn't required, initialize static fields at declaration rather than through a static constructor for better runtime optimization.
#### Usage
* A typical use of static constructors is when the class is using a log fi le and the constructor is used to write entries to this file.
* They are useful when creating wrapper classes for unmanaged code, when the constructor can call the `LoadLibrary` method.
* They are also convenient to enforce runtime checks on the type parameter that can not be checked at compile time.
### Types of Constructors
1. **Default:** A constructor with no parameter is called a default constructor. It is also called a parameter-less constructor and is called automatically by using the `new` operator.
2. **Parametrized:** This constructor accepts parameters.
3. **Copy:** We use a copy constructor to create an object by copying data from another object. It takes another object of the same class as a parameter.
4. **Private:** Once constructor is private, we can not create objects of the class in other classes. It is generally used in classes that contain static members only.
**For example:**
```C#
public class Counter
{
    private Counter() { }

    public static int currentCount;

    public static int IncrementCount()
    {
        return ++currentCount;
    }
}

class TestCounter
{
    static void Main()
    {
        // If you uncomment the following statement, it will generate
        // an error because the constructor is inaccessible:
        // Counter aCounter = new Counter();   // Error

        Counter.currentCount = 100;
        Counter.IncrementCount();
        Console.WriteLine("New count: {0}", Counter.currentCount);

        // Keep the console window open in debug mode.
        Console.WriteLine("Press any key to exit.");
        Console.ReadKey();
    }
}
// Output: New count: 101
```
5. **Static:** This constructor is used to initialize the static fields or data of the class and to be executed only once.
>[!Note]
>In C#, each and every class is inherited from the Object class.
>So when we do not assign the values to the members of the class during object initialization, they are assigned default values:
>* Integer will be assigned 0.
>* String will ne null.
>* Float will be 0.0.
>* Boolean will be false.
>
>Constructors are invoked implicitly at the time of object initialization.
### Constructor Overloading
* It allows you to define multiple constructors for a class, each with a different set of parameters.
* This allows you to create objects of the class with different initial states, depending on the arguments passed to the constructor.
* It also allows you to make your code more flexible and reusable.
## Inheritance
* In C#, it is possible to inherit fields and methods from one class to another.
* It allows us to define a new class based on an existing class.
* The new class inherits the properties and methods of the existing class and can also add new properties and methods of its own.
* It promotes code reusability, simplifies code maintenance, and improves code organization.
> Classes in C# may only inherit from one class.
> A class may derive from any class that is not marked as sealed.

* A derived class can have only one direct base class. However, inheritance is transitive.
* If `CLassC` is derived from `ClassB`, and `ClassB` is derived from `ClassA`, `ClassC` inherits the members declared in `ClassB` and `ClassA`.
> Structs do not support inheritance but they can implement interfaces.

**For example:**
```C#
<accessSpecifier> class childClass : parentClass
{
	//Data Members
	//Memeber Functions
}
```
### Types of Inheritance
**Single Inheritance:**
* It allows a class to inherit properties from a single parent class, also known as a base or superclass.
![[single inheritance.png | center | 300]]
**Muti-level Inheritance:**
* In multi-level inheritance, a class is derived from another class, which in turn is derived from yet another class.
* This creates a hierarchical structure resembling a chain of inheritance, often described as a "grandparent-parent-child" relationship among classes.
![[multi-level inheritance.png | center | 400]]
**Hierarchical Inheritance:** 
* In hierarchical inheritance, a single base class is inherited by multiple derived classes.
* This structure creates a tree-like hierarchy, allowing each derived class to share common attributes and behaviors defined in the base class while also having its own unique features.
![[hierarchical inheritance.png | center | 300]]
**Hybrid Inheritance:** It is the combination of different types of inheritance.
**Multiple Inheritance:** In multiple inheritance, on child class is derived from two parent classes. It can not be achieved directly in C# using classes. This is because, in C#, one class can inherit only one class at any given time. However, it can be implemented by interfaces.
* It avoids the diamond problem from happening.
* Diamond problem is one of the main issues with multiple inheritance.
* It occurs when two classes inherit from a common base class and a third class inherits from both of these classes.
* If a base class has a method that is overridden in both derived classes, it becomes ambiguous which version of the method the third class should inheri 
# Structures
Although classes and structures are similar in the ways they are declared and how they are used, there are significant differences:
* Classes are reference types and `structs` are value types(see [[Reference and Value Types]]).
* A structure is allocated on the stack when it is declared and the variable is bound to its address.
* The memory for classes are allocated as objects on the heap. Variables are rather managed pointers on the stack that point to the objects.
# Polymorphism
* Polymorphism means multiple forms or shapes.
* It is helpful in scenarios where you have multiple forms of one or more methos of a class with the same name.
* IN C#, Polymorphism can be achieved in two ways:
	* Compile-time polymorphism / Static Polymorphism
	* Runtime polymorphism / Dynamic Polymorphism
* When we derive a class from a base class, it inherits all the methods, properties, fields and events of the base class.
* We have two ways to change the behavior or the data of the base class:
	* We can hide the base method using the new keyword.
	* We can override the base method using override keyword.
## Compile-time Polymorphism
* In this, the compiler identifies which method is being called at the compile time.
* In C#, Compile-time Polymorphism can be achieved in two ways:
	* Method Overloading
	* Constructor Overloading
### Methods
* A method is a code block that contains a series of statements. 
* A program causes the statements to be executed by calling the method and specifying any required method arguments.
* The `main` method is the entry point for every C# application and is called by the Common Language Runtime (CLR) when the program is started.
* In an application that uses [[Top Level Statements]], the `Main` method is generated by the compiler and contains all top-level statements.
#### Abstract and Virtual Methods
* Virtual methods of base class can be overridden by the derived class with its own implementation.
* Abstract members of the base class needs to be overridden by any non-abstract class which directly inherits form that class.
* If a derived class is itself abstract, it inherits the abstract members without implementing them.
#### Method Overloading
* In a C# class, we can create methods with the same name in a class if they have:
	* different number of parameters.
	* types of parameters.
* Method overloading is also known as early binding or static binding.
* This is because, the method to be called is decided at the compile time, earlier than runtime.
* In C#, we can overload methods, constructors and indexed properties.
#### Method Overriding
* In method overriding, derived class defines same method as defined in its base class.
* It is used to achieve runtime polymorphism.
* It enables you to provide implementation of methods which are already provided by its base class.
* You need to use virtual keyword with base class methods and override keyword with derived class methods.
**For example:**
```C#
//Defining the Animal Class

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    internal class animal
    {
        public virtual void MakeSound()
        {
            Console.WriteLine("The animal makes a sound.");
        }
    }

    internal class dog : animal
    {
        public override void MakeSound()
        {
            Console.WriteLine("The dog barks.");
        }
    }
}

//Using the animal class

using DemoApp;

animal demoAnimal = new animal();   
dog demoDog = new dog();

demoAnimal.MakeSound();
demoDog.MakeSound();

```
The output of the above code will be:
```Bash
The animal makes a sound.
The dog barks.
```
# Abstract Classes
* An abstract class is a class that can not be instantiated.
* It serves as a base class for other classes to inherit from.
* They are used to define a common set of properties that derived classes should have.
* `abstract` keyword is used to create n abstract class.
* An abstract class can have both abstract methods(method without body) and non-abstract methods(methods with body).
**For example:**
```C#
abstract class Test
{
	//abstract method
	public abstract void display1();

	//non-abstract method
	public void display2()
	{
	Console.WriteLine("Non-abstract method");
	}
}
```
> The statements of the non-abstract methods can be accessed by the child class directly.
> The child classes must provide the implementation of the abstract methods of abstract classes that they inherited.

>[!Sealed Modifier]
>It is not possible to modify an abstract class with the `sealed` modifier because the two modifiers have the opposite meaning. (see [[Sealed Class]])
>* The `sealed` modifier prevents a class from being inherited.
>* The `abstract` modifier requires a class to be inherited.
## `abstract` keyword
* The abstract modifier indicates that the thing being modified has a missing or incomplete implementation.
* The `abstract` modifier can be used with classes, methods, properties, indexers and events.
* Use of `abstract` modifier with classes indicate that the class is intended to be a base class of other classes, and can not be instantiated on its own.
* Members marked as `abstract` must be implemented by non-abstract classes that derive from the abstract class.
## Abstract Method
* A method that does not have a body is known as an abstract method. This is because the abstract method doesn't provide the implementation of the method itself.
* The abstract keyword is used to indicate that a method is abstract.
* An abstract method is a method that is declared but not defined in a base class, and its implementation is left to the derived classes.
* If a class contains an abstract method, the class must be an abstract class.
* An abstract method is implicitly a virtual method.
* The implementation of the abstract method is provided by a method override, which is a member of a non-abstract class.
**For example:**
```C#
public abstract void demoMethod();
```
>It is an error to use the `static` or `virtual` modifiers in an abstract method declarations.

An abstract class that implements an interface must provide implementation of all interface members.
**For example:**
```C#
interface i
{
	void demoMethod();
}

public abstract class demoClass : i
{
	public abstract void demoMethod();
}
```
## Overriding Virtual Methods in Abstract Classes
When an abstract class inherits a virtual method from a base class, the abstract class can override the virtual method with an abstract method.
**For example:**
```C#
public class demoBase
{
	pblic virtual void demoMethod()
	{
		//Original Implementation
	}
}

public abstract class childAbstract : demoBase
{
	public abstract override void demoMethod();
}

public class childNonAbstract : childAbstract
{
	public override void demoMethod()
	{
		//New implementation
	}
}
```
>A class inheriting an abstract method which was overridden by the abstract class, can not access the original implementation of the method.
>In the above example, `demoMethod` of `childNonAbstract` can not call `demoMethod` of `demoBase`.
>In this way, an abstract class can force derived classes to provide new method implementations for virtual methods.
# Interfaces
* An interface is similar to abstract class.
* However, unlike abstract classes, all methods of an interface are fully abstract(method without body).
* Any class, record or `struct` can implement the interface.
* Interfaces are data structures that contain member definitions but not actual implementation.
* We use the interface keyword to create an interface.
* Interface is a completely unimplemented class.
* All the methods inside the interface are by default public and abstract.
* We can't use access modifiers within the interface.
* By convention, the names of the interfaces start with "I".
**For example:**
```C#
interface IRectangle
{
	//method withou body
	void calculateArea();
}

interface ISquare
{
	//method withou body
	void calculateArea();
}
```
* Interface doesn't have fields.
* They specify what a class must do and not how.
* They can't have private members.
* By default, all the members of interface are public and abstract.
* Interface can't contain fields because they represent a particular implementation of data.
* Multiple inheritance is possible with the help of interfaces but not with classes.
>An interface can be a member of a namespace or a class.
## Advantages of Interface
* It is used to achieve loose coupling.
* It is used to achieve total abstraction.
* It is used to achieve component based programming.
* It is used to achieve multiple inheritance and abstraction.
* Interfaces add a plug and play like architecture into applications which can be easily injected into other components that helps in dependency injection.
* They are useful when you want to define a contract between members in different types that have different implementations.
**For example:**
* Creating an interface for Square shapes:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    internal interface ISquare
    {
        void calculateArea(int side);
    }
}

```
* Creating an interface for Rectangle shapes:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    internal interface IRectangle
    {
        void calculateArea(int le, int br);
    }
}

```
* Implementing both interfaces in a single class:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using DemoApp;

namespace DemoApp
{
    internal class shape : IRectangle, ISquare
    {
        public void calculateArea(int side)
        {
            Console.WriteLine("Area of square: " + side * side);
        }

        public void calculateArea(int le, int br)
        {
            Console.WriteLine("Area of rectangle: " + le * br);
        }
    }
}

```
* Driver program:
```C#
using DemoApp;

shape demoShape = new shape();

demoShape.calculateArea(10);

demoShape.calculateArea(20, 30);    
```
The output of the above code will be:
```Shell
Area of square: 100
Area of rectangle: 600
```
## Default interface members
* An interface may define a default implementation for the members.
* It may also define static members to provide a single implementation of common functionality.
* An interface member may declare a body. Member bodies in an interface are the default implementation.
* Members with bodies in an interface permit it to provide a "default" implementation for classes and `structs` that don't provide an overriding implementation.

An interface may include:
* Constants
* Operators
* Static Constructor
* Nested Types
* Static fields, methods, properties, indexers, and events.
* Member declarations using the explicit interface implementation syntax.
* Explicit access modifiers (the default access is public).
## Static Abstract and Virtual Members
* Starting with C# 11, an interface may define `static abstrcat` or `static virtual` members for all the member types except fields to declare that an implementing type must provide the declared members.
* When an interface declares static members, a type implementing that interface may also declare static members with the same signature.
> A class can implement multiple interfaces.
> A class can inherit a base class and also implement one or more interfaces
## Interface vs. Abstract Class
* An abstract class may have member variables as well as non abstract methods or properties. An interface cannot.
* A class or abstract class can only inherit from one class or abstract class.
* A class or abstract class may implement one or more interfaces.
* An interface can only extend other interfaces.
* An abstract class may have non-public methods and properties (also abstract ones). An interface can only have public members.
* An abstract class may have constants, static methods and static members. An interface con not.
* An abstract class may have constructors. An interface can not.

**Differences between Abstract Class and Interface:**

| **Abstract Class**                                                                       | **Interface**                                                                                                                                        |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| It can contain both declaration and the implementation parts.                            | It contains only the declaration of methods, properties, events or indexers. Since C# 8, default implementations can also be included in interfaces. |
| Multiple inheritance can not be achieved by abstract class.                              | Multiple inheritance can be achieved using interfaces.                                                                                               |
| It can contain constructor.                                                              | It does not contain constructor.                                                                                                                     |
| It can contain static members.                                                           | It does not contain static members.                                                                                                                  |
| It can contain different types of access modifiers like public, private, protected, etc. | It only contains public access modifier because everything in the interface needs to be public for other classes to implement them.                  |
| The performance of an abstract class is faster.                                          | The performance of the interface is slower as it requires time to search actual methods in the corresponding class.                                  |
| It is used to implement the core identity of the class.                                  | It is used to implement the peripheral abilities of the class.                                                                                       |
| It can be fully, partially or not implemented.                                           | It should be fully implemented.                                                                                                                      |
# Static Class and Methods
**Static Class:**
* Static means something which can not be instantiated.\
* You can not create an object of a static class.
* And hence, static members can not be accessed using an object.
* Static methods and static variables are accessible with the class name rather than an instance.
* C# static class can not contain instance constructors, instead, they have static constructors.
* Apply `static` modifier before the class name to make a class static.
**For example:**
```C#
internal static class demoCLass
{
	//static data members
	//static methods
}
```
> You can not declare instance members in the static class. All members of the static class need to be static.
> You can declare static members in normal classes. Unlike abstract class, for a member to be static, the class doesn't need to be a static class.
## Advantages of Static Class
* You will get an error if you declare any member within the static class as a non-static member.
* When you try to cerate an instance of the static class, it generates a compile time error.
* The static members can be accessed directly with their class name followed by the member name.
* We need the static members within the class, when the value of the variable or the implementation of a particular method is shared across all the instances of the class.

**For example:**
* Implementing the static class:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    internal static class Class1
    {
        public static int demoProperty;

        static Class1()
        {
            demoProperty = 10;
        }

        public static void demoMethod()
        {
            Console.WriteLine("Static Method");
        }
    }
}
```
* Driver code:
```C#
using DemoApp;

Class1.demoMethod();
Console.WriteLine("Demo Property value: " + Class1.demoProperty);
```
The output of the above code will be:
```Shell
Static Method
Demo Property value: 10
```
* A static class can be used as a container for sets of methods that just operate on the input parameter.
* They don't have to `get` or `set` any internal instance fields.

**For example:**
In .NET Class Library, the static `System.Math` class contains methods that perform mathematical operations without any requirements to store or retrieve data that is unique to a particular instance of the `Math` class.
```C#
double demoVar = -3.14;
Console.WriteLine(Math.Abs(demoVar));
Console.WriteLine(Math.Floor(demoVar));
Console.WriteLine(Math.Round(Math.Abs(demoVar)));
```
The output of the above code will be:
```Shell
3.14
-4
3
```
## Loading Static Class
* The program that references the static class can't specify when the static class is loaded.
* However, it is guaranteed to load and have its fields initialized and its static constructor called before the class is referenced for the first time in the program.
* The .NET runtime loads the type information for a static class when the program that references the class is loaded.
* A static constructor is only called once.
* The static class remains in memory for the lifetime of the application domain in which the program resides.
> To create a non-static class that only allows one instance of itself to be created, see [[Singleton Class in C Sharp]]
## Features of Static Class
* Contains only static members.
* Can't be instantiated.
* It is sealed.
* Can't contain Instance Constructors.
* Access modifiers such as `public`, `private`, `protected`, etc. are not allowed on the static constructors.
* Static constructors are private by default.
## Static Members
* A non-static class can contain static members such as methods, fields, properties or events.
* The static members of the class can be called even when no instance of the class exists and always accessed by the class name.
* Only one copy of a static members exists, regardless of how many instances of the class are created.
* Static methods and properties can't access noon-static fields and events in their containing type. 
* They also can't access an instance variable of any object unless it's explicitly passed in a method parameter.
* It is much more common to declare a non-static class with some static members than to create a whole static class.
* Two most common use cases of static fields are to:
	* keep a count of the number of objects that are instantiated.
	* store a value that must be shared among all instances.
* Static members can be overloaded but not overridden because they belong to the class and not to any instance of the class.
## `const` keyword
* Although, a field can't be declared as a `static const`, a `const` field is essentially static in its behavior. 
* It belongs to the type, not to any instance of the type.
* Therefore, `const` fields can be accessed by the same `ClasName.MemberName` notations used for static fields. No object instance is required.
# Extension Methods
*  Extension methods are additional methods.
* These methods create and add new methods to the existing class without creating new child class.
* They are the special type of static methods that can be called as instance methods of the extended type.
* We can add extension methods in both pre-defined classes and user-defined custom classes.

We need to consider the following points to define an extension method:
* An extension method should always be a static method, but they are called as if they are instance methods on the extended type.
* It must have `this` keyword associated with the class name.
* The class name should be the first parameter in the parameter list.
**For example:**
* Defining the extension method:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    internal static class IntegerExtensions
    {
        public static bool IsGreaterThan(this int num, int value)
        {
            if(num > value)
            {
                return true;
            }
            else
            {
                return false;   
            }
        }
    }
}
```
* Driver Code:
```C#
using DemoApp;

int i = 10;

bool result = i.IsGreaterThan(100);

Console.WriteLine(result);
```
The output of the above code will be:
```Shell
False
```
## Query Operators
- The most common extension methods are the LINQ standard query operators that add query functionality to the existing `System.Collections.IEnumerable` and `System.Collections.GEneric.IEnumerable<T>` types.
- To use the standard query operators, bring them into scope with `using System.LINQ;` directive.
**For example:**
```C#
int[] intArr = [10, 34, 56, 23, 76];

var result = intArr.OrderBy(g => g);
foreach(var item in result)
{
    Console.Write(item + " ");
}
```
> The above example demonstrates the use of `OrderBy` method to arrange the items in the array in ascending order.

The output of the above code will be:
```Shell
10 23 34 56 76
```
## Binding Extension Methods at Compile Time
* You can use extension methods to extend a class or interface, but not to override them.
* An extension method with the same name as an interface or the class will never be called.
* At compile time, instance method have the higher priority than the extension methods.
* This implies that, if a class has an instance method named `demoMethod()` and an extension method named `demoMethod()`, the compiler will aways bind to the instance method.
* When the compiler encounters a method invocation, it first searches for a match in the type's instance methods. If no match is found, it searches for any extension methods that are defined for the type and binds to the first extension method that it finds.

You invoke the extension method in your code with instance method syntax.
The [[Intermediate Language]](IL) generated by the compiler translates your code into a call on the static method.
This doesn't violate the principle of encapsulation. 
> Extension methods can't access the private variables of the type they are extending.


# Partial Class and Method
* Partial class is a unique feature of C#.
* You can spit the implementation of a class, struct, method, or interface in multiple `.cs` files.
* A partial class is a class declaration whose code is divided into separate files. 
* The different parts of the partial class must be marked with the keyword `partial`.
* The compiler will combine all the implementation from multiple `.cs` files when the program is compiled.
* The `partial` keyword is used to build a partial class.
* **Syntax:**
```C#
public partial demoClass
{
	public void demoMethod1()
	{
		//demoMethod1 implementation
	}
	public partial void demoPartialMethod();
}

public partial class demoClass
{
	public void demoMethod2()
	{
		//demoMethod2 implementation
	}
	public partial void demoPartialMethod()
	{
		//partial method implementation
	}
}
```
* The partial keyword indicates that other parts of the class, struct, or interface can be defined in the namespace.
* All parts must use the `partial` keyword.
* All parts must have the same accessibility, such as `public`, `private`, etc.
* If any part is declared as abstract, then the whole type is considered abstract.
* If any part is declared as sealed, then the whole type is considered sealed.
* If any part declares a base type, then the whole type inherits that class.
> The partial modifier is not available on delegates or enumeration declarations.

At compile time, attributes of partial type definitions are merged.
**For example,** consider the following declarations:
```C#
[SerializableAttribute]
partial class Moon {}
[ObsoleteAttribute]
partial class Moon {}
```
They are equivalent to the following declarations:
```C#
[SerializableAttribute]
[ObsoleteAttribute]
class Moon {}
```
The following are merged from all the partial-type definitions:
* XML comments
* Interfaces
* Generic-type parameter attributes
* Class attributes
* Members
**For example,** consider the following declarations:
```C#
partial class Earth : Planet, IRotate {}
partial class Earth : IRevolve
```
They are equivalent to the following declaration:
```C#
class Earth : Planet, IRotate, IRevolve
```
## Advantages of partial class
* Multiple developers can work simultaneously in the same class in different files.
* You can split the UI of design code to read and understand the code.
* While working with the automatically generated code, the code can be added too class without having to recreate the source file like in Visual Studio.
* But there is a drawback to it as well. When you modify a partial class, another gets modified as well.
* You can also maintain your application in an efficient manner by compressing large classes into smaller ones.
## Need for Partial Classes
* Declaring a class over separate file enables multiple programmers to work on it at the same time.
* You can add code to the class without having to recreate the source file that includes automatically generated source.
* Visual Studio uses this approach when it creates Windows Forms, Web Service wrapper code, and so on.
## Nested Partial Class
Nested types can be partial, even if the type they are nested within isn't partial itself.
**For example:**
```C#
class Container
{
	partial class Nested
	{
		void Test1() {}
	}
	partial class Nested
	{
		void Test2() {}
	}
}
```
Nested partial types are also allowed in the partial-type definitions.
**For example:**
```C#
partial class ClassOuter
{
	partial class ClassInner {}
}
partial class ClassOuter
{
	partial class ClassInnen {}
}
```
## Restrictions
* All partial-type definitions meant to be a part of the same type must be modified with the `partial` keyword.
* The `partial` keyword must only appear immediately before `class`, `struct`, or `interface` keywords.
* All partial-type definitions meant to be the part of the same type must be defined in the same assembly and the same module (`.exe` or `.dll` files). Partial definitions can't span multiple modules.
* The class name and generic type parameters must match on all partial type definitions.
* Each partial declaration must use the same parameter names in the same order.
## Partial Methods
* A partial class may contain a partial method.
* A partial method must be defined within a partial class.
* One part of the class contains the signature of the method.
* An optional implementation may be defined in the same part or another part.
* If the implementation is not provided, then method and all calls are removed at compile time.
* Both declaration and implementation of the method must have the partial keyword.
* **Syntax:**
```C#
partial void demoMethod
{
	//code
}
```
**For example:**
* Partial class `Employee` that declares the properties and methods:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    internal partial class Employee
    {
        public int employeeID;
        public string? employeeName; //"?" represents that the string is optional

        public partial void displayDetails();
    }
}
```
* Partial class `Employee` that implements the method and constructor:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    internal partial class Employee
    {
        public Employee(int employeeID, string employeeName)
        {
            this.employeeID = employeeID;
            this.employeeName = employeeName;
        }

        public partial void displayDetails()
        {
            Console.WriteLine("Employee ID: " + employeeID);
            Console.WriteLine($"Employee Name: " + employeeName);
        }
    }
}
```
* Driver code:
```C#
using DemoApp;

Employee demoEmp = new Employee(1, "Demo Employee");

demoEmp.displayDetails();
```
The output of the above code will be:
```Shell
Employee ID: 1
Employee Name: Demo Employee
```
An implementation isn't required for a partial method if the signature obeys the following rules:
* The declaration doesn't include any access modifiers. Then the method will have `private` access by default.
* The return type is void.
* None of the parameters have the `out` modifier.
* The method declaration can't include any of the following modifiers.
	* `virual`
	* `override`
	* `sealed`
	* `new`
	* `extern`
> The method and all calls to the method are removed at compile time, if there's no implementation.
### Rules for Partial Methods
* Partial method declarations must begin with the keyword `partial`.
* Partial method signatures in both parts of the partial type must match.
* Partial methods can have `static` and `unsafe` modifiers.
* Partial methods can be generic.
* You can make a delegate to a partial method defined and implemented, but not to a partial method that doesn't have an implementation.
# Property
* Property is a class member that exposes that class's private fields. 
* It provides a flexible mechanism to read, write and compute the value of a private field.
* Internally, C# properties are special methods called accessors.
* It has two accessors, a get property accessor or a getter and a set property accessor or a setter.
* A get accessor returns a property value, and a set accessor assigns a new value.
* The `value` keyword represents the value of the property.

The general form of declaring a property is as follows:
```C#
{
	get {}
	set {}
}
```
Unlike fields, properties do not denote storage locations and can not be passed as parameters to a function.
## Property Accessors
### `get()`
It is used to return the property value.
### `set()`
It is used to assign a new value.
### `init()` 
It is used to assign a new value only during object construction.
## Usage of Properties
* C# properties can be read-only or write-only.
* We can have logic while setting values in the C# properties.
* We make fields of class private, so that fields can't be accessed from the outside of the class directly.
* Then we need to use C# properties for setting or getting values.
![[Types of Properties.png | center | 600]]
**For example:**
* C# class file:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Reflection.Metadata.Ecma335;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    internal class demoClass
    {
        //Read-Write property
        private int demoInt;

        //Read-only property
        private string demoString;

        public demoClass()
        {
            demoString = "demoString";
        }

        public int DemoInt
        {
            get { return demoInt; }
            set { demoInt = value; }
        }
        //can also be used as 
        //public int DemoInt { get; set; }

        public string DemoString
        {
            get { return demoString; }
        }
    }
}
```
* Driver code
```C#
using DemoApp;

demoClass demoObj = new demoClass();

demoObj.DemoInt = 10;
Console.WriteLine(demoObj.DemoInt);

Console.WriteLine(demoObj.DemoString);
```
The output of the above code will be:
```Shell
10
demoString
```
Using the getter and setter property we can access the private fields of the class and also control whether the property will be Read-Write, Read-only, Write-only or Auto-implemented.
## Backing Fields
* One basic pattern for implementing a properties involves using private backing fields for setting and retrieving property values.
* The `get` accessor returns the value of the private field.
* The `set` accessor may perform some data validation before assigning the value to the private field.
* Both accessors may also perform some computation r conversion before assigning or retrieving the data.
* Backing fields in C# are private fields that store the actual data for the properties.
* In C#, you can not directly access the backing fields of auto-implemented properties.
**For Example:**
```C#
private string _name;

public string Name
{
	get { return _name; }
	set
	{
		if(!string.IsNullOrWhiteSpace(value))
		{
			_name = value;
		}
	}
}
```
**Explanation:**
* `_name` is the backing field for the `Name` property.
* The property accessors (`get` and `set`) control how the value of `_name` is accessed and modified.
## Auto-Implemented Properties
* C# supports auto-implemented properties. When using auto-implemented properties, the compiler automatically creates a private backing field.
* The property get and set accessors just assign a value to or retrieve a value from the backing field without including any extra logic.
* If a property has both get and set (or get and `init`) accessor, both must be auto-implemented.
* Auto-implemented properties are defined using get and set keywords without providing any implementation.
**For Example:**
* `demoClass` definition:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    internal class demoClass
    {
        public string Name { get; set; }
        public int demoInt { get; set; }
    }
}
```
* Driver code:
```C#
using DemoApp;
demoClass demoObj = new demoClass();

demoObj.Name = "demoName";
demoObj.demoInt = 10;

Console.WriteLine(demoObj.Name);
Console.WriteLine(demoObj.demoInt);
```
The output of the above code will be:
```Shell
demoName
10
```
# Indexer
* An indexer allows an object to be indexed such as an array.
* When you define an indexer for a class, this class behaves similar to a virtual array.
* You can then access the instance of this class using the array access operator, [ ].
* Indexers resemble properties except that their accessors take parameters.
* The `this` keyword is used to define the indexer.
* Indexers do not need to be indexed by an integer value. It is up to you how to define the specific look-up mechanism.
* Indexers can be overloaded.
* Indexers can have more that one formal parameter, for example, when accessing two-dimensional array.

A one dimensional indexer has the following syntax:
```C#
element-type this[int index]
{
	//The get accessor
	get 
	{
		//return the value specified byt he index
	}
	set 
	{
		//set the value specified by the index
	}
}
```
**For example:**
* Class file:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    internal class StringIndexerType
    {
        private string[] strArray = new string[10];

        public string this[int index]
        {
            get
            {
                if(index<0 ||  index>=strArray.Length)
                {
                    throw new ArgumentOutOfRangeException("Index out of Range");
                }
                return strArray[index];
            }
            set
            {
                if(index<0 || index>=strArray.Length)
                {
                    throw new IndexOutOfRangeException("Index out of Range");
                }
                strArray[index] = value;
            }
        }
    }
}
```
* Driver code:
```C#
using DemoApp;

StringIndexerType stringIndexerType = new StringIndexerType();

stringIndexerType[0] = "String1";
stringIndexerType[1] = "String2";
stringIndexerType[2] = "String3";
stringIndexerType[3] = "String4";

for(int i=0; i<10; i++)
{
    Console.WriteLine(stringIndexerType[i]);
}
```
The output of the above code will be:
```Shell
String1
String2
String3
String4







```
> The other values will be set to null for the string.

## Indexer vs. Properties
 
| **Indexer**                                                                                           | **Properties**                                                    |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Indexers are created with this keyword.                                                               | Properties don't require this keyword.                            |
| Indexers are identified by the signature.                                                             | Properties are identified by their names.                         |
| Indexers are accessed using indices.                                                                  | Properties are accessed by their names.                           |
| Indexers are instance members, so they can't be static.                                               | Properties can be static as well as static members.               |
| A get accessor has the same formal parameter list as the indexer.                                     | A get accessor of the property has no parameters.                 |
| A set accessor has the same formal parameter list as the indexer, in addition to the value parameter. | A set accessor of the property contains implicit value parameter. |
# Enums in C Sharp
* An `enum` is a user defined data type that has a fixed set of related values.
* `Enums` are value type defined by a set of named constants of the underlying integral numeric type.
* We use the `enum` keyword to create an `enum`.
**For example:**
```C#
enum Months
{
	May,
	June, 
	July
}
```
**For example:**
* Class file:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    enum WeekDays
    {
        Monday,
        Tuesday,
        Wednesday,
        Thursday,
        Friday,
        Saturday,
        Sunday
    }
    internal class EnumDemo
    {
        public void display()
        {
            Console.WriteLine(WeekDays.Monday);
            int day = (int)WeekDays.Monday;
            Console.WriteLine(WeekDays.Monday + " : " + day);

            Console.WriteLine(WeekDays.Tuesday);
            day = (int)WeekDays.Tuesday;
            Console.WriteLine(WeekDays.Tuesday + " : " + day);

            Console.WriteLine(WeekDays.Wednesday);
            day = (int)WeekDays.Wednesday;
            Console.WriteLine(WeekDays.Wednesday + " : " + day);

            Console.WriteLine(WeekDays.Thursday);
            day = (int)WeekDays.Thursday;
            Console.WriteLine(WeekDays.Thursday + " : " + day);
        }
    }
}
```
* Driver code:
```C#
using DemoApp;

EnumDemo enumDemoObj = new EnumDemo();
enumDemoObj.display();
```
The output of the above code will be:
```Shell
Monday
Monday : 0
Tuesday
Tuesday : 1
Wednesday
Wednesday : 2
Thursday
Thursday : 3
```

>[!Note]
>The values within the `enum` will be automatically assigned starting from 0. 
>In the above case, Monday is assigned 0, Tuesday is assigned 1, and so on.
>To explicitly assign another value to the `enum` values, you can use assignment operator. For example, `Monday = 10;`.

* You can not define a method inside the definition of an enumeration type.
* To add functionality to an enumeration type, create an extension method.
# Attributes
* Attributes provide a method of associating metadata, or declarative information with the code.
* After an attribute is associated with a program entity, the attribute can be queried at runtime by using a technique called reflection.

Attributes have the following properties:
* They add metadata to the program. Metadata is information about the types defined in the program.
* All .NET assemblies contain a specified set of metadata that describes the types and type members defined in the assembly.
* You can apply one or more type to entire assemblies, modules, or smaller program elements such as classes and properties.
* Attributes can accept arguments in the same way as methods and properties.
## Reflection
- Reflection provides objects (of type `Type`) that describes assemblies, modules and types.
- Reflection can be used to dynamically create an instance of a type, bind the type to an existing object, or get the type from an existing object and invoke its methods or access its fields and properties.
# Exception Handling
## Exceptions
- An exception is an unexpected event that occurs during program execution.
- They abnormally terminate the flow of the program instructions and needs to be handled.
- The actions to be performed in case of occurrence of an exception is not known to program.
- In such a case, we create an exception object and call the exception handler code.
- Responding to or handling such exceptions is called Exception Handling.
## Exception Handling in C#
- In C#, exception handling uses the `try`, `catch` and `finally` keywords to try actions that may not succeed, handle failures and clean up resources afterwards. 
- Exceptions can be generated by the Common Language Runtime (CLR), by .NET or third-party libraries, or by application code.
- Exceptions are created by using the `throw` keyword.

In many cases, an exception may be thrown not by a method that your code has called directly, but by another method further down in the call stack.
* When an exception is thrown, the CLR will unwind the stack, looking for a method with a `catch` block for the specific exception type. It will execute the first `catch` block that it finds.
* If it doesn't find an appropriate `catch` block, it will terminate the process and display a message to the user.
## Exception handler keywords
- `try`: Used to define a try block. This block holds the code that may throw an exception.
- `catch`: Used to define a catch block. This block catches exceptions thrown by the `try` block.
- `finally`: Used to define the finally block. This block holds the default code.
- `throw`: Used to throw an exception manually.
## Try-Catch Block
- The `try..catch` block is used to handle exceptions in C#.
- You can also use finally block with try and catch block.
- The finally block is always executed whether there is an exception or not.
- **Syntax:**
```C#
try 
{
	// code that may raise an exception
}
catch (Exception e)
{
	// code that handles the exception
}
finally 
{
	// this code is always executed
}
```
**For example:**
```C#
var num = 10;
var den = 0;

try
{
    if(den == 0)
    {
        throw new DivideByZeroException();
    }
    else
    {
        Console.WriteLine(num / den);
    }
}
catch(DivideByZeroException)
{
    Console.WriteLine("Attempted to divide by zero");
}
```
The output of the code will be:
```Shell
Attempted to divide by zero
```
Exceptions in C# has the following properties:
- Exceptions are types that derive from `System.Exception`.
- Once an exception occurs in the `try` block, the flow of control jumps to the first associated exception handler that is present on the call stack.
- If no exception handler for the given exception is present, the program stops executing with an error message.
- Don't catch an exception unless you can handle it and leave the program in a known state.
- Exception objects contain detailed information about the error, such as the state of the call stack and a text description of the error.
- Code in a`finally` block is executed regardless of if an exception is thrown.
- `finally` block is used to release the resources, for example, to close any streams or files that were opened in the `try` block.
![[exception handling blocks.png | center | 650]]
You can have multiple catch statements for a single try block.
- The first catch block with the appropriate exception type will handle the exception thrown by the try block.
- The `Exception` object can handle all exceptions, so it must be written at the very end of the catch blocks.

**For example:**
- Calculate class to define the logic for a division method.
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DemoApp
{
    internal class calculate
    {
        public void division()
        {
            int num1, num2;
            int result = 0;

            try
            {
                Console.Write("Enter num1: ");
                num1 = int.Parse(Console.ReadLine());

                Console.Write("Enter num2: ");
                num2 = int.Parse(Console.ReadLine());

                result = num1 / num2;
                Console.WriteLine(result);
            }
            catch (DivideByZeroException ex)
            {
                Console.WriteLine("Exception occured.");
                Console.WriteLine(ex.Message);
            }
            catch (FormatException ex)
            {
                Console.WriteLine("Exception occured.");
                Console.WriteLine(ex.Message);
            }

            // can handle all exceptions
            catch (Exception ex)
            {
                Console.WriteLine("Exception occured.");
                Console.WriteLine(ex.Message);
            }
        }
    }
}
```
- Driver code
```C#
using DemoApp;

calculate calculateDemo = new calculate();

calculateDemo.division();
```
The output of the above code will be:
```Shell
Enter num1: InvalidFormat
Exception occured.
The input string 'InvalidFormat' was not in a correct format.
```
# Anonymous Types
* It was introduced in C# 3.0.
* Anonymous types allow us to create an object that has read only properties.
* Anonymous object is an object that has no explicit type. So, it can store any kind of value. For example, a variable, object or a collection.
* They provide a way to encapsulate a set of read-only properties into a single object without having to explicitly define a type first.
* The type name is generated by the compiler and is not available at the source code level.
* The type for each property is inferred by the compiler.
* Anonymous types do not contain functions, constructors, getter and setter methods.
* C# compiler generates type name and is accessible only for the current block of code.
* These are best known as "use and throw" types.
* To create anonymous types, we must use `new` operator with an object initializer.

**For example:**
```C#
using System.Xml.Linq;

var anonyInfo = new
{
    Fname = "abc",
    Lname = "xyz"
};
Console.WriteLine("Name: {0} {1}", anonyInfo.Fname, anonyInfo.Lname);
```
The output of the above code will be:
```Shell
Name: abc xyz
```
> - Anonymous types can be nested.
> - Anonymous types can also contain an array of anonymous types.

**For example:**
```C#
using System.Xml.Linq;

var demoVar = new
{
    num1 = 1,
    nestedVar = new {num2 = 2 },
    nestedVarArray = new[]
    {
        new {num = 3 },
        new {num = 4 },
        new {num = 5}
    }
};

Console.WriteLine(demoVar.num1);
Console.WriteLine(demoVar.nestedVar.num2);
foreach(var NestedVarArray in demoVar.nestedVarArray)
{
    Console.WriteLine(NestedVarArray.num);
}
```
The output of the above code will be:
```C#
1
2
3
4
5
```
* Anonymous types are typically used in the `select` clause of a query expression to return a subset of the properties form each object in the source sequence.
* Anonymous types contain one or more public read only properties.
* No other kinds of class members, such as methods or events, are valid.
* The expression used to initialize the property can not be null, an anonymous function or a pointer type.
# Var and Dynamic
* Programming languages can be either statically typed or dynamically typed.(See [[Type Systems]])
* A statically typed language validates the code and checks for any type related errors at compile time.
* On the other hand, dynamically typed languages do not require the specification of the datatypes earlier on in the code as they check for errors at runtime.
* Earlier, C# was considered to be a statically typed language but after the introduction of the `dynamic` keyword since C# 4.0, it became a dynamically typed language.
* The difference between static typing and dynamic typing can be illustrated by the use of `var` and `dynamic` keywords.
* `var` was introduced in C# 3.0.
* `dynamic` was introduced in C# 4.0.
## Type Inference of Variables
`var`
- It is a statically typed variable.
- In other words, the data types of these variables are inferred at compile time.
- This happens based on the type of values these variables are assigned.

`dynamic`
- It is a dynamically typed variable.
- This means that their types are inferred at runtime.
## Initialization of Variables
`var`
- They are required to  be initialized at the time of declaration.
- Or else, they encounter an error: "Implicitly-typed local variables must be initialized".

`dynamic`
- They do not need to be initialized when declared.
## Changing the type of Values assigned
`var`
- It doesn't allow the type of variable assigned to be changed once it is assigned a variable at the time of declaration.
- This is because, once the value is assigned to the variable, the variable will be treated as the type it was assigned to for the rest of the program.

`dynamic`
- It allows the type of value to be changed once it is assigned initially.
- This is because, at runtime, the value assigned to the variable declared using `dynamic` keyword determine the type of the variable.
- So upon assigning a different type to the same variable, the type changes at runtime.
## Restrictions on the usage
- `dynamic` variables can be used to create properties and return values form a function.
- `var` variables can not be used for properties or to return values from a function. They can only be used as a local variable within a function.
# Delegates
* A delegate is a pointer to a method.
* It is a type that represents references to methods with a particular parameter list and return type.
* It is object-oriented, secure and type-safe than function pointer.
* A delegate holds the address of the method which can be called using that delegate.
* When a delegate is instantiated, its instance can be associated with any method with a compatible signature and return type.
* Compatible methods can be invoked through the delegate instance.
* For static methods, delegates encapsulate method only.
* For instance method, it encapsulates method and instance both.
* There are three steps involved while working with delegates:
	* Declare a delegate.
	* Ste a target method.
	* Invoke a delegate.
* The best use of a delegate is to use an event.
* **Syntax example:**
```C#
public delegate int demoDelegate(int demoVar1, int demoVar2);
```
**For example:**
* Declaring a delegate in class file:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

//Declaring a delegate
delegate int calculateDelegate(int num);

namespace DemoApp
{
    internal class DelegateExample
    {
        static int number = 5;

        public static int addition(int num)
        {
            return num + number;
        }

        public static int multiplication(int num)
        {
            return num * number;
        }
    }
}
```
* Driver code:
```C#
using DemoApp;

calculateDelegate demoDelegate1 = new calculateDelegate(DelegateExample.addition);
calculateDelegate demoDelegate2 = new calculateDelegate(DelegateExample.multiplication);

Console.WriteLine(demoDelegate1(10));
Console.WriteLine(demoDelegate2(20));
```
The output of the above code will be:
```Shell
15
100
```
> Method that the delegate is referring to must have the same signature in its declaration as well.
> For example, in the above example, `calculateDelegate` is referring to the methods that have `int num` parameter as part of their signature.

- Delegates are used to pass methods as arguments to other methods.
- Event handlers are nothing more than methods that are invoked through delegates.
- Any method from any accessible class or struct that matches the delegate type can be assigned to the delegate.
- The method can be either static or an instance method.
>[!Note]
>In the context of method overloading, the signature of a method does not include the return type.
>In the context of delegates, the signature does include the return type.
>This means a method must have the same return type as the delegate.
## Types of Delegates
![[Types of Delegates.png | center | 550]]
 * Single Cast delegates need to have multiple reference variables to hold multiple functions at a time.
 * Multi Cast Delegates do not need to have multiple reference variables to hold multiple functions at a time.

> The above example of the delegate provides the example of a Single Cast Delegate.

**Example of a Multi Cast Delegate:**
* Declaring the delegate in class file
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

//Declaring a delegate
delegate int calculateDelegate(int num);

namespace DemoApp
{
    internal class DelegateExample
    {
        static int number;

        public static int addition(int num)
        {
            number = 5;
            number = num + number;
            return number;
        }

        public static int multiplication(int num)
        {
            number = 5;
            number = num * number;
            return number;
        }

        public static int getNumber()
        {
            return number;
        }
    }
}
```
* Driver code
```C#
using DemoApp;

calculateDelegate demoDelegate = new calculateDelegate(DelegateExample.addition);

demoDelegate(10);
Console.WriteLine(DelegateExample.getNumber());

demoDelegate = new calculateDelegate(DelegateExample.multiplication);
demoDelegate(20);
Console.WriteLine(DelegateExample.getNumber());
```
The output of the above code will be:
```Shell
15
100
```
This example shows how one delegate variable can hold multiple functions at a time.
## Delegates Overview
- Delegates are similar to C++ function pointers, but delegates are fully object-oriented.
- And unlike C++ pointers to member functions, delegates encapsulate both an object instance and a method.
- They allow methods to be passed as parameters.
- They can be used to define callback methods.
- They can be chained together. This means, multiple methods can be called on a single event.
# Events
- Events in C#, being a subset of delegates are defined by using delegates.
- An event is an encapsulated delegate.
- To raise an event in C#, you need a publisher that contains the definition of the event and delegation.
- And to receive and handle an event you need a subscriber or multiple subscribers that accept an event and provide an event handler.
- These are usually implemented as publisher and subscriber classes.
- An event is created by using `event` keyword whose return type is always void.
- **Syntax:**
```C#
event delegate_name event_name;
```
- Events enable a class or object to notify other classes or objects when something of interest occurs.
- The class that sends (or raises) an event is called a publisher.
- The classes that receive (or handle) the event are called subscribers.

In a typical C# Windows Forms or Web Application, you subscribe to events raised by controls such as buttons and list boxes.
- To subscribe to an event, `+=` operator is used.
- To unsubscribe from the event, `-=` operator is used.
## Unsubscribing from the Event
- The keyword used to unsubscribe from an event is the subtraction assignment operator (-=).
- This operator is used to remove an event handler that was previously added using the addition assignment operator (+=).

**For example,** if you have an event names `RaiseCustomEvent` and a method `HandleCustomEvent` that handles this event, to unsubscribe from this event, following code will be used:
```C#
publisher.RaiseCustomEvent -= HandleCustomEvent;
```
This operation effectively detaches the specified event handler from the event,  ensuring that it will no longer be invoked when the event is raised.
## Events Overview
- The publisher determines when an event is raised.
- The subscriber determines what actions need to be taken in response to that event.
- An event can have multiple subscribers.
- A subscriber can handle multiple events from multiple publishers.
- Events that have no subscriber are never raised.
- Events are typically used to signal user actions such as button clicks or menu selection in graphical user interface (GUI).
- When an event has multiple subscribers, the event handlers are invoked synchronously when an event is raised. 
- In .NET class library, events are based on the `EventHandler` delegate and the `EventArgs` base class.
# Anonymous Methods
- An anonymous method is a method without a name.
- In C#, anonymous methods can be defined using the `delegate` keyword and can be assigned to a variable of a delegate type.
- It does not require a name or a return type.
- Anonymous methods can access variables defined in an outer function.

**For example:**
- Declaring the delegate:
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

// declaring the delegate
public delegate void Print(int value);

namespace DemoApp
{
    internal class AnonymousMethodExample
    {
    }
}
```
- Driver code:
```C#
Print print = delegate (int value)
{
    Console.WriteLine(value);
};

print(100);
```
The output of the above code will be:
```Shell
100
```
- Anonymous methods can also be passed to a method that accepts the delegate as a parameter.
- They can also be used as event handlers.
## Anonymous Method Limitations
- It can not contain jump statements like `goto`, `break`, or `continue`.
- It can not access `ref` or `out` parameters of an outer method.
- It can not have or access unsafe code.
- It can not be used on the left side of `this` parameter.
# Lambda Expressions
- C# Lambda Expression is a short bock of code that accepts parameters and returns a value.
- It is defined as an anonymous function (function without a name).
- Lambda expressions in C# are used like anonymous functions.
- In Lambda Expressions, you don't need to specify the type of value that you input thus making it more flexible to use.
- The "=>" is the lambda operator which is used in all lambda expressions.
- The lambda expression is divided into two parts:
	- the left side is the input, and the right side is the expression.

> You use the lambda expression to create an anonymous function.
## Defining a lambda expression
We can define lambda expression in C# as:
`(parameterList) => lambda body`
Here,
- `parameterList` is the list of input parameters.
- `=>` is the lambda operator.
- `lambda body` can be an expression or statement.
## Types of Lambda Expression
The lambda expressions can be of 2 types:
- **Expression Lambda:** Consists of the input and the expression.
- **Syntax:** `input => expression;`
- **Statement Lambda:** Consists of the input and a set of statements to be executed.

**For Example:**
- Expression Lambda:
```C#
int[] demoVar = {1, 2, 3, 4, 5, 5, 6};

int count = demoVar.Count(x => x==5);
Console.WriteLine(count);
```
The output of the above code will be;
```Shell
2
```
- Statement Lambda:
```C#
List<int> numbers = new List<int> { 1, 2, 3, 4, 5, 6, 5 };

var count = numbers.Count(x => { return x == 5; });
Console.WriteLine(count);
```
The output of the above code will be:
```Shell
2
```
## Converting Lambda expressions to Delegate types
- Any lambda expression can be converted to a delegate type.
- The types of its parameters and return value define the delegate type to which a lambda expression can be converted.
- If a lambda expression doesn't return a value, it can be converted to one of the action delegate types.
- A lambda expression that has 2 parameters and returns no value, can be converted into an `Action<T1, T2>` delegate.
- A lambda expression that has one parameter and returns a value can be converted to a `Func<T, TResult>` delegate.

**For example,** the following lambda expression has a parameter `x` and returns a value of `x*x`. It is assigned to a `Func<int, int>` delegate.
```C#
Func <int, int> square = x =>  x * x;
Console.WriteLine(square(5));
```
The output of the following coed will be:
```Shell
25
```
> Expression lambdas can also be converted to expression tree types.
> You use lambda expressions in any code that requires instances of delegate types or expression trees.
## Expression Lambdas
- A lambda expression with an expression on the right side of the lambda operator (=>) is called an expression lambda.
- An expression lambda returns the result of the expression and takes the following form:
`(input parametres) => expression`
- The body of the expression lambda can consist of the method call.
- However, if you are creating expression trees that are evaluated outside the context of the .NET Common Language Runtime(CLR), such as an SQL server, you shouldn't use method calls in lambda expressions. 
- This is because the methods have no meaning outside the context of .NET Common Language Runtime (CLR).
## Statement Lambdas
- A statement lambda resembles an expression lambda, except that its statements are enclosed in braces, {}.
- `(input parameters) => { <sequence of statements> }`
- The body of the statement lambda can consist of any number of statements.
- However, in practice there are typically no more than 2 or 3.
**For example:**
```C#
Action<string> greet = name =>
{
    string greeting = $"Hello {name}";
    Console.WriteLine(greeting);
};

greet("World!");
```
The output of the above code will be:
```Shell
Hello World!
```
> You can't use statement lambdas to create expression trees.

**Source article**: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions
# Expression Trees
Pre-requisite for this topic - LINQ
**Source article:** https://learn.microsoft.com/en-us/dotnet/csharp/linq/
**Source article:** https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/expression-trees/
- Expression tree is nothing but expressions arranged in a tree-like data structure.
- Each node in an expression tree is an expression.
- Expression tree is an in-memory representation of the lambda expression.
- It holds the actual elements of the query, not the result of the query.
- The expression tree makes the structure of the lambda expression transparent and explicit.
- You can interact with the data in the expression tree just as you can with any other data structure.
- **Syntax:** `Expression<TDelegate> name = lambdaExpression;`

Expression Trees can be created by using the following two ways:
![[Expression Trees.png | center | 550]]
## Expression Tree Structure
The simple structure of an `Expression<TDelegate>` has four properties:
- **Body:** The body of the expression.
- **Parameters:** The parameters of the lambda expression.
- **Node Type:** The type of the node in the tree.
- **Type:** The type of the expression.

**For example:**
```C#
using System.Linq.Expressions;

Func<string, string, string> stringJoin = (str1, str2) => string.Concat(str1, str2);

Expression<Func<string, string, string>> stringJoinExpr = (str1, str2) => string.Concat(str1, str2);

var func = stringJoinExpr.Compile();
var result = func("Hello", "World");

Console.WriteLine(result);

result = stringJoinExpr.Compile()("Hello", "Everyone");
Console.WriteLine(result);
```
The output of the above code will be:
```Shell
HelloWorld
HelloEveryone
```
