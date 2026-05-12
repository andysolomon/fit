# Next.js (React + TypeScript)

## Why It Matters
"Build full-stack web applications using Next.js"

## Key Topics to Master

### Next.js Core Concepts
- [ ] **App Router** - The modern Next.js 13+ architecture
  - `app/page.tsx`, `app/layout.tsx`, `app/api/route.ts`
  - Server Components vs Client Components (`"use client"`)
  - Routing and Dynamic Routes (`[id]/page.tsx`)
- [ ] **Data Fetching** - `fetch()` with caching, Server Actions
- [ ] **API Routes** - Route Handlers (`GET`, `POST`, etc.)
- [ ] **Rendering** - SSR, SSG, ISR strategies

### React Patterns
- [ ] **Hooks** - useState, useEffect, useContext, useRef
- [ ] **Custom Hooks** - Reusable logic extraction
- [ ] **Context API** - Global state management
- [ ] **Error Boundaries** - Error handling in UI

### TypeScript with React
```typescript
// Typed props
interface ButtonProps {
  children: React.ReactNode;
  onClick?: () => void;
  variant?: 'primary' | 'secondary';
}

// Generic component
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
}
```

## 🎯 Interview Questions to Practice

1. "What's the difference between Server and Client Components?"
2. "How does `fetch` caching work in Next.js?"
3. "Explain the purpose of `layout.tsx`"
4. "How would you implement authentication in Next.js?"
5. "What's the difference between `getServerSideProps` and `getStaticProps`?"

## 📚 Resources
- [Next.js Docs](https://nextjs.org/docs)
- [React Docs](https://react.dev)

## ⏱️ Estimated Prep Time
**3-4 hours** for fundamentals + practice

---

*Status: [ ] Not started | [ ] In progress | [ ] Ready*