# Day 25 – Introduction to Node.js

**Date:** 20 July 2026 (Monday)

## 1. Topics Covered

- What Node.js is
- Running JavaScript outside a browser
- The Node.js runtime
- Using a JavaScript file with Node
- Basic built-in modules
- Starting a small local HTTP server

## 2. Concepts Learned

**Node.js** is a runtime that lets JavaScript run outside a web browser. A runtime provides the environment needed to execute a program. Node.js is commonly used for server-side JavaScript, although it can also run command-line tools and scripts. It does not replace JavaScript; it provides a different place and set of tools for running it.

If Node.js is installed, a JavaScript file can be run from a terminal with `node filename.js`. For example, a file containing `console.log("Hello from Node.js");` can be executed with `node app.js`. In the browser, JavaScript can access browser features such as the DOM. In Node.js, browser-only objects such as `document` are not available by default.

Node.js includes built-in modules for common tasks. The `http` module can create a basic web server. This small example responds with plain text:

```js
const http = require("node:http");

const server = http.createServer((request, response) => {
  response.end("Hello from a local server");
});

server.listen(3000);
```

Save it as `server.js` and run `node server.js`. It listens on local port 3000 until the process is stopped. This is a learning example and does not include features such as routing or error handling that a fuller server may need.

Node.js makes it possible to use JavaScript for both browser interface code and server code. The environments are different, so programs use different available APIs. Express.js, covered next, builds on Node.js and provides a convenient way to define web routes.

## 3. Practical Work

- Run a JavaScript file with Node.js and observe its console output.
- Change the message and rerun the file.
- Read the HTTP server example and identify the request and response parameters.
- If appropriate for a local learning environment, run the example and visit `http://localhost:3000`.

## 4. Learning Outcome

The learner understands Node.js as a runtime for executing JavaScript outside the browser and can distinguish that environment from browser JavaScript. Running a file from a terminal is a first step toward server-side development. The example introduces a built-in HTTP module and a local server that sends a text response. It also shows how JavaScript's environment determines which APIs are available, while preparing for Express.js as a simpler way to organize routes.
