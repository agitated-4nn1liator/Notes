- JavaScript is a high-level(no need to worry about complex memory management), object-oriented, multi-paradigm programming language.
- It is the real programming language for building web applications.
- It is dynamically-typed language, meaning we do not need to specify the data type at the time of their declaration. (See [[Type Systems]])

![[technologies-of-web.png | center]]

**JS releases:**
![[js-releases.png]]

**A simple JavaScript program:**
```js
let js = "amazing";
if (js === "amazing") alert("JavaScript is FUN!");

console.log(40 + 8 + 23 - 10);
```
# Including JavaScript In HTML File
## Inline JavaScript
- JavaScript code can be placed directly within an HTML element's attribute, typically with event handlers like `onclick`, `onmouseover`, etc. 
- This is best used for very small bits of behavior, like single-button clicks.

**For example:**
```js
<button onclick="alert('Button Clicked!')">Click Here</button>
```
## Internal JavaScript
- JavaScript code can be embedded anywhere in an HTML document using the `<script>` tag, either in the `<head>` or `<body>` sections.
- **Inside `<head>`**: Scripts here run as the HTML document loads.
- **Inside `<body>`**: Placing scripts at the end of the `<body>` ensures the document content loads first.

**For example:**
```js
<head>
  <script>
    function sayHello() {
      alert("Hello World");
    }
  </script>
</head>
<body>
  <button onclick="sayHello()">Say Hello</button>
</body>
```
## External JavaScript File
JavaScript may be separated into `.js` files. These are linked to the HTML file using the `<script src="filename.js"></script>` tag, which can be placed in the `<head>` or at the end of `<body>`.

> While using external JavaScript files, it is always a good practice to include the `<script>` tag at the end of the `<body>` tag.
> This helps the page load faster and will run the JavaScript after the contents of the page are readily available to the browser.

**For example:**
```js
<script src="fileName.js"></script>
```
## `defer` And `async`
When using external scripts, attributes like `defer` and `async` can control when scripts execute for better performance.
- **defer**: Defers execution until after HTML parsing is complete.
- **async**: Executes as soon as the script is loaded, which may interrupt parsing.

**For example:**
```js
<script src="fileName.js" defer></script>
```
# Variables
## `var`
- **Scope:** Function-scoped or globally-scoped
- **Reassignment:** Can be reassigned new values
- **Redeclaration:** Can be redeclared within the same scope
- **Hoisting:** Variables are hoisted and initialized with `undefined` (See [[JS Concepts#Hoisting]])
- **Usage caution:** Can lead to bugs due to its wide scope (avoid usage if possible)

**For example:**
```js
function exampleVar() {
  var x = 10;
  if (true) {
    var x = 20; // same variable!
    console.log(x); // Output: 20
  }
  console.log(x); // Output: 20 (not 10!)
}
exampleVar();
```
**Explanation:**
- The declaration of `x` is coped to the entire `exampleVar` function.
- Since `var` doesn't respect the block-scope, the `x` inside the `if` block is the same variable redeclared and reassigned to 20.
- Therefore, the output outside of the `if` block is 20 as well.

> `var` is the legacy way of declaring a variable and should be avoided. It was used prior to ES6.
## `let`
- **Scope:** Block-scoped (limited to curly braces `{}`)
- **Reassignment:** Can be reassigned new values
- **Redeclaration:** Can not be redeclared within the same block
- **Hoisting:** Hoisted but not declared (Temporal Dead Zone)
- **Usage:** Safer than `var` for block-level scope

**For example:**
```js
function exampleVar() {
  let x = 10;
  if (true) {
    let x = 20;
    console.log(x); // Output: 20
  }
  console.log(x); // Output: 10
}

exampleVar();
```
## `const`
- **Scope:** Block-scoped
- **Reassignment:** Can not be reassigned after the initial assignment
- **Redeclaration:** Can not be redeclared
- **Hoisting:** Like `let`, in temporal dead zone until initialization
- **Usage:** For constants and or values that must not change

**For example:**
```js
const z = 10;
z = 20; // Error: Assignment to constant variable
```

> The `const` variables must be assigned an initializer at the time of their declaration, otherwise the program will throw a `SyntaxError`.

**Summary Table:**

| Feature      | var                             | let                           | const                      |
| ------------ | ------------------------------- | ----------------------------- | -------------------------- |
| Scope        | Function/Global                 | Block                         | Block                      |
| Reassignable | Yes                             | Yes                           | No                         |
| Redeclarable | Yes                             | No                            | No                         |
| Hoisting     | Yes, initialized with undefined | Yes, not initialized (TDZ)    | Yes, not initialized (TDZ) |
| Usage        | Legacy, avoid if possible       | Use for variables that change | Use for constants          |
## Global Variables
When we declare variables without using the `let`, `const`, or `var` keyword, the variable is treated as a global variable and is accessible throughout the program in non-strict mode.

This implicitly-created variable becomes a property of the global object (`window` in browsers), meaning its scope is global and it can be accessed and modified from any function or block in the same script or page.

However, using this pattern is discouraged because it can unintentionally pollute the global namespace and lead to difficult-to-debug code.

**For example:**
```js
lastName = "dummyName";
```
# Data Types
In JavaScript, there are two types of values:
1. **Object Type**
**For example:**
```js
let me = {
	name: "firstName"
};
```

2. **Primitive Type**
**For example:**
```js
let firstName = "dummyName";
let age = 23;
```
## Primitive Data Types
In JavaScript, there are 7 primitive data types, each representing a single, immutable value.

**1. Number**
The `number` type represents both integer and floating-point numbers, including special values like `NaN`, `Infinity`, and `-Infinity`. Examples include `42`, `3.14`, and `-100`.
**For example:**
```js
let age = 23;
```
****
**2. String**
The `string` type holds sequences of characters, defined within single, double, or backtick quotes (for template literals). Examples: `"hello`, `'world'`, `` `template string`.`` (See [[JS Concepts#Template Literals]])
**For example:**
```js
let firstName = "dummyName";
```
****
**3. Boolean**
A `boolean` represents logical values: either `true` or `false`, often used for conditionals and comparisons.
**For example:**
```js
let fullAge = true;
```
****
**4. Undefined**
The `undefined` type means a variable has been declared but not assigned a value. Only `undefined` is a valid value of this type.
**For example:**
```js
let children;
```
****
**5. Null**
The `null` type has only one value: `null`—representing an intentional absence of value or object.
****
**6. Symbol**
A `symbol` is a unique, immutable value introduced in ECMAScript 2015 for creating unique object property keys. Each `Symbol()` call returns a distinct primitive value.
****
**7. `BigInt`**
The `bigint` type allows representation of integers larger than `2^53 - 1`, which is the limit for the number type. `BigInt` can be created with a trailing `n` (e.g., `123n`) or `BigInt()`.
It was introduced in `ES2020`.
# Basic Operators
## Arithmetic Operators
These operators perform mathematical calculations and  include:
- Addition: `+`
- Subtraction: `-`
- Multiplication: `*`
- Division: `/`
- Modulus: `%`
- Exponentiation: `**`
- Increment: `++`
- Decrement: `--`
## Assignment Operators
Assignment operators assign values to variables.
- Examples: `=`, `+=`, `-=`, `*=`, `/=`, `%=` (these combine assigning and arithmetic actions).
## Comparison Operators
These operators compare two values and return a `boolean` result.
- Examples: `==` (equal), `===` (strict equal), `!=` (not equal), `!==` (strict not equal), `>`, `<`, `>=`, `<=`.

In JavaScript, strict equality (`===`) and strict inequality (`!==`) operators compare two values without performing type coercion. This means they require both the value and the data type to be identical for a `true` result in strict equality, and for a `true` result in strict inequality, they require either the value or the data type (or both) to be different.

**For example:**
```js
console.log(2 == "2")
// Output: true

console.log(2 === "2")
// Output: false
```
## Logical Operators
Used to combine or invert `boolean` values.
Examples: `&&` (and), `||` (or), `!` (not).
## Bitwise Operators
Operate on binary representations of numbers.
- AND: `&`
- OR: `|`
- XOR: `^`
- NOT: `~`
- Left Shift: `<<`
- Right Shift: `>>`
- Unsigned Right Shift: `>>>`
## String Operators
Used to concatenate string values.
- Example: `+` (concatenates strings), `+=` (appends strings to variables).
## Conditional Operator (Ternary Operator)
A shorthand for `if`-`else`. Syntax: `condition ? expr1 : expr2`.

**For example:**
```js
const age = 23;
const drink = age >= 18 ? "wine" : "water";
console.log(`I like to drink ${drink}`);

// Output: I like to drink wine
```
## Type Operators
- `typeof`: Returns the type of a variable (e.g., `"string"`, `"number"`).
- `instanceof`: Checks if an object is an instance of a constructor.
## Miscellaneous Operators
**Comma Operator:** Evaluates multiple expressions and returns the last one.
**For example:**
```js
let x = (1, 2, 3);
console.log(x);
// Output: 3
```

A practical usage is in expressions where you need to perform multiple actions in a single statement, such as incrementing several variables and returning one result:
```js
let a = 1, b = 2, c = 3;
let res = (a++, b++, c++);
console.log(res); // Output: 3
console.log(a, b, c); // Output: 2 3 4
```
# Operator Precedence
Operators with higher precedence are evaluated before those with lower precedence.

**Key points about operator precedence:**
- Operators like parentheses `()` have the highest precedence and expressions inside them are evaluated first.
- Multiplication `*`, division `/`, and modulus `%` have higher precedence than addition `+` and subtraction `-`.
- Operators with the same precedence are generally evaluated from left to right (left-associative), except for some like the exponentiation operator `**` which is right-associative.
- Assignment operators have lower precedence and are evaluated after arithmetic, comparison, and logical operators.
- Unary operators (like `typeof`, `!`, unary `+`, `-`) have higher precedence than binary operators.
- The comma operator `,` has the lowest precedence and is evaluated last.

> To see a full list of operator precedence, visit [official MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_precedence)
# Control Structures in JavaScript
## If-Else Statements
A basic if-else block in JavaScript looks like this:
```js
if(condition1) {
	// block of code
} else if(condition2) {
	// block of code
} else {
	// block of code
}
```
## Switch Statements
**Syntax:**
```js
switch(expression) {  
  case x:  // expression === x (Strict equality is used)
    // code block    
    break;  
  case y:  
    // code block    
    break;  
  default:  
    // code block
}
```
## Loops
### For Loop
The for loop is used when the number of iterations is known in advance, incorporating an initialization, condition, and increment expression in the header.

**For example:**
```js
for (let i = 0; i < 5; i++) {
  console.log("The number is " + i);
}
```
### While Loop
While loops execute as long as a condition remains true, making them suitable for scenarios where the number of iterations is not predetermined.

**For example:**
```js
let i = 0;
while (i < 5) {
  console.log("While number: " + i);
  i++;
}
```
### Do-While Loop
A do-while loop guarantees at least one execution of its body, checking the condition only after running the code block.

**For example:**
```js
let i = 0;
do {
  console.log("Do-While number: " + i);
  i++;
} while (i < 5);
```
### For-In Loop
The for-in loop iterates over the enumerable properties (keys) of an object, making it ideal for object traversal.

**For example:**
```js
const person = {fname: "John", lname: "Doe", age: 25};
for (let key in person) {
  console.log(key + ": " + person[key]);
}
```
### For-Of Loop
For-of loops iterate over `iterable` values, such as arrays, strings, or other structures, and are used for direct value access.

**For example:**
```js
const arr = ["a", "b", "c"];
for (const value of arr) {
  console.log(value);
}
```
### For-Each Method
The `forEach` method runs a callback function on each array element and is commonly used for functional iteration with arrays.

**For example:**
```js
const numbers = [10, 20, 30];
numbers.forEach(function(value) {
  console.log("forEach value: " + value);
});
```
# Type Conversion
- Type conversion in JavaScript refers to changing the data type of a value from one type to another, which is crucial for consistent operations and comparisons. 
- JavaScript supports both implicit (automatic) and explicit (manual) type conversions.
## Implicit Type Conversion (Type Coercion)
Happens automatically when JavaScript needs to evaluate an expression with mixed types.

For example, using the `+` operator with a string and a number converts the number to a string and concatenates:
```js
let result = "3" + 2;
// Output: 32
```

However, while using operators such as `-`, `*`, or `/`, the string is converted to a number and the operation is performed.
**For example:**
```js
let result = "3" - 2;
// Output: 1
```

Performing arithmetic with `booleans` converts them to numbers:
```js
let res = true + 1; 
// Output: 2
```

In equality checks with `==`, JavaScript converts both values to the same type for comparison:
```js
5 == "5; 
// Output: true
```

> Note that while performing invalid operations such as subtracting or adding a string that doesn't contain a number will result in a `NaN` output.
> **For example:**
> ```js
> console.log("DemoString" - 3);
> // Output: NaN (Not a number - an invalid number (type: Number))
> ```

In logical contexts, values like `0`, `""`, `null`, `undefined`, and `NaN` are converted to `false`, while all other values are converted to `true`.
### `Truthy` And `Falsy` Values
`Truthy` and `falsy` values in JavaScript are classifications used to determine how different values behave when evaluated in a Boolean context—such as in conditional statements like `if`, loops, or logical operations.

**`Falsy` values:**
- `Falsy` values evaluate to `false` when converted to a Boolean.
- There are only a handful of `falsy` values in JavaScript:
    - `false`
    - `0` and `-0`
    - `0n` (`BigInt` zero)
    - `""` (empty string)
    - `null`
    - `undefined`
    - `NaN` (Not-a-number)
    - `document.all` (used in legacy code)

**For example,** the following conditions will not execute their blocks:
```js
if (0) { /* won't run */ }
if ("") { /* won't run */ }
if (null) { /* won't run */ }
```

**`Truthy` values:**
- Truthy values are all values that are not falsy.
- Common truthy examples include:
    - `true`
    - All numbers except `0` and `-0` (e.g., `42`, `-5`, `3.14`)
    - Non-empty strings (e.g., `"hello"`, `"0"`, `" "` )
    - Objects and arrays (even empty ones: `{}` and `[]`)
    - Functions
    - Dates
    - Symbols
    - Any `BigInt` value other than `0n`

**For example:**
```js
if ("hello") { /* will run */ }
if (42) { /* will run */ }
if ([]) { /* will run */ }
if ({}) { /* will run */ }
```
## Explicit Type Conversion
To convert a string to a number:
```js
Number("5"); // 5
```

To convert a value to a string:
```js
String(true); // "true"
(123).toString(); // "123"
```

To convert a value to a `boolean`:
```js
Boolean(0); // false
Boolean("hello"); // true
```

Functions like `parseInt()`, `parseFloat()`, and constructors like `Number()`, `String()`, and `Boolean()` provide explicit conversion options.

| Original Value | Operation     | Result | Type    |
| -------------- | ------------- | ------ | ------- |
| `"10"`         | Number("10")  | 10     | number  |
| `true`         | Number(true)  | 1      | number  |
| `123`          | String(123)   | "123"  | string  |
| `"0"`          | Boolean("0")  | false  | boolean |
| `null`         | String(null)  | "null" | string  |
| `false`        | Number(false) | 0      | number  |
# Functions
## Function Declaration
To declare a function, we need to follow the following syntax:
```js
function functionName(parameter1, parameter2, ...) {
	// code
	// return statement;
}
```

- A function is defined with the **function** keyword, followed by the function **name**, followed by parentheses **( )**, followed by brackets **{ }**.
- The **name** follows the naming rules for variables (letters, digits, ...).
- Optional **parameters** are listed inside parentheses: **(_p1, p2, p3_)**
- The **code** to be executed is listed inside curly brackets: **{ code }**
- Functions can optionally **return** a value back to the "caller".
## Function Invocation
The code inside the function will execute when "something" **invokes** (calls) the function:
- When it is invoked (called) from JavaScript code
- When an event occurs (a user clicks a button)
- Automatically (self invoked)
- The () operator invokes (calls) the function.

Accessing a function without () returns the function and not the function result:
**For example:**
```js
function incorrectFunction(num1) {
  return num1 * num1;
}

const squared = incorrectFunction;
console.log(squared);
```

> In the above example, `incorrectFunction` refers to the function object and `incorrectFunction()` refers to the function result.
## Function Expression
- It is also known as an anonymous function (function with no name).
- The **`function`** keyword can be used to define a function inside an expression.

**For example:**
```js
const getRectArea = function (width, height) {
  return width * height;
};

console.log(getRectArea(3, 4));
// Expected output: 12
```

**Function Expressions and Hoisting:** Function expressions in JavaScript are not hoisted, unlike function declarations. You can't use function expressions before you create them.
For example,
```js
console.log(notHoisted); // undefined
// Even though the variable name is hoisted,
// the definition isn't. so it's undefined.
notHoisted(); // TypeError: notHoisted is not a function

var notHoisted = function () {
  console.log("bar");
};
```
## Lambda Functions (Arrow Function)
Lambda function expressions are a compact alternative to a traditional function expression, with some semantic differences and deliberate limitations in usage:
- They don't have their own bindings to `this`, `arguments`, and `super` keywords and should not be used as methods.
- They can not be used as constructors. Calling them with `new` throws a `TypeError`.
- They also don't have access to `new.target` keyword.
- They can not use `yeild` within their body and can not be created as generator functions.

**Syntax:**
```js
() => expression

param => expression

(param) => expression

(param1, paramN) => expression

() => {
  statements
}

param => {
  statements
}

(param1, paramN) => {
  statements
}
```
# Console Methods
`console.log()`
- Logs the output to the developer console.

`console.warn()`
- Logs the output to the developer console as a warning.

`console.error()`
- Logs the output to the developer console as an error.

`console.table()`
- Logs the output of an object to the developer console as a formatted table.

