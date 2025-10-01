# Arrays
Arrays in JavaScript are special objects used to store ordered collections of values, which can be of any data type such as numbers, strings, objects, or even other arrays.
**For example:**
```js
const firstName = "John";
const lastName = "Snow";
const age = 32;
const address = "ST.123";
  
const Person = [firstName, lastName, age, address];
console.log(Person);

// (4) ['John', 'Snow', 32, 'ST.123']
```
## Creating An Array
We can follow the following syntax to create and assign the array:
```js
const fruits = ["Apple", "Banana", "Cherry"];
```

We can also create a new array using the `new` keyword.
**For example:**
```js
const fruits = new Array("Apple", "Banana", "Cherry");
```

> To find the length of the array, we can use the `Array.length` property.
## Common Arrays Methods
- `push()` - adds an element to the end of array and returns the new length of the array.
**For example:**
```js
fruits.push("Orange"); // ["Apple", "Banana", "Cherry", "Orange"]
```

- `pop()` - removes the last element and returns it.
**For example:**
```js
  const removedElement = fruits.pop(); // removes "Orange"
  ```

- `shift()` - removes the first element and returns it.
**For example:**
```js
fruits.shift(); // removes "Apple"
```

- `unshift()` - adds an element to the start.
**For example:**
```js
fruits.unshift("Lemon"); // ["Lemon", "Banana", "Cherry"]
```

`indexOf()` - returns the index of the specified element.
**For example:**
```js
const fruits = new Array("Apple", "Banana", "Cherry");

console.log(fruits.indexOf("Banana")); // 1
console.log(fruits.indexOf("UnspecifiedElemenet")); // -1
```

- `includes()` - returns a `boolean` indicating whether an element exists in the array. It uses strict equality operator.
**For example:**
```js
const fruits = new Array("Apple", "Banana", "Cherry");
console.log(fruits.includes("Apple")); // true
```

- `forEach()` - executes a function for each element.
**For example:**
```js
fruits.forEach(item => console.log(item)); // Logs each fruit
```

- `find()` - returns the first element that matches the condition.
**For example:**
```js
fruits.find(fruit => fruit.startsWith("B")); // "Banana"
```

- `filter()` - returns all elements that matches the condition.
**For example:**
```js
fruits.filter(fruit => fruit.length > 5); // ["Banana", "Cherry"]
```

- `slice()` - returns a new array from the part of the original.
**For example:**
```js
fruits.slice(1, 3); // ["Banana", "Cherry"]
```
> Here, the first parameter is inclusive, while the second parameter is exclusive.

## Multidimensional Arrays
Arrays can have items that are also arrays. We can use it for multidimensional arrays, for example to store matrices:
```js
let matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9],
];

console.log(matrix[0][1]);
// Output: 2
```
## Arrays As Objects
- An arrays is an object and thus behaves like an object.
- For instance, it is copied by reference.

**For example:**
```js
let fruits = ["Banana"];
let arr = fruits;

console.log(arr === fruits); // true - since they refer to the same object

arr.push("Pear");
console.log(fruits); // ["Banana", Pear"]
```
## Iterating Over An Array
**Using a for loop:**
```js
let fruits = ["Banana", "Apple", "Cherry"];

for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}
```

But for arrays there is another form of loop, `for..of`:
**For example:**
```js
let fruits = ["Banana", "Apple", "Cherry"];

for (let fruit of fruits) {
  console.log(fruit);
}
```
However, this method does not give access to the current index of the element.

Technically, because arrays are objects, it is also possible to use `for..in`:
**For example:**
```js
let fruits = ["Banana", "Apple", "Cherry"];

for (let key in fruits) {
  console.log(`${key} -> ${fruits[key]}`);
}

// Output
// 0 -> Banana
// 1 -> Apple
// 2 -> Cherry
```

- The loop `for..in` iterates over _all properties_, not only the numeric ones.
- The `for..in` loop is optimized for generic objects, not arrays.
- Generally, we shouldn’t use `for..in` for arrays.
## Length Property In Arrays
The `length` property automatically updates when we modify the array. To be precise, it is actually not the count of values in the array, but the greatest numeric index plus one.

For instance, a single element with a large index gives a big length:
```js
let fruits = [];
fruits[123] = "Apple";

console.log(fruits.length); // 124
```
Another interesting thing about the `length` property is that it’s writable.
If we increase it manually, nothing interesting happens. But if we decrease it, the array is truncated. The process is irreversible, here’s the example:
```js
let arr = [1, 2, 3, 4, 5];

arr.length = 2; // truncate to 2 elements
console.log(arr); // [1, 2]

arr.length = 5; // return length back
console.log(arr[3]); // undefined: the values do not return
```
So to clear the array, simply use `arr.length = 0;`.
## `toString()`
Arrays have their own implementation of `toString` method that returns a comma-separated list of elements.
**For example:**
```js
let arr = [1, 2, 3, 4, 5];

console.log(arr.toString() === "1,2,3,4,5"); // true

// or, we can also use this to conver the array to string:
console.log(String(arr) === "1,2,3,4,5"); // true
```
## Equality Operator In Arrays
Arrays in JavaScript, unlike some other programming languages, shouldn’t be compared with operator `==`.
- Two objects are equal `==` only if they’re references to the same object.
- If one of the arguments of `==` is an object, and the other one is a primitive, then the object gets converted to primitive.
- Only `null` and `undefined` that equal `==` each other and nothing else.

To compare the arrays, strict comparison operator (`===`) can be used.
