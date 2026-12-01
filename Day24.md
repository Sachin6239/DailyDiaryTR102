# Day 24 – React Fundamentals Review

**Date:** 18 July 2026 (Saturday)

## 1. Topics Covered

- Reviewing function components
- Reading JSX structure
- Tracing props from parent to child
- Identifying values that belong in state
- Connecting events to interface changes
- Planning a small React practice page

## 2. Concepts Learned

This day reviews the React ideas introduced during the week. A function component returns a description of part of the interface, usually written with JSX. JSX can include JavaScript expressions inside braces, and custom components are written with capitalized names.

Props carry values from a parent component to a child. State stores information that can change while a component is being used. When state is updated through its setter, React renders the component again. Events such as clicks connect a person's action to a function. Lists can be built from arrays with `map`, and each list item should have a useful key.

These concepts can be reviewed in a small page without connecting it to a backend. For example, a static learning page can display several topic cards and use a button to update a simple count. The goal is to understand where each piece belongs: HTML-like structure in JSX, reusable areas in components, supplied data in props, and changing values in state.

If a page does not update as expected, check that the event property is spelled correctly, that the handler is a function, and that state is changed with its setter. For missing content, confirm that components return valid JSX and that props use the expected names.

## 3. Practical Work

- Outline a React page with a parent and two reusable child components.
- Add a prop to display a different title in each child.
- Sketch a small state change that a button could control.
- Review a list-rendering example and identify the purpose of its keys.

## 4. Learning Outcome

The learner can connect the week's React concepts into one basic mental model: components describe interface sections, JSX describes their structure, props supply values, and state represents values that change. Events connect a user action to an update, while mapped lists display repeated data with keys. The review also introduces simple checks for common mistakes. It prepares the learner to study backend topics while keeping the React examples within an introductory scope.
