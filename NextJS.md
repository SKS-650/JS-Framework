# ▲ Next.js — The Complete Guide

> 🌟 **The React framework for production — full-stack, server-first, blazing fast**
> Built by Vercel · The industry standard for modern web applications

---

## 📋 Table of Contents

1. [What is Next.js?](#what-is-nextjs)
2. [Why Next.js?](#why-nextjs)
3. [Installation & Setup](#installation--setup)
4. [App Router vs Pages Router](#app-router-vs-pages-router)
5. [File-Based Routing](#file-based-routing)
6. [Server Components vs Client Components](#server-components-vs-client-components)
7. [Data Fetching](#data-fetching)
8. [Layouts & Templates](#layouts--templates)
9. [Loading & Error States](#loading--error-states)
10. [API Routes](#api-routes)
11. [Server Actions](#server-actions)
12. [Image Optimization](#image-optimization)
13. [Metadata & SEO](#metadata--seo)
14. [Middleware](#middleware)
15. [Authentication](#authentication)
16. [Deployment](#deployment)
17. [Best Practices](#best-practices)

---

## 🧠 What is Next.js?

**Next.js** is a **React framework** built by Vercel that adds production-grade features on top of React: server-side rendering, static generation, file-based routing, API routes, image optimization, and much more — all with zero configuration.

> 💡 If React is an engine, Next.js is the full car. It gives you everything you need to go from development to production.

### 🏗️ Rendering Strategies
```
🏠 SSG  — Static Site Generation    → Pre-render at build time (fastest)
🔄 SSR  — Server-Side Rendering     → Render on each request (freshest data)
🔁 ISR  — Incremental Static Regen  → SSG + auto-revalidation (best of both)
⚛️ CSR  — Client-Side Rendering     → Render in browser (like plain React)
```

---

## 🤔 Why Next.js?

| Feature | Benefit |
|---|---|
| 📁 File-based routing | No router config needed |
| 🖥️ Server Components | Zero JS bundle for server logic |
| ⚡ Streaming & Suspense | Instant page loads, progressive hydration |
| 🔌 API Routes | Full-stack in one project |
| 🖼️ Image Optimization | Automatic WebP, lazy loading, sizing |
| 🔍 Built-in SEO | Easy metadata, OG tags, sitemaps |
| 🏗️ Edge Runtime | Deploy close to users globally |
| 🌿 TypeScript Native | First-class TypeScript support |

---

## 🚀 Installation & Setup

```bash
# Create a new Next.js app
npx create-next-app@latest my-next-app

# CLI will ask:
# ✔ Would you like to use TypeScript? › Yes
# ✔ Would you like to use ESLint? › Yes
# ✔ Would you like to use Tailwind CSS? › Yes
# ✔ Would you like to use `src/` directory? › Yes
# ✔ Would you like to use App Router? (recommended) › Yes
# ✔ Would you like to customize the default import alias? › No

cd my-next-app
npm run dev
# → Opens at http://localhost:3000
```

### 📁 Project Structure (App Router)
```
my-next-app/
├── 📂 src/
│   ├── 📂 app/                    # App Router
│   │   ├── 📂 (auth)/             # Route group (no URL segment)
│   │   │   ├── login/page.tsx
│   │   │   └── register/page.tsx
│   │   ├── 📂 dashboard/
│   │   │   ├── layout.tsx         # Nested layout
│   │   │   ├── page.tsx           # /dashboard
│   │   │   └── 📂 settings/
│   │   │       └── page.tsx       # /dashboard/settings
│   │   ├── 📂 api/                # API routes
│   │   │   └── 📂 users/
│   │   │       └── route.ts
│   │   ├── layout.tsx             # Root layout
│   │   ├── page.tsx               # / (Home)
│   │   ├── loading.tsx            # Loading UI
│   │   ├── error.tsx              # Error UI
│   │   └── not-found.tsx          # 404 UI
│   ├── 📂 components/             # Reusable UI components
│   ├── 📂 lib/                    # Utilities, DB clients, etc.
│   └── 📂 types/                  # TypeScript types
├── 📂 public/                     # Static assets
├── next.config.js
└── tailwind.config.ts
```

---

## 🔀 App Router vs Pages Router

| Feature | App Router (v13+) ✅ | Pages Router (legacy) |
|---|---|---|
| Default | Server Components | Client Components |
| Data Fetching | `fetch()` in components | `getServerSideProps` |
| Layouts | Nested, persistent | Manual |
| Streaming | ✅ Built-in | ❌ |
| Server Actions | ✅ | ❌ |
| Recommended | ✅ **Yes** | ⚠️ Legacy projects |

> ✅ **Use the App Router** for all new projects. It's the future of Next.js.

---

## 🗺️ File-Based Routing

The file system IS your router. Every `page.tsx` inside `app/` becomes a route.

```
📂 app/
├── page.tsx              →  /
├── about/page.tsx        →  /about
├── blog/
│   ├── page.tsx          →  /blog
│   └── [slug]/page.tsx   →  /blog/anything  (dynamic)
├── shop/
│   └── [...params]/page.tsx → /shop/a/b/c   (catch-all)
└── (marketing)/          →  Route group (no URL impact)
    └── home/page.tsx     →  /home
```

### 🔗 Dynamic Routes
```typescript
// app/blog/[slug]/page.tsx
interface Props {
  params: { slug: string };
  searchParams: { [key: string]: string };
}

export default function BlogPost({ params, searchParams }: Props) {
  return (
    <article>
      <h1>📝 Post: {params.slug}</h1>
    </article>
  );
}

// Generate static params at build time (SSG)
export async function generateStaticParams() {
  const posts = await fetchPosts();
  return posts.map(post => ({ slug: post.slug }));
}
```

---

## 🖥️ Server Components vs Client Components

This is the most important concept in the App Router.

```typescript
// 🖥️ SERVER COMPONENT (default)
// - Runs on the server ONLY
// - Can access databases, file system, secrets directly
// - Zero JavaScript sent to the browser for this component
// - Cannot use useState, useEffect, event handlers, browser APIs

async function ProductList() {
  // ✅ Directly fetch data — no useEffect needed!
  const products = await db.products.findAll();

  return (
    <ul>
      {products.map(p => (
        <li key={p.id}>🛍️ {p.name} — ${p.price}</li>
      ))}
    </ul>
  );
}
```

```typescript
// ⚛️ CLIENT COMPONENT
// - Runs in the browser
// - Can use React hooks, event handlers, browser APIs
// - Marked with 'use client' directive

'use client';

import { useState } from 'react';

export function AddToCartButton({ productId }: { productId: number }) {
  const [added, setAdded] = useState(false);

  return (
    <button onClick={() => setAdded(true)}>
      {added ? '✅ Added!' : '🛒 Add to Cart'}
    </button>
  );
}
```

> 💡 **Golden Rule:** Keep components as server components by default. Only add `'use client'` when you need interactivity, state, or browser APIs.

---

## 🔄 Data Fetching

### 🔹 Server Component — Direct Fetch
```typescript
// app/products/page.tsx
// This runs on the server — secure and efficient

async function ProductsPage() {
  // 🔄 Automatic request deduplication and caching
  const products = await fetch('https://api.example.com/products', {
    next: { revalidate: 3600 }, // ♻️ ISR: revalidate every hour
    // cache: 'no-store'        // 🔄 SSR: always fresh
    // cache: 'force-cache'     // 🏠 SSG: cache forever (default)
  }).then(r => r.json());

  return (
    <main>
      <h1>🛍️ All Products</h1>
      {products.map(p => <ProductCard key={p.id} product={p} />)}
    </main>
  );
}
```

### 🔹 Parallel Data Fetching
```typescript
async function Dashboard() {
  // ⚡ Fetch in parallel — don't await one by one!
  const [user, stats, notifications] = await Promise.all([
    fetchUser(),
    fetchStats(),
    fetchNotifications(),
  ]);

  return (
    <div>
      <UserHeader user={user} />
      <StatsGrid stats={stats} />
      <NotificationList items={notifications} />
    </div>
  );
}
```

---

## 🏗️ Layouts & Templates

```typescript
// app/layout.tsx — Root layout (required)
import type { Metadata } from 'next';
import { Inter } from 'next/font/google';

const inter = Inter({ subsets: ['latin'] });

export const metadata: Metadata = {
  title: { template: '%s | My App', default: 'My App' },
  description: 'The best app ever built 🚀',
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body className={inter.className}>
        <header><Navbar /></header>
        <main>{children}</main>
        <footer><Footer /></footer>
      </body>
    </html>
  );
}
```

```typescript
// app/dashboard/layout.tsx — Nested layout
// This wraps all /dashboard/* routes without re-rendering on navigation

export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="dashboard-wrapper">
      <aside><DashboardSidebar /></aside>
      <section className="content">{children}</section>
    </div>
  );
}
```

---

## ⏳ Loading & Error States

```typescript
// app/dashboard/loading.tsx — Automatic Suspense boundary
// Shows while the page data is loading

export default function Loading() {
  return (
    <div className="loading-skeleton">
      <div className="skeleton-header" />
      <div className="skeleton-content" />
      <p>⏳ Loading dashboard...</p>
    </div>
  );
}
```

```typescript
// app/dashboard/error.tsx — Error boundary
'use client';

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div className="error-container">
      <h2>😢 Something went wrong!</h2>
      <p>{error.message}</p>
      <button onClick={reset}>🔄 Try Again</button>
    </div>
  );
}
```

---

## 🔌 API Routes

```typescript
// app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url);
  const page = searchParams.get('page') ?? '1';

  const users = await db.users.findMany({ page: parseInt(page) });
  return NextResponse.json({ users, page });
}

export async function POST(request: NextRequest) {
  const body = await request.json();

  // ✅ Validate input
  if (!body.email || !body.name) {
    return NextResponse.json(
      { error: '⚠️ Email and name are required' },
      { status: 400 }
    );
  }

  const user = await db.users.create({ data: body });
  return NextResponse.json(user, { status: 201 });
}

// app/api/users/[id]/route.ts
export async function DELETE(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  await db.users.delete({ where: { id: params.id } });
  return new NextResponse(null, { status: 204 });
}
```

---

## ⚡ Server Actions

Server Actions let you write server-side mutations directly in your components.

```typescript
// app/actions.ts
'use server';

import { revalidatePath } from 'next/cache';

export async function createPost(formData: FormData) {
  const title = formData.get('title') as string;
  const content = formData.get('content') as string;

  // ✅ This runs on the server — safely access DB
  await db.posts.create({ data: { title, content } });

  // ♻️ Revalidate the cache for this path
  revalidatePath('/blog');
}

// app/blog/new/page.tsx — Use directly in JSX
import { createPost } from '@/app/actions';

export default function NewPost() {
  return (
    <form action={createPost}>
      <input name="title" placeholder="📝 Post Title" required />
      <textarea name="content" placeholder="✍️ Write your post..." required />
      <button type="submit">🚀 Publish Post</button>
    </form>
  );
}
```

---

## 🖼️ Image Optimization

```typescript
import Image from 'next/image';

function HeroSection() {
  return (
    <section>
      {/* 🖼️ Automatically optimized: WebP, lazy loading, correct size */}
      <Image
        src="/hero-image.jpg"
        alt="Hero image"
        width={1200}
        height={600}
        priority             // 🚀 Preload for LCP images
        placeholder="blur"   // 🌫️ Show blur while loading
      />

      {/* 🌐 Remote images */}
      <Image
        src="https://cdn.example.com/product.jpg"
        alt="Product"
        fill                 // 📐 Fill the container
        className="object-cover"
        sizes="(max-width: 768px) 100vw, 50vw"
      />
    </section>
  );
}
```

---

## 🔍 Metadata & SEO

```typescript
// app/blog/[slug]/page.tsx
import type { Metadata } from 'next';

// 🔄 Dynamic metadata generation
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const post = await fetchPost(params.slug);

  return {
    title: post.title,
    description: post.excerpt,
    openGraph: {
      title: post.title,
      description: post.excerpt,
      images: [{ url: post.coverImage }],
      type: 'article',
    },
    twitter: {
      card: 'summary_large_image',
      title: post.title,
      images: [post.coverImage],
    },
  };
}
```

---

## 🛡️ Middleware

```typescript
// middleware.ts (root of project)
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('token')?.value;
  const isAuthPage = request.nextUrl.pathname.startsWith('/auth');
  const isProtected = request.nextUrl.pathname.startsWith('/dashboard');

  // 🔒 Redirect to login if not authenticated
  if (isProtected && !token) {
    return NextResponse.redirect(new URL('/auth/login', request.url));
  }

  // ↩️ Redirect to dashboard if already logged in
  if (isAuthPage && token) {
    return NextResponse.redirect(new URL('/dashboard', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*', '/auth/:path*'],
};
```

---

## 🔐 Authentication

```bash
# NextAuth.js is the go-to auth solution for Next.js
npm install next-auth
```

```typescript
// app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth';
import GitHub from 'next-auth/providers/github';
import Google from 'next-auth/providers/google';
import Credentials from 'next-auth/providers/credentials';

const handler = NextAuth({
  providers: [
    GitHub({ clientId: process.env.GITHUB_ID!, clientSecret: process.env.GITHUB_SECRET! }),
    Google({ clientId: process.env.GOOGLE_ID!, clientSecret: process.env.GOOGLE_SECRET! }),
    Credentials({
      async authorize(credentials) {
        const user = await verifyCredentials(credentials);
        return user || null;
      },
    }),
  ],
  pages: { signIn: '/auth/login' },
});

export { handler as GET, handler as POST };
```

---

## 🚀 Deployment

### ☁️ Deploy to Vercel (Recommended — Zero Config)
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel

# Production deploy
vercel --prod
```

### 🐳 Deploy with Docker
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/static ./.next/static
EXPOSE 3000
CMD ["node", "server.js"]
```

---

## ✅ Best Practices

| 🏆 Practice | 📖 Description |
|---|---|
| 🖥️ Server-first | Default to Server Components, add `use client` only when needed |
| ⚡ Parallel fetching | Use `Promise.all()` for multiple data calls |
| 📦 Route groups | Use `(folder)` to organize without affecting URL |
| 🖼️ next/image | Always use for images — never raw `<img>` tags |
| 🔡 next/font | Use for fonts to eliminate layout shift |
| 🛡️ Middleware | Handle auth/redirects at the edge |
| ♻️ Revalidation | Set proper cache strategies per data type |
| 🔌 Server Actions | Prefer over API routes for form mutations |
| 🌍 Environment vars | Never expose secrets — use `NEXT_PUBLIC_` only for public vars |
| 📊 Bundle analysis | Use `@next/bundle-analyzer` to monitor bundle size |

---

## 📚 Learning Resources

- 🌐 [Official Next.js Docs](https://nextjs.org/docs) — Best documentation in the ecosystem
- 🎓 [Next.js Learn Course](https://nextjs.org/learn) — Free official course
- 📺 YouTube: Fireship, Traversy Media, Lee Robinson (Vercel)
- 📖 "Real-World Next.js" by Michele Riva

---

> 💡 **Pro Tip:** Use Server Components for data fetching and static content, Client Components for interactivity. This gives you the best performance out of the box.

> 🚀 **Next Steps:** Pair Next.js with **Prisma** (database ORM) and **NextAuth.js** (authentication) to build complete full-stack applications.

---
*▲ Next.js — From zero to production, in one framework.*
