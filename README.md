JS Concepts Q&A Guide


# JavaScript Concepts You Can't Miss - Complete Q&A Guide

## 1. Scope in JS (Global, Functional, Block)

**Question:** What are the different types of scope in JavaScript?

**Answer:**

Scope determines where variables are accessible in your code. JavaScript has three main types of scope:

### Global Scope
- Variables declared outside any function or block are globally scoped
- Accessible from anywhere in the script
- Declared with `var`, `let`, or `const` at the top level

let globalVar = "I'm global";

function anyFunction() {
  console.log(globalVar); // ✅ Accessible
}

console.log(globalVar); // ✅ Accessible

### Functional (Local) Scope
- Variables declared inside a function are only accessible within that function
- Each function creates its own scope
- Prevents naming conflicts and unintended variable access

function myFunc() {
  let localVar = "Local";
  console.log(localVar); // ✅ Works
}

console.log(localVar); // ❌ ReferenceError

### Block Scope
- Created by `{ }` in if statements, loops, or standalone blocks
- `let` and `const` are block-scoped (ES6)
- `var` is NOT block-scoped; it has function scope

if (true) {
  let blockVar = "Block scoped";
  const blockConst = "Also block scoped";
  var funcVar = "Function scoped";
}

console.log(blockVar); // ❌ ReferenceError
console.log(funcVar);  // ✅ Accessible (if in global or same function)

---

## 2. Scope Chaining

**Question:** What is scope chaining and how does it work?

**Answer:**

Scope chaining is the mechanism by which JavaScript looks for variables in nested scopes. When a variable is accessed, JavaScript searches:
1. Current scope first
2. Parent scope if not found
3. Global scope as the last resort
4. Returns `undefined` or throws ReferenceError if not found

let global = "Global";

function outer() {
  let outerVar = "Outer";
  
  function inner() {
    let innerVar = "Inner";
    
    console.log(innerVar);  // ✅ Found in current scope
    console.log(outerVar);  // ✅ Found in parent scope
    console.log(global);    // ✅ Found in global scope
  }
  
  inner();
}

outer();

The scope chain works backwards from inner to outer, creating a hierarchy of accessibility.

---

## 3. Primitive vs Non-Primitive in JS

**Question:** What's the difference between primitive and non-primitive data types?

**Answer:**

### Primitive Data Types
- **Immutable** - Cannot be changed after creation
- **Stored by value** - Variable holds the actual value
- **Copied by value** - Copying creates an independent copy
- **Types:** String, Number, Boolean, Undefined, Null, Symbol, BigInt

let str1 = "Hello";
let str2 = str1;
str2 = "World";

console.log(str1); // "Hello" (unchanged)
console.log(str2); // "World"

### Non-Primitive Data Types
- **Mutable** - Can be modified after creation
- **Stored by reference** - Variable holds a reference to memory location
- **Copied by reference** - Both variables point to same object
- **Types:** Object, Array, Function, Date, RegExp, etc.

let obj1 = { name: "John" };
let obj2 = obj1;
obj2.name = "Jane";

console.log(obj1.name); // "Jane" (changed because same reference)
console.log(obj2.name); // "Jane"

---

## 4. Var, Let and Const

**Question:** What are the differences between var, let, and const?

**Answer:**

| Feature | var | let | const |
|---------|-----|-----|-------|
| **Scope** | Function | Block | Block |
| **Hoisting** | Hoisted, initialized to undefined | Hoisted, not initialized (TDZ) | Hoisted, not initialized (TDZ) |
| **Redeclaration** | ✅ Yes | ❌ No | ❌ No |
| **Reassignment** | ✅ Yes | ✅ Yes | ❌ No |
| **Initialization** | Optional | Optional | Required |
| **Temporal Dead Zone** | ❌ No | ✅ Yes | ✅ Yes |

// var - function scoped
if (true) {
  var x = 1;
}
console.log(x); // 1 (accessible outside block)

// let - block scoped
if (true) {
  let y = 2;
}
console.log(y); // ReferenceError

// const - block scoped, no reassignment
const z = 3;
z = 4; // TypeError

// const object can be mutated
const obj = { name: "John" };
obj.name = "Jane"; // ✅ Allowed
obj = {}; // ❌ TypeError

**Best Practice:** Use `const` by default, `let` when you need to reassign, avoid `var`.

---

## 5. Temporal Dead Zone (TDZ)

**Question:** What is the Temporal Dead Zone and why does it matter?

**Answer:**

The Temporal Dead Zone is the period between entering a scope and the execution reaching the variable's declaration. During this time, the variable exists but is uninitialized and cannot be accessed.

console.log(x); // ❌ ReferenceError: Cannot access 'x' before initialization
let x = 5;

// This is different from var:
console.log(y); // undefined (not an error)
var y = 5;

**Why it matters:**
- Prevents accidental use of uninitialized variables
- Encourages declaring variables before use
- Makes code more predictable and safer

function example() {
  // TDZ starts here
  console.log(typeof variable); // ❌ ReferenceError (not 'undefined')
  let variable = "Hello";
  // TDZ ends here
}

example();

---

## 6. Hoisting

**Question:** What is hoisting and how does it work?

**Answer:**

Hoisting is JavaScript's behavior of moving declarations to the top of their scope before code execution. However, only **declarations** are hoisted, not **initializations**.

### var Hoisting
console.log(x); // undefined (hoisted and initialized to undefined)
var x = 5;
console.log(x); // 5

// Equivalent to:
var x;
console.log(x); // undefined
x = 5;
console.log(x); // 5

### let and const Hoisting
console.log(y); // ❌ ReferenceError
let y = 5;

// They ARE hoisted but in the Temporal Dead Zone

### Function Hoisting
sayHi(); // ✅ Works - function hoisted completely

function sayHi() {
  console.log("Hello");
}

// But function expressions are NOT fully hoisted
greet(); // ❌ TypeError: greet is not a function
var greet = function() {
  console.log("Hi");
};

---

## 7. Prototypes in JS

**Question:** What are prototypes and why are they important?

**Answer:**

Prototypes are the mechanism by which JavaScript objects inherit features from one another. Every object in JavaScript has a prototype, which is another object that it inherits from.

const person = {
  name: "John",
  greet: function() {
    console.log(`Hello, I'm ${this.name}`);
  }
};

// person object has a prototype (Object.prototype)
console.log(Object.getPrototypeOf(person)); // [Object: null prototype]
console.log(person.toString()); // Inherited from Object.prototype

**Creating objects with prototypes:**

function Person(name) {
  this.name = name;
}

Person.prototype.greet = function() {
  console.log(`Hello, I'm ${this.name}`);
};

const john = new Person("John");
john.greet(); // ✅ Works - inherits from Person.prototype

---

## 8. Prototype Object

**Question:** What is the prototype object and how does it differ from [[Prototype]]?

**Answer:**

### Prototype Object (Prototype Property)
- Every function has a `prototype` property
- Used to define shared properties and methods for instances created by that function
- Only functions have this property

function Car(brand) {
  this.brand = brand;
}

// prototype is a property of the function
Car.prototype.drive = function() {
  console.log(`${this.brand} is driving`);
};

const myCar = new Car("Toyota");
myCar.drive(); // ✅ Works

### [[Prototype]] (Internal Prototype)
- Every object has an internal `[[Prototype]]` property
- Accessed via `Object.getPrototypeOf()` or `__proto__` (deprecated)
- Points to the prototype object of its constructor

const myCar = new Car("Toyota");

// [[Prototype]] of myCar points to Car.prototype
console.log(Object.getPrototypeOf(myCar) === Car.prototype); // true
console.log(myCar.__proto__ === Car.prototype); // true (deprecated but works)

---

## 9. Prototype Chaining

**Question:** What is prototype chaining and how does it enable inheritance?

**Answer:**

Prototype chaining is the process of following the chain of prototypes to find a property or method. When a property is not found in an object, JavaScript looks in its prototype, then the prototype's prototype, and so on until it reaches `null`.

function Animal(name) {
  this.name = name;
}

Animal.prototype.eat = function() {
  console.log(`${this.name} is eating`);
};

function Dog(name, breed) {
  Animal.call(this, name);
  this.breed = breed;
}

// Set up prototype chain
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function() {
  console.log(`${this.name} is barking`);
};

const myDog = new Dog("Buddy", "Golden Retriever");
myDog.eat();   // ✅ Found in Animal.prototype
myDog.bark();  // ✅ Found in Dog.prototype

**Prototype chain visualization:**

myDog → Dog.prototype → Animal.prototype → Object.prototype → null

---

## 10. Closures

**Question:** What are closures and why are they useful?

**Answer:**

A closure is a function that has access to variables from its outer (enclosing) scope, even after that outer function has finished executing. This happens because functions form closures around the data they need to work with.

function makeCounter() {
  let count = 0;
  
  return function() {
    count++;
    return count;
  };
}

const counter = makeCounter();
console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3

**Why closures are useful:**

1. **Data Privacy** - Encapsulate private variables
function createBankAccount(initialBalance) {
  let balance = initialBalance;
  
  return {
    deposit: function(amount) {
      balance += amount;
      return balance;
    },
    withdraw: function(amount) {
      balance -= amount;
      return balance;
    },
    getBalance: function() {
      return balance;
    }
  };
}

const account = createBankAccount(1000);
account.deposit(500);
console.log(account.getBalance()); // 1500

2. **Function Factories**
function multiplier(factor) {
  return function(number) {
    return number * factor;
  };
}

const double = multiplier(2);
const triple = multiplier(3);
console.log(double(5)); // 10
console.log(triple(5)); // 15

---

## 11. Pass by Reference vs Pass by Value

**Question:** How does JavaScript pass variables to functions?

**Answer:**

JavaScript passes **primitives by value** and **objects by reference**, but with a twist.

### Pass by Value (Primitives)
function change(x) {
  x = 100;
}

let num = 5;
change(num);
console.log(num); // 5 (unchanged)

The function receives a **copy** of the value. Changes don't affect the original variable.

### Pass by Reference (Objects)
function changeObject(obj) {
  obj.name = "Modified";
}

let person = { name: "John" };
changeObject(person);
console.log(person.name); // "Modified" (changed)

The function receives a reference to the same object. Changes affect the original.

### Important: Reassigning the Reference
function reassign(obj) {
  obj = { name: "New Object" }; // This doesn't affect original
}

let person = { name: "John" };
reassign(person);
console.log(person.name); // "John" (unchanged)

**Summary:**
- Primitives: Changes inside functions don't affect outside
- Objects: Property changes affect the original, but reassignment doesn't

---

## 12. Currying in JS

**Question:** What is currying and how is it implemented?

**Answer:**

Currying is a technique of translating a function that takes multiple arguments into a sequence of functions, each taking a single argument. It transforms `f(a,b,c)` into `f(a)(b)(c)`.

// Normal function
function add(a, b, c) {
  return a + b + c;
}
console.log(add(1, 2, 3)); // 6

// Curried version
function curriedAdd(a) {
  return function(b) {
    return function(c) {
      return a + b + c;
    };
  };
}
console.log(curriedAdd(1)(2)(3)); // 6

**Generic Currying Function:**

function curry(func) {
  return function curried(...args) {
    if (args.length >= func.length) {
      return func.apply(this, args);
    } else {
      return function(...nextArgs) {
        return curried.apply(this, args.concat(nextArgs));
      };
    }
  };
}

const curriedAdd = curry((a, b, c) => a + b + c);
console.log(curriedAdd(1)(2)(3)); // 6
console.log(curriedAdd(1, 2)(3)); // 6
console.log(curriedAdd(1)(2, 3)); // 6

**Benefits:**
- Partial application - create specialized functions
- Function reusability
- Cleaner, more functional code

---

## 13. Infinite Currying Problem

**Question:** What is the infinite currying problem and how do you solve it?

**Answer:**

Infinite currying is when a curried function can accept infinite arguments, allowing you to call it as many times as needed before getting the result.

function infiniteCurry(a) {
  return function(b) {
    if (b === undefined) {
      return a;
    }
    a += b;
    return infiniteCurry(a);
  };
}

console.log(infiniteCurry(5)(2)(3)(4)()); // 14
console.log(infiniteCurry(10)(5)(3)); // Needs () to terminate

**Using valueOf or toString:**

function infiniteCurry(a) {
  function inner(b) {
    a += b;
    return inner;
  }
  
  inner.valueOf = function() {
    return a;
  };
  
  inner.toString = function() {
    return a;
  };
  
  return inner;
}

console.log(infiniteCurry(5)(2)(3)(4) + 0); // 14
console.log(String(infiniteCurry(5)(2)(3))); // "10"

**Key difference:** Infinite currying doesn't require the final `()` call when using valueOf/toString tricks.

---

## 14. Memoization in JS

**Question:** What is memoization and how does it improve performance?

**Answer:**

Memoization is an optimization technique where you cache the results of expensive function calls and return the cached result when the same inputs occur again.

// Without memoization
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

console.log(fibonacci(40)); // Slow - many repeated calculations

**With Memoization:**

function memoize(func) {
  const cache = {};
  
  return function(...args) {
    const key = JSON.stringify(args);
    
    if (key in cache) {
      console.log(`Returning cached result for ${key}`);
      return cache[key];
    }
    
    const result = func.apply(this, args);
    cache[key] = result;
    return result;
  };
}

const fibonacci = memoize(function(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
});

console.log(fibonacci(40)); // Fast - uses cached results

**Real-world example:**

const expensiveAPI = async (userId) => {
  const response = await fetch(`/api/user/${userId}`);
  return response.json();
};

const memoizedAPI = memoize(expensiveAPI);
await memoizedAPI(1); // Calls API
await memoizedAPI(1); // Returns cached result

---

## 15. Rest Parameter

**Question:** What are rest parameters and how do you use them?

**Answer:**

Rest parameters (`...`) allow a function to accept an indefinite number of arguments as an array. They must be the last parameter in the function definition.

function sum(...numbers) {
  return numbers.reduce((a, b) => a + b, 0);
}

console.log(sum(1, 2, 3, 4, 5)); // 15
console.log(sum(10, 20)); // 30

**With other parameters:**

function greet(greeting, ...names) {
  names.forEach(name => {
    console.log(`${greeting}, ${name}!`);
  });
}

greet("Hello", "Alice", "Bob", "Charlie");
// Output:
// Hello, Alice!
// Hello, Bob!
// Hello, Charlie!

**Collecting remaining arguments:**

function logInfo(a, b, ...rest) {
  console.log(`a: ${a}`);
  console.log(`b: ${b}`);
  console.log(`rest:`, rest);
}

logInfo(1, 2, 3, 4, 5);
// a: 1
// b: 2
// rest: [3, 4, 5]

**Key points:**
- Can only be one rest parameter per function
- Must be the last parameter
- Creates an actual array (unlike `arguments` object)

---

## 16. Spread Operators

**Question:** What are spread operators and what are their use cases?

**Answer:**

Spread operators (`...`) allow an iterable (array, string, or object) to be expanded in places where zero or more elements are expected.

**Spreading Arrays:**

const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];

const combined = [...arr1, ...arr2];
console.log(combined); // [1, 2, 3, 4, 5, 6]

const copy = [...arr1];
console.log(copy); // [1, 2, 3] - shallow copy

**Spreading Objects:**

const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };

const merged = { ...obj1, ...obj2 };
console.log(merged); // { a: 1, b: 2, c: 3, d: 4 }

// Overriding properties
const updated = { ...obj1, b: 20 };
console.log(updated); // { a: 1, b: 20 }

**Spreading Strings:**

const str = "Hello";
const chars = [...str];
console.log(chars); // ['H', 'e', 'l', 'l', 'o']

**Function Arguments:**

function sum(a, b, c) {
  return a + b + c;
}

const numbers = [1, 2, 3];
console.log(sum(...numbers)); // 6

**Difference from Rest Parameters:**
- Rest (`...`): **Collects** arguments into an array
- Spread (`...`): **Expands** an array/object into individual elements

---

## 17. How Many Ways Can You Create an Object in JS?

**Question:** What are all the methods to create objects in JavaScript?

**Answer:**

### 1. Object Literal
const obj = { name: "John", age: 30 };

### 2. Constructor Function
function Person(name, age) {
  this.name = name;
  this.age = age;
}

const person = new Person("John", 30);

### 3. Object.create()
const proto = { greet: () => console.log("Hello") };
const obj = Object.create(proto);
obj.name = "John";

### 4. Class Syntax (ES6)
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
}

const person = new Person("John", 30);

### 5. Object.assign()
const template = { name: "", age: 0 };
const obj = Object.assign({}, template, { name: "John", age: 30 });

### 6. Singleton Pattern
const singleton = {
  name: "John",
  method: function() {}
};

### 7. Factory Function
function createPerson(name, age) {
  return {
    name,
    age,
    greet() {
      console.log(`Hello, I'm ${this.name}`);
    }
  };
}

const person = createPerson("John", 30);

### 8. Using new Object()
const obj = new Object();
obj.name = "John";
obj.age = 30;

---

## 18. Generator Functions in JS

**Question:** What are generator functions and how do they work?

**Answer:**

Generator functions are special functions that can be paused and resumed. They use the `function*` syntax and `yield` keyword to control execution.

function* simpleGenerator() {
  yield 1;
  yield 2;
  yield 3;
}

const gen = simpleGenerator();
console.log(gen.next()); // { value: 1, done: false }
console.log(gen.next()); // { value: 2, done: false }
console.log(gen.next()); // { value: 3, done: false }
console.log(gen.next()); // { value: undefined, done: true }

**Iterating with for...of:**

for (const value of simpleGenerator()) {
  console.log(value); // 1, 2, 3
}

**Generator with input:**

function* inputGenerator() {
  const x = yield "Enter a number";
  const y = yield `You entered: ${x}`;
  console.log(`Sum: ${x + y}`);
}

const gen = inputGenerator();
console.log(gen.next());        // { value: "Enter a number", done: false }
console.log(gen.next(5));       // { value: "You entered: 5", done: false }
console.log(gen.next(10));      // Sum: 15, { value: undefined, done: true }

**Use Cases:**
- Lazy evaluation
- Infinite sequences
- Memory-efficient iteration
- Asynchronous programming patterns

---

## 19. JavaScript - Single Threaded Language

**Question:** What does it mean that JavaScript is single-threaded?

**Answer:**

JavaScript is single-threaded, meaning it can execute only one piece of code at a time. It has a single call stack and processes code sequentially.

console.log("Start");

setTimeout(() => {
  console.log("Timeout");
}, 0);

console.log("End");

// Output:
// Start
// End
// Timeout

**Why this order?**

1. `console.log("Start")` - executes immediately
2. `setTimeout()` - schedules callback (goes to Web API)
3. `console.log("End")` - executes immediately
4. Call stack empty, so callback from setTimeout runs

**Despite being single-threaded, JavaScript handles asynchronous operations through:**
- **Event Loop** - Monitors call stack and callback queue
- **Callback Queue** - Stores callbacks from Web APIs
- **Web APIs** - Handle timers, HTTP requests, DOM events (managed by browser)

// Demonstrates single-threaded nature
console.log("1");

Promise.resolve().then(() => console.log("2")); // Microtask

setTimeout(() => console.log("3"), 0); // Macrotask

console.log("4");

// Output: 1, 4, 2, 3

---

## 20. Callbacks - Why We Need Them

**Question:** What are callbacks and why are they necessary?

**Answer:**

A callback is a function passed as an argument to another function, to be executed after some operation has been performed.

**Why we need callbacks:**
- Handle asynchronous operations (timers, API calls, file reads)
- Execute code after an event occurs
- Maintain order of execution in async scenarios

// Without callbacks - we can't know when operation is done
setTimeout(() => {
  console.log("Operation complete");
}, 1000);

// With callbacks
function fetchData(callback) {
  setTimeout(() => {
    const data = { id: 1, name: "John" };
    callback(data);
  }, 1000);
}

fetchData((data) => {
  console.log("Data received:", data);
});

**Array callbacks:**

const numbers = [1, 2, 3, 4, 5];

// map uses callbacks
const doubled = numbers.map((num) => num * 2);

// forEach uses callbacks
numbers.forEach((num) => {
  console.log(num);
});

// filter uses callbacks
const evens = numbers.filter((num) => num % 2 === 0);

**Event callbacks:**

const button = document.querySelector("button");

button.addEventListener("click", () => {
  console.log("Button clicked!");
});

---

## 21. Event Loop

**Question:** How does the event loop work in JavaScript?

**Answer:**

The event loop is the mechanism that allows JavaScript to perform non-blocking operations despite being single-threaded. It continuously checks if the call stack is empty and moves tasks from the queue to the stack.

**Event Loop Process:**

1. Execute all code in the call stack
2. When stack is empty, check microtask queue
3. Execute all microtasks
4. Check macrotask queue and execute one macrotask
5. Check if render is needed
6. Repeat from step 2

console.log("Start"); // Call stack

setTimeout(() => {
  console.log("Timeout"); // Macrotask queue
}, 0);

Promise.resolve().then(() => {
  console.log("Promise"); // Microtask queue
});

console.log("End"); // Call stack

// Output:
// Start
// End
// Promise
// Timeout

**Visual representation:**

┌─────────────────┐
│   Call Stack    │
└─────────────────┘
         ↑
         │
    ┌────┴────┐
    │          │
    ↓          ↓
┌─────────┐ ┌──────────┐
│Microtask│ │Macrotask │
│ Queue   │ │ Queue    │
└─────────┘ └──────────┘

---

## 22. Callback Queue

**Question:** What is the callback queue and what does it store?

**Answer:**

The callback queue (also called macrotask queue or task queue) stores callbacks from asynchronous operations like timers, HTTP requests, and DOM events.

**Operations that go to callback queue:**
- `setTimeout()`
- `setInterval()`
- `setImmediate()` (Node.js)
- DOM events
- I/O operations
- `requestAnimationFrame()`

// These go to callback queue
setTimeout(() => console.log("Timeout"), 0);

fetch('url')
  .then(response => response.json())
  .then(data => console.log(data)); // Actually goes to microtask queue

document.addEventListener('click', () => {
  console.log("Click"); // Goes to callback queue
});

requestAnimationFrame(() => {
  console.log("Frame"); // Goes to callback queue
});

**Queue processing:**

The event loop processes **one** callback from the macrotask queue, then processes all microtasks, then repeats.

console.log("Start");

setTimeout(() => console.log("Timeout 1"), 0);
setTimeout(() => console.log("Timeout 2"), 0);

Promise.resolve()
  .then(() => console.log("Promise 1"))
  .then(() => console.log("Promise 2"));

console.log("End");

// Output:
// Start
// End
// Promise 1
// Promise 2
// Timeout 1
// Timeout 2

---

## 23. Microtask Queue

**Question:** What is the microtask queue and how does it differ from the callback queue?

**Answer:**

The microtask queue stores tasks with higher priority than macrotasks. It executes all queued microtasks before moving to the next macrotask.

**Operations that go to microtask queue:**
- `Promise.then()`, `Promise.catch()`, `Promise.finally()`
- `MutationObserver`
- `queueMicrotask()`
- `async/await` (under the hood uses Promises)

console.log("Script start");

setTimeout(() => {
  console.log("setTimeout");
}, 0);

Promise.resolve()
  .then(() => {
    console.log("Promise 1");
  })
  .then(() => {
    console.log("Promise 2");
  });

console.log("Script end");

// Output:
// Script start
// Script end
// Promise 1
// Promise 2
// setTimeout

**Key difference:**

// Microtasks execute before macrotasks
console.log("1");

setTimeout(() => console.log("2"), 0); // Macrotask

Promise.resolve().then(() => console.log("3")); // Microtask

console.log("4");

// Output: 1, 4, 3, 2

**Priority hierarchy:**

1. Synchronous code (call stack)
2. Microtasks (all of them)
3. Macrotasks (one at a time)

---

## 24. Promises

**Question:** What are Promises and how do you use them?

**Answer:**

A Promise is an object representing the eventual completion (or failure) of an asynchronous operation and its resulting value. It has three states: pending, fulfilled, or rejected.

**States:**
- **Pending:** Initial state, operation hasn't completed
- **Fulfilled:** Operation completed successfully
- **Rejected:** Operation failed

const promise = new Promise((resolve, reject) => {
  const success = true;
  
  if (success) {
    resolve("Operation successful!");
  } else {
    reject("Operation failed!");
  }
});

promise
  .then(result => console.log(result))
  .catch(error => console.log(error));

**Chaining promises:**

fetch('/user/1')
  .then(response => response.json())
  .then(user => {
    console.log(user);
    return fetch(`/posts/${user.id}`);
  })
  .then(response => response.json())
  .then(posts => console.log(posts))
  .catch(error => console.log("Error:", error));

**Promise utility methods:**

// Promise.all - all must resolve
Promise.all([promise1, promise2, promise3])
  .then(results => console.log(results));

// Promise.race - first to settle wins
Promise.race([promise1, promise2])
  .then(result => console.log(result));

// Promise.allSettled - wait for all to settle
Promise.allSettled([promise1, promise2])
  .then(results => console.log(results));

// Promise.any - first to resolve wins
Promise.any([promise1, promise2])
  .then(result => console.log(result));

---

## 25. Event Propagation

**Question:** What is event propagation?

**Answer:**

Event propagation is the mechanism that defines how events flow through the DOM tree. There are three phases:

1. **Capture Phase** - Event travels from root down to target
2. **Target Phase** - Event reaches the target element
3. **Bubble Phase** - Event travels from target back up to root

// By default, events use bubble phase
element.addEventListener("click", handler); // Bubble phase (default)
element.addEventListener("click", handler, true); // Capture phase
element.addEventListener("click", handler, { capture: false }); // Bubble

**HTML structure:**

<div id="grandparent">
  <div id="parent">
    <button id="button">Click me</button>
  </div>
</div>

---

## 26. Event Bubbling

**Question:** What is event bubbling and how does it work?

**Answer:**

Event bubbling is when an event starts at the target element and then "bubbles up" through its ancestors in the DOM tree.

const button = document.getElementById("button");
const parent = document.getElementById("parent");
const grandparent = document.getElementById("grandparent");

// Bubble phase (default, third parameter is false or omitted)
button.addEventListener("click", () => {
  console.log("Button clicked");
});

parent.addEventListener("click", () => {
  console.log("Parent clicked"); // This also fires!
});

grandparent.addEventListener("click", () => {
  console.log("Grandparent clicked"); // This also fires!
});

// When button is clicked:
// Output:
// Button clicked
// Parent clicked
// Grandparent clicked

**Key point:** The event "bubbles" up the DOM tree, triggering handlers on ancestor elements.

---

## 27. Event Capturing

**Question:** What is event capturing and how does it differ from bubbling?

**Answer:**

Event capturing is the first phase of event propagation where the event travels from the document root down to the target element. It's the opposite of bubbling.

const button = document.getElementById("button");
const parent = document.getElementById("parent");
const grandparent = document.getElementById("grandparent");

// Capture phase (third parameter is true)
grandparent.addEventListener("click", () => {
  console.log("Grandparent (capture)");
}, true);

parent.addEventListener("click", () => {
  console.log("Parent (capture)");
}, true);

button.addEventListener("click", () => {
  console.log("Button (capture)");
}, true);

// When button is clicked:
// Output:
// Grandparent (capture)
// Parent (capture)
// Button (capture)

**Capture vs Bubble:**

const element = document.getElementById("element");

// Capture phase
element.addEventListener("click", () => {
  console.log("Capturing");
}, true);

// Bubble phase
element.addEventListener("click", () => {
  console.log("Bubbling");
}, false); // or omit the third parameter

// Output when clicked:
// Capturing
// Bubbling

---

## 28. Event Stop Propagation

**Question:** How do you stop event propagation?

**Answer:**

You can stop event propagation using `stopPropagation()` (prevents bubbling/capturing) or `stopImmediatePropagation()` (also prevents other handlers on same element).

const button = document.getElementById("button");
const parent = document.getElementById("parent");

button.addEventListener("click", (event) => {
  console.log("Button clicked");
  event.stopPropagation(); // Prevents bubbling
});

parent.addEventListener("click", () => {
  console.log("Parent clicked"); // Won't execute
});

// When button is clicked:
// Output: Button clicked

**stopImmediatePropagation():**

const button = document.getElementById("button");

button.addEventListener("click", (event) => {
  console.log("Handler 1");
  event.stopImmediatePropagation();
});

button.addEventListener("click", () => {
  console.log("Handler 2"); // Won't execute
});

// Output: Handler 1

**preventDefault() - different purpose:**

// preventDefault stops default browser behavior
const form = document.querySelector("form");

form.addEventListener("submit", (event) => {
  event.preventDefault(); // Stops form submission
  console.log("Form submission prevented");
});

---

## 29. Event Delegation

**Question:** What is event delegation and why is it useful?

**Answer:**

Event delegation is a pattern where instead of attaching event listeners to individual elements, you attach a single listener to a parent element and use event.target to identify which child was clicked.

// Without delegation - attach to each item
const items = document.querySelectorAll(".item");
items.forEach(item => {
  item.addEventListener("click", () => {
    console.log("Item clicked");
  });
});

// With delegation - attach to parent
const list = document.getElementById("list");
list.addEventListener("click", (event) => {
  if (event.target.matches(".item")) {
    console.log("Item clicked");
  }
});

**Benefits:**
- Better performance - one listener instead of many
- Works with dynamically added elements
- Cleaner code

// Dynamically added elements
const list = document.getElementById("list");

// Without delegation, this wouldn't work:
// document.querySelectorAll(".item").forEach(item => {
//   item.addEventListener("click", handler);
// });

// With delegation, new items automatically work:
list.addEventListener("click", (event) => {
  if (event.target.matches(".item")) {
    console.log("Item:", event.target.textContent);
  }
});

// Add new item
const newItem = document.createElement("div");
newItem.className = "item";
newItem.textContent = "New item";
list.appendChild(newItem);

// The new item responds to clicks without explicit listener

---

## 30. Type Coercion vs Conversion in JS

**Question:** What's the difference between type coercion and type conversion?

**Answer:**

### Type Conversion
Explicit conversion using functions or constructors.

// String conversion
String(123);        // "123"
String(true);       // "true"
(123).toString();    // "123"

// Number conversion
Number("123");      // 123
Number(true);       // 1
parseInt("123");    // 123

// Boolean conversion
Boolean(0);         // false
Boolean(1);         // true
Boolean("");        // false
Boolean("hello");   // true

### Type Coercion
Implicit conversion that JavaScript performs automatically.

// String coercion
"5" + 3;            // "53" (number coerced to string)
1 + "2" + 3;        // "123"

// Numeric coercion
"10" - 3;           // 7 (string coerced to number)
"10" * 2;           // 20
"10" / 2;           // 5

// Boolean coercion
if ("hello") {      // "hello" coerced to true
  console.log("Truthy");
}

// Comparison coercion
0 == false;         // true (both coerced to same value)
"5" == 5;           // true (string coerced to number)

**Key difference:**

// Conversion (explicit)
Number("123");      // Developer decides

// Coercion (implicit)
"123" + 0;          // JavaScript decides

**Avoid coercion with strict comparison:**

0 == false;         // true (coercion happens)
0 === false;        // false (no coercion, different types)

"5" == 5;           // true (coercion happens)
"5" === 5;          // false (no coercion)

---

## 31. Throttle

**Question:** What is throttling and how do you implement it?

**Answer:**

Throttling is a technique that limits how often a function can run. It ensures the function runs at most once per specified time interval.

**Use cases:**
- Resize events
- Scroll events
- Mouse move events

// Basic throttle implementation
function throttle(func, limit) {
  let inThrottle;
  
  return function(...args) {
    if (!inThrottle) {
      func.apply(this, args);
      inThrottle = true;
      setTimeout(() => inThrottle = false, limit);
    }
  };
}

// Usage
const handleScroll = throttle(() => {
  console.log("Scroll event fired");
}, 1000);

window.addEventListener("scroll", handleScroll);

**Advanced throttle:**

function throttle(func, limit) {
  let lastFunc;
  let lastRan;
  
  return function(...args) {
    const now = Date.now();
    
    if (!lastRan) {
      func.apply(this, args);
      lastRan = now;
    } else {
      clearTimeout(lastFunc);
      lastFunc = setTimeout(() => {
        if (now - lastRan >= limit) {
          func.apply(this, args);
          lastRan = now;
        }
      }, limit - (now - lastRan));
    }
  };
}

---

## 32. Debounce

**Question:** What is debouncing and how do you implement it?

**Answer:**

Debouncing is a technique that delays function execution until a specified time has passed since the last time it was called. It's commonly used for search inputs, form validation, and window resize.

// Basic debounce implementation
function debounce(func, delay) {
  let timeoutId;
  
  return function(...args) {
    clearTimeout(timeoutId);
    
    timeoutId = setTimeout(() => {
      func.apply(this, args);
    }, delay);
  };
}

// Usage
const handleSearch = debounce((query) => {
  console.log("Searching for:", query);
  // API call here
}, 500);

const searchInput = document.querySelector("#search");
searchInput.addEventListener("input", (e) => {
  handleSearch(e.target.value);
});

**Throttle vs Debounce:**

// Throttle - execute every X milliseconds
const throttledScroll = throttle(() => {
  console.log("Scroll");
}, 1000); // Fires every 1 second while scrolling

// Debounce - execute X milliseconds after last event
const debouncedSearch = debounce((query) => {
  console.log("Search:", query);
}, 500); // Fires 500ms after user stops typing

---

## 33. How JavaScript Parses and Compiles Your Code (Step by Step)

**Question:** What are the steps JavaScript goes through to parse, compile, and execute code?

**Answer:**

JavaScript uses a process called "Just-In-Time" (JIT) compilation. Here's how it works:

### Step 1: Parsing
- Source code is read character by character
- Lexer breaks it into tokens (keywords, identifiers, operators)
- Parser builds an Abstract Syntax Tree (AST) from tokens

// Code to parse
let x = 5;

// Tokens:
// Keyword: let
// Identifier: x
// Operator: =
// Number: 5

### Step 2: Compilation
- AST is compiled into intermediate bytecode
- Optimizations are applied based on usage patterns
- The code is converted to machine code

### Step 3: Execution
- Machine code is executed by the CPU
- Variables are allocated memory
- Functions are invoked and return values

### Step 4: Optimization
- Hot code (frequently executed) is recompiled with optimizations
- Inline caching improves property access
- Type information helps optimize operations

// This function improves with time
function add(a, b) {
  return a + b;
}

add(1, 2);      // First call - slower, being analyzed
add(3, 4);      // Gets optimized for number addition
add(5, 6);      // Highly optimized version runs
add("5", "6");  // Optimization may be invalidated, recompile

**Visual representation:**

Source Code
    ↓
Lexer (Tokenization)
    ↓
Parser (Build AST)
    ↓
Compilation (to bytecode/machine code)
    ↓
Execution (by CPU)
    ↓
Profiling & Optimization
    ↓
Re-compilation (if needed)

---

## 34. Infinite Microtask Loop - How to Handle

**Question:** If a microtask continuously puts its return function in the microtask queue infinitely, how do you handle this?

**Answer:**

An infinite microtask loop occurs when a microtask schedules itself or another microtask indefinitely, blocking all other tasks.

// This creates an infinite microtask loop
function infiniteLoop() {
  Promise.resolve().then(infiniteLoop);
}

infiniteLoop();

// Nothing else will ever execute - browser freezes!

**Ways to handle this:**

### 1. Add a Counter/Break Condition
let count = 0;
const MAX_ITERATIONS = 5;

function controlledLoop() {
  if (count++ < MAX_ITERATIONS) {
    Promise.resolve().then(controlledLoop);
  } else {
    console.log("Loop complete");
  }
}

controlledLoop();

### 2. Use setTimeout to Break Chain
function saferLoop(data) {
  if (data.length > 0) {
    const item = data.pop();
    console.log(item);
    
    // Use setTimeout to move to macrotask queue
    setTimeout(() => saferLoop(data), 0);
  }
}

saferLoop([1, 2, 3, 4, 5]);

### 3. Batch Process with Limits
function processWithLimit(items, callback, batchSize = 10) {
  let processed = 0;
  
  function processBatch() {
    for (let i = 0; i < batchSize && processed < items.length; i++) {
      callback(items[processed++]);
    }
    
    if (processed < items.length) {
      Promise.resolve().then(processBatch);
    }
  }
  
  processBatch();
}

processWithLimit([...Array(100).keys()], (item) => {
  console.log("Processing:", item);
});

### 4. Use RequestAnimationFrame
function animationFrameLoop(data) {
  if (data.length > 0) {
    const item = data.pop();
    console.log(item);
    
    requestAnimationFrame(() => animationFrameLoop(data));
  }
}

animationFrameLoop([1, 2, 3, 4, 5]);

---

## 35. First Class Functions in JS

**Question:** What are first-class functions?

**Answer:**

First-class functions are functions that are treated as values. They can be:
- Assigned to variables
- Passed as arguments
- Returned from other functions
- Stored in data structures

// Assign to variable
const greet = function(name) {
  return `Hello, ${name}`;
};

console.log(greet("John")); // Hello, John

**Passed as arguments:**

function executeFunction(func, arg) {
  return func(arg);
}

const greet = (name) => `Hello, ${name}`;
console.log(executeFunction(greet, "John")); // Hello, John

**Returned from functions:**

function createMultiplier(factor) {
  return function(number) {
    return number * factor;
  };
}

const double = createMultiplier(2);
console.log(double(5)); // 10

**Stored in data structures:**

const functions = [
  (x) => x * 2,
  (x) => x + 10,
  (x) => x ** 2
];

functions.forEach((func, index) => {
  console.log(`Function ${index}:`, func(5));
});

---

## 36. Immediately Invoked Function Expression (IIFE)

**Question:** What is an IIFE and why is it useful?

**Answer:**

An Immediately Invoked Function Expression (IIFE) is a function that is executed immediately after it's defined. It's often used to create a new scope and avoid polluting the global namespace.

// Basic IIFE
(function() {
  console.log("This runs immediately");
})();

// With arguments
(function(name) {
  console.log(`Hello, ${name}`);
})("John");

// Arrow function IIFE
(() => {
  console.log("Arrow function IIFE");
})();

**Creating private scope:**

// Without IIFE - variable is global
var counter = 0;
var incrementCounter = () => ++counter;

// With IIFE - variable is private
const Counter = (() => {
  let count = 0; // Private variable
  
  return {
    increment: () => ++count,
    decrement: () => --count,
    getCount: () => count
  };
})();

console.log(Counter.increment()); // 1
console.log(Counter.increment()); // 2
console.log(Counter.getCount());  // 2
// console.log(count); // ReferenceError - count is private

**Module pattern with IIFE:**

const Calculator = (() => {
  return {
    add: (a, b) => a + b,
    subtract: (a, b) => a - b,
    multiply: (a, b) => a * b,
    divide: (a, b) => a / b
  };
})();

console.log(Calculator.add(10, 5)); // 15

---

## 37. Call, Apply and Bind - Why We Use Them

**Question:** What are call, apply, and bind methods and when do you use them?

**Answer:**

These methods allow you to control the `this` context when calling functions.

### call()
Invokes a function with a specific `this` value and arguments passed individually.

function introduce(greeting) {
  console.log(`${greeting}, I'm ${this.name}`);
}

const person = { name: "John" };

introduce.call(person, "Hi"); // Hi, I'm John

### apply()
Same as `call()` but arguments are passed as an array.

function introduce(greeting, age) {
  console.log(`${greeting}, I'm ${this.name} and I'm ${age}`);
}

const person = { name: "John" };

introduce.apply(person, ["Hello", 30]); // Hello, I'm John and I'm 30

### bind()
Returns a new function with `this` permanently set to the provided value.

function introduce(greeting) {
  console.log(`${greeting}, I'm ${this.name}`);
}

const person = { name: "John" };
const greetJohn = introduce.bind(person);

greetJohn("Hi"); // Hi, I'm John
greetJohn("Hey"); // Hey, I'm John

**Real-world examples:**

// Using call for inheritance
function Animal(name) {
  this.name = name;
}

function Dog(name, breed) {
  Animal.call(this, name);
  this.breed = breed;
}

const dog = new Dog("Buddy", "Golden");
console.log(dog.name); // Buddy

// Using bind for event listeners
class Button {
  constructor() {
    this.count = 0;
  }
  
  handleClick() {
    this.count++;
    console.log(this.count);
  }
}

const btn = new Button();
document.addEventListener("click", btn.handleClick.bind(btn));

---

## 38. MapLimit (Concurrent Operations with Limit)

**Question:** What is MapLimit and how do you implement it?

**Answer:**

MapLimit processes an array with a function that limits concurrent operations. It's useful when you need to control how many async operations run simultaneously.

// Implementation
async function mapLimit(array, limit, iteratee) {
  const results = [];
  const executing = [];
  
  for (const [index, item] of array.entries()) {
    const promise = Promise.resolve().then(() =>
      iteratee(item, index)
    );
    
    results[index] = promise;
    
    if (array.length >= limit) {
      executing.push(
        promise.then(() =>
          executing.splice(executing.indexOf(promise), 1)
        )
      );
      
      if (executing.length >= limit) {
        await Promise.race(executing);
      }
    }
  }
  
  return Promise.all(results);
}

// Usage
const urls = ['url1', 'url2', 'url3', 'url4', 'url5'];

mapLimit(urls, 2, async (url) => {
  const response = await fetch(url);
  return response.json();
}).then(results => {
  console.log(results);
});

**Simpler implementation:**

async function mapLimit(array, limit, iteratee) {
  const result = [];
  
  for (let i = 0; i < array.length; i += limit) {
    const chunk = array.slice(i, i + limit);
    const chunkResults = await Promise.all(
      chunk.map((item, index) => iteratee(item, i + index))
    );
    result.push(...chunkResults);
  }
  
  return result;
}

---

## 39. Async and Await

**Question:** What are async and await, and how do they simplify asynchronous code?

**Answer:**

`async` and `await` provide syntactic sugar for working with Promises, making asynchronous code look and behave more like synchronous code.

**async function:**
- Returns a Promise
- Allows use of `await` inside

async function fetchUser() {
  // This function always returns a Promise
  return { id: 1, name: "John" };
}

fetchUser().then(user => console.log(user));

**await:**
- Can only be used inside async functions
- Pauses execution until Promise settles
- Returns the resolved value

async function getUser() {
  const response = await fetch('/user/1');
  const user = await response.json();
  console.log(user);
}

getUser();

**Error handling with try/catch:**

async function getUser() {
  try {
    const response = await fetch('/user/1');
    const user = await response.json();
    console.log(user);
  } catch (error) {
    console.log("Error:", error.message);
  } finally {
    console.log("Request complete");
  }
}

getUser();

**Parallel operations:**

// Sequential - takes 2+ seconds
async function sequential() {
  const user = await fetch('/user/1');
  const posts = await fetch('/posts/1');
  return { user, posts };
}

// Parallel - takes 1 second
async function parallel() {
  const [user, posts] = await Promise.all([
    fetch('/user/1'),
    fetch('/posts/1')
  ]);
  return { user, posts };
}

---

## 40. Then and Catch

**Question:** How do .then() and .catch() work with Promises?

**Answer:**

`.then()` handles fulfilled Promises, and `.catch()` handles rejected Promises.

### .then()
Executes when a Promise is fulfilled, receives the resolved value.

Promise.resolve(42)
  .then(value => {
    console.log(value); // 42
    return value * 2;
  })
  .then(value => {
    console.log(value); // 84
  });

### .catch()
Executes when a Promise is rejected, receives the error.

Promise.reject(new Error("Something went wrong"))
  .catch(error => {
    console.log("Error:", error.message);
  });

**Chaining:**

fetch('/user/1')
  .then(response => response.json())
  .then(user => {
    console.log("User:", user);
    return fetch(`/posts/${user.id}`);
  })
  .then(response => response.json())
  .then(posts => console.log("Posts:", posts))
  .catch(error => console.log("Error:", error));

**Multiple handlers:**

const promise = Promise.resolve(42);

promise.then(value => console.log("Handler 1:", value));
promise.then(value => console.log("Handler 2:", value));

// Both handlers execute

**.finally():**

fetch('/data')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.log(error))
  .finally(() => console.log("Request complete")); // Always executes

---

## 41. Variable Shadowing

**Question:** What is variable shadowing and why might it be problematic?

**Answer:**

Variable shadowing occurs when a variable declared in an inner scope has the same name as a variable in an outer scope, effectively "hiding" the outer variable.

let name = "Global";

{
  let name = "Block"; // Shadows global name
  console.log(name); // "Block"
}

console.log(name); // "Global"

**Function shadowing:**

let count = 10; // Global

function example() {
  let count = 5; // Shadows global
  console.log(count); // 5
}

example();
console.log(count); // 10

**Why it's problematic:**

let user = "John";

function process() {
  let user = "Jane"; // Unintentional shadowing
  saveUser(user); // Saves wrong user!
}

// Harder to debug - variables with same name in different scopes

**Avoiding shadowing:**

// Use descriptive names
let globalConfig = {};

function setupConfig() {
  let localConfig = {}; // Clear it's different
  return localConfig;
}

// Or use const
const config = {};

{
  const CONFIG = {}; // Obviously different
}

---

## 42. What Does 'static' Mean in a JavaScript Class?

**Question:** What are static methods and properties in classes?

**Answer:**

Static methods and properties belong to the class itself, not to instances. They're called on the class, not on objects.

**Static methods:**

class Utils {
  static add(a, b) {
    return a + b;
  }
  
  static greet(name) {
    return `Hello, ${name}`;
  }
}

console.log(Utils.add(5, 3)); // 8
console.log(Utils.greet("John")); // Hello, John

// Can't call on instance
const utils = new Utils();
utils.add(5, 3); // ❌ TypeError

**Static properties:**

class Database {
  static connection = null;
  static instances = 0;
  
  constructor() {
    Database.instances++;
  }
  
  static connect(url) {
    Database.connection = url;
  }
}

Database.connect("mongodb://localhost");
console.log(Database.connection); // "mongodb://localhost"

new Database();
console.log(Database.instances); // 1

**Common use cases:**

class Math_ {
  static PI = 3.14159;
  static E = 2.71828;
  
  static factorial(n) {
    if (n <= 1) return 1;
    return n * this.factorial(n - 1);
  }
}

console.log(Math_.PI); // 3.14159
console.log(Math_.factorial(5)); // 120

---

## 43. Undefined vs Not-Defined vs Null

**Question:** What's the difference between undefined, not-defined, and null?

**Answer:**

### Undefined
A variable that has been declared but not assigned a value.

let x;
console.log(x); // undefined

function noReturn() {}
console.log(noReturn()); // undefined

function testParam(param) {
  console.log(param); // undefined if not provided
}
testParam();

### Not-Defined
A variable that has never been declared. Accessing it throws a ReferenceError.

console.log(y); // ❌ ReferenceError: y is not defined
// y was never declared

// In strict mode
"use strict";
z = 5; // ❌ ReferenceError: z is not defined

### Null
An explicit assignment indicating "no value" or "empty".

let person = null; // Intentionally empty

if (person === null) {
  console.log("Person is null");
}

**Comparison:**

let x; // undefined
let y = null; // explicitly null
let z = {}; // defined

console.log(x === undefined); // true
console.log(y === null);      // true
console.log(z === undefined); // false

// undefined == null (true - loose equality)
// undefined === null (false - strict equality)

**Checking for undefined:**

// ❌ Risky
if (variable === undefined) {}

// ✅ Better
if (typeof variable === "undefined") {}

// ✅ Or use optional chaining
console.log(obj?.property?.nested);

---

## 44. Higher Order Functions

**Question:** What are higher-order functions and give examples?

**Answer:**

A higher-order function is a function that takes other functions as arguments or returns a function.

**Functions that take functions as arguments:**

// map is a higher-order function
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(n => n * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// filter is a higher-order function
const evens = numbers.filter(n => n % 2 === 0);
console.log(evens); // [2, 4]

// reduce is a higher-order function
const sum = numbers.reduce((acc, n) => acc + n, 0);
console.log(sum); // 15

**Functions that return functions:**

function createAdder(x) {
  return function(y) {
    return x + y;
  };
}

const add5 = createAdder(5);
console.log(add5(3)); // 8
console.log(add5(10)); // 15

**Decorators (higher-order functions):**

function timer(func) {
  return function(...args) {
    console.time("Execution");
    const result = func(...args);
    console.timeEnd("Execution");
    return result;
  };
}

function slowFunction() {
  for (let i = 0; i < 1000000000; i++) {}
  return "Done";
}

const timedFunction = timer(slowFunction);
timedFunction(); // Logs execution time

---

## 45. Callback Hell

**Question:** What is callback hell and how do you fix it?

**Answer:**

Callback hell (pyramid of doom) occurs when you have deeply nested callbacks, making code hard to read and maintain.

// Callback hell
getUser(userId, function(error, user) {
  if (error) {
    console.log(error);
  } else {
    getOrders(user.id, function(error, orders) {
      if (error) {
        console.log(error);
      } else {
        getOrderDetails(orders[0].id, function(error, details) {
          if (error) {
            console.log(error);
          } else {
            console.log(details);
          }
        });
      }
    });
  }
});

**Solution 1: Named Functions**

function handleUser(error, user) {
  if (error) {
    console.log(error);
    return;
  }
  getOrders(user.id, handleOrders);
}

function handleOrders(error, orders) {
  if (error) {
    console.log(error);
    return;
  }
  getOrderDetails(orders[0].id, handleDetails);
}

function handleDetails(error, details) {
  if (error) {
    console.log(error);
    return;
  }
  console.log(details);
}

getUser(userId, handleUser);

**Solution 2: Promises**

getUser(userId)
  .then(user => getOrders(user.id))
  .then(orders => getOrderDetails(orders[0].id))
  .then(details => console.log(details))
  .catch(error => console.log(error));

**Solution 3: Async/Await**

async function fetchOrderDetails() {
  try {
    const user = await getUser(userId);
    const orders = await getOrders(user.id);
    const details = await getOrderDetails(orders[0].id);
    console.log(details);
  } catch (error) {
    console.log(error);
  }
}

fetchOrderDetails();

---

## 46. 'this' Concept in JS

**Question:** How does 'this' work in JavaScript?

**Answer:**

`this` refers to the object that's executing the current function. Its value depends on how the function is called.

### Global Context
In the global scope, `this` refers to the global object (window in browsers, global in Node.js).

console.log(this); // window (browser) or global (Node.js)

function test() {
  console.log(this); // window (in non-strict mode)
}

### Object Method
When a function is called as a method, `this` refers to the object.

const person = {
  name: "John",
  greet() {
    console.log(`Hello, I'm ${this.name}`);
  }
};

person.greet(); // this = person

### Constructor Function
When called with `new`, `this` refers to the new object being created.

function Person(name) {
  this.name = name;
}

const john = new Person("John");
console.log(john.name); // "John"

### Arrow Functions
Arrow functions don't have their own `this`; they inherit it from the surrounding scope.

const person = {
  name: "John",
  greet: () => {
    console.log(this.name); // undefined - this is global
  }
};

// Use regular function instead
const person2 = {
  name: "Jane",
  greet() {
    console.log(this.name); // "Jane" - this is person2
  }
};

### Event Listeners
`this` refers to the element that triggered the event.

button.addEventListener("click", function() {
  console.log(this); // button element
});

// Arrow function inherits this from parent
button.addEventListener("click", () => {
  console.log(this); // window or parent scope
});

---

## 47. Function Declaration, Expression, Anonymous Functions, and Arrow Functions

**Question:** What are the differences between these function types?

**Answer:**

### Function Declaration
A function statement that can be hoisted and called before declaration.

sayHi(); // ✅ Works - hoisted

function sayHi() {
  console.log("Hi!");
}

sayHi(); // ✅ Works

### Function Expression
A function assigned to a variable; not hoisted as a complete function.

sayBye(); // ❌ ReferenceError - sayBye is undefined

const sayBye = function() {
  console.log("Bye!");
};

sayBye(); // ✅ Works

### Anonymous Function
A function without a name, usually assigned to a variable or passed as argument.

const greet = function(name) {
  return `Hello, ${name}`;
};

[1, 2, 3].map(function(num) {
  return num * 2;
});

### Arrow Function
ES6 syntax that's concise and lexically binds `this`.

// Traditional
const add = function(a, b) {
  return a + b;
};

// Arrow function
const add = (a, b) => {
  return a + b;
};

// Concise
const add = (a, b) => a + b;

// Single parameter
const square = x => x * x;

// No parameters
const greet = () => "Hello";

**Key Differences:**

| Feature | Declaration | Expression | Anonymous | Arrow |
|---------|------------|-----------|-----------|-------|
| Hoisting | ✅ Full | ❌ Partial | ❌ Partial | ❌ No |
| Own `this` | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No |
| `arguments` | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No |
| Constructor | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No |

---

## 48. Async vs Defer

**Question:** What's the difference between async and defer attributes in script tags?

**Answer:**

Both async and defer affect how scripts are downloaded and executed, but they work differently.

### Default (No Attribute)
Script is downloaded and executed immediately, blocking HTML parsing.

<script src="script.js"></script>
<!-- HTML parsing paused while script runs -->

### defer
Script is downloaded while HTML parses, executed after HTML is parsed.

<script src="script.js" defer></script>
<!-- HTML parsing continues
     Script runs after parsing complete -->

**Execution order:**
<script src="first.js" defer></script>
<script src="second.js" defer></script>
<!-- first.js runs, then second.js (in order) -->

### async
Script is downloaded while HTML parses, executed as soon as it's available (can interrupt parsing).

<script src="script.js" async></script>
<!-- HTML parsing continues
     Script runs as soon as downloaded -->

**Execution order:**
<script src="first.js" async></script>
<script src="second.js" async></script>
<!-- Whichever downloads first runs first (order not guaranteed) -->

**Timeline Visualization:**

Default:
|----HTML----| Script runs |----HTML----|

Defer:
|----HTML + Script downloading----| Script runs |

Async:
|----HTML----| Script runs |----HTML----|
(Script may interrupt HTML parsing)

**When to use:**
- **No attribute:** Critical scripts needed immediately
- **defer:** Most scripts (ensures order, non-blocking)
- **async:** Independent scripts (analytics, ads)

---

## 49. Execution Context

**Question:** What is execution context and how is it created?

**Answer:**

An execution context is the environment in which JavaScript code is executed. It contains all the necessary information for code execution.

**Components of Execution Context:**

1. **Variable Environment** - Stores variables and function declarations
2. **Scope Chain** - Reference to outer scopes
3. **this Binding** - Value of `this` in that context

**Types of Execution Context:**

### Global Execution Context
Created when script starts running.

console.log(this); // window/global object
var x = 5;

### Functional Execution Context
Created when a function is called.

function test() {
  console.log(this); // depends on how function is called
  let localVar = 10;
}

test();

### Block Execution Context (ES6+)
Created for block scope with let/const.

{
  let blockVar = 5;
  const blockConst = 10;
}

**Creation Phase:**

function example(x) {
  var y = 10;
  console.log(x + y);
}

example(5);

// Execution Context created in two phases:

// 1. Creation Phase:
// - Variable environment set up
// - Variable declarations: y = undefined
// - Argument: x = 5
// - this = global

// 2. Execution Phase:
// - y = 10
// - console.log(5 + 10) = 15

---

## 50. Callstack

**Question:** What is the callstack and how does it work?

**Answer:**

The callstack is a data structure that tracks function calls. When a function is called, it's pushed onto the stack. When it returns, it's popped off.

function third() {
  console.log("In third");
}

function second() {
  console.log("In second");
  third();
}

function first() {
  console.log("In first");
  second();
}

first();

// Callstack execution:
// 1. first() pushed → prints "In first"
// 2. second() pushed → prints "In second"
// 3. third() pushed → prints "In third"
// 4. third() returns, popped
// 5. second() returns, popped
// 6. first() returns, popped
// Stack empty

**Stack Overflow:**

function recursive() {
  recursive(); // Calls itself infinitely
}

recursive(); // ❌ RangeError: Maximum call stack size exceeded

**Preventing stack overflow:**

function recursiveWithLimit(n) {
  if (n === 0) {
    return; // Base case
  }
  console.log(n);
  recursiveWithLimit(n - 1); // Eventually stops
}

recursiveWithLimit(5);

**Visual representation:**

Function calls
     ↑
  [third] ← executed
  [second]← calls third
  [first] ← calls second
[Global] ← initial context
     ↓
Stack grows upward

---

## 51. Garbage Collection

**Question:** What is garbage collection and how does JavaScript handle it?

**Answer:**

Garbage collection is the automatic process of freeing memory used by objects that are no longer referenced or needed.

**Memory Lifecycle:**

1. **Allocate** - Memory allocated when value is created
2. **Use** - Memory used while code executes
3. **Release** - Memory released when no longer needed (automatic)

// Allocate
let x = new Array(1000000);

// Use
console.log(x.length);

// Release (when x goes out of scope)
x = null; // or declare in block scope
// Garbage collector frees memory

**Reference Counting (Basic Concept):**

let obj = { name: "John" }; // Reference count: 1

let ref = obj; // Reference count: 2

ref = null; // Reference count: 1

obj = null; // Reference count: 0 → garbage collection

**Common Memory Leaks:**

// Memory leak - event listener not removed
const button = document.querySelector("button");
button.addEventListener("click", () => {
  console.log("Clicked");
}); // If button is removed from DOM, listener stays in memory

// Fix - remove listener
button.removeEventListener("click", handler);

// Memory leak - circular reference (less common in modern JS)
let obj1 = {};
let obj2 = {};
obj1.ref = obj2;
obj2.ref = obj1; // Circular reference
// Modern garbage collectors handle this

// Memory leak - closures holding references
const bigData = new Array(1000000);

function outer() {
  return function inner() {
    console.log(bigData.length); // Closure retains bigData reference
  };
}

**Preventing memory leaks:**

// Clean up references
let large = new Array(1000000);
// Use it
large = null; // Explicitly release

// Remove event listeners when not needed
element.removeEventListener("click", handler);

// Cancel timers
const intervalId = setInterval(() => {}, 1000);
clearInterval(intervalId); // Clear when done

// Detach DOM elements
const elem = document.getElementById("temp");
elem.parentNode.removeChild(elem);

---

## 52. Equality (=== vs ==)

**Question:** What's the difference between === and ==?

**Answer:**

### == (Loose Equality)
Compares values with type coercion. If types differ, JavaScript tries to convert them.

0 == false;         // true (0 coerced to false)
"5" == 5;          // true (string coerced to number)
null == undefined; // true (special case)
"" == 0;           // true (string coerced to number)
[] == 0;           // true (array coerced)

### === (Strict Equality)
Compares values AND types. No type coercion.

0 === false;         // false (different types)
"5" === 5;          // false (different types)
null === undefined; // false (different types)
"" === 0;           // false (different types)
[] === 0;           // false (different types)

5 === 5;            // true (same type and value)
"hello" === "hello"; // true (same type and value)

**Coercion Rules with ==:**

// String to number
"10" == 10; // true

// Boolean to number
true == 1;  // true
false == 0; // true

// Array to primitive
[1, 2] == "1,2"; // true

// Problematic cases
[] == ![];     // true (!!!)
"" == 0;       // true
"0" == 0;      // true
"0" == false;  // true

**Best Practices:**

// ✅ Always use strict equality
5 === "5"; // false - correct comparison

// ❌ Avoid loose equality
5 == "5"; // true - confusing results

// ✅ Convert explicitly if needed
Number("5") === 5; // true

// ✅ For null/undefined checks
value == null; // Checks for both null and undefined
value === null; // Checks only for null

---

## 53. Strict Mode

**Question:** What is strict mode and what are its benefits?

**Answer:**

Strict mode enables stricter parsing and error handling in JavaScript. It can be enabled globally or per function.

**Enable globally:**

"use strict";

let x = 5;
console.log(x);

**Enable per function:**

function test() {
  "use strict";
  let x = 5;
}

**What strict mode prevents:**

### 1. Undeclared Variables
"use strict";

x = 5; // ❌ ReferenceError: x is not defined
var x = 5; // ✅ OK

### 2. Deleting Variables/Functions
"use strict";

let x = 5;
delete x; // ❌ SyntaxError

function test() {}
delete test; // ❌ SyntaxError

### 3. Octal Syntax
"use strict";

let x = 010; // ❌ SyntaxError (octal not allowed)

### 4. Duplicate Parameter Names
"use strict";

function sum(a, a, c) { // ❌ SyntaxError (duplicate param)
  return a + a + c;
}

### 5. eval() Changes Scope
"use strict";

eval("var x = 5");
console.log(x); // ❌ ReferenceError (x is not in outer scope)

### 6. Arguments Behavior
"use strict";

function test(a) {
  arguments[0] = 10;
  console.log(a); // 5 (not affected)
}

test(5);

// vs non-strict:
function test2(a) {
  arguments[0] = 10;
  console.log(a); // 10 (affected)
}

test2(5);

**Benefits:**

- Prevents unsafe actions
- Makes code more secure
- Improves performance (easier to optimize)
- Prepares for future JavaScript versions

---

## 54. Lexical Environment

**Question:** What is a lexical environment and how does it relate to closures?

**Answer:**

A lexical environment is the set of variables, functions, and the parent scope that are available at a particular point in the code. It's determined by where code is written (lexically), not where it's executed.

**Creating Lexical Environments:**

let globalVar = "Global";

function outer() {
  let outerVar = "Outer";
  
  function inner() {
    let innerVar = "Inner";
    
    // Lexical environment of inner:
    // - inner's own variables: innerVar
    // - outer's variables: outerVar
    // - global variables: globalVar
    
    console.log(globalVar);  // Accessible
    console.log(outerVar);   // Accessible
    console.log(innerVar);   // Accessible
  }
  
  inner();
  
  // Lexical environment of outer:
  // - outer's own variables: outerVar
  // - global variables: globalVar
  // - inner's variables: NOT accessible (inner not in scope)
}

outer();

**Lexical Environment and Closures:**

function createCounter() {
  let count = 0; // Lexical environment variable
  
  return function() {
    count++; // Closure accesses lexical environment
    return count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2

// The returned function retains access to count
// through its lexical environment (closure)

**Scope Chain = Lexical Environments Chain:**

let global = "Global";

function outer() {
  let outerVar = "Outer";
  
  function middle() {
    let middleVar = "Middle";
    
    function inner() {
      let innerVar = "Inner";
      
      console.log(innerVar);  // Found in inner's LE
      console.log(middleVar); // Found in middle's LE
      console.log(outerVar);  // Found in outer's LE
      console.log(global);    // Found in global's LE
    }
    
    inner();
  }
  
  middle();
}

outer();

// Scope chain:
// inner LE → middle LE → outer LE → global LE → null


# JavaScript Polyfills - Q\&A Guide

Polyfills provide custom implementations of JavaScript features for older browsers or environments. Below are detailed Q\&A sections for each topic with code examples.

## 1. Array Methods (map, reduce, filter, forEach, find)

**Q: How do you implement polyfills for Array methods like map, reduce, filter, forEach, and find?**

**A:** These methods transform arrays by iterating with callbacks. Each polyfill extends `Array.prototype` and uses loops to mimic native behavior.[^1][^2]

```javascript
// forEach polyfill - executes callback on each element
Array.prototype.ourForEach = function(callback) {
  for (let i = 0; i < this.length; i++) {
    callback(this[i], i, this);
  }
};

// map polyfill - returns new array with transformed elements
Array.prototype.ourMap = function(callback) {
  const newArray = [];
  for (let i = 0; i < this.length; i++) {
    newArray.push(callback(this[i], i, this));
  }
  return newArray;
};

// filter polyfill - returns elements passing test
Array.prototype.ourFilter = function(callback) {
  const output = [];
  for (let i = 0; i < this.length; i++) {
    if (callback(this[i], i, this)) {
      output.push(this[i]);
    }
  }
  return output;
};

// reduce polyfill - reduces array to single value
Array.prototype.ourReduce = function(callback, initialValue) {
  let accumulator = initialValue ?? this[^0];
  const startIndex = initialValue ?? 1;
  for (let i = startIndex; i < this.length; i++) {
    accumulator = callback(accumulator, this[i], i, this);
  }
  return accumulator;
};

// find polyfill - returns first element matching test
Array.prototype.ourFind = function(callback) {
  for (let i = 0; i < this.length; i++) {
    if (callback(this[i], i, this)) {
      return this[i];
    }
  }
};
```


## 2. Function Methods (call, apply, bind)

**Q: Implement polyfills for call, apply, and bind methods?**

**A:** These methods control `this` context and arguments. They temporarily attach functions to objects using random properties to avoid conflicts.[^2][^3]

```javascript
// call polyfill - invokes function with given this and arguments
Function.prototype.myCall = function(context = {}, ...args) {
  if (typeof this !== 'function') {
    throw new Error('Not a function');
  }
  const randomProp = Symbol('fn');
  context[randomProp] = this;
  const result = context[randomProp](...args);
  delete context[randomProp];
  return result;
};

// apply polyfill - like call but accepts array of arguments
Function.prototype.myApply = function(context = {}, args = []) {
  if (typeof this !== 'function') {
    throw new Error('Not a function');
  }
  const randomProp = Symbol('fn');
  context[randomProp] = this;
  const result = context[randomProp](...args);
  delete context[randomProp];
  return result;
};

// bind polyfill - returns new function with bound this
Function.prototype.myBind = function(context = {}, ...args) {
  const fn = this;
  return function(...args2) {
    return fn.myApply(context, [...args, ...args2]);
  };
};
```


## 3. Promise Methods

**Q: Create polyfills for Promise.all, Promise.any, Promise.allSettled, and Promise.race?**

**A:** These static methods handle multiple promises differently: all waits for completion, any takes first resolution, allSettled waits for all settlements, race takes first settlement.[^4][^5]

```javascript
Promise.myAll = (promises) => {
  return new Promise((resolve, reject) => {
    const results = [];
    let count = 0;
    promises.forEach((promise, idx) => {
      Promise.resolve(promise)
        .then(res => {
          results[idx] = res;
          count++;
          if (count === promises.length) resolve(results);
        })
        .catch(reject);
    });
  });
};

Promise.myAny = (promises) => {
  const errors = [];
  let count = 0;
  return new Promise((resolve, reject) => {
    promises.forEach(promise => {
      Promise.resolve(promise)
        .then(resolve)
        .catch(err => {
          errors.push(err);
          count++;
          if (count === promises.length) {
            reject(new AggregateError(errors));
          }
        });
    });
  });
};

Promise.myRace = (promises) => {
  return new Promise((resolve, reject) => {
    promises.forEach(promise => {
      Promise.resolve(promise).then(resolve, reject);
    });
  });
};

Promise.myAllSettled = (promises) => {
  const results = [];
  let count = 0;
  return new Promise(resolve => {
    promises.forEach((promise, idx) => {
      Promise.resolve(promise)
        .then(value => ({ status: 'fulfilled', value }))
        .catch(reason => ({ status: 'rejected', reason }))
        .then(result => {
          results[idx] = result;
          count++;
          if (count === promises.length) resolve(results);
        });
    });
  });
};
```


## 4. MapLimit \& Parallel Limit

**Q: What is mapLimit and how to implement a parallel limit function?**

**A:** mapLimit processes async functions in batches to limit concurrency, preventing resource exhaustion in parallel operations.[^6]

```javascript
async function mapLimit(items, limit, asyncFn) {
  const results = [];
  const active = new Set();
  
  for (let i = 0; i < items.length; i++) {
    await new Promise(resolve => {
      const run = async () => {
        active.delete(run);
        const result = await asyncFn(items[i], i);
        results[i] = result;
        resolve();
        if (active.size < limit && i < items.length - 1) {
          const next = items[i + 1];
          const nextRun = run.bind(null, next, i + 1);
          active.add(nextRun);
          nextRun();
        }
      };
      
      if (active.size < limit) {
        active.add(run);
        run();
      } else {
        // Wait for slot
        const check = () => {
          if (active.size < limit) {
            active.add(run);
            run();
          } else {
            setTimeout(check, 10);
          }
        };
        check();
      }
    });
  }
  return results;
}
```


## 5. Debounce

**Q: Implement a debounce polyfill?**

**A:** Debounce delays function execution until after wait time has elapsed since last call, useful for search inputs and scroll events.[^7]

```javascript
function debounce(func, delay) {
  let timeoutId;
  return function(...args) {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => func.apply(this, args), delay);
  };
}

// Usage
const debouncedSearch = debounce((query) => {
  console.log('Searching:', query);
}, 300);
```


## 6. Throttle

**Q: Create a throttle polyfill?**

**A:** Throttle limits execution to once per time interval, ideal for scroll, resize, and mouse events.[^8]

```javascript
function throttle(func, limit) {
  let inThrottle;
  return function(...args) {
    if (!inThrottle) {
      func.apply(this, args);
      inThrottle = true;
      setTimeout(() => inThrottle = false, limit);
    }
  };
}
```


## 7. Event Emitter

**Q: Implement an EventEmitter polyfill?**

**A:** EventEmitter enables pub-sub pattern with on/emit/off methods for event-driven architecture.[^9]

```javascript
class EventEmitter {
  constructor() {
    this.events = {};
  }
  
  on(event, listener) {
    if (!this.events[event]) this.events[event] = [];
    this.events[event].push(listener);
  }
  
  emit(event, ...args) {
    if (this.events[event]) {
      this.events[event].forEach(listener => listener(...args));
    }
  }
  
  off(event, listener) {
    if (this.events[event]) {
      this.events[event] = this.events[event].filter(l => l !== listener);
    }
  }
}
```


## 8. setInterval Polyfill

**Q: How to polyfill setInterval using setTimeout?**

**A:** Recursively call setTimeout to mimic continuous interval execution with proper cleanup.[^10]

```javascript
function mySetInterval(callback, delay, ...args) {
  let timerId = Symbol('timer');
  timers[timerId] = true;
  
  function tick() {
    if (timers[timerId]) {
      callback.apply(this, args);
      timers[timerId] = setTimeout(tick, delay);
    }
  }
  
  timers[timerId] = setTimeout(tick, delay);
  return timerId;
}

function myClearInterval(timerId) {
  clearTimeout(timers[timerId]);
  delete timers[timerId];
}

const timers = {};
```


## 9. Deep vs Shallow Copy

**Q: Explain deep vs shallow copy with polyfill implementations?**

**A:** Shallow copy duplicates first level only; deep copy recursively clones nested objects/arrays.[^11]

```javascript
// Shallow copy
function shallowCopy(obj) {
  return { ...obj };
}

// Deep copy polyfill
function deepCopy(obj) {
  if (obj === null || typeof obj !== 'object') return obj;
  
  const copy = Array.isArray(obj) ? [] : {};
  for (let key in obj) {
    copy[key] = deepCopy(obj[key]);
  }
  return copy;
}
```


## 10. Flatten Deeply Nested Object

**Q: Implement a function to flatten deeply nested objects?**

**A:** Recursively traverse nested objects, creating dot-notation keys for flattened structure.

```javascript
function flattenObject(obj, prefix = '') {
  const flat = {};
  
  for (let key in obj) {
    const newKey = prefix ? `${prefix}.${key}` : key;
    if (typeof obj[key] === 'object' && obj[key] !== null) {
      Object.assign(flat, flattenObject(obj[key], newKey));
    } else {
      flat[newKey] = obj[key];
    }
  }
  return flat;
}
```


## 11. Memoization/Caching

**Q: Create a memoization polyfill for function caching?**

**A:** Memoization stores expensive function results by input, avoiding recomputation.[^11]

```javascript
function memoize(fn) {
  const cache = new Map();
  return function(...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}
```


## 12. Promise.finally Polyfill

**Q: Implement Promise.prototype.finally polyfill?**

**A:** finally executes regardless of promise resolution/rejection, passing through original value.[^5]

```javascript
Promise.prototype.myFinally = function(callback) {
  return this.then(
    value => Promise.resolve(callback()).then(() => value),
    reason => Promise.resolve(callback()).then(() => { throw reason; })
  );
};
```


## 13. Retry Function

**Q: Build a retry function polyfill for failed operations?**

**A:** Retry executes function multiple times with exponential backoff on failure.

```javascript
async function retry(fn, maxRetries = 3, delay = 1000) {
  for (let i = 0; i <= maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (i === maxRetries) throw error;
      await new Promise(resolve => setTimeout(resolve, delay * Math.pow(2, i)));
    }
  }
}
```


