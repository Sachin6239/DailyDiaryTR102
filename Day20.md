# Day 20 – React Components, JSX, Props and State

**Date:** 14 July 2026 (Tuesday)

## 1. Topics Covered

- Function components
- JSX markup and expressions
- Passing data with props
- State for values that change
- Handling a simple button click
- Rendering a list of items

## 2. Concepts Learned

A React function component returns the interface for one part of a page. Components can receive **props**, which are inputs supplied by their parent. A prop helps a reusable component show different content:

```jsx
function Greeting({ name }) {
  return <h2>Hello, {name}</h2>;
}
```

The parent can render it as `<Greeting name="Sam" />`. Curly braces in JSX allow JavaScript expressions, while quoted attributes provide string values. Component names begin with a capital letter so that JSX can distinguish custom components from built-in HTML elements.

**State** represents information that can change while a component is being used. React's `useState` hook provides a state value and a function for updating it. For example, in a React project:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

When the button is clicked, the update function changes the count and React renders the component again. The event property in JSX is `onClick`, written in camel case. In a larger application, a list of items can be displayed by mapping data to components, but each rendered item should have a stable `key`; this idea can be explored after the basic component pattern.

Props are supplied from outside a component, while state is managed by the component. Keeping this difference clear helps decide where changing values belong.

## 3. Practical Work

- Create a reusable greeting component that accepts a name prop.
- Add a state value that counts button clicks from zero.
- Change the initial count and confirm how the display begins.
- Render a short list of learning topics in JSX.

## 4. Learning Outcome

The learner can describe a React component as a function that returns part of an interface and use props to provide it with different input data. JSX expressions allow values and event handlers to be included in the interface description. State introduces a way for a component to keep information that changes, and updating state causes React to render the new value. The counter example connects a click event to a visible update, providing an introductory pattern for interactive React components.
