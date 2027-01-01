# Q2. Is React a library or a framework? How is it different from Angular?

## Answer
React is a **library** because it focuses only on building the UI. For other features we choose our own tools, such as React Router for routing, React Query for data fetching and Material UI for components.

Angular is a **framework**. It has routing, forms and an HTTP client built in, along with a set way of structuring the app.

| | React | Angular |
|---|---|---|
| Type | UI library | Full framework |
| Language | JavaScript or TypeScript | TypeScript |
| UI syntax | JSX | HTML templates |
| Data binding | One-way | One-way and two-way |
| Main strength | Flexibility | Consistency |

## Data binding
Data binding means connecting data (state) with the UI.

### One-way data binding (React)
Data flows from state to the UI. User input updates the state only through an event handler that we write.

```jsx
const [name, setName] = useState('');

<input value={name} onChange={e => setName(e.target.value)} />
<p>{name}</p>
```

### Two-way data binding (Angular)
State and UI stay in sync in both directions automatically.

```html
<input [(ngModel)]="name" />
<p>{{ name }}</p>
```

| | One-way | Two-way |
|---|---|---|
| Update from UI | Handled by us | Automatic |
| Advantage | Predictable, easier to debug | Less code |
| Downside | More code | Changes can be harder to trace |

## Interview answer
> React is a library because it focuses on building the UI. For other features we choose our own tools, such as React Router for routing, React Query for data fetching and Material UI for components.
>
> Angular is a full framework with routing, forms and an HTTP client built in. Also, React uses one-way data binding, while Angular supports two-way binding as well.
>
> I'd choose React when the team needs flexibility, and Angular when it wants a standard, consistent structure.

## Follow-ups

### If data binding is one-way, how does a child send data to its parent?
The parent passes a callback function to the child as a prop, and the child calls it with the data. Data still flows one way, because the state stays in the parent. If many unrelated components need the same data, we can use Context, Redux Toolkit or Zustand.

```jsx
function Parent() {
  const [name, setName] = useState('');

  return (
    <>
      <Child onNameChange={setName} />
      <p>Hello {name}</p>
    </>
  );
}

function Child({ onNameChange }) {
  return <input onChange={e => onNameChange(e.target.value)} />;
}
```

### What is the risk of React's flexibility?
Different developers can solve the same problem in different ways. As a lead, I would standardise the libraries, folder structure and lint rules.