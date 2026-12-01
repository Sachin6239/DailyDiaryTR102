# Day 08 – Introduction to CSS

**Date:** 30 June 2026 (Tuesday)

## 1. Topics Covered

- Purpose of CSS
- Relationship between HTML and CSS
- CSS rules and declarations
- Inline, internal, and external styles
- Linking an external stylesheet
- Basic colors and text styling

## 2. Concepts Learned

**CSS** means Cascading Style Sheets. It describes how HTML content should look, including its color, font, spacing, and layout. HTML gives a heading its meaning; CSS can make that heading larger or give it a color. Keeping these responsibilities separate helps a page remain easier to edit.

A CSS rule has a **selector** and a declaration block. The selector chooses which HTML elements to style, and each declaration pairs a property with a value:

```css
h1 {
  color: navy;
  font-size: 2rem;
}
```

Here, `h1` is the selector, `color` and `font-size` are properties, and `navy` and `2rem` are values. Each declaration ends with a semicolon, and braces surround the declarations.

Styles can be added inline on an HTML element, inside a `<style>` element, or in a separate `.css` file. An external stylesheet is often a good choice for a beginner project because it keeps page content and styling in separate files. The HTML document connects to it with a link in its head:

```html
<link rel="stylesheet" href="styles.css">
```

The path in `href` must point to the stylesheet's actual location. If the file is in the same folder as the HTML file, the short filename works. CSS only applies when the browser can find and read the stylesheet.

CSS has many properties. For example, `background-color` changes an element's background and `text-align` aligns text. Start with a few visible changes and check the page in a browser. Styling can be adjusted over time without changing the meaning of the HTML elements.

## 3. Practical Work

- Create an external `styles.css` file and connect it to a simple HTML page.
- Change the page background and the color of its main heading.
- Set a readable font family and line height for paragraphs.
- Try editing one CSS value at a time and observe the browser result.

## 4. Learning Outcome

The learner understands that CSS controls presentation while HTML describes content and structure. The basic selector-and-declaration pattern provides a way to target elements and set their visual properties. The lesson also compares three places to write CSS and shows how an external stylesheet can be linked to a page. By experimenting with colors and text styles, a beginner can see how a small stylesheet changes the appearance without rewriting the page content.
