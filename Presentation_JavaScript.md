Presentation Structure

Title: Writing Better JavaScript Code


Have you ever written code that works but is difficult to understand, debug, or maintain?

Explain that writing good code is not just about getting the correct output. It is also about making code readable, reusable, and easy to maintain.
Slide 2: Different Console Methods
Explain that JavaScript provides different console methods to display information and debug programs.
Method	Purpose	Example
console.log()	General output	console.log("Hello")
console.error()	Display errors	console.error("Something went wrong")
console.warn()	Display warnings	console.warn("Low memory")
console.info()	Display informational messages	console.info("Process started")
console.table()	Display arrays or objects as tables	console.table(users)
console.debug()	Display debugging information	console.debug("Debug message")
console.time()	Start measuring execution time	console.time("loop")
console.timeEnd()	End measuring execution time	console.timeEnd("loop")


Demonstration:
console.log("Application started");

console.info("Fetching user details");

console.warn("This feature is deprecated");

console.error("Unable to fetch user details");



Why should we use console.error() instead of displaying every message using console.log()?

Coding Best Practices
Explain that coding best practices are guidelines that help developers write clean, consistent, and maintainable code.
1. Indentation
Indentation means adding spaces at the beginning of lines to show the structure of code.

Bad:
function calculateTotal(price, quantity) {
let total = price * quantity;
if (total > 1000) {
console.log("Expensive");
}
}

Good:
function calculateTotal(price, quantity) {
  let total = price * quantity;

  if (total > 1000) {
    console.log("Expensive");
  }
}

Key message: Consistent indentation makes code easier to read and understand.
2. Variable Naming
Use meaningful names that explain what a variable stores.

Bad:
let x = 25;
let y = 500;
let z = x * y;

Good:
let quantity = 25;
let price = 500;
let totalPrice = quantity * price;

Explain common JavaScript naming conventions:
- Use camelCase for variables and functions.
- Use descriptive names.
- Avoid unnecessary abbreviations.
- Use UPPER_SNAKE_CASE for constants that represent fixed configuration values.
3. Loop Variable Naming
Bad:
for (let i = 0; i < books.length; i++) {
  console.log(books[i].Title);
}

Better:
for (
  let bookIndex = 0;
  bookIndex < books.length;
  bookIndex++
) {
  console.log(books[bookIndex].Title);
}

For a for...of loop:
for (const book of books) {
  console.log(book.Title);
}

Key message: Choose loop variable names that communicate what you're iterating over.
4. Other Coding Best Practices
Cover these briefly:
- Use const by default and let when reassignment is required.
- Avoid using var in modern JavaScript.
- Avoid unnecessary global variables.
- Write small functions that perform one task.
- Avoid repeating the same code.
- Use strict equality (===) instead of loose equality (==) in most situations.
- Add comments when they explain why something is done, not merely what the code does.
- Handle errors properly.


Slide 4: Passing Functions to Other Functions
This is an important concept because it introduces callbacks and higher-order functions.

Explain:
In JavaScript, functions are first-class citizens. This means we can pass functions as arguments to other functions, just like we pass numbers, strings, and objects.

Example:
function greetUser() {
  console.log("Hello!");
}

function processUser(callback) {
  callback();
}

processUser(greetUser);

1. greetUser is defined.
2. processUser accepts a function as an argument.
3. We pass greetUser to processUser.
4. Inside processUser, callback() invokes the passed function.
5. "Hello!" gets printed.
Important distinction:
processUser(greetUser);

Passes the function.
processUser(greetUser());

Calls the function immediately and passes its return value.
Real-world example: Array methods
const numbers = [1, 2, 3, 4, 5];

const doubledNumbers = numbers.map(function (number) {
  return number * 2;
});

console.log(doubledNumbers);

Here, map() accepts a callback function and invokes it for each array element.
Slide 5: Named Functions vs. Anonymous Functions
Named Function
A function that has a name.
function calculateSquare(number) {
  return number * number;
}

console.log(calculateSquare(5));

Anonymous Function
A function without a name.
const calculateSquare = function (number) {
  return number * number;
};

console.log(calculateSquare(5));

Anonymous Function as a Callback
const numbers = [1, 2, 3];

numbers.forEach(function (number) {
  console.log(number);
});


Named Function	Anonymous Function
Has a function name	Does not have its own name
Can be called using its name	Often assigned to a variable or passed as a callback
Useful for reusable operations	Useful for short, specific operations


Mention that arrow functions are another way to write function expressions:
const calculateSquare = (number) => number * number;

Slide 6: Variable Number of Arguments
Sometimes we don't know how many arguments a function will receive.

JavaScript provides the rest parameter (...) to handle this.

Example:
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

Output:
30
60
100

Explain:
- ...numbers collects all remaining arguments into an array.
- We can use loops or array methods on that array.
- The function can accept any number of arguments.
Important: Rest parameters must be the last parameter in a function definition.
Slide 7: Debugging Strategies
Explain:
Debugging is the process of identifying, understanding, and fixing errors in a program.



1. Use console methods
console.log("Function started");
console.log("Current value:", total);
console.error("Invalid input");

2. Use console.table()

Useful when working with arrays of objects.
console.table(books);

3. Use breakpoints

In browser Developer Tools:
- Open the Sources tab.
- Find your JavaScript file.
- Click a line number to set a breakpoint.
- Execute your code.
- Inspect variable values and the call stack.
4. Use debugger
function calculateTotal(price, quantity) {
  debugger;

  const total = price * quantity;

  return total;
}

calculateTotal(100, 5);

When Developer Tools are open, execution pauses at debugger.

5. Read error messages

Understand:
- Error type.
- Error message.
- File name.
- Line number.
Don't randomly change code without understanding the error.
Slide 8: Practical Demonstration
Bring all the concepts together using a small example.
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

Point out:
- Meaningful variable names.
- Proper indentation.
- Named function.
- Anonymous callback functions.
- Passing a function to map() and reduce().
- Rest parameters.
- Console methods.
Slide 9: Conclusion
End with this message:
Good developers don't just write code that works. They write code that other developers can understand, maintain, debug, and improve.
