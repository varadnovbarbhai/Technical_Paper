# AGENDA

# JavaScript Topics

## 1. Different Console Methods
- `console.log()`
- `console.error()`
- `console.info()`
- `console.warn()`
- Other Console Methods

## 2. All Best Practices Mentioned on the LMS
- Indentation
- Variable Naming
- Loop Variable Naming
- Other Coding Best Practices

## 3. Passing Functions to Other Functions and Invoking Them on Demand

## 4. Named Functions vs. Anonymous Functions

## 5. Variable Number of Arguments Passed to Functions

## 6. Debugging Strategies

____________________________________________________________________________________________






### Have you ever written code that works but is difficult to understand, debug, or maintain?

Writing good code is not just about getting the correct output. It is
also about making code:

-   Readable
-   Reusable
-   Easy to debug
-   Easy to maintain

**Key message:** Good code should work well and be easy for other
developers to understand.

------------------------------------------------------------------------

## Slide 2: Different Console Methods

JavaScript provides different console methods to display information and
debug programs.

  -----------------------------------------------------------------------------------------
  Method                  Purpose                 Example
  ----------------------- ----------------------- -----------------------------------------
  `console.log()`         General output          `console.log("Hello")`

  `console.error()`       Display errors          `console.error("Something went wrong")`

  `console.warn()`        Display warnings        `console.warn("Low memory")`

  `console.info()`        Display informational   `console.info("Process started")`
                          messages                

  `console.table()`       Display arrays or       `console.table(users)`
                          objects as tables       

  `console.debug()`       Display debugging       `console.debug("Debug message")`
                          information             

  `console.time()`        Start measuring         `console.time("loop")`
                          execution time          

               
  -----------------------------------------------------------------------------------------

### Demonstration

``` javascript
console.log("Application started");

console.info("Fetching user details");

console.warn("This feature is deprecated");

console.error("Unable to fetch user details");
```


**Why should we use `console.error()` instead of displaying every
message using `console.log()`?**

`console.error()` clearly identifies errors in the console and helps
distinguish them from normal output. Browser developer tools may also
display errors differently, making them easier to find.

------------------------------------------------------------------------

## Slide 3: Coding Best Practices

Coding best practices are guidelines that help developers write clean,
consistent, and maintainable code.

### 1. Indentation

Indentation means adding spaces at the beginning of lines to show the
structure of code.

**Bad:**

``` javascript
function calculateTotal(price, quantity) {
let total = price * quantity;
if (total > 1000) {
console.log("Expensive");
}
}
```

**Good:**

``` javascript
function calculateTotal(price, quantity) {
  let total = price * quantity;

  if (total > 1000) {
    console.log("Expensive");
  }
}
```

**Key message:** Consistent indentation makes code easier to read and
understand.

### 2. Variable Naming

Use meaningful names that explain what a variable stores.

**Bad:**

``` javascript
let x = 25;
let y = 500;
let z = x * y;
```

**Good:**

``` javascript
let quantity = 25;
let price = 500;
let totalPrice = quantity * price;
```

Common JavaScript naming conventions:

-   Use `camelCase` for variables and functions.
-   Choose descriptive names.
-   Avoid unnecessary abbreviations.
-   Use `UPPER_SNAKE_CASE` for constants that represent fixed
    configuration values.

    Naming conventions are standard ways of naming variables, functions, classes, and constants in programming.

Here are the most common naming conventions used in JavaScript:
1. camelCase
- First word starts with a lowercase letter.
- Every subsequent word starts with an uppercase letter.
- Commonly used for variables and functions.
let firstName = "Varad";
let totalPrice = 500;

function calculateTotalPrice() {
  // logic
}

2. PascalCase
- Every word starts with an uppercase letter.
- Commonly used for classes and constructors.
class StudentDetails {
  constructor(firstName) {
    this.firstName = firstName;
  }
}

3. snake_case
- All letters are lowercase.
- Words are separated by underscores.
let first_name = "Varad";
let total_price = 500;

Common in Python, but less common in JavaScript.
4. UPPER_SNAKE_CASE
- All letters are uppercase.
- Words are separated by underscores.
- Commonly used for constants representing fixed configuration values.
const MAX_RETRY_COUNT = 5;
const API_BASE_URL = "https://example.com";


What should you remember?
JavaScript:
- Variables and functions → camelCase
- Classes → PascalCase
- Constants → UPPER_SNAKE_CASE
Python:
- Variables and functions → snake_case
- Classes → PascalCase
- Constants → UPPER_SNAKE_CAS

### 3. Loop Variable Naming

**Less descriptive:**

``` javascript
for (let i = 0; i < books.length; i++) {
  console.log(books[i].Title);
}
```

**More descriptive:**

``` javascript
for (
  let bookIndex = 0;
  bookIndex < books.length;
  bookIndex++
) {
  console.log(books[bookIndex].Title);
}
```

With a `for...of` loop:

``` javascript
for (const book of books) {
  console.log(book.Title);
}
```

**Key message:** Choose loop variable names that communicate what you're
iterating over.

### 4. Other Coding Best Practices

-   Use `const` by default and `let` when reassignment is required.
-   Avoid using `var` in modern JavaScript.
-   Avoid unnecessary global variables.
-   Write small functions that perform one task.
-   Avoid repeating the same code.
-   Use strict equality (`===`) instead of loose equality (`==`) in most
    situations.
-   Add comments when they explain why something is done, not merely
    what the code does.
-   Handle errors properly.

------------------------------------------------------------------------

## Slide 4: Passing Functions to Other Functions

This is an important concept because it introduces callbacks and
higher-order functions.

### What does it mean?

In JavaScript, functions are **first-class citizens**. This means we can
pass functions as arguments to other functions, just like we pass
numbers, strings, and objects.

### Example

``` javascript
function greetUser() {
  console.log("Hello!");
}

function processUser(callback) {
  callback();
}

processUser(greetUser);
```

### How does it work?

1.  `greetUser` is defined.
2.  `processUser` accepts a function as an argument.
3.  We pass `greetUser` to `processUser`.
4.  Inside `processUser`, `callback()` invokes the passed function.
5.  `"Hello!"` gets printed.

### Important distinction

``` javascript
processUser(greetUser);
```

Passes the function itself.

``` javascript
processUser(greetUser());
```

Calls the function immediately and passes its return value.

### Real-world example: Array methods

``` javascript
const numbers = [1, 2, 3, 4, 5];

const doubledNumbers = numbers.map(function (number) {
  return number * 2;
});

console.log(doubledNumbers);
```

Here, `map()` accepts a callback function and invokes it for each array
element.

------------------------------------------------------------------------

## Slide 5: Named Functions vs. Anonymous Functions

### Named Function

A function that has a name.

``` javascript
function calculateSquare(number) {
  return number * number;
}

console.log(calculateSquare(5));
```

### Anonymous Function

A function expression that does not have its own name.

``` javascript
const calculateSquare = function (number) {
  return number * number;
};

console.log(calculateSquare(5));
```

### Anonymous Function as a Callback

``` javascript
const numbers = [1, 2, 3];

numbers.forEach(function (number) {
  console.log(number);
});
```

### Comparison

  -----------------------------------------------------------------------
  Named Function                      Anonymous Function
  ----------------------------------- -----------------------------------
  Has a function name                 Does not have its own name

  Can be called using its name        Often assigned to a variable or
                                      passed as a callback

  Useful for reusable operations      Useful for short, specific
                                      operations
  -----------------------------------------------------------------------

### Arrow Functions

Arrow functions are another way to write function expressions.

``` javascript
const calculateSquare = (number) => number * number;
```

------------------------------------------------------------------------

## Slide 6: Variable Number of Arguments

Sometimes we don't know how many arguments a function will receive.

JavaScript provides the **rest parameter (`...`)** to handle this.

### Example

``` javascript
function calculateSum(...numbers) {
  let sum = 0;

  for (const number of numbers) {
    sum += number;
  }

  return sum;
}

console.log(calculateSum(10, 20));
console.log(calculateSum(10, 20, 30));
console.log(calculateSum(10, 20, 30, 40));
```

### Output

``` text
30
60
100
```

### Explanation

-   `...numbers` collects all remaining arguments into an array.
-   We can use loops or array methods on that array.
-   The function can accept any number of arguments.
-   Rest parameters must be the last parameter in a function definition.

------------------------------------------------------------------------

## Slide 7: Debugging Strategies

Debugging is the process of identifying, understanding, and fixing
errors in a program.

### 1. Use Console Methods

``` javascript
console.log("Function started");
console.log("Current value:", total);
console.error("Invalid input");
```

### 2. Use `console.table()`

Useful when working with arrays of objects.

``` javascript
console.table(books);
```

### 3. Use Breakpoints

In browser Developer Tools:

1.  Open the **Sources** tab.
2.  Find your JavaScript file.
3.  Click a line number to set a breakpoint.
4.  Execute your code.
5.  Inspect variable values and the call stack.

### 4. Use `debugger`

``` javascript
function calculateTotal(price, quantity) {
  debugger;

  const total = price * quantity;

  return total;
}

calculateTotal(100, 5);
```

When Developer Tools are open, execution pauses at the `debugger`
statement.

### 5. Read Error Messages

Understand:

-   Error type.
-   Error message.
-   File name.
-   Line number.

**Important:** Don't randomly change code without understanding the
error. Read the message, locate the problem, and investigate it
systematically.

------------------------------------------------------------------------

## Slide 8: Practical Demonstration

Bring all the concepts together using a small example.

``` javascript
const books = [
  { title: "Book A", price: 200 },
  { title: "Book B", price: 500 },
  { title: "Book C", price: 300 },
];

function calculateTotalPrice(...prices) {
  return prices.reduce(function (total, price) {
    return total + price;
  }, 0);
}

const bookPrices = books.map(function (book) {
  return book.price;
});

const totalPrice = calculateTotalPrice(...bookPrices);

console.table(books);
console.info("Total price:", totalPrice);
```

### Concepts demonstrated

-   Meaningful variable names.
-   Proper indentation.
-   A named function.
-   Anonymous callback functions.
-   Passing a function to `map()` and `reduce()`.
-   Rest parameters.
-   Console methods.

### Expected output

The table displays the three books and their prices. The informational
message displays:

``` text
Total price: 1000
```

------------------------------------------------------------------------

## Slide 9: Conclusion

> Good developers don't just write code that works. They write code that
> other developers can understand, maintain, debug, and improve.

### Final takeaway

Writing better JavaScript is not about following rules blindly. It is
about building habits that make our code easier to work with --- both
for ourselves and for the developers who work with us.
