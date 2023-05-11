## Comments:
Comments start with double forward slash
```js
// This is a comment in JavaScript
```

## Console output (Printing)
```js
console.log('Hello World!');
```

## Variables:
In Node.js, you can declare variables using the var, let, or const keywords. var and let are used to declare variables that can be reassigned, while const is used to declare variables that cannot be reassigned.

```js
var a = 10;
let b = "hello";
const c = true;
```

## Basic functions:
You can define functions in Node.js using the function keyword. Functions can take parameters and can return values.

```js
function add(a, b) {
  return a + b;
}

console.log(add(2, 3)); // Output: 5
```

## Calling a function from another file:
You can call a function defined in another file by exporting the function from the file and importing it in the file where you want to use it. You can use the require function to import the module containing the function.

Example:

File 1: **add.js**

```js
function add(a, b) {
  return a + b;
}

module.exports = add;

```
File 2: **app.js**

```js
const add = require('./add');

console.log(add(2, 3)); // Output: 5
```

##  Async and Await:
Async and Await are keywords in Node.js that are used to handle asynchronous code in a synchronous way. Async functions return a Promise, and you can use the Await keyword inside an async function to wait for the Promise to resolve before continuing with the code.

Example:

```js
function getUser() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve({ name: "John", age: 30 });
    }, 2000);
  });
}

async function displayUser() {
  const user = await getUser();
  console.log(user);
}

displayUser(); // Output: { name: "John", age: 30 }
```