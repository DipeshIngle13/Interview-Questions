# Q1. What is React, and what problem does it solve?

## Answer
React is a JavaScript library from Meta for building user interfaces. It follows a component-based architecture, where the UI is split into small, reusable components.

**Problem:** before React, we often had to select DOM elements and update them manually. This became hard to manage in large apps.

**Solution:** React is declarative. We describe how the UI should look and update the state, and React updates the DOM.

## Code
```jsx
// Plain JavaScript: update the DOM manually
let count = 0;
const button = document.querySelector('button');

button.addEventListener('click', () => {
  count++;
  button.textContent = `Count: ${count}`;
});
```

```jsx
// React: update the state, React updates the DOM
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(c => c + 1)}>
      Count: {count}
    </button>
  );
}
```

## Interview answer
> React is a JavaScript library from Meta for building user interfaces. It follows a component-based architecture, where we split the UI into small, reusable components.
>
> Before React, we often had to select DOM elements and update them manually, which became hard to manage in large apps. React is declarative: we describe how the UI should look and just update the state. React then uses the Virtual DOM and reconciliation to work out what changed and updates only that in the real DOM.

## Follow-ups

### What is reconciliation?
React keeps an in-memory representation of the UI, called the Virtual DOM. When state changes, React creates a new Virtual DOM tree and compares it with the previous one using its diffing algorithm. Then it updates only the changed nodes in the real DOM. This process of finding what changed is called reconciliation.

**Flow:** State change → new tree → compare with old tree → update only the changed DOM

### What does "declarative" mean?
We say what we want to see, not how to change the DOM step by step.

### What does "component-based" mean?
The UI is split into independent pieces that can be reused, tested and maintained separately.

### When would you not use React?
For a mostly static site with little interaction, plain HTML or a tool like Astro can be simpler and ship less JavaScript.