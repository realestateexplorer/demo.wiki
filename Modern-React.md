This guide covers the core React concepts updated for **React 18 and 19**.

---

### 1. Components & JSX
Components are the building blocks of React. JSX allows you to write HTML-like code inside JavaScript.

```jsx
function Welcome() {
  const name = "User";
  return <h1>Hello, {name}!</h1>;
}
```

### 2. Props (Properties)
Props are read-only arguments passed from parent components to child components.

```jsx
function Greeting({ name, age }) {
  return <p>Hello {name}, you are {age} years old.</p>;
}

// Usage
<Greeting name="Alice" age={25} />
```

### 3. State (`useState`)
State allows components to remember data (like input or a counter) and re-render when it changes.

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count is: {count}
    </button>
  );
}
```

### 4. Side Effects (`useEffect`)
Used for fetching data, manually changing the DOM, or setting up subscriptions.

```jsx
import { useState, useEffect } from 'react';

function DataFetcher() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch('https://api.example.com/data')
      .then(res => res.json())
      .then(data => setData(data));
      
    // Optional: Cleanup function
    return () => console.log("Unmounted");
  }, []); // Empty array means run once on mount
}
```

### 5. Lists and Keys
When rendering a list of items, you must provide a unique `key` to help React identify which items changed.

```jsx
function List() {
  const items = ['Apple', 'Banana', 'Cherry'];
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>{item}</li>
      ))}
    </ul>
  );
}
```

### 6. Conditional Rendering
Using JavaScript logic to show different UI based on state.

```jsx
function AuthStatus({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? <button>Logout</button> : <button>Login</button>}
      {isLoggedIn && <p>Welcome back!</p>}
    </div>
  );
}
```

### 7. Context API (`useContext`)
Used to share "global" data (like themes or user info) without passing props through every level.

```jsx
import { createContext, useContext } from 'react';

const ThemeContext = createContext('light');

function Display() {
  const theme = useContext(ThemeContext);
  return <div>Current theme: {theme}</div>;
}

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Display />
    </ThemeContext.Provider>
  );
}
```

### 8. Refs (`useRef`)
Used to persist values between renders without triggering a re-render, or to access DOM elements directly.

```jsx
import { useRef } from 'react';

function TextInput() {
  const inputRef = useRef(null);

  const focusInput = () => {
    inputRef.current.focus(); // Direct DOM access
  };

  return (
    <>
      <input ref={inputRef} type="text" />
      <button onClick={focusInput}>Focus Me</button>
    </>
  );
}
```

### 9. Reducers (`useReducer`)
An alternative to `useState` for complex state logic (similar to Redux).

```jsx
import { useReducer } from 'react';

function reducer(state, action) {
  switch (action.type) {
    case 'increment': return { count: state.count + 1 };
    default: return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  return <button onClick={() => dispatch({ type: 'increment' })}>{state.count}</button>;
}
```

### 10. Memoization (`useMemo`, `useCallback`, `memo`)
Used to optimize performance by caching results or functions.

```jsx
import { useState, useMemo, useCallback, memo } from 'react';

const ExpensiveComponent = memo(({ handleClick }) => {
  return <button onClick={handleClick}>Click Me</button>;
});

function App() {
  const [count, setCount] = useState(0);

  // Caches a value
  const calculation = useMemo(() => count * 100, [count]);

  // Caches a function reference
  const handleClick = useCallback(() => console.log("Clicked!"), []);

  return <ExpensiveComponent handleClick={handleClick} />;
}
```

### 11. Portals
Used to render a child component into a DOM node that exists outside the hierarchy of the parent (e.g., Modals).

```jsx
import { createPortal } from 'react-dom';

function Modal({ children }) {
  return createPortal(
    <div className="modal">{children}</div>,
    document.body
  );
}
```

### 12. Suspense & Lazy Loading
Used to load components only when they are needed.

```jsx
import { lazy, Suspense } from 'react';

const HeavyChart = lazy(() => import('./HeavyChart'));

function Dashboard() {
  return (
    <Suspense fallback={<p>Loading Chart...</p>}>
      <HeavyChart />
    </Suspense>
  );
}
```

---

### 13. Modern React (React 18 & 19 Specifics)

#### A. Transitions (`useTransition`)
Mark state updates as non-urgent to keep the UI responsive.

```jsx
import { useState, useTransition } from 'react';

function TabSwitcher() {
  const [isPending, startTransition] = useTransition();
  const [tab, setTab] = useState('home');

  function selectTab(nextTab) {
    startTransition(() => {
      setTab(nextTab);
    });
  }

  return isPending ? <Spinner /> : <TabContent tab={tab} />;
}
```

#### B. Actions & `useActionState` (React 19)
Handles form submissions and async logic natively.

```jsx
import { useActionState } from 'react';

async function updateName(prevState, formData) {
  const name = formData.get("name");
  return { name };
}

function ProfileForm() {
  const [state, formAction] = useActionState(updateName, { name: "" });

  return (
    <form action={formAction}>
      <input name="name" />
      <button type="submit">Update</button>
      <p>Current name: {state.name}</p>
    </form>
  );
}
```

#### C. The `use` Hook (React 19)
A new API to read resources like Promises or Context during render.

```jsx
import { use } from 'react';

function Message({ messagePromise }) {
  const messageContent = use(messagePromise); // Unwraps the promise
  return <p>{messageContent}</p>;
}
```

#### D. Optimistic Updates (`useOptimistic`)
Show the "final" state before the server responds.

```jsx
import { useOptimistic } from 'react';

function ChatApp({ messages }) {
  const [optimisticMessages, addOptimisticMessage] = useOptimistic(
    messages,
    (state, newMessage) => [...state, { text: newMessage, sending: true }]
  );

  // When sending a message, call addOptimisticMessage('hello')
}
```