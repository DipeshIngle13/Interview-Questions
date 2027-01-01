# Q3. What are React's main features and limitations?

## Answer

### Features
- **Component-based:** the UI is split into small, reusable pieces.
- **Declarative:** we describe what the UI should look like, and React updates it.
- **JSX:** HTML-like markup can be written inside JavaScript.
- **Virtual DOM:** React compares the new and previous trees and changes only the necessary DOM nodes.
- **One-way data flow:** data goes from parent to child, which makes debugging easier.
- **Hooks:** function components can use state, effects and shared logic.
- **Large ecosystem:** many libraries are available, plus frameworks like Next.js.

### Limitations and how to handle them

| Limitation | How to handle it |
|---|---|
| Only covers the UI | Agree on a standard stack |
| Too many choices cause inconsistency | Folder conventions, lint rules, code reviews |
| Unnecessary re-renders | Profile first, then colocate state, memoize or use React Compiler |
| Slow first load and weaker SEO in client-only apps | SSR, SSG or Server Components, plus code splitting |
| Ecosystem changes quickly | Upgrade in small steps, with tests |

## Code
```jsx
// Component-based, declarative and one-way data flow
function UserCard({ name, isOnline }) {
  return (
    <p>
      {name} is {isOnline ? 'online' : 'offline'}
    </p>
  );
}

function App() {
  return (
    <>
      <UserCard name="Aman" isOnline={true} />
      <UserCard name="Neha" isOnline={false} />
    </>
  );
}
```

## Interview answer
> React's main strengths are reusable components, a declarative approach, one-way data flow and a large ecosystem. Its limitations are that it