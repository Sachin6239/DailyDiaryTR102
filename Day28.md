# Day 28 – CRUD Operations and REST APIs

**Date:** 23 July 2026 (Thursday)

## 1. Topics Covered

- Meaning of CRUD
- Create, read, update, and delete actions
- REST API as a set of HTTP endpoints
- Common HTTP method conventions
- JSON request and response data
- How an API connects a frontend and backend

## 2. Concepts Learned

**CRUD** is a short name for four common data actions: **Create**, **Read**, **Update**, and **Delete**. In a notes application, creating adds a note, reading displays notes, updating edits a note, and deleting removes one. These actions describe what a user wants to do with stored data.

A **REST API** exposes resources through URLs and uses HTTP methods to describe the requested action. A resource is a kind of thing the API manages, such as notes. A simple set of conventions could be:

| Method | Example path | Common purpose |
|---|---|---|
| `GET` | `/api/notes` | Read notes |
| `POST` | `/api/notes` | Create a note |
| `PATCH` | `/api/notes/1` | Update part of a note |
| `DELETE` | `/api/notes/1` | Delete a note |

These are conventions, not a complete implementation. The backend route receives a request, may validate its data, performs the intended operation, and sends a response. JSON is commonly used to represent request and response data because it is easy for JavaScript programs to work with.

In the MERN context, a React interface can send an HTTP request to an Express route. The backend can interact with MongoDB and return a response that React uses to update the interface. Each layer has a distinct role: React presents and gathers information, Express handles API requests, and MongoDB stores records.

APIs also need to communicate whether a request worked. HTTP status codes provide standard signals, such as a successful response or a missing resource. Detailed error handling and security are beyond this introductory entry, but should be considered when building real applications.

## 3. Practical Work

- For a book list, describe one example of each CRUD action.
- Design method and path pairs for listing and adding books.
- Sketch a JSON-like example of a new note sent to an API.
- Draw the flow from a React form, through an Express route, to MongoDB.

## 4. Learning Outcome

The learner can expand CRUD into create, read, update, and delete, and connect each action to a familiar application example. REST-style endpoints combine resource paths with HTTP methods to communicate the intended operation. JSON provides a simple format for data exchanged between the browser and server. The lesson places an API between a React interface and a database, showing how Express can handle requests and MongoDB can store records without suggesting that a full API has been implemented.
