# Day 15 – Conditional Statements and Loops

**Date:** 8 July 2026 (Wednesday)

## 1. Topics Covered

- Making decisions with `if`, `else if`, and `else`
- Comparison and logical operators in conditions
- Why loops are used
- The `for` loop
- The `while` loop
- Avoiding an infinite loop

## 2. Concepts Learned

A **conditional statement** lets a program choose what to do based on a condition. The condition is an expression that gives `true` or `false`. If it is `true`, the code inside the block runs:

```js
const marks = 72;

if (marks >= 75) {
  console.log("Distinction");
} else if (marks >= 40) {
  console.log("Pass");
} else {
  console.log("Fail");
}
```

Conditions can use comparison operators such as `>`, `<`, `>=`, and `===`. Logical operators can join conditions: `&&` means both must be true, `||` means at least one must be true, and `!` reverses a result. Conditions are checked from top to bottom, and only the first matching block runs.

A **loop** repeats a block of code so the same lines do not have to be written many times. A `for` loop is useful when the number of repeats is known:

```js
for (let i = 1; i <= 5; i++) {
  console.log("Number " + i);
}
```

The loop has a starting value, a condition to continue, and a step that changes the value after each round. A `while` loop keeps running as long as its condition is true:

```js
let count = 1;
while (count <= 3) {
  console.log(count);
  count = count + 1;
}
```

If the value in a loop condition never changes, the loop can run forever. Always check that something inside the loop moves it toward finishing. Use `console.log` to see how values change in each round.

## 3. Practical Work

- Write an `if / else` program that prints Pass or Fail from a marks value.
- Use `&&` to check that a number is between 1 and 10.
- Print the numbers 1 to 10 using a `for` loop.
- Rewrite the same output using a `while` loop and compare both.

## 4. Learning Outcome

The learner can use `if`, `else if`, and `else` to make a program choose between actions, and can combine conditions with logical operators. Loops are understood as a way to repeat work, with `for` suited to a known count and `while` suited to repeating until a condition changes. Checking the loop variable avoids infinite loops. These ideas prepare for working with functions, arrays, and objects.
