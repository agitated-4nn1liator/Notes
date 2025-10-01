# Hoisting
- It refers to a behavior where declarations of variables and functions are conceptually moved to the top of their containing scope during the compilation phase, before the code is executed.
- This allows you to use a variable or call a function before it is formally declared within the code.
## 1. Variable Hoisting
- Variables declared with `var` keyword are hoisted to the top of their function or global scope.
- Only the variable is hoisted and not the declaration.
- This means that the variable exists before declaration and can be used but it is assigned the value `undefined` until its actual declaration line is reached and is assigned the value specified.

**For example;**
```js
console.log(myVar);
var myVar = 10;
console.log(myVar);
```
The output of the above code will be:
```shell
undefined
10
```
## 2. Function Hoisting
- Functions declared with the `function` keyword are fully hoisted.
- This means both their declaration and their body are moved to the top of their scope.
- This allows you to call a function before its declaration in the code.

**For example;**
```js
sayHello();

function sayHello() {
  console.log("Hello, World!");
}
```
The output of the above code will be:
```shell
Hello, World!
```
## `let` And `const` (Temporal Dead Zone)
- Variables declared with `let` and `const` are also hoisted, but they behave differently than `var`.
- While their declarations are hoisted, they are not initialized until their actual declaration lines are reached in the code.
- Attempting to access a `let` or `const` variable before their actual declaration lines are reached in the code results in a `ReferenceError`.
- This period between the hoisted declaration and the actual initialization is known as the Temporal Dead Zone (TDZ).

**For example;**
```js
// console.log(myLet); // ReferenceError: Cannot access 'myLet' before initialization
let myLet = "I am a let variable";
console.log(myLet); // Output: I am a let variable
```
# Template Literals
Template literals, also known as template strings, are a feature in JavaScript (introduced in ES6) that provide a more convenient and readable way to work with strings, especially when dealing with variable interpolation and multi-line content.

**Backticks:** Template literals are enclosed in backticks, instead of single or double quotes.
**For example:**
```js
const greeting = `Hello, world!`;
```

**Variable and Expression Interpolation:** Variables and JavaScript expressions can be embedded directly within template literals. This eliminates the need for string concatenation with the `+` operator.
**For example:**
```js
const name = "Alice";
const age = 30;
const message = `My name is ${name} and I am ${age} years old.`;
console.log(message); // Output: My name is Alice and I am 30 years old.

const num1 = 5;
const num2 = 10;
const sumMessage = `The sum of ${num1} and ${num2} is ${num1 + num2}.`;
console.log(sumMessage); // Output: The sum of 5 and 10 is 15.
```

**Multi-line Strings:** Template literals allow for easily creating multi-line strings without needing escape characters like `\n`. The line breaks within the backticks are preserved.
**For example:**
```js
const multiLineText = `This is the first line.
This is the second line.
And this is the third line.`;
console.log(multiLineText);
```

**Tagged Templates:** Template literals can also be used with "tags," which are functions that process the template literal. This allows for more advanced string manipulation, such as creating custom parsers or domain-specific languages.
**For example:**
```js
    function highlight(strings, ...values) {
        let str = '';
        strings.forEach((string, i) => {
            str += string;
            if (values[i]) {
                str += `<strong>${values[i]}</strong>`;
            }
        });
        return str;
    }

    const user = "Bob";
    const role = "developer";
    const welcome = highlight`Welcome, ${user}! You are a ${role}.`;
    console.log(welcome); 
    // Output: Welcome, <strong>Bob</strong>! You are a <strong>developer</strong>.
```
# `typeof` Operator
The `typeof` operator is a unary operator used to determine the data type of its operand.
It returns a string indicating the type of the value or variable it evaluates.
**For example:**
```js
console.log(typeof true);
// or
typeof(operand);
// Output will be boolean
```
# Strict Mode
- Strict mode in JavaScript is a way to enforce stricter parsing and error handling in code, making scripts more secure, maintainable, and less error-prone. 
- It is enabled by placing `"use strict";` at the beginning of a script or a function.
- The `"use strict"` directive was new in ECMAScript version 5.
- It is not a statement. It is a literal expression, ignored by earlier versions of JavaScript.

**How to enable strict mode:**
- **Globally**: Add `"use strict";` at the top of a JavaScript file.
- **Locally (within a function)**: Add `"use strict";` as the first statement inside a function.

With strict mode enabled, we can not use undeclared variables.
**For example:**
```js
"use strict";  
x = 3.14;       // This will cause an error because x is not declared
```

```js
"use strict";  
myFunction();  
  
function myFunction() {  
  y = 3.14;   // This will also cause an error because y is not declared  
}
```

Declared inside a function, it has local scope (only the code inside the function is in strict mode):
**For example:**
```js
x = 3.14;       // This will not cause an error.  
myFunction();  
  
function myFunction() {  
  "use strict";  
  y = 3.14;   // This will cause an error  
}
```

In normal JavaScript, a developer will not receive any error feedback assigning values to non-writable properties.

In strict mode, any assignment to a non-writable property, a getter-only property, a non-existing property, a non-existing variable, or a non-existing object, will throw an error.

**Things that are not allowed in strict mode:**
- Using a variable, without declaring it, is not allowed.
- Using an object, without declaring it, is not allowed.
- Deleting a variable (or object) is not allowed.
- Deleting a function is not allowed.
- Duplicating a parameter name is not allowed. **For example,** `function x(p1, p1) {};`
- Octal numeric literals are not allowed. **For example:** `let x = 010;`
- Octal escape characters are not allowed. **For example:** `let x = \010;`
- Writing to a read-only property is not allowed.
- Writing to a get-only property is not allowed.
- Certain keywords are also not allowed to be used as a variable name as they are reserved for future releases.

> For more details on the strict mode, refer to the [W3 schools' article](https://www.w3schools.com/js/js_strict.asp).

