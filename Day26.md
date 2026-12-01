# Day 26 – Introduction to Express.js

**Date:** 21 July 2026 (Tuesday)

## 1. Topics Covered

- Purpose of Express.js
- Express applications and routes
- HTTP methods at an introductory level
- Request and response objects
- Sending a text or JSON response
- Starting a local development server

## 2. Concepts Learned

**Express.js** is a web framework that runs with Node.js. A framework provides helpers and conventions for common tasks. Express makes it easier to create server routes than writing all request handling with Node's lower-level HTTP module.

A **route** connects a URL path and an HTTP method to code that handles a request. For example, a `GET` route can respond when a browser asks to read information. The request object contains information about the incoming request, while the response object provides methods for sending a reply.

Here is a minimal Express example:

```js
const express = require("express");
const app = express();

app.get("/", (request, response) => {
  response.send("Hello from Express");
});

app.listen(3000);
```

This example expects Express to be installed in a Node.js project. When the server is running, a browser visiting the local root path receives the text response. In another route, `response.json({ message: "Hello" })` can return JSON data, a common format for frontend and backend communication.

HTTP methods describe broad intentions. `GET` is commonly used to read data, `POST` to submit or create data, `PUT` or `PATCH` to update data, and `DELETE` to remove data. These conventions are introduced here; a real API also needs suitable validation and error responses.

Express routes provide the server-side endpoints that a React frontend can request. The server and frontend are separate programs that communicate through HTTP; running Express does not automatically connect it to a database.

## 3. Practical Work

- Read the route in the example and identify its path and method.
- Add a second `GET` route at `/about` that returns a short message.
- Change a response to return a small JSON object.
- Try visiting each local route in a browser while the server is running.

## 4. Learning Outcome

The learner can explain Express.js as a Node.js framework that helps define server routes. A route is associated with a request method and path, and its handler can use the request and response objects to return information. The introductory example sends plain text, while JSON is introduced as a useful response format for client applications. HTTP methods provide a shared vocabulary for reading and changing data, laying groundwork for understanding REST APIs.
