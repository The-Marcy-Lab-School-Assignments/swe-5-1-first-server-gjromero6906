# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content.

---

## Question 1: Server Basics

What does it mean for a server to be "listening"? In your answer, explain the roles of **host**, **port**, and **localhost**.

**Your answer here**:
When a server is “listening,” it means the server is actively waiting for incoming network requests on a specific address and port. In Node.js, this happens when you call `server.listen(port, host)`, which tells the server where to accept connections. The host refers to the network address the server is bound to. For example, "127.0.0.1" limits access to the local machine, while "0.0.0.0" allows connections from other network interfaces. The port is a numeric communication endpoint, such as 3000 or 8080, that identifies a specific process running on the host. You can think of the host as the building and the port as the apartment number inside it. localhost is a hostname that refers to your own computer and maps to the IP address 127.0.0.1. When you go to http://localhost:3000, your browser is sending a request to a server running on your own machine.

---

## Question 2: req and res

In the callback passed to `http.createServer((req, res) => { ... })`, what are `req` and `res`? Give at least one example of a property or method from each, and explain what it does.

**Your answer here**:
In the callback function passed to` http.createServer((req, res) => { ... })`, req and res represent the request and response objects. The req object contains information about what the client is asking for, such as req.url, which shows the requested path (for example, /about), and req.method, which indicates the HTTP method like `GET or POST`. These properties help the server understand what action the client wants to perform. The res object is used by the server to send data back to the client. It includes methods such as `res.setHeader() `to define response headers and` res.end()` to send the response and close the connection. Together, req and res allow the server to receive information from the client and send back an appropriate response.

---

## Question 3: Routing

What is **routing** in the context of a server, and how do you implement it using `node:http`? Why is it important to use `return` after calling `res.end()`?

**Your answer here**:
Routing in the context of a server refers to the process of determining how the server should respond based on the request’s URL and HTTP method. For example, a request to / might return a homepage, while a request to /about returns an about page. When using the built-in node:http module, routing is typically implemented with conditional statements that check` req.url and req.method`, then send a corresponding response. It is important to use return after calling `res.end()` because `res.end()` completes the response, but it does not automatically stop the function from running. Without return, the server might continue executing additional code and attempt to send another response, which would cause an error such as “Cannot set headers after they are sent.” Using return ensures that only one response is sent per request and prevents unintended behavior.
