# Day 18 – JavaScript and DOM Practice Review

**Date:** 11 July 2026 (Saturday)

## 1. Topics Covered

- Reviewing variables and arrays
- Using a loop with a list of values
- Selecting a page element
- Creating an element with JavaScript
- Adding text safely with `textContent`
- Connecting JavaScript logic to page content

## 2. Concepts Learned

This review connects JavaScript values with the DOM. An array can hold several related values, such as a list of topics. A loop can visit each item, and DOM methods can create a matching page element. The example below expects an HTML document containing `<ul id="topic-list"></ul>` and a script that runs after that element is loaded:

```js
const topics = ["HTML", "CSS", "JavaScript"];
const list = document.getElementById("topic-list");

topics.forEach((topic) => {
  const item = document.createElement("li");
  item.textContent = topic;
  list.appendChild(item);
});
```

The `forEach` method runs a function once for each array item. `document.createElement` makes a new list item, and `appendChild` places it inside the list. `textContent` treats the value as text, which is a clear choice when inserting ordinary labels.

This example shows how earlier ideas build on each other: a variable stores an array, a callback receives each value, and DOM methods update the page. It does not save the list permanently or send it to a server. Those tasks require other parts of web development.

When code does not work, check that the page element's ID matches the selector and that the script runs after the element exists. The browser console can show useful error messages.

## 3. Practical Work

- Create an HTML unordered list with an ID and populate it from a JavaScript array.
- Replace the example topics with three items of your choice.
- Add a button and use an event listener to append one additional list item.
- Inspect the browser console if the list does not appear.

## 4. Learning Outcome

The learner sees how arrays, functions, and DOM methods can work together to create visible page content. A loop processes each value, while `createElement`, `textContent`, and `appendChild` build a list in the document. The review also reinforces checking element IDs and script loading order when troubleshooting. This small example connects JavaScript fundamentals to browser behavior and provides a useful transition toward building interfaces with React components.
