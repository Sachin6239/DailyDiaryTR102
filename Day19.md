# Day 19 – Introduction to React.js

**Date:** 13 July 2026 (Monday)

## 1. Topics Covered

- What React is used for
- Building user interfaces with components
- Reusable pieces of a page
- JSX as a way to describe interface markup
- Starting a React project with a development setup
- Difference between React rendering and direct DOM changes

## 2. Concepts Learned

**React** is a JavaScript library used to build user interfaces. A large interface can be organized into smaller pieces called **components**. For example, a page might contain a header component, a navigation component, and several item components. Reusing components helps keep the structure understandable as a page grows.

React components are commonly written as JavaScript functions. Many return **JSX**, a syntax that looks like HTML inside JavaScript:

```jsx
function Welcome() {
  return <h1>Welcome to my learning page</h1>;
}
```

JSX is not plain HTML, even though it looks familiar. A project setup processes JSX so the browser can run the resulting JavaScript. For this reason, a React example belongs in a configured React project rather than being pasted directly into an ordinary HTML file and expected to work by itself.

A React app renders its components into a root element in the page. A typical entry file uses `createRoot` from `react-dom/client`; exact starter files depend on the project setup. React then manages updates to the interface based on the component code and its data. This differs from manually selecting and changing many page elements with DOM methods.

React is useful when an interface has reusable parts or changes as data changes. It is not required for every website; simple pages can be made with HTML, CSS, and JavaScript alone. Learning the component idea first makes later examples of props and state easier to follow.

## 3. Practical Work

- In a React starter project, identify its entry file and root element.
- Create a `Welcome` function component that returns a heading.
- Render a small paragraph beneath the heading in the component.
- Identify two repeated sections in a sample page that could become components.

## 4. Learning Outcome

The learner can explain React as a library for building user interfaces and components as reusable pieces of that interface. JSX is introduced as a markup-like syntax returned by JavaScript components, with the important note that a React project setup processes it. The day also distinguishes React's component-based updates from manually changing the DOM and notes that React is an option rather than a requirement for every page. These concepts prepare the learner to pass data and manage simple changing interface values.
