# React Hooks Reference — react.dev

## Source
https://react.dev/reference/react/hooks

---

## State Hooks

*State* lets a component "remember" information like user input. For example, a form component can use state to store the input value, while an image gallery component can use state to store the selected image index.

- [`useState`](https://react.dev/reference/react/useState) — declares a state variable that you can update directly
- [`useReducer`](https://react.dev/reference/react/useReducer) — declares a state variable with update logic inside a reducer function

```js
function ImageGallery() {
  const [index, setIndex] = useState(0);
  // ...
}
```

---

## Context Hooks

*Context* lets a component receive information from distant parents without passing it as props.

- [`useContext`](https://react.dev/reference/react/useContext) — reads and subscribes to context

```js
function Button() {
  const theme = useContext(ThemeContext);
  // ...
}
```

---

## Ref Hooks

*Refs* let a component hold information that isn't used for rendering, like a DOM node or a timeout ID. Unlike state, updating a ref does not re-render the component.

- [`useRef`](https://react.dev/reference/react/useRef) — declares a ref. Most often used to hold a DOM node.
- [`useImperativeHandle`](https://react.dev/reference/react/useImperativeHandle) — rarely used; lets you customize the ref exposed by a component

```js
function Form() {
  const inputRef = useRef(null);
  // ...
}
```

---

## Effect Hooks

*Effects* let a component connect to and synchronize with external systems (network, browser DOM, animations, etc.).

- [`useEffect`](https://react.dev/reference/react/useEffect) — connects a component to an external system

```js
function ChatRoom({ roomId }) {
  useEffect(() => {
    const connection = createConnection(roomId);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]);
  // ...
}
```

**Variations (rarely used):**
- `useLayoutEffect` — fires before the browser repaints the screen
- `useInsertionEffect` — fires before React makes changes to the DOM (for CSS-in-JS libraries)
- `useEffectEvent` — creates a non-reactive event to fire from any Effect

---

## Performance Hooks

Used to skip unnecessary work / optimize re-rendering:

- [`useMemo`](https://react.dev/reference/react/useMemo) — cache the result of an expensive calculation
- [`useCallback`](https://react.dev/reference/react/useCallback) — cache a function definition before passing it down
- [`useTransition`](https://react.dev/reference/react/useTransition) — mark a state transition as non-blocking
- [`useDeferredValue`](https://react.dev/reference/react/useDeferredValue) — defer updating a non-critical part of the UI

```js
function TodoList({ todos, tab, theme }) {
  const visibleTodos = useMemo(() => filterTodos(todos, tab), [todos, tab]);
  // ...
}
```

---

## Other Hooks

- [`useDebugValue`](https://react.dev/reference/react/useDebugValue) — customize the label React DevTools displays
- [`useId`](https://react.dev/reference/react/useId) — associate a unique ID (for accessibility)
- [`useSyncExternalStore`](https://react.dev/reference/react/useSyncExternalStore) — subscribe to an external store
- [`useActionState`](https://react.dev/reference/react/useActionState) — manage state of actions

---

## Custom Hooks

Define your own Hooks as JavaScript functions:
https://react.dev/learn/reusing-logic-with-custom-hooks

---

## Key Principles

1. **Don't use Effects for data orchestration** — if you're not interacting with an external system, you might not need an Effect
2. **Refs are an escape hatch** — they don't cause re-renders; use them for DOM or non-React systems
3. **State updates trigger re-renders** — refs do not
4. **Always include dependencies in useEffect** — the array passed as second argument controls when the effect runs
