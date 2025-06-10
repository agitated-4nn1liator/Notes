* It stands for **JavaScript Object Notation**.
* It is a lightweight format for storing and transporting data.
* It is an open standard file format and data interchange format.
* It uses human-readable text to store and transmit data objects consisting of attributes-value pairs and arrays.
* It is a commonly used data format with diverse uses in electronic data interchange, including that of web applications with servers.
* It is plain text written in JavaScript object notation.
* It is language independent.

JSON is a subset of JavaScript and is used to represent data in a structured and human readable format.
> JSON is commonly used to transfer data between web servers, web applications, and mobile apps.

**JSON Structure:**
JSON data is composed of the following elements:
1. **Objects:** Key-value pairs enclosed in curly braces, '{}'.
2. **Arrays:** Ordered collection of values enclosed in square brackets, '[]'.
3. **Strings:** Text values enclosed in double quotes, "....".
4. **Numbers:** Integer or floating point numbers.
5. **Boolean:** 'true' or 'false' values.
6. **Null:** The absence of any object value.
7. **Undefined:** No value has been assigned to a variable.

**Example of a JSON string:**
```JSON
'{"name":"John", "age":30, "car":null}'
```

The above JSON string defines an object with three properties:
* name
* age 
* car

Each property has a value. We can parse the JSON string with a JavaScript program and access the data as an object.

```JavaScript
let personName = obj.name;
let personAge = obj.age;
```

# JSON Parsing
It is the process of converting JSON data into JavaScript object. 
JSON data is just a string and needs to be converted into a structured object. There are several methods to parse JSON:
1. `JSON.parse()`: this is a built-in method of JavaScript which is used to parse a JSON string into a JavaScript object. It can also take a function as a second argument to transform the object values before they are returned.

**For Example:**
```JS
let userStr = '{"name":"Sammy","email":"sammy@example.com","plan":"Pro"}'; 
let userObj = JSON.parse(userStr); 
console.log(userObj);
```
2. `JSON.stringify():` This method is used to transform a JavaScript object into a JSON string. It can also take a function as a second argument to transform the object values before they are returned.

**For example:**
```JS
let userObj = { name: "Sammy", email: "sammy@example.com", plan: "Pro" }; 
let userStr = JSON.stringify(userObj); 
console.log(userStr);
```

**Benefits of JSON parsing:** 
1. **Easy data exchange:** JSON parsing allows for an easy data exchange between different systems and platforms.
2. **Lightweight:** JSON data is lightweight and easy to transmit, making it suitable for web applications.
3. **Human-readable:** JSON data is easy to read and understand, making it a popular choice for data interchange.
4. **Platform-independent:** JSON parsing works across different platforms and browsers, making it a versatile choice for data exchange.

## Why use JSON?
* the JSON format is syntactically similar to the code for creating JavaScript objects.
* Hence, a JavaScript program can easily convert a JSON string into a JavaScript object.
* Since, the format is text only, JSON data can easily be sent between computers, and can be used by any programming language.
* JavaScript has built-in methods to convert JSON strings to JavaScript objects, `JSON.parse()`, and JavaScript objects to JSON strings, `JSON.stringify()`.

> * You can receive pure text from a server in pure text format and use it as a JavaScript object.
> * You can send a JavaScript object to a server in pure text format.
> * You can work with data as JavaScript objects, with no complicated parsing and translations.

**Source Article:** https://www.w3schools.com/js/js_json_intro.asp