# Q5. What is JSX, and how does the browser understand it?

## Answer
**JSX (JavaScript XML)** is a syntax that lets us write HTML-like markup inside JavaScript.

Browsers do not understand JSX. A build tool, such as Babel or the compiler used by Vite, converts it into plain JavaScript first. The compiled code returns React element objects, which React uses to update the DOM.

### Rules
- Return one parent element, or use a Fragment `<>...</>`.
- Use `className` and `htmlFor` instead of `class` and `for`.
- Use `{}` for JavaScript expressions. Statements like `if` or `for` cannot go inside.
- Close every tag, for example `<img />`.
- Component names start with a capital letter.

## Code
```jsx
// What we write
const name = 'Aman';
const el = <h1 className="title">Hello {name}</h1>;
```

```js
// Roughly what it compiles to
import { jsxs } from 'react/jsx-runtime';

const name = 'Aman';
const el = jsxs('h1', { className: 'title', children: ['Hello ', name] });
```

```jsx
// Conditions and lists inside JSX
function Users({ users, isLoading }) {
  if (isLoading) return <p>Loading...</p>;

  return (
    <>
      <h2>Users</h2>
      {users.length === 0 && <p>No users found</p>}
      <ul>
        {users.map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </>
  );
}
```

## Interview answer
> JSX is a syntax extension that lets us write markup inside JavaScript. Browsers can't read it, so a tool like Babel compiles it into JavaScript function calls. Those return React element objects, which React uses to render the UI.

## Follow-ups

### Is JSX mandatory?
No. We can use `createElement`, but JSX is much more readable.

### Do we need `import React` in every file?
Not with the new JSX transform, introduced with React 17.

### Is JSX safe from XSS?
Text inside `{}` is escaped by default, but `dangerouslySetInnerHTML` and unsafe URLs still need care.

### Why must component names start with a capital letter?
React treats lowercase tags as HTML elements and capitalized tags as our own components.