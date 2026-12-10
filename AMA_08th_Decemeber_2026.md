# AMA 8th December 2026 

## 1. Kiran B L: In SQL, what is the difference between RANK and DENSE_RANK in window functions?

Both `RANK()` and `DENSE_RANK()` are window functions used to assign rankings to rows based on specified columns.

The main difference is how they handle ranking when two or more rows have the same value.

### RANK()

- Assigns the same rank to rows with equal values.
- Skips the next rank after a tie.

### DENSE_RANK()

- Assigns the same rank to rows with equal values.
- Does not skip the next rank after a tie.

**Example:**

Consider the following table:

| Student | Marks |
|---|---:|
| Rahul | 95 |
| Amit | 90 |
| Priya | 90 |
| Neha | 85 |

SQL Query:

```sql
SELECT
    student,
    marks,
    RANK() OVER (ORDER BY marks DESC) AS rank_value,
    DENSE_RANK() OVER (ORDER BY marks DESC) AS dense_rank_value
FROM students;
```

Output:

| Student | Marks | RANK | DENSE_RANK |
|---|---:|---:|---:|
| Rahul | 95 | 1 | 1 |
| Amit | 90 | 2 | 2 |
| Priya | 90 | 2 | 2 |
| Neha | 85 | 4 | 3 |

**In simple words:** `RANK()` skips positions after ties, whereas `DENSE_RANK()` does not skip any positions.

---

## 2. Kummari Amaresh: What is Scope Chain?

The scope chain in JavaScript is the mechanism through which JavaScript searches for a variable when it is accessed.

When JavaScript cannot find a variable in the current scope, it searches in the outer scope. It continues searching until it finds the variable or reaches the global scope.

**Example:**

```javascript
let city = "Pune";

function outerFunction() {
    let state = "Maharashtra";

    function innerFunction() {
        let area = "Kothrud";

        console.log(area);
        console.log(state);
        console.log(city);
    }

    innerFunction();
}

outerFunction();
```

Output:

```text
Kothrud
Maharashtra
Pune
```

**Explanation:**

1. JavaScript first searches for `area` inside `innerFunction()`.
2. When accessing `state`, it searches inside `innerFunction()` and then finds it in `outerFunction()`.
3. When accessing `city`, it searches in the inner scope, then the outer scope, and finally finds it in the global scope.

This process of searching variables through nested scopes is called the **Scope Chain**.

---

## 3. Kuppireddy Sivashankara Reddy: What is the use of repeat() method in JavaScript strings?

The `repeat()` method is used to repeat a string a specified number of times and return a new string.

It does not modify the original string.

**Syntax:**

```javascript
string.repeat(count);
```

**Example:**

```javascript
let word = "Hello ";

let result = word.repeat(3);

console.log(result);
```

Output:

```text
Hello Hello Hello
```

Another example:

```javascript
let star = "*";

console.log(star.repeat(5));
```

Output:

```text
*****
```

**Important points:**

- The count specifies how many times the string should be repeated.
- The original string remains unchanged.
- A negative count or `Infinity` throws a `RangeError`.
- A count of zero returns an empty string.

---

## 4. Manish Nalumachu: What is the use of API?

API stands for **Application Programming Interface**.

An API acts as a communication bridge between two software applications. It allows one application to request data or services from another application without needing to know its internal implementation.

**Example:**

Suppose we are developing a weather application.

1. Our application sends a request to a weather API.
2. The API processes the request.
3. The weather service sends the requested information back.
4. Our application displays the temperature, humidity, and weather conditions.

**JavaScript Example:**

```javascript
fetch("https://jsonplaceholder.typicode.com/users")
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.log(error));
```

Here:

- `fetch()` sends a request to the API.
- `response.json()` converts the response into JavaScript data.
- `.then()` processes the returned data.
- `.catch()` handles errors.

**Uses of APIs:**

1. Fetching data from external services.
2. Integrating payment gateways.
3. Connecting frontend applications with backend servers.
4. Integrating Google Maps into applications.
5. Connecting different software systems.

---

## 5. Masarpu Jyothish: Few console built-in methods?

JavaScript provides several built-in console methods that help developers debug applications and display information.

Some commonly used methods are:

### 1. console.log()

Displays general information in the console.

```javascript
console.log("Hello World");
```

### 2. console.error()

Displays an error message.

```javascript
console.error("Something went wrong");
```

### 3. console.warn()

Displays a warning message.

```javascript
console.warn("This is a warning");
```

### 4. console.info()

Displays informational messages.

```javascript
console.info("Application started");
```

### 5. console.table()

Displays arrays or objects in a tabular format.

```javascript
let students = [
    { name: "Rahul", age: 22 },
    { name: "Amit", age: 23 }
];

console.table(students);
```

### 6. console.clear()

Clears the console.

```javascript
console.clear();
```

### 7. console.time() and console.timeEnd()

Used to measure how much time a particular operation takes.

```javascript
console.time("Loop");

for (let i = 0; i < 100000; i++) {
    // Some operation
}

console.timeEnd("Loop");
```

### 8. console.count()

Counts how many times a particular label has been called.

```javascript
console.count("Button clicked");
console.count("Button clicked");
console.count("Button clicked");
```

Output:

```text
Button clicked: 1
Button clicked: 2
Button clicked: 3
```

---

## 6. Mohd Saad Shaikh: What is Ternary statement in JavaScript?

The ternary operator is a shorthand way of writing an `if-else` statement.

It evaluates a condition and returns one of two values depending on whether the condition is true or false.

**Syntax:**

```javascript
condition ? expressionIfTrue : expressionIfFalse;
```

**Example:**

```javascript
let age = 20;

let result = age >= 18 ? "Eligible to vote" : "Not eligible to vote";

console.log(result);
```

Output:

```text
Eligible to vote
```

**Equivalent if-else statement:**

```javascript
let age = 20;
let result;

if (age >= 18) {
    result = "Eligible to vote";
} else {
    result = "Not eligible to vote";
}

console.log(result);
```

**In simple words:** The ternary operator checks a condition and selects one of two expressions based on the result.

---

## 7. Moyya Naveen: Difference between while and do-while loop?

Both `while` and `do-while` loops are used to execute a block of code repeatedly as long as a condition is true.

The main difference is when the condition is checked.

### while loop

- Checks the condition before executing the loop body.
- If the condition is false initially, the loop will not execute even once.

**Example:**

```javascript
let i = 1;

while (i <= 3) {
    console.log(i);
    i++;
}
```

Output:

```text
1
2
3
```

### do-while loop

- Executes the loop body first and checks the condition afterwards.
- The loop body executes at least once, even if the condition is false initially.

**Example:**

```javascript
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 3);
```

Output:

```text
1
2
3
```

### Main Differences

| while loop | do-while loop |
|---|---|
| Checks condition first. | Executes code first, then checks condition. |
| May execute zero times. | Executes at least once. |
| Entry-controlled loop. | Exit-controlled loop. |

---

## 8. Mudrakola Sai Pavan: Does var have block scope?

No, `var` does not have block scope. It has **function scope**.

This means a variable declared using `var` inside an `if` block, `for` loop, or another block can be accessed outside that block, as long as it is within the same function.

**Example:**

```javascript
if (true) {
    var message = "Hello World";
}

console.log(message);
```

Output:

```text
Hello World
```

The variable `message` can be accessed outside the `if` block because `var` is not block-scoped.

Now consider `let`:

```javascript
if (true) {
    let message = "Hello World";
}

console.log(message);
```

Output:

```text
ReferenceError: message is not defined
```

This happens because `let` has block scope.

### Difference between var, let and const

| Feature | var | let | const |
|---|---|---|---|
| Scope | Function | Block | Block |
| Redeclaration | Allowed | Not allowed in the same scope | Not allowed in the same scope |
| Reassignment | Allowed | Allowed | Not allowed |
| Hoisting | Yes, initialized with undefined | Yes, but inaccessible before declaration | Yes, but inaccessible before declaration |

**Conclusion:** Prefer `let` and `const` over `var` in modern JavaScript because their block-scoping behaviour makes code easier to understand and maintain.

---

## 9. Neha Sunil Magadum: Use of forEach() method in JavaScript?

The `forEach()` method is used to execute a function once for each element in an array.

It is commonly used when we want to perform an operation on every array element.

**Syntax:**

```javascript
array.forEach(callback);
```

**Example:**

```javascript
let numbers = [10, 20, 30, 40];

numbers.forEach(function(number) {
    console.log(number);
});
```

Output:

```text
10
20
30
40
```

### Using Arrow Function

```javascript
let numbers = [10, 20, 30, 40];

numbers.forEach(number => console.log(number));
```

### Accessing Index

The callback function can receive three arguments:

1. Current element.
2. Index of the current element.
3. Original array.

```javascript
let fruits = ["Apple", "Banana", "Mango"];

fruits.forEach((fruit, index) => {
    console.log(index, fruit);
});
```

Output:

```text
0 Apple
1 Banana
2 Mango
```

**Important points:**

- `forEach()` executes the callback for every element.
- It does not return a new array; its return value is `undefined`.
- It does not support `break` or `continue` to stop or skip iterations.
- Use `map()` when you want to create a new array from the existing array.

---

## 10. Palepu Veerababu: What is a callback function?

A callback function is a function that is passed as an argument to another function and is executed by that function.

Callbacks are commonly used in JavaScript for handling asynchronous operations and event handling.

**Example:**

```javascript
function greet(name) {
    console.log("Hello " + name);
}

function processUserInput(callback) {
    let name = "Varad";

    callback(name);
}

processUserInput(greet);
```

Output:

```text
Hello Varad
```

**Explanation:**

1. We define a function called `greet()`.
2. We pass `greet` as an argument to `processUserInput()`.
3. Inside `processUserInput()`, the callback is executed using `callback(name)`.
4. The `greet()` function receives the name and prints the message.

Here, `greet` is the callback function.

**Another example using setTimeout():**

```javascript
setTimeout(function() {
    console.log("Hello after 2 seconds");
}, 2000);
```

Here, the anonymous function is passed as a callback to `setTimeout()`.

---

## 11. Parameswaran R: Explain Closures in JavaScript?

A closure is created when an inner function remembers and retains access to variables from its outer function's scope, even after the outer function has finished executing.

In simple words, a closure allows a function to remember the environment in which it was created.

**Example:**

```javascript
function outerFunction() {
    let count = 0;

    function innerFunction() {
        count++;
        console.log(count);
    }

    return innerFunction;
}

let counter = outerFunction();

counter();
counter();
counter();
```

Output:

```text
1
2
3
```

**Explanation:**

1. `outerFunction()` creates a variable called `count`.
2. It defines an inner function called `innerFunction()`.
3. The inner function accesses and modifies the `count` variable.
4. `outerFunction()` returns the inner function.
5. Even after `outerFunction()` finishes executing, the returned function remembers the `count` variable.
6. Every time we call `counter()`, the same `count` variable is updated.

### Uses of Closures

1. Data privacy and encapsulation.
2. Maintaining state between function calls.
3. Creating function factories.
4. Implementing counters.
5. Creating callbacks and event handlers.

---

## 12. Pavan Kumar: Ways to implement deep copy in JavaScript?

A deep copy creates a completely independent copy of an object, including its nested objects and arrays.

Changes made to the copied object do not affect the original object.

### 1. Using structuredClone()

This is the recommended built-in approach for many common data types.

```javascript
let original = {
    name: "Varad",
    address: {
        city: "Pune"
    }
};

let copied = structuredClone(original);

copied.address.city = "Mumbai";

console.log(original.address.city);
console.log(copied.address.city);
```

Output:

```text
Pune
Mumbai
```

The nested object is also copied independently.

### 2. Using JSON.parse() and JSON.stringify()

Another common approach is converting an object into a JSON string and then converting it back into an object.

```javascript
let original = {
    name: "Varad",
    address: {
        city: "Pune"
    }
};

let copied = JSON.parse(JSON.stringify(original));

copied.address.city = "Mumbai";

console.log(original.address.city);
console.log(copied.address.city);
```

Output:

```text
Pune
Mumbai
```

**Limitation:** This approach does not preserve values such as `undefined`, functions, symbols, `Date` objects, and several other JavaScript types correctly.

### 3. Using a Recursive Function

We can also implement deep copying manually using recursion.

```javascript
function deepCopy(obj) {
    if (obj === null || typeof obj !== "object") {
        return obj;
    }

    if (Array.isArray(obj)) {
        return obj.map(item => deepCopy(item));
    }

    let copied = {};

    for (let key in obj) {
        if (Object.hasOwn(obj, key)) {
            copied[key] = deepCopy(obj[key]);
        }
    }

    return copied;
}
```

This simple implementation handles nested objects and arrays, but does not handle circular references or special object types such as `Date` and `Map`.

**Conclusion:** `structuredClone()` is generally the preferred option for supported data types. A custom recursive function is useful when we need to understand or control the copying process.

---

## 13. Sunkara Prasanth: In setTimeout() method, if we mention delay = 0, which code will be executed first?

Even if we provide a delay of `0` milliseconds in `setTimeout()`, the callback function does not execute immediately.

The synchronous code executes first. The callback is scheduled to execute later when the call stack is available.

This happens because JavaScript uses the event loop to manage asynchronous operations.

**Example:**

```javascript
console.log("First");

setTimeout(() => {
    console.log("Second");
}, 0);

console.log("Third");
```

Output:

```text
First
Third
Second
```

**Explanation:**

1. `console.log("First")` executes immediately.
2. `setTimeout()` schedules its callback for later execution.
3. `console.log("Third")` executes immediately.
4. Once the synchronous code finishes and the call stack is empty, the event loop allows the timer callback to execute.

Therefore, the output is:

```text
First
Third
Second
```

**Important:** A zero-millisecond delay means the callback can execute as soon as the scheduling and event loop rules allow it. It does not guarantee immediate execution.

---

## 14. Raghu B S: What are Events in JavaScript?

Events are actions or occurrences that happen in the browser and can be detected and handled using JavaScript.

These events can be triggered by users or by the browser itself.

### Common JavaScript Events

1. **click:** Occurs when an element is clicked.
2. **dblclick:** Occurs when an element is double-clicked.
3. **mouseover:** Occurs when the mouse pointer moves over an element.
4. **keydown:** Occurs when a keyboard key is pressed.
5. **keyup:** Occurs when a keyboard key is released.
6. **submit:** Occurs when a form is submitted.
7. **change:** Occurs when the value of an input element changes.
8. **load:** Occurs when a resource or page has finished loading.

### Example: Click Event

HTML:

```html
<button id="myButton">Click Me</button>
```

JavaScript:

```javascript
let button = document.getElementById("myButton");

button.addEventListener("click", function() {
    console.log("Button was clicked!");
});
```

Output when the button is clicked:

```text
Button was clicked!
```

**Explanation:**

1. `getElementById()` selects the button from the HTML document.
2. `addEventListener()` attaches an event listener to the button.
3. When the user clicks the button, the callback function executes.
4. The message is printed in the console.

### Uses of Events

1. Handling button clicks.
2. Validating form inputs.
3. Responding to keyboard actions.
4. Creating interactive web pages.
5. Updating webpage content based on user actions.

**In simple words:** Events allow JavaScript to respond to user interactions and browser activities, making web applications interactive.
