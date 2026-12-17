JavaScript & Web Development – Questions and Answers
Beginner-friendly explanations with examples for cohort discussion and interview preparation.
1. Kiran B L: What is the difference between mouseover and mouseenter?
Both events occur when the mouse pointer enters an element, but they behave differently.
- mouseover: Triggers when the mouse enters an element or any of its child elements.
- mouseenter: Triggers only when the mouse enters the element itself. It does not trigger again when moving over its child elements.
Example
const box = document.querySelector(".box");

box.addEventListener("mouseover", () => {
    console.log("Mouse over");
});

box.addEventListener("mouseenter", () => {
    console.log("Mouse entered");
});
Key difference: mouseover bubbles, whereas mouseenter does not bubble.
2. Kummari Amaresh: What is response.ok in Fetch API?
response.ok is a property of the Fetch API response object.

It returns:
- true if the HTTP status code is between 200 and 299.
- false for other HTTP status codes.
Example
fetch("https://dummyjson.com/products")
    .then(response => {
        if (!response.ok) {
            throw new Error("Something went wrong");
        }

        return response.json();
    })
    .then(data => console.log(data))
    .catch(error => console.log(error));
Why is it useful?

Fetch does not automatically reject a promise for HTTP errors like 404 or 500. Therefore, we use response.ok to check whether the HTTP request was successful.
3. Kuppireddy Sivashankara Reddy: How can we check whether an API is working using a browser?
We can check an API directly using a browser.
Steps
1. Open Chrome or Firefox.
2. Enter the API endpoint in the address bar.
3. Press Enter.
4. Check the response.
For example:
https://dummyjson.com/products
If the API is working, the browser displays a JSON response containing product information.

We can also use the browser's Developer Tools:
1. Press F12.
2. Open the Network tab.
3. Reload the page.
4. Select the API request.
5. Check the status code and response.
Common HTTP status codes
Status	Meaning
200	OK
201	Created
400	Bad Request
401	Unauthorized
403	Forbidden
404	Not Found
500	Internal Server Error
4. Manish Nalumachu: What is the difference between monolithic architecture and microservices architecture?
These are two approaches to designing software applications.
Monolithic Architecture
The entire application is developed as a single unit.

For example, an e-commerce application might have:
- User management
- Product management
- Payments
- Orders
All these modules are part of one application.
Microservices Architecture
The application is divided into smaller, independent services.

For example:
- User Service
- Product Service
- Payment Service
- Order Service
Each service can be developed, deployed and maintained independently.
Comparison
Monolithic	Microservices
Single application	Multiple independent services
Usually deployed together	Can be deployed independently
Easier to start developing	More complex to manage
Scaling often affects the whole application	Individual services can be scaled
Suitable for smaller applications	Useful for large, complex applications
Real-life example:

Think of a restaurant.
- Monolithic: One person handles cooking, billing and serving.
- Microservices: Different people independently handle cooking, billing and serving.
5. Masarpu Jyothish: What are the best coding practices listed in LMS?
Coding practices help us write code that is readable, maintainable and easier to debug.

Some important coding practices are:
1. Meaningful variable names: Use descriptive names instead of unclear names.
   // Bad
   let x = 10;
   
   // Good
   let totalPrice = 10;
2. Proper indentation: Maintain consistent spacing and formatting.
3. Avoid code duplication: Reuse functions instead of writing the same logic repeatedly.
4. Use functions: Divide large programs into smaller, reusable functions.
5. Follow naming conventions: Use camelCase for JavaScript variables and functions.
6. Write comments: Explain complex logic wherever necessary.
7. Use const and let: Avoid using var unnecessarily.
8. Handle errors: Use appropriate error-handling mechanisms such as try...catch.
9. Keep functions focused: A function should ideally perform one specific responsibility.
10. Maintain proper file structure: Organize code into separate files based on responsibilities.
Goal: Write code that other developers can easily understand, modify and maintain.
6. Mohd Saad Shaikh: Can await be used outside an async function?
Yes, but it depends on the environment.

Traditionally, await can only be used inside an async function.
Example
async function getData() {
    const response = await fetch(
        "https://dummyjson.com/products"
    );

    const data = await response.json();

    console.log(data);
}

getData();
However, modern JavaScript also supports Top-Level Await.

It can be used directly inside JavaScript modules without an async function.
Example
const response = await fetch(
    "https://dummyjson.com/products"
);

const data = await response.json();

console.log(data);
Important: Top-level await works in JavaScript modules (ES modules), not in traditional non-module scripts.
7. Moyya Naveen: What is client-server architecture?
Client-server architecture is a software architecture in which two components communicate with each other.
- Client: Requests information or services.
- Server: Receives requests, processes them and sends responses.
Example
When you open an online shopping website:
1. Your browser acts as the client.
2. It sends a request to the server.
3. The server processes the request.
4. The server retrieves the required product information.
5. The server sends the response.
6. Your browser displays the products.
Simple representation
Client (Browser)
       |
       | HTTP Request
       |
       v
     Server
       |
       | Processes Request
       |
       v
    Database
       |
       | Data
       |
       v
     Server
       |
       | HTTP Response
       |
       v
Client (Browser)
Examples include websites, mobile applications and online banking applications.
8. Mudrakola Sai Pavan: What is the difference between a parameter and an argument?
Both are related to functions.
- Parameter: A variable defined in a function declaration.
- Argument: The actual value passed to the function when calling it.
Example
function add(a, b) {
    return a + b;
}

add(10, 20);
Here:
- a and b are parameters.
- 10 and 20 are arguments.
Easy way to remember: Parameters are placeholders; arguments are actual values.
9. Neha Sunil Magadum: What are the different states of a Promise in JavaScript?
A Promise represents the eventual completion or failure of an asynchronous operation.

A Promise has three states:
1. Pending: The operation is still in progress.
2. Fulfilled: The operation completed successfully.
3. Rejected: The operation failed.
Example
const myPromise = new Promise((resolve, reject) => {
    const success = true;

    if (success) {
        resolve("Operation successful");
    } else {
        reject("Operation failed");
    }
});

myPromise
    .then(result => console.log(result))
    .catch(error => console.log(error));
Promise state transition
          Pending
          /     \
         /       \
   Fulfilled   Rejected
Important: Once a Promise becomes fulfilled or rejected, its state cannot change again. These are called settled states.
10. Palepu Veerababu: What are some commonly used authorization mechanisms?
Authorization determines what an authenticated user is allowed to access or perform.

Some commonly used authorization mechanisms are:
1. Role-Based Access Control (RBAC)
Permissions are assigned based on user roles.

Example:
- Admin: Can create, update and delete users.
- Employee: Can view assigned tasks.
2. Attribute-Based Access Control (ABAC)
Access is granted based on attributes such as department, location, role or time.

Example: An employee can access company resources only during working hours.
3. Access Control Lists (ACL)
A list specifies which users or groups can access a particular resource.

Example: Only specific users can access a particular file.
4. Permission-Based Authorization
Users receive specific permissions.

Example:
- Read
- Write
- Update
- Delete
Important distinction:
- Authentication: Verifies who you are.
- Authorization: Determines what you are allowed to do.
11. Parameswaran R: What is the difference between a named function and an anonymous function?
Named Function
A function that has a name.
function greet() {
    console.log("Hello");
}

greet();
Here, greet is the function name.
Anonymous Function
A function that does not have a name.
const greet = function() {
    console.log("Hello");
};

greet();
Here, the function itself has no name, although it is assigned to the variable greet.
Comparison
Named Function	Anonymous Function
Has a function name	Does not have its own name
Can be called using its name	Usually accessed through a variable or passed directly
Supports function declaration hoisting	Function expressions are not hoisted in the same way
Where are anonymous functions commonly used?
- Callbacks
- Event listeners
- Array methods such as map() and filter()
12. Pavan Kumar: What is event capturing in JavaScript?
Event capturing is one of the phases of event propagation in JavaScript.

When an event occurs inside nested HTML elements, the event travels through three phases:
1. Capturing phase
2. Target phase
3. Bubbling phase
During capturing, the event travels from the outermost element towards the target element.
Example
<div id="parent">
    <button id="child">Click Me</button>
</div>
document.querySelector("#parent")
    .addEventListener("click", () => {
        console.log("Parent clicked");
    }, true);

document.querySelector("#child")
    .addEventListener("click", () => {
        console.log("Child clicked");
    }, true);
When we click the button, the output is:
Parent clicked
Child clicked
The third argument true enables event capturing.

Remember:
- Capturing: Parent → Child
- Bubbling: Child → Parent
13. Raghu B S: What will be the output of "10" + 10 in JavaScript?
Output:
"1010"
Why?
JavaScript uses the + operator for both addition and string concatenation.

When one operand is a string, the other operand is converted into a string.

Therefore:
"10" + 10
Becomes:
"10" + "10"
Result:
"1010"
Compare this with:
"10" - 10
Output:
0
This happens because the subtraction operator performs numeric conversion.
14. Shakthivel: What are some commonly used console methods in JavaScript?
Console methods help developers debug and inspect their applications.
1. console.log()
Displays normal messages.
console.log("Hello World");
2. console.error()
Displays error messages.
console.error("Something went wrong");
3. console.warn()
Displays warning messages.
console.warn("This is a warning");
4. console.table()
Displays arrays or objects in tabular format.
const students = [
    { name: "Amit", age: 22 },
    { name: "Rahul", age: 24 }
];

console.table(students);
5. console.info()
Displays informational messages.
console.info("Application started");
6. console.clear()
Clears the console.
console.clear();
7. console.count()
Counts how many times a particular label is called.
console.count("Button Clicked");
console.count("Button Clicked");
Output:
Button Clicked: 1
Button Clicked: 2
8. console.time() and console.timeEnd()
Measure how long a piece of code takes to execute.
console.time("Execution");

for (let i = 0; i < 100000; i++) {
    // Some operation
}

console.timeEnd("Execution");
15. Sunkara Prasanth: What is CSS specificity?
CSS specificity determines which CSS rule gets applied when multiple CSS rules target the same HTML element.
Example
HTML:
<p id="heading" class="text">Hello World</p>
CSS:
p {
    color: blue;
}

.text {
    color: green;
}

#heading {
    color: red;
}
Output: The text appears red because the ID selector has higher specificity.
CSS Specificity Priority
Selector	Specificity
Inline styles	1000
ID selector (#id)	100
Class selector (.class)	10
Element selector (p, h1)	1
Universal selector (*)	0
For example:
#heading {
    color: red;
}

.text {
    color: green;
}
The ID selector wins because its specificity is higher.
Important points
- !important can override normal specificity rules.
- If two selectors have equal specificity, the rule appearing later generally wins.
- Specificity is calculated by comparing selector components, not simply by adding arbitrary priorities.
