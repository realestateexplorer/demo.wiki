This comprehensive list is categorized by technology and complexity, focusing on the "Why" and "How" rather than just the "What," which is typical for experienced developer interviews.

---

### Phase 1: Core Java (Advanced)
1.  How does the **G1 Garbage Collector** differ from ZGC or Shenandoah?
2.  Explain the internal working of **HashMap** in Java 8+ (handling collisions with balanced trees).
3.  What is the difference between `CompletableFuture.supplyAsync()` and `runAsync()`?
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