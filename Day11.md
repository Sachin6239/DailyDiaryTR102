# Day 11 – CSS Colors, Typography and Readability

**Date:** 3 July 2026 (Friday)

## 1. Topics Covered

- Text and background colors
- Font family and size
- Font weight and line height
- Text alignment
- Contrast and readable choices
- Reusing styles for a consistent page

## 2. Concepts Learned

CSS properties can make text easier to read and help distinguish parts of a page. The `color` property sets text color, and `background-color` sets an element's background. A page should keep enough contrast between the text and its background so that the words are clear.

Typography refers to how text is presented. `font-family` chooses a typeface, `font-size` sets the size, and `font-weight` changes how bold the text appears. The `line-height` property sets the height of each line and can give paragraphs more breathing room. A simple rule might look like this:

```css
body {
  font-family: Arial, sans-serif;
  line-height: 1.5;
  color: #222;
}

h1 {
  color: navy;
  text-align: center;
}
```

The value `sans-serif` is a fallback family in case the browser does not have the first font available. A relative font size such as `1.5rem` can scale based on the root text size. These choices do not need to be complicated; a small set of consistent styles can make a page feel organized.

Text alignment can be useful for headings, but long paragraphs are usually easier to read when their text is not centered. Reusing the same color and spacing choices for similar elements also avoids a page where every part looks unrelated.

## 3. Practical Work

- Choose a readable font family and line height for a sample page.
- Style a heading with a text color and alignment.
- Compare two background and text color combinations for readability.
- Reuse a small group of styles on similar page sections.

## 4. Learning Outcome

The learner can use common CSS properties to set text color, background, font, size, weight, line spacing, and alignment. The examples demonstrate that readable styling depends on both the chosen values and the contrast between text and its background. A few consistent rules can create a clear visual hierarchy without adding complexity. These typography basics help turn the previously structured HTML page into content that is more comfortable to scan.
