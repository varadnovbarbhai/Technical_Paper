# JavaScript Cheatsheet: Synchronous JavaScript

A practical reference for the JavaScript fundamentals covered in class.
Examples use plain JavaScript and run in Node.js or a browser console
unless mentioned otherwise.

> **Synchronous JavaScript** executes one statement at a time, in order.
> A statement normally finishes before the next one starts. This sheet
> focuses on core language features; asynchronous topics such as
> promises, `async/await`, and the event loop are outside its scope.

## 1. JavaScript data types

JavaScript has **primitive** and **non-primitive** (reference) types.

  -----------------------------------------------------------------------
  Category                Types                   Example
  ----------------------- ----------------------- -----------------------
  Primitive               `string`, `number`,     `"Pune"`, `42`, `true`,
                          `bigint`, `boolean`,    `null`
                          `undefined`, `symbol`,  
                          `null`                  

  Non-primitive           `object` (including     `{ name: "Asha" }`,
                          arrays and functions)   `[1, 2]`
  -----------------------------------------------------------------------

``` js
const name = "Asha";       // string
const age = 25;            // number
const isLearning = true;   // boolean
let result;                // undefined
const emptyValue = null;   // intentional absence
const scores = [80, 90];   // object (array)
const person = { name };   // object
```

Use `typeof value` to inspect a value's type. Note: `typeof null`
returns `"object"` for historical reasons, and `typeof []` also returns
`"object"`.

## 2. Scope: global, function, and block

**Scope** determines where a variable can be accessed.

-   **Global scope:** declared outside functions and blocks; broadly
    accessible in its environment.
-   **Function scope:** variables declared with `var` inside a function
    are available throughout that function.
-   **Block scope:** variables declared with `let` or `const` inside
    `{ }` are available only in that block.

``` js
const city = "Pune"; // global scope

function outer() {
  let area = "Kothrud"; // outer function scope

  if (true) {
    const street = "MG Road"; // block scope
    console.log(city, area, street);
  }

  // console.log(street); // ReferenceError: outside its block
}

outer();
```

### Lexical scope and the scope chain

A function can access variables from the place where it was **defined**.
JavaScript looks in the current scope, then its outer scope, continuing
outward until it finds the variable or reaches the global scope.

``` js
const city = "Pune";

function outer() {
  const area = "Kothrud";

  function inner() {
    const street = "MG Road";
    console.log(street, area, city);
  }

  inner();
}

outer(); // MG Road Kothrud Pune
```

The inner function can read `area` and `city`. The outer function cannot
read `street`, because that variable belongs to the inner function's
scope.

## 3. `let`, `const`, and `var`

  Keyword   Scope                    Reassign?   Redeclare in same scope?
  --------- ---------------------- ----------- --------------------------
  `let`     Block                          Yes                         No
  `const`   Block                           No                         No
  `var`     Function (or global)           Yes                        Yes

``` js
let count = 1;
count = 2;

const country = "India";
// country = "Japan"; // TypeError

if (true) {
  let blockValue = 10;
  var functionValue = 20;
}
// console.log(blockValue); // ReferenceError
console.log(functionValue); // 20
```

Prefer `const` by default. Use `let` when reassignment is needed. Avoid
`var` in modern code because it is not block-scoped, can be redeclared,
and its hoisting behavior can make bugs harder to spot.

A `const` object or array cannot be reassigned, but its contents can
still be changed:

``` js
const user = { name: "Asha" };
user.name = "Mira"; // allowed
// user = {};       // not allowed
```

## 4. Why global variables should be limited

Global variables can be read or changed from many places. This makes it
harder to know which part of a program changed a value, increases the
chance of name collisions, and makes testing and maintenance harder.

Prefer local variables and pass the values a function needs:

``` js
function calculateTotal(price, quantity) {
  return price * quantity;
}

console.log(calculateTotal(100, 3));
```

## 5. Truthy and falsy values

In a condition, JavaScript converts a value to a boolean.

**Falsy values:** `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`,
and `NaN`.

Almost every other value is **truthy**, including empty arrays `[]` and
empty objects `{}`.

``` js
if ("hello") console.log("Truthy");
if ([]) console.log("An empty array is truthy");

if (!0) console.log("Zero is falsy");
if (!"") console.log("An empty string is falsy");
```

Do not use `if (!value)` when you specifically want to check for
`undefined`: it also matches other falsy values such as `0`, `false`,
and `""`.

``` js
if (value === undefined) {
  console.log("Value was not provided");
}
```

## 6. Hoisting and function declarations

JavaScript processes declarations before executing the code. This
behavior is commonly called **hoisting**.

A function declaration can be called before it appears in the source:

``` js
sayHello();

function sayHello() {
  console.log("Hello!");
}
```

Function expressions and arrow functions assigned to `let` or `const`
cannot be used before their initialization:

``` js
// greet(); // ReferenceError: cannot access before initialization

const greet = function () {
  console.log("Hi!");
};

greet();
```

`var` declarations are hoisted and initialized to `undefined`, which is
another reason to avoid relying on this behavior.

## 7. Ways to declare functions

``` js
// 1. Function declaration (named)
function add(a, b) {
  return a + b;
}

// 2. Function expression (can be anonymous)
const multiply = function (a, b) {
  return a * b;
};

// 3. Arrow function
const subtract = (a, b) => a - b;

// 4. Method in an object
const calculator = {
  divide(a, b) {
    return a / b;
  }
};
```

A **named function** has a name (`function add...`). An **anonymous
function** has no function name (`function (a, b)...`); it is often
assigned to a variable or passed as a callback.

Regular functions have their own `this` and can be used as constructors.
Arrow functions do not have their own `this` or `arguments`; they use
`this` from the surrounding scope. Use arrows for short callbacks and
regular methods/functions when their own `this` behavior is needed.

## 8. Parameters, return values, and callbacks

A function with no explicit `return` returns `undefined`.

``` js
function logMessage(message) {
  console.log(message);
}

const result = logMessage("Learning JavaScript");
console.log(result); // undefined
```

`return` sends a value back to the caller and ends that function's
execution.

``` js
function square(number) {
  return number * number;
}

const answer = square(4); // 16
```

### Default and variable number of arguments

``` js
function greet(name = "there") {
  return `Hello, ${name}`;
}

function sum(...numbers) { // rest parameter collects arguments into an array
  return numbers.reduce((total, number) => total + number, 0);
}

console.log(greet());       // Hello, there
console.log(sum(1, 2, 3));   // 6
```

### Passing functions to other functions

A function passed to another function is called a **callback**. The
receiving function decides when to invoke it.

``` js
function processUser(name, callback) {
  const message = `Hello, ${name}`;
  return callback(message);
}

function printMessage(message) {
  console.log(message);
}

processUser("Asha", printMessage); // pass the function; do not call it here
```

`printMessage` is passed as a value. `callback(message)` invokes it.

## 9. Pass by value and object references

JavaScript passes **all arguments by value**. For objects and arrays,
the value being copied is a reference to the same object. This is why a
function can mutate the original object's contents, but reassigning its
parameter does not replace the caller's variable.

``` js
function changeNumber(number) {
  number = 99;
}

let age = 25;
changeNumber(age);
console.log(age); // 25
```

``` js
function changePerson(person) {
  person.name = "Mira";       // changes the shared object
  person = { name: "Ravi" };  // only reassigns the local parameter
}

const user = { name: "Asha" };
changePerson(user);
console.log(user.name); // Mira
```

## 10. Loops

### `for` loop (often used with an index)

``` js
const numbers = [10, 20, 30];

for (let index = 0; index < numbers.length; index++) {
  console.log(numbers[index]);
}
```

### `for...of` (values from an iterable)

``` js
for (const number of numbers) {
  console.log(number);
}
```

### `for...in` (enumerable property keys)

``` js
const student = { name: "Asha", age: 22 };

for (const key in student) {
  console.log(key, student[key]);
}
```

Use `for...in` mainly for object keys, not for iterating array values.
For arrays, prefer `for`, `for...of`, or array methods.

### `forEach`

``` js
numbers.forEach((number, index) => {
  console.log(index, number);
});
```

`forEach` runs a callback for each array element. It does not create a
transformed array and does not return a useful result (`undefined`). You
cannot use `break` to stop it.

### `while`

``` js
let count = 1;

while (count <= 3) {
  console.log(count);
  count++;
}
```

Make sure the condition eventually becomes false, or the loop may run
forever.

## 11. Array methods

For the examples below:

``` js
const values = [1, 2, 3, 4];
```

**Mutable** methods change the original array. **Immutable /
non-mutating** methods return a result without changing the original
array.

### Basics

  ------------------------------------------------------------------------------------------
  Method                             What it does                          Mutates original?
  ---------------------------------- -------------------------- ----------------------------
  `pop()`                            Removes and returns the                             Yes
                                     last item                  

  `push(item)`                       Adds item(s) to the end;                            Yes
                                     returns new length         

  `concat(array)`                    Combines arrays into a new                           No
                                     array                      

  `slice(start, end)`                Copies a portion; end                                No
                                     index is excluded          

  `splice(start, count, ...items)`   Removes/replaces/inserts                            Yes
                                     items                      

  `join(separator)`                  Combines elements into a                             No
                                     string                     

  `flat(depth)`                      Flattens nested arrays to                            No
                                     the chosen depth           
  ------------------------------------------------------------------------------------------

``` js
const items = [1, 2, 3];
items.push(4);              // [1, 2, 3, 4]
items.pop();                // returns 4; items is [1, 2, 3]

const combined = items.concat([4, 5]); // [1, 2, 3, 4, 5]
const part = items.slice(0, 2);        // [1, 2]
items.splice(1, 1, 99);                // items becomes [1, 99, 3]
const text = items.join("-");          // "1-99-3"

const nested = [1, [2, [3]]];
const flat = nested.flat(2);           // [1, 2, 3]
```

### Finding methods

  Method                  What it returns                            Mutates original?
  ----------------------- ---------------------------------------- -------------------
  `find(callback)`        First matching element, or `undefined`                    No
  `indexOf(value)`        First matching index, or `-1`                             No
  `includes(value)`       `true` or `false`                                         No
  `findIndex(callback)`   Index of first match, or `-1`                             No

``` js
const ages = [16, 21, 25, 30];

ages.find(age => age >= 18);       // 21
ages.indexOf(25);                 // 2
ages.includes(30);                // true
ages.findIndex(age => age > 25);  // 3
```

### Higher-order array methods

These methods accept a callback function.

  Method        Use                                Result                 Mutates original?
  ------------- ---------------------------------- -------------------- -------------------
  `forEach()`   Do something for each item         `undefined`                           No
  `map()`       Transform each item                New array                             No
  `filter()`    Keep items that pass a condition   New array                             No
  `reduce()`    Combine items into one result      Accumulator result                    No
  `sort()`      Sort array elements                Same array                       **Yes**

``` js
const numbers = [1, 2, 3, 4];

numbers.forEach(number => console.log(number));

const doubled = numbers.map(number => number * 2);
// [2, 4, 6, 8]

const even = numbers.filter(number => number % 2 === 0);
// [2, 4]

const total = numbers.reduce((sum, number) => sum + number, 0);
// 10

const names = ["Ravi", "Asha", "Mira"];
names.sort(); // changes names; alphabetical order
```

For numeric sorting, provide a comparison function:

``` js
const scores = [100, 8, 25];
scores.sort((a, b) => a - b); // ascending: [8, 25, 100]
```

To keep the original array unchanged, copy it first:

``` js
const sortedScores = [...scores].sort((a, b) => a - b);
```

### Method chaining

Chaining means calling one method after another. Each method's result
becomes the next method's input.

``` js
const prices = [50, 120, 80, 200];

const result = prices
  .filter(price => price >= 100)
  .map(price => price * 1.1);

console.log(result); // [132, 220]
```

Use `filter` to select, `map` to transform, and `reduce` when you need
one accumulated result. Use `forEach` when you simply want to perform an
action for each item and do not need a new array or a returned result.

## 12. String methods

Strings are **immutable**: string methods return new strings; they do
not change the original string.

``` js
const message = "  Hello JavaScript  ";

message.length;                 // includes spaces
message.trim();                 // "Hello JavaScript"
message.toUpperCase();          // "  HELLO JAVASCRIPT  "
message.toLowerCase();          // lowercase version
message.includes("Java");       // true
message.startsWith("  Hello");  // true
message.endsWith("  ");         // true
message.indexOf("Java");        // starting index, or -1
message.slice(2, 7);            // "Hello"
message.replace("JavaScript", "World");
message.split(" ");             // array split at spaces
"ha".repeat(3);                 // "hahaha"
```

## 13. Object methods and mutability

Objects are mutable. These common methods inspect an object and return
arrays; they do not modify the object.

``` js
const student = { name: "Asha", age: 22, city: "Pune" };

Object.keys(student);    // ["name", "age", "city"]
Object.values(student);  // ["Asha", 22, "Pune"]
Object.entries(student); // [["name", "Asha"], ["age", 22], ...]
```

Common object operations:

``` js
student.age = 23;                         // update (mutates)
student.course = "JavaScript";            // add (mutates)
delete student.city;                      // remove (mutates)

const copy = { ...student };              // shallow copy
const merged = Object.assign({}, student, { active: true });
```

A **shallow copy** copies only the top level. Nested objects are still
shared:

``` js
const original = { address: { city: "Pune" } };
const copy = { ...original };

copy.address.city = "Mumbai";
console.log(original.address.city); // Mumbai
```

## 14. Mutable vs immutable: quick rule

-   Mutating array methods include `push`, `pop`, `splice`, and `sort`.
-   Non-mutating array methods include `concat`, `slice`, `flat`, `map`,
    `filter`, and `reduce`.
-   String methods do not mutate the original string.
-   Object property assignment and `delete` mutate the object.
    `Object.keys`, `Object.values`, and `Object.entries` do not.
-   Spread syntax makes a shallow copy; it does not deeply clone nested
    objects.

## 15. Equality: `==` vs `===`

`==` allows type conversion before comparison (loose equality). `===`
compares without that conversion (strict equality). Prefer `===` and
`!==` to avoid surprising coercion.

``` js
5 == "5";   // true
5 === "5";  // false
0 == false; // true
0 === false;// false
```

## 16. `null` vs `undefined`

-   `undefined`: a value has not been assigned, or a function/property
    lookup produced no value.
-   `null`: an intentional empty value.

``` js
let selectedItem;
console.log(selectedItem); // undefined

const chosenItem = null;
console.log(chosenItem);   // null
```

Use `value === undefined` when you specifically need to test for
`undefined`. Use `value === null` to test for `null`.

## 17. Spread syntax and destructuring

### Spread (`...`)

Spread expands an iterable or copies enumerable properties into a new
array/object.

``` js
const first = [1, 2];
const second = [3, 4];
const all = [...first, ...second]; // [1, 2, 3, 4]

const user = { name: "Asha", age: 22 };
const updatedUser = { ...user, age: 23 };
```

These are shallow copies.

### Destructuring

Destructuring extracts values into variables.

``` js
const person = { name: "Asha", age: 22 };
const { name, age } = person;

const colors = ["red", "green", "blue"];
const [firstColor, secondColor] = colors;
```

## 18. Template literals

Use backticks to insert expressions with `${...}` and write strings
across multiple lines.

``` js
const name = "Asha";
const score = 90;

console.log(`Student ${name} scored ${score}.`);
```

## 19. Closures

A **closure** happens when an inner function remembers and can access
variables from its outer function, even after the outer function has
finished running.

``` js
function createCounter() {
  let count = 0;

  return function () {
    count++;
    return count;
  };
}

const counter = createCounter();

console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3
```

The returned function keeps access to `count`.

## 20. Error handling: `try`, `catch`, and `throw`

Use `try` for code that may fail. If an error is thrown, JavaScript
skips the rest of the `try` block and runs `catch`.

``` js
try {
  const data = JSON.parse("{ invalid json }");
  console.log(data);
} catch (error) {
  console.error("Could not parse the JSON:", error.message);
}
```

The `catch` block lets you handle or report an error instead of allowing
it to pass through unhandled. Do not silently swallow errors; provide
useful context or handle the problem.

### Throwing errors

``` js
function withdraw(balance, amount) {
  if (amount <= 0) {
    throw new Error("Amount must be greater than zero");
  }

  if (amount > balance) {
    throw new Error("Insufficient balance");
  }

  return balance - amount;
}

try {
  console.log(withdraw(500, 700));
} catch (error) {
  console.error(error.message);
}
```

Prefer `throw new Error("message")` over `throw "message"`:

-   An `Error` object includes a message and stack trace, which help
    debugging.
-   Throwing a string provides no standard error stack trace and makes
    error handling less consistent.

## 21. Reading errors and debugging

When an error occurs:

1.  Read the **error type and message** first (`ReferenceError`,
    `TypeError`, `SyntaxError`, etc.).
2.  Read the file name and line/column number.
3.  Start with the first relevant line in your own code in the stack
    trace.
4.  Inspect the values involved using `console.log()` or a debugger.
5.  Check spelling, scope, data types, array indexes, and whether a
    function returned a value.
6.  Make one small change, run the code again, and verify the result.

Useful console methods:

``` js
console.log("General output");
console.info("Informational message");
console.warn("Warning");
console.error("Something went wrong");
console.table([{ name: "Asha", score: 90 }]);
console.dir({ nested: { value: 10 } });
console.assert(2 + 2 === 4, "The calculation is incorrect");
console.trace("Show where this was called");
```

Use browser developer tools or Node.js debugging tools to set
breakpoints, step through code, inspect variables, and view the call
stack.

**Daily practice for two weeks:** spend a few minutes each day creating
a small error on purpose, predicting the error, reading the message and
stack trace, fixing it, and explaining the cause in your own words. Try
`ReferenceError`, `TypeError`, `SyntaxError`, incorrect arguments, and
missing return values.

## 22. CommonJS modules: `require` and `module.exports`

In Node.js CommonJS, export values from one file and import them into
another.

**math.js**

``` js
function add(a, b) {
  return a + b;
}

module.exports = { add };
```

**app.js**

``` js
const { add } = require("./math");

console.log(add(2, 3)); // 5
```

`module.exports` defines what a file makes available. `require()` loads
that exported value. This is CommonJS syntax; JavaScript also has ES
modules using `export` and `import`.

## 23. MDN: how to look up JavaScript

MDN (Mozilla Developer Network) is a useful reference for JavaScript
syntax, behavior, examples, and browser APIs.


