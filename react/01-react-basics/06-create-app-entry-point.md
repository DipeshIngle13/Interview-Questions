# Q6. How do you create a React app, and what is its entry point?

## Answer

### Creating an app
For a client-side app, the common choice is **Vite**. For server rendering, we can use a framework such as **Next.js**. Create React App is deprecated.

```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

### Entry point
In a Vite app, the flow is `index.html` → `src/main.jsx` → `App.jsx`.

- `createRoot` tells React where to render.
- `render` tells React what to render.
- `StrictMode` adds extra checks during development.

## Code
```html
<!-- index.html -->
<div id="root"></div>
<script type="module" src="/src/main.jsx"></script>
```

```jsx
// src/main.jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

## React + Vite vs Next.js

| Use React + Vite when | Use Next.js when |
|---|---|
| The app is behind a login, like a dashboard | SEO matters, like e-commerce or blogs |
| A separate backend already exists | We want a server layer in the same project |
| Simple static hosting is enough | We need SSR, SSG or Server Components ready to use |

## Server rendering without Next.js
React supports it through `react-dom/server` (for example `renderToPipeableStream`), and `hydrateRoot` on the client. We would have to set up bundling, routing and data fetching ourselves.

## Cost of SSR

| Area | Client-only | With SSR |
|---|---|---|
| Hosting | Static files, cheap | Server or serverless functions |
| Code | Runs in the browser | Runs on server and browser |
| Monitoring | Mainly browser errors | Server logs, memory and response time too |
| Caching | Simple | Needs planning per page or user |

## Interview answer
> For a client-side app I use Vite, where index.html loads main.jsx, which creates the root with createRoot and renders the App component. When SEO or a fast first load matters, I use a framework like Next.js. SSR adds server running costs, monitoring, hydration issues and caching work, so I use it only when it brings value.

## Follow-ups

### `createRoot` vs `hydrateRoot`?
`createRoot` renders into a container on the client. `hydrateRoot` attaches React to HTML already rendered by the server.

### Why does `window` fail during SSR?
`window` exists only in the browser. We access it inside an effect or an event handler.

### What causes a hydration mismatch?
The server and client render different output, for example because of `new Date()` or `Math.random()`.

### What is SSG?
HTML is built in advance, so we get SEO without rendering on every request.