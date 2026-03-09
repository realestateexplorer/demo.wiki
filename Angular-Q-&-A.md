This is a comprehensive collection of 100 Angular multiple-choice questions and answers, covering everything from basic concepts to modern features like **Signals** and **Standalone Components**.

---

### **Category 1: Basics & Architecture**

1.  **What is Angular?**
    *   A) A library for DOM manipulation
    *   B) A TypeScript-based open-source framework for building web apps
    *   C) A server-side language
    *   D) A database management system
    *   **Answer: B**

2.  **Which language is primarily used for Angular development?**
    *   A) JavaScript
    *   B) Python
    *   C) TypeScript
    *   D) Java
    *   **Answer: C**

3.  **What command is used to install Angular CLI?**
    *   A) `npm install angular`
    *   B) `npm install -g @angular/cli`
    *   C) `git clone angular-cli`
    *   D) `npm start angular`
    *   **Answer: B**

4.  **Which command is used to create a new Angular project?**
    *   A) `ng start project`
    *   B) `ng build project`
    *   C) `ng new project-name`
    *   D) `npm init angular`
    *   **Answer: C**

5.  **What is the default port for the Angular development server?**
    *   A) 3000
    *   B) 8080
    *   C) 4200
    *   D) 5000
    *   **Answer: C**

6.  **Which file is the entry point for an Angular application configuration?**
    *   A) app.module.ts
    *   B) angular.json
    *   C) package.json
    *   D) index.html
    *   **Answer: B**

7.  **What are "Decorators" in Angular?**
    *   A) Functions that modify the CSS of a component
    *   B) Metadata used to define the class type (e.g., @Component, @Injectable)
    *   C) Tools for debugging code
    *   D) Patterns for database design
    *   **Answer: B**

8.  **What is a "Module" in Angular (traditional)?**
    *   A) A CSS file
    *   B) A container for a cohesive block of code (components, directives, pipes)
    *   C) A type of service
    *   D) A routing configuration
    *   **Answer: B**

9.  **Which decorator is used to define a Module?**
    *   A) `@Module`
    *   B) `@NgModule`
    *   C) `@AngularModule`
    *   D) `@NgPackage`
    *   **Answer: B**

10. **What is the purpose of the `main.ts` file?**
    *   A) To store global variables
    *   B) To bootstrap the root module or component to start the app
    *   C) To define the routes
    *   D) To manage the database connection
    *   **Answer: B**

---

### **Category 2: Components & Templates**

11. **Which command is used to generate a new component?**
    *   A) `ng create component`
    *   B) `ng g c component-name`
    *   C) `ng add component`
    *   D) `npm gen component`
    *   **Answer: B**

12. **Which decorator is used to define a Component?**
    *   A) `@Directive`
    *   B) `@Component`
    *   C) `@Pipe`
    *   D) `@Injectable`
    *   **Answer: B**

13. **What are the three essential parts of the `@Component` decorator?**
    *   A) selector, template, styles
    *   B) provider, route, module
    *   C) input, output, event
    *   D) import, export, declare
    *   **Answer: A**

14. **What is "Interpolation" syntax in Angular?**
    *   A) `[value]`
    *   B) `(event)`
    *   C) `{{ value }}`
    *   D) `[(ngModel)]`
    *   **Answer: C**

15. **Which lifecycle hook is called after the component's data-bound properties are first initialized?**
    *   A) `ngOnDestroy`
    *   B) `ngAfterViewInit`
    *   C) `ngOnInit`
    *   D) `ngOnChanges`
    *   **Answer: C**

16. **Which hook is called when a component is destroyed?**
    *   A) `ngOnExit`
    *   B) `ngOnDestroy`
    *   C) `ngDelete`
    *   D) `ngRemove`
    *   **Answer: B**

17. **What does the `selector` property in a component do?**
    *   A) It defines the URL for the component
    *   B) It defines the custom HTML tag used to render the component
    *   C) It selects the database table
    *   D) It selects the CSS file
    *   **Answer: B**

18. **How do you pass data from a Parent to a Child component?**
    *   A) Using `@Output()`
    *   B) Using `@Input()`
    *   C) Using `ViewChild`
    *   D) Using `LocalReference`
    *   **Answer: B**

19. **How do you pass data from a Child to a Parent component?**
    *   A) Using `@Input()`
    *   B) Using `@Output()` with `EventEmitter`
    *   C) Using `ngOnInit`
    *   D) Using `constructor`
    *   **Answer: B**

20. **What is "ViewEncapsulation"?**
    *   A) A way to hide the source code
    *   B) A way to scope component styles so they don't leak into other parts of the app
    *   C) A method to encrypt data
    *   D) A tool for managing routes
    *   **Answer: B**

---

### **Category 3: Data Binding & Directives**

21. **Which syntax is used for "Property Binding"?**
    *   A) `{{ property }}`
    *   B) `(property)`
    *   C) `[property]`
    *   D) `*property`
    *   **Answer: C**

22. **Which syntax is used for "Event Binding"?**
    *   A) `[click]`
    *   B) `{{ click }}`
    *   C) `(click)`
    *   D) `#click`
    *   **Answer: C**

23. **Which directive is used for "Two-way Data Binding"?**
    *   A) `*ngIf`
    *   B) `*ngFor`
    *   C) `[(ngModel)]`
    *   D) `[ngClass]`
    *   **Answer: C**

24. **Which module must be imported to use `ngModel`?**
    *   A) `CommonModule`
    *   B) `BrowserModule`
    *   C) `FormsModule`
    *   D) `HttpClientModule`
    *   **Answer: C**

25. **What are "Structural Directives"?**
    *   A) Directives that change the look of an element
    *   B) Directives that change the DOM layout by adding or removing elements (e.g., *ngIf)
    *   C) Directives that handle events
    *   D) Directives that only work in Modules
    *   **Answer: B**

26. **Which prefix is used for structural directives?**
    *   A) `#`
    *   B) `.`
    *   C) `*`
    *   D) `@`
    *   **Answer: C**

27. **What is the purpose of `*ngFor`?**
    *   A) To create a conditional block
    *   B) To iterate over a list and render an element for each item
    *   C) To style a component
    *   D) To handle form submission
    *   **Answer: B**

28. **What is the purpose of `*ngIf`?**
    *   A) To loop through data
    *   B) To conditionally include or exclude an element from the DOM
    *   C) To bind a property
    *   D) To inject a service
    *   **Answer: B**

29. **Which directive is used to apply CSS classes dynamically?**
    *   A) `ngStyle`
    *   B) `ngClass`
    *   C) `ngCSS`
    *   D) `ngAttribute`
    *   **Answer: B**

30. **What is the difference between `[ngStyle]` and `[ngClass]`?**
    *   A) There is no difference
    *   B) `ngStyle` sets inline styles; `ngClass` adds/removes CSS classes
    *   C) `ngStyle` is structural; `ngClass` is an attribute
    *   D) `ngClass` is deprecated
    *   **Answer: B**

---

### **Category 4: Services & Dependency Injection (DI)**

31. **What is an Angular Service?**
    *   A) A UI component
    *   B) A class used to share data or logic across multiple components
    *   C) A database table
    *   D) A CSS preprocessor
    *   **Answer: B**

32. **Which decorator is used for a Service?**
    *   A) `@Component`
    *   B) `@NgModule`
    *   C) `@Injectable`
    *   D) `@Directive`
    *   **Answer: C**

33. **What is "Dependency Injection"?**
    *   A) A design pattern where a class receives its dependencies from an external source rather than creating them itself
    *   B) A way to inject HTML into CSS
    *   C) A method for hacking apps
    *   D) A tool for database migrations
    *   **Answer: A**

34. **Where do you usually register a service so it's available app-wide?**
    *   A) In the component's HTML
    *   B) In the `providers` array of `@NgModule` or using `providedIn: 'root'`
    *   C) In the `assets` folder
    *   D) In `index.html`
    *   **Answer: B**

35. **What does `providedIn: 'root'` do?**
    *   A) It makes the service available only to the root component
    *   B) It creates a singleton service available throughout the entire application
    *   C) It prevents the service from being used in modules
    *   D) It connects the service to the database
    *   **Answer: B**

36. **How do you inject a service into a component?**
    *   A) By declaring it in the component constructor
    *   B) By using the `new` keyword inside a method
    *   C) By importing it in the HTML
    *   D) By adding it to the `styles` array
    *   **Answer: A**

37. **What is a "Singleton" service?**
    *   A) A service that is created every time it is used
    *   B) A single instance of a service shared across the whole app
    *   C) A service that only has one method
    *   D) A service used for single-page apps
    *   **Answer: B**

38. **Which keyword is used to inject a service without a constructor in modern Angular?**
    *   A) `get()`
    *   B) `inject()`
    *   C) `use()`
    *   D) `service()`
    *   **Answer: B**

39. **Can a service inject another service?**
    *   A) Yes
    *   B) No
    *   **Answer: A**

40. **What is the purpose of the `HttpClient` service?**
    *   A) To manage browser cookies
    *   B) To perform HTTP requests (GET, POST, etc.)
    *   C) To style the UI
    *   D) To handle routing
    *   **Answer: B**

---

### **Category 5: RxJS & Observables**

41. **What is an "Observable"?**
    *   A) A function that returns a single value
    *   B) A stream of data that can be observed over time
    *   C) A type of array
    *   D) A routing guard
    *   **Answer: B**

42. **Which library does Angular use for reactive programming?**
    *   A) jQuery
    *   B) RxJS
    *   C) Lodash
    *   D) Axios
    *   **Answer: B**

43. **How do you start receiving data from an Observable?**
    *   A) By calling `.start()`
    *   B) By calling `.subscribe()`
    *   C) By calling `.then()`
    *   D) By calling `.listen()`
    *   **Answer: B**

44. **What is the difference between an Observable and a Promise?**
    *   A) Promises handle multiple values; Observables handle one
    *   B) Observables are cancellable and can handle multiple values; Promises are not
    *   C) Promises are part of RxJS
    *   D) There is no difference
    *   **Answer: B**

45. **Which operator is used to transform data in an Observable stream?**
    *   A) `filter`
    *   B) `map`
    *   C) `tap`
    *   D) `switchMap`
    *   **Answer: B**

46. **What does the `async` pipe do?**
    *   A) It makes the code run faster
    *   B) It automatically subscribes to an Observable in the template and unsubscribes when the component is destroyed
    *   C) It converts a string to a date
    *   D) It handles form submission
    *   **Answer: B**

47. **Which operator is best for handling "Search" inputs to avoid multiple API calls?**
    *   A) `debounceTime`
    *   B) `tap`
    *   C) `map`
    *   D) `delay`
    *   **Answer: A**

48. **What does `switchMap` do?**
    *   A) Switches between two different databases
    *   B) Cancels the previous inner observable and switches to a new one
    *   C) Merges two arrays
    *   D) Updates the CSS
    *   **Answer: B**

49. **What is a "Subject" in RxJS?**
    *   A) A special type of Observable that allows values to be multicasted to many Observers
    *   B) A title for a component
    *   C) A form validation rule
    *   D) A type of module
    *   **Answer: A**

50. **What is the difference between `Subject` and `BehaviorSubject`?**
    *   A) `Subject` has an initial value; `BehaviorSubject` does not
    *   B) `BehaviorSubject` stores the current value and emits it to new subscribers; `Subject` does not
    *   C) `Subject` is for services; `BehaviorSubject` is for components
    *   D) They are identical
    *   **Answer: B**

---

### **Category 6: Pipes & Forms**

51. **What is a "Pipe" in Angular?**
    *   A) A way to connect two components
    *   B) A tool to transform data in a template (e.g., lowercase, date)
    *   C) A tool for database pipes
    *   D) A routing mechanism
    *   **Answer: B**

52. **How do you use a pipe in a template?**
    *   A) `{{ data | pipeName }}`
    *   B) `{{ data > pipeName }}`
    *   C) `{{ pipeName(data) }}`
    *   D) `[pipeName]="data"`
    *   **Answer: A**

53. **Which pipe is used to format a currency?**
    *   A) `number`
    *   B) `currency`
    *   C) `money`
    *   D) `decimal`
    *   **Answer: B**

54. **What is a "Pure Pipe"?**
    *   A) A pipe that doesn't use any libraries
    *   B) A pipe that is only executed when the input value changes
    *   C) A pipe that works with any data type
    *   D) A pipe that is defined in the root module
    *   **Answer: B**

55. **What are the two types of forms in Angular?**
    *   A) Simple and Complex
    *   B) Template-driven and Reactive
    *   C) Internal and External
    *   D) Input and Output
    *   **Answer: B**

56. **Which form type uses `FormGroup` and `FormControl` in the component class?**
    *   A) Template-driven
    *   B) Reactive
    *   C) Both
    *   D) Neither
    *   **Answer: B**

57. **Which directive is used to associate a `FormControl` with an input in a Reactive Form?**
    *   A) `ngModel`
    *   B) `formControlName`
    *   C) `controlName`
    *   D) `name`
    *   **Answer: B**

58. **What is the purpose of `Validators` in Angular forms?**
    *   A) To encrypt form data
    *   B) To provide built-in rules like `required`, `email`, or `minLength`
    *   C) To send the form to the server
    *   D) To style the input fields
    *   **Answer: B**

59. **In Reactive Forms, what is a `FormBuilder`?**
    *   A) A UI tool to drag and drop forms
    *   B) A service that provides syntactic sugar for creating `FormGroup` and `FormControl` instances
    *   C) A database tool
    *   D) A CSS framework
    *   **Answer: B**

60. **How do you check if a form is invalid?**
    *   A) `form.notValid`
    *   B) `form.invalid`
    *   C) `form.error`
    *   D) `form.failed`
    *   **Answer: B**

---

### **Category 7: Routing & Navigation**

61. **Which module is required for routing in Angular?**
    *   A) `CommonModule`
    *   B) `RouterModule`
    *   C) `NavigationModule`
    *   D) `HttpModule`
    *   **Answer: B**

62. **Where are the routed components displayed in the HTML?**
    *   A) `<div id="root">`
    *   B) `<router-outlet></router-outlet>`
    *   C) `<app-root></app-root>`
    *   D) `<navigation-view></navigation-view>`
    *   **Answer: B**

63. **Which directive is used for navigating to a route in the template?**
    *   A) `href`
    *   B) `src`
    *   C) `routerLink`
    *   D) `linkTo`
    *   **Answer: C**

64. **What is a "Route Guard"?**
    *   A) A tool to protect against CSS injection
    *   B) A script that controls whether a user can navigate to or away from a route (e.g., authentication)
    *   C) A firewall for the app
    *   D) A way to hide the URL
    *   **Answer: B**

65. **Which interface is used to prevent unauthorized access to a route?**
    *   A) `CanDeactivate`
    *   B) `CanActivate`
    *   C) `Resolve`
    *   D) `CanLoad`
    *   **Answer: B**

66. **How do you access URL parameters in a component?**
    *   A) Using `window.location`
    *   B) Using the `ActivatedRoute` service
    *   C) Using `routerLink`
    *   D) Using `params[]`
    *   **Answer: B**

67. **What is "Lazy Loading"?**
    *   A) Loading the whole app at once
    *   B) Loading feature modules only when the user navigates to their specific route
    *   C) Delaying the execution of JavaScript
    *   D) A method for slow internet connections
    *   **Answer: B**

68. **What is the purpose of `routerLinkActive`?**
    *   A) To disable a link
    *   B) To add a CSS class to a link when its route is currently active
    *   C) To track user clicks
    *   D) To redirect to the home page
    *   **Answer: B**

69. **What is a "Wildcard Route"?**
    *   A) A route that leads to a random page
    *   B) A route defined with `path: '**'` to handle 404/Not Found pages
    *   C) A route used for searching
    *   D) A route that bypasses security
    *   **Answer: B**

70. **What is the purpose of the `Resolve` guard?**
    *   A) To fix errors in the code
    *   B) To pre-fetch data before a route is activated
    *   C) To redirect users
    *   D) To close the application
    *   **Answer: B**

---

### **Category 8: Advanced Concepts (Signals & Standalone)**

71. **What are "Standalone Components" (Angular 14+)?**
    *   A) Components that don't need CSS
    *   B) Components that can be used without being declared in an `@NgModule`
    *   C) Components that only work on mobile
    *   D) Components that don't have a template
    *   **Answer: B**

72. **How do you mark a component as standalone?**
    *   A) `standalone: true` in the `@Component` decorator
    *   B) `module: false`
    *   C) `@StandaloneComponent`
    *   D) `export class Component {}`
    *   **Answer: A**

73. **What is an "Angular Signal" (Angular 16+)?**
    *   A) A way to send SMS notifications
    *   B) A wrapper around a value that notifies consumers when that value changes
    *   C) A type of RxJS Subject
    *   D) A replacement for HTTP requests
    *   **Answer: B**

74. **How do you create a signal?**
    *   A) `const s = new Signal(0)`
    *   B) `const s = signal(0)`
    *   C) `const s = createSignal(0)`
    *   D) `const s = @Signal(0)`
    *   **Answer: B**

75. **How do you read the value of a signal `myCount`?**
    *   A) `myCount`
    *   B) `myCount()`
    *   C) `myCount.value`
    *   D) `myCount.get()`
    *   **Answer: B**

76. **How do you update a signal's value?**
    *   A) `myCount = 5`
    *   B) `myCount.set(5)`
    *   C) `myCount.update(val => val + 1)`
    *   D) Both B and C
    *   **Answer: D**

77. **What is `computed()` in Signals?**
    *   A) A way to calculate math in HTML
    *   B) A signal that derives its value from other signals and caches it
    *   C) A method to run backend code
    *   D) A type of CSS property
    *   **Answer: B**

78. **What is the purpose of `effect()` in Signals?**
    *   A) To add visual effects to the UI
    *   B) To run code whenever the signals it depends on change
    *   C) To create a new component
    *   D) To handle routing
    *   **Answer: B**

79. **What is the new "Control Flow" syntax introduced in Angular 17?**
    *   A) `@if`, `@for`, `@switch`
    *   B) `*ngIf`, `*ngFor`
    *   C) `[if]`, `[for]`
    *   D) `#if`, `#for`
    *   **Answer: A**

80. **In the new `@for` loop, which property is mandatory for performance?**
    *   A) `index`
    *   B) `track`
    *   C) `id`
    *   D) `key`
    *   **Answer: B**

---

### **Category 9: Performance & Optimization**

81. **What is "AOT Compilation"?**
    *   A) Always On Top compilation
    *   B) Ahead-of-Time compilation (compiles code during build time)
    *   C) After-of-Time compilation
    *   D) Automatic Object Transformation
    *   **Answer: B**

82. **What is "JIT Compilation"?**
    *   A) Just-in-Time compilation (compiles code in the browser at runtime)
    *   B) JavaScript Internal Template
    *   C) Join-in-Task
    *   D) Junior Integration Tool
    *   **Answer: A**

83. **Which change detection strategy improves performance by only checking a component when its inputs change?**
    *   A) `Default`
    *   B) `OnPush`
    *   C) `Manual`
    *   D) `CheckOnce`
    *   **Answer: B**

84. **What is "Tree Shaking"?**
    *   A) A process of organizing the folder structure
    *   B) Removing unused code from the final bundle during the build process
    *   C) A way to debug animations
    *   D) A type of database query
    *   **Answer: B**

85. **What is the purpose of "Angular Universal"?**
    *   A) To make Angular run on watches
    *   B) To enable Server-Side Rendering (SSR)
    *   C) To provide global CSS variables
    *   D) To manage translations
    *   **Answer: B**

86. **What is "Hydration" in the context of SSR?**
    *   A) Making sure the developer drinks enough water
    *   B) The process of restoring the server-rendered HTML with event listeners and state on the client
    *   C) Cleaning up the database
    *   D) Minifying CSS
    *   **Answer: B**

87. **What does the `trackBy` function do in `*ngFor`?**
    *   A) Tracks the user's mouse
    *   B) Helps Angular identify which items in a list changed to avoid re-rendering the whole list
    *   C) It's a type of analytics tool
    *   D) It sorts the array
    *   **Answer: B**

88. **What is the "Bundle size"?**
    *   A) The number of files in the project
    *   B) The total size of the JavaScript files downloaded by the browser
    *   C) The size of the database
    *   D) The RAM used by the server
    *   **Answer: B**

89. **What is "Zone.js"?**
    *   A) A library for creating different time zones
    *   B) A library that Angular uses to detect changes and trigger re-rendering
    *   C) A CSS layout tool
    *   D) A testing framework
    *   **Answer: B**

90. **Can Angular run without Zone.js?**
    *   A) No
    *   B) Yes, using "Zoneless" mode (popular with Signals)
    *   **Answer: B**

---

### **Category 10: Testing & Miscellaneous**

91. **Which tool is the default test runner for Angular?**
    *   A) Jest
    *   B) Karma
    *   C) Mocha
    *   D) Selenium
    *   **Answer: B**

92. **Which framework is used for writing Unit Tests in Angular?**
    *   A) Jasmine
    *   B) Protractor
    *   C) Cypress
    *   D) JUnit
    *   **Answer: A**

93. **What is the command to run tests?**
    *   A) `ng run tests`
    *   B) `ng test`
    *   C) `npm test`
    *   D) `ng g test`
    *   **Answer: B**

94. **What is "Protractor"?**
    *   A) A math tool
    *   B) An end-to-end testing framework (now deprecated in favor of Cypress/Playwright)
    *   C) A type of directive
    *   D) A service for geometry
    *   **Answer: B**

95. **What is `TestBed`?**
    *   A) A physical bed for developers
    *   B) The primary API for configuring and initializing unit tests in Angular
    *   C) A tool for database testing
    *   D) A component for UI testing
    *   **Answer: B**

96. **What is the purpose of `ng lint`?**
    *   A) To check for performance issues
    *   B) To check the code for consistent style and potential errors
    *   C) To compile the app
    *   D) To delete temporary files
    *   **Answer: B**

97. **What is the "Angular Material" library?**
    *   A) A list of tutorials
    *   B) A UI component library based on Material Design
    *   C) A library for handling file uploads
    *   D) A database connector
    *   **Answer: B**

98. **What is the purpose of the `environment.ts` file?**
    *   A) To store environment-specific configurations (like API URLs)
    *   B) To store CSS variables
    *   C) To manage Node.js versions
    *   D) To define HTML templates
    *   **Answer: A**

99. **What does `ng build` do?**
    *   A) Starts the development server
    *   B) Compiles the app into an output directory (`dist/`) for deployment
    *   C) Installs NuGet packages
    *   D) Generates a new component
    *   **Answer: B**

100. **What is a "Single Page Application" (SPA)?**
    *   A) An app with only one HTML file where content is dynamically updated without reloading the page
    *   B) An app that only works on one page of a book
    *   C) An app for single users only
    *   D) An app that doesn't use a database
    *   **Answer: A**