# Day 29 – API Requests, Responses and Data Flow

**Date:** 24 July 2026 (Friday)

## 1. Topics Covered

- How a frontend sends an API request
- How a server returns a response
- JSON as a data exchange format
- Response status as a result signal
- Keeping API data shapes clear
- Tracing data between React, Express, and MongoDB

## 2. Concepts Learned

A frontend and backend communicate by sending HTTP requests and responses. A request identifies a route and may include information to process. The server handles the request and returns a response. The response can contain data, often written as **JSON**, a text format made from objects, arrays, strings, numbers, booleans, and `null`.

An Express route can return a JSON response. This example returns sample in-memory data and does not connect to MongoDB:

```js
app.get("/api/notes", (request, response) => {
  response.status(200).json([
    { id: "1", title: "Review HTML" }
  ]);
});
```

The status code `200` indicates a successful read in this simple example. A frontend can request the route and use the returned JSON to display notes. In a fuller application, an Express route might ask MongoDB for the records before sending a response. Keeping a predictable response shape makes it easier for the frontend to know which fields are available.

The data journey can be summarized as: a person uses the React page, the browser sends a request, Express handles the route, the backend may read or update MongoDB, and the server returns a response. Each part has a separate role. The React interface does not directly run the Express route, and the database does not format the page.

## 3. Practical Work

- Write a small JSON example for two notes with the same fields.
- Read the Express example and identify its path, method, and response data.
- Draw the request and response path from a browser to a server and back.
- Explain where MongoDB would fit if the route needed saved note records.

## 4. Learning Outcome

The learner can describe an API exchange as a frontend request followed by a backend response and recognize JSON as a common format for the data. The Express example returns a predictable list with a success status and clearly labels its data as in-memory rather than database-backed. Tracing the request through React, Express, and potentially MongoDB reinforces each tool's role and provides context for the final MERN integration review.
