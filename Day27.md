# Day 27 – Introduction to MongoDB

**Date:** 22 July 2026 (Wednesday)

## 1. Topics Covered

- Purpose of a database
- Introduction to MongoDB
- Databases, collections, and documents
- Document-shaped data
- Fields and values
- How a backend can use stored information

## 2. Concepts Learned

A **database** stores information so an application can retrieve and manage it later. For example, a notes application may need to keep notes after a person closes a browser. A database is different from text that exists only temporarily in a page's JavaScript memory.

**MongoDB** is a document database. Its data is organized into databases, collections, and documents. A database groups related data. A **collection** is a group of similar records, and a **document** is one record made of fields and values. A collection of notes might contain one document for each note.

A document often looks similar to a JavaScript object:

```js
{
  title: "First note",
  text: "Review HTML elements",
  completed: false
}
```

The field names describe the stored values. MongoDB stores documents in BSON, a binary format based on JSON-like data with additional types. The example is illustrative data, not a connection configuration or a complete database program.

An application backend can use a database driver or a library to request data from MongoDB. The backend can then return selected information to the frontend. Keeping database access in the backend is a common design so the browser does not need direct access to database credentials.

Documents can represent different kinds of data, but they should still have a structure that makes sense for the application. A beginner should focus on what data needs to be stored and how the application might read it, rather than trying to design a complicated database.

## 3. Practical Work

- Sketch a database for a simple reading list and name one collection.
- Write two example documents with title and author fields.
- Add a boolean field to show whether one item has been read.
- Draw a diagram showing a frontend asking a backend for database information.

## 4. Learning Outcome

The learner can describe why an application may need a database and recognize MongoDB's basic organization into databases, collections, and documents. A document stores named fields and values in a JSON-like shape, making it familiar to someone who has used JavaScript objects. The lesson also introduces the backend as the layer that commonly communicates with the database and supplies data to a frontend. These concepts prepare for CRUD actions and API routes without implying that a database has been configured.
