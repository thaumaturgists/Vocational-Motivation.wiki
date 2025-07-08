# Study Guide Creation Instructions

## Overview
This guide provides a structured approach to creating a comprehensive study guide using folders and markdown files. It will help you organize your content effectively and facilitate the generation of HTML documents.

---

## Step-by-Step Instructions

### 1. Organizing Your Study Guide

#### 1.1 Folder Structure
Create a well-organized folder structure for your study materials. Here’s a recommended layout:

```
1/
  ├── 1.1/
  │   ├── 1.1.1.txt
  │   ├── 1.1.2.txt
  │   └── ...
  └── 1.2/
      ├── 1.2.1.txt
      └── ...
2/
  └── ...
```

### 2. Content Format

#### 2.1 Using Markdown
Store your content in markdown format within the text files. Markdown is preferred for its simplicity and ease of use when prompting for information.

### 3. Building Your HTML

#### 3.1 Section-by-Section Development
You can build your HTML document section by section. Once you have completed all sections, revisit your text files to create or prompt for questions and answers.

### 4. Document Structure

#### 4.1 Title and Topics
Start with a document that replaces "Quiz Title Here" with your actual title. Structure your topics as follows:

```
1.0              (Your Quiz Title Here h1)
  ├── 1.1        (Your Topic Here h2)
  │   ├── 1.1.1  (Your Sub Topic Here)
  │   └── ...
  ├── 1.2
  └── 1.3
2.0
  └──...
3.0
  └──...
```
---
#### 4.2 Prompting
I used this prompt to get the given information
```
CIW-JavaScript-Specialist-Exam
• Gathering information for exam.
• Requires revision and addition.
-------------------------------------------

2.5 Create and Use Custom JavaScript Objects
2.5.1 Creating a Custom Object

simple-example-here

more-complex-example-here

This is a constructor function.


Study Guide: Section 2.5.1 - Creating Custom JavaScript Objects
Introduction to Custom Objects:
In JavaScript, you can create custom objects to represent complex data structures or entities. These objects can have properties and methods that define their behavior.
Creating Custom Objects Using Object Literal:

simple-example-here


more-complex-example-here


Creating Custom Objects Using Constructor Functions:

simple-example-here


more-complex-example-here


Creating Custom Objects Using ES6 Classes:

simple-example-here


more-complex-example-here
```
#### and you may get an output like this:
```
Here's a structured study guide for Section 2.5.1 on creating custom JavaScript objects, including simple and more complex examples for each method of creation.

### Study Guide: Section 2.5.1 - Creating Custom JavaScript Objects

#### Introduction to Custom Objects
In JavaScript, custom objects allow you to represent complex data structures or entities. These objects can encapsulate both properties (data) and methods (functions) that define their behavior.

---

### Creating Custom Objects

#### 1. Using Object Literals

**Simple Example:**
-javascript
const car = {
    make: 'Toyota',
    model: 'Camry',
    year: 2020,
    start: function() {
        console.log('Car started');
    }
};

car.start(); // Output: Car started
-js

**More Complex Example:**
-javascript
const student = {
    name: 'John Doe',
    age: 21,
    courses: ['Math', 'Science', 'History'],
    enroll: function(course) {
        this.courses.push(course);
        console.log(`${this.name} has enrolled in ${course}`);
    }
};

student.enroll('Art'); // Output: John Doe has enrolled in Art
console.log(student.courses); // Output: ['Math', 'Science', 'History', 'Art']
-js

---

#### 2. Using Constructor Functions

**Simple Example:**
-javascript
function Person(name, age) {
    this.name = name;
    this.age = age;
    this.greet = function() {
        console.log(`Hello, my name is ${this.name}`);
    };
}

const person1 = new Person('Alice', 30);
person1.greet(); // Output: Hello, my name is Alice
-js

**More Complex Example:**
-javascript
function Book(title, author, year) {
    this.title = title;
    this.author = author;
    this.year = year;
    this.getSummary = function() {
        return `${this.title} was written by ${this.author} in ${this.year}.`;
    };
}

const book1 = new Book('1984', 'George Orwell', 1949);
console.log(book1.getSummary()); // Output: 1984 was written by George Orwell in 1949.
-js

---

#### 3. Using ES6 Classes

**Simple Example:**
-javascript
class Animal {
    constructor(name, species) {
        this.name = name;
        this.species = species;
    }

    speak() {
        console.log(`${this.name} makes a noise.`);
    }
}

const dog = new Animal('Rex', 'Dog');
dog.speak(); // Output: Rex makes a noise.
-js

**More Complex Example:**
-javascript
class Vehicle {
    constructor(make, model, year) {
        this.make = make;
        this.model = model;
        this.year = year;
    }

    getDetails() {
        return `${this.year} ${this.make} ${this.model}`;
    }
}

class Car extends Vehicle {
    constructor(make, model, year, doors) {
        super(make, model, year);
        this.doors = doors;
    }

    getCarDetails() {
        return `${this.getDetails()} with ${this.doors} doors.`;
    }
}

const myCar = new Car('Honda', 'Civic', 2022, 4);
console.log(myCar.getCarDetails()); // Output: 2022 Honda Civic with 4 doors.
-js

---

### Summary
- **Object Literals** are a quick way to create objects with properties and methods.
- **Constructor Functions** allow for the creation of multiple instances of an object type.
- **ES6 Classes** provide a more modern syntax for creating objects and support inheritance.

This guide should help you understand how to create and use custom JavaScript objects effectively.
```

#### 4.2 Usage

You can trim and review the new content, remember simple is always better, and leave what only you need to use in your HTML.

You may put your new content with the HTML template below.

### 5. HTML Template

#### 5.1 Using the HTML Template
After replacing "Your Topic Here," you can create your desired HTML or ask AI tools to assist you using the provided template. Here’s a reference HTML structure:

```html
<section class="container">
    <h2>Your Topic Here</h2> 
    <h3 class="toggle" onclick="toggleContent('content1')"><a href="#1">Summary & Quick Review</a></h3>
    <div class="content" id="content1">
        <article class="section">
            <h4 id="a123">1.2.3 Sub Topic</h4>
            <ul>
                <li>Point 1</li>
                <li>Point 2</li>
                <li>Point 3</li>
                <ul>
                    <li><strong></strong></li>
                </ul>
                <li>Example of the topic here:</li>
            </ul>
            <pre>
            <code>
                // topic's example code here
            </code>
            </pre>
        </article>

        <article class="section">
            <h4 id="456">4.5.6 Sub Topic</h4>
            <ul>
                <li>Point 1</li>
                <li>Point 2</li>
                <li>Point 3</li>
            </ul>
        </article>
    </div>
</section>
```

### 6. Prompting for Content

#### 6.1 Using AI Assistance
When ready, use the following prompt to generate your study guide in HTML:

```prompt
Use this section of HTML as a reference to form the new HTML in with sanitation if needed, build me a study guide, in HTML, for the given information. Simplify and update anything you feel the need to. Show only what's in the section and what's in it.
```

### 7. Adding Quiz Sections

#### 7.1 Creating Quiz Containers
After you grab your output, find your header's subtopic, which should be in an `<h4>` tag. Create an ID for it, such as `id="a123"`, matching the section, article, and topic. Then, place your quiz sections under it and label their headers as follows:

```html
<section class="topic">
    <h3>Sub Topic</h3>
    <div id="quiz1"></div>
    <div class="result" id="result1" aria-live="polite"></div>
</section>
```

You shouldn't have to do anything with your first prompt and pasting into the HTML other than changing the `<h3>` of the quiz topic.

#### 7.2 Prompting for Articles
For the next section, prompt for the articles using the following structure:

```html
<article class="section">
    <h4 id="a123">1.2.3 Sub Topic</h4>
    <ul>
        <li>Point 1</li>
        <li>Point 2</li>
        <li>Point 3</li>
        <ul>
            <li><strong></strong></li>
        </ul>
        <li>Example of the topic here:</li>
    </ul>
    <pre>
    <code>
        // topic's example code here
    </code>
    </pre>
</article>

<article class="section">
    <h4 id="456">4.5.6 Sub Topic</h4>
    <ul>
        <li>Point 1</li>
        <li>Point 2</li>
        <li>Point 3</li>
    </ul>
</article>
```

Use the following prompt to generate the articles:

```prompt
Use this section of HTML as a reference to form the new HTML in with sanitation if needed, build me a study guide, in HTML, for the given information. Simplify and update anything you feel the need to. Show only the article and what is in it.
```
After you do this the first time you should just be able to past your next article section information making this streamlined.

### 7.3 Fix Up Instructions

To adjust the `onclick` functionality and the corresponding IDs, follow these steps:

1. **Update the `onclick` Attribute:**
   Change the `onclick` event in the `<h3>` tag to reference the next content ID. For example, if the next toggle is `content2`, update it as follows:
   ```html
   <h3 class="toggle" onclick="toggleContent('content2')"><a href="#a241">Summary & Quick Review</a></h3>
   ```

2. **Modify the Content Div ID:**
   Ensure the `<div>` element's ID matches the one referenced in the `onclick` function. Update it to:
   ```html
   <div class="content" id="content2">
   ```

3. **Change the Heading ID:**
   Update the `<h4>` tag's ID to remove the dots and add the letter 'a' in front. Change it to:
   ```html
   <h4 id="a241">2.4.1 The String Object</h4>
   ```

4. **Update the Anchor Link:**
   Finally, adjust the anchor link in the `<a>` tag to point to the new ID with 'a' in front:
   ```html
   <a href="#a241">Summary & Quick Review</a>
   ```

### Final Code Example
Here’s how the updated code should look:
```html
<h3 class="toggle" onclick="toggleContent('content2')"><a href="#a241">Summary & Quick Review</a></h3>
<div class="content" id="content2">
    <article class="section">
        <h4 id="a241">2.4.1 The String Object</h4>
```

By following these steps, the toggle functionality will work correctly with the updated IDs and links, ensuring compatibility.

### 8. Finalizing Your HTML Structure

#### 8.1 Placing Articles in the Container
Make sure to place the articles inside the container's `<div>` and `<section>` as follows:

```html
<section class="container">
    <h2>Your Topic Here</h2> 
    <h3 class="toggle" onclick="toggleContent('content1')"><a href="#1">Summary & Quick Review</a></h3>
    <div class="content" id="content1">

      <!-- // your previous content here... -->

      <!-- // Make sure your new article content is above the </div></section> here. -->
    </div>
</section>
```

### 9. Organizing Dropdown Sections

#### 9.1 Structuring Dropdowns
You can create dropdown sections as you wish, but the method I recommend is to introduce a new guide section after each new second number. For example:

- 1.1: New guide section
- 1.2: New guide section
- 1.3: New guide section

Repeat this process from the top, ensuring that your corresponding quiz containers are placed under them.

---

## Conclusion
By following this structured approach, you can create a well-organized and comprehensive study guide that is easy to navigate and understand. Use the folder structure, markdown files, and HTML templates to streamline your content creation process. Happy studying!