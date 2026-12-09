# 21. Introduction to React, Why React, SPAs, Vite Setup & JSX

## 1. What is React & Why React?
React is a declarative, component-based JavaScript library created by Meta for building fast and interactive user interfaces (UIs). 

* **Declarative vs. Imperative:** Instead of telling the browser *step-by-step* how to update the DOM (Imperative/Vanilla JS), you simply describe *what* the UI should look like for a given state, and React handles the updates efficiently (Declarative).
* **Virtual DOM:** React keeps a lightweight copy of the real DOM in memory. When data changes, React compares the new Virtual DOM with the previous one (diffing) and updates *only* the changed parts in the real browser DOM (reconciliation).

### Real-Life Analogy: The Restaurant Kitchen vs. Renovation
* **Traditional DOM Manipulation:** Imagine repainting an entire wall every time a single picture frame is crooked. It's slow and exhausting.
* **React (Virtual DOM):** You take a blueprint of the wall, fix the frame on the blueprint first, compare it to the actual wall, and then *only* adjust that single nail on the real wall.

---

## 2. Single Page Applications (SPAs)
A Single Page Application loads a single HTML file (`index.html`) initially and dynamically rewrites the current page with new data from the web server, instead of the default method of a web browser loading entire new pages.

### Real-Life Analogy: Reading a Digital Book vs. Physical Pages
* **Multi-Page Application (MPA):** Every time you want to read the next chapter, you have to close the book, walk to the library, and check out a brand new book.
* **Single Page Application (SPA):** You are using an e-reader (like a Kindle). The physical device (the shell/navbar/footer) never changes; only the words on the screen swap out instantaneously.

---

## 3. Vite Setup & Project Structure
Vite (French for "fast") is a modern build tool that provides a super-fast development server and optimized production bundles.

### Setting up a Project:
```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

### Standard Project Structure:
```text
my-react-app/
├── node_modules/       # Installed dependencies
├── public/             # Static assets (favicons, images that don't get bundled)
├── src/                # Your main React source code
│   ├── assets/         # Images, fonts imported into components
│   ├── App.jsx         # Main root component
│   ├── App.css         # Styles for App
│   ├── main.jsx        # Entry point that mounts React to the DOM
│   └── index.css       # Global styles
├── index.html          # The single HTML page for the SPA
├── package.json        # Project metadata and dependencies
└── vite.config.js      # Vite configuration
```

---

## 4. JSX Fundamentals
JSX (JavaScript XML) is a syntax extension that allows you to write HTML-like markup inside a JavaScript file.

### Key Rules of JSX:
1. **Return a Single Root Element:** Wrap multiple elements in a `<div>` or a React Fragment (`<>...</>`).
2. **Close All Tags:** Self-closing tags must end with a slash (e.g., `<img />`, `<br />`).
3. **camelCase Attributes:** Use `className` instead of `class`, `onClick` instead of `onclick`, and `htmlFor` instead of `for`.
4. **JavaScript in Curly Braces:** Embed dynamic JS expressions inside `{}`.

### Example:
```jsx
function WelcomeBanner() {
  const userName = "Aarav";
  const isLoggedIn = true;

  return (
    <>
      <h1 className="header-title">Welcome back, {userName}!</h1>
      <p>Status: {isLoggedIn ? "Online" : "Offline"}</p>
      <img src="avatar.png" alt="User Avatar" />
    </>
  );
}
```