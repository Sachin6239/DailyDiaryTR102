# Day 09 – CSS Selectors and Styling Properties

**Date:** 1 July 2026 (Wednesday)

## 1. Topics Covered

- Element selectors
- Class and ID selectors
- Applying one class to multiple elements
- Common text properties
- Background and border properties
- Basic selector precedence

## 2. Concepts Learned

A **selector** tells CSS which HTML elements a rule should affect. An element selector uses a tag name, such as `p`, and applies to all matching paragraphs. A **class** is a reusable label that can be added to multiple elements. In CSS, a class selector begins with a dot:

```css
.note {
  background-color: lightyellow;
}
```

HTML elements use the class attribute, for example `<p class="note">Remember this.</p>`. An **ID** identifies one element in a page and is selected with `#`, such as `#page-title`. Classes are generally useful for repeated styling; an ID should identify a unique element.

CSS properties control different visual details. `color` sets text color, `font-size` changes text size, `font-weight` changes its weight, and `text-align` controls horizontal text alignment. `background-color` sets a background, while `border` draws an edge around an element. A small combination of these properties can distinguish a page title or a highlighted note.

More than one rule can match the same element. CSS uses a cascade to decide which declarations apply; selector specificity and rule order are among the factors. For now, keep rules simple, avoid styling the same property repeatedly, and use clear class names. This makes it easier to understand why a style appears.

Readable CSS groups related declarations together:

```css
.card {
  border: 1px solid gray;
  padding: 1rem;
}
```

This class can be reused for several related blocks. CSS selectors let a single stylesheet style many parts of an HTML document consistently.

## 3. Practical Work

- Style all paragraphs using an element selector.
- Add a reusable class for highlighted notes and apply it twice.
- Give a unique page heading an ID and apply a text style.
- Experiment with font size, weight, text alignment, background, and border.

## 4. Learning Outcome

The learner can select elements by tag, reusable class, or unique ID and can describe when each selector type is useful. Common text, background, and border properties provide practical ways to style page content. The introductory cascade discussion explains why overlapping rules may not always behave as expected, without requiring advanced specificity rules. Applying a class to several elements also demonstrates how CSS can keep repeated visual choices consistent across one page.
