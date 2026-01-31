# Variables
- Variables are named storage locations that hold data values of specific types.
- Variables must be assigned a value before use to avoid compilation errors. 
- Uninitialized value types default to zero-like values (e.g., `int` to 0, `bool` to `false`), while reference types default to `null`.

There are various types of variables depending on the scope, storage and parameter passing, each serving a distinct purpose:
## Static Variables
- Static variables belong to the class itself, shared across all instances with a single memory copy that persists for the program's lifetime. 
- Access them via the class name without instantiation.

**For example:**
```C#
public class Counter {
    public static int count = 0;
}
Counter.count++;  // Increments shared value for all uses
```
## Instance Variables
- Instance variables (fields) belong to each object, with separate copies per instance, storing unique data for that object. 
- Declare without `static` inside a class and accessed them via the instance of the class.

**For example:**
```C#
public class Student {
    public string name;  // Each Student object has its own name
}
Student s1 = new Student(); s1.name = "Alice";  // s1.name differs from other instances
```
## Array Elements
- Array elements are variables accessed via indices in contiguous memory blocks of fixed size, holding values of the array's type (value or reference). 
- Declare as `type[] name = new type[size];`.

**For example:**
```C#
int[] numbers = {1, 2, 3};
numbers[0] = 10;  // Modifies first element
```
## Value Parameters
- Value parameters pass copies of arguments (for value types) or references (for reference types), so changes inside the method don't affect the original. 
- Default parameter type using method signature.

**For example:**
```C#
void Increment(int x) { x++; }  // x is copy, original unchanged
int a = 5; Increment(a); 
Console.WriteLine(a);  // Outputs 5
```
## Input Parameters
- Input parameters (alias `in`) pass read-only references to prevent copying large values, but forbid modification inside the method. 
- Use for efficiency with structs.

**For example;**
```C#
void Print(in int value) { Console.WriteLine(value); }  // No changes to original
```
## Reference Parameters
- Reference parameters (`ref`) pass arguments by reference, allowing method modifications to affect the original variable; must be initialized before passing.

**For example;**
```C#
void Swap(ref int a, ref int b) { 
	int temp = a; 
	a = b; 
	b = temp; 
}
int x = 1, y = 2; Swap(ref x, ref y);  // x=2, y=1 afterward
```
## Output Parameters
- Output parameters (`out`) pass by reference for the method to assign initial values; caller doesn't need prior initialization, but method must assign before return.

**For example;**
```C#
bool TryParse(string s, out int result) { 
	/* parse logic */ 
	result = 42; 
	return true; 
}
string input = "42"; 
TryParse(input, out int num);  // num=42
```
> For more info on `in`, `out`, and `ref` keywords, see [[in, ref And out Modifiers]].
## Local Variables
- Local variables are declared inside methods, properties, or blocks, scoped to that block with automatic memory management upon exit.

**For example;**
```C#
void Method() {
    int temp = 10;  // Accessible only within Method()
    Console.WriteLine(temp);
}
```
# Primitive Data Types
* Data types specify the type of data that a valid C# variable can hold.
* C# is a strongly and statically typed language. (See [[Type Systems]]).
* It means we must declare the type of a variable that indicates the kind of values the variable is going to store, such as integer, float, decimal, text, etc.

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
## Integer Types
These handle whole numbers with varying sizes and signed/unsigned options.
- `sbyte`: 8-bit signed (-128 to 127)
- `byte`: 8-bit unsigned (0 to 255)
- `short`: 16-bit signed (-32,768 to 32,767)
- `ushort`: 16-bit unsigned (0 to 65,535)
- `int`: 32-bit signed (-2.1 billion to 2.1 billion), most common​
- `uint`: 32-bit unsigned (0 to 4.2 billion)
- `long`: 64-bit signed (-9 quintillion to 9 quintillion)
- `ulong`: 64-bit unsigned (0 to 18 quintillion)

**For example:**
```C#
int score = 100; long population = 8000000000L;
```
## Floating Point Types
These store decimal numbers with approximate precision.
- `float`: 32-bit single precision (1.5E-45 to 3.4E+38), append `f` like `3.14f`
- `double`: 64-bit double precision (5.0E-324 to 1.7E+308), default for decimals

**For example:**
```C#
float pi = 3.14f;
double precisePi = 3.14159265359;
```
## Decimal Type
`decimal`: 128-bit high precision for financial calculations (28-29 significant digits, -7.9E-28 to 7.9E+28), append `m` like `123.45m`. Avoids rounding errors unlike float/double.
## Character Type
`char`: 16-bit Unicode character (e.g., `'A'`, `'\n'`), uses single quotes.
**For example:**
```C#
char grade = 'A';
```
## Boolean Type
`bool`: true or false values, used in conditions.
**For example:**
```C#
bool isActive = true;
```

| Category  | Size       | **Common Use Cases** |
| --------- | ---------- | -------------------- |
| Integers  | 8-64 bits  | Counts, IDs          |
| Floating  | 32-64 bits | Measurements         |
| Decimal   | 128 bits   | Money                |
| Char/Bool | 16 bits    | Text flags           |
# `var`
`var` in C# is the implicit typing keyword that lets the compiler infer a variable's type from its initializer, simplifying declarations while maintaining full type safety at compile time.

- Declare with `var` followed by an initializer—the right side determines the actual type. 
- No runtime overhead; compiler replaces `var` with the inferred type in IL (Intermediate Language) code.

**For example:**
```C#
var number = 42;        // Becomes int
var text = "Hello";     // Becomes string
var pi = 3.14;          // Becomes double
var isActive = true;    // Becomes bool
```

> [!Note]
>Must initialize immediately—compiler needs the value to infer type. 
>Cannot use alone: `var x;` fails compilation. 
>Works only for local variables, not fields, parameters, or return types

**Best Practices**
- Ideal for complex types, LINQ queries, anonymous objects where explicit typing clutters code.
- Avoid when type inference obscures meaning (e.g., `var x = 5;`—use `int x = 5;` for clarity).
# Type Casting
Type casting in C# converts data from one type to another, with implicit casting happening automatically when safe and explicit casting requiring manual intervention when potential data loss occurs.
## Implicit Casting
- Implicit casting converts smaller/safer types to larger/safer ones without data loss or special syntax—the compiler handles it automatically. 
- Works for numeric widening (int to long, float to double) and inheritance (derived to base class).

**For example:**
```C#
int small = 100;
long big = small;      // Automatic: no cast needed, no data loss
double precise = small; // int → double automatically
Console.WriteLine(big);  // Outputs: 100
```
## Explicit Casting
- Explicit casting forces conversion using `(targetType)` syntax, needed for narrowing (larger to smaller types) or incompatible conversions. 
- Risks data truncation (potential data loss) or `InvalidCastException` if types don't match.

**For example:**
```C#
double large = 9.78;
int truncated = (int)large;  // Manual cast: decimal part lost
Console.WriteLine(truncated); // Outputs: 9

string text = "123";
int num = int.Parse(text);   // Safe parsing alternative
```
## `Convert` Class
The `Convert` class in C# provides static methods for safely converting between different data types, handling strings, numbers, `booleans`, and more with built-in error checking.
- `Convert` methods (like `ToInt32`, `ToDouble`, `ToString`) perform explicit type conversions, often more robust than casting since they handle nulls, different formats, and throw `FormatException` or `OverflowException` on invalid input. 
- Found in `System` namespace.

**For example:**
```C#
string input = "123.45";
int num = Convert.ToInt32(input);     // String → int (truncates to 123)
double value = Convert.ToDouble("3.14"); // String → double
bool flag = Convert.ToBoolean(1);     // Non-zero int → true
string text = Convert.ToString(42);   // int → "42"
```

**Key Methods**
- **Numbers**: `ToInt32()`, `ToDouble()`, `ToDecimal()`—parse strings or convert primitives.
- `ToString()`: Converts any type to string representation.
- **Special**: `ToBoolean(0)` returns `false`; non-zero returns.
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
# Conditional Statements
## If-Else Statements
If-else statements in C# control program flow by executing code blocks based on whether a condition evaluates to true or false.

**Syntax:**
```C#
if (condition)
{
    // Code executes if true
}
else
{
    // Code executes if false
}
```

**else-if chain**
```C#
if (score >= 90)
    grade = "A";
else if (score >= 80)
    grade = "B";
else if (score >= 70)
    grade = "C";
else
    grade = "F";
```

**Nested if-else**
```C#
if (age >= 18)
{
    if (hasLicense)
        Console.WriteLine("Can drive");
    else
        Console.WriteLine("Get a license");
}
else
{
    Console.WriteLine("Too young");
}
```
## Switch Statement
- Switch statements in C# provide a cleaner alternative to long if-else chains for testing a single value against multiple possibilities. 
- They evaluate an expression once and jump to the matching case, improving readability for scenarios like menus or `enums`.

**Syntax:**
```C#
switch (expression)
{
    case value1:
        // Code for value1
        break;
    case value2:
        // Code for value2
        break;
    default:
        // Fallback code
        break;
}
```

`break` exits the switch; without it, execution falls through to the next case (useful for grouping)

**Grouping Cases**
```C#
switch (day)
{
    case DayOfWeek.Saturday:
    case DayOfWeek.Sunday:
        Console.WriteLine("Weekend");
        break;
    default:
        Console.WriteLine("Weekday");
        break;
}
```
# Functions
- Functions in C# are called methods and encapsulate reusable code blocks that perform specific tasks. 
- They promote modularity and can accept inputs via parameters while optionally returning values.

**Syntax:**
```C#
public int Add(int a, int b) {
    return a + b;
}
```

**Parameter Types**
- **Value parameters**: Pass copies; changes inside don't affect originals (call by value).
- **ref**: Pass reference; must initialize before call, changes persist.
- **out**: Pass reference; no pre-initialization needed, must assign inside method.
# Loops
C# loops repeat code execution based on conditions, with `for`, `while`, `do while`, and `foreach` handling different iteration needs like counters, sentinels, or collections.
## For Loop
Use when the number of iterations is known, with initialization/condition/increment in one line.

**For example:**
```C#
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(i);  // Prints 0 to 4
}
```
## While Loop
Tests condition before each iteration; skips body if false initially.

**For example**
```C#
int i = 0;
while (i < 5)
{
    Console.WriteLine(i);
    i++;
}
```
## Do-While Loop
Executes body at least once, checking condition afterward.

**For example:**
```C#
int i = 0;
do
{
    Console.WriteLine(i);
    i++;
} while (i < 5);
```
## For-each Loop
- Iterates collections like arrays or Lists read-only, no index needed.
- Simplest for traversal.
- Can not modify values within `foreach` loop,
- For modifications, use `for` loop.

**For example:**
```C#
int[] numbers = {1, 2, 3};
foreach (int num in numbers)
{
    Console.WriteLine(num);
}
```
