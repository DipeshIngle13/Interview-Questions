# Q4. What is a Single Page Application?

## Answer
A **Single Page Application (SPA)** loads one HTML page and then updates the content with JavaScript. Moving between screens does not reload the whole page.

### How it works
1. The browser loads `index.html`, JavaScript and CSS.
2. React renders the UI inside a root element.
3. When the route changes, a router such as React Router shows a different component.
4. New data is fetched through APIs, and only the needed parts update.

### SPA vs MPA (Multi Page Application)

| | SPA | MPA |
|---|---|---|
| Navigation | No full reload | New page from the server |
| First load | Can be slower | Usually faster |
| Later navigation | Fast and smooth | Reloads each time |
| SEO | Harder if client-only | Easier |

## Code
```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router';

function Home() {
  return <h1>Home</h1>;
}

function Profile() {
  return <h1>Profile</h1>;
}

export default function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/profile">Profile</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/profile" element={<Profile />} />
      </Routes>
    </BrowserRouter>
  );
}
```

## Interview answer
> An SPA loads a single HTML page and updates the view with JavaScript, without full page reloads. It gives a smooth, app-like experience. The trade-offs are a larger initial bundle and weaker SEO, which we can handle with code splitting and server rendering.

## Follow-ups

### Is React only for SPAs?
No. With frameworks like Next.js, React can also build server-rendered, static and multi-page style apps.

### How does an SPA change the URL without reloading?
The router uses the browser's History API to update the URL and then renders the matching component.

### Why can a refresh on `/profile` give a 404 after deployment?
The server looks for a `/profile` file that does not exist. We configure the server to return `index.html` for app routes, so the client router can handle them.