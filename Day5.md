# Day 05 – HTML Forms, Tables and Basic Webpage Practice

**Date:** 26 June 2026 (Friday)

## 1. Topics Covered

- Purpose of an HTML form
- Labels and common form controls
- Input types and placeholders
- Basic table structure
- Table headers and data cells
- Combining page structure with form and table content

## 2. Concepts Learned

An HTML **form** groups controls that let a person provide information. A label explains what a control is for. Connecting a label to an input with matching `for` and `id` values helps people understand and select the field:

```html
<form>
  <label for="name">Name</label>
  <input id="name" name="name" type="text">
  <button type="submit">Send</button>
</form>
```

The `type` attribute chooses the kind of input, such as text, email, or password. A `name` gives the submitted value a key. A placeholder can show a short hint, but it should not replace a clear label. The example creates the form structure only; it does not by itself save information or send it to a server.

A **table** presents information arranged in rows and columns. Use tables for genuinely tabular data, not as a general page layout tool. The `<table>` element contains rows (`<tr>`); header cells use `<th>` and regular data cells use `<td>`. For example:

```html
<table>
  <tr><th>Subject</th><th>Hours</th></tr>
  <tr><td>HTML</td><td>2</td></tr>
</table>
```

Forms and tables should be placed within a sensible page structure, such as the `<main>` element. A well-labeled form is easier to use, while clear headers help readers understand table data. HTML describes these roles; visual appearance can be adjusted with CSS in a later lesson.

## 3. Practical Work

- Create a contact form with name and email fields, labels, and a submit button.
- Add a select menu or a multiline text area to the form.
- Make a small table of three learning topics and their planned study times.
- Put the form and table into a complete page with a heading and main region.

## 4. Learning Outcome

The learner becomes familiar with the HTML elements used to collect simple information and display data in rows and columns. Labels, input types, and names are introduced as parts of a form, while table rows and header cells clarify the structure of tabular content. The learner also sees that HTML creates structure rather than automatically processing submissions or applying finished design. These elements complete the introductory HTML foundation and prepare the page for CSS styling.
