# Day 06 – HTML Links, Images and Semantic Content

**Date:** 27 June 2026 (Saturday)

## 1. Topics Covered

- Creating links with the anchor element
- Using relative paths for local pages
- Adding images with the `img` element
- Writing useful alternative text
- Organizing content with semantic elements
- Connecting page regions with clear structure

## 2. Concepts Learned

An HTML link uses the `<a>` element. Its `href` attribute tells the browser where the link should go. A full web address can point to another website, while a **relative path** points to a file near the current page. For example, `href="about.html"` links to a file in the same folder. Link text should describe the destination so readers know what to expect.

An image uses the `<img>` element. The `src` attribute gives the image path, and the `alt` attribute provides a text alternative:

```html
<a href="about.html">Read about this page</a>
<img src="garden.jpg" alt="Yellow flowers in a garden">
```

Alternative text helps when an image cannot be seen or loaded. It should briefly convey the important information in the image; decorative images may use an empty `alt` value.

Semantic elements describe the purpose of page content. `<nav>` groups navigation links, `<main>` identifies the main content, and `<article>` can mark a self-contained piece such as a news item. Using meaningful elements gives the document a clearer outline than using generic containers for every region.

Links, images, and semantic structure work alongside the headings and paragraphs introduced earlier. They help a page provide useful destinations, visual information, and understandable organization. HTML describes these roles; CSS can style them later.

## 3. Practical Work

- Add a relative link from one local HTML page to another.
- Add an image with a descriptive alternative text.
- Organize a sample page using navigation, main content, and an article.
- Review link text and alt text to make sure each communicates useful information.

## 4. Learning Outcome

The learner can create links and images with the attributes browsers need to locate their targets and can explain why descriptive link text and image alternatives are helpful. Relative paths provide a way to connect files within a small project. Semantic elements identify navigation and main content by purpose, making an HTML page's outline easier to understand. These elements extend the basic structure learned earlier and help a beginner assemble more useful pages.
