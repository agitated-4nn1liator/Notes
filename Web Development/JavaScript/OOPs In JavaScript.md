# Objects
- Objects in JavaScript are fundamental structures used to store collections of related data and functionality as key-value pairs. 
- Each key is called a property name, and its associated value can be any valid JavaScript type, including other objects or functions (methods).
## Creating And Accessing Objects
- Objects are typically created using curly braces (object literals):
**For example:**
```js
const person = { name: "Alice", age: 30, isMember: true };
```

- Properties are accessed using dot notation (`person.name`) or bracket notation (`person["age"]`).
- Properties can be added, changed, or deleted:
**For example:**
```js
person.city = "London";      // Add property using the dot operator
person["email"] = "Alice@example.in"; // Add property uding the bracket notation
person.age = 31;             // Change value
delete person.isMember;      // Remove property
```

- Use `Object.keys(person)` or `Object.getOwnPropertyNames(person)` to list properties.
**For example:**
```js
console.log(Object.keys(person)); // ['name', 'age', 'city']
```
## Methods
- These are functions stored as properties within the object.
**For example:**
```js
const car = {
  brand: "Totyota",
  start: function () {
    return "Engine started...";
  },
};

console.log(car.start()); // Engine started...

// Alternatively, we can also call the function using the following syntax:
console.log(car["start"]()); // Engine started...
```
## `this` Keyword
- The `this` keyword in a method refers to the object itself, allowing methods to interact with object properties.
