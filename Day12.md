# Day 12 – Applying CSS to a Simple Webpage

**Date:** 4 July 2026 (Saturday)

## 1. Topics Covered

- Connecting page elements to reusable CSS rules
- Styling a page container
- Applying spacing and borders to content sections
- Styling a button or link
- Checking a page at different widths
- Reviewing HTML and CSS together

## 2. Concepts Learned

This lesson brings earlier CSS ideas together on one small page. HTML gives each part a role, such as a heading, paragraph, or link. CSS selectors then target those elements or their classes to create a consistent appearance. A class is useful when the same set of styles should apply to more than one section.

A centered content container can use a maximum width and automatic side margins:

```css
.page {
  max-width: 40rem;
  margin: 0 auto;
  padding: 1rem;
}

.section {
  border: 1px solid #cccccc;
  padding: 1rem;
  margin-bottom: 1rem;
}
```

`max-width` prevents the content from becoming too wide, while `margin: 0 auto` centers it when there is extra horizontal space. Padding keeps text away from the border. These simple layout choices can work at several screen sizes without introducing a complicated layout system.

Styling should support the page content rather than make it harder to read. A useful workflow is to add one group of rules, reload the page, and inspect what changed. If a style does not appear, check that the stylesheet is linked, the selector matches the HTML, and the browser has loaded the latest file.

## 3. Practical Work

- Add a `.page` container around a heading and two content sections.
- Style a link or button so it is easy to identify.
- Resize the browser and check that text remains within the page.
- Change one CSS declaration at a time and observe its effect.

## 4. Learning Outcome

The learner can combine selectors, spacing, borders, and a width limit to style a simple page consistently. A centered container and reusable section class provide a beginner-friendly way to organize content without relying on fixed screen dimensions. The lesson also encourages checking the page after each styling change and diagnosing common causes when a rule does not appear. This practical review connects CSS properties to the HTML elements they are meant to present.
