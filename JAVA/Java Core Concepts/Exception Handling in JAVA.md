In the execution of java programs, whenever an error occurs JAVA will stop and generate an error message. It will throw an exception.
- Exception handling in java refers to the process of managing errors and other exceptional events that occur during the execution of the program, such as invalid user inputs, hardware failures, or network issues.
- It ensures that the application can maintain its normal flow.
## Exceptions
- It is an event that disrupts the normal execution flow of the program.
- When an exception occurs, java creates an exception object that contains information about the error, including its type and the stack trace, which shows the method call hierarchy leading to the error.
- For example, `ArithmeticException`, `NullPointerException`, and `IOException`.
## Checked Exceptions
- They are exceptions that are checked at the compile time.
- The java compiler requires that these exceptions are either be caught by a `try-catch` block or declared in the method signature using the `throws` keyword.

**Characteristics of checked exceptions:**
- *Compile-time checking:* The compiler verifies that checked exceptions are handled during compile time itself.
- *Subclasses of Exception:* All checked exceptions are subclasses of `Exception` class but not subclasses of `RutimeException` class.
- *Common Causes:* They typically arise form external factors such as file I/O operations, network issues, or database connectivity problems.

**Examples of checked exceptions:** `IOException`, `SQLException`, `FileNotFoundException`
## Unchecked Exceptions
- These exceptions are not checked / verified at compile time. They occur at runtime.
- The java compiler does not require them to be explicitly handled in a try-catch block.

**Characteristics of Unchecked Exceptions:**
- *Runtime Checking:* These exceptions are checked during program execution, which means that they can occur due to programming errors or logical flaws.
- *Subclasses of `RuntimeException`:* All unchecked exceptions are subclasses of the `RuntimeException` class.
- *Common Causes:* They often occur from programming mistakes such as accessing an array out of bounds or dereferencing a null pointer.

**Examples of Unchecked Exceptions:** `NullPointerException`, `ArrayIndexOutOfBoundsException`, `ArithmeticException`

## Key Differences Between Checked And Unchecked Exception
| **Feature**              | **Checked Exceptions**                                                      | **Unchecked Exceptions**            |
| ------------------------ | --------------------------------------------------------------------------- | ----------------------------------- |
| **Occurrence**           | Compile time                                                                | Runtime                             |
| **Compiler Check**       | Must be handled by the programmer                                           | Not required to be handled          |
| **Hierarchy**            | Subclass of `Exception`                                                     | Subclass of `RuntimeException`      |
| **Handling Requirement** | Must use `try-catch` block or declare with `throws` in the method signature | No mandatory handling required      |
| **Typical Causes**       | External Factors such as I/O                                                | Programming errors or logical flaws |
## Keywords For Exception Handling
- `try`: This block contains code that may generate an exception. If an exception is thrown, it is caught and handled by a respective `catch` block.
- `catch`: This block contains code to handle the exception thrown by the try block. You can have multiple `catch` blocks to handle different types of exceptions.
- `finally`: This block executes after the execution of the `try-catch` block, regardless of whether an exception was thrown or not. It is typically used for cleanup operations, such as closing the file streams or database connections.
- `throw`: This keyword is used to explicitly throw an exception from a method or a block of code.
- `throws`: This keyword is used in method signatures to indicate that a method may throw one or more exceptions, allowing the caller to handle them appropriately.
# Try - Catch Block in JAVA
- The `try` statement allows you to test the block of code for any potential errors while it is being executed.
- The `catch` statement allows you to define statements that are to be executed if any error occurs in the try block.

**Syntax:**
```java
try {
	// code to be tested
}
catch {
	// code to handle the error
}
```
**For example:**
```java
try {
      int[] myNumbers = {1, 2, 3};
      System.out.println(myNumbers[10]);
    } catch (Exception e) {
      System.out.println("Something went wrong.");
    }
```
The output of the above code will be:
```shell
Something went wrong.
```
## Handling Multiple Exceptions
In java, we can have multiple `catch` blocks following a `try` block to handle different types of exception thrown by the `try` block.
**For example:**
```java
try {
    // Code that may throw multiple exceptions
} catch (ArithmeticException e) {
    // Handle arithmetic errors
} catch (NullPointerException e) {
    // Handle null pointer errors
} catch (Exception e) {
    // Handle any other exceptions - General
}
```
# Finally
The `finally` block lets you execute code after the try-catch block has been executed, regardless of whether an exception was thrown or not.
**For example:**
```java
int[] nums = {1, 2, 3, 4};
try {
	System.out.println(nums[10]);
} catch(Exception e) {
	System.out.println("An excception was thrown");
} finally {
	System.out.println("Successfully execcuted the try-catch block");
}
```
The output of the above code will be:
```shell
An excception was thrown
Successfully execcuted the try-catch block
```
# Throw
- It allows you to create a single custom error.
- It is used to explicitly throw an exception from a method or a block of code.
- It can throw a checked exceptions(which must be declared) or an unchecked exception(which does not require declaration).
- The syntax for throwing a custom exception is as follows:
`throw new ExceptionType("Error message")`
Here, `ExceptionType` is the type of exception being thrown. You can also provide a custom message that describes the error.
- When an exception is thrown using the `throw` keyword, the normal flow of the execution of the program stops and it is transferred to the nearest `try-catch` block that can handle that type of exception.
- If no such block exists, the program will terminate.

**For example:**
```java
class AgeValidator {
    public void validate(int age) {
        if (age < 18) {
            throw new IllegalArgumentException("Age must be at least 18.");
        }
        System.out.println("Valid age: " + age);
    }
    
    public static void main(String[] args) {
        AgeValidator validator = new AgeValidator();
        try {
            validator.validate(15); // This will throw an exception
        } catch (IllegalArgumentException e) {
            System.out.println("Caught exception: " + e.getMessage());
        }
    }
}
```
# Throws
- It is used to declare that a method may throw one or more exceptions during its execution.
- It indicates that a method can throw specific checked exceptions.
- It informs the caller of the method about potential issues, enabling them to implement appropriate error handling.
- It is primarily used for checked exceptions, which are exceptions that must be either caught or declared in the method signature.
- Unchecked exceptions like `RuntimeException` do not require this declaration.

The syntax for using the `throws` keyword is as follows:
```java
returnType methodName(parameters) throws ExceptionType1, ExceptionType2 {
    // Method implementation
}
```
Here, `ExceptionType1` and `ExceptionType2` are the types of exceptions that the method might throw.
**For example:**
```java
class Example {
    public void divide(int numerator, int denominator) throws ArithmeticException {
        if (denominator == 0) {
            throw new ArithmeticException("Cannot divide by zero");
        }
        System.out.println("Result: " + (numerator / denominator));
    }

    public static void main(String[] args) {
        Example example = new Example();
        try {
            example.divide(10, 0); // This will throw an exception
        } catch (ArithmeticException e) {
            System.out.println("Caught exception: " + e.getMessage());
        }
    }
}
```
**Propagation of Exceptions:**
- When a method declares exceptions using the throws keyword, it allows those exceptions to propagate up the call stack. 
- This means that if a calling method does not handle the exception, it can declare it as well, passing responsibility further up until it is caught or until it reaches the top level of the application.
# Error and Exception Types in JAVA
| **Error/Exceptions**              | **Description**                                                                                              |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `ArithmeticError`                 | Occurs when a numeric calculation goes wrong                                                                 |
| `ArrayIndexOutOfBoundsException`  | Occurs when accessing an array index that does not exist in the array                                        |
| `ClassFormatError`                | Occurs when a class file can not be accessed                                                                 |
| `ClassNotFoundException`          | Occurs when trying to access a class that does not exist                                                     |
| `ConcurrentModificationException` | Occurs when a collection is modified while it is being iterated over, and such modification is not permitted |
| `FileNotFoundException`           | Occurs when a file can not be accessed                                                                       |
| `IncompatibleClassChangeError`    | Occurs when there is a change in the base class after a child class has already been initialized             |
| `InputMismatchException`          | Occurs when entering wrong input, for example entering text in a numerical input                             |
| `InterrruptedException`           | Occurs when a thread is interrupted while waiting/sleeping                                                   |
| `InvalidClassException`           | Occurs when the Serialization runtime observes a problem with the class                                      |
| `IOException`                     | Occurs when an input or output operation fails                                                               |
| `NegativeArraySizeException`      | Occurs when trying to create an array of negative size                                                       |
| `NoClassDefFoundError`            | Occurs when the class is not found at runtime                                                                |
| `NoSuchFieldException`            | Occurs when trying to access a class field or variable that does not exist                                   |
| `NoSuchMethodException`           | Occurs when trying to access a class method that does not exist                                              |
| `NullPointerEception`             | Occurs when trying to access an object reference that is `null`                                              |
| `NumberFormatException`           | Occurs when it is not possible to convert specified string to a numeric type                                 |
| `RuntimeException`                | Occurs when an exception occurs at runtime                                                                   |
| `StringIndexOutOfBoundsException` | Occurs when trying to access a character in the string that does not exist                                   |
| `TypeNotPresentException`         | Occurs when a type can not be found                                                                          |
| `IllegalArgumentException`        | Occurs when an illegal argument is passed to a method                                                        |
| `IllegalStateException`           | Occurs when a method is called at an illegal time                                                            |
# Creating Our Own Custom Exceptions
- To perform custom exception handling in java, you create your own exception class.
- We can create our own custom checked and unchecked exceptions.
## Custom Checked Exception
- Checked exceptions are exceptions that needs to be handled explicitly, as they are checked at compile-time.

**Example scenario:**
```java
try (Scanner file = new Scanner(new File(fileName))) {
    if (file.hasNextLine()) return file.nextLine();
} catch(FileNotFoundException e) {
    // Logging, etc 
}
```
The above code is a classic example of handling checked exceptions. The code throws a `FileNotFoundException` but the cause of exception is not clear - whether the file doesn't exist of the file name is incorrect/invalid.

**To create a custom exception, we have to extend the `java.lang.Exception` class.**
For example, let's create an `IncorrectFileNameException`:
```java
public class IncorrectFileNameException extends Exception {
	public IncorrectFileNameException(String errorMessage) {
		super(errorMessage);
	}
}
```
**Example usage:**
```java
try (Scanner file = new Scanner(new File(fileName))) {
    if (file.hasNextLine())
        return file.nextLine();
} catch (FileNotFoundException e) {
    if (!isCorrectFileName(fileName)) {
        throw new IncorrectFileNameException("Incorrect filename : " + fileName );
    }
    //...
}
```
### Exception Chaining
While creating the above custom exception, we are loosing the root cause of the exception. To preserve the root cause, we can pass `java.lang.Throwable` parameter to the constructor.
```java
public IncorrectFileNameException(String errorMessage, Throwable err) {
    super(errorMessage, err);
}
```
Here, `Throwable` servers as the cause of the custom exception, allowing you to associate your custom exception with an underlying exception that triggered it.

**Purpose And Benefits:**
- *Preserves original error information:* When your custom exception wraps another exception (such as an `IOException` or `FileNotFoundException`), the underlying cause is passed as `err`. This maintains the full stack trace and context for debugging.
- *Improves error diagnosis:* By chaining the cause, anyone handling your custom exception can retrieve the root cause via methods like `getCause()`, making it easier to pinpoint what actually went wrong in the deeper layers of your application.

**Example usage of exception chaining:**
```java
try (Scanner file = new Scanner(new File(fileName))) {
    if (file.hasNextLine()) {
        return file.nextLine();
    }
} catch (FileNotFoundException err) {
    if (!isCorrectFileName(fileName)) {
        throw new IncorrectFileNameException(
          "Incorrect filename : " + fileName , err);
    }
    // ...
}
```
## Custom Unchecked Exception
Let's say in the above example, we need a custom exception if the file name doesn't contain any extension.
In this case, we'll need an unchecked exception as it can only be detected at runtime.

**To create a custom unchecked exception, we need to extend the `java.lang.RuntimeException` class.**

**For example;**
```java
public class IncorrectFileExtensionException 
  extends RuntimeException {
    public IncorrectFileExtensionException(String errorMessage, Throwable err) {
        super(errorMessage, err);
    }
}
```
To use the custom unchecked exception:
```java
try (Scanner file = new Scanner(new File(fileName))) {
    if (file.hasNextLine()) {
        return file.nextLine();
    } else {
        throw new IllegalArgumentException("Non readable file");
    }
} catch (FileNotFoundException err) {
    if (!isCorrectFileName(fileName)) {
        throw new IncorrectFileNameException(
          "Incorrect filename : " + fileName , err);
    }
    
    //...
} catch(IllegalArgumentException err) {
    if(!containsExtension(fileName)) {
        throw new IncorrectFileExtensionException(
          "Filename does not contain extension : " + fileName, err);
    }
    
    //...
}
```
