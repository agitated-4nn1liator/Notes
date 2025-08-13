# CLI Commands
**To compile the JAVA file:** `javac <fileName.java`
**To run the JAVA file:** `java <fileName.java`
# Boilerplate Code
- They are sections of code that are repeated in  multiple programs with little to no variations.
- Since these sections of code rarely change, developers can use pre-written code to save time.
## Boilerplate Code for JAVA
```JAVA
public class demo {
	public static void main(String[] args) {
		//code
	}
}
```
> **Note:** The name of the class that contains the `main()` method must be the same as the name of the java file.
> In the above example, the name of the java file  must be `demo.java`.

# Output in JAVA
To print anything to the console, we use the following syntax in JAVA:
`System.out.print("demoOutput");`
- In the above example, there will be no next line character added at the end of the output. (See [[Escape Sequences]])
- To add the next line character at the end of the output, we have to use `println`.
- **For example,** `Syystem.out,println(demoOutput");`.
# Variables in JAVA
![[variables in JAVA.png | center | 300]]
- **Variables:** Their values can change throughout the course of the program.
- **Literals:** Their values can't change in the program. For example:
	- 2, 3, 4, etc. are number literals.
	- 'a', 'b', '@', '`*`', etc. are character literals.
## Variable Declaration
In Java, variables are declared in the following manner:
`int a = 10;`
where,
- `int` is the data type of the variable.
- `a` is the identifier.
- and, `10` is the value assigned to the variable.

> Names of the variables in java can start with any alphabet, underscore (`_`), or dollar (`$`).
# Datatypes in JAVA
- JAVA is a strongly typed language, meaning we need to specify the datatype of the variable at the time of its declaration. (See [[Type Systems]])
- In Java, there are two main groups of datatypes: Primitive datatypes and Non-primitive datatypes (Reference datatypes).
## Primitive Datatypes
Java has 8 primitive datatypes.
1. `byte`: 8-bit signed integer (1 byte), ranges from -128 to 127.
2. `short`: 16-bit signed integer (2 bytes), ranges from -32,768 to 32,767.
3. `int`: 32-bit signed integer (4 bytes), ranges from -2,147,483,648 to 2,147,483,647.
4. `long`: 64-bit signed integer (8 bytes).
5. `float`: single precision 32-bit floating point (4 bytes).
6. `double`: double precision 64-bit floating point (8 bytes).
7. `char`: single 16-bit UNICODE character, ranging from U+0000 to U+FFFF (2 bytes).
8. `bool`: represents a single bit of information, only true or false (1 byte).
## Non-Primitive (Reference) Datatypes
1. `String`: A sequence of characters.
2. `Array`: A collection of elements of the same types.
3. `Class`: User-defined datatype that encapsulates data and methods.
4. `Interface`: A reference type in JAVA,, similar to a class. It can only contain constants, method signatures, default methods, static methods, and nested types.
## Difference Between Primitive and Non-Primitive Datatypes
| **Primitive Datatype**   | **Non-Primitive Datatype**          |
| ------------------------ | ----------------------------------- |
| 8 types in JAVA          | unlimited (user-defined)            |
| Stores data.             | Stores an address. (Reference type) |
| Can hold only one value. | Can hold more than one value.       |
| Less memory requirement. | More memory requirement.            |
| Faster                   | Slower                              |
# Comments in JAVA
- These statements are ignored by the compiler.
- There are two kinds of comments in JAVA: 
	- **Single-line comments:** They begin with `//`.
	- **Multi-line comments:** The statements are enclosed in `/* statements */`.
# User Input in JAVA
There are two major ways to take input from the user in JAVA: 
- Using scanner class
- Using the `BufferedReader` class
## Scanner Class
- It is used to take user input and is present inside the `java.util` package. 
- To use the scanner class in our program, we have to import the package by using `import java.util.Scanner;` or `java.util.*;`.
- After we have successfully imported the package into the program, we have to create an object of the Scanner class and use the various methods provided by the class to take the input.
- It can be used to take input from various sources, such as strings, files, or input streams.
- By default, the Scanner class uses the whitespace as a delimiter to break the input into tokens.

**Default delimiter:**
- When the Scanner object is created, it uses whitespace (spaces, tabs, and newlines) as the default delimiter to split the input into tokens.
- **For example,** if the input string is "Hello world 1234", then the Scanner will treat "Hello", "world", and "1234" as separate tokens.

**Changing the default delimiter:**
- The default delimiter can be changed by using the `useDelimiter` method of the Scanner class.
- **For example,** if you wish to split the input using commas (,) instead of whitespaces, you can use the following method:
```JAVA
Scanner scanner = new Scanner("one,two,three");
scanner.useDelimiter(",");

while(scanner.hasNext()) {
	System.out.println(scanner.next());
}
```
The output of the above code will be:
```Shell
one
two
three
```
### Scanner Class Declaration
```JAVA
public final Scanner
	extends Object
	implements Iterator<String>
```
### Initializing Scanner Object using Constructor
- To get the Scanner instance to read user input, we need to pass the input stream (System.in) in the constructor of the Scanner class.

**For example:**
```JAVA
Scanner sacnner = new Scanner(System.in);
```
- To get the Scanner object to parse a string, we need to pass the string to the constructor of the Scanner class.

**For example:**
```JAVA
Scanner scanner = new Scanner("demoString");
```
**Scanner class constructors:**

| **Constructor**                                  | **Description**                                                                                                                 |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| `Scanner(fileSource)`                            | Constructs a scanner that produces values scanned form the specified file using the default character encoding of the platform. |
| `Scanner(fileSource, String charsetName)`        | Constructs a scanner that produces values scanned from the specified file using the specified `charset`.                        |
| `Scanner(inputStreamSource)`                     | Constructs a new scanner that produces the values scanned from the specified input stream.                                      |
| `Scanner(imputStreamSource, String charsetName)` | Constructs a new scanner that produces the values scanned from the specified input stream using the specified `charset`.        |
| `Scanner(Readable source)`                       | Creates a constructor that reads the values from any object that implements the `Readable` interface.                           |
| `Sacnner(String source)`                         | Constructs a new scanner that produces values from scanned from the specified string.                                           |
### Scanner Class Methods
| **Modifier & Type** | **Method**            | **Description**                                                                                                                                                                                                                                                                               |
| ------------------- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| void                | `close()`             | Closes the scanner and frees memory.                                                                                                                                                                                                                                                          |
| pattern             | `delimietr()`         | Gets the pattern that is being used by the Scanner object to match delimiters.                                                                                                                                                                                                                |
| boolean             | `hasNext()`           | Returns true, if the scanner has another token in its input and false, otherwise.                                                                                                                                                                                                             |
| boolean             | `hasNextBigDecimal()` | Checks if the next token in the scanner's input can be interpreted as a `BigDecimal` using the `nextBigDecimal()` or not.                                                                                                                                                                     |
| boolean             | `hasNextBigInteger()` | Checks if the next token in the scanner's input can be interpreted as a `BigInteger` using the `nextBigInteger()` or not.                                                                                                                                                                     |
| boolean             | `hasNextBoolean()`    | Checks if the next token in the scanner's input can be interpreted as a `Boolean` using the `nextBoolean()` or not.                                                                                                                                                                           |
| boolean             | `hasNextByte()`       | Checks if the next token in the scanner's input can be interpreted as a `Byte` or not.                                                                                                                                                                                                        |
| boolean             | `hasNextDouble()`     | Checks if the next token in the scanner's input can be interpreted as a `Double` or not.                                                                                                                                                                                                      |
| boolean             | `hasNextFloat()`      | Checks if the next token in the scanner's input can be interpreted as a `Float` or not.                                                                                                                                                                                                       |
| boolean             | `hasNextInt()`        | Checks if the next token in the scanner's input can be interpreted as a `Int` or not.                                                                                                                                                                                                         |
| boolean             | `hasNextLine()`       | Checks if there is another line in the scanner's input or not.                                                                                                                                                                                                                                |
| IOException         | `ioException()`       | Gets the last `IOException` thrown by the scanner class.                                                                                                                                                                                                                                      |
| String              | `next()`              | Gets the next complete token from the scanner in use.                                                                                                                                                                                                                                         |
| BigDecimal          | `nextBigDecimal()`    | Scans the next token as a `BigDecimal`.                                                                                                                                                                                                                                                       |
| BigInteger          | `nextBigInteger()`    | Scans the next token as a `BigInteger`.                                                                                                                                                                                                                                                       |
| boolean             | `nextBoolean()`       | Scans the next token as a boolean value.                                                                                                                                                                                                                                                      |
| byte                | `nextByte()`          | Scans the next token as a Byte.                                                                                                                                                                                                                                                               |
| double              | `nextDouble()`        | Scans the next token as a Double.                                                                                                                                                                                                                                                             |
| float               | `nextFloat()`         | Scans the next token as a Float.                                                                                                                                                                                                                                                              |
| int                 | `nextInt()`           | Scans the next token as an Int.                                                                                                                                                                                                                                                               |
| String              | `nextLine()`          | Used to get the entire input string that was provided to the Scanner object.                                                                                                                                                                                                                  |
| long                | `nextLong()`          | Scans the next token as a Long.                                                                                                                                                                                                                                                               |
| short               | `nextShort()`         | Scans the next token as a Short.                                                                                                                                                                                                                                                              |
| int                 | `radix()`             | Gets the default radix of the scanner in use. Radix specifies the base o the number system for parsing integer values.                                                                                                                                                                        |
| Scanner             | `reset()`             | It doesn't reset the input stream but rather it resets the Scanner object to its initial state. It reinitializes the Scanner with the same `Readable` or `InputStream` that it was originally constructed with, effectively discarding any state or settings applied to the Scanner instance. |
| Scanner             | `skip()`              | It skips the input that matches the specified pattern, ignoring any delimiters.                                                                                                                                                                                                               |
| `Stream<String>`    | `tokens()`            | Used to get the Stream of delimiter-separated tokens from the Scanner object.                                                                                                                                                                                                                 |
| String              | `toString()`          | Used to get the String representation of the Scanner.                                                                                                                                                                                                                                         |
| Scanner             | `useDelimiter()`      | Set custom delimiter pattern for the Scanner object.                                                                                                                                                                                                                                          |
| Scanner             | `useRadix()`          | Set the default radix of the Scanner object.                                                                                                                                                                                                                                                  |
**`tokens()` method in Scanner class:**
- It returns a `Stream<String>` of all tokens in the input, split according to the current delimiter pattern of the Scanner object.
- It uses JAVA Stream API operations to process tokens, such as filtering, mapping or collecting them.

**For example;**
```JAVA
import java.util.Scanner;
import java.util.stream.Stream;

public class javaBasics {
  public static void main(String[] args) {
    Scanner scanner = new Scanner("56 23 22");
    Stream<String> tokens = scanner.tokens();
    tokens.forEach(System.out::println);
    scanner.close();
  }
}
```
The output of the code will be:
```Shell
56
23
22
```
## Taking a Single Character User Input
We can use `charAt()` method to take a single character input from the user. 
The syntax to do so is as follows:
```JAVA
Scanner scanner = new Scanner(System.in);
char demoChar = scanner.next.charAt(0);
```
`charAt()`:
- The `charAt()` method in java is a built-in function of the `String` class that allows you to retrieve a specific character from a string based on its index.
- It takes an integer value as its parameter representing the index of the character you want to retrieve. 
- It returns the character located at the specified index. 
- If the index is out of range, it throws a `StringIndexOutOfBoundsException`.

**Use cases:**
- It is used when you need to process or analyze individual characters in a string, such as checking for vowels or consonants.
- It is also used for parsing strings, such as extracting specific characters from the formatted data.
- It can be used inside the loops to iterate over each character of the string.
# Floats in JAVA
- When a floating point number literal is declared, it is treated as a 'double' by default. 
- If we want the number literal to be treated as a float, we need to explicitly specify it by adding a 'f' or 'F' at the end of the number.
- **For example,** '1.23' will be treated as a double, whereas, '1.23f' will be treated as a float.
- F-suffix makes it so that the floating point becomes a float-literal, otherwise, it is treated as a double-literal.
- Trying to assign a floating-point literal to a float variable without adding the f-suffix will give a compile time error.

**For example;**
`float num1 = 6.022e23f` is a float literal.
Where, the value of num1 is `6.022 * 10^23`. The 'e' is used for the scientific notation.
# Type Conversion
- It refers to the process of converting a value from one data type to another.
- We can perform type conversions when,
	- type compatible
	- destination type > source type
	- **For example;** byte -> short -> int -> long -> float -> double
- There are two main types of type conversions in JAVA;
	- Implicit / Automatic conversion (Widening)
	- Explicit conversion (Narrowing)
## Implicit Type Conversion (Widening)
- It occurs when a smaller data type is assigned to a larger data type.
- It is referred to as widening conversion and is safe.
- No data is lost in this type conversion.
- It follows the following hierarchy:
byte -> short -> int -> long -> float -> double
## Explicit Type Conversion (Narrowing)
- It occurs when a larger data type is converted to a smaller data type.
- It requires an explicit type casting as it may result in potential data loss.

**For example,**
```JAVA
double num1 = 1.23;
int num2 = (int) num1;
```
## Conversion Between Numeric Types
- There are methods in JAVA that are used to convert between different numeric types and Strings.
### String -> Integer
```java
String str = "123";
int num = Integer.parseInt(str);
```
### Integer -> String
```java
int num = 123;
String str = Integer.toString(num);
```
# Type Promotion in Expressions
- It refers to the automatic conversion of smaller data types to larger data types during operations, particularly in the context of method overloading and arithmetic operations.
- It helps ensure the the operations are performed without any data loss.
- It also helps the JAVA compiler determine which method to invoke when multiple overloaded methods are present.

If there are more than one types of operands present in the expression, then:
- Java automatically promotes each byte, short, or char operand to int when evaluating an expression.
- If one of the operand is long, float, or double, then the entire expression is promoted to long, float or double respectively.
## Type Promotion in Method Overloading
- When a method is called with an argument that does not match any existing method signature, then java attempts to promote the argument to match the method that can accept a larger data type.

**For example;**
```java
class demo {
  public void display(int a) {
    System.out.println(a);
  }
}

public class javaBasics {
  public static void main(String[] args) {
    demo obj = new demo();
    obj.display('A');
  }
}
```
The output of the above code will be:
```Shell
65
```
**Explanation:** In the above example, 'A' is promoted to its integer equivalent, which is 65, when passed to the `display(int)` method.
### Automatic Promotion Rules
- If a method accepting a parameter of larger type is called with a parameter of smaller type, the smaller parameter is automatically promoted to the larger type.
- If no suitable method is found after all possible promotions, a compile-time error occurs.
- Automatic promotion only occurs from smaller to larger types. Attempting to promote from larger to smaller types require an explicit casting.
# Operators in JAVA
- Symbols that tell compiler to perform some operation
- **For example,** `sum = a + b`,  where `+` is the arithmetic operator.

**Types of operators:** 
- Arithmetic Operators (Binary / Unary / Ternary)
- Relational Operators
- Logical Operators
- Bitwise (Bit-Manipulation) Operators
- Assignment Operators
## Arithmetic Operators
These operators are divided in two sections. Binary operators and Unary operators.
- **Binary operators:** They require two operands to perform any operation.
- **Unary operators:** They require one operand to perform any specified operation.
### Binary Arithmetic Operators
1. **Addition(+):** Adds two operands.
2. **Subtraction(`-`):** Subtracts two operands.
3. **Multiplication(`*`):** Multiplies two operands.
4. **Division(/):** Divides two operands.
5. **Modulus(%):** Finds the remainder among the two operands.
### Unary Operators
1. **Increment:(++)** Increases a variable's value by 1. It can be used in prefix (pre-increment) and postfix (post-increment).
2. **Decrement(`--`):** Decreases the variable's value by 1. It is also available in prefix and postfix forms.
## Relational Operators
- These operators are used to compare two values or expressions.
- They return a `boolean` result, indicating `true` or `false`.
- They can be used with numeric types (such as `int`, `float`, `double`), characters (`char`), and even objects using the `.equals()` method for comparison.

**Types of relational operators:** 
1. **Equals to(`==`):** Checks if two values are equal.
2. **Not equals to (`!=`):** Checks if two values are not equal.
3. **Greater than (`>`):** Checks if the left operand is greater than the right operand.
4. **Less than (`<`):** Checks if the left operand is less than the right operand.
5. **Greater than or Equals to(`>=`):** Checks if the left operand is greater than or equals to the right operand.
6. **Less than or equals to (`<=`):** Checks if the left operand is less than or equals to the right operand.
## Logical Operators
- They are used to perform logical operations on boolean expressions.
- They are used for decision-making processes in programming. 

**Types of logical operators:**
1. **Logical AND(`&&`):** 
	- Returns `true` only if both operands are `true`.
	- If the first operand is `false`, the second operand is not evaluated. This is because of the short-circuit evaluation approach that java follows.
2. **Logical OR (`||`):** 
	- Returns `true` if at least one of the operands is `true`.
	- IF the first operand is `true`, the second operand is not evaluated (short-circuit evaluation).
3. **Logical NOT(`!`):** 
	- Inverts the value of a boolean expression.
	- If the expression is `true`, it returns `false`, and vice versa.
	- This is a unary operator, meaning it operates on a single operand.
4. **Logical XOR(`^`):** 
	- Returns `true` if the operands are different, meaning one of the operand is `true` and the other one is `false`.
### Short-Circuit Evaluation
- Java employs short-circuit evaluation in evaluating the expressions.
- This means, if the result can be determined from the first operand, the second operand is not evaluated.
- It improves performance and prevents potential errors, especially when the second operand involves a method call or operation that could fail.
## Bitwise Operators
- These operators are used to perform operations on the individual bits of integer data types.
- They allow you to manipulate the binary representation of the numbers at the bit level. (Refer to [[Bitmask And Binary Representation (Bit Manipulation)]])

**Types of Bitwise operators:**
1. **Bitwise AND(`&`):** 
	- Performs a bitwise AND operation on each pair of the corresponding bits.
	- The resulting bit is 1, if both bits are 1, otherwise it is 0.
	- **For example,** `5 & 3` will give 1. (binary `0101` & `0011` = `0001`)
2. **Bitwise OR(`|`):** 
	- Performs a bitwise OR operation on each pair of corresponding bits.
	- The result is 1 if either or both bits are 1, otherwise, it is 0.
3. **Bitwise XOR(`^`):** 
	- Performs a bitwise XOR operation on each pair of corresponding bits.
	- The result is 1 if both bits are opposite of each other.
4. **Bitwise Complement (`~`):**
	- Performs a bitwise complement operation on each bit.
	- Inverts the bits. (0 -> 1, and 1 -> 0)
5. **Left Shift(`<<`):**
	- Shifts the bits of the left operand to the left by the number of positions specified by the right operand.
	- Fills the rightmost bits with 0.
	- **For example,** `5 << 1` will give 10. (binary `0101` << `1` = `1010`)
6. **Signed Right Shift(`>>`):**
	- Shifts the bits of the left operand to the right by the number of positions specified by the right operand.
	- Fills the leftmost bits with the signed bit (either 0 or 1).
	- **For example,** `5 >> 1` will give 2. (binary `0101` >> 1 = `0010`)
7. **Unsigned Right Shift(>>>):**
	- Shifts the bits of the left operand to the right by the number of positions specified by the right operand.
	- Fills the leftmost bits with 0s, regardless of the sign.
## Assignment Operators
1. **Simple Assignment (=)**:
    - Assigns the value of the right operand to the left operand.
    - **Example**: `int x = 5;`
2. **Addition Assignment (+=)**:
    - Adds the right operand to the left operand and assigns the result to the left operand.
    - **Example**: `int x = 5; x += 3;` is equivalent to `x = x + 3;`
3. **Subtraction Assignment (-=)**:
    - Subtracts the right operand from the left operand and assigns the result to the left operand.
    - **Example**: `int x = 5; x -= 3;` is equivalent to `x = x - 3;`
4. **Multiplication Assignment (*=)**:
    - Multiplies the left operand by the right operand and assigns the result to the left operand.
    - **Example**: `int x = 5; x *= 3;` is equivalent to `x = x * 3;`
5. **Division Assignment (/=)**:
    - Divides the left operand by the right operand and assigns the result to the left operand.
    - **Example**: `int x = 10; x /= 3;` is equivalent to `x = x / 3;`
6. **Modulus Assignment (%=)**:
    - Assigns the remainder of dividing the left operand by the right operand to the left operand.
    - **Example**: `int x = 10; x %= 3;` is equivalent to `x = x % 3;`
7. **Bitwise AND Assignment (&=)**:
    - Performs a bitwise AND operation on the left and right operands and assigns the result to the left operand.
    - **Example**: `int x = 5; x &= 3;` is equivalent to `x = x & 3;`
8. **Bitwise OR Assignment (|=)**:
    - Performs a bitwise OR operation on the left and right operands and assigns the result to the left operand.
    - **Example**: `int x = 5; x |= 3;` is equivalent to `x = x | 3;`
9. **Bitwise XOR Assignment (^=)**:
    - Performs a bitwise XOR operation on the left and right operands and assigns the result to the left operand.
    - **Example**: `int x = 5; x ^= 3;` is equivalent to `x = x ^ 3;`
10. **Left Shift Assignment (<<=)**:
    - Shifts the bits of the left operand to the left by the number of positions specified by the right operand and assigns the result to the left operand.
    - **Example**: `int x = 5; x <<= 2;` is equivalent to `x = x << 2;`
11. **Signed Right Shift Assignment (>>=)**:
    - Shifts the bits of the left operand to the right by the number of positions specified by the right operand and assigns the result to the left operand.
    - **Example**: `int x = 5; x >>= 2;` is equivalent to `x = x >> 2;`
12. **Unsigned Right Shift Assignment (>>>=)**:
    - Shifts the bits of the left operand to the right by the number of positions specified by the right operand and assigns the result to the left operand, filling the leftmost bits with zeros.
    - **Example**: `int x = 5; x >>>= 2;` is equivalent to `x = x >>> 2;`
## Operator Precedence
It determines the order in which the operators in an expressions are evaluated.
- If an expression has two operators with similar precedence, the expression is evaluated according to its associativity (either left to right or right to left).
**Operator precedence table:**

| **Operators**                                   | **Precedence**                                                            | **Associativity** |
| ----------------------------------------------- | ------------------------------------------------------------------------- | ----------------- |
| postfix increment and decrement                 | `++`, `--`                                                                | left to right     |
| prefix increment and decrement, unary operators | `++`, `--`, `+`, `-`, `~`, `!`                                            | right to left     |
| multipicative                                   | `*`, `/`, `%`                                                             | left to right     |
| additive                                        | `+`, `-`                                                                  | left to right     |
| shift                                           | `<<`, `>>`, `>>>`                                                         | left to right     |
| relational                                      | `<`, `>`, `<=`, `>=`, `instanceof`                                        | left to right     |
| equality                                        | `==`, `!=`                                                                | left to right     |
| bitwise AND                                     | `&`                                                                       | left to right     |
| bitwise exclusive OR                            | `^`                                                                       | left to right     |
| bitwise inclusive OR                            | \|                                                                        | left to right     |
| logical AND                                     | `&&`                                                                      | left to right     |
| logical OR                                      | \|\|                                                                      | left to right     |
| ternary                                         | `?:`                                                                      | right to left     |
| assignment                                      | `=`, `!=` `+=`, `-=`, `/=`, `%=`, `&=`, `^=`, `\|=`, `<<=`, `>>=`, `>>>=` | right to left     |
# Switch Statement in JAVA
**Syntax:**
```JAVA
switch(variable) {
	case 1: {
		//code
		break;
	}
	case 2: {
		//code
		break;
	}
	case 3: {
		//code
		break;
	}
	default: {
		//code
	}
}
```
# Loops in JAVA
## While Loop
- Iterates over the code for as long as the condition remains true.
**Syntax:**
```JAVA
while(condition) {
	//code
}
```
## For Loop
**Syntax:**
```JAVA
for(initialization; condition; updation) {
	//code
}
```
## Do-While Loop
- Used when we need the statements inside of the loop to be executed at least once regardless of whether the condition is true or not
**Syntax:**
```JAVA
do {
	//code
} while(condition);
```
# Functions
- They encapsulate a specific set of instructions that are used to perform a specific task.
- They enable code reusability, modularity, and improved organization.
- IT consists of a name, a set of parameters(optional) and a body that contains the code to be executed.
- When the function is called, the control of the program jumps to the corresponding function and executes the instructions, potentially returning a value to the caller.

**Function Structure:**
- **Function declaration:** It informs the compiler about the function's name, return type and parameters. It acts as a prototype for the functions, and also called a function signature.
- **Function Definition:** It includes the actual code which will be executed when the function will be called. It specifies what the function does, and may specify a return statement which returns a value back to the caller.
- **Function Call:** It is the process of invoking a function to execute its code. The function can be called from anywhere in the program. This is because java supports forward references, where functions can be called before their declaration.

**Syntax:**
```JAVA
returnType name(<parameterList>) {
	//code
	returnStatement;
}
```
>[!Note]
>In Java no statement can reside outside of a class. Hence, if we want to define a function which is directly called by the main and resides in the same class containing the `main()` method, we need to specify the `public static` access modifier at the time of function declaration.
>**For example;**
>```JAVA
>public class Main {
>	public static name() {
>		//code
>	}
>	public static void main(String args []) {
>		//code
>	}
>}
## Parameters Vs Arguments
In JAVA, parameters and arguments are used interchangeably but they have distinct meaning.

**Parameters:** They are the variables declared in the method signature. They are used to receive values when a method is called. They are a part of the method definition and are used to define a method's signature. They are also known as formal parameters.

**Arguments:** They are the actual values that are passed to the method when it is called. They are the values that are assigned to the method's parameters. They are also known as the actual parameters.

- Parameters are variables declared int he method signature.
- They are the actual values passed to the method when it is called.
## Method Calls in Memory
**Call Stack:**
- It is a data structure that keeps track of the method calls in a program. 
- It is used to manage method invocations, local variables, and return addresses.

**Stack Frame:**
- It is also known as an activation record and is a critical component of the call stack.
- It represents the state of a single method call.
- It is a block of memory allocated on the call stack for each method invocation.
- It contains information such as local variables, method parameters, return address, and saved CPU registers.

**Frame Pointer:**
- The frame pointer is used to keep track of the base address of the current stack frame. 
- It allows the program to access local variables and parameters relative to this base address.
- It is a register used by high-level compilers to track the current stack frame.

1. **Method Invocation:** When a method is called, a new stack frame is pushed onto the call stack. This frame contains information like the method's local variables, the method's parameters, and the return address(where the program should continue after the method returns).
2. **Execution:** The CPU executes the method code, using the information stored in the stack frame.
3. **Method Return:** When the method finishes execution, it's stack frame is popped off the call stack. The program then resume execution from the return address stored in the stack frame.

> [!Note]
> **Stack Overflow:** If there are too many nested method calls(for example, due to infinite recursion), the stack can overflow. This is known as the `stack overflow error`. It is a runtime error indicating that the call stack has exceeded its allocated size.
## Method Execution in JAVA
In JAVA, the compiler doesn't execute the code from top to bottom. Instead, it follows a two-pass compilation process.

**Syntax analysis:** The compiler checks the syntax of the code, including the method declarations, variable declarations, and statements. This pass ensures that the code is syntactically correct.

**Semantic analysis:** In the second pass, the compiler checks the semantics of the code. It includes type checking, method invocation, and variable scoping. This pass ensures that the code is semantically correct.

Consider the following example:
```JAVA
public class CallByValueExample {
    public static void main(String[] args) {
        int num = 10;
        modifyValue(num);
        System.out.println(num); // Output will be 10
    }
    public static void modifyValue(int value) {
        value = 20; // This change is local to the method
    }
}
```
1. During syntax analysis, the compiler encounters the `modifyValue(num)` method call in the `main` method. At this point, it doesn't know the implementation details of the `modifyValue` method, but it recognizes that it's a valid method call.
2. The compiler continues to parse the rest of the code, including the `modifyValue` method declaration.
3. During semantic analysis, the compiler checks the method call in the `main` method and resolves it to the `modifyValue` method declaration. Since the method signature matches (i.e., `modifyValue` takes an `int` parameter), the compiler is satisfied that the method call is valid.

The compiler doesn't execute the code in the order it's written. Instead, it analyzes the entire codebase before generating the bytecode. This allows java to support **forward references,** where a method can be called before its declaration.
## Call by Value and Call by Reference
- When an argument is passed to a method, the method receives a copy of the argument's value, not the original value itself. 
- It applies both to the primitive data types and references to objects. But the behavior differs based on the type.
### Passing Primitive Data Types
- When primitive data types are passed to the methods, java copies the value of the primitive data types to the method's parameters.
- Changes made to the parameters inside the method, hence, do not affect the original value.

**For example;**
```JAVA
public class CallByValueExample {
    public static void main(String[] args) {
        int num = 10;
        modifyValue(num);
        System.out.println(num); // Output will be 10
    }
    public static void modifyValue(int value) {
        value = 20; // This change is local to the method
    }
}
```
### Passing Object References
- When an object is passed to the method, java passes the reference of the object to the method by value. 
- This means, the method receives a copy of the reference, not a copy of the actual object.
- This ensures that the reference itself is copied but the object it points to is not. 
- It allows the method to modify the object's state but the not the reference itself.

**For example,** in case of arrays(which is nothing but an Object), the array reference is passed by value. When you pass an array to a method, the reference to that array is copied. 
- Any changes in the content of the array through that reference will affect the original array.
- But changing the reference to point to another array will not change the existing reference in original method.

 **For example:**
```JAVA
public class CallByReferenceExample {
    public static void main(String[] args) {
        MyObject obj = new MyObject();
        obj.value = 10;
        modifyObject(obj);
        System.out.println(obj.value); // Output will be 20
    }
    public static void modifyObject(MyObject object) {
        object.value = 20; // This modifies the state of the original object
    }
}
class MyObject {
    int value;
}
```
## User-defined and Built-In Methods
**User defined methods:** These are the methods that are explicitly defined by the developer to perform a specific task.
**For example;**
```JAVA
public class MathOperations {
    // User-defined method to calculate the square of a number
    public static int square(int number) {
        return number * number;
    }
    public static void main(String[] args) {
        int result = square(5); // Calling the user-defined method
        System.out.println("Square of 5 is: " + result); // Output: Square of 5 is: 25
    }
}
```
Here `square(int)` is a user-defined method.

**Built-in methods:** These are the methods provided by the Java Standard Library. 
- They are a part of the JAVA API.
- These methods are pre-defined and come with the classes and libraries provided by JAVA.
- They can be used without any explicit definition.
- The are part of standard java libraries such as `java.lang`, `java.util`, and `java.io`.
- They are well documented and their usage can be found on the JAVA API documentation.

**For example;**
```JAVA
public class BuiltInMethodsExample {
    public static void main(String[] args) {
        // Using a built-in method from the String class
        String text = "hello world";
        String upperText = text.toUpperCase(); // Built-in method to convert string to uppercase
        System.out.println(upperText); // Output: HELLO WORLD
        // Using a built-in method from the Math class
        double result = Math.sqrt(25); // Built-in method to calculate the square root
        System.out.println("Square root of 25 is: " + result); // Output: Square root of 25 is: 5.0
    }
}
```
- `toUpperCase()` is a built-in method from the `String` class that converts all characters in the string to uppercase.
- `Math.sqrt()` is a built-in method from the `Math` class that calculates the square root of a given number.
# Function Overloading
- Multiple functions with the same name but different parameters.
- It allows multiple functions to have same name but different implementations.
- The specific function to be called is determined by the number, types and order of the arguments passed to the function at compile-time.

**How function overloading works:**
- **Number of parameters:** Functions can have same name, but different number of parameters.
- **Types of parameters:** Functions can also be overloaded with the same name and same number of parameters if they have different types of parameters.
- **Order of parameters:** If the functions have same name, same number of parameters and same types of parameters, they can still be overloaded if the order of the parameter is different.

**For example;**
```JAVA
public static void demoFun(int a, float b) {}
public static void demoFun(float b, int a) {}

// These methods will be overloaded as the order of parameters is different.
```
**Restrictions on function overloading:**
- Overloaded functions must have different parameter list.
- Overloading based on return type is not allowed. 
**For example;**
```JAVA
public static int demoFun(int a, float b) {}
public static float demoFun(int a, float b) {}

// The above code is not valid and functions will not be overloaded.
```
- `static` member functions can not be overloaded based on the `const` qualifier.
- `Typedef` names are not considered new types for overloading.
# Math Class in JAVA
It provides several methods to perform mathematical calculations in JAVA program.

| **Method**        | **Description**                                                                                                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Math.abs()`      | Returns the absolute value of the given value.                                                                                                                                       |
| `Math.max()`      | Returns the largest of two values.                                                                                                                                                   |
| `Math.min()`      | Returns the smallest of two values.                                                                                                                                                  |
| `Math.sqrt()`     | Returns the square root of the number.                                                                                                                                               |
| `Math.cbrt()`     | Returns the cube root of the number.                                                                                                                                                 |
| `Math.pow()`      | Returns the value of the first argument raised to the power of the second argument.                                                                                                  |
| `Math.round()`    | Round the decimal numbers to the nearest value.                                                                                                                                      |
| `Math.floor()`    | Returns a float value which is less than or equal to the argument and equal to the mathematical integer of a double value. **For example,** `Math.floor(10.645)` will return `10.0`. |
| `Math.floorDiv()` | Returns the floor value of the quotient of the first argument divided by the second argument.                                                                                        |
| `Math.log()`      | Returns the natural logarithm of a double value.                                                                                                                                     |
| `Math.log10()`    | Returns the base 10 logarithm of a double value.                                                                                                                                     |
