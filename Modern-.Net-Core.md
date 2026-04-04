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
Act as a Senior .NET Architect and Technical Interviewer. Provide a list of 20 common interview questions for .NET 8+. Structure them into categories: C# Language Features (Generics, LINQ, Records), ASP.NET Core Internals (Middleware, Dependency Injection lifetimes, Kestrel), Entity Framework Core (Tracking, N+1 problem, Migrations), and Asynchronous Programming (Task vs ValueTask, ConfigureAwait). For each, provide a high-quality answer, a code snippet using C# 12 syntax, and highlight 'gotchas' like memory leaks in DI or thread pool starvation. Explain 'Captive Dependency' in .NET Dependency Injection. Provide a code example where a Singleton service depends on a Scoped service, and explain why this is a bug and how to solve it using IServiceScopeFactory.
***
As a Senior .NET Architect, I evaluate candidates on their understanding of the **runtime behavior**, **memory safety**, and **asynchronous flow**. In .NET 8+, we focus on high-performance features and clean, expressive C# 12 syntax.

---

### Special Deep Dive: The "Captive Dependency"
**The Question:** What is a "Captive Dependency" in .NET Dependency Injection?

*   **The Bug:** This occurs when a service with a **longer** lifetime holds a service with a **shorter** lifetime. The most common case is a **Singleton** depending on a **Scoped** service. 
*   **The Result:** The Scoped service is "captured" by the Singleton. It will never be disposed of as long as the application is running, effectively turning it into a Singleton. This leads to memory leaks, stale data, or DB connection issues (since `DbContext` is usually Scoped).

**Example of the Bug:**
```csharp
// This will throw an exception in Development mode by default, 
// but might fail silently in Production.
public class MySingleton(IMyScopedService captive) : IMySingleton 
{
    // captive will live forever here, which is wrong!
}
```

**The Solution: `IServiceScopeFactory`**
To use a Scoped service inside a Singleton, you must manually create a scope.
```csharp
public class MySingleton(IServiceScopeFactory scopeFactory) : IMySingleton
{
    public async Task DoWork()
    {
        using var scope = scopeFactory.CreateScope();
        var scopedService = scope.ServiceProvider.GetRequiredService<IMyScopedService>();
        await scopedService.ExecuteAsync();
    } // scope is disposed here, and so is the scopedService
}
```

---

### Category 1: C# Language Features

**1. What are Records and Primary Constructors in C# 12?**
*   **Answer:** Records provide built-in functionality for encapsulating data with value-based equality. Primary constructors (now available for classes too) allow you to define parameters directly in the declaration.
*   **Code:** `public record UserDto(int Id, string Name);`
*   **Gotcha:** Primary constructor parameters in **classes** are NOT properties by default; they are just variables in scope. In **records**, they automatically become properties.

**2. `IEnumerable<T>` vs. `IQueryable<T>`?**
*   **Answer:** `IEnumerable` is for in-memory collections (LINQ-to-Objects). `IQueryable` is for out-of-memory data sources (LINQ-to-SQL/EF), allowing the provider to translate the expression into a specific query (like SQL).
*   **Gotcha:** Calling a custom logic function inside an `IQueryable` will fail because the SQL provider cannot translate your C# method into SQL. Use `.AsEnumerable()` first to switch to memory.

**3. What is the benefit of "Generic Constraints"?**
*   **Answer:** They restrict the types that can be used for a type argument, allowing you to call methods defined in those constraints.
*   **Code:** `public class Repository<T> where T : class, IEntity, new() { ... }`

**4. Explain "Pattern Matching" in modern C#.**
*   **Answer:** It allows you to test variables against types and values elegantly using `switch` expressions and `is` keywords.
*   **Code:** 
    ```csharp
    var message = status switch {
        "Active" => "User is online",
        "Deleted" => "User no longer exists",
        _ => "Unknown status"
    };
    ```

**5. What are Default Interface Methods?**
*   **Answer:** They allow you to add new functionality to an interface without breaking existing implementations.
*   **Gotcha:** This is an architectural "smell" if overused. It should be used for backward compatibility, not as a replacement for abstract classes.

---

### Category 2: ASP.NET Core Internals

**6. Explain the DI Lifetimes.**
*   **Transient:** Created every time they are requested.
*   **Scoped:** Created once per client request (connection).
*   **Singleton:** Created once and live for the app's lifetime.
*   **Gotcha:** **Memory Leaks.** If you inject a Transient `IDisposable` into a Singleton, the Singleton will hold onto it forever, preventing disposal.

**7. Middleware vs. Action Filters.**
*   **Answer:** Middleware operates on the **Request/Response** level (global). Filters operate on the **MVC/Routing** level (access to Action context).
*   **Gotcha:** Middleware order matters. `app.UseRouting()` must come before `app.UseEndpoints()`.

**8. What is Kestrel and why use a Reverse Proxy?**
*   **Answer:** Kestrel is the cross-platform web server for .NET. We use a Reverse Proxy (IIS/Nginx) for security, load balancing, and SSL termination.

**9. `IOptions` vs `IOptionsSnapshot` vs `IOptionsMonitor`.**
*   **Answer:** `IOptions` is Singleton (read once). `IOptionsSnapshot` is Scoped (re-read per request). `IOptionsMonitor` is for real-time updates without restarting.

**10. Minimal APIs vs Controllers.**
*   **Answer:** Minimal APIs (v6+) reduce boilerplate. Controllers are better for large, complex enterprise apps with many endpoints.

---

### Category 3: Entity Framework Core

**11. Why use `AsNoTracking()`?**
*   **Answer:** It tells EF Core not to track changes for the returned entities. It's faster and uses less memory for read-only scenarios.
*   **Code:** `var users = await context.Users.AsNoTracking().ToListAsync();`

**12. What is the N+1 Problem and how to fix it?**
*   **Answer:** It happens when you load a parent and then execute a query for each child (e.g., 100 users + 100 queries for their roles). Fix it with **Eager Loading** (`.Include()`).
*   **Gotcha:** Over-using `.Include()` on many levels causes "Cartesian Explosion," making the query slow. Use `.AsSplitQuery()` in .NET 5+.

**13. What are "Shadow Properties"?**
*   **Answer:** Properties that are not in your C# class but exist in the DB (e.g., `LastUpdated`).

**14. Explain "Global Query Filters".**
*   **Answer:** Used for Soft Delete or Multi-tenancy. It automatically filters all queries for a specific entity.
*   **Code:** `modelBuilder.Entity<User>().HasQueryFilter(u => !u.IsDeleted);`

**15. How do Migrations work in a CI/CD pipeline?**
*   **Answer:** Never use `context.Database.Migrate()` at runtime in production. Instead, generate **Idempotent SQL Scripts** and run them as part of the deployment.

---

### Category 4: Asynchronous Programming

**16. `Task` vs. `ValueTask`.**
*   **Answer:** `Task` is a reference type (heap allocation). `ValueTask` is a value type (struct). Use `ValueTask` for methods that often return synchronously to save memory.
*   **Gotcha:** You cannot `await` a `ValueTask` twice or call `.Result` on it safely.

**17. What is "Thread Pool Starvation"?**
*   **Answer:** Occurs when many threads are blocked (usually by `.Result` or `.Wait()`), and the pool can't spin up new ones fast enough to handle requests.
*   **Gotcha:** **Always use `await`.** Never use `.GetAwaiter().GetResult()` in async code.

**18. What is the purpose of `CancellationToken`?**
*   **Answer:** It allows you to stop a long-running task if the user cancels the request or the browser is closed.
*   **Code:** `public async Task<List<Data>> GetAsync(CancellationToken ct) { ... }`

**19. Does `ConfigureAwait(false)` still matter in .NET Core?**
*   **Answer:** In ASP.NET Core, there is no `SynchronizationContext`, so `ConfigureAwait(false)` isn't strictly needed for performance. However, it's still best practice in **Library code** to avoid issues in UI apps (WinForms/WPF).

**20. `await foreach` (IAsyncEnumerable).**
*   **Answer:** Allows you to stream data from a source (like a DB) asynchronously as it arrives, rather than waiting for the whole list to load into memory.
*   **Code:** 
    ```csharp
    await foreach (var item in service.GetStreamingData(ct)) { 
        yield return item; 
    }
    ```
***