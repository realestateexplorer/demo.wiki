This is a comprehensive collection of 100 React multiple-choice questions and answers, ranging from basic to advanced topics, updated for **React 18+**.

---

### **Category 1: React Fundamentals & JSX**

1.  **What is React?**
    *   A) A JavaScript framework
    *   B) A JavaScript library for building user interfaces
    *   C) A server-side language
    *   D) A database management system
    *   **Answer: B**

2.  **Who developed React?**
    *   A) Google
    *   B) Microsoft
    *   C) Meta (Facebook)
    *   D) Twitter
    *   **Answer: C**

3.  **What is the Virtual DOM?**
    *   A) A direct copy of the real DOM
    *   B) A lightweight in-memory representation of the real DOM
    *   C) A tool to manage database schemas
    *   D) A browser plugin
    *   **Answer: B**

4.  **What is JSX?**
    *   A) A CSS framework
    *   B) A syntax extension for JavaScript that looks like HTML
    *   C) A tool for managing state
    *   D) A new version of JSON
    *   **Answer: B**

5.  **Which command is used to create a new React app with Vite?**
    *   A) `npm create vite@latest`
    *   B) `npx create-react-app`
    *   C) `npm start react`
    *   D) `git clone react`
    *   **Answer: A**

6.  **How many elements can a React component return?**
    *   A) Only one root element
    *   B) As many as you want without a wrapper
    *   C) Exactly two
    *   D) None
    *   **Answer: A**

7.  **What can be used to wrap multiple elements without adding extra nodes to the DOM?**
    *   A) `<div>`
    *   B) `<Fragment>` or `<>`
    *   C) `<Wrapper>`
    *   D) `<span>`
    *   **Answer: B**

8.  **What is the "Babel" tool used for in React?**
    *   A) To compile JSX into regular JavaScript
    *   B) To minify CSS
    *   C) To manage state
    *   D) To test components
    *   **Answer: A**

9.  **How do you write an inline style in React?**
    *   A) `style="color: red"`
    *   B) `style={{ color: 'red' }}`
    *   C) `style={color: 'red'}`
    *   D) `class="red-text"`
    *   **Answer: B**

10. **In JSX, every tag must be ________.**
    *   A) In uppercase
    *   B) Closed
    *   C) Nested in a `p` tag
    *   D) Defined in a separate file
    *   **Answer: B**

---

### **Category 2: Components & Props**

11. **What are the two types of components in React?**
    *   A) Functional and Class-based
    *   B) Internal and External
    *   C) State and Prop components
    *   D) Styled and Unstyled
    *   **Answer: A**

12. **What are "Props" in React?**
    *   A) Internal state of a component
    *   B) Short for "Properties", used to pass data between components
    *   C) CSS helper functions
    *   D) Hooks used for side effects
    *   **Answer: B**

13. **Are props "read-only" (immutable)?**
    *   A) No
    *   B) Yes
    *   **Answer: B**

14. **How do you access props in a functional component?**
    *   A) `this.props`
    *   B) Through the first argument of the function
    *   C) `React.getProps()`
    *   D) `props.getValue()`
    *   **Answer: B**

15. **What is "Prop Drilling"?**
    *   A) Using props to change the DOM
    *   B) Passing props through many levels of nested components
    *   C) A way to optimize rendering
    *   D) A tool for debugging props
    *   **Answer: B**

16. **What is `children` prop?**
    *   A) A list of all child components in the state
    *   B) A special prop used to pass elements into the body of a component
    *   C) The count of child nodes
    *   D) A reserved word for loops
    *   **Answer: B**

17. **Which keyword is used to create a class component?**
    *   A) `function`
    *   B) `class`
    *   C) `const`
    *   D) `struct`
    *   **Answer: B**

18. **In class components, where do you initialize state?**
    *   A) In the `render` method
    *   B) In the `constructor`
    *   C) In the `componentDidMount`
    *   D) In the `props`
    *   **Answer: B**

19. **What is the purpose of `super(props)` in a class constructor?**
    *   A) To call the parent class's constructor
    *   B) To bind methods
    *   C) To set the initial state
    *   D) To render the component
    *   **Answer: A**

20. **Can a component have both state and props?**
    *   A) Yes
    *   B) No
    *   **Answer: A**

---

### **Category 3: State Management & Hooks**

21. **What is "State" in React?**
    *   A) Global configuration for the app
    *   B) An object that holds information that may change over the lifetime of the component
    *   C) A permanent storage in the browser
    *   D) A set of CSS rules
    *   **Answer: B**

22. **Which hook is used to manage state in a functional component?**
    *   A) `useEffect`
    *   B) `useContext`
    *   C) `useState`
    *   D) `useReducer`
    *   **Answer: C**

23. **What does `useState` return?**
    *   A) The current state value only
    *   B) A function to update state only
    *   C) An array containing the current state and a function to update it
    *   D) An object with `state` and `dispatch`
    *   **Answer: C**

24. **How do you update state based on a previous state value?**
    *   A) `setState(state + 1)`
    *   B) `setState(prev => prev + 1)`
    *   C) `state = state + 1`
    *   D) `this.state = nextState`
    *   **Answer: B**

25. **When does a React component re-render?**
    *   A) Every time the page is scrolled
    *   B) When its props or state change
    *   C) Every 5 seconds
    *   D) Only on manual refresh
    *   **Answer: B**

26. **What is the `useEffect` hook used for?**
    *   A) For styling components
    *   B) For handling side effects like API calls and subscriptions
    *   C) For defining constants
    *   D) For routing
    *   **Answer: B**

27. **What happens if you provide an empty array `[]` as the second argument to `useEffect`?**
    *   A) The effect runs on every render
    *   B) The effect runs only once after the initial render
    *   C) The effect never runs
    *   D) The effect runs only when the component unmounts
    *   **Answer: B**

28. **How do you clean up an effect in `useEffect`?**
    *   A) By calling `useEffect.stop()`
    *   B) By returning a function from the effect
    *   C) By using `clearInterval()` inside the body
    *   D) Effects are cleaned up automatically by the browser
    *   **Answer: B**

29. **Which hook is used to share data across the entire component tree?**
    *   A) `useSharedState`
    *   B) `useContext`
    *   C) `useGlobal`
    *   D) `useRedux`
    *   **Answer: B**

30. **What are the "Rules of Hooks"?**
    *   A) Only call hooks at the top level
    *   B) Only call hooks from React functions
    *   C) Both A and B
    *   D) Hooks must be called inside loops
    *   **Answer: C**

---

### **Category 4: Lifecycle Methods (Class vs Hooks)**

31. **Which lifecycle method is called after a component is rendered for the first time?**
    *   A) `componentWillMount`
    *   B) `componentDidUpdate`
    *   C) `componentDidMount`
    *   D) `render`
    *   **Answer: C**

32. **In functional components, `componentDidMount` is equivalent to:**
    *   A) `useEffect(() => {}, [])`
    *   B) `useEffect(() => {})`
    *   C) `useMemo()`
    *   D) `useState()`
    *   **Answer: A**

33. **Which method is called just before a component is removed from the DOM?**
    *   A) `componentWillUnmount`
    *   B) `componentDidUnmount`
    *   C) `componentWillRemove`
    *   D) `cleanup()`
    *   **Answer: A**

34. **`componentWillUnmount` in functional components is handled by:**
    *   A) The dependency array in `useEffect`
    *   B) The return function in `useEffect`
    *   C) The `useUnmount` hook
    *   D) It cannot be handled
    *   **Answer: B**

35. **Which method is used to prevent unnecessary re-renders in class components?**
    *   A) `shouldComponentUpdate`
    *   B) `componentWillUpdate`
    *   C) `checkUpdate`
    *   D) `renderStop`
    *   **Answer: A**

---

### **Category 5: Lists, Keys & Event Handling**

36. **Why are "Keys" important in React lists?**
    *   A) To uniquely identify elements for CSS
    *   B) To help React identify which items have changed, been added, or removed
    *   C) To encrypt the list data
    *   D) To sort the list automatically
    *   **Answer: B**

37. **What is the best value to use for a key?**
    *   A) `Math.random()`
    *   B) Index of the array
    *   C) A unique ID from the data (e.g., `item.id`)
    *   D) The item's string value
    *   **Answer: C**

38. **How do you handle a click event in React?**
    *   A) `onclick={handleClick}`
    *   B) `onClick={handleClick}`
    *   C) `on-click={handleClick}`
    *   D) `click={handleClick()}`
    *   **Answer: B**

39. **What is a "Synthetic Event" in React?**
    *   A) A fake event for testing
    *   B) React’s cross-browser wrapper around the native event
    *   C) An event that doesn't trigger a re-render
    *   D) An event used only in class components
    *   **Answer: B**

40. **How do you prevent the default behavior of a form submission?**
    *   A) `return false`
    *   B) `e.preventDefault()`
    *   C) `e.stopPropagation()`
    *   D) `stop()`
    *   **Answer: B**

---

### **Category 6: Advanced Hooks (useRef, useMemo, etc.)**

41. **What is the purpose of `useRef`?**
    *   A) To create a new state variable
    *   B) To persist values between renders without triggering a re-render
    *   C) To directly manipulate the DOM
    *   D) Both B and C
    *   **Answer: D**

42. **How do you access the DOM element using a ref?**
    *   A) `myRef.value`
    *   B) `myRef.current`
    *   C) `myRef.getElement()`
    *   D) `this.ref`
    *   **Answer: B**

43. **What is `useMemo` used for?**
    *   A) To memoize (cache) the result of a generic calculation
    *   B) To memoize a whole component
    *   C) To create a state
    *   D) To handle routing
    *   **Answer: A**

44. **What is the difference between `useMemo` and `useCallback`?**
    *   A) `useMemo` caches a value, `useCallback` caches a function
    *   B) `useMemo` is for class components
    *   C) They are exactly the same
    *   D) `useCallback` caches a value, `useMemo` caches a function
    *   **Answer: A**

45. **Which hook should be used for complex state logic (similar to Redux)?**
    *   A) `useState`
    *   B) `useReducer`
    *   C) `useComplexState`
    *   D) `useLogic`
    *   **Answer: B**

---

### **Category 7: Forms & Controlled Components**

46. **What is a "Controlled Component"?**
    *   A) A component that controls the whole app
    *   B) An input element whose value is driven by React state
    *   C) A component with a `ref`
    *   D) A component that doesn't re-render
    *   **Answer: B**

47. **What is an "Uncontrolled Component"?**
    *   A) A component that has crashed
    *   B) An input element that maintains its own internal state using the DOM/Refs
    *   C) A functional component
    *   D) A component without props
    *   **Answer: B**

48. **Which attribute is used to link a label to an input in JSX?**
    *   A) `for`
    *   B) `htmlFor`
    *   C) `id`
    *   D) `labelFor`
    *   **Answer: B**

49. **In a controlled input, which prop is mandatory?**
    *   A) `defaultValue`
    *   B) `value` and `onChange`
    *   C) `ref`
    *   D) `name`
    *   **Answer: B**

50. **How do you handle multiple input fields with one `onChange` handler?**
    *   A) Use multiple `if` statements
    *   B) Use `e.target.name` to identify the field
    *   C) It is not possible
    *   D) Use a `switch` statement on `e.target.type`
    *   **Answer: B**

---

### **Category 8: Performance & Optimization**

51. **What is `React.memo`?**
    *   A) A hook for state
    *   B) A Higher-Order Component that prevents re-renders if props haven't changed
    *   C) A way to store data in LocalStorage
    *   D) A debugging tool
    *   **Answer: B**

52. **What is "Code Splitting"?**
    *   A) Splitting code into multiple functions
    *   B) Loading only the code needed for the current page (Lazy Loading)
    *   C) Dividing a team of developers
    *   D) Deleting unused code
    *   **Answer: B**

53. **Which React feature is used for Code Splitting?**
    *   A) `React.lazy` and `Suspense`
    *   B) `React.split`
    *   C) `useEffect`
    *   D) `useMemo`
    *   **Answer: A**

54. **What is the purpose of `Suspense`?**
    *   A) To pause the application
    *   B) To display a fallback UI (like a spinner) while waiting for code to load
    *   C) To handle errors
    *   D) To slow down the UI
    *   **Answer: B**

55. **What is "Profiling" in React?**
    *   A) Measuring the performance of components
    *   B) Creating a user profile
    *   C) Writing CSS
    *   D) Compiling the app
    *   **Answer: A**

---

### **Category 9: React Router**

56. **What is the primary library used for routing in React?**
    *   A) React Router
    *   B) React Navigation
    *   C) Redux Router
    *   D) Linker
    *   **Answer: A**

57. **Which component is used to define a single route?**
    *   A) `<Path>`
    *   B) `<Route>`
    *   C) `<Link>`
    *   D) `<Switch>`
    *   **Answer: B**

58. **How do you navigate to a different page without refreshing?**
    *   A) `<a href="/home">`
    *   B) `<Link to="/home">`
    *   C) `window.location = "/home"`
    *   D) `<Redirect path="/home">`
    *   **Answer: B**

59. **Which hook is used to access URL parameters?**
    *   A) `useParams`
    *   B) `useQuery`
    *   C) `useRoute`
    *   D) `useLocation`
    *   **Answer: A**

60. **What is the purpose of `<Routes>` in React Router v6?**
    *   A) To group all `<Route>` elements
    *   B) To define the base URL
    *   C) To style the navbar
    *   D) To handle 404 errors only
    *   **Answer: A**

---

### **Category 10: State Management (Context & Redux)**

61. **Context API is used to solve ________.**
    *   A) Component styling
    *   B) Prop drilling
    *   C) API fetching
    *   D) Code minification
    *   **Answer: B**

62. **What is a "Provider" in Context API?**
    *   A) A component that consumes the data
    *   B) A component that makes the data available to all its children
    *   C) An external API
    *   D) A Redux store
    *   **Answer: B**

63. **In Redux, what is an "Action"?**
    *   A) A function that changes state
    *   B) A plain JavaScript object that describes what happened
    *   C) A UI button
    *   D) A type of middleware
    *   **Answer: B**

64. **In Redux, what is a "Reducer"?**
    *   A) A function that reduces the size of the app
    *   B) A pure function that takes the current state and an action, and returns a new state
    *   C) A tool for deleting data
    *   D) A listener for events
    *   **Answer: B**

65. **What is the "Store" in Redux?**
    *   A) A place to buy React components
    *   B) A single source of truth that holds the entire state of the application
    *   C) A local database
    *   D) A list of props
    *   **Answer: B**

---

### **Category 11: Testing & Debugging**

66. **Which library is commonly used for testing React components?**
    *   A) Jest
    *   B) React Testing Library
    *   C) Cypress
    *   D) All of the above
    *   **Answer: D**

67. **What is the purpose of the React Developer Tools browser extension?**
    *   A) To edit CSS
    *   B) To inspect the React component hierarchy, state, and props
    *   C) To download React updates
    *   D) To view the source code of the browser
    *   **Answer: B**

68. **What is "Shallow Rendering"?**
    *   A) Rendering only the component and not its children
    *   B) Rendering only the CSS
    *   C) Rendering at low resolution
    *   D) Fast rendering
    *   **Answer: A**

69. **Which function is used to check if a text exists in a test?**
    *   A) `getByText`
    *   B) `findText`
    *   C) `searchText`
    *   D) `textExists`
    *   **Answer: A**

70. **What is "TDD"?**
    *   A) Technical Design Document
    *   B) Test Driven Development
    *   C) Total Data Design
    *   D) Temporary Dev Deployment
    *   **Answer: B**

---

### **Category 12: React 18 & New Features**

71. **What is "Concurrent Mode" in React 18?**
    *   A) A way to run React on multiple threads
    *   B) A set of features that help React apps stay responsive by preparing multiple versions of the UI at the same time
    *   C) A new way to write CSS
    *   D) A method for running two React apps at once
    *   **Answer: B**

72. **Which new hook was introduced in React 18 for transitions?**
    *   A) `useTransition`
    *   B) `useChange`
    *   C) `useDeferredValue`
    *   D) Both A and C
    *   **Answer: D**

73. **In React 18, `ReactDOM.render` was replaced by:**
    *   A) `createRoot`
    *   B) `mountRoot`
    *   C) `startApp`
    *   D) `initReact`
    *   **Answer: A**

74. **What is "Automatic Batching" in React 18?**
    *   A) Batching multiple state updates into a single re-render
    *   B) Batching multiple API calls
    *   C) Installing multiple packages at once
    *   D) Compiling files together
    *   **Answer: A**

75. **What are "Server Components"?**
    *   A) Components that only run on the client
    *   B) Components that run on the server to reduce the amount of JS sent to the client
    *   C) Components for database management
    *   D) Components used for styling
    *   **Answer: B**

---

### **Category 13: Styling & CSS**

76. **How do you add a CSS class to a React element?**
    *   A) `class="my-class"`
    *   B) `className="my-class"`
    *   C) `classID="my-class"`
    *   D) `styleClass="my-class"`
    *   **Answer: B**

77. **What is "CSS Modules"?**
    *   A) A way to write global CSS
    *   B) A CSS file where all class names are scoped locally to the component
    *   C) A CSS framework like Bootstrap
    *   D) A tool to convert JS to CSS
    *   **Answer: B**

78. **What is "Styled Components"?**
    *   A) A React library for CSS-in-JS
    *   B) A built-in React feature for styling
    *   C) A CSS pre-processor like Sass
    *   D) A component for image styling
    *   **Answer: A**

79. **How do you conditionally apply a class?**
    *   A) `className={isActive ? 'active' : ''}`
    *   B) `class={isActive && 'active'}`
    *   C) `className="active" if isActive`
    *   D) `className.toggle('active')`
    *   **Answer: A**

80. **Can you use SASS/SCSS in React?**
    *   A) Yes
    *   B) No
    *   **Answer: A**

---

### **Category 14: Ecosystem & Tools**

81. **What is "Next.js"?**
    *   A) A React library for state management
    *   B) A React framework that supports Server-Side Rendering (SSR) and Static Site Generation (SSG)
    *   C) A testing tool
    *   D) A database
    *   **Answer: B**

82. **What is "Redux Toolkit" (RTK)?**
    *   A) A simpler way to write Redux logic
    *   B) A CSS library
    *   C) A routing library
    *   D) A type of React Hook
    *   **Answer: A**

83. **What is "React Query" (TanStack Query) used for?**
    *   A) Managing routing
    *   B) Fetching, caching, and synchronizing asynchronous data (Server State)
    *   C) Writing SQL queries
    *   D) Creating animations
    *   **Answer: B**

84. **What is "Storybook"?**
    *   A) A tool for documentation and building UI components in isolation
    *   B) A database for React
    *   C) A state management tool
    *   D) A text editor
    *   **Answer: A**

85. **What does "NPM" stand for?**
    *   A) New Project Manager
    *   B) Node Package Manager
    *   C) Net Package Module
    *   D) Node Programming Method
    *   **Answer: B**

---

### **Category 15: Error Handling & Security**

86. **What is an "Error Boundary"?**
    *   A) A component that catches JavaScript errors anywhere in its child component tree
    *   B) A validation tool for forms
    *   C) A way to prevent API errors
    *   D) A firewall for React
    *   **Answer: A**

87. **Can functional components be Error Boundaries?**
    *   A) Yes, using `useEffect`
    *   B) No, they must be class components (using `getDerivedStateFromError`)
    *   C) Yes, using `try/catch`
    *   D) No, only the `App` component can be an error boundary
    *   **Answer: B**

88. **How does React protect against XSS (Cross-Site Scripting)?**
    *   A) By encrypting the state
    *   B) By escaping all values embedded in JSX before rendering them
    *   C) By requiring a password for every component
    *   D) It doesn't
    *   **Answer: B**

89. **Which attribute should be used for dangerous HTML injection in React?**
    *   A) `innerHtml`
    *   B) `dangerouslySetInnerHTML`
    *   C) `setHTML`
    *   D) `rawHTML`
    *   **Answer: B**

90. **Why should you avoid using the array index as a key?**
    *   A) It makes the code unreadable
    *   B) It can cause issues with component state and performance during list reordering
    *   C) It is deprecated in React 18
    *   D) It increases the bundle size
    *   **Answer: B**

---

### **Category 16: General Knowledge & Best Practices**

91. **What is a "Higher-Order Component" (HOC)?**
    *   A) A component that renders a lot of HTML
    *   B) A function that takes a component and returns a new component
    *   C) A component with high priority
    *   D) A component used for animations
    *   **Answer: B**

92. **What is "PureComponent"?**
    *   A) A component that only has a render method
    *   B) A class component that implements `shouldComponentUpdate` with a shallow prop and state comparison
    *   C) A component that doesn't use state
    *   D) A component written in pure JavaScript
    *   **Answer: B**

93. **What is "Lifting State Up"?**
    *   A) Moving state to a parent component so it can be shared by multiple child components
    *   B) Uploading state to a server
    *   C) Using Redux
    *   D) Deleting local state
    *   **Answer: A**

94. **Which hook is used for direct access to the DOM?**
    *   A) `useDom`
    *   B) `useRef`
    *   C) `useEffect`
    *   D) `useState`
    *   **Answer: B**

95. **What is "Strict Mode" in React?**
    *   A) A mode that disables all console logs
    *   B) A tool for highlighting potential problems in an application (runs in development only)
    *   C) A mode that prevents the use of hooks
    *   D) A security setting for HTTPS
    *   **Answer: B**

96. **How do you define a constant that doesn't change between renders in a functional component?**
    *   A) Define it outside the component function
    *   B) Use `useState`
    *   C) Use `useEffect`
    *   D) Use `this.const`
    *   **Answer: A**

97. **What is the purpose of `useId` hook?**
    *   A) To count the number of users
    *   B) To generate unique IDs for accessibility attributes
    *   C) To get the user's ID from the database
    *   D) To track component versions
    *   **Answer: B**

98. **Which command is used to run a React app in development mode?**
    *   A) `npm run build`
    *   B) `npm start` or `npm run dev`
    *   C) `npm install`
    *   D) `npm test`
    *   **Answer: B**

99. **What is a "Portal" in React?**
    *   A) A way to navigate between pages
    *   B) A way to render children into a DOM node that exists outside the hierarchy of the parent component
    *   C) A security gateway
    *   D) A type of hook
    *   **Answer: B**

100. **React is primarily used for building what type of application?**
    *   A) Single Page Applications (SPA)
    *   B) Operating Systems
    *   C) Database Engines
    *   D) Firmware
    *   **Answer: A**