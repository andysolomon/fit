# Next.js Data Fetching — Official Docs

## Source
https://nextjs.org/docs/app/getting-started/fetching-data

---

## Overview

Data can be fetched in Server Components (using `fetch` or an ORM) or in Client Components (using `use` API or SWR/React Query).

---

## Server Components

### With `fetch` API

Make the component `async` and `await` the fetch:

```tsx filename="app/blog/page.tsx"
export default async function Page() {
  const data = await fetch('https://api.vercel.app/blog')
  const posts = await data.json()
  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  )
}
```

**Key Points:**
- Identical `fetch` requests in a component tree are **memoized** by default
- `fetch` requests are **NOT cached by default** — they block rendering until complete
- Use `use cache` directive or wrap in `<Suspense>` to control caching/streaming

### With an ORM or Database

```tsx filename="app/blog/page.tsx"
import { db, posts } from '@/lib/db'

export default async function Page() {
  const allPosts = await db.select().from(posts)
  return (
    <ul>
      {allPosts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  )
}
```

Credentials and query logic stay on the server — not bundled for the client.

---

## Streaming

When you have slow data requests, use **streaming** to progressively send UI chunks to the client.

### With `loading.js`

Create `loading.js` in the same folder as your page to stream the entire page:

```tsx filename="app/blog/loading.tsx"
export default function Loading() {
  return <div>Loading...</div>
}
```

`loading.js` is automatically wrapped in `<Suspense>` and nested inside `layout.js`.

### With `<Suspense>`

For granular control, wrap specific components:

```tsx filename="app/blog/page.tsx"
import { Suspense } from 'react'
import BlogList from '@/components/BlogList'
import BlogListSkeleton from '@/components/BlogListSkeleton'

export default function BlogPage() {
  return (
    <div>
      <header>
        <h1>Welcome to the Blog</h1>
      </header>
      <main>
        <Suspense fallback={<BlogListSkeleton />}>
          <BlogList />
        </Suspense>
      </main>
    </div>
  )
}
```

---

## Client Components

### With React's `use` API (streaming from server)

Server Component passes a **promise** to the Client Component:

```tsx filename="app/blog/page.tsx"
// Server Component — don't await the promise
export default function Page() {
  const posts = getPosts() // returns a Promise
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Posts posts={posts} />
    </Suspense>
  )
}
```

```tsx filename="app/ui/posts.tsx"
'use client'
import { use } from 'react'

export default function Posts({ posts }: { posts: Promise<{ id: string; title: string }[]> }) {
  const allPosts = use(posts) // reads the promise
  return (
    <ul>
      {allPosts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  )
}
```

### With SWR or React Query

```tsx filename="app/blog/page.tsx"
'use client'
import useSWR from 'swr'

const fetcher = (url: string) => fetch(url).then((r) => r.json())

export default function BlogPage() {
  const { data, error, isLoading } = useSWR(
    'https://api.vercel.app/blog',
    fetcher
  )

  if (isLoading) return <div>Loading...</div>
  if (error) return <div>Error: {error.message}</div>

  return (
    <ul>
      {data.map((post: { id: string; title: string }) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  )
}
```

---

## Sequential Data Fetching

When one fetch depends on another:

```tsx filename="app/artist/[username]/page.tsx"
export default async function Page({ params }: { params: Promise<{ username: string }> }) {
  const { username } = await params
  const artist = await getArtist(username) // fetch first

  return (
    <>
      <h1>{artist.name}</h1>
      <Suspense fallback={<div>Loading...</div>}>
        <Playlists artistID={artist.id} />  {/* uses artist.id */}
      </Suspense>
    </>
  )
}

async function Playlists({ artistID }: { artistID: string }) {
  const playlists = await getArtistPlaylists(artistID)
  return (
    <ul>
      {playlists.map((playlist) => (
        <li key={playlist.id}>{playlist.name}</li>
      ))}
    </ul>
  )
}
```

---

## Caching with `use cache` (Next.js 15+)

```tsx
'use cache'
async function getCachedData() {
  const res = await fetch('https://api.example.com/data')
  return res.json()
}
```

Also: `revalidatePath()` and `revalidateTag()` for on-demand cache invalidation.

---

## Key Takeaways

| Where | How | Cached by Default? |
|-------|-----|-------------------|
| Server Component | `fetch()` or ORM | No (unless `use cache` or options) |
| Client Component | SWR / React Query | Yes (library-managed) |
| Client Component | React `use()` | No (streams fresh data) |
