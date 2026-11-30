1. What is STRING_AGG() in SQL?
Asked by: Kiran B L

STRING_AGG() is an aggregate function that combines values from multiple rows into a single string, separated by a delimiter.
Example
Suppose a students table contains:
name
Rahul
Amit
Priya


SELECT STRING_AGG(name, ', ')
FROM students;
Output:
Rahul, Amit, Priya
You can also combine values grouped by another column:
SELECT department, STRING_AGG(name, ', ')
FROM employees
GROUP BY department;
Use: Display multiple records as one comma-separated string.
2. Difference between Mutable and Immutable Data
Asked by: Kummari Amaresh
- Mutable: An object whose contents can be changed after creation.
- Immutable: An object whose contents cannot be changed after creation.
Mutable	Immutable
List	Tuple
Dictionary	String
Set	Integer
	Float
	Boolean


Mutable example
numbers = [1, 2, 3]
numbers[0] = 100

print(numbers)
Output:
[100, 2, 3]
Immutable example
name = "Python"
name[0] = "J"
This raises a TypeError because strings are immutable.

However, you can assign a new string to the variable:
name = "Python"
name = "Jython"

print(name)
Output:
Jython
3. Difference between Margin and Padding
Asked by: Kuppireddy Sivashankara Reddy
- Margin: Space outside an element's border.
- Padding: Space between the content and the element's border.
.box {
    margin: 20px;
    padding: 30px;
    border: 2px solid black;
}
Visual representation
       MARGIN (outside spacing)
    ┌──────────────────────────┐
    │          BORDER          │
    │   ┌──────────────────┐   │
    │   │     PADDING      │   │
    │   │     CONTENT      │   │
    │   │                  │   │
    │   └──────────────────┘   │
    └──────────────────────────┘
Real-life analogy: Margin is the distance between two boxes. Padding is the space inside a box between the content and its walls.
4. What is the use of flex: 1?
Asked by: Manish Nalumachu

flex: 1 allows a flex item to grow and occupy the available space inside its flex container.
<div class="container">
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
    <div class="box">Box 3</div>
</div>
.container {
    display: flex;
}

.box {
    flex: 1;
    border: 1px solid black;
    padding: 20px;
}
All three boxes share the available space equally.

If only one item has flex: 1, that item generally occupies the remaining space:
.box1 {
    width: 100px;
}

.box2 {
    flex: 1;
}

.box3 {
    width: 100px;
}
Here, Box 2 takes the remaining available space.

Technically, flex: 1 is shorthand for a flex-grow, flex-shrink, and flex-basis configuration, commonly equivalent to 1 1 0%.
5. What is CSS Specificity?
Asked by: Masarpu Jyothish

CSS specificity determines which CSS rule is applied when multiple rules target the same element.
General priority
1. Inline styles
2. ID selectors
3. Class, attribute, and pseudo-class selectors
4. Element and pseudo-element selectors
Example
<p id="text" class="paragraph">Hello World</p>
p {
    color: green;
}

.paragraph {
    color: blue;
}

#text {
    color: red;
}
The text will be red because the ID selector has higher specificity than the class and element selectors.
Specificity examples
Selector	Specificity
p	0-0-1
.paragraph	0-1-0
#text	1-0-0
p.paragraph	0-1-1
#text .paragraph	1-1-0


If specificity is equal, the rule declared later generally wins.
6. Difference between DATE and TIMESTAMP in PostgreSQL
Asked by: Mohd Saad Shaikh
- DATE: Stores a calendar date without a time component.
- TIMESTAMP: Stores date and time.
DATE	TIMESTAMP
Date only	Date and time
2026-11-30	2026-11-30 18:30:45
No time component	Includes hours, minutes, seconds, and fractional seconds


Example
CREATE TABLE events (
    event_date DATE,
    event_time TIMESTAMP
);
Insert data:
INSERT INTO events
VALUES (
    '2026-11-30',
    '2026-11-30 18:30:45'
);
PostgreSQL also supports TIMESTAMP WITH TIME ZONE (TIMESTAMPTZ) for timezone-aware handling of instants.
7. How to achieve curved borders in HTML and CSS?
Asked by: Moyya Naveen

Use the CSS property border-radius to create rounded corners.
Example
<div class="box">
    Curved Border
</div>
.box {
    width: 200px;
    height: 100px;
    border: 2px solid black;
    border-radius: 20px;
}
Different values
border-radius: 10px;     /* Slightly curved */
border-radius: 20px;     /* Rounded corners */
border-radius: 50%;      /* Circle/ellipse depending on dimensions */
border-radius: 50px 0;   /* Alternating curved corners */
Create a circle
.circle {
    width: 100px;
    height: 100px;
    border-radius: 50%;
    background-color: blue;
}
8. How can I get the number of days in a month from a date in SQL?
Asked by: Mudrakola Sai Pavan

In PostgreSQL, use DATE_TRUNC(), interval arithmetic, and EXTRACT().
Example
SELECT EXTRACT(
    DAY FROM (
        DATE_TRUNC('month', DATE '2026-11-15')
        + INTERVAL '1 month'
        - INTERVAL '1 day'
    )
);
Output:
30
Logic
1. DATE_TRUNC('month', date) gets the first day of that month.
2. Add one month to get the first day of the next month.
3. Subtract one day to get the last day of the current month.
4. EXTRACT(DAY FROM ...) returns the day number, which equals the number of days in that month.
This method also handles leap years.
9. What is a table in SQL?
Asked by: Neha Sunil Magadum

A table is a database structure that stores related data in rows and columns.
Example: employees
employee_id	name	salary
1	Rahul	30000
2	Priya	40000
3	Amit	35000


- Column: Represents an attribute or property.
- Row: Represents one record.
- Table: A collection of related records.
Create a table
CREATE TABLE employees (
    employee_id INT,
    name VARCHAR(100),
    salary NUMERIC
);
Insert a record
INSERT INTO employees
VALUES (1, 'Rahul', 30000);
Retrieve records
SELECT * FROM employees;
10. Difference between Flexbox and Grid
Asked by: Palepu Veerababu

Both are CSS layout systems.
Flexbox	Grid
One-dimensional layout	Two-dimensional layout
Works primarily with a row or column	Handles rows and columns together
Great for navigation bars and alignment	Great for complex page layouts
Content-oriented	Layout-oriented


Flexbox example
.container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
Use Flexbox for:
- Navigation bars
- Buttons
- Horizontal or vertical alignment
- Cards in a row
Grid example
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 20px;
}
Use Grid for:
- Page layouts
- Image galleries
- Dashboards
- Rows and columns together
Remember: Flexbox is mainly one-dimensional; Grid is two-dimensional.
11. What are the four pillars of OOP?
Asked by: Parameswaran R

The four pillars of Object-Oriented Programming (OOP) are:
1. Encapsulation
Wrapping data and methods together within a class and controlling access to the data.
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance
2. Inheritance
One class can reuse and extend the properties and methods of another class.
class Animal:
    def eat(self):
        print("Eating")

class Dog(Animal):
    pass

dog = Dog()
dog.eat()
3. Polymorphism
The same interface or method name can behave differently for different objects.
class Dog:
    def sound(self):
        print("Bark")

class Cat:
    def sound(self):
        print("Meow")

for animal in [Dog(), Cat()]:
    animal.sound()
4. Abstraction
Hiding implementation details and exposing only essential functionality.

Real-life example: When driving a car, we use the steering wheel and accelerator without needing to understand the engine's internal working.
12. How do you reset default margin and padding?
Asked by: Pavan Kumar

Browsers apply default margin and padding to some HTML elements. We can reset them using CSS.
Simple reset
* {
    margin: 0;
    padding: 0;
}
Commonly used reset
*,
*::before,
*::after {
    box-sizing: border-box;
}

body {
    margin: 0;
}

h1,
h2,
h3,
p {
    margin: 0;
}

ul,
ol {
    padding: 0;
}
Why use box-sizing: border-box?
It makes an element's declared width include its padding and border, making layouts easier to calculate.
13. Why do merge conflicts happen?
Asked by: Shakthivel

A merge conflict occurs when Git cannot automatically combine changes from different branches.
Common causes
- Two developers modify the same lines in the same file.
- One developer deletes a file while another modifies it.
- Git cannot determine which changes should be kept.
Example
Branch A:
name = "Rahul"
Branch B:
name = "Priya"
When Git tries to merge these changes, it cannot decide which value is correct.

Git may display conflict markers like:
<<<<<<< HEAD
name = "Rahul"
=======
name = "Priya"
>>>>>>> feature-branch
How to resolve it
Edit the file and keep the correct version (or combine the changes):
name = "Rahul"
Then mark the conflict as resolved and commit:
git add filename
git commit
How to reduce merge conflicts
- Pull the latest changes frequently.
- Communicate with teammates.
- Avoid editing the same files simultaneously when possible.
- Keep branches small and merge frequently.
