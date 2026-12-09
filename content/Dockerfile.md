# 28. React Router, `BrowserRouter`, `Routes`, Navigation

## 1. Why React Router?
Since React builds Single Page Applications (SPAs), there is only one HTML file. **React Router** allows you to map different URL paths (like `/about` or `/contact`) to specific React components without triggering a full browser page refresh, while keeping the browser's Back/Forward buttons working seamlessly.

### Real-Life Analogy: Switching TV Channels
Changing URLs with traditional `<a>` tags is like unplugging your TV, carrying it to another room, and plugging it back in. 
**React Router** is your TV remote control: the TV stays on, the frame stays identical, and pressing a channel button instantly swaps the show on the screen.

---

## 2. Installation
```bash
npm install react-router-dom
```

---

## 3. Core Components
* **`<BrowserRouter>`:** Wraps your entire app and connects it to the browser's URL history API.
* **`<Routes>` & `<Route>`:** Defines which component renders for a given `path`.
* **`<Link>` / `<NavLink>`:** Replaces HTML `<a>` tags to navigate cleanly without page reloads. (`NavLink` automatically knows if it's currently active so you can highlight the active tab!).

### Example (`App.jsx`):
```jsx
import { BrowserRouter, Routes, Route, NavLink } from 'react-router-dom';
import Home from './pages/Home';
import About from './pages/About';
import Contact from './pages/Contact';

function App() {
  return (
    <BrowserRouter>
      {/* Navigation Bar */}
      <nav style={{ display: 'flex', gap: '1rem' }}>
        <NavLink to="/" style={({ isActive }) => ({ fontWeight: isActive ? 'bold' : 'normal' })}>
          Home
        </NavLink>
        <NavLink to="/about">About</NavLink>
        <NavLink to="/contact">Contact</NavLink>
      </nav>

      {/* Route Definitions */}
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/contact" element={<Contact />} />
        {/* Catch-all 404 Route */}
        <Route path="*" element={<h2>404 - Page Not Found</h2>} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```