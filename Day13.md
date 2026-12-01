# Day 13 – Introduction to JavaScript

**Date:** 6 July 2026 (Monday)

## 1. Topics Covered

- Purpose of JavaScript
- JavaScript in the browser
- Connecting a script to an HTML page
- Statements and expressions
- Console output
- Basic interaction idea

## 2. Concepts Learned

**JavaScript** is a programming language that can add behavior to a webpage. HTML describes elements and CSS styles them; JavaScript can respond when a button is clicked, calculate a value, or update visible content. JavaScript can also run outside the browser, which will be introduced later with Node.js.

A browser can load JavaScript from a separate file. A script tag with `src` points to that file:

```html
<script src="script.js"></script>
```

Placing this tag near the end of the body is a simple beginner pattern because the page elements appear before the script runs. The script file can contain JavaScript statements. A **statement** is an instruction, and an **expression** is a piece of code that produces a value.

The browser's developer console is useful for trying code and viewing messages. For example:

```js
console.log("Hello from JavaScript");
```

`console.log` writes a value to the console; it does not display a message in the page itself. This distinction helps when checking whether code runs. Browser developer tools also show errors that can point to spelling or syntax problems.

JavaScript can use the Document Object Model, or **DOM**, to access page elements. The DOM is a browser-provided representation of the HTML document. Later practice can use it to update text after an action. For now, the important idea is that a script is loaded by the browser and can work with the page.

## 3. Practical Work

- Create a `script.js` file and connect it to an HTML page.
- Use `console.log` to display a greeting and a number.
- Open the browser console and identify the output.
- Change the message and check that the updated script is loaded.

## 4. Learning Outcome

The learner understands JavaScript's introductory role in adding logic and behavior to web pages. A separate script file can be connected to HTML, and `console.log` offers a simple way to observe values while learning. The lesson distinguishes console output from content visible on a page and introduces the DOM as the browser's representation of a document. These foundations make it easier to move on to variables, decisions, functions, and page interactions.
