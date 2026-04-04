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