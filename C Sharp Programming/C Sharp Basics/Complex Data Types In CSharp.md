# Arrays
- Arrays in C# are fixed-size collections that store elements of the same data type in contiguous memory locations. 
- They provide efficient access via zero-based indexing and are ideal for handling multiple related values.

```C#
int[] numbers = new int[5]; // Empty array of 5 ints (defaults to 0)
int[] scores = {10, 20, 30}; // Implicit size from values
string[] names = new[] {"Alice", "Bob"};  // Compact syntax
```

> [!Note]
> - To access the length of the array, use the `.Length` property (read-only).
> - `foreach` skips indices but can't modify elements directly.
> - Once created, the length of the array can not change.

**Declaring different types of array**
```C#
// Declare a single-dimensional array of 5 integers.
int[] array1 = new int[5];

// Declare and set array element values.
int[] array2 = [1, 2, 3, 4, 5, 6];

// Declare a two dimensional array.
int[,] multiDimensionalArray1 = new int[2, 3];

// Declare and set array element values.
int[,] multiDimensionalArray2 = { { 1, 2, 3 }, { 4, 5, 6 } };

// Declare a jagged array. (arrays of varying length)
int[][] jaggedArray = new int[6][];

// Set the values of the first array in the jagged array structure.
jaggedArray[0] = [1, 2, 3, 4];
```

> [!Important]
> The above example uses collection expressions to initialize the array with square brackets.
> Collection expressions were first introduced in C# 12, which shipped with .NET 8. If you can't upgrade to C# 12 yet, use `{` and `}` to initialize the arrays instead.
# Strings
Strings in C# are reference types used to store and manipulate text as sequences of Unicode characters, implemented as immutable objects of the `System.String` class.

**Declaration and Initialization**
- Declare strings using double quotes: `string message = "Hello, World!";`. 
- Empty strings use `""` or `string.Empty`; 
- `null` represents no string. 
- Strings support `var`: `var name = "Alice";`

**Immutability**
Strings cannot be modified after creation—operations like concatenation create new strings, not alter the original. This ensures thread safety but can impact performance with frequent changes (use `StringBuilder` instead).

**Common Operations on Strings**
- **Concatenation**: `string full = name + " " + age.ToString();`
- **Interpolation:** `$"Welcome, {name}!"`
- **Length**: `message.Length` returns character count.
- **Methods**: `ToUpper()`, `ToLower()`, `Substring(0, 5)`, `Replace("old", "new")`, `Contains("sub")`.

**Comparison**
- Use `==` or `string.Equals()` for content comparison (ignores references due to overloading). 
- Case-insensitive: `Equals(str, StringComparison.OrdinalIgnoreCase)`.

| Feature              | Details                                                   |
| -------------------- | --------------------------------------------------------- |
| Memory               | ~2 bytes per char; interned for duplicates​               |
| Null Safety          | `string.IsNullOrEmpty(str)` or `IsNullOrWhiteSpace(str)`​ |
| Raw Literals (C#11+) | `""" multiline """` preserves formatting​                 |
## Escape Sequences and Verbatim Strings
To include special characters (like backslash `\`, quotes `"`, newlines `\n`) in C# strings for `Console.WriteLine`, use escape sequences or verbatim strings.

**Escape Sequences**
Prefix special characters with a backslash `\` inside regular double-quoted strings. Common ones include:
- `\\` - literal backslash
- `\"` - literal double quote
- `\n` - newline
- `\t` - tab
- `\r` - carriage return

**For example:**
```C#
Console.WriteLine("Path: C:\\Users\\Docs");  // Outputs: Path: C:\Users\Docs
Console.WriteLine("He said \"Hello\"");      // Outputs: He said "Hello"
Console.WriteLine("Line1\nLine2");          // Outputs on two lines
```

**Verbatim Strings**
Prefix with `@` to treat backslashes literally (ignores most escapes, except `""` for quotes).
**For example:**
```C#
Console.WriteLine(@"C:\Users\Docs\File.txt");  // Outputs exactly as written
Console.WriteLine(@"Line1\nLine2");            // \n prints literally, not as newline
Console.WriteLine(@"He said ""Hello""");       // "" escapes quotes
```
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

# List
[Official Documentation](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-10.0)
**Namespace:** `Systems.Collections.Generic`
**Inheritance:** `Object` -> `List<T>`

- Represents a strongly typed list of objects that can be accessed by index. 
- Provides methods to search, sort, and manipulate lists.
- Lists in C# are dynamic, resizable collections from the `System.Collections.Generic` namespace, specifically `List<T>` where T is the element type. 
- Unlike fixed-size arrays, they grow or shrink automatically and offer rich methods for manipulation.
## Constructors

| **Name**                  | **Description**                                                                                           |
| ------------------------- | --------------------------------------------------------------------------------------------------------- |
| `List<T>()`               | Initializes a new instance of the List class that is empty and has the default initial capacity.          |
| `List<T>(IEnumerable<T>)` | Initializes a new instance of the List class that contains elements copied from the specified collection. |
| `List<T>(int capacity)`   | Initializes a new instance of the List class that is empty and has the specified initial capacity.        |
## Properties

| **Name**          | **Description**                                                                                  |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| `Capacity`        | Gets or sets the total number of elements the internal data structure can hold without resizing. |
| `Count`           | Gets the number of elements contained in the List.                                               |
| `Item(int index)` | Gets or sets the element at the specified index.                                                 |
## Methods

| **Name**                    | **Description**                                                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `Add(T)`                    | Adds an object to the end of the list.                                                                                                |
| `AddRange(IEnumerable<T>)`  | Adds the elements of the specified collection to the end of the list.                                                                 |
| `BinarySearch(T)`           | Searches the entire sorted list for the specified element using the default comparer and returns the zero-based index of the element. |
| `Clear()`                   | Removes all elements from the list.                                                                                                   |
| `Contains(T)`               | Determines whether an element exists in the list.                                                                                     |
| `Equals(Object)`            | Determines whether the specified object is equals to the current object.                                                              |
| `GetType()`                 | Gets the type of the current instance.                                                                                                |
| `IndexOf(T)`                | Searches for the specified object and returns the zero-based index of the first occurrence within the entire list.                    |
| `Insert(int index, T)`      | Inserts the specified element into the list at the specified index.                                                                   |
| `Remove(T)`                 | Removes the first occurrence of the specified object from the list.                                                                   |
| `RemoveAt(int index)`       | Removes the element at the specified index of the list.                                                                               |
| `RemoveRange(Int32, Int32)` | Removes a range of elements from the list.                                                                                            |
| `Reverse()`                 | Reverses the order of elements in the entire list.                                                                                    |
| `Reverse(Int32, Int32)`     | Reverses the order of the elements at the specified range.                                                                            |
| `Slice(Int32, Int32)`       | Creates a shallow copy of a range of elements in the source list.                                                                     |
| `Sort()`                    | Sorts the elements in the entire list using the default comparer.                                                                     |
| `ToArray()`                 | Copies the elements of the list to a new array.                                                                                       |
| `ToString()`                | Returns a string that represents the current object.                                                                                  |
