# Day 21 – Understanding React Props and State

**Date:** 15 July 2026 (Wednesday)

## 1. Topics Covered

- Props as component inputs
- Passing values from a parent component
- State as information that can change
- Choosing between props and state
- Updating state with its setter function
- Keeping component responsibilities clear

## 2. Concepts Learned

React components use props and state for different purposes. **Props** are values passed into a component by its parent. They let a component display different content while keeping its structure reusable:

```jsx
function TopicLabel({ title }) {
  return <p>Current topic: {title}</p>;
}

function Page() {
  return <TopicLabel title="React basics" />;
}
```

In this example, `Page` supplies the `title` prop and `TopicLabel` uses it. A child component should treat its props as inputs rather than changing them.

**State** is information a component keeps and can update while it is being used. The `useState` hook returns the current value and a setter function. Calling the setter asks React to render the component again with the updated value. For example, a counter can keep its current number in state because the number changes after a button click.

A useful beginner question is: does this component receive the value from somewhere else, or does it own a value that changes through its own interaction? A value supplied by a parent is usually a prop. A value that changes in response to interaction may be state. This distinction helps keep data flow easier to follow.

## 3. Practical Work

- Create a component that accepts a topic title as a prop.
- Render the component twice with different title values.
- Add a state value to a small component and update it from a button.
- Identify which values in a sample page should be props and which may need state.

## 4. Learning Outcome

The learner can explain props as inputs supplied to a component and state as changing information managed by a component. The small example shows how a parent can reuse one component with different content. State changes use a setter function so React can update the interface. Understanding the difference helps learners decide where information belongs and avoid treating component inputs as values that a child should modify directly.
