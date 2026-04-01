This comprehensive list is categorized by technology and complexity, focusing on the "Why" and "How" rather than just the "What," which is typical for experienced developer interviews.

---

### Phase 1: Core Java (Advanced)
1.  How does the **G1 Garbage Collector** differ from ZGC or Shenandoah?
The transition from **G1 (Garbage First)** to ultra-low latency collectors like **ZGC** and **Shenandoah** represents a massive shift in how the JVM manages memory.

The fundamental difference lies in **when the application threads are stopped.** While G1 pauses the application to move objects, ZGC and Shenandoah do almost everything while the application is still running.

---

### 1. G1 GC (The "Balanced" Collector)
G1 has been the default since Java 9. It divides the heap into regions and is **generational** (separating young and old objects).

*   **How it works:** It identifies regions with the most "garbage" and collects them first (hence "Garbage First").
*   **STW (Stop-The-World) Phases:** G1 must stop all application threads during the **Evacuation** phase (moving objects from one region to another to defragment memory). 
*   **Pause Times:** Usually target 200ms. As the heap grows (e.g., 64GB+), these pauses can become significantly longer because moving more objects takes more time.
*   **Best for:** General-purpose applications where a 100-200ms lag is acceptable.

### 2. ZGC (The "Scalable" Low-Latency Collector)
Introduced as production-ready in Java 15, ZGC is designed for ultra-low latency.

*   **The Big Difference:** ZGC performs **Concurrent Compaction**. This means it moves objects from one memory location to another while the application threads are still running.
*   **Pause Times:** Sub-millisecond (often < 0.1ms). Crucially, the pause time **does not increase** with the size of the heap. A 1TB heap has the same pause time as a 128MB heap.
*   **How it works (Colored Pointers):** ZGC uses metadata bits in the object pointer itself (Colored Pointers) and "Load Barriers." When your code tries to access an object, the Load Barrier checks the pointer bits. If the object has been moved by the GC, the barrier "remaps" the pointer to the new location before your code ever sees it.
*   **Best for:** Massive heaps (up to 16TB) and applications where latency is critical (e.g., high-frequency trading, real-time bidding).

### 3. Shenandoah (The "Aggressive" Low-Latency Collector)
Developed by Red Hat, Shenandoah is very similar to ZGC in its goals but uses a different technical approach.

*   **The Big Difference:** Like ZGC, it does **Concurrent Evacuation**. It moves objects while the application is running.
*   **Pause Times:** Very low (typically < 10ms), independent of heap size.
*   **How it works (Brooks Pointers / Load Barriers):** Historically, Shenandoah used a "Brooks Pointer" (an extra field in every object pointing to itself). If the object moved, that pointer was updated to the new location. Modern versions use a "Load Reference Barrier" similar to ZGC.
*   **Difference from ZGC:** Shenandoah is often more aggressive in compacting the heap. While ZGC was non-generational for a long time (Generational ZGC arrived in Java 21), Shenandoah has experimented with different regional strategies earlier.

---

### Comparison Table

| Feature | G1 GC | ZGC | Shenandoah |
| :--- | :--- | :--- | :--- |
| **Primary Goal** | High throughput + Predictable pauses | Ultra-low latency | Ultra-low latency |
| **Max Pause Time** | 100ms – 200ms+ | **< 1ms** | **< 10ms** |
| **Pause vs Heap Size** | Pauses grow with heap size | Constant (Size doesn't matter) | Constant (Size doesn't matter) |
| **Compaction** | Stop-The-World (STW) | **Concurrent** | **Concurrent** |
| **Memory Overhead** | Moderate | Higher (due to Colored Pointers) | Higher (due to extra barriers) |
| **Throughput** | High | Lower (CPU used for GC) | Lower (CPU used for GC) |
| **Heap Size** | 4GB – 64GB+ | 8MB – 16TB | 8MB – Multiple TB |

---

### Summary: Which one to choose?

1.  **Use G1** if you have a medium-sized heap and your application can tolerate occasional 200ms pauses. It is the most "mature" and resource-efficient in terms of CPU.
2.  **Use ZGC** if you have a very large heap (32GB+) or your SLA requires **consistent sub-millisecond response times**. It is the gold standard for modern low-latency Java.
3.  **Use Shenandoah** if you are on a distribution (like Red Hat OpenJDK) that supports it and you need ZGC-like performance but find it fits your specific workload's footprint better.

**The Trade-off:** With ZGC and Shenandoah, you are essentially "trading CPU for Latency." Because the GC is doing work (moving objects) at the same time as your application, your overall application throughput might drop by 5-15% compared to G1, but you will never see a "long freeze."
***
2.  Explain the internal working of **HashMap** in Java 8+ (handling collisions with balanced trees).
In Java 8, the `HashMap` underwent a significant internal upgrade to address a specific vulnerability: **Hash DoS attacks** (where many keys result in the same hash code, slowing performance to $O(n)$). 

Here is the step-by-step internal breakdown for Java 8+.

---

### 1. The Core Structure
A `HashMap` is an array of **Buckets** (the internal table). Each bucket is essentially the head of a data structure that stores entries.
*   **Java 7:** Buckets only used **Linked Lists**. Performance was $O(n)$ in the worst-case collision scenario.
*   **Java 8+:** Buckets start as **Linked Lists** but can transform into **Balanced Red-Black Trees** if a collision threshold is met.

### 2. The Hashing Mechanism
When you call `put(key, value)`:
1.  **Hash Calculation:** Java calls `key.hashCode()`. 
2.  **The "Spread" Function:** To ensure bits from the higher part of the hash influence the lower part (reducing collisions), Java performs:
    `hash = (h = key.hashCode()) ^ (h >>> 16)`
3.  **Index Calculation:** The bucket index is determined by:
    `index = (n - 1) & hash` (where `n` is the current array capacity).

### 3. Collision Handling & Treeification
If two different keys result in the same index, a collision occurs.

#### Phase A: Linked List (The Default)
The entry is added to a Linked List in that bucket. Search time is **$O(k)$**, where $k$ is the number of elements in that bucket.

#### Phase B: Treeification (The Upgrade)
If the number of elements in a single bucket exceeds a specific threshold, the Linked List is converted into a **Red-Black Tree**. This is governed by three constants:
*   **`TREEIFY_THRESHOLD` (8):** When a bucket reaches 8 nodes, it is a candidate for treeification.
*   **`MIN_TREEIFY_CAPACITY` (64):** Even if a bucket has 8 nodes, Java will **not** treeify unless the total number of buckets in the HashMap is at least 64. If the map is smaller, it will simply **resize** (expand the array) instead.
*   **`UNTREEIFY_THRESHOLD` (6):** During a resize or removal, if a tree's size drops to 6, it is converted back into a Linked List to save memory.

### 4. Why Red-Black Trees?
*   **Worst-case Performance:** In a Linked List, the worst case is $O(n)$. In a Red-Black Tree (a balanced binary search tree), the worst case is **$O(\log n)$**.
*   **Memory Trade-off:** `TreeNode` objects take up roughly twice the space of regular `Node` objects. This is why Java doesn't start with trees and only converts when the "cost" of the search outweighs the "cost" of the memory.

### 5. Resizing and the "High-Low" Bit Optimization
When the total number of elements exceeds the `Load Factor` (default 0.75), the `HashMap` doubles its capacity. 

In Java 7, every element had to be re-hashed and re-indexed. 
In Java 8, a clever trick is used:
*   Because the capacity doubles (power of 2), a node either **stays at the same index** or **moves to `oldIndex + oldCapacity`**.
*   This is determined by checking a single bit: `(hash & oldCapacity) == 0`.
*   This avoids expensive re-calculations and keeps the redistribution efficient.

---

### Summary for the Interviewer
"In Java 8, `HashMap` manages collisions by using a Linked List. However, once a bucket exceeds 8 entries and the total map capacity is at least 64, that bucket is 'treeified' into a Red-Black Tree. This improves the worst-case lookup time from $O(n)$ to $O(\log n)$. When the bucket size shrinks back to 6, it is converted back to a Linked List to conserve memory."

**Follow-up Question to expect:** *"What happens if the keys in a tree-based bucket do not implement `Comparable`?"*
**Answer:** *Java uses the class name and identity hash code of the keys as a tie-breaker to maintain the order required for the Red-Black Tree.*
***
3.  What is the difference between `CompletableFuture.supplyAsync()` and `runAsync()`?
The difference between `CompletableFuture.supplyAsync()` and `runAsync()` boils down to whether the asynchronous task **returns a result** or simply **performs an action**.

Here is the breakdown:

### 1. `supplyAsync()`
Use this when the asynchronous task **produces a value** that you need to use later in your processing pipeline.

*   **Functional Interface:** Takes a `Supplier<U>`.
*   **Return Type:** Returns `CompletableFuture<U>`.
*   **Use Case:** Fetching data from a database, calling an external API, or performing a calculation.

**Example:**
```java
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    // Simulate a long-running task
    Thread.sleep(1000);
    return "Data from API";
});

// You can chain the result
future.thenApply(result -> result + " processed")
      .thenAccept(System.out::println);
```

---

### 2. `runAsync()`
Use this when you want to run a task asynchronously for its **side effects** (fire-and-forget), and you do not need a result back.

*   **Functional Interface:** Takes a `Runnable`.
*   **Return Type:** Returns `CompletableFuture<Void>`.
*   **Use Case:** Sending an email notification, logging data, or updating a cache where the success/failure of the task doesn't return data.

**Example:**
```java
CompletableFuture<Void> future = CompletableFuture.runAsync(() -> {
    // Simulate a background task
    Thread.sleep(1000);
    System.out.println("Email sent successfully!");
});

// Since there is no result, you usually chain with thenRun
future.thenRun(() -> System.out.println("All background tasks finished."));
```

---

### Key Comparison Table

| Feature | `supplyAsync()` | `runAsync()` |
| :--- | :--- | :--- |
| **Input Argument** | `Supplier<U>` (takes nothing, returns U) | `Runnable` (takes nothing, returns nothing) |
| **Future Result** | `CompletableFuture<U>` | `CompletableFuture<Void>` |
| **Purpose** | To fetch or compute a value | To run a side-effect/background task |
| **Typical Chaining** | `.thenApply()`, `.thenCompose()` | `.thenRun()`, `.thenAccept()` |

---

### Common Features (Important for Experienced Devs)
1.  **Thread Pool:** Both methods, by default, use the **`ForkJoinPool.commonPool()`** if no executor is provided.
2.  **Custom Executor:** Both have an overloaded version that accepts an `Executor`.
    *   *Tip:* In production Spring Boot apps, you should **always** pass a custom `ThreadPoolTaskExecutor` to avoid saturating the common pool, which is shared by all CompletableFutures and Parallel Streams in the JVM.
    ```java
    // Example with custom executor
    CompletableFuture.supplyAsync(() -> fetch(), myCustomExecutor);
    ```
3.  **Exception Handling:** Both can handle exceptions using `.exceptionally()` or `.handle()`. Even though `runAsync` returns `Void`, it can still throw an exception that prevents subsequent stages from running.

### Which one to choose?
*   Need to return a `User` object? **`supplyAsync`**
*   Need to send a "Welcome" email in the background? **`runAsync`**
***
4.  How do you prevent a **Deadlock** in a multi-threaded application?
5.  Explain the **Java Memory Model (JMM)** and the significance of the `volatile` keyword.
6.  How does `ThreadLocal` work, and what are its memory leak risks?
7.  What are **Virtual Threads** (Project Loom) and how do they change scalability?
8.  Explain the difference between **fail-fast** and **fail-safe** iterators.
9.  How would you implement a custom **Annotation** and process it using Reflection?
10. What is the difference between `Loom` (Virtual Threads) and Platform Threads?
11. How do **Sealed Classes** and **Records** (Java 14/17) improve domain modeling?
12. Explain the **Diamond Problem** in Java and how Default Methods in Interfaces handle it.
13. How does the **Fork/Join Framework** work internally?
14. What is the "False Sharing" problem in multi-threading?
15. Compare `synchronized` block vs. `ReentrantLock`. When would you prefer the latter?
16. How do you detect a memory leak in a production Java application?
17. Explain the **Strong, Soft, Weak, and Phantom references**.
18. What is the difference between `Stream.map()` and `Stream.flatMap()`?
19. How does the `invokedynamic` instruction work in the JVM?
20. Explain the **Module System (JPMS)** introduced in Java 9.

---

### Phase 2: Spring Framework (Core)
21. Describe the **Spring Bean Lifecycle** in detail.
22. What is the difference between `@Component`, `@Service`, `@Repository`, and `@Controller`?
23. How does **Dependency Injection** work under the hood in Spring?
24. Explain the difference between **Constructor Injection** and **Setter Injection**. Why is Constructor preferred?
25. How do you handle **Circular Dependencies** in Spring?
26. What are **Bean Post Processors** and **BeanFactory Post Processors**?
27. Explain **Spring AOP** concepts: Aspect, JoinPoint, Advice, and Pointcut.
28. How does Spring handle **Proxying** (JDK Dynamic Proxy vs. CGLIB)?
29. What is the difference between `BeanFactory` and `ApplicationContext`?
30. How do you implement a custom **Scope** in Spring?
31. What is the use of `@Lookup` annotation?
32. Explain the difference between `@Bean` and `@Component`.
33. How does Spring’s `@Transactional` annotation work internally?
34. What is **Object-Relational Mapping (ORM)** impedance mismatch?
35. How do you use `@Qualifier` and `@Primary` together?

---

### Phase 3: Spring Boot
36. How does **Spring Boot Auto-configuration** work? (Explain `@EnableAutoConfiguration`).
37. What is the purpose of `spring-boot-starter-parent`?
38. How can you override a specific auto-configured bean?
39. Explain the use of **Spring Boot Actuator**. Which endpoints have you used?
40. How do you create a **Custom Starter** in Spring Boot?
41. What is the difference between `application.properties` and `application.yml`?
42. How do you manage **Profiles** (Dev/Prod) in a Spring Boot application?
43. How does Spring Boot handle **Logging** by default?
44. Explain the significance of `@SpringBootApplication`.
45. How do you externalize configuration using **Spring Cloud Config**?
46. What is the difference between an **Embedded Server** and an External Server?
47. How do you secure Actuator endpoints?
48. What are **Conditional Annotations** (`@ConditionalOnProperty`, `@ConditionalOnClass`)?
49. How do you perform **Validation** in Spring Boot (JSR 303)?
50. Explain the role of `CommandLineRunner` and `ApplicationRunner`.

---

### Phase 4: Hibernate & JPA
51. What is the difference between `get()` and `load()` in Hibernate?
52. Explain the **N+1 Select Problem** and how to solve it.
53. What are the different **Inheritance Mapping** strategies in Hibernate?
54. Explain the difference between **First-level cache** and **Second-level cache**.
55. How do you implement **Pessimistic Locking** vs. **Optimistic Locking**?
56. What is the `@Version` annotation used for?
57. Explain the entity states: **Transient, Persistent, Detached, Removed**.
58. What is the difference between `update()`, `merge()`, and `saveOrUpdate()`?
59. How do you handle **LazyInitializationException**?
60. Explain **FetchType.LAZY** vs **FetchType.EAGER**.
61. What are **Hibernate Proxies**?
62. How does `spring-data-jpa` create queries from method names?
63. What is the difference between `JPQL` and `Native SQL`?
64. How do you use **Criteria API** and when is it preferred over HQL?
65. Explain the `@JoinColumn` and `@MappedBy` attributes in relationships.
66. How do you handle **Batch Inserts/Updates** in Hibernate?
67. What is the purpose of `EntityGraph`?
68. How do you map a `Collection` of basic types using `@ElementCollection`?
69. Explain the **Dirty Checking** mechanism in Hibernate.
70. How do you integrate Hibernate with a connection pool like **HikariCP**?

---

### Phase 5: Spring Security & Performance
71. Explain the **Spring Security Filter Chain**.
72. What is the difference between **Authentication** and **Authorization**?
73. How does **JWT (JSON Web Token)** work in Spring Boot?
74. What is **OAuth2** and **OpenID Connect**?
75. How do you prevent **CSRF** and **XSS** attacks in Spring?
76. Explain **Method Level Security** (`@PreAuthorize`, `@Secured`).
77. How would you optimize a slow-performing Spring Boot API?
78. What is **Connection Pooling** and why is it important?
79. How do you handle **Distributed Transactions** (Saga Pattern)?
80. What are the common reasons for a **Memory Leak** in a Spring Boot app?

---

### Phase 6: Microservices & Design Patterns
81. What is the **Circuit Breaker** pattern? (Resilience4j).
82. Explain the **Service Discovery** pattern (Eureka).
83. What is an **API Gateway** (Spring Cloud Gateway)?
84. Explain the **Saga Pattern** for distributed transactions.
85. What is **CQRS** (Command Query Responsibility Segregation)?
86. How do you handle **Distributed Logging** (ELK Stack / Sleuth / Zipkin)?
87. What is the difference between **Monolithic** and **Microservices** architecture?
88. Explain the **Adapter Pattern** and where you've used it in Java.
89. How do you implement the **Strategy Pattern** using Spring's Dependency Injection?
90. Explain the **Factory Pattern** vs **Abstract Factory**.
91. What is the **Singleton Pattern**? Is the Spring Bean a true Singleton?
92. How do you achieve **Event-Driven Microservices** using Kafka or RabbitMQ?
93. What is **Backpressure** in Reactive Programming (Project Reactor)?
94. Explain the difference between `Mono` and `Flux` in Spring WebFlux.
95. How do you handle **Blue-Green Deployment** or **Canary Releases**?

---

### Phase 7: Database & Transactions
96. Explain **Transaction Propagation** levels (`REQUIRED`, `REQUIRES_NEW`, etc.).
97. Explain **Transaction Isolation** levels (Read Uncommitted, Read Committed, Repeatable Read, Serializable).
98. What is the difference between a **Primary Key** and a **Unique Key**?
99. How do you handle **Deadlocks** at the Database level?
100. When would you use a **NoSQL** database (like MongoDB) over a RDBMS (Postgres/MySQL) in a Java project?

---

### Bonus: Practical / Scenario Questions
*   "Your application is running fine, but suddenly CPU usage spikes to 100%. What is your step-by-step debugging process?"
*   "If a third-party API you depend on becomes very slow, how do you prevent your entire system from crashing?"
*   "How do you design a system to handle 1 million requests per second in Java?"