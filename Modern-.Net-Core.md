suggest a prompt for getting common interview questions and answers for .Net Core
***
To get the most effective .NET Core (Modern .NET) interview preparation, your prompt needs to cover **C# language features**, **ASP.NET Core internals**, **Entity Framework Core**, and **Performance/Memory Management**.

Here are three prompt options tailored to different seniority levels:

### Option 1: The "Senior .NET Developer" Focus (Best for overall prep)
This prompt covers the full stack of modern .NET development.

> "Act as a Senior .NET Architect and Technical Interviewer. Provide a list of 20 common interview questions for .NET 8+. Structure them into categories: **C# Language Features (Generics, LINQ, Records), ASP.NET Core Internals (Middleware, Dependency Injection lifetimes, Kestrel), Entity Framework Core (Tracking, N+1 problem, Migrations), and Asynchronous Programming (Task vs ValueTask, ConfigureAwait).** For each, provide a high-quality answer, a code snippet using C# 12 syntax, and highlight 'gotchas' like memory leaks in DI or thread pool starvation."

### Option 2: The "Performance & Architecture" Focus (Best for Lead roles)
Focuses on how the CLR works, high-performance code, and microservices.

> "I am interviewing for a Lead .NET Developer role. Provide 15 advanced questions and answers focusing on: **The Garbage Collector (Generations, LOH), Span<T> and Memory<T> for zero-allocation code, gRPC vs REST in .NET, Background Services (IHostedService), and Microservices patterns (Health Checks, API Gateways).** Explain the 'gotcha' of using `async void` and the difference between `IEnumerable`, `IQueryable`, and `IAsyncEnumerable`. Include code snippets for high-performance scenarios."

### Option 3: The "Web API & Security" Focus (Best for Backend-heavy roles)
Focuses on building robust, secure APIs.

> "Act as a Technical Interviewer focusing on ASP.NET Core Web APIs. Provide 12 questions and answers regarding: **Minimal APIs vs Controller-based APIs, Filter Pipeline vs Middleware, JWT Authentication/Authorization policies, and Model Validation (FluentValidation).** Include a section on 'Dependency Injection' specifically explaining the 'Captive Dependency' problem. Provide code snippets showing how to implement a custom Middleware and a Global Exception Handler using `IExceptionHandler` (introduced in .NET 8)."

---

### Key ".NET" Topics you should ensure the AI covers:
If you want to customize your own prompt, make sure these "must-know" topics are included:

1.  **Dependency Injection (DI) Lifetimes:** The difference between `Transient`, `Scoped`, and `Singleton`.
2.  **The Middleware Pipeline:** How the order of `app.Use...` calls affects the request.
3.  **Async/Await Internals:** Why you should avoid `.Result` or `.Wait()` (Deadlocks).
4.  **EF Core Performance:** The difference between `AsNoTracking()` and default tracking.
5.  **C# Records:** Why they are used (Immutability and Value-based equality).
6.  **Yield Return:** How deferred execution works in LINQ.
7.  **ValueTask vs Task:** When to use `ValueTask` to reduce heap allocations.
8.  **The Kestrel Server:** Why we usually use a reverse proxy (like Nginx/IIS) in front of it.

### Pro-Tip for .NET Interviews:
Ask the AI to explain this specific "Senior" scenario:
*"Explain 'Captive Dependency' in .NET Dependency Injection. Provide a code example where a Singleton service depends on a Scoped service, and explain why this is a bug and how to solve it using IServiceScopeFactory."*

This is a classic "Senior" level question that tests if a developer understands the underlying memory and lifecycle management of the framework.
***