# Day 22 – React Events and Rendering Lists

**Date:** 16 July 2026 (Thursday)

## 1. Topics Covered

- Handling a click with `onClick`
- Connecting an event to a component function
- Rendering array items with `map`
- Using a stable key for each list item
- Displaying data through JSX
- Reviewing component updates after an action

## 2. Concepts Learned

React handles browser events through JSX properties such as `onClick`. The value is a function that React calls when the event occurs. For example, `<button onClick={handleClick}>Add</button>` connects a button to a function named `handleClick`. This uses a function reference rather than calling the function immediately during rendering.

Lists of data can be turned into JSX elements with the array method `map`. Each item in the returned list should have a **key**, a value React uses to distinguish that item from its neighbors when the list changes:

```jsx
const topics = ["HTML", "CSS", "JavaScript"];

function TopicList() {
  return (
    <ul>
      {topics.map((topic) => (
        <li key={topic}>{topic}</li>
      ))}
    </ul>
  );
}
```

The example assumes the topic names are unique. In a real list, a stable identifier from the data is often a better key than an array position. This lesson only introduces the purpose of keys; it does not require advanced list management.

Events and lists are common together. A component might display items and let a person select a button. If that action changes component state, React renders the updated interface. Keeping the event handler and list rendering easy to read helps a beginner understand how data becomes visible content.

## 3. Practical Work

- Render a short array of unique topic names as a list in a React component.
- Add a button with an `onClick` handler that displays a console message.
- Add a stable key to each list item.
- Change an item in the source array and observe the rendered list.

## 4. Learning Outcome

The learner understands that React event properties connect user actions to functions and that array mapping can create repeated JSX elements from data. A key gives each list item a stable identity so React can keep track of it when the list changes. The example uses unique topic names for keys and explains when a dedicated identifier is more suitable. These patterns help create interfaces that display data and respond to simple interactions.
