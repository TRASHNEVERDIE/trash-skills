---
name: nextjs-basics
description: Build full-stack Next.js apps with the App Router, server components, data fetching, and route handlers.
---

# Next.js Basics

## When to use

- Creating a new Next.js site or migrating pages to the App Router.
- Deciding between server components, client components, and route handlers.
- Adding SEO metadata, static generation, or incremental revalidation.
- Building forms with server actions and server-side validation.
- Deploying and checking environment variables and build output.

## Workflow

1. Create the app with `npx create-next-app@latest` and confirm the `app/` structure: `layout.tsx`, `page.tsx`, `loading.tsx`, `error.tsx`.
2. Default to server components. Add `"use client"` only for state, effects, event handlers, or browser APIs, as low in the tree as possible.
3. Fetch data directly in server components with `async`/`await`; choose caching deliberately, e.g. `export const revalidate = 60`.
4. Use file-based routing: folders are segments, `[slug]` is dynamic, `(group)` organises without affecting the URL.
5. Add `generateMetadata` for per-page title/description and a static `metadata` export in the root layout for defaults.
6. Handle mutations with server actions or route handlers (`app/api/.../route.ts`); validate input on the server even if the client already did.
7. Keep secrets in `.env.local`, never prefixed with `NEXT_PUBLIC_` unless truly public, and read them only in server code.
8. Use `next/image` with explicit sizes and `next/link` for internal navigation.
9. Add `loading.tsx` skeletons and `error.tsx` boundaries per route so one failing section does not blank the page.
10. Run `npm run build` locally, read the route table (static vs dynamic), and fix anything unexpectedly dynamic before deploying.

```tsx
// app/posts/[slug]/page.tsx (server component)
import { notFound } from "next/navigation";

export const revalidate = 60;

export default async function PostPage({ params }) {
  const { slug } = await params;
  const res = await fetch(`${process.env.API_URL}/posts/${slug}`);
  if (res.status === 404) notFound();
  if (!res.ok) throw new Error("Failed to load post");
  const post = await res.json();
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </article>
  );
}
```

## Quality checks

- [ ] Build passes and the route table matches expectations (static where possible).
- [ ] No secret appears in client bundles; only `NEXT_PUBLIC_` values are public.
- [ ] Each page has a unique title and meta description.
- [ ] Direct visits and refreshes on nested routes work, not just client navigation.
- [ ] Loading and error states exist for data-heavy routes.
- [ ] Images use `next/image` and do not shift layout while loading.

## Pitfalls

- Marking whole pages `"use client"` and losing server rendering benefits.
- Reading `window` or `localStorage` during render instead of in an effect or handler.
- Caching authenticated or per-user responses and leaking them to other users.
- Forgetting `await params` / `searchParams` in newer Next.js versions.
- Putting API keys in `NEXT_PUBLIC_` variables, exposing them to every visitor.
- Fetching the same data in layout and page without deduplication or `cache()`.
