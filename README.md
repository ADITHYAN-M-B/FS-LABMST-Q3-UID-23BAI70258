# Full Stack Lab MST – Question 3

## React Routing Application

### Objective

Build a simple multi-page React application using **React Router DOM** to demonstrate client-side routing. The application includes a shared navigation bar and two pages (Home and About) that render without full page reloads.

---

### Screenshots

#### Home Page
[Home Page]

#### About Page
[About Page]

---

### Tech Stack

| Technology | Version | Purpose |
|---|---|---|
| React | 19 | UI library |
| React Router DOM | 7 | Client-side routing |
| Vite | 7 | Build tool & dev server |


---

### Project Structure

```
Q3/
├── index.html
├── package.json
├── vite.config.js
├── public/
├── screenshots/
│   ├── home.png
│   └── about.png
└── src/
    ├── main.jsx              # Entry point – wraps App in BrowserRouter
    ├── App.jsx               # Root component – defines routes
    ├── App.css
    ├── index.css             # Global styles (navbar, page layout)
    ├── components/
    │   └── navbar.jsx        # Navbar with Link components
    └── pages/
        ├── Home.jsx          # Home page (route: /)
        └── About.jsx         # About page (route: /about)
```

---

### How to Run

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm run dev
```


---

### How It Works – Complete Flow

#### Step 1: HTML Entry Point (`index.html`)

The browser loads `index.html`, which contains an empty `<div id="root">` and a script tag pointing to `src/main.jsx`. This is the only HTML file in the entire application — everything else is rendered dynamically by React.

```html
<div id="root"></div>
<script type="module" src="/src/main.jsx"></script>
```

- The `<div id="root">` serves as the mount point where React will inject the entire UI.
- Vite serves this file and handles module bundling during development.

---

#### Step 2: React Initialization (`main.jsx`)

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import './index.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
)
```

**What happens here:**

1. **`createRoot(document.getElementById('root'))`** — Uses React 19's `createRoot` API to create a root container. It finds the `<div id="root">` from `index.html` and takes control of it.
2. **`<StrictMode>`** — A development-only wrapper that runs components twice to detect side effects, warns about deprecated APIs, and helps find bugs early. It does not affect the production build.
3. **`<BrowserRouter>`** — This is the **core of React Router**. It wraps the entire application and provides the routing context to all child components. It uses the browser's **History API** (`pushState`, `replaceState`, `popstate` event) to keep the URL in sync with the UI without triggering full page reloads.
4. **`<App />`** — The root component of the application is rendered inside the router.
5. **`import './index.css'`** — Global styles are imported here so they apply to the entire application.

> **Why BrowserRouter is placed here and not inside App:** The router must wrap all components that use routing features (`Routes`, `Route`, `Link`). Placing it in `main.jsx` ensures every component in the tree has access to the routing context.

---

#### Step 3: Route Configuration (`App.jsx`)

```jsx
import { Routes, Route } from "react-router-dom";
import Home from "./pages/Home";
import About from "./pages/About";
import Navbar from "./components/navbar";

function App() {
  return (
    <div>
      <Navbar />
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </div>
  );
}

export default App;
```

**What happens here:**

1. **`<Navbar />`** — Rendered **outside** the `<Routes>` block, which means it appears on **every page** regardless of the current route. It is a persistent/shared component.
2. **`<Routes>`** — Acts as a container that looks at the current URL and finds the first `<Route>` whose `path` matches. Only the matched route's `element` is rendered.
3. **`<Route path="/" element={<Home />} />`** — When the URL is exactly `/`, React Router renders the `Home` component in place of the `<Routes>` block.
4. **`<Route path="/about" element={<About />} />`** — When the URL is `/about`, the `About` component is rendered instead.

**Routing logic flow:**
```
User visits URL → BrowserRouter reads the URL path
                → <Routes> compares path against each <Route>
                → Matching <Route>'s element is rendered
                → <Navbar /> always stays visible (outside <Routes>)
```

> **Key point:** When the user navigates from `/` to `/about`, React does NOT reload the page. Only the content inside `<Routes>` changes — the `<Navbar />` stays mounted and is not re-rendered.

---

#### Step 4: Navigation Bar (`components/navbar.jsx`)

```jsx
import { Link } from "react-router-dom";

function Navbar() {
  return (
    <nav className="navbar">
      <h2 className="navbar-brand">My React App</h2>
      <div className="nav-links">
        <Link to="/" className="nav-link">Home</Link>
        <Link to="/about" className="nav-link">About</Link>
      </div>
    </nav>
  );
}

export default Navbar;
```

**What happens here:**

1. **`<Link to="/">`** — React Router's `Link` component renders an `<a>` tag in the DOM but **intercepts the click event**. Instead of the browser sending a request to the server, React Router:
   - Calls `history.pushState()` to update the URL in the address bar
   - Triggers a re-render of `<Routes>` to display the matching page component
   - **No HTTP request is made** — the page does not reload
2. **`<Link to="/about">`** — Same behavior; navigates to `/about` client-side.

**Why `<Link>` instead of `<a href="...">`:**

| `<a href="/about">` | `<Link to="/about">` |
|---|---|
| Sends a new HTTP request to the server | Updates URL using History API (no server request) |
| Full page reload — all JS/CSS re-downloaded | Only the matched component re-renders |
| Loses all React state | Preserves React state and component tree |
| Slow | Fast |

---

#### Step 5: Page Components (`pages/Home.jsx` and `pages/About.jsx`)

```jsx
// Home.jsx
function Home() {
  return (
    <div className="page">
      <h2>Home Page</h2>
      <p>Welcome to the Home Page.</p>
    </div>
  );
}
export default Home;
```

```jsx
// About.jsx
function About() {
  return (
    <div className="page">
      <h2>About Page</h2>
      <p>This page contains information about the React Routing application.</p>
    </div>
  );
}
export default About;
```

**What happens here:**

- These are **functional components** — simple JavaScript functions that return JSX.
- Each component renders a `<div>` with the class `page` containing a heading and a paragraph.
- They are **mounted and unmounted** by React Router as the user navigates:
  - Navigate to `/` → React mounts `<Home />` and unmounts `<About />` (if it was mounted)
  - Navigate to `/about` → React mounts `<About />` and unmounts `<Home />`
- `export default` makes the component available for import in `App.jsx`.

---

#### Step 6: Styling (`index.css`)

```css
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 20px;
}

.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 24px;
  background-color: #333;
  color: #fff;
}

.nav-links {
  display: flex;
  gap: 16px;
}

.nav-link {
  color: #fff;
  text-decoration: none;
}

.nav-link:hover {
  text-decoration: underline;
}

.page {
  padding: 20px;
}
```

**What each rule does:**

| Selector | Purpose |
|---|---|
| `body` | Sets Arial font, removes default margin, adds 20px padding |
| `.navbar` | Flexbox layout — brand on left, links on right, dark background (`#333`) |
| `.nav-links` | Horizontal flex container with 16px gap between links |
| `.nav-link` | White text, no underline by default |
| `.nav-link:hover` | Adds underline on mouse hover for visual feedback |
| `.page` | Adds 20px padding around page content |

---

### Complete Data Flow Summary

```
index.html
  └── loads main.jsx
        └── createRoot() mounts React at #root
              └── <StrictMode>
                    └── <BrowserRouter>  ← provides routing context
                          └── <App>
                                ├── <Navbar />  ← always visible
                                │     ├── Link to="/"       → navigates to Home
                                │     └── Link to="/about"  → navigates to About
                                │
                                └── <Routes>  ← renders ONE matched route
                                      ├── Route "/" → <Home />
                                      └── Route "/about" → <About />
```

**Navigation cycle:**
1. User clicks a `<Link>` in the Navbar
2. React Router intercepts the click (prevents default browser navigation)
3. URL is updated via `history.pushState()` (no page reload)
4. `<Routes>` detects the URL change and re-evaluates which `<Route>` matches
5. The matched page component is rendered; the previous page component is unmounted
6. `<Navbar>` remains unchanged throughout — only the content below it swaps

---

### Key Concepts Demonstrated

| Concept | Description |
|---|---|
| **Single Page Application (SPA)** | The browser loads one HTML file; all page transitions happen client-side via JavaScript without full reloads |
| **BrowserRouter** | Uses the HTML5 History API (`pushState`/`popstate`) to manage URL changes without server requests |
| **Routes & Route** | Declarative mapping between URL paths and React components — only the matched route renders |
| **Link** | Replaces traditional `<a>` tags to enable client-side navigation; prevents full page reloads |
| **Component-based architecture** | UI is split into reusable, independent pieces — Navbar (shared), Home (page), About (page) |
| **Functional components** | Stateless components defined as plain JavaScript functions returning JSX |
| **CSS Flexbox** | Used in the navbar for horizontal layout with `justify-content: space-between` |
