# Q10. What are Fragments and React DevTools?

## Answer

### Fragments
A **Fragment** groups multiple elements without adding an extra node to the DOM.

- Keeps the HTML clean and valid, for example inside tables.
- Avoids wrappers that can break Flexbox or Grid layouts.
- The short syntax `<>...</>` cannot take a `key`. Use `<Fragment key={...}>` in lists.

### React DevTools
A browser extension for debugging React apps.

- **Components tab:** view the component tree and inspect or edit props, state and hooks.
- **Profiler tab:** record renders and see which components rendered, how long they took and, with the setting enabled, why.

## Code
```jsx
// Short syntax
function UserCells() {
  return (
    <>
      <td>Aman</td>
      <td>Developer</td>
    </>
  );
}
```

```jsx
// Fragment with a key
import { Fragment } from 'react';

function Glossary({ items }) {
  return (
    <dl>
      {items.map(item => (
        <Fragment key={item.id}>
          <dt>{item.term}</dt>
          <dd>{item.description}</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```

## Interview answer
> A Fragment lets a component return multiple elements without an extra DOM node, which keeps the HTML clean and layouts intact. React DevTools helps me inspect props and state, and I use its Profiler to find unnecessary or slow renders.

## Follow-ups

### Why not just use a `div`?
It adds an unnecessary DOM node, which can break layouts, styling or valid HTML structure.

### How do you find why a component re-rendered?
In the Profiler settings, enable the option to record why each component rendered, then record the interaction and inspect the component.

### Do React DevTools work in production?
We can inspect the component tree, but names may be minified. Profiling needs a special profiling build.