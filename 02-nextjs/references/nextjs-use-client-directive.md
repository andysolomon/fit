# 'use client' Directive — Next.js Official Docs

## Source
https://nextjs.org/docs/app/api-reference/directives/use-client

---

## Overview

The `'use client'` directive declares an entry point for components to be rendered on the **client side**. It should be used when creating interactive UIs that require:
- State management (useState, useReducer)
- Event handling (onClick, onChange, etc.)
- Browser APIs (localStorage, window, Navigator.geolocation)
- Lifecycle logic (useEffect)

> **Good to know:** You do NOT need to add `'use client'` to every file containing Client Components. You only need it in files whose components you want to render directly within Server Components. The directive defines the **client-server boundary**.

---

## Basic Usage

Add `'use client'` at the **top of the file**, before any imports:

```tsx filename="app/components/counter.tsx"
'use client'

import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  )
}
```

---

## Key Rules

### Props Must Be Serializable

Props passed to Client Components must be serializable (sent from Server to Client). Functions are **NOT** serializable:

```tsx filename="app/components/counter.tsx"
// ❌ INVALID — function props are not serializable
'use client'
export default function Counter({ onClick }) {
  return <button onClick={onClick}>Increment</button>
}
```

### What Requires 'use client'?

- `useState`, `useReducer`, `useEffect`, `useRef`, `useContext`
- Event handlers (`onClick`, `onChange`, etc.)
- Browser-only APIs (`window`, `localStorage`, `navigator`, etc.)
- Custom hooks that use any of the above

### What Does NOT Require 'use client'?

- Pure presentational components with only props
- Components that only render HTML/JSX
- TypeScript interfaces and types

---

## Nesting Pattern

**Server Components** can import and use **Client Components**, but not vice versa:

```tsx filename="app/page.tsx"
// Page is a Server Component (default)
import Header from './header'
import Counter from './counter' // Client Component with 'use client'

export default function Page() {
  return (
    <div>
      <Header />       {/* Server Component */}
      <Counter />      {/* Client Component */}
    </div>
  )
}
```

### Slot Pattern (Passing Server Components as Children to Client Components)

You CAN pass Server Components as `children` to Client Components:

```tsx filename="app/ui/modal.tsx"
'use client'
export default function Modal({ children }: { children: React.ReactNode }) {
  return <div className="modal">{children}</div>
}
```

```tsx filename="app/page.tsx"
import Modal from './ui/modal'
import Cart from './ui/cart' // Server Component

export default function Page() {
  return (
    <Modal>
      <Cart />  {/* Server Component passed as children */}
    </Modal>
  )
}
```

---

## Context Providers

React Context does NOT work in Server Components. Wrap providers in `'use client'`:

```tsx filename="app/theme-provider.tsx"
'use client'
import { createContext } from 'react'

export const ThemeContext = createContext({})

export default function ThemeProvider({ children }: { children: React.ReactNode }) {
  return (
    <ThemeContext.Provider value="dark">
      {children}
    </ThemeContext.Provider>
  )
}
```

Then use in a Server Component layout:

```tsx filename="app/layout.tsx"
import ThemeProvider from './theme-provider'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <ThemeProvider>{children}</ThemeProvider>
      </body>
    </html>
  )
}
```

---

## Reducing Client JS Bundle Size

Best practice: Add `'use client'` only to **leaf/interactive components**, not to parent containers.

**Good:**
```tsx
// Only SearchBar needs 'use client' — Layout stays as Server Component
export default function Layout({ children }) {
  return (
    <nav>
      <Logo />         {/* Server Component */}
      <SearchBar />    {/* Client Component — only this gets hydrated */}
      {children}
    </nav>
  )
}
```

---

## Reference

- [React 'use client' Documentation](https://react.dev/reference/rsc/use-client)
- [Server and Client Components — Next.js](https://nextjs.org/docs/app/getting-started/server-and-client-components)
