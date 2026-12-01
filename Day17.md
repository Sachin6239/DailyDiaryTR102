# Day 17 – DOM Manipulation and JavaScript Events

**Date:** 10 July 2026 (Friday)

## 1. Topics Covered

- The Document Object Model
- Selecting an element by ID
- Changing text content
- Browser events
- Event listeners
- Responding to a button click

## 2. Concepts Learned

The **Document Object Model (DOM)** is the browser's structured representation of an HTML page. JavaScript can use DOM methods to find elements and update them. For example, `document.getElementById` selects an element whose `id` matches the value provided.

An event is something that happens in the browser, such as a click or a key press. An **event listener** waits for a chosen event and runs a function when it occurs. The following page and script demonstrate a simple click response:

```html
<p id="message">Waiting for a click.</p>
<button id="hello-button" type="button">Say hello</button>
<script src="script.js"></script>
```

```js
const button = document.getElementById("hello-button");
const message = document.getElementById("message");

button.addEventListener("click", function () {
  message.textContent = "Hello!";
});
```

The IDs in the HTML need to match the strings in the script. `textContent` changes the text inside an element without treating it as HTML markup. Loading the script after the elements, as shown, makes it more likely that the elements already exist when JavaScript selects them.

Events let a page respond to people rather than remain static. The same pattern can be used for a button, while form submission and keyboard actions introduce additional details. Keep event handlers small so that their purpose is clear.

## 3. Practical Work

- Create a page with a paragraph and a button, each with a unique ID.
- Use an event listener to change the paragraph text when clicked.
- Add a second button that changes a heading's text.
- Try a missing ID and use the browser console to understand the resulting issue.

## 4. Learning Outcome

The learner understands that the DOM lets browser JavaScript access and update elements in a webpage. Selecting an element by its ID provides a straightforward starting point, and `textContent` can change its displayed text. Event listeners connect user actions, such as clicking a button, with a function that responds. The example also shows why the HTML identifiers and JavaScript selectors must agree. Together, these ideas create a first small interactive browser feature.
