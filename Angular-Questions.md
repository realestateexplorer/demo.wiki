# Table of Contents
- [Introduction](#introduction)
- [Usage Tips](#usage-tips)
- [FAQ](#faq)




This list is designed for **Senior and Lead Angular Developers**. It moves beyond basic syntax and focuses on architectural patterns, performance optimization, internal mechanics, and modern features (Signals, Deferrable Views, Standalone Components).

---

### **Category 1: Core Architecture & Standalone Components**

- [1](#1)

1. How does the Angular bootstrap process work in a Standalone Component-based application compared to an `NgModule`-based one?
2. Explain the benefits and drawbacks of moving a legacy enterprise application to a purely Standalone architecture.
3. How do you handle "Shared Modules" logic in a world of Standalone Components?
4. What is the role of `EnvironmentInjectors` in modern Angular?
5. How does Angular’s dependency injection tree change when using `providedIn: 'root'` vs. providing a service in a component’s `providers` array?
6. What are the practical use cases for `forwardRef()`?
7. Explain the difference between `ModuleInjector` and `ElementInjector`.
8. How does Angular resolve multi-providers, and how can you use `Optional` and `SkipSelf` decorators to control DI resolution?
9. Describe the internal mechanics of how Angular Compiler (Ivy) transforms HTML templates into JavaScript instructions.
10. What is the difference between JIT (Just-In-Time) and AOT (Ahead-Of-Time) compilation, and in what scenario would JIT still be used today?

### **Category 2: Signals & Modern Reactivity**
11. What is the fundamental difference between RxJS-based reactivity and the new Angular Signals?
12. Why are Signals considered "fine-grained" reactivity?
13. Explain the difference between `computed()` and `effect()` in Signals.
14. Why is it discouraged to write to a Signal inside an `effect()`?
15. How do you convert an RxJS Observable into a Signal and vice-versa? When should you do this?
16. How do Signal-based components improve Change Detection performance?
17. Explain the "Glitch-free" property of Signals.
18. How does `untracked()` work within a Signal context?
19. What are `input` signals and `model` signals (introduced in v17.2/v18), and how do they replace `@Input` and `@Output`?
20. How do you handle side effects in a Signal-based architecture without using `effect()`?

### **Category 3: Change Detection & Zone.js**
21. How does `Zone.js` monkey-patch browser APIs to trigger Change Detection?
22. What are the performance implications of `ChangeDetectionStrategy.OnPush`?
23. Explain the "Zoneless" Angular feature introduced in v18. Why would a team want to go Zoneless?
24. How does `ChangeDetectorRef.markForCheck()` differ from `ChangeDetectorRef.detectChanges()`?
25. Describe a scenario where `ApplicationRef.tick()` is necessary.
26. How do you run code outside of Angular’s Zone, and why would you do it?
27. What is the "ExpressionChangedAfterItHasBeenCheckedError," and what are the three most common ways to fix it (and their trade-offs)?
28. How does the `async` pipe interact with `OnPush` change detection?
29. How do Signals eventually allow Angular to bypass the need for a global top-down change detection tree walk?
30. What is the impact of heavy computations inside a template expression or a getter method?

### **Category 4: RxJS & Advanced Patterns**
31. Compare `switchMap`, `mergeMap`, `concatMap`, and `exhaustMap`. Provide real-world use cases for each.
32. What is the "Action Stream" pattern in RxJS?
33. How do you prevent memory leaks when using Observables? (Mention `takeUntilDestroyed`, `AsyncPipe`, and Manual Unsubscription).
34. Explain the difference between a `Subject`, `BehaviorSubject`, `ReplaySubject`, and `AsyncSubject`.
35. How would you implement a "Search-as-you-type" feature using RxJS operators?
36. What is "Marble Testing" and how do you use it to test complex asynchronous logic?
37. How do you handle global error handling in an RxJS stream without breaking the stream?
38. Explain the `shareReplay` operator and how it helps with caching API responses.
39. What are "Higher-Order Observables," and how do you flatten them?
40. How do you implement a retry mechanism with exponential backoff using RxJS?

### **Category 5: Performance Optimization**
41. What are "Deferrable Views" (`@defer`), and how do they differ from standard lazy loading?
42. How does the `trackBy` function (or the new `@for` track syntax) improve rendering performance?
43. Explain "Tree Shaking." How do you ensure your Angular library is tree-shakable?
44. What is "Hydration" in the context of SSR, and what is "Event Replay"?
45. How do you optimize the Initial Bundle Size of a large Angular application?
46. What are the performance benefits of using `v17+` control flow (`@if`, `@for`) over structural directives (`*ngIf`, `*ngFor`)?
47. How do you use the Angular DevTools profiler to identify bottlenecks?
48. What is "Preload Strategy" in Routing, and how can you create a custom one?
49. How would you handle a list of 10,000 items in the DOM without crashing the browser? (Virtual Scrolling).
50. Explain the impact of `Web Workers` in an Angular application for CPU-intensive tasks.

### **Category 6: State Management**
51. When should you choose NgRx/NGXS over a simple `Service-with-Signals` pattern?
52. Explain the "Redux Pattern" and how it applies to Angular.
53. What are NgRx Effects, and why are they preferred over handling side effects in components?
54. How does `StoreDevtools` help in debugging complex state transitions?
55. What is "Component Store," and when should it be used instead of a Global Store?
56. How do you handle State Hydration (persisting state to LocalStorage) in an NgRx application?
57. What are "Selectors" in NgRx, and how do they provide memoization?
58. How do you test an NgRx Reducer?
59. Explain the concept of "Immutability" and why it is critical for state management.
60. How can Signals be used to simplify local UI state compared to RxJS?

### **Category 7: Routing & Navigation**
61. How do `Resolvers` work, and why are they sometimes considered an anti-pattern?
62. Explain the difference between `CanActivate`, `CanActivateChild`, and `CanDeactivate` guards.
63. How do Functional Router Guards (introduced in v15) differ from Class-based guards?
64. How do you implement nested/child routes, and how does the `RouterOutlet` manage their lifecycle?
65. What is the `UrlSerializer`, and when would you need to override it?
66. How do you pass data between routes using the `State` object?
67. Describe how to implement a breadcrumb system using Router events.
68. How do you handle a "404 Not Found" route in a deeply nested routing configuration?
69. What is "Router Testing Harness" and how does it simplify unit testing routes?
70. How do you implement "Lazy Loading" for a component that is not tied to a route?

### **Category 8: Components & Directives Internals**
71. What is the difference between `ViewChild`, `ViewChildren`, `ContentChild`, and `ContentChildren`?
72. Explain the three types of `ViewEncapsulation` and their use cases.
73. How does "Content Projection" work with `ng-content`, and what are "Multi-slot" projections?
74. How can you dynamically create a component in Angular v13+?
75. What is the purpose of `TemplateRef` and `ViewContainerRef`?
76. Explain the lifecycle hooks: `ngOnChanges` vs `ngOnInit`. Why does `ngOnChanges` run first?
77. When would you use `AfterViewChecked` or `AfterContentChecked`, and what are the risks?
78. How do you create a custom Attribute Directive that listens to host events?
79. What is the `exportAs` property in a Directive, and how is it used?
80. How do you implement a `HostBinding` and `HostListener` without using the decorators? (using the `host` property in `@Component`).

### **Category 9: Forms (Reactive & Template-driven)**
81. Why are Reactive Forms preferred over Template-driven forms for complex enterprise apps?
82. How do you create a custom form control using `ControlValueAccessor`?
83. Explain how to implement asynchronous validators.
84. How do you handle dynamic form generation based on a JSON schema?
85. What is the difference between `patchValue` and `setValue`?
86. How do you listen to value changes in a specific field of a `FormGroup`?
87. How can you perform "Cross-field validation" (e.g., matching passwords)?
88. What are the benefits of Typed Forms (introduced in v14)?
89. How do you reset a form while maintaining the "Pristine" state of certain fields?
90. How do you handle file uploads within a Reactive Form?

### **Category 10: Security & Testing**
91. What is Cross-Site Scripting (XSS), and how does Angular’s `DomSanitizer` protect against it?
92. Explain the difference between `bypassSecurityTrustHtml` and other sanitizer methods.
93. How do you implement an `HttpInterceptor` for adding JWT tokens to requests?
94. How do you handle CSRF (Cross-Site Request Forgery) in Angular?
95. What is the difference between a `Spy` and a `Stub` in Jasmine/Karma testing?
96. How do you test a service that has an asynchronous dependency?
97. What is `TestBed`, and why is it sometimes slow in large suites? (Mention `teardown`).
98. How do you use `Harnesses` (Component Dev Kit) to write more resilient component tests?
99. Explain how to use the `fakeAsync` and `tick` utilities in tests.
100. How do you mock an API call using `HttpTestingController`?

---

### **Bonus: Architectural Scenario Questions (For Lead Roles)**
*   "We have a Micro-frontend architecture using Module Federation. How would you share a single instance of a State Management store across two different Angular Shell/Remote apps?"
*   "Your application is experiencing 'jank' during scrolling. Walk me through your debugging process from the browser to the code."
*   "If you had to migrate a v12 application to v18, what would be your step-by-step strategy to minimize downtime and regressions?"
*   "How would you enforce a consistent design system across 20 different Angular teams within the same organization?"

### **Category 1: Core Architecture & Standalone Components**

## 1

1. How does the Angular bootstrap process work in a Standalone Component-based application compared to an `NgModule`-based one?
2. Explain the benefits and drawbacks of moving a legacy enterprise application to a purely Standalone architecture.
3. How do you handle "Shared Modules" logic in a world of Standalone Components?
4. What is the role of `EnvironmentInjectors` in modern Angular?
5. How does Angular’s dependency injection tree change when using `providedIn: 'root'` vs. providing a service in a component’s `providers` array?
6. What are the practical use cases for `forwardRef()`?
7. Explain the difference between `ModuleInjector` and `ElementInjector`.
8. How does Angular resolve multi-providers, and how can you use `Optional` and `SkipSelf` decorators to control DI resolution?
9. Describe the internal mechanics of how Angular Compiler (Ivy) transforms HTML templates into JavaScript instructions.
10. What is the difference between JIT (Just-In-Time) and AOT (Ahead-Of-Time) compilation, and in what scenario would JIT still be used today?

### **Category 2: Signals & Modern Reactivity**
11. What is the fundamental difference between RxJS-based reactivity and the new Angular Signals?
12. Why are Signals considered "fine-grained" reactivity?
13. Explain the difference between `computed()` and `effect()` in Signals.
14. Why is it discouraged to write to a Signal inside an `effect()`?
15. How do you convert an RxJS Observable into a Signal and vice-versa? When should you do this?
16. How do Signal-based components improve Change Detection performance?
17. Explain the "Glitch-free" property of Signals.
18. How does `untracked()` work within a Signal context?
19. What are `input` signals and `model` signals (introduced in v17.2/v18), and how do they replace `@Input` and `@Output`?
20. How do you handle side effects in a Signal-based architecture without using `effect()`?

### **Category 3: Change Detection & Zone.js**
21. How does `Zone.js` monkey-patch browser APIs to trigger Change Detection?
22. What are the performance implications of `ChangeDetectionStrategy.OnPush`?
23. Explain the "Zoneless" Angular feature introduced in v18. Why would a team want to go Zoneless?
24. How does `ChangeDetectorRef.markForCheck()` differ from `ChangeDetectorRef.detectChanges()`?
25. Describe a scenario where `ApplicationRef.tick()` is necessary.
26. How do you run code outside of Angular’s Zone, and why would you do it?
27. What is the "ExpressionChangedAfterItHasBeenCheckedError," and what are the three most common ways to fix it (and their trade-offs)?
28. How does the `async` pipe interact with `OnPush` change detection?
29. How do Signals eventually allow Angular to bypass the need for a global top-down change detection tree walk?
30. What is the impact of heavy computations inside a template expression or a getter method?

### **Category 4: RxJS & Advanced Patterns**
31. Compare `switchMap`, `mergeMap`, `concatMap`, and `exhaustMap`. Provide real-world use cases for each.
32. What is the "Action Stream" pattern in RxJS?
33. How do you prevent memory leaks when using Observables? (Mention `takeUntilDestroyed`, `AsyncPipe`, and Manual Unsubscription).
34. Explain the difference between a `Subject`, `BehaviorSubject`, `ReplaySubject`, and `AsyncSubject`.
35. How would you implement a "Search-as-you-type" feature using RxJS operators?
36. What is "Marble Testing" and how do you use it to test complex asynchronous logic?
37. How do you handle global error handling in an RxJS stream without breaking the stream?
38. Explain the `shareReplay` operator and how it helps with caching API responses.
39. What are "Higher-Order Observables," and how do you flatten them?
40. How do you implement a retry mechanism with exponential backoff using RxJS?

### **Category 5: Performance Optimization**
41. What are "Deferrable Views" (`@defer`), and how do they differ from standard lazy loading?
42. How does the `trackBy` function (or the new `@for` track syntax) improve rendering performance?
43. Explain "Tree Shaking." How do you ensure your Angular library is tree-shakable?
44. What is "Hydration" in the context of SSR, and what is "Event Replay"?
45. How do you optimize the Initial Bundle Size of a large Angular application?
46. What are the performance benefits of using `v17+` control flow (`@if`, `@for`) over structural directives (`*ngIf`, `*ngFor`)?
47. How do you use the Angular DevTools profiler to identify bottlenecks?
48. What is "Preload Strategy" in Routing, and how can you create a custom one?
49. How would you handle a list of 10,000 items in the DOM without crashing the browser? (Virtual Scrolling).
50. Explain the impact of `Web Workers` in an Angular application for CPU-intensive tasks.

### **Category 6: State Management**
51. When should you choose NgRx/NGXS over a simple `Service-with-Signals` pattern?
52. Explain the "Redux Pattern" and how it applies to Angular.
53. What are NgRx Effects, and why are they preferred over handling side effects in components?
54. How does `StoreDevtools` help in debugging complex state transitions?
55. What is "Component Store," and when should it be used instead of a Global Store?
56. How do you handle State Hydration (persisting state to LocalStorage) in an NgRx application?
57. What are "Selectors" in NgRx, and how do they provide memoization?
58. How do you test an NgRx Reducer?
59. Explain the concept of "Immutability" and why it is critical for state management.
60. How can Signals be used to simplify local UI state compared to RxJS?

### **Category 7: Routing & Navigation**
61. How do `Resolvers` work, and why are they sometimes considered an anti-pattern?
62. Explain the difference between `CanActivate`, `CanActivateChild`, and `CanDeactivate` guards.
63. How do Functional Router Guards (introduced in v15) differ from Class-based guards?
64. How do you implement nested/child routes, and how does the `RouterOutlet` manage their lifecycle?
65. What is the `UrlSerializer`, and when would you need to override it?
66. How do you pass data between routes using the `State` object?
67. Describe how to implement a breadcrumb system using Router events.
68. How do you handle a "404 Not Found" route in a deeply nested routing configuration?
69. What is "Router Testing Harness" and how does it simplify unit testing routes?
70. How do you implement "Lazy Loading" for a component that is not tied to a route?

### **Category 8: Components & Directives Internals**
71. What is the difference between `ViewChild`, `ViewChildren`, `ContentChild`, and `ContentChildren`?
72. Explain the three types of `ViewEncapsulation` and their use cases.
73. How does "Content Projection" work with `ng-content`, and what are "Multi-slot" projections?
74. How can you dynamically create a component in Angular v13+?
75. What is the purpose of `TemplateRef` and `ViewContainerRef`?
76. Explain the lifecycle hooks: `ngOnChanges` vs `ngOnInit`. Why does `ngOnChanges` run first?
77. When would you use `AfterViewChecked` or `AfterContentChecked`, and what are the risks?
78. How do you create a custom Attribute Directive that listens to host events?
79. What is the `exportAs` property in a Directive, and how is it used?
80. How do you implement a `HostBinding` and `HostListener` without using the decorators? (using the `host` property in `@Component`).

### **Category 9: Forms (Reactive & Template-driven)**
81. Why are Reactive Forms preferred over Template-driven forms for complex enterprise apps?
82. How do you create a custom form control using `ControlValueAccessor`?
83. Explain how to implement asynchronous validators.
84. How do you handle dynamic form generation based on a JSON schema?
85. What is the difference between `patchValue` and `setValue`?
86. How do you listen to value changes in a specific field of a `FormGroup`?
87. How can you perform "Cross-field validation" (e.g., matching passwords)?
88. What are the benefits of Typed Forms (introduced in v14)?
89. How do you reset a form while maintaining the "Pristine" state of certain fields?
90. How do you handle file uploads within a Reactive Form?

### **Category 10: Security & Testing**
91. What is Cross-Site Scripting (XSS), and how does Angular’s `DomSanitizer` protect against it?
92. Explain the difference between `bypassSecurityTrustHtml` and other sanitizer methods.
93. How do you implement an `HttpInterceptor` for adding JWT tokens to requests?
94. How do you handle CSRF (Cross-Site Request Forgery) in Angular?
95. What is the difference between a `Spy` and a `Stub` in Jasmine/Karma testing?
96. How do you test a service that has an asynchronous dependency?
97. What is `TestBed`, and why is it sometimes slow in large suites? (Mention `teardown`).
98. How do you use `Harnesses` (Component Dev Kit) to write more resilient component tests?
99. Explain how to use the `fakeAsync` and `tick` utilities in tests.
100. How do you mock an API call using `HttpTestingController`?

## Introduction
This is the intro section.

## Usage Tips
Some helpful tips.

## FAQ
Frequently asked questions.