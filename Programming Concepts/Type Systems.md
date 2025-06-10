# Syntax and Semantics
**Syntax:** Syntax refers to the set of rules defined by the language for an expression to be considered a correctly structured statement.
For example, in C++, the syntax of an `if` statement is as follows:
```C++
if(condition) {
	statement body;
}
```
For an expression in C++ to be considered a valid `if` statement it must follow the above structure where;
* The expression must start with `if`.
* There should be a condition specified within the parenthesis.
* The statement body should be within the curly braces.

**Semantics:** Semantics in programming is the meaning behind these constructs.
For example:
The semantics attached to the above `if` statement will be:
* The condition will be executed.
* If the condition returns true, the body of the statement will be executed.
* If the condition returns false, the body of the statement will not be executed.
* The execution will continue.

# Type
In programming, it is also known as datatype. 
* A type can attach semantics to a data.
* It is a classification of data.
* It defines how a data should be interpreted and used by the compiler or the interpreter.
* It specifies the type of value a variable can hold and the operations that can be performed on them without causing any [[errors]].

Common datatypes include:
1. **Integer**: Whole numbers such as -5, 0, 3, 5, etc.
2. **Floating Point (Real)**: Decimal numbers such as -2.5, 3.8, 0.0, etc.
3. **String**: A sequence of characters such as "Hello world!".
4. **Boolean**: Logical true or false values, such as 'true' or 'false'.
5. **Nothing**: No data, represented by null.

## Strongly typed
A strongly typed programming language in which each datatype is predefined as part of the programming language, and all constants and variables defined for a given program must be described with one of the datatypes.
## Loosely typed
A programming language is loosely typed, or weakly typed, when it does not require the explicit specification of different types of objects and variables.
# Type System
* A type system in a programming language is a set of rules that manages and assigns properties called types to various structures of the program, such as variables, expressions, functions and modules.
* It aims to provide language safety by preventing all un-trapped [[Errors]] during program runs.

In conclusion, type systems in programming languages are formal frameworks that assign types (datatypes) to expressions and variables. The main purpose of the type system is to prevent execution errors by ensuring that operations are performed on compatible datatypes.

**Key aspects of type system include:**
* **Types:** A type is defined as a set of values and operations that can be performed on those values. Common types include integers, floating-point numbers, booleans, characters, and strings.
* **Type checking:** It refers to the process of verifying that the types of expressions and the operations are compatible according to the type rules of the language. It can be done statically (at compile time) or dynamically (at runtime).
* **Type rules:** They are formal rules that define how types are assigned to expressions and how types interact in operations. **For example,** the rule for function application states that the argument type must match the parameter type.
* **Type soundness:** A property of a type system where well-typed programs (those that pass the type-checking) can't go wrong at runtime. This ensures there won't be any undefined behavior by the program.
* **Type inference:** It refers to the ability to automatically detect the type of an expression in a programming language. It is usually done at compile time. This helps in ensuring that the types of variables and functions are compatible, which can prevent runtime errors.

**Benefits of type systems:**
* **Early error detection:** Type-checking can catch errors at compile-time before the program is executed.
* **Documentation:** The annotation serve as a form of documentation about the intended use of the variables and functions.
* **Optimization:** Knowledge of types ensures that compiler will generate a more efficient code.
## Types of Type System
### Dynamic Typing
In Dynamic type system, type checking is performed at runtime. This means that the type of a variable can change during the execution of the program, and the interpreter or the runtime environment checks the type of variables at runtime to ensure the variables are used correctly.
**Key characteristics of Dynamic Typing:**
* **Type Checking at runtime:** In dynamic typing, type checking is performed at runtime, rather than at compile time. This means that the type of the variable is determined at the time of execution of the program rather than at compile time.
* **Flexibility:** Dynamic typing allows variables to change their data type during runtime, making it more adaptable and flexible in handling different types of data.
* **Ease of use:** Dynamic typing allows for a more easier coding process by eliminating the need to explicitly declare the type of variable, making it more intuitive and concise.
* **Runtime error detection:** Dynamic typing detects type-related errors at runtime, which can lead to issues, but also provides flexibility in handling datatypes on the fly.

Dynamically typed languages include Python, JavaScript, Ruby, etc.
### Static Typing
Static typing is opposite of dynamic typing. In static typing, type checking is done at compile time, rather than at runtime. It means that the type of the variable is known at compile time. The compiler checks for the type-related errors and ensures that the types are used correctly at compile time.
With static typing, variables are not generally allowed to change types. We can typecast, which is a method to convert the type of a variable from one to another datatype, a variable and assign it to another but we can not explicitly change the types.
**Key characteristics of static typing:**
* **Type Declaration:** In static typing, the type of a variable must be declared explicitly by the programmer. This ensures that the type of the variable is known at compile time.
* **Type checking at compile time:** The compiler checks for type-related errors at compile time. This ensures that any type related errors are caught before the program is executed.
* **Type safety:** Statically typed languages provide a higher type safety by catching type related errors early and minimizing the risk of runtime errors and makes debugging easier.
* **Performance:** Statically typed languages typically have better performance due compile-time optimizations, which can lead to faster execution times.
* **Coding verbosity:** Statically typed languages require more explicit type annotation which can make code slightly more verbose but provides better type safety.

Examples of statically typed languages include C, C++, Java, etc.

### Comparison between Static and Dynamic Typing
| **Aspect**             | **Static Typing**                                   | **Dynamic Typing**                                        |
| ---------------------- | --------------------------------------------------- | --------------------------------------------------------- |
| **Determination time** | Determined at compile time.                         | Determined at runtime.                                    |
| **Error Detection**    | Type-related errors are caught at compile time.     | Type-related errors are caught at runtime.                |
| **Performance**        | Typically faster due to compile-time optimizations. | Possible overhead from runtime type checks.               |
| **Coding Verbosity**   | Requires explicit type annotations.                 | Concise, variables don't need explicit type declarations. |
| **Flexibility**        | Variable are bound to one type.                     | Variable types can change during execution.               |
| **Type Safety**        | High type safety through early error detection.     | Some type safety traded off for felxibility.              |
### Duck Typing
* It is a programming concept which emphasizes the functionality of the object rather than its type.
* It is a way of programming where the type or a class of an object is less important than the method it defines.
* In simple words, if an object supports all the methods and attributes expected of it, then it is considered to be of that type, regardless of its actual type.

**If it walks like a duck and quacks like a duck, then it must be duck.**
The idea behind duck typing is that you don't need to know the exact type of an object to use it; you just need to know what methods it supports.

**Key Characteristics:**
* **Dynamic typing:** Duck typing is a form of dynamic typing meaning the type of an object is determined at runtime rather than compile time.
* **Method based typing:** The type of an object is determined by the methods it supports, rather than its actual type.
* **No type checking:** In duck typing, there is no explicit type checking. Instead, you look for the presence of a given method or attribute during runtime.
* **Flexibility:** Duck typing allows for a greater flexibility in programming, as it does not require explicit type declarations or strict adherence to a specific type hierarchy.

Duck typing is supported in languages that support dynamic typing. **For example,** Python, Perl, Ruby, PFP, JavaScript, etc.
# Type Safety
In source code, type safety refers to the control of a language which ensures that any variable access only its authorized memory locations in a well-defined an permissible way.
* It refers to the extent to which programming languages discourages or prevent type errors.
* Type errors occur when a program attempts to perform operations on values that are not of the appropriate datatype.
* It ensures that the code doesn't perform any invalid operation on underlying object.
* It can be static (compile-time) or dynamic (runtime) and can be achieved by static-type enforcement or dynamic-type enforcement.

**Static-type enforcement:** It involves checking for type errors at compile time. This ensures that the type of a variable is known at compile time which prevents the type errors from occurring at runtime.

**Dynamic-type enforcement:** It involves determining the types of variables at runtime and consulting them as needed to detect imminent errors.

**Examples of type safety in different languages:**
1. **C#:** It is strongly-typed type safe language.It prevents operations on values that are not of the appropriate data type. For example, attempting to perform a `IsNullOrEmpty()` check on an integer value in C# will result in a compile-time error because it is only allowed on string types.
2. **JavaScript:** JavaScript is dynamically typed but type-safe. It provides a well-defined way to convert a string to an integer, but only gives an error at runtime when parsing the wrong string.