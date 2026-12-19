# JavaScript Important Notes and 20 Interview Questions

JavaScript is a high-level, interpreted language used to build interactive web applications and server-side applications with runtimes such as Node.js.

## Table of Contents

- [Important JavaScript Notes](#important-javascript-notes)
  - [Variables](#variables)
  - [Data Types](#data-types)
  - [Functions and Scope](#functions-and-scope)
  - [Objects and Arrays](#objects-and-arrays)
  - [Asynchronous JavaScript](#asynchronous-javascript)
  - [DOM and Events](#dom-and-events)
- [Top 20 JavaScript Interview Questions](#top-20-javascript-interview-questions)
- [Quick Practice Problems](#quick-practice-problems)

## Important JavaScript Notes

### Variables

Use `const` by default, `let` when reassignment is required, and avoid `var` in modern code.

| Keyword | Scope | Reassignment | Hoisting |
|---|---|---|---|
| `var` | Function | Allowed | Initialized with `undefined` |
| `let` | Block | Allowed | Temporal dead zone |
| `const` | Block | Not allowed | Temporal dead zone |

```javascript
const name = "Asha";
let count = 10;
count += 1;

const user = { name: "Ravi" };
user.name = "Rahul"; // Allowed: the object is not reassigned
```

JavaScript declarations are hoisted. A `let` or `const` binding cannot be accessed before initialization.

```javascript
console.log(value); // ReferenceError
let value = 10;
```

### Data Types

JavaScript has seven primitive types: `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, and `null`. Arrays, objects, functions, dates, maps, and sets are object types.

```javascript
typeof "JavaScript"; // "string"
typeof 25; // "number"
typeof true; // "boolean"
typeof undefined; // "undefined"
typeof null; // "object"
```

- `==` compares values after type coercion.
- `===` compares values without type coercion.
- Prefer `===` and explicit type conversion.
- `null` is an intentional empty value.
- `undefined` means a value was not assigned or a property is missing.

### Functions and Scope

A function declaration can be used before it is declared. A function expression is evaluated where it appears.

```javascript
sayHello();

function sayHello() {
  console.log("Hello");
}

const add = (a, b) => a + b;
console.log(add(2, 3)); // 5
```

Important function concepts:

- Scope controls variable visibility.
- Lexical scope uses the location where a function was created.
- A closure retains access to variables from an outer scope.
- `this` depends on how a function is called.
- Arrow functions do not have their own `this`, `arguments`, or `prototype`.

```javascript
function createCounter() {
  let count = 0;

  return function () {
    count += 1;
    return count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```

Use `call` or `apply` to invoke a function with a custom `this` and `bind` to create a function with a fixed `this`.

```javascript
function greet(message) {
  console.log(`${message}, ${this.name}`);
}

const user = { name: "Ravi" };

greet.call(user, "Hello");
greet.apply(user, ["Welcome"]);
const boundGreet = greet.bind(user);
boundGreet("Hi");
```

### Objects and Arrays

Objects store named properties. Arrays store ordered values.

```javascript
const student = {
  name: "Asha",
  age: 20,
  study() {
    return `${this.name} is studying`;
  }
};

const colors = ["red", "green", "blue"];
```

Destructuring extracts values from arrays and properties from objects.

```javascript
const [first, second] = [10, 20];
const { name, age } = student;
const { name: userName } = student;
```

The spread operator expands values, while the rest parameter collects remaining values.

```javascript
const numbers = [1, 2, 3];
const copiedNumbers = [...numbers];
const fullObject = { ...student, active: true };

function sum(...values) {
  return values.reduce((total, value) => total + value, 0);
}
```

Common array methods:

| Method | Purpose | Mutates Original |
|---|---|---|
| `map` | Transform every element | No |
| `filter` | Keep matching elements | No |
| `reduce` | Combine elements into one value | No |
| `forEach` | Execute a callback for each element | No |
| `slice` | Copy part of an array | No |
| `splice` | Insert or remove elements | Yes |
| `push` / `pop` | Add or remove from the end | Yes |

```javascript
const values = [1, 2, 3, 4];
const doubled = values.map((value) => value * 2); // [2, 4, 6, 8]
const even = values.filter((value) => value % 2 === 0); // [2, 4]
const total = values.reduce((sum, value) => sum + value, 0); // 10
```

Use `{ ...object }` or `structuredClone()` for copying:

- Object spread creates a shallow copy.
- `structuredClone()` creates a deep copy for supported values.
- Nested objects in a shallow copy may share references.

### Asynchronous JavaScript

JavaScript executes synchronous code first. Promises and async callbacks are handled by the event loop.

```javascript
console.log("A");

Promise.resolve().then(() => console.log("B"));

setTimeout(() => console.log("C"), 0);

console.log("D");

// Output: A, D, B, C
```

A promise represents an eventual fulfilled or rejected value.

```javascript
async function loadUser() {
  try {
    const response = await fetch("/api/user");

    if (!response.ok) {
      throw new Error("Request failed");
    }

    return await response.json();
  } catch (error) {
    console.error(error.message);
  }
}
```

Useful promise methods:

- `Promise.all()` waits for every promise and rejects if one rejects.
- `Promise.allSettled()` waits for every promise and reports each result.
- `Promise.race()` settles as soon as the first promise settles.
- `Promise.any()` fulfills as soon as one promise fulfills.

```javascript
const [users, posts] = await Promise.all([
  fetch("/api/users").then((response) => response.json()),
  fetch("/api/posts").then((response) => response.json())
]);
```

JavaScript modules export and import reusable code.

```javascript
// math.js
export const add = (a, b) => a + b;
export default function subtract(a, b) {
  return a - b;
}

// app.js
import subtract, { add } from "./math.js";
```

### DOM and Events

Use `document.querySelector()` to select elements and `textContent`, `innerHTML`, or `classList` to update them.

```javascript
const title = document.querySelector("#title");
title.textContent = "Welcome";
title.classList.add("highlight");
```

Events bubble upward from the target element to its ancestors. Event delegation handles descendant events with one parent listener.

```javascript
document.querySelector("#list").addEventListener("click", (event) => {
  if (event.target.matches("button")) {
    console.log(event.target.textContent);
  }
});
```

Debouncing waits until activity stops. Throttling limits execution to once per time interval.

Browser storage:

- `localStorage` persists until explicitly removed.
- `sessionStorage` lasts for the browser tab session.
- Both store string values.
- Cookies can be configured for expiry and server access.

```javascript
localStorage.setItem("theme", "dark");
const theme = localStorage.getItem("theme");
localStorage.removeItem("theme");
```

Use `JSON.stringify()` to serialize a value and `JSON.parse()` to deserialize JSON text.

```javascript
const json = JSON.stringify({ name: "Asha" });
const user = JSON.parse(json);
```

## Top 20 JavaScript Interview Questions

### 1. What is JavaScript?

JavaScript is a dynamic, high-level language commonly used for web applications. It can run in browsers and outside browsers through runtimes such as Node.js.

### 2. What is the difference between `var`, `let`, and `const`?

`var` is function-scoped and hoisted. `let` and `const` are block-scoped and exist in the temporal dead zone before initialization. `let` allows reassignment; `const` prevents reassignment of the binding.

### 3. What are JavaScript data types?

The primitive types are `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, and `null`. Objects include objects, arrays, functions, maps, sets, and dates.

### 4. What is the difference between `==` and `===`?

`==` performs type coercion; `===` does not. For example, `"5" == 5` is `true`, but `"5" === 5` is `false`. `===` is usually preferred.

### 5. What is hoisting?

Hoisting makes declarations available in a scope before execution. Function declarations and `var` bindings are hoisted; `let` and `const` bindings remain in the temporal dead zone until initialized.

### 6. What is a closure?

A closure is a function that retains access to variables in the lexical scope where it was created.

```javascript
function createGreeting(name) {
  return () => `Hello, ${name}`;
}

const greeting = createGreeting("Asha");
```

### 7. What is the difference between global, function, block, and lexical scope?

Global scope is available throughout a program, function scope belongs to a function, and block scope belongs to a `{}` block. Lexical scope describes variable lookup based on where code is written.

### 8. What is `this` in JavaScript?

`this` is determined by call context. It refers to the object in a method call, can be supplied with `call` or `apply`, can be fixed with `bind`, and is lexically captured by arrow functions.

### 9. What is the difference between an arrow function and a regular function?

Regular functions can have dynamic `this`, their own `arguments`, and a `prototype`. Arrow functions have lexical `this`, inherit `arguments`, and cannot be used as constructors.

### 10. What is the difference between function declaration and function expression?

A function declaration is hoisted and can be called before its source location. A function expression is assigned as a value and follows the initialization rules of its variable.

### 11. What is the difference between `call`, `apply`, and `bind`?

`call` invokes a function with arguments listed separately. `apply` invokes it with arguments in an array. `bind` returns a new function with `this` fixed.

### 12. What is destructuring?

Destructuring unpacks values from arrays or properties from objects.

```javascript
const [a, b] = [1, 2];
const { title, price } = product;
```

### 13. What is the difference between spread and rest?

Spread expands an iterable or object properties. Rest collects remaining function arguments or object properties into a new array or object.

### 14. What is the difference between `map`, `filter`, and `reduce`?

`map` transforms each element, `filter` selects matching elements, and `reduce` combines elements into a single result. Each commonly returns a new result without mutating the original array.

### 15. What is the difference between `map` and `forEach`?

`map` returns a new transformed array. `forEach` executes a callback and returns `undefined`.

### 16. What is a promise?

A promise represents an asynchronous operation that is pending, fulfilled, or rejected.

```javascript
Promise.resolve(10)
  .then((value) => value * 2)
  .then(console.log);
```

### 17. How do `async` and `await` work?

An `async` function always returns a promise. `await` pauses the function until a promise settles, while `try` and `catch` handle rejected promises.

### 18. What is `Promise.all()`?

`Promise.all()` waits for every promise to fulfill. It rejects immediately if any promise rejects.

```javascript
const results = await Promise.all([taskOne(), taskTwo()]);
```

### 19. What is the JavaScript event loop?

The event loop moves completed asynchronous work and queued callbacks into the call stack. Microtasks, such as promise callbacks, are processed before the next task queue callback.

### 20. What is event delegation and why is it useful?

Event delegation places one listener on a parent element and inspects `event.target`. It works for many or dynamically added child elements and reduces the number of listeners.

## Quick Practice Problems

### Reverse an Array

```javascript
const reversed = (values) => [...values].reverse();
```

### Remove Duplicate Values

```javascript
const uniqueValues = (values) => [...new Set(values)];
```

### Check for a Palindrome

```javascript
function isPalindrome(value) {
  const normalized = value.toLowerCase().replace(/[^a-z0-9]/g, "");
  return normalized === [...normalized].reverse().join("");
}
```

### Count Word Frequency

```javascript
function countWords(text) {
  return text
    .toLowerCase()
    .split(/\s+/)
    .filter(Boolean)
    .reduce((counts, word) => {
      counts[word] = (counts[word] || 0) + 1;
      return counts;
    }, {});
}
```

### Debounce a Function

```javascript
function debounce(callback, delay) {
  let timeoutId;

  return function (...args) {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => callback.apply(this, args), delay);
  };
}
```
