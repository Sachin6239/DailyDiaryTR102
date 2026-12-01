# Day 03 – Introduction to HTML

**Date:** 24 June 2026 (Wednesday)

## 1. Topics Covered

- Purpose of HTML
- Tags and elements
- Opening and closing tags
- Headings and paragraphs
- Links and images
- Nesting content inside elements

## 2. Concepts Learned

**HTML** stands for HyperText Markup Language. It describes the meaning and structure of content on a web page. HTML is called a markup language because it uses tags to mark different kinds of content; it is not a programming language for calculations or decision-making.

Many HTML elements have an opening tag, content, and a closing tag. For instance, `<p>` begins a paragraph and `</p>` ends it:

```html
<p>I am learning how webpages are structured.</p>
```

The complete unit is an **element**. Some tags, such as `<img>`, do not wrap text and use attributes to provide information. An **attribute** is a value written in a tag. An image needs a source and should have alternative text:

```html
<img src="garden.jpg" alt="Flowers growing in a garden">
```

Headings indicate the organization of a page. HTML provides headings from `<h1>` to `<h6>`, with `<h1>` generally used for the main page heading and smaller levels for subheadings. A link uses the `<a>` element and an `href` attribute:

```html
<a href="https://example.com">Visit an example page</a>
```

Elements can be placed inside other elements. This is called **nesting**. Indenting nested content makes its structure easier to read. A heading and paragraph can be placed within a section, for example. It is important to close elements in the correct order so that the browser can interpret the structure as intended.

HTML is the content foundation. Later, CSS will control appearance, and JavaScript can respond to interactions. Keeping the content meaningful in HTML makes a page easier to understand and maintain.

## 3. Practical Work

- Write a page containing one main heading and two paragraphs.
- Add a link to a topic that interests you.
- Add an image element and provide useful alternative text.
- Nest a heading and paragraph inside a `<section>` element.

## 4. Learning Outcome

The learner understands that HTML marks up content so a browser can recognize headings, paragraphs, links, images, and other page elements. The day clarifies the difference between a tag and a complete element, and introduces attributes as extra information attached to elements. Basic nesting and indentation also help make the document structure readable. With these building blocks, a beginner can create a meaningful content-only page before adding visual styles or interactive behavior.
