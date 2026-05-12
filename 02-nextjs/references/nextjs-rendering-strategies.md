# Next.js Rendering Strategies — CSR vs SSR vs SSG vs ISR

## Source
https://dev.to/rayan2228/nextjs-rendering-strategies-csr-vs-ssr-vs-ssg-vs-isr-complete-guide-26j4

---

## Overview

Next.js offers four main rendering strategies:

| Strategy | Description |
|----------|-------------|
| **CSR** | Rendering happens in the browser |
| **SSR** | HTML is rendered on each request |
| **SSG** | HTML is generated at build time |
| **ISR** | Pages are pre-built but can be revalidated after deployment |

### Key Concepts
- **Hydration**: Turning static HTML into an interactive React app
- **FCP (First Contentful Paint)**: When first content appears
- **TTI (Time To Interactive)**: When page is fully usable
- **SEO**: How search engines crawl and index your content

---

## Client-Side Rendering (CSR)

### How it Works
1. Minimal HTML is served
2. Browser downloads JavaScript
3. JavaScript fetches data and renders UI

### ✅ Pros
- Great for interactivity
- Light on the server

### ❌ Cons
- Poor SEO (blank HTML initially)
- Slower first load

### Example
```tsx
"use client"
import { useState, useEffect } from 'react';

export default function CSRExample() {
  const [posts, setPosts] = useState([]);
  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts')
      .then(res => res.json())
      .then(setPosts);
  }, []);

  return (
    <div>
      <h1>Posts (CSR)</h1>
      {posts.map(p => <p key={p.id}>{p.title}</p>)}
    </div>
  );
}
```

**Best For:** Dashboards, private content, real-time apps

---

## Server-Side Rendering (SSR)

### How it Works
1. Request comes in
2. Server fetches data
3. HTML is generated and sent
4. Browser hydrates the page

### ✅ Pros
- Fresh data every request
- Great SEO

### ❌ Cons
- Slower response time
- Higher server load

### Example
```tsx
export async function callApi() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts');
  const posts = await res.json();
  return posts
}

export default async function SSRExample() {
  const posts = await callApi()
  return <ul>{posts.map(p => <li key={p.id}>{p.title}</li>)}</ul>;
}
```

**Best For:** E-commerce, news, personalized content

---

## Static Site Generation (SSG)

### How it Works
1. At build time, Next.js generates HTML
2. Pages are cached on CDN
3. Super-fast delivery

### ✅ Pros
- Fastest load times
- Great SEO
- Very scalable

### ❌ Cons
- Stale content until rebuild

### Example
```tsx
import { notFound } from "next/navigation";

async function getPost(id) {
  const res = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`);
  if (!res.ok) return null;
  return res.json();
}

export async function generateStaticParams() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts");
  const posts = await res.json();
  return posts.map((post) => ({ id: post.id.toString() }));
}

export default async function PostPage({ params }) {
  const post = await getPost(params.id);
  if (!post) return notFound();
  return (
    <main>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </main>
  );
}
```

**Best For:** Blogs, docs, marketing pages

---

## Incremental Static Regeneration (ISR)

### How it Works
1. Pages are generated at build time (like SSG)
2. Pages are revalidated in the background
3. Next visitors get fresh content

### ✅ Pros
- Speed of SSG + freshness of SSR
- No full rebuilds needed

### ❌ Cons
- Temporary stale content

### Example
```tsx
export const revalidate = 60

import { notFound } from "next/navigation";

async function getPost(id) {
  const res = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`);
  if (!res.ok) return null;
  return res.json();
}

export async function generateStaticParams() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts");
  const posts = await res.json();
  return posts.map((post) => ({ id: post.id.toString() }));
}

export default async function PostPage({ params }) {
  const post = await getPost(params.id);
  if (!post) return notFound();
  return (
    <main>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </main>
  );
}
```

**Best For:** E-commerce catalogs, news sites, frequently updated blogs

---

## Comparison Chart

| Feature | CSR | SSR | SSG | ISR |
|---------|-----|-----|-----|-----|
| Initial Load | Slow | Medium | Fastest | Fast |
| SEO | Poor | Excellent | Excellent | Excellent |
| Freshness | High | High | Low | Medium |
| Server Load | Low | High | Very Low | Low |
| Best For | Apps | Dynamic pages | Blogs, docs | Hybrid needs |

---

## When to Use What

- **CSR**: Dashboards, authenticated apps, real-time updates
- **SSR**: SEO + fresh content, e-commerce, user-specific pages
- **SSG**: Marketing sites, blogs, documentation
- **ISR**: Large sites, e-commerce catalogs, news portals

---

## Key Takeaways

Each rendering strategy serves different needs:
- **CSR = Flexibility**
- **SSR = Real-time + SEO**
- **SSG = Performance**
- **ISR = Balance between speed and freshness**

By mixing them wisely, you can build fast, SEO-friendly, and scalable apps.
