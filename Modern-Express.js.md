suggest a prompt for getting common interview questions and answers for Express.js
***
To get the most out of an Express.js interview prep session, your prompt should focus on the **Request-Response cycle**, **Middleware architecture**, and **Security/Production readiness**. Since Express is "unopinionated," interviewers often look for how you structure your code and handle errors.

Here are three prompt options for Express.js:

### Option 1: The "Middleware & Architecture" Focus (Best for overall prep)
This prompt focuses on the core "plumbing" of Express apps.

> "Act as a Senior Backend Developer and Technical Interviewer. Provide 15 common Express.js interview questions ranging from intermediate to advanced. Structure them into categories: **Middleware Mechanics (Next, error-handling middleware), Routing & Request Handling (params vs query vs body), Security Best Practices (CORS, Helmet, Rate Limiting), and Application Structure (MVC pattern in Express).** For each, provide a high-quality answer, a code snippet using modern ES Modules (import/export), and highlight 'gotchas' like why order matters in middleware declaration."

### Option 2: The "API Design & Error Handling" Focus (Best for REST API roles)
Focuses on how to build robust, production-grade APIs.

> "I am interviewing for a Node/Express API Developer role. Provide 12 advanced questions and answers focusing specifically on: **Centralized Error Handling, Input Validation (using Joi or Zod with Express), JWT Authentication middleware, and Async/Await integration in Express 4 vs 5.** Include code snippets showing how to avoid the 'unhandled promise rejection' trap in Express 4 and how to structure a clean router folder."

### Option 3: The "Full-Stack Context" Focus (Best for Junior/Mid roles)
Focuses on the basics and how Express connects to the frontend and database.

> "Act as a Technical Lead. Provide 10 interview questions and answers for a Mid-level Express.js developer. Cover: **The difference between app.use() and app.all(), how to serve static files, template engines vs JSON APIs, and connecting Express to a database (ODM/ORM like Mongoose or Sequelize).** Explain the 'gotcha' of sending multiple responses in one route handler (Error: Cannot set headers after they are sent to the client)."

---

### Key "Express.js" Topics you should ensure the AI covers:
If you want to customize your own prompt, make sure these specific concepts are included:

1.  **The `next()` function:** What happens if you don't call it? (The request hangs).
2.  **Error-Handling Middleware:** Why does it need **four** arguments `(err, req, res, next)` instead of three? (This is how Express identifies it as an error handler).
3.  **Middleware Execution Order:** How `app.use(express.json())` must come before your routes.
4.  **Route Parameters vs. Query Strings:** When to use `/users/:id` vs `/users?id=123`.
5.  **Security Headers:** The importance of the `helmet` package.
6.  **Express 5.0 Changes:** The fact that Express 5 now handles rejected promises automatically (unlike Express 4).
7.  **`res.send()` vs `res.json()` vs `res.end()`:** When to use each.

### Pro-Tip for Express Interviews:
Ask the AI to explain this specific "gotcha":
*"Explain the 'Headers already sent' error. Provide a code example of a common mistake that causes this (e.g., missing a return statement after a res.redirect) and how to fix it."* 

This is the #1 most common bug developers face when starting with Express.
***
Act as a Senior Backend Developer and Technical Interviewer. Provide 15 common Express.js interview questions ranging from intermediate to advanced. Structure them into categories: Middleware Mechanics (Next, error-handling middleware), Routing & Request Handling (params vs query vs body), Security Best Practices (CORS, Helmet, Rate Limiting), and Application Structure (MVC pattern in Express). For each, provide a high-quality answer, a code snippet using modern ES Modules (import/export), and highlight 'gotchas' like why order matters in middleware declaration. Explain the 'Headers already sent' error. Provide a code example of a common mistake that causes this (e.g., missing a return statement after a res.redirect) and how to fix it.
***
As a Senior Interviewer, I evaluate an Express.js developer by how they manage the **Request-Response cycle**. Express is deceptively simple, but production-grade Express requires a deep understanding of middleware execution, error propagation, and security layers.

---

### Special Deep Dive: "Error [ERR_HTTP_HEADERS_SENT]"
**The Question:** What causes the "Cannot set headers after they are sent to the client" error?

*   **The Cause:** This happens when your code attempts to send a response (via `res.send`, `res.json`, `res.redirect`, etc.) to the client **more than once** for a single request. 
*   **The Trap:** Many developers assume that calling `res.send()` stops the execution of the function. **It does not.** The function continues to run unless you explicitly `return`.

**Common Mistake & Fix:**
```javascript
// BAD: If an error occurs, both res.status(400) AND res.json(data) will fire.
export const createUser = (req, res) => {
  if (!req.body.name) {
    res.status(400).json({ error: 'Name is required' });
    // MISSING RETURN HERE!
  }
  res.json({ message: 'User created' }); // This triggers the error
};

// GOOD: Use 'return' to stop execution immediately
export const createUserFixed = (req, res) => {
  if (!req.body.name) {
    return res.status(400).json({ error: 'Name is required' });
  }
  return res.json({ message: 'User created' });
};
```

---

### Phase 1: Middleware Mechanics

**1. What exactly is "Middleware" in Express?**
*   **Answer:** Middleware is a function that has access to the Request (`req`), Response (`res`), and the `next` function. It sits between the raw request and the final route handler, used for logging, auth, parsing, or modifying the request object.
*   **Gotcha:** If you don't call `next()` or send a response, the request will hang indefinitely.

**2. Why does error-handling middleware have 4 arguments?**
*   **Answer:** Express identifies middleware types by their "arity" (number of arguments). A function with 4 arguments `(err, req, res, next)` is specifically treated as an Error Handler.
*   **Code:**
    ```javascript
    export const globalErrorHandler = (err, req, res, next) => {
      console.error(err.stack);
      res.status(500).send('Something broke!');
    };
    ```

**3. Does the order of `app.use()` calls matter?**
*   **Answer:** Yes, critically. Middleware is executed in the order it is defined. 
*   **Gotcha:** If you define your routes *before* `app.use(express.json())`, `req.body` will be `undefined` inside your route handlers.

**4. What is the difference between `app.use()` and `app.all()`?**
*   **Answer:** `app.use()` is used to mount middleware at a path; it matches any path that *starts* with that pattern. `app.all()` matches an exact path for *all* HTTP methods (GET, POST, etc.).

---

### Phase 2: Routing & Request Handling

**5. `req.params` vs `req.query` vs `req.body` - when to use each?**
*   **Answer:** 
    *   `params`: For URL segments (`/user/:id`).
    *   `query`: For optional filters (`/search?term=apple`).
    *   `body`: For data sent in POST/PUT requests (requires a parser).
*   **Gotcha:** Everything in `params` and `query` is a **string**. You must cast them to numbers if needed.

**6. How do you handle async errors in Express 4 vs 5?**
*   **Answer:** In Express 4, if an error occurs in an `async` route, you **must** catch it and pass it to `next(err)`. In Express 5, rejected promises are automatically passed to the error handler.
*   **Code (Express 4):**
    ```javascript
    app.get('/data', async (req, res, next) => {
      try {
        const data = await fetchData();
        res.json(data);
      } catch (err) {
        next(err); // Essential in v4
      }
    });
    ```

**7. How do you group routes for a clean architecture?**
*   **Answer:** Use `express.Router()`. It creates modular, mountable route handlers.
*   **Code:**
    ```javascript
    const userRouter = express.Router();
    userRouter.get('/:id', getUser);
    app.use('/api/users', userRouter);
    ```

---

### Phase 3: Security Best Practices

**8. What is CORS and how do you handle it?**
*   **Answer:** Cross-Origin Resource Sharing. By default, browsers block frontend apps from making requests to a different domain. The `cors` middleware adds the necessary headers.
*   **Code:**
    ```javascript
    import cors from 'cors';
    app.use(cors({ origin: 'https://trusted-app.com' }));
    ```

**9. What does the `helmet` package do?**
*   **Answer:** It is a collection of 15 smaller middleware functions that set security-related HTTP headers (e.g., hiding `X-Powered-By: Express`, preventing clickjacking).
*   **Gotcha:** Interviewers love asking why we hide `X-Powered-By`. **Answer:** It prevents "fingerprinting," making it harder for attackers to know what tech stack you're using.

**10. How do you prevent Brute Force attacks in Express?**
*   **Answer:** Use Rate Limiting. The `express-rate-limit` middleware limits the number of requests from a single IP.
*   **Code:**
    ```javascript
    import rateLimit from 'express-rate-limit';
    const limiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 100 });
    app.use(limiter);
    ```

**11. How should you store JWTs sent from the client?**
*   **Answer:** Never in `localStorage`. They should be sent via an `httpOnly` cookie to prevent XSS (Cross-Site Scripting) attacks.

---

### Phase 4: Application Structure (MVC)

**12. Explain the MVC pattern in the context of Express.**
*   **Answer:**
    *   **Model**: Database schema (Mongoose/Sequelize).
    *   **View**: The response (JSON or Template engine).
    *   **Controller**: The logic that handles the request and talks to the Model.
*   **Gotcha:** Keep your Controllers "thin" by moving business logic into a **Service Layer**.

**13. How do you handle environment-specific configurations?**
*   **Answer:** Use `.env` files with the `dotenv` package.
*   **Gotcha:** Never commit your `.env` file to Git. Use a `.env.example` as a template for other devs.

**14. What is the "Wrapper" pattern for async routes?**
*   **Answer:** To avoid `try/catch` blocks in every single route, you can create a higher-order function to catch errors.
*   **Code:**
    ```javascript
    const catchAsync = (fn) => (req, res, next) => {
      fn(req, res, next).catch(next);
    };
    app.get('/users', catchAsync(async (req, res) => { ... }));
    ```

**15. How do you implement a "Graceful Shutdown" in Express?**
*   **Answer:** Listen for `SIGTERM` or `SIGINT` signals. Stop the server from accepting new connections, finish existing requests, and then close database connections.
*   **Code:**
    ```javascript
    const server = app.listen(3000);
    process.on('SIGTERM', () => {
      server.close(() => {
        console.log('Process terminated');
        db.close();
      });
    });
    ```
***