# Q7. What do `createRoot` and Strict Mode do?

## Answer

### `createRoot`
It creates a React root inside a DOM element, and `render` displays the app in it. It arrived in React 18 and replaces `ReactDOM.render`, which was removed in React 19. It enables concurrent features and automatic batching everywhere.

### Strict Mode
`<StrictMode>` is a development-only tool that helps find bugs. It renders nothing on screen.

- Renders components twice, to catch impure code.
- Runs an extra setup and cleanup cycle for effects, to catch missing cleanup.
- Runs ref callbacks an extra time, to catch missing ref cleanup.
- Warns about deprecated APIs.

## Code
```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';

const root = createRoot(document.getElementById('root'));

root.render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

```jsx
// Correct effect with cleanup
import { useEffect, useState } from 'react';

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    const controller = new AbortController();

    fetch('/api/users', { signal: controller.signal })
      .then(res => {
        if (!res.ok) throw new Error('Request failed');
        return res.json();
      })
      .then(setUsers)
      .catch(err => {
        if (err.name !== 'AbortError') console.error(err);
      });

    return () => controller.abort();
  }, []);

  return (
    <ul>
      {users.map(u => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
}
```

## Interview answer
> createRoot creates the root where React renders the app, and it enables React's concurrent features. StrictMode is a development-only check that double-invokes rendering and effects to expose impure logic and missing cleanup. It has no effect in production.

## Follow-ups

### Why does my API call run twice in development?
Strict Mode runs effects an extra setup and cleanup cycle. Production does not do this.

### Would you remove Strict Mode to stop it?
No. I would add proper cleanup, such as aborting the request, or use a data library like React Query.

### What is automatic batching?
React groups multiple state updates into one re-render, including updates inside promises and timeouts.