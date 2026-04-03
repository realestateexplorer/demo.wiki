This comprehensive list covers **Modern Angular (versions 17 and 18)**, focusing on the paradigm shift toward **Signals**, **Standalone Components**, and **Zoneless applications**.

---

### Phase 1: Core Fundamentals & Modern Architecture

#### 1. What is Angular, and what makes "Modern Angular" different?
Modern Angular refers to the framework after the "Angular Renaissance" (v16+). While traditional Angular relied heavily on `NgModules` and `Zone.js`, Modern Angular prioritizes **Standalone Components**, **Signals** for fine-grained reactivity, **Control Flow Syntax** (`@if`, `@for`), and improved SSR with **Hydration**. It is more performant, has less boilerplate, and is easier for beginners to learn.

#### 2. Explain Standalone Components. Why are they the new default?
Standalone components eliminate the need for `NgModules`. By setting `standalone: true` in the `@Component` decorator, the component manages its own dependencies via the `imports` array. 
*   **Benefit:** They make components truly reusable, reduce boilerplate, and allow for better tree-shaking and lazy loading.

#### 3. How do you bootstrap a Modern Angular application?
Instead of `platformBrowserDynamic().bootstrapModule(AppModule)`, modern apps use `bootstrapApplication`.
```typescript
// main.ts
bootstrapApplication(AppComponent, {
  providers: [provideRouter(routes), provideHttpClient()]
});
```

#### 4. What is the New Control Flow Syntax?
Angular 17 introduced a built-in block syntax for templates that replaces structural directives like `*ngIf` and `*ngFor`.
*   **Example:** `@if (isLoggedIn) { ... } @else { ... }`
*   **Why?** It is more readable, doesn't require imports, and offers better type checking and performance.

#### 5. Explain the `@for` loop and the requirement for `track`.
The new `@for` syntax requires a `track` expression. This replaces `trackBy`.
*   **Example:** `@for (item of items; track item.id) { ... }`
*   **Why?** It allows Angular to uniquely identify DOM elements, significantly improving rendering performance when lists change by reusing existing nodes.

#### 6. What are Signals in Angular?
Signals are a reactive primitive that tracks state and its dependencies. A Signal consists of a value plus a notification mechanism. When the value changes, Angular knows exactly which parts of the UI need to update, rather than checking the entire component tree.

#### 7. How do you create and update a Writable Signal?
```typescript
count = signal(0);
// Update
this.count.set(5); 
// Update based on previous value
this.count.update(val => val + 1);
```

#### 8. What is a `computed()` signal?
A computed signal is a read-only signal that derives its value from other signals. It is **memoized**, meaning it only re-evaluates when its dependency signals change.
```typescript
doubleCount = computed(() => this.count() * 2);
```

#### 9. What is `effect()` and when should you use it?
An `effect()` runs whenever the signals it reads change. 
*   **Use Case:** Logging, syncing with LocalStorage, or manual DOM manipulation. 
*   **Note:** You should generally avoid setting other signals inside an effect to prevent infinite loops.

#### 10. Signals vs. RxJS: When to use which?
*   **Signals:** Best for synchronous state management, UI state, and derived data. They are easier to read and integrate directly with the template.
*   **RxJS:** Best for asynchronous operations (HTTP calls, WebSockets), complex event streams, and time-based operations (debounce, switchMap).
*   **Modern Approach:** Use Signals for state and RxJS for data fetching/events.

---

### Phase 2: Components & Communication

#### 11. What are Signal Inputs?
Introduced in v17.1, `input()` replaces `@Input()`.
*   **Benefit:** They are read-only signals, allowing you to use `computed()` or `effect()` based on input changes without needing `ngOnChanges`.
*   **Syntax:** `name = input<string>('Guest');`

#### 12. What are Model Inputs?
The `model()` function creates a signal that supports **two-way data binding**.
*   **Syntax:** `checked = model(false);`
*   **Usage:** The parent can bind to it using `[(checked)]="val"`.

#### 13. How does `@Output()` change in modern Angular?
While `@Output()` still works, the new `output()` function is preferred for consistency with the signal-based API.
```typescript
onChanged = output<string>();
this.onChanged.emit('data');
```

#### 14. What is the `inject()` function?
The `inject()` function is a modern alternative to constructor-based Dependency Injection.
*   **Benefit:** It works in functions, improves type inference, and makes inheritance easier because you don't have to pass services to `super()`.
```typescript
private userService = inject(UserService);
```

#### 15. Explain ViewChild/ContentChild in the modern context.
While the decorators still work, modern Angular provides `viewChild` and `contentChild` signal-based queries.
```typescript
myEl = viewChild<ElementRef>('el'); // returns a signal
```

#### 16. What are Required Inputs?
Angular allows you to mark an input as mandatory, preventing the component from being used without it.
*   **Old:** `@Input({ required: true })`
*   **New:** `name = input.required<string>();`

#### 17. Explain the Component Lifecycle in order.
1.  `constructor` / `inject` initializations.
2.  `ngOnInit`: Component initialized.
3.  `ngDoCheck`: Custom change detection.
4.  `ngAfterContentInit`: Projecting content into `<ng-content>`.
5.  `ngAfterViewInit`: Component's view and child views initialized.
6.  `ngOnDestroy`: Cleanup.
*   *Note: With Signals, `ngOnChanges` is rarely needed.*

#### 18. What is `<ng-content>` and how does it work?
It is a placeholder for external content passed into the component (Content Projection). You can use `select="[attr]"` for multi-slot projection.

#### 19. What is `<ng-container>`?
A grouping element that doesn't render in the DOM. It’s useful for applying directives like `@if` or `@for` without adding extra `<div>` wrappers.

#### 20. What is `<ng-template>`?
A template fragment that is not rendered by default. It is used with structural directives or `ViewContainerRef` to render content programmatically.

---

### Phase 3: Performance & Optimization

#### 21. What are Deferrable Views (`@defer`)?
This is a game-changer in Angular 17. It allows you to lazy-load components directly in the template based on conditions (e.g., when they enter the viewport).
```html
@defer (on viewport) {
  <heavy-chart />
} @placeholder {
  <div>Loading chart...</div>
}
```

#### 22. Explain Change Detection: Default vs. OnPush.
*   **Default:** Angular checks the entire component tree whenever any event occurs (via Zone.js).
*   **OnPush:** Angular only checks the component if an `@Input` reference changes, an event fires within the component, or an Observable emits (with async pipe).
*   **Modern Context:** Signals enable **Zoneless** change detection, where only the affected component is updated.

#### 23. What is Hydration?
Hydration is the process where Angular on the client "revives" the static HTML rendered by the server (SSR).
*   **Non-destructive hydration:** In modern Angular, the framework reuses the existing DOM nodes instead of destroying and re-creating them, preventing the "flicker."

#### 24. What is Zone.js and why is Angular moving away from it?
Zone.js intercepts all asynchronous tasks to notify Angular when to run change detection. However, it is heavy and sometimes triggers unnecessary checks. With **Signals**, Angular can track changes precisely, making Zone.js optional (**Zoneless Angular**).

#### 25. How do you implement "Zoneless" in Angular 18?
By providing `provideExperimentalZonelessChangeDetection()` in the application config and removing `zone.js` from polyfills.

#### 26. What is the difference between `switchMap`, `mergeMap`, `concatMap`, and `exhaustMap`?
*   **switchMap:** Cancels the previous request and starts a new one (Best for search).
*   **mergeMap:** Runs all requests concurrently.
*   **concatMap:** Runs requests in sequence (queued).
*   **exhaustMap:** Ignores new requests until the current one finishes (Best for login buttons).

#### 27. How does the `async` pipe work and why is it beneficial?
It automatically subscribes to an Observable or Promise and returns the latest value. Crucially, it handles **unsubscription** automatically, preventing memory leaks.

#### 28. What are Pure Pipes?
A pipe is pure if its `transform` method is only called when its input arguments change. This is the default and is highly performant because results are cached.

#### 29. Explain "Tree Shaking."
It is a build process (done by Webpack or Esbuild) that removes unused code. Standalone components and `provideIn: 'root'` services are highly "tree-shakeable."

#### 30. How do you optimize image loading in Angular?
Use the `NgOptimizedImage` directive (`[ngSrc]`). It enforces best practices like lazy loading, priority setting, and automatic `srcset` generation.

---

### Phase 4: Services & Dependency Injection

#### 31. What is the difference between `providedIn: 'root'` and providing in a component?
*   **'root'**: Service is a singleton for the whole app and is tree-shakeable.
*   **Component level**: A new instance of the service is created for every instance of that component (and its children).

#### 32. What are Injection Tokens?
They are objects used as keys for DI when you need to inject something that isn't a class (like a configuration object or a string).
```typescript
export const API_URL = new InjectionToken<string>('url');
```

#### 33. How do you handle HTTP errors globally?
By implementing an **HttpInterceptor**. In modern Angular, we use **Functional Interceptors**.
```typescript
export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  return next(req).pipe(catchError(err => ...));
};
```

#### 34. What is the difference between `BehaviorSubject` and `Subject`?
*   **Subject:** No initial value; only emits values sent after subscription.
*   **BehaviorSubject:** Requires an initial value; emits the "current" value to new subscribers immediately.

#### 35. How do you convert an Observable to a Signal?
Use `toSignal(observable$)`. This is part of `@angular/core/rxjs-interop`.

---

### Phase 5: Routing & Forms

#### 36. How do you implement Lazy Loading in modern Angular?
In the route configuration, use `loadComponent`.
```typescript
{ path: 'admin', loadComponent: () => import('./admin.component').then(m => m.AdminComponent) }
```

#### 37. What are Functional Route Guards?
Instead of classes implementing `CanActivate`, we now use functions.
```typescript
export const authGuard: CanActivateFn = (route, state) => {
  return inject(AuthService).isLoggedIn();
};
```

#### 38. How do you access Route Parameters using Signals?
By enabling `withComponentInputBinding()` in `provideRouter`, route params can be bound directly to component `input()`s.
```typescript
// route: /user/:id
id = input<string>(); // The value of :id is automatically mapped here
```

#### 39. Reactive Forms vs. Template-driven Forms.
*   **Reactive:** Explicit, synchronous, more scalable, better for complex validation, and resides in the TypeScript class.
*   **Template-driven:** Implicit, asynchronous, easier for very simple forms, uses `ngModel`.

#### 40. How do you create a dynamic form?
Using `FormArray`. It allows you to programmatically add or remove `FormControls` or `FormGroups` based on user action.

#### 41. What is the purpose of `Validators.compose()`?
It allows you to apply multiple validation rules (e.g., `required` and `minLength`) to a single `FormControl`.

#### 42. How do you handle cross-field validation?
Apply a validator to the `FormGroup` level rather than an individual `FormControl`, then compare the values of the children inside the validator function.

---

### Phase 6: Advanced Topics & Testing

#### 43. What is the difference between `constructor` and `ngOnInit`?
The constructor is a standard JavaScript feature for class instantiation. `ngOnInit` is an Angular lifecycle hook that signals Angular has finished initializing the component's inputs and data bindings.

#### 44. What are Resolver Guards?
Resolvers fetch data before a route is activated, ensuring the component has everything it needs to render immediately upon loading.

#### 45. Explain Content Projection with `ngProjectAs`.
`ngProjectAs` allows you to project a component into a specific slot even if that component is wrapped in another element (like a container).

#### 46. What is the Angular CLI? List 3 important commands.
A command-line interface for scaffolding and managing Angular apps.
*   `ng serve`: Runs a local dev server.
*   `ng build`: Compiles the app for production.
*   `ng generate`: Creates components, services, etc.

#### 47. How do you test a component with a service dependency?
Use `TestBed.configureTestingModule` and provide a mock or spy for the service using `{ provide: RealService, useValue: mockService }`.

#### 48. What is `ComponentFixture` in testing?
It is a test wrapper around a component that allows you to trigger change detection, access the component instance, and query the DOM.

#### 49. What is the "Shadow DOM" and does Angular use it?
Shadow DOM is a browser technology that encapsulates CSS and HTML. Angular mimics this by default using **Emulated View Encapsulation**. You can switch to native Shadow DOM by setting `encapsulation: ViewEncapsulation.ShadowDom`.

#### 50. What is `Strict Mode` in Angular?
Strict mode enables advanced type checking in TypeScript and templates, catches potential null/undefined errors, and enforces a more maintainable coding style. It is recommended for all modern projects.