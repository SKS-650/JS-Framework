# 💚 Nuxt.js — The Complete Guide

> 🚀 **The intuitive full-stack framework for Vue — SSR, SSG, and beyond**
> Built on Vue 3 · The Vue equivalent of Next.js

---

## 📋 Table of Contents

1. [What is Nuxt.js?](#what-is-nuxtjs)
2. [Why Nuxt.js?](#why-nuxtjs)
3. [Installation & Setup](#installation--setup)
4. [Project Structure](#project-structure)
5. [File-Based Routing](#file-based-routing)
6. [Pages & Layouts](#pages--layouts)
7. [Data Fetching](#data-fetching)
8. [Server Routes (API)](#server-routes-api)
9. [Components](#components)
10. [Composables](#composables)
11. [State Management](#state-management)
12. [Middleware](#middleware)
13. [Plugins](#plugins)
14. [Modules](#modules)
15. [SEO & Metadata](#seo--metadata)
16. [Deployment](#deployment)
17. [Best Practices](#best-practices)

---

## 🧠 What is Nuxt.js?

**Nuxt.js** is an open-source **meta-framework** built on top of Vue 3. It provides everything needed to build full-stack, production-grade web applications: file-based routing, multiple rendering modes (SSR, SSG, CSR, ISR), API server routes, automatic imports, and a powerful module ecosystem.

> 💡 Nuxt is to Vue what Next.js is to React. It takes Vue's declarative component model and extends it with server-side capabilities, smart conventions, and production tooling.

### 🔄 Rendering Modes
```
🏠 SSG  — Static Site Generation    → Pre-built HTML (blogs, docs)
🔄 SSR  — Server-Side Rendering     → HTML generated per request
🔁 ISR  — Incremental Static Regen  → SSG + on-demand revalidation
⚛️ SPA  — Client-Side Only          → Vue SPA, no SSR
🌐 Hybrid → Different modes per route!
```

---

## 🤔 Why Nuxt.js?

| Feature | Benefit |
|---|---|
| 📁 Auto File Routing | No router config — files are routes |
| 🤖 Auto Imports | No manual imports for components & composables |
| 🖥️ SSR/SSG Built-in | SEO and performance out of the box |
| 🔌 Server Routes | Full-stack API in one project |
| 🧩 Module System | 200+ official and community modules |
| 🌍 Universal Fetch | `useFetch` works on server and client |
| 🔍 SEO Helpers | `useHead`, `useSeoMeta` composables |
| 🗂️ Nitro Server | Edge-ready, platform-agnostic server engine |

---

## 🚀 Installation & Setup

```bash
# Create a new Nuxt app
npx nuxi@latest init my-nuxt-app

cd my-nuxt-app
npm install
npm run dev
# → Opens at http://localhost:3000
```

```bash
# Useful Nuxt CLI commands
npx nuxi add page     about             # Create pages/about.vue
npx nuxi add component ui/Button        # Create components/ui/Button.vue
npx nuxi add composable useCounter      # Create composables/useCounter.ts
npx nuxi add layout dashboard           # Create layouts/dashboard.vue
npx nuxi add middleware auth            # Create middleware/auth.ts
npx nuxi add server api/users           # Create server/api/users.ts

npm run build    # Production build
npm run preview  # Preview production build
npm run generate # Generate static site (SSG)
```

---

## 📁 Project Structure

```
my-nuxt-app/
├── 📂 assets/           # Processed assets (CSS, images, fonts)
├── 📂 components/       # Auto-imported Vue components
│   ├── 📂 ui/           # Base UI components
│   └── AppHeader.vue    # <AppHeader /> auto-available
├── 📂 composables/      # Auto-imported composables
│   └── useAuth.ts       # useAuth() auto-available
├── 📂 layouts/          # Page layout wrappers
│   ├── default.vue      # Default layout
│   └── dashboard.vue    # Dashboard layout
├── 📂 middleware/       # Route middleware
│   └── auth.ts
├── 📂 pages/            # File-based routes (auto-routed!)
│   ├── index.vue        # → /
│   ├── about.vue        # → /about
│   └── blog/
│       ├── index.vue    # → /blog
│       └── [slug].vue   # → /blog/:slug
├── 📂 plugins/          # App plugins
├── 📂 public/           # Served as-is (favicon, robots.txt)
├── 📂 server/           # Nitro server-side code
│   ├── 📂 api/          # API routes
│   ├── 📂 middleware/   # Server middleware
│   └── 📂 utils/        # Server utilities
├── 📂 stores/           # Pinia stores
├── app.vue              # Root component
├── nuxt.config.ts       # Nuxt configuration
└── tsconfig.json
```

---

## 🗺️ File-Based Routing

```
pages/
├── index.vue                    →  /
├── about.vue                    →  /about
├── contact.vue                  →  /contact
├── blog/
│   ├── index.vue                →  /blog
│   └── [slug].vue               →  /blog/my-post  (dynamic)
├── shop/
│   └── [...path].vue            →  /shop/a/b/c    (catch-all)
├── user/
│   └── [id]/
│       ├── index.vue            →  /user/42
│       └── settings.vue         →  /user/42/settings
└── (home)/                      →  Route group (no URL segment)
    └── features.vue             →  /features
```

### 🔗 Navigating Between Routes
```vue
<template>
  <!-- NuxtLink (like RouterLink but smarter) -->
  <nav>
    <NuxtLink to="/">🏠 Home</NuxtLink>
    <NuxtLink to="/about">ℹ️ About</NuxtLink>
    <NuxtLink :to="`/blog/${post.slug}`">📝 {{ post.title }}</NuxtLink>
    <NuxtLink
      to="/dashboard"
      active-class="nav-active"
      :prefetch="true"      <!-- Prefetch on hover! -->
    >📊 Dashboard</NuxtLink>
  </nav>
</template>

<script setup>
  const router = useRouter()
  const route = useRoute()

  // Programmatic navigation
  router.push('/dashboard')
  router.push({ name: 'blog-slug', params: { slug: 'my-post' } })

  // Current route info
  const id = route.params.id
  const page = route.query.page
</script>
```

---

## 🎨 Pages & Layouts

### 🔹 Pages
```vue
<!-- pages/blog/[slug].vue -->
<template>
  <article>
    <h1>{{ post.title }}</h1>
    <p class="meta">📅 {{ formatDate(post.date) }} · ⏱️ {{ post.readTime }} min read</p>
    <div v-html="post.body" />
  </article>
</template>

<script setup lang="ts">
  // 🔗 Access route params
  const route = useRoute()
  const { slug } = route.params

  // 🔄 Fetch data with useFetch (SSR + client)
  const { data: post, error } = await useFetch(`/api/posts/${slug}`)

  if (error.value) {
    throw createError({ statusCode: 404, statusMessage: 'Post not found' })
  }

  // 🔍 Page-specific metadata
  useSeoMeta({
    title: () => post.value?.title,
    description: () => post.value?.excerpt,
    ogTitle: () => post.value?.title,
    ogImage: () => post.value?.coverImage,
  })
</script>
```

### 🔹 Layouts
```vue
<!-- layouts/default.vue — Wraps all pages by default -->
<template>
  <div class="app">
    <AppHeader />
    <main>
      <slot />  <!-- Page content renders here -->
    </main>
    <AppFooter />
  </div>
</template>

<!-- layouts/dashboard.vue — Custom layout -->
<template>
  <div class="dashboard-wrapper">
    <DashboardSidebar />
    <div class="dashboard-content">
      <slot />
    </div>
  </div>
</template>

<!-- Using a custom layout in a page -->
<!-- pages/dashboard/index.vue -->
<script setup>
  definePageMeta({ layout: 'dashboard' })
</script>
```

---

## 🔄 Data Fetching

Nuxt provides powerful composables that work on both server and client.

```vue
<script setup lang="ts">
// ─── useFetch — Automatic SSR + client deduplication ─────────────────────────

// Basic fetch
const { data, pending, error, refresh } = await useFetch('/api/products')

// With options
const { data: products } = await useFetch<Product[]>('/api/products', {
  query: { page: 1, limit: 10 },        // Query params
  method: 'GET',
  headers: { 'X-Custom': 'value' },
  watch: [currentPage],                  // Re-fetch when page changes
  transform: (data) => data.items,       // Transform response
})

// ─── useAsyncData — Full control over async operations ───────────────────────

const { data: user } = await useAsyncData('user', async () => {
  const profile = await $fetch('/api/me')
  const stats = await $fetch('/api/stats')
  return { ...profile, stats }
})

// ─── $fetch — Direct fetch (no auto-SSR, use in event handlers) ──────────────

async function submitForm(data: FormData) {
  const result = await $fetch('/api/contact', {
    method: 'POST',
    body: data,
  })
  console.log('✅ Submitted:', result)
}

// ─── Lazy variants — don't block navigation ──────────────────────────────────

const { data: comments, pending } = useLazyFetch('/api/comments')
// Page loads immediately, comments load asynchronously
</script>

<template>
  <div>
    <div v-if="pending">⏳ Loading...</div>
    <div v-else-if="error">❌ {{ error.message }}</div>
    <div v-else>
      <ProductCard v-for="p in products" :key="p.id" :product="p" />
    </div>
    <button @click="refresh">🔄 Refresh</button>
  </div>
</template>
```

---

## 🔌 Server Routes (API)

```typescript
// server/api/users/index.get.ts — GET /api/users
export default defineEventHandler(async (event) => {
  const query = getQuery(event)
  const { page = 1, limit = 10 } = query

  const users = await db.users.findMany({
    skip: (Number(page) - 1) * Number(limit),
    take: Number(limit),
  })

  return { users, page, limit }
})

// server/api/users/index.post.ts — POST /api/users
export default defineEventHandler(async (event) => {
  const body = await readBody(event)

  // ✅ Validate
  if (!body.email || !body.name) {
    throw createError({ statusCode: 400, message: '⚠️ Missing required fields' })
  }

  const user = await db.users.create({ data: body })
  setResponseStatus(event, 201)
  return { user }
})

// server/api/users/[id].ts — All methods for /api/users/:id
export default defineEventHandler(async (event) => {
  const id = getRouterParam(event, 'id')
  const method = getMethod(event)

  if (method === 'GET') {
    const user = await db.users.findById(id)
    if (!user) throw createError({ statusCode: 404, message: '👤 User not found' })
    return { user }
  }

  if (method === 'DELETE') {
    await db.users.delete(id)
    return { success: true }
  }
})
```

---

## 🧩 Components

Nuxt auto-imports all components in `components/`. No `import` statements needed!

```vue
<!-- components/ui/Button.vue -->
<template>
  <button
    :class="['btn', `btn-${variant}`, `btn-${size}`]"
    :disabled="disabled || loading"
    v-bind="$attrs"
  >
    <span v-if="loading" class="spinner">⏳</span>
    <slot>{{ label }}</slot>
  </button>
</template>

<script setup lang="ts">
defineProps<{
  label?: string
  variant?: 'primary' | 'secondary' | 'danger'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
  loading?: boolean
}>()
</script>

<!-- Usage anywhere (no import needed!) -->
<!-- <UiButton label="🚀 Submit" variant="primary" @click="submit" /> -->
<!-- Note: components/ui/Button.vue → <UiButton /> (auto-prefixed!) -->
```

---

## 🪝 Composables

Auto-imported from the `composables/` directory.

```typescript
// composables/useAuth.ts
export const useAuth = () => {
  const user = useState<User | null>('auth.user', () => null)
  const token = useCookie('auth_token')

  const isLoggedIn = computed(() => !!user.value)

  async function login(email: string, password: string) {
    const data = await $fetch<{ user: User; token: string }>('/api/auth/login', {
      method: 'POST',
      body: { email, password },
    })
    user.value = data.user
    token.value = data.token
  }

  function logout() {
    user.value = null
    token.value = null
    navigateTo('/login')
  }

  return { user: readonly(user), isLoggedIn, login, logout }
}

// Usage in any component or page (no import needed!)
// const { user, login, logout } = useAuth()
```

---

## 🌍 State Management

```typescript
// Using Nuxt's built-in useState (SSR-safe)
const counter = useState('counter', () => 0)
counter.value++  // Shared across components!

// Using Pinia (install @pinia/nuxt module)
// stores/products.ts
export const useProductStore = defineStore('products', () => {
  const items = ref<Product[]>([])
  const loading = ref(false)

  const total = computed(() => items.value.length)

  async function fetch() {
    loading.value = true
    items.value = await $fetch('/api/products')
    loading.value = false
  }

  return { items, loading, total, fetch }
})
```

---

## 🛡️ Middleware

```typescript
// middleware/auth.ts — Route middleware (runs on client + server)
export default defineNuxtRouteMiddleware((to, from) => {
  const { isLoggedIn } = useAuth()

  if (!isLoggedIn.value) {
    return navigateTo({
      path: '/login',
      query: { redirect: to.fullPath },
    })
  }
})

// Apply to a page
// pages/dashboard.vue
// <script setup>
// definePageMeta({ middleware: 'auth' })
// </script>

// Apply globally
// middleware/log.global.ts — runs on every navigation
export default defineNuxtRouteMiddleware((to) => {
  console.log(`🧭 Navigating to: ${to.path}`)
})
```

---

## 🔍 SEO & Metadata

```vue
<script setup lang="ts">
// 🔹 useHead — Full control
useHead({
  title: 'My Amazing Page 🚀',
  meta: [
    { name: 'description', content: 'This page does amazing things' },
    { property: 'og:title', content: 'My Amazing Page' },
  ],
  link: [
    { rel: 'canonical', href: 'https://mysite.com/page' }
  ],
  script: [
    { type: 'application/ld+json', innerHTML: JSON.stringify(schema) }
  ],
})

// 🔹 useSeoMeta — Type-safe, recommended
useSeoMeta({
  title: 'My Page',
  description: 'Page description for SEO 🔍',
  ogTitle: 'My Page',
  ogDescription: 'Open Graph description',
  ogImage: 'https://mysite.com/image.jpg',
  twitterCard: 'summary_large_image',
  twitterTitle: 'My Page',
})

// 🔹 Dynamic title template (set globally in nuxt.config.ts)
// { app: { head: { titleTemplate: '%s — My Site' } } }
// Then: title: 'Blog' → "Blog — My Site"
</script>
```

---

## ⚙️ nuxt.config.ts

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  // 🏗️ Rendering mode
  ssr: true, // false for SPA mode

  // 📦 Auto-imported modules
  modules: [
    '@pinia/nuxt',
    '@nuxtjs/tailwindcss',
    '@nuxt/image',
    '@nuxtjs/color-mode',
    'nuxt-icon',
  ],

  // 🌍 Runtime config (env variables)
  runtimeConfig: {
    // Server-only (private)
    dbUrl: process.env.DATABASE_URL,
    jwtSecret: process.env.JWT_SECRET,
    // Public (exposed to client)
    public: {
      apiBase: process.env.NUXT_PUBLIC_API_BASE || '/api',
      appName: 'My Nuxt App',
    },
  },

  // 🎨 App config
  app: {
    head: {
      charset: 'utf-8',
      viewport: 'width=device-width, initial-scale=1',
      titleTemplate: '%s — My App',
    },
    pageTransition: { name: 'page', mode: 'out-in' },
  },

  // 🚀 Nitro server config
  nitro: {
    preset: 'vercel', // or 'node-server', 'netlify', 'cloudflare'
  },

  // 🔧 TypeScript
  typescript: { strict: true },

  // 🌍 Hybrid rendering per route
  routeRules: {
    '/':          { prerender: true },     // SSG
    '/blog/**':   { swr: 3600 },           // ISR every hour
    '/dashboard':  { ssr: false },          // CSR only
    '/api/**':    { cors: true },           // Add CORS headers
  },
})
```

---

## 🚀 Deployment

```bash
# 🌐 Vercel (zero config — just push to GitHub)
# Connect repo at vercel.com

# 🌐 Netlify
npm run generate  # For static sites
# Or: npm run build for SSR with Netlify Edge

# 🐳 Docker (Node.js server)
npm run build
# Then:
FROM node:20-alpine
WORKDIR /app
COPY .output ./
EXPOSE 3000
CMD ["node", "server/index.mjs"]

# ☁️ Other platforms: Cloudflare, Railway, Render, Heroku
# Change preset in nuxt.config.ts → nitro.preset
```

---

## ✅ Best Practices

| 🏆 Practice | 📖 Description |
|---|---|
| 📁 Auto-imports | Trust Nuxt's auto-imports — don't manual import |
| 🔄 `useFetch` | Use for data that should be SSR'd for SEO |
| 📄 `definePageMeta` | Set layout, middleware, and SEO per page |
| 🌍 Route rules | Use `routeRules` for per-route rendering strategies |
| 🔑 `runtimeConfig` | Never hardcode API keys — use runtimeConfig |
| 🧩 Pinia + `@pinia/nuxt` | Official state management module |
| 🛡️ Server routes | Keep sensitive logic in `server/api/` |
| 🎨 `useSeoMeta` | Type-safe SEO is better than raw `useHead` |
| 🔁 `useState` | For SSR-safe shared state without Pinia |
| 🏗️ Modules | Check nuxt.com/modules before writing custom code |

---

## 📚 Learning Resources

- 🌐 [Official Nuxt.js Docs](https://nuxt.com) — Comprehensive, well-structured
- 🎓 [Nuxt Tutorial](https://nuxt.com/docs/getting-started/introduction) — Official guide
- 📺 YouTube: Fireship, Vue School, Alexander Lichter
- 🎓 [Nuxt Nation](https://nuxtnation.com) — Annual conference videos

---

> 💡 **Pro Tip:** Use `routeRules` in `nuxt.config.ts` to set different rendering modes per route — static for marketing pages, SSR for user dashboards, CSR for heavily interactive tools.

> 🚀 **Next Steps:** Explore the [Nuxt Modules](https://nuxt.com/modules) ecosystem — there's an official module for almost everything: image optimization, i18n, auth, content, etc.

---
*💚 Nuxt.js — The full-stack Vue framework. Universal. Powerful. Elegant.*
