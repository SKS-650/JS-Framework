# 💚 Vue.js — The Complete Guide

> 🎨 **The progressive, approachable, performant JavaScript framework**
> Created by Evan You · Loved for its elegance and gentle learning curve

---

## 📋 Table of Contents

1. [What is Vue.js?](#what-is-vuejs)
2. [Why Vue.js?](#why-vuejs)
3. [Installation & Setup](#installation--setup)
4. [Project Structure](#project-structure)
5. [Single File Components](#single-file-components)
6. [Composition API](#composition-api)
7. [Reactivity System](#reactivity-system)
8. [Template Syntax](#template-syntax)
9. [Directives](#directives)
10. [Component Communication](#component-communication)
11. [Lifecycle Hooks](#lifecycle-hooks)
12. [Computed & Watch](#computed--watch)
13. [Vue Router](#vue-router)
14. [Pinia State Management](#pinia-state-management)
15. [Forms](#forms)
16. [HTTP & Composables](#http--composables)
17. [Transitions & Animations](#transitions--animations)
18. [Best Practices](#best-practices)

---

## 🧠 What is Vue.js?

**Vue.js** is a **progressive JavaScript framework** for building user interfaces. "Progressive" means you can adopt it incrementally — use it as a simple library to enhance existing HTML, or as a full-featured framework for building complex SPAs.

> 💡 Vue takes the best ideas from Angular (templates, directives) and React (component model, virtual DOM) and packages them in a more accessible, elegant way.

### 🏗️ Vue Versions
```
Vue 2 (2016) → Options API — classic, still widely used
Vue 3 (2020) → Composition API, Proxy-based reactivity, faster & lighter
Vue 3.4+ (2024) → Vapor mode, defineModel, improved performance
```

---

## 🤔 Why Vue.js?

| Feature | Benefit |
|---|---|
| 📚 Easy to Learn | Gentle learning curve — great HTML templates |
| 🎨 Single File Components | HTML, CSS, JS in one clean `.vue` file |
| 🔄 Two-Way Binding | `v-model` for effortless form handling |
| ⚡ Small Bundle | ~34KB gzipped — fast to load |
| 🧩 Flexible | Use as a library or full framework |
| 📖 Excellent Docs | The best documentation in the ecosystem |
| 🛠️ Batteries Included | Official router (Vue Router) + state (Pinia) |
| 🎭 Transitions API | Beautiful animations built-in |

---

## 🚀 Installation & Setup

```bash
# Create a new Vue 3 project with Vite
npm create vue@latest my-vue-app

# CLI will ask:
# ✔ Add TypeScript? › Yes
# ✔ Add JSX Support? › No
# ✔ Add Vue Router? › Yes
# ✔ Add Pinia? › Yes
# ✔ Add Vitest for Unit Testing? › Yes
# ✔ Add ESLint? › Yes
# ✔ Add Prettier? › Yes

cd my-vue-app
npm install
npm run dev
# → Opens at http://localhost:5173
```

### 🔧 Available Scripts
```bash
npm run dev      # 🚀 Start dev server
npm run build    # 🏗️ Production build
npm run preview  # 👁️ Preview production build
npm run test     # 🧪 Run unit tests
npm run lint     # 📏 Lint code
```

---

## 📁 Project Structure

```
my-vue-app/
├── 📂 src/
│   ├── 📂 assets/            # Images, fonts, global CSS
│   ├── 📂 components/        # Reusable components
│   │   └── 📂 ui/            # Base UI components (Button, Card, etc.)
│   ├── 📂 composables/       # Reusable logic (like React hooks)
│   ├── 📂 layouts/           # Page layouts
│   ├── 📂 pages/             # Route-level components
│   ├── 📂 router/
│   │   └── index.ts          # Route definitions
│   ├── 📂 stores/            # Pinia state stores
│   ├── 📂 types/             # TypeScript types
│   ├── App.vue               # Root component
│   └── main.ts               # Entry point
├── index.html
├── vite.config.ts
└── tsconfig.json
```

---

## 🧩 Single File Components (SFCs)

The `.vue` file format combines template, script, and styles in one elegant file.

```vue
<!-- UserCard.vue -->
<template>
  <div class="user-card" :class="{ 'is-active': isActive }">
    <img :src="user.avatar" :alt="user.name" class="avatar" />
    <div class="info">
      <h2>{{ user.name }}</h2>
      <p class="role">💼 {{ user.role }}</p>
      <p class="email">📧 {{ user.email }}</p>
    </div>
    <button @click="toggleActive" class="toggle-btn">
      {{ isActive ? '🔴 Deactivate' : '🟢 Activate' }}
    </button>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

// Props
const props = defineProps<{
  user: {
    name: string
    role: string
    email: string
    avatar: string
  }
}>()

// Emits
const emit = defineEmits<{
  statusChange: [userId: string, active: boolean]
}>()

// State
const isActive = ref(false)

// Methods
function toggleActive() {
  isActive.value = !isActive.value
  emit('statusChange', props.user.email, isActive.value)
}
</script>

<style scoped>
/* 🎨 Styles scoped to this component only */
.user-card {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}
.user-card:hover { transform: translateY(-2px); }
.user-card.is-active { border-left: 4px solid #42b883; }
.avatar { width: 60px; height: 60px; border-radius: 50%; }
</style>
```

---

## 🎼 Composition API

The modern, recommended way to write Vue 3 components.

```vue
<script setup lang="ts">
import { ref, reactive, computed, watch, onMounted, onUnmounted } from 'vue'

// ─── Reactive State ──────────────────────────────────────────────────────────

const count = ref(0)                        // For primitives
const user = reactive({ name: '', age: 0 }) // For objects

// ─── Computed Properties ─────────────────────────────────────────────────────

const doubleCount = computed(() => count.value * 2)
const greeting = computed(() => `👋 Hello, ${user.name}!`)

// ─── Methods ─────────────────────────────────────────────────────────────────

function increment() {
  count.value++
}

function updateUser(name: string) {
  user.name = name // No .value needed for reactive objects
}

// ─── Watchers ────────────────────────────────────────────────────────────────

watch(count, (newVal, oldVal) => {
  console.log(`Count changed: ${oldVal} → ${newVal}`)
})

watch(() => user.name, (name) => {
  document.title = `👤 ${name}'s Profile`
})

// ─── Lifecycle Hooks ─────────────────────────────────────────────────────────

onMounted(() => {
  console.log('🏁 Component mounted!')
  loadData()
})

onUnmounted(() => {
  console.log('🧹 Component unmounted — cleanup!')
})

// ─── Async Data Loading ──────────────────────────────────────────────────────

const products = ref([])
const loading = ref(true)

async function loadData() {
  try {
    const res = await fetch('/api/products')
    products.value = await res.json()
  } finally {
    loading.value = false
  }
}
</script>
```

---

## ⚡ Reactivity System

```typescript
import { ref, reactive, computed, toRef, toRefs, shallowRef } from 'vue'

// 🔹 ref() — wrap any value in a reactive reference
const name = ref<string>('Alice')
console.log(name.value) // Access with .value in <script>
// In <template>: {{ name }} — .value is automatic!

// 🔹 reactive() — reactive object (Proxy-based)
const state = reactive({
  users: [] as User[],
  loading: false,
  error: null as string | null,
})
// No .value needed: state.users, state.loading

// ⚠️ Don't destructure reactive() — it loses reactivity!
// ❌ const { users } = state  — not reactive
// ✅ const { users } = toRefs(state)  — stays reactive

const { users, loading } = toRefs(state)

// 🔹 computed() — derived reactive value
const activeUsers = computed(() =>
  state.users.filter(u => u.isActive)
)

// 🔹 Writable computed
const fullName = computed({
  get: () => `${firstName.value} ${lastName.value}`,
  set: (val: string) => {
    const [first, ...rest] = val.split(' ')
    firstName.value = first
    lastName.value = rest.join(' ')
  }
})
```

---

## 📝 Template Syntax

```vue
<template>
  <!-- 📤 Text Interpolation -->
  <p>{{ message }}</p>
  <p>{{ user.name.toUpperCase() }}</p>
  <p>{{ isLoggedIn ? '✅ Logged In' : '🔒 Guest' }}</p>

  <!-- 🔗 Attribute Binding (v-bind or :) -->
  <img :src="imageUrl" :alt="imageAlt" />
  <button :disabled="isLoading" :class="buttonClass">Submit</button>
  <div :style="{ color: textColor, fontSize: fontSize + 'px' }">...</div>

  <!-- 🎯 Dynamic classes -->
  <div :class="{
    'active': isActive,
    'disabled': !isEnabled,
    'premium': user.role === 'admin'
  }">...</div>

  <!-- 🌊 Event Binding (v-on or @) -->
  <button @click="handleClick">Click Me</button>
  <button @click.prevent="onSubmit">Submit</button>  <!-- .prevent modifier -->
  <input @keyup.enter="search" />                    <!-- .enter modifier -->
  <div @click.stop="handleInner">...</div>           <!-- .stop modifier -->

  <!-- 📝 Two-way Binding (v-model) -->
  <input v-model="searchQuery" placeholder="🔍 Search" />
  <input v-model.number="age" type="number" />       <!-- .number modifier -->
  <input v-model.trim="email" />                     <!-- .trim modifier -->
  <input v-model.lazy="bio" />                       <!-- .lazy — sync on change -->

  <!-- 📋 Raw HTML (dangerous — sanitize first!) -->
  <div v-html="trustedHtmlContent"></div>
</template>
```

---

## 🎛️ Directives

```vue
<template>
  <!-- v-if / v-else-if / v-else — Conditional rendering -->
  <div v-if="role === 'admin'">👑 Admin Panel</div>
  <div v-else-if="role === 'editor'">✏️ Editor View</div>
  <div v-else>👤 Viewer Mode</div>

  <!-- v-show — Toggle visibility (stays in DOM) -->
  <!-- Use when toggling frequently; v-if for rarely shown content -->
  <div v-show="isMenuOpen">📋 Menu Content</div>

  <!-- v-for — List rendering -->
  <ul>
    <li v-for="item in items" :key="item.id">
      🔹 {{ item.name }} — {{ item.price | currency }}
    </li>
  </ul>

  <!-- v-for with index -->
  <li v-for="(item, index) in items" :key="item.id">
    {{ index + 1 }}. {{ item.name }}
  </li>

  <!-- v-for over object -->
  <div v-for="(value, key) in userObject" :key="key">
    <strong>{{ key }}:</strong> {{ value }}
  </div>

  <!-- v-once — Render once, never update -->
  <h1 v-once>🏷️ Static Title: {{ initialTitle }}</h1>

  <!-- v-memo — Memoize a subtree -->
  <div v-memo="[user.id, user.name]">
    <ExpensiveComponent :user="user" />
  </div>
</template>
```

---

## 📡 Component Communication

```vue
<!-- 🔽 Parent → Child: Props -->
<!-- Parent -->
<template>
  <ProductCard
    :product="selectedProduct"
    :is-featured="true"
    @add-to-cart="handleAddToCart"
    @favorite="handleFavorite"
  />
</template>

<!-- Child (ProductCard.vue) -->
<script setup lang="ts">
// Props with validation
const props = withDefaults(defineProps<{
  product: Product
  isFeatured?: boolean
}>(), {
  isFeatured: false
})

// Emits with type safety
const emit = defineEmits<{
  addToCart: [productId: number, quantity: number]
  favorite:  [productId: number]
}>()

function addToCart() {
  emit('addToCart', props.product.id, 1)
}
</script>

<!-- 🔗 provide / inject — Deep prop sharing without prop drilling -->
<!-- Ancestor component -->
<script setup>
import { provide, ref } from 'vue'
const theme = ref('light')
provide('theme', theme)
provide('toggleTheme', () => {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
})
</script>

<!-- Deep descendant component -->
<script setup>
import { inject } from 'vue'
const theme = inject('theme')
const toggleTheme = inject('toggleTheme')
</script>
```

---

## ♻️ Lifecycle Hooks

```typescript
import {
  onBeforeMount, onMounted,
  onBeforeUpdate, onUpdated,
  onBeforeUnmount, onUnmounted,
} from 'vue'

// 🏁 Component is about to mount
onBeforeMount(() => console.log('⏳ About to mount...'))

// ✅ Component is mounted (DOM ready)
onMounted(() => {
  console.log('🎉 Mounted!')
  // ✅ Safe to access DOM here
  loadInitialData()
  initializeChart()
})

// 🔄 Before data causes DOM update
onBeforeUpdate(() => console.log('🔄 About to update...'))

// ✅ After DOM update
onUpdated(() => console.log('✅ DOM updated'))

// 🧹 Before unmount — cleanup
onBeforeUnmount(() => {
  console.log('🧹 Cleaning up...')
  clearInterval(timer)
  socket.disconnect()
})

// 🗑️ After unmount
onUnmounted(() => console.log('💨 Unmounted'))
```

---

## 🔭 Computed & Watch

```typescript
import { ref, computed, watch, watchEffect } from 'vue'

const price = ref(100)
const quantity = ref(3)
const discount = ref(0.1)

// 🔹 Computed — cached, recalculates only when deps change
const subtotal = computed(() => price.value * quantity.value)
const total = computed(() => subtotal.value * (1 - discount.value))
const formattedTotal = computed(() => `💰 $${total.value.toFixed(2)}`)

// 🔹 watch — react to specific changes
watch(price, (newPrice, oldPrice) => {
  console.log(`💲 Price changed: $${oldPrice} → $${newPrice}`)
})

// Watch multiple sources
watch([price, quantity], ([newP, newQ]) => {
  console.log(`📊 Updated: ${newQ}x$${newP}`)
})

// Deep watch — watch nested object changes
watch(userForm, (newForm) => {
  validateForm(newForm)
}, { deep: true, immediate: true })

// 🔹 watchEffect — auto-tracks dependencies
const stopWatcher = watchEffect(() => {
  // Runs immediately AND whenever its deps change
  console.log(`📈 Total is now: ${total.value}`)
  document.title = formattedTotal.value
})

// Stop watching manually
onUnmounted(() => stopWatcher())
```

---

## 🗺️ Vue Router

```typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/',
      name: 'home',
      component: () => import('@/pages/HomePage.vue'), // Lazy loaded
    },
    {
      path: '/product/:id',
      name: 'product',
      component: () => import('@/pages/ProductPage.vue'),
      props: true, // Pass route params as props
    },
    {
      path: '/dashboard',
      component: () => import('@/layouts/DashboardLayout.vue'),
      meta: { requiresAuth: true },
      children: [
        { path: '', name: 'dashboard', component: () => import('@/pages/DashboardHome.vue') },
        { path: 'settings', name: 'settings', component: () => import('@/pages/Settings.vue') },
      ],
    },
    { path: '/:pathMatch(.*)*', name: 'not-found', component: () => import('@/pages/NotFound.vue') },
  ],
  scrollBehavior: () => ({ top: 0 }), // Scroll to top on navigation
})

// 🔒 Navigation guard
router.beforeEach(async (to, from) => {
  const auth = useAuthStore()
  if (to.meta.requiresAuth && !auth.isLoggedIn) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
})
```

```vue
<template>
  <!-- Router links -->
  <nav>
    <RouterLink to="/">🏠 Home</RouterLink>
    <RouterLink :to="{ name: 'product', params: { id: 42 } }">🛍️ Product</RouterLink>
  </nav>

  <!-- Where routes render -->
  <RouterView v-slot="{ Component }">
    <Transition name="fade" mode="out-in">
      <component :is="Component" />
    </Transition>
  </RouterView>
</template>
```

---

## 🏪 Pinia State Management

```typescript
// stores/cart.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useCartStore = defineStore('cart', () => {
  // 🗃️ State
  const items = ref<CartItem[]>([])

  // 📊 Getters (computed)
  const total = computed(() =>
    items.value.reduce((sum, item) => sum + item.price * item.quantity, 0)
  )
  const itemCount = computed(() =>
    items.value.reduce((sum, item) => sum + item.quantity, 0)
  )
  const isEmpty = computed(() => items.value.length === 0)

  // 🎬 Actions
  function addItem(product: Product) {
    const existing = items.value.find(i => i.id === product.id)
    if (existing) {
      existing.quantity++
    } else {
      items.value.push({ ...product, quantity: 1 })
    }
  }

  function removeItem(productId: number) {
    items.value = items.value.filter(i => i.id !== productId)
  }

  function clearCart() { items.value = [] }

  return { items, total, itemCount, isEmpty, addItem, removeItem, clearCart }
})

// Using in a component
const cart = useCartStore()
cart.addItem(product)
console.log(cart.total) // No .value needed outside setup!
```

---

## 🔄 Composables (Vue's Custom Hooks)

```typescript
// composables/useFetch.ts
import { ref, watchEffect } from 'vue'

export function useFetch<T>(url: string | (() => string)) {
  const data = ref<T | null>(null)
  const loading = ref(true)
  const error = ref<string | null>(null)

  watchEffect(async () => {
    loading.value = true
    error.value = null
    try {
      const resolvedUrl = typeof url === 'function' ? url() : url
      const res = await fetch(resolvedUrl)
      if (!res.ok) throw new Error(`HTTP ${res.status}`)
      data.value = await res.json()
    } catch (e) {
      error.value = e instanceof Error ? e.message : 'Unknown error'
    } finally {
      loading.value = false
    }
  })

  return { data, loading, error }
}

// Usage in component
const { data: products, loading, error } = useFetch<Product[]>('/api/products')
```

---

## 🎬 Transitions & Animations

```vue
<template>
  <!-- Single element transition -->
  <Transition name="fade">
    <div v-if="show" class="modal">📋 Modal Content</div>
  </Transition>

  <!-- List transitions -->
  <TransitionGroup name="list" tag="ul">
    <li v-for="item in items" :key="item.id">{{ item.name }}</li>
  </TransitionGroup>
</template>

<style>
/* Fade transition */
.fade-enter-active, .fade-leave-active { transition: opacity 0.3s ease; }
.fade-enter-from, .fade-leave-to       { opacity: 0; }

/* List transition */
.list-enter-active, .list-leave-active { transition: all 0.4s ease; }
.list-enter-from  { opacity: 0; transform: translateX(-30px); }
.list-leave-to    { opacity: 0; transform: translateX(30px); }
.list-move        { transition: transform 0.4s ease; }
</style>
```

---

## ✅ Best Practices

| 🏆 Practice | 📖 Description |
|---|---|
| 🧩 `<script setup>` | Always use `<script setup>` for components |
| 🔑 Unique `:key` | Always bind unique keys in `v-for` |
| 🧬 Composables | Extract reusable logic into composables |
| 🏪 Pinia stores | Use Pinia for shared/global state |
| 🛡️ TypeScript | Use TypeScript with `defineProps<Type>()` |
| 📦 Lazy routes | Use dynamic imports for route-level components |
| 🎨 Scoped styles | Use `<style scoped>` to prevent conflicts |
| 📖 Computed > methods | Use `computed` for derived data — it's cached |
| 🔒 Route guards | Protect routes with `beforeEach` navigation guards |
| 📏 Component naming | Use multi-word component names (`UserCard`, not `Card`) |

---

## 📚 Learning Resources

- 🌐 [Official Vue.js Docs](https://vuejs.org) — The best framework docs, period
- 🎓 [Vue School](https://vueschool.io) — Great video courses
- 📺 YouTube: Fireship, Vue Mastery, The Net Ninja
- 📖 "Vue.js 3 Cookbook" — Extensive practical recipes

---

> 💡 **Pro Tip:** Vue's template syntax is incredibly readable, but the real power comes from composables. Think of them as Vue's equivalent of React hooks — extract any reusable stateful logic into a `useXxx()` function.

> 🚀 **Next Steps:** Once comfortable with Vue 3, explore **Nuxt.js** — the Vue equivalent of Next.js — for SSR, SSG, and full-stack Vue applications.

---
*💚 Vue.js — Approachable, Performant, Versatile.*
