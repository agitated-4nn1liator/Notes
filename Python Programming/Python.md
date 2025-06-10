**Python Official Documentation:** https://docs.python.org/3/
docs.python.org/3/library/functions.html

Python is both a language and a program which includes the Python interpreter. It is an open-source language. The Python software foundation manages the Python language.
* **Conditionals:** Logical expressions that evaluate to either "true" or "false".
* **Exceptions:** Events that occur during the execution of the program that disrupts the normal flow of the program. 
* **Python Libraries:** A Python library is a collection of related modules. It contains bundles of code that can be used repeatedly in different programs. It makes Python Programming simpler and convenient for the programmer, as we don’t need to write the same code again and again for different programs. Python libraries play a very vital role in fields of Machine Learning, Data Science, Data Visualization, etc.
* **[[Unit Testing]]:** Unit testing is a software development process in which the smallest testable parts of the application, called units, are examined for their proper operation. Unit is the smallest piece of code that can be logically isolated in a system. It ensures that nothing is broken after any changes to the source code.
* **FILE I/O:** File I/O represents input-output operations performed on a file . It helps to store information to disks, file or folders.
> Comments in Python is written as `#comment`. Multiline comments can be written by enclosing them in triple quotes (`''' comment '''`).
# Regular Expressions
Regular expressions are used to match text patters. Also known as `regex` or `regexp`, they are used to match strings of text such as particular characters, words, or patterns of characters. Using regular expression, we can define pattern, validate data and extract data from a dataset.
> Python "re" module provides regular expression support.

In Python, regular expression search is written as:
```python
match = re.search(pat, str)
```
**Explanation:** 
	* The `re.search()` takes a regular expression pattern and a string and searches for that pattern within the given string.
	* If the search is successful, it returns a match object and none otherwise.
	* Therefore, it is generally followed by an if statement to evaluate the search result.
# Functions and Variables in Python
**Differences between Arguments and Parameters:**

| Argument | Parameter |
| ---- | ---- |
| Values that are passed to a function while calling it are known as arguments. | Values that are defined when the function is declared are known as parameters. |
| While calling the function, each argument is assigned to its respective parameter in the function definition. | Parameters are local variables which are assigned values of the arguments when the function is called. |
| They are known as Actual Parameters / Arguments. | They are known as Formal Parameters / Arguments. |

>[!info]
>**Syntax Error:** Syntax error in programming is an error in the syntax of a sequence of characters that is intended to be written in a certain way in a particular programming language.
>**Semantic Error:** A semantic error, also often termed as a logic error, is the error in the semantics or a logic of the program that causes the program to operate abnormally rather than terminating it abruptly.\

### Input Function
To take user input, `input()` function is used in Python. Since, it is a function, it takes in the values of arguments and returns the input value. The `input()` function in python has a return value that can be assigned to a variable.
**For Example:** 
```Python
name = input("Enter your name: ")

# Output:
# Enter your name:
```
**Explanation:** The above code will display the string passed to the `input()` function and assign the input string to the variable `name`. 
>[!note]
>The `iput()` function always return a value of string type.

### Print Function
**Official Documentation for Print function:** docs.python.org/3/library/functions.html#print

`print()` function in python takes multiple arguments separated by a comma. This automatically adds a space between the two arguments. 

1. **Using "+"**
This concatenates the strings passed into the print function as arguments, making it a single argument.
**For example:**
```Python
name = input("Enter your name: ")
print("Hello" + name)

# Output
# Enter your name: sahil
# Hellosahil
```
Note that the above code didn't add space between "Hello" and "sahil", because using "+" led the arguments to be interpreted as a single argument within the print function.
2. Using ","
This will automatically add a space between two arguments. The arguments passed in the print function separated by a comma will be evaluated as multiple arguments.
**For example:** 
```Pyhton
name = input("Enter your name: ")
print("Hello", name).

# Output
# Enter your name: sahil
# Hello sahil
```

The syntax for the print function in the Python official documentation is defined as:
`print(_*objects_, _sep=' '_, _end='\n'_, _file=None_, _flush=False_)`
* `*objects` means it can take any number of objects
* `sep=' '` is the separator argument. The value of `sep` determines how two arguments passed to the print function will be separated, in this case it is a single space. To override it, we have to assign the `sep` a different value.
**For example:** 
```Python
name = input("Enter your name: ")
print("Hello", name, sep="_")

# Output
# Enter your name: sahil
# Hello_sahil
```
* `end='\n'` This is the default value of the `end` parameter. This means every print function will automatically print a new line at the end of it, unless overridden. To override it, define the end parameter.
>[!Note]
>Though python documentation uses single quotes to enclose string, using double quotes usually doesn't change anything. But it's better to be consistent.

