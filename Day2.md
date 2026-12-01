# Day 02 – Understanding Frontend and Backend Development

**Date:** 23 June 2026 (Tuesday)

## 1. Topics Covered

- Meaning of frontend development
- Meaning of backend development
- The role of a browser in displaying the frontend
- Servers and application logic
- How a frontend can request backend data
- Introductory view of a full stack application

## 2. Concepts Learned

The **frontend** is the part of a website that a person sees and uses in a browser. It includes page content, layout, buttons, and forms. HTML, CSS, and JavaScript are common frontend technologies. For example, a sign-in screen is frontend work when it displays fields and lets a person type.

The **backend** works behind the visible page. It can receive requests, apply application rules, and read or save information. A backend commonly runs on a server and may communicate with a database. A browser should not need to know the internal details of that database; it can ask the backend for the information it needs.

**Full stack development** means working with both frontend and backend areas. In the MERN stack, React is used for user interfaces, while Node.js and Express.js can run the backend. MongoDB can store data. This is only an introduction to those tools; learning their names does not mean that a complete application has already been built.

A simplified flow might look like this:

```text
Browser interface -> backend request -> server logic -> database
Browser interface <- response data <- server logic <- database
```

Not every webpage needs a database or a custom backend. A static page can show fixed content with only HTML and CSS. Backend services become useful when an application needs shared, changing, or saved data.

## 3. Practical Work

- Sketch a page and label its visible interface as frontend.
- Describe what backend work might happen after a user submits a contact form.
- Draw arrows for a browser request and a server response.
- List which MERN technology is associated with the interface, server, and data store.

## 4. Learning Outcome

The learner can explain the basic difference between a frontend and a backend using a familiar webpage example. Frontend work presents content and interaction to a person, while backend work processes requests and may manage data. The day also introduces the communication between these layers and the idea of full stack development. Knowing these roles helps learners place each upcoming technology in context rather than treating the MERN stack as a list of unrelated names.
