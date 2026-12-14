# ⚛️ React — The Complete Guide

> 🌟 **The world's most popular JavaScript library for building user interfaces**
> Built by Meta · Trusted by millions of developers worldwide

---

## 📋 Table of Contents

1. [What is React?](#what-is-react)
2. [Why React?](#why-react)
3. [Installation & Setup](#installation--setup)
4. [Core Concepts](#core-concepts)
5. [JSX](#jsx)
6. [Components](#components)
7. [Props](#props)
8. [State & useState](#state--usestate)
9. [Event Handling](#event-handling)
10. [Lists & Keys](#lists--keys)
11. [Conditional Rendering](#conditional-rendering)
12. [useEffect Hook](#useeffect-hook)
13. [Custom Hooks](#custom-hooks)
14. [Context API](#context-api)
15. [React Router](#react-router)
16. [Forms & Controlled Components](#forms--controlled-components)
17. [Performance Optimization](#performance-optimization)
18. [Error Boundaries](#error-boundaries)
19. [Testing React Apps](#testing-react-apps)
20. [Best Practices](#best-practices)

---

## 🧠 What is React?

**React** is an open-source JavaScript **library** (not a framework) created by **Meta (Facebook)** in 2013. It is used to build fast, interactive, and scalable **user interfaces** for web and mobile applications.

> 💡 React focuses **only on the view layer** (the "V" in MVC). Everything else — routing, state management, etc. — is handled by the ecosystem.

### 🏛️ Key Philosophy
- **Declarative** — Describe *what* the UI should look like, not *how* to build it.
- **Component-Based** — Build encapsulated, reusable pieces of UI.
- **Learn Once, Write Anywhere** — Use React for web (`react-dom`) and mobile (`React Native`).

---

## 🤔 Why React?

| Feature | Benefit |
|---|---|
| ⚡ Virtual DOM | Blazing-fast UI updates |
| 🧩 Component Architecture | Reusable, maintainable code |
| 🔄 Unidirectional Data Flow | Predictable state management |
| 🌍 Huge Ecosystem | Thousands of libraries & tools |
| 👥 Massive Community | Tons of resources & support |
| 📱 React Native | Build mobile apps with same skills |
| 🏢 Industry Standard | Used by Netflix, Airbnb, Meta, etc. |

---

## 🚀 Installation & Setup

### 📦 Prerequisites
```bash
# Check Node.js version (requires v18+)
node --version

# Check npm version
npm --version
```

### ⚡ Method 1: Create React App (Beginner Friendly)
```bash
# Create a new React app
npx create-react-app my-app

# Navigate into the project
cd my-app

# Start the development server
npm start
```

### ⚡ Method 2: Vite (Recommended — Faster)
```bash
# Create a new React app with Vite
npm create vite@latest my-react-app -- --template react

# Navigate and install dependencies
cd my-react-app
npm install

# Start development server
npm run dev
```

### 📁 Project Structure
```
my-react-app/
├── 📂 public/
│   └── index.html          # HTML entry point
├── 📂 src/
│   ├── 📂 components/      # Reusable components
│   ├── 📂 pages/           # Page-level components
│   ├── 📂 hooks/           # Custom hooks
│   ├── 📂 context/         # Context providers
│   ├── App.jsx             # Root component
│   ├── App.css             # App styles
│   └── main.jsx            # Entry point
├── package.json
└── vite.config.js
```

---

## 🏗️ Core Concepts

React is built around four foundational ideas:

```
🧩 Components  →  Building blocks of your UI
📦 Props       →  Data passed into components
🔄 State       →  Data that changes over time
🌊 Data Flow   →  One-way, parent → child
```

---

## ✍️ JSX

**JSX** (JavaScript XML) is a syntax extension that lets you write HTML-like code inside JavaScript.

```jsx
// ✅ JSX looks like HTML but it's JavaScript
const element = <h1 className="title">Hello, React! 👋</h1>;

// 🔄 JSX compiles to this
const element = React.createElement('h1', { className: 'title' }, 'Hello, React! 👋');
```

### 📌 JSX Rules
```jsx
// ✅ Rule 1: Return a single root element (use Fragment if needed)
return (
  <>
    <h1>Title</h1>
    <p>Paragraph</p>
  </>
);

// ✅ Rule 2: Use className instead of class
<div className="container">...</div>

// ✅ Rule 3: JavaScript expressions inside curly braces
const name = "React";
<h1>Hello, {name}! 🎉</h1>

// ✅ Rule 4: Self-close empty tags
<img src="logo.png" alt="Logo" />
<br />
```

---

## 🧩 Components

Components are the **heart of React**. Every React app is a tree of components.

### 🔹 Function Component (Modern — Recommended)
```jsx
// A simple, clean function component
function Greeting({ name }) {
  return (
    <div className="greeting">
      <h1>👋 Hello, {name}!</h1>
      <p>Welcome to React.</p>
    </div>
  );
}

// Usage
<Greeting name="Alice" />
```

### 🔹 Arrow Function Component
```jsx
const Button = ({ label, onClick }) => (
  <button onClick={onClick} className="btn">
    🚀 {label}
  </button>
);
```

### 🔹 Component Composition
```jsx
// Small, focused components composed together
const Avatar = ({ src, alt }) => <img src={src} alt={alt} className="avatar" />;

const UserInfo = ({ name, role }) => (
  <div>
    <h2>👤 {name}</h2>
    <span>💼 {role}</span>
  </div>
);

const UserCard = ({ user }) => (
  <div className="card">
    <Avatar src={user.avatar} alt={user.name} />
    <UserInfo name={user.name} role={user.role} />
  </div>
);
```

---

## 📬 Props

**Props** (properties) are how parent components pass data to child components. They are **read-only**.

```jsx
// Parent component passes data via props
function App() {
  return (
    <ProductCard
      name="Wireless Headphones 🎧"
      price={99.99}
      inStock={true}
      rating={4.5}
    />
  );
}

// Child component receives and uses props
function ProductCard({ name, price, inStock, rating }) {
  return (
    <div className="product-card">
      <h2>{name}</h2>
      <p>💰 Price: ${price}</p>
      <p>{inStock ? '✅ In Stock' : '❌ Out of Stock'}</p>
      <p>⭐ Rating: {rating}/5</p>
    </div>
  );
}
```

### 🔹 Default Props
```jsx
function Button({ label = "Click Me", color = "blue", disabled = false }) {
  return (
    <button style={{ backgroundColor: color }} disabled={disabled}>
      {label}
    </button>
  );
}
```

### 🔹 Children Prop
```jsx
function Card({ title, children }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <div className="card-body">{children}</div>
    </div>
  );
}

// Usage
<Card title="📌 My Card">
  <p>This is content inside the card.</p>
  <button>Learn More</button>
</Card>
```

---

## 🔄 State & useState

**State** is data that can change over time and causes the component to re-render.

```jsx
import { useState } from 'react';

function Counter() {
  // Declare state: [currentValue, setterFunction]
  const [count, setCount] = useState(0);

  return (
    <div className="counter">
      <h2>🔢 Count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>➕ Increment</button>
      <button onClick={() => setCount(count - 1)}>➖ Decrement</button>
      <button onClick={() => setCount(0)}>🔁 Reset</button>
    </div>
  );
}
```

### 🔹 State with Objects
```jsx
function UserProfile() {
  const [user, setUser] = useState({
    name: 'Alice',
    age: 25,
    city: 'New York',
  });

  const birthday = () => {
    // ✅ Always spread existing state before updating
    setUser(prev => ({ ...prev, age: prev.age + 1 }));
  };

  return (
    <div>
      <p>👤 {user.name} | 🎂 Age: {user.age} | 📍 {user.city}</p>
      <button onClick={birthday}>🎉 Birthday!</button>
    </div>
  );
}
```

### 🔹 State with Arrays
```jsx
function TodoList() {
  const [todos, setTodos] = useState(['☕ Coffee', '💻 Code', '🏃 Exercise']);

  const addTodo = (item) => {
    setTodos(prev => [...prev, item]); // ✅ Don't mutate directly
  };

  const removeTodo = (index) => {
    setTodos(prev => prev.filter((_, i) => i !== index));
  };

  return (
    <ul>
      {todos.map((todo, i) => (
        <li key={i}>
          {todo} <button onClick={() => removeTodo(i)}>❌</button>
        </li>
      ))}
    </ul>
  );
}
```

---

## 🖱️ Event Handling

```jsx
function EventDemo() {
  const handleClick = () => alert('🎉 Button clicked!');

  const handleInput = (e) => console.log('⌨️ Typed:', e.target.value);

  const handleSubmit = (e) => {
    e.preventDefault(); // Prevent page reload
    console.log('📤 Form submitted!');
  };

  return (
    <div>
      <button onClick={handleClick}>🖱️ Click Me</button>
      <input onChange={handleInput} placeholder="Type something..." />
      <form onSubmit={handleSubmit}>
        <button type="submit">📨 Submit</button>
      </form>
    </div>
  );
}
```

---

## 📋 Lists & Keys

```jsx
const fruits = [
  { id: 1, name: '🍎 Apple', color: 'Red' },
  { id: 2, name: '🍌 Banana', color: 'Yellow' },
  { id: 3, name: '🍇 Grape', color: 'Purple' },
];

function FruitList() {
  return (
    <ul>
      {fruits.map(fruit => (
        // ✅ Always use a unique key prop
        <li key={fruit.id}>
          {fruit.name} — {fruit.color}
        </li>
      ))}
    </ul>
  );
}
```

> ⚠️ **Key Rule:** Keys must be unique among siblings. Avoid using array index as key when list items can be reordered or deleted.

---

## 🔀 Conditional Rendering

```jsx
function StatusBadge({ isOnline, isPremium }) {
  return (
    <div>
      {/* ✅ Short-circuit evaluation */}
      {isOnline && <span className="badge green">🟢 Online</span>}

      {/* ✅ Ternary operator */}
      {isPremium ? (
        <span className="badge gold">👑 Premium</span>
      ) : (
        <span className="badge grey">🔓 Free</span>
      )}
    </div>
  );
}
```

---

## 🌊 useEffect Hook

`useEffect` lets you run **side effects** (data fetching, subscriptions, timers) in function components.

```jsx
import { useState, useEffect } from 'react';

function UserFetcher({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // 🔄 Runs after render when userId changes
    setLoading(true);
    fetch(`https://api.example.com/users/${userId}`)
      .then(res => res.json())
      .then(data => {
        setUser(data);
        setLoading(false);
      });

    // 🧹 Cleanup function (runs before next effect or unmount)
    return () => {
      console.log('🧹 Cleaning up...');
    };
  }, [userId]); // 👈 Dependency array

  if (loading) return <p>⏳ Loading...</p>;
  return <p>👤 {user?.name}</p>;
}
```

### 📌 Dependency Array Cheat Sheet
```
useEffect(() => { ... })          // 🔄 Runs after EVERY render
useEffect(() => { ... }, [])      // 🏁 Runs ONCE on mount
useEffect(() => { ... }, [val])   // 🎯 Runs when `val` changes
```

---

## 🪝 Custom Hooks

Extract reusable stateful logic into custom hooks (functions starting with `use`).

```jsx
// 🪝 Custom hook: useLocalStorage
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(
    () => JSON.parse(localStorage.getItem(key)) ?? initialValue
  );

  const setStoredValue = (newValue) => {
    setValue(newValue);
    localStorage.setItem(key, JSON.stringify(newValue));
  };

  return [value, setStoredValue];
}

// Usage in any component
function ThemeToggle() {
  const [theme, setTheme] = useLocalStorage('theme', 'light');

  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      {theme === 'light' ? '🌙 Dark Mode' : '☀️ Light Mode'}
    </button>
  );
}
```

---

## 🌐 Context API

Share state across the component tree without **prop drilling**.

```jsx
import { createContext, useContext, useState } from 'react';

// 1️⃣ Create context
const ThemeContext = createContext();

// 2️⃣ Create provider component
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const toggle = () => setTheme(t => t === 'light' ? 'dark' : 'light');

  return (
    <ThemeContext.Provider value={{ theme, toggle }}>
      {children}
    </ThemeContext.Provider>
  );
}

// 3️⃣ Consume context in any child component
function ThemedButton() {
  const { theme, toggle } = useContext(ThemeContext);
  return (
    <button onClick={toggle} className={`btn btn-${theme}`}>
      {theme === 'light' ? '🌙' : '☀️'} Toggle Theme
    </button>
  );
}

// 4️⃣ Wrap your app
function App() {
  return (
    <ThemeProvider>
      <ThemedButton />
    </ThemeProvider>
  );
}
```

---

## 🗺️ React Router

```bash
npm install react-router-dom
```

```jsx
import { BrowserRouter, Routes, Route, Link, useNavigate } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      {/* Navigation */}
      <nav>
        <Link to="/">🏠 Home</Link>
        <Link to="/about">ℹ️ About</Link>
        <Link to="/contact">📬 Contact</Link>
      </nav>

      {/* Route Definitions */}
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/contact" element={<Contact />} />
        <Route path="/user/:id" element={<UserProfile />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

---

## 📝 Forms & Controlled Components

```jsx
function LoginForm() {
  const [form, setForm] = useState({ email: '', password: '' });
  const [errors, setErrors] = useState({});

  const handleChange = (e) => {
    const { name, value } = e.target;
    setForm(prev => ({ ...prev, [name]: value }));
  };

  const validate = () => {
    const errs = {};
    if (!form.email.includes('@')) errs.email = '⚠️ Invalid email';
    if (form.password.length < 6) errs.password = '⚠️ Too short';
    return errs;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const errs = validate();
    if (Object.keys(errs).length > 0) return setErrors(errs);
    console.log('✅ Logging in:', form);
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <input
          name="email"
          type="email"
          value={form.email}
          onChange={handleChange}
          placeholder="📧 Email"
        />
        {errors.email && <p className="error">{errors.email}</p>}
      </div>
      <div>
        <input
          name="password"
          type="password"
          value={form.password}
          onChange={handleChange}
          placeholder="🔑 Password"
        />
        {errors.password && <p className="error">{errors.password}</p>}
      </div>
      <button type="submit">🚀 Login</button>
    </form>
  );
}
```

---

## ⚡ Performance Optimization

```jsx
import { memo, useMemo, useCallback } from 'react';

// 🔹 React.memo — prevent re-renders if props haven't changed
const ExpensiveList = memo(function ExpensiveList({ items }) {
  return <ul>{items.map(i => <li key={i.id}>{i.name}</li>)}</ul>;
});

function App() {
  const [count, setCount] = useState(0);
  const [items] = useState([{ id: 1, name: '📦 Item 1' }]);

  // 🔹 useMemo — memoize expensive calculations
  const expensiveResult = useMemo(() => {
    return items.reduce((sum, item) => sum + item.id, 0);
  }, [items]);

  // 🔹 useCallback — memoize functions passed as props
  const handleItemClick = useCallback((id) => {
    console.log('Clicked:', id);
  }, []);

  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>Count: {count}</button>
      <ExpensiveList items={items} onItemClick={handleItemClick} />
    </div>
  );
}
```

---

## 🛡️ Error Boundaries

```jsx
import { Component } from 'react';

class ErrorBoundary extends Component {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, info) {
    console.error('💥 Error caught:', error, info);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-fallback">
          <h2>😢 Something went wrong</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false })}>
            🔄 Try Again
          </button>
        </div>
      );
    }
    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <MyComponent />
</ErrorBoundary>
```

---

## 🧪 Testing React Apps

```bash
# Jest + React Testing Library (included with CRA)
npm test

# Install for Vite projects
npm install --save-dev @testing-library/react @testing-library/jest-dom vitest
```

```jsx
// Button.test.jsx
import { render, screen, fireEvent } from '@testing-library/react';
import Button from './Button';

describe('🧪 Button Component', () => {
  test('✅ renders correctly', () => {
    render(<Button label="Click Me" />);
    expect(screen.getByText('Click Me')).toBeInTheDocument();
  });

  test('✅ calls onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button label="Click" onClick={handleClick} />);
    fireEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

---

## ✅ Best Practices

| 🏆 Practice | 📖 Description |
|---|---|
| 🧩 Small components | Each component does one thing well |
| 📁 Feature-based folders | Group files by feature, not type |
| 🔑 Unique keys | Always use stable, unique keys in lists |
| 📦 Lift state up | Share state at the nearest common ancestor |
| 🚫 No direct mutation | Always use setter functions for state |
| 🪝 Custom hooks | Extract repeated logic into custom hooks |
| 📝 TypeScript | Add types for safer, self-documenting code |
| 🧪 Test components | Write tests for key user interactions |
| 💅 CSS Modules/Tailwind | Scope styles to avoid conflicts |
| 📏 ESLint + Prettier | Enforce consistent code style |

---

## 🔗 Essential React Ecosystem

| 📦 Library | 🎯 Purpose |
|---|---|
| `react-router-dom` | 🗺️ Client-side routing |
| `zustand` / `redux-toolkit` | 🏪 Global state management |
| `react-query` / `swr` | 🔄 Server state & data fetching |
| `react-hook-form` | 📝 Performant form handling |
| `zod` / `yup` | ✅ Schema validation |
| `axios` | 🌐 HTTP requests |
| `framer-motion` | 🎬 Animations |
| `tailwindcss` | 💅 Utility-first CSS |
| `shadcn/ui` | 🎨 Accessible component library |
| `vitest` | 🧪 Unit testing |

---

## 📚 Learning Resources

- 🌐 [Official React Docs](https://react.dev) — The best starting point
- 🎓 [React Tutorial](https://react.dev/learn/tutorial-tic-tac-toe) — Build Tic-Tac-Toe
- 📺 YouTube: Traversy Media, Fireship, Jack Herrington
- 📖 "Learning React" by Alex Banks & Eve Porcello

---

> 💡 **Pro Tip:** Think in components. Break your UI into small, focused, reusable pieces. Start with the UI, identify the state, then figure out where it lives.

> 🚀 **Next Steps:** Once comfortable with React, explore **Next.js** for full-stack capabilities, server-side rendering, and production-grade features.

---
*⚛️ React — Build anything. Build it fast. Build it right.*
