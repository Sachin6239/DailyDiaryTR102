# Day 10 – CSS Box Model and Page Layout

**Date:** 2 July 2026 (Thursday)

## 1. Topics Covered

- The CSS box model
- Content, padding, border, and margin
- Width and height
- Spacing with padding and margin
- Basic flexbox layout
- Simple responsive layout awareness

## 2. Concepts Learned

Browsers treat each HTML element as a box. The **CSS box model** describes four layers: content, padding, border, and margin. Content is the text or other material inside the element. Padding adds space between content and its border. The border surrounds the padding, and margin adds space outside the border.

For example:

```css
.panel {
  width: 20rem;
  padding: 1rem;
  border: 1px solid gray;
  margin: 1rem;
}
```

The declared width normally describes the content area, so padding and border add to the overall size. This can surprise beginners when boxes appear wider than expected. A common rule, `box-sizing: border-box`, makes the declared width include padding and border:

```css
* {
  box-sizing: border-box;
}
```

**Flexbox** is a CSS layout system for arranging items in a row or column. Setting `display: flex` on a parent makes its direct children flex items. Properties such as `justify-content` and `gap` can help space those items. Flexbox is useful for simple navigation bars or a row of cards, but it does not replace every layout technique.

Page widths should be considered on different screen sizes. A fixed width that fits a laptop may overflow a narrow phone. A relative width or a `max-width` can let a content area shrink while preventing it from growing too wide. Check layout in a browser at more than one viewport width.

## 3. Practical Work

- Add padding, border, and margin to a content panel and compare the visible spacing.
- Apply `box-sizing: border-box` and adjust the panel's width.
- Arrange three small items using a flex container and a gap.
- Resize the browser window and note any overflowing content.

## 4. Learning Outcome

The learner can explain the four parts of the box model and distinguish inner spacing from outer spacing. Width, padding, borders, and margins can now be adjusted to create simple page sections. The introductory flexbox example shows how a parent can arrange its child items in a row. Awareness of different viewport widths encourages checking layouts on smaller screens instead of assuming that a page has the same available space everywhere.
