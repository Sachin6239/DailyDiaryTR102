# Day 16 – Functions, Arrays and Objects

**Date:** 9 July 2026 (Thursday)

## 1. Topics Covered

- Declaring and calling functions
- Parameters and return values
- Arrays as ordered collections
- Accessing array items
- Objects as related key-value data
- Reading object properties

## 2. Concepts Learned

A **function** is a named or reusable block of code that can perform a task. It may receive input through **parameters** and provide a result with `return`:

```js
function add(firstNumber, secondNumber) {
  return firstNumber + secondNumber;
}

const total = add(3, 4);
```

Here, the parameter names describe the inputs, and calling `add` with two values returns their sum. Reusing a function avoids copying the same instructions in several places. A function without a return value can still perform an action, such as printing a message.

An **array** stores an ordered collection of values. Array positions are called indexes and begin at zero:

```js
const topics = ["HTML", "CSS", "JavaScript"];
console.log(topics[0]);
```

The first item is at index `0`, the second at index `1`, and so on. The `length` property gives the number of items. Arrays are useful for lists that a program may display or process.

An **object** groups related information using property names and values:

```js
const learner = {
  name: "Sam",
  level: "beginner"
};
```

The `learner.name` expression reads the `name` property. Objects are useful when several values describe one thing, while arrays are useful when storing an ordered list. An array can also contain objects, such as a list of learners.

## 3. Practical Work

- Write a function that accepts two numbers and returns their product.
- Create an array of three web technologies and read the second item.
- Make an object with a title and duration property.
- Create an array containing two objects that describe simple learning tasks.

## 4. Learning Outcome

The learner can describe functions as reusable units of code and identify parameters as inputs and return values as outputs. Arrays provide an ordered way to keep several values together, with indexes starting at zero. Objects group related values under named properties. The practice of choosing between an array and an object helps organize information in a way that matches its purpose. These structures are used frequently in browser code and will also appear in React and backend examples.
