# Day 14 – JavaScript Variables, Data Types and Operators

**Date:** 7 July 2026 (Tuesday)

## 1. Topics Covered

- Variables declared with `const` and `let`
- Strings and numbers
- Boolean values
- The `null` and `undefined` values
- Arithmetic and comparison operators
- Combining values in expressions

## 2. Concepts Learned

A **variable** is a named place to refer to a value in code. JavaScript provides `const` and `let` for declaring variables. Use `const` when the variable will not be reassigned, and `let` when its value needs to change:

```js
const learnerName = "Sam";
let lessonsCompleted = 2;
lessonsCompleted = lessonsCompleted + 1;
```

The value's **data type** describes what kind of information it is. A string is text inside quotes, a number can represent a value used in calculations, and a boolean is either `true` or `false`. `null` is commonly used to represent an intentionally empty value; `undefined` often indicates that a value has not been assigned.

Operators work with values. The `+`, `-`, `*`, and `/` operators perform arithmetic with numbers. When `+` is used with strings, it joins text:

```js
const greeting = "Hello, " + learnerName;
const nextLesson = lessonsCompleted + 1;
```

Comparison operators such as `===` and `>` produce boolean results. For example, `lessonsCompleted > 0` evaluates to `true` when the count is positive. Prefer strict equality (`===`) in beginner examples because it compares without automatically converting different types.

Choosing clear names helps explain what a value represents. JavaScript names are case-sensitive, so `totalPrice` and `totalprice` are different names. A small typo can cause an error or refer to a different variable. Use the console to inspect values as you practice.

## 3. Practical Work

- Declare a name, age, and favorite-topic variable with appropriate types.
- Calculate a total from two numeric variables and print it.
- Join a greeting string with a name.
- Compare two numbers with `===` and `>` and inspect the boolean results.

## 4. Learning Outcome

The learner can store simple information in variables and identify common JavaScript types, including strings, numbers, and booleans. The distinction between `const` and `let` encourages choosing declarations based on whether reassignment is needed. Arithmetic operators can produce numeric results, while comparisons return true-or-false values. By combining these basics and using meaningful names, a beginner can write small expressions and inspect their results before building larger program logic.
