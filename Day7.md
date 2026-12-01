# Day 07 – HTML Navigation, Lists and Page Content

**Date:** 29 June 2026 (Monday)

## 1. Topics Covered

- Navigation links within a page
- Link targets using element IDs
- Relative links between local pages
- Ordered and unordered lists
- Organizing a simple multi-section page
- Checking a page's content structure

## 2. Concepts Learned

Navigation helps a reader move through a page or between related pages. A link can point to an element on the same page by using its `id` after a `#` symbol. The ID in the destination and the value in the link must match:

```html
<nav>
  <a href="#topics">Topics</a>
</nav>
<main>
  <h2 id="topics">Topics</h2>
  <p>HTML page content goes here.</p>
</main>
```

The browser can move to the element with that ID when the link is selected. For links between local files, a relative file path can be used, such as `href="contact.html"`. Use link text that describes the section or page instead of vague text.

Lists group related content. An unordered list (`<ul>`) is useful when the order is not important, while an ordered list (`<ol>`) represents a sequence. Each list item belongs in an `<li>` element. For example, a set of learning topics can be shown as an unordered list, and steps in a process can be ordered.

Putting navigation, headings, paragraphs, and lists into a page gives information a readable structure. Heading levels should reflect the content hierarchy rather than being selected only for their default visual size. A page review can check that links point to existing targets and that each list item is inside its list.

## 3. Practical Work

- Create a two-section page and link to the second section from its navigation.
- Add a relative link to another local page in the same folder.
- Make an unordered list of topics and an ordered list of practice steps.
- Check that each navigation target ID is present and unique.

## 4. Learning Outcome

The learner understands how navigation links can connect sections within a page or point to another local file. Matching an `href` fragment with an element ID creates an internal destination. Ordered and unordered lists communicate whether sequence matters, and headings help readers follow the page outline. Together, these techniques make a small HTML document easier to navigate and review before adding presentation with CSS.
